---
title: "Troubleshoot CMEK"
source_url: https://platform.claude.com/docs/en/manage-claude/cmek-troubleshooting
description: "Find the cause and fix for a CMEK error message, a failed verification, or an unexpected log entry."
updated: 2026-12-19
---

# Troubleshoot CMEK

**Verify** in the Claude Console, **Add** on claude.ai, and the Admin API’s validate call all run the same check. When it fails (**Connection failed** in the Claude Console), see the causes for [AWS KMS](#verification-fails-aws-kms), [Google Cloud KMS](#verification-fails-google-cloud-kms), or [Azure Key Vault](#verification-fails-azure-key-vault).

If a feature stopped working, it might be one that customer-managed encryption keys (CMEK) turn off. Check the [Claude Platform list](cmek-coverage-claude-platform.md#turned-off-or-changed) or [Claude Enterprise list](cmek-coverage-claude-enterprise.md#turned-off-or-changed).

If nothing here fits, contact your Anthropic account team.

## Requests fail after setup

### `cmek_key_disabled`

```text
Customer-managed encryption key is disabled or revoked. Re-enable the key to restore access.
```

This 400 error means your key management service refused Anthropic’s call. Check these causes in order:

1. The key is disabled.
2. Anthropic’s access to the key was removed. [Your setup page](cmek.md#choose-your-setup-page) shows the access Anthropic needs.
3. On AWS KMS, the key policy [lists workspaces](cmek-aws-kms-workspaces.md) but not this one.
4. On AWS KMS, an IP condition blocks [Anthropic’s outbound IP addresses](../../api-reference/ip-addresses.md#outbound-ip-addresses).

Fix the cause. [Two limits apply](cmek-key-lifecycle.md#what-disabling-does-and-what-comes-back) when access returns.

### `cmek_key_network_blocked`

```text
The request to your key management service was blocked by its network access controls (for example, a KMS firewall or IP allowlist). Verify that your KMS network rules allow requests from Anthropic's published IP addresses, or contact Anthropic support if your configuration looks correct.
```

This is a 400 error. The key itself might be healthy. Allow [Anthropic’s published IP addresses](../../api-reference/ip-addresses.md) in your key management service’s network rules.

### `cmek_key_unreachable`

```text
The workspace's customer-managed encryption key could not be reached. Try again shortly. If this continues, check that the key is available in your key management service, or contact Anthropic support.
```

This 503 error means [Anthropic couldn’t reach your key](cmek-key-lifecycle.md#if-anthropic-cant-reach-your-key). Retry the request.

## Verification fails: AWS KMS

| Cause | Fix |
| --- | --- |
| Wrong organization ID | The `org_uuid` condition must list [your Anthropic organization ID](cmek-aws-kms.md#before-you-start), the UUID without the `org_` prefix. |
| A workspace is missing from the policy | A `compartment_uuid` condition must [list the compartment ID](cmek-aws-kms-workspaces.md) of each workspace the key is attached to. |
| Access granted through IAM instead of the key policy | Anthropic’s role needs access in [the key policy itself](cmek-aws-kms.md#write-the-key-policy). |

To print the key policy, run:

```bash
aws kms get-key-policy \
  --region <REGION> \
  --key-id <KEY_ARN> \
  --policy-name default
```

### A key that already protects data

If you’re [replacing the policy on a key](cmek-aws-kms-workspaces.md#replace-the-key-policy-on-an-existing-key) that already protects data, add this statement so Anthropic can still decrypt that data. In its condition, list the compartment ID of every workspace the key is or was attached to.

```json
{
  "Sid": "AllowAnthropicCMEKDecryptExistingData",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::915198916910:role/anthropic-cmek-client-us"
  },
  "Action": "kms:Decrypt",
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "kms:EncryptionContext:anthropic:compartment_uuid": ["<COMPARTMENT_UUID>"]
    }
  }
}
```

## Verification fails: Google Cloud KMS

| Cause | Fix |
| --- | --- |
| Wrong organization label | The key needs the [organization label](cmek-google-cloud-kms.md#add-the-organization-label-to-a-key-you-already-have), with your Anthropic organization ID in lowercase. |
| Domain restricted sharing | This organization policy blocks the grant to Anthropic’s service account. [Add an exception](cmek-google-cloud-kms.md#before-you-start). |
| Disabled or destroyed key version | The key’s primary version must be enabled. |

To check the grant, run:

```bash
gcloud kms keys get-iam-policy <your-key-name> \
  --project=<your-project-id> \
  --location=<region> \
  --keyring=<your-keyring-name>
```

## Verification fails: Azure Key Vault

| Cause | Fix |
| --- | --- |
| Wrong organization tag | The key’s current version needs the [organization tag](cmek-azure-key-vault.md#add-the-organization-tag-to-a-key-you-already-have). |
| Unsupported key type, or an AES key shorter than 256 bits | [Create a key](cmek-azure-key-vault.md#create-the-key-and-grant-access) of a [supported type](cmek-azure-key-vault.md#choose-a-key-type), then add that key instead. |
| Role assignment not yet in effect | A new role assignment can take a few minutes. Wait, then try again. |
| The vault’s network rules block Anthropic | Check the rules against the [vault settings Anthropic needs](cmek-azure-key-vault.md#check-the-vault). |

## Attaching fails on Claude Platform on AWS

Claude Platform on AWS has no **Verify** step, so a problem with the key shows when you attach it.

| Cause | Fix |
| --- | --- |
| Key policy mismatch | Print the key policy with the [`get-key-policy` command](#verification-fails-aws-kms) and compare it with the [policy on the setup page](cmek-claude-platform-on-aws.md#write-the-key-policy). |
| The key policy leaves out the workspace | If your key policy lists workspaces, [add this workspace to each list](cmek-claude-platform-on-aws.md#add-another-workspace-later). If it doesn’t, check that the [`aws:SourceArn` condition](cmek-claude-platform-on-aws.md#write-the-key-policy) matches this workspace’s ARN. Don’t remove that condition. |
| The key policy has an `aws:SourceAccount` condition | Remove it from both service principal statements and keep `aws:SourceArn`. Anthropic’s calls to your key send only the source ARN. |
| Key selected while creating a workspace | A key policy that lists workspaces can’t list one that doesn’t exist yet. Create the workspace without the key, then [add it to the key policy](cmek-claude-platform-on-aws.md#add-another-workspace-later). |
| Key state or location | The key must be enabled, single-Region, and in the same AWS account and region as the workspace. |
| Missing permissions | The principal you’re signed in as needs `kms:DescribeKey`, `kms:Encrypt`, and `kms:Decrypt` on the key. |

If attaching still fails, find the denied `kms:` event in CloudTrail in the key’s account. It shows the calling principal and, for cryptographic calls, the encryption context. Fix the cause, then click **Save** again.

## Attaching or adding a key is refused

### The workspace doesn’t retain data

```text
CMEK keys can only be attached to workspaces in this organization that have inference data retention enabled.
```

[Your organization uses legacy zero data retention (Legacy ZDR)](cmek-data-retention.md#in-a-legacy-zdr-organization), and a key needs a workspace that retains data. Switch the workspace to **Standard data retention** first.

### The workspace has no Encryption key setting

Only [a workspace that retains data](cmek-data-retention.md#a-key-needs-a-workspace-that-retains-data) has this setting, so select **Standard data retention** for the workspace first.

### There is no Encryption keys section

In the Claude Console, select **Organization** from the dropdown menu at the top of the Data retention page. If the section is still missing, your role doesn’t include it or CMEK isn’t turned on for your organization. Your Anthropic account team turns CMEK on.

### The workspace already has a key

```text
This workspace already has a different external key attached.
```

A workspace’s key can’t be replaced, so [create a new workspace](cmek-key-lifecycle.md#change-keys-or-stop-using-cmek) for a different key.

### Adding a key on claude.ai fails

```text
The encryption key couldn’t be added.
```

The check on your key failed. Find the cause for [AWS KMS](#verification-fails-aws-kms), [Google Cloud KMS](#verification-fails-google-cloud-kms), or [Azure Key Vault](#verification-fails-azure-key-vault). To retry, click **Add key** again. The dialog box opens with your earlier details. Select the checkbox, click **Continue**, then click **Add**.

## Expected errors in CloudTrail

On Claude Platform and Claude Enterprise, Anthropic checks the key whenever you verify it, attach it to a workspace, or view it on claude.ai. Each check adds four expected access-denied errors to CloudTrail.

To filter them out, match all three values:

* `requestParameters.encryptionContext.associatedData`: `Y21lay12YWxpZGF0aW9u`
* `userIdentity.accountId`: `915198916910`
* `resources.ARN`: `arn:aws:kms:<REGION>:<AWS_ACCOUNT_ID>:key/<KEY_ID>`

The first value alone isn’t enough, because any caller can set it.
