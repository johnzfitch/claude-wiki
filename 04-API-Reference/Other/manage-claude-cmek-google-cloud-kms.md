---
title: "Set up CMEK with Google Cloud KMS - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/cmek-google-cloud-kms"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:27:14Z"
tags: ["api"]
---

2.  [Encryption keys (CMEK)](manage-claude-cmek.md)

# Set up CMEK with Google Cloud KMS

Create a Google Cloud KMS key, give Anthropic access to it, and put it to use in Claude Platform, Claude Enterprise, or Claude Models on Google Cloud (Anthropic managed).

/claude-api help me configure a customer-managed encryption key with Google Cloud KMS

claude.ai/codeWeb



## Before you start

In Claude:

- Customer-managed encryption keys (CMEK) are [turned on for your organization](manage-claude-cmek.md#availability).
- The Compliance API is on, and Anthropic has [approved your organization for Access Transparency](manage-claude-access-transparency.md#access-transparency-with-customer-managed-keys).
- You have your Anthropic organization ID, the UUID without the `org_` prefix. Copy it from [Organization](spending-rate-limits.md) in the Claude Console or from the **Organization and access** page under **Organization settings** in claude.ai. Whoever creates the key needs it.
- You’re an Organization Admin on Claude Platform, or an Owner or Primary Owner on Claude Enterprise.
- On Claude Platform, you have a workspace that [retains data](manage-claude-cmek-data-retention.md#data-retention), ideally a new one, because [existing data stays under Anthropic’s key](manage-claude-cmek-how-it-works.md#when-your-key-takes-effect).
- On Claude Enterprise, you know [which features turn off or change](manage-claude-cmek-coverage-claude-enterprise.md#turned-off-or-changed).

In Google Cloud:

- The Cloud KMS API is turned on.
- You can create key rings and keys, and set IAM policy on them (`roles/cloudkms.admin` or equivalent).
- Cloud KMS [Data Access audit logs](https://docs.cloud.google.com/logging/docs/audit/configure-data-access) (Data Read and Data Write) are on, so Cloud Logging records Anthropic’s use of your key. They’re off by default.
- If your Google Cloud organization enforces domain restricted sharing (`constraints/iam.allowedPolicyMemberDomains`), it blocks the grant to Anthropic’s service account. Add a project-level exception, or allow Anthropic’s Cloud Identity customer ID. Contact Anthropic for the ID.

On [Claude Models on Google Cloud (Anthropic managed)](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md), the items for Claude Platform apply, and so do the items that name no product. You need the `roles/claude.admin` IAM role instead of Organization Admin. You [open the Claude Console from Google Cloud](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#using-the-claude-console).

## In Google Cloud: create the key

After a failed **Verify** or **Add**, see the [fixes for Google Cloud KMS](manage-claude-cmek-troubleshooting.md#google-cloud-kms).

These steps label the key with your Anthropic organization ID in lowercase (`<ORGANIZATION_UUID>`) and grant access to Anthropic’s service account:

```
anthropic-cmek-client-us@gcp-anthropic-cmek-clients.iam.gserviceaccount.com
```



Use only this address, never one sent by email or chat.

You can use any Cloud KMS location. For the lowest latency, use `us-east5` or `us-central1`. Anthropic strongly recommends HSM protection.

To use a key you already have, [add the organization label](#organization-label) first.

Google Cloud ConsoleGoogle Cloud Console

gcloud CLIgcloud CLI

Google Cloud Console

1.  1

    ### Create or choose a key ring

    In the Google Cloud console, go to the [Key management](https://console.cloud.google.com/security/kms) page. Open a key ring, or create one in a location such as `us-east5`.

2.  2

    ### Configure the key

    Click **Create key** and enter a name. Select these options:

    - **Protection level:** HSM
    - **Key material:** Generated key
    - **Purpose:** Symmetric encrypt/decrypt
    - **Algorithm:** Google symmetric key

3.  3

    ### Add the organization label

    Click **Additional settings**, then **Add label**. Enter the organization label:

    - **Key 1:** `anthropic-org-<ORGANIZATION_UUID>`
    - **Value 1:** `true`

    Click **Create**.

4.  4

    ### Open the key’s permissions

    On the key ring details page, select the checkbox next to the key. Open the **Permissions** panel and click **Grant access**.

5.  5

    ### Grant Anthropic’s service account access to the key

    Check that **Resource** shows the key, not the key ring or project. Enter these values:

    - **New principals:** `anthropic-cmek-client-us@gcp-anthropic-cmek-clients.iam.gserviceaccount.com`
    - **Role:** Cloud KMS CryptoKey Encrypter/Decrypter

    Click **Add another role** and select **Cloud KMS Viewer**. Click **Save**.

6.  6

    ### Copy the full key resource name

    On the key ring details page, open the key’s **Actions** menu and click **Copy resource name**.

gcloud CLI

In each command, replace these placeholders:

- **`<your-project-id>`:** your Google Cloud project ID
- **`<region>`:** the key’s location, such as `us-east5`
- **`<your-keyring-name>`:** the key ring’s name
- **`<your-key-name>`:** the key’s name
- **`<ORGANIZATION_UUID>`:** your Anthropic organization ID in lowercase

1.  1

    ### Create or choose a key ring

    Skip this step if you already have a key ring to reuse.

    ``` shiki
    gcloud kms keyrings create <your-keyring-name> \
      --project=<your-project-id> \
      --location=<region>
    ```

    

2.  2

    ### Create the key

    ``` shiki
    gcloud kms keys create <your-key-name> \
      --project=<your-project-id> \
      --location=<region> \
      --keyring=<your-keyring-name> \
      --purpose=encryption \
      --protection-level=hsm \
      --labels=anthropic-org-<ORGANIZATION_UUID>=true
    ```

    

    For software protection, omit `--protection-level=hsm`.

3.  3

    ### Grant Anthropic’s service account access to the key

    Run both commands:

    ``` shiki
    gcloud kms keys add-iam-policy-binding <your-key-name> \
      --project=<your-project-id> \
      --location=<region> \
      --keyring=<your-keyring-name> \
      --member="serviceAccount:anthropic-cmek-client-us@gcp-anthropic-cmek-clients.iam.gserviceaccount.com" \
      --role=roles/cloudkms.cryptoKeyEncrypterDecrypter
    ```

    

    ``` shiki
    gcloud kms keys add-iam-policy-binding <your-key-name> \
      --project=<your-project-id> \
      --location=<region> \
      --keyring=<your-keyring-name> \
      --member="serviceAccount:anthropic-cmek-client-us@gcp-anthropic-cmek-clients.iam.gserviceaccount.com" \
      --role=roles/cloudkms.viewer
    ```

    

4.  4

    ### Get the full key resource name

    ``` shiki
    gcloud kms keys describe <your-key-name> \
      --project=<your-project-id> \
      --location=<region> \
      --keyring=<your-keyring-name> \
      --format="value(name)"
    ```

    

Whoever adds the key in Claude needs its full resource name, in this format:

```
projects/<your-project-id>/locations/<region>/keyRings/<your-keyring-name>/cryptoKeys/<your-key-name>
```



### Add the organization label to a key you already have

Verification fails unless the key has the label `anthropic-org-<ORGANIZATION_UUID>` set to `true`, with your Anthropic organization ID in lowercase. To add the label, run:

```python
gcloud kms keys update <your-key-name> \
  --project=<your-project-id> \
  --location=<region> \
  --keyring=<your-keyring-name> \
  --update-labels=anthropic-org-<ORGANIZATION_UUID>=true
```



The other values are in the key’s full resource name, and the command keeps existing labels. Then skip to [the steps that grant access](#encryption-key-setup).

## In Claude: add and attach the key

To script this part on Claude Platform, [use the Admin API](manage-claude-cmek-admin-api.md) instead.

On Claude Models on Google Cloud (Anthropic managed), follow the steps in the **Claude Platform** tab.

Claude PlatformClaude Platform

Claude EnterpriseClaude Enterprise

Claude Platform

1.  1

    ### Open the encryption key settings

    In the Claude Console, open [Encryption keys](platform-claude-com-playground.md#encryption-keys) on the Data retention page. If the section isn’t there, select **Organization** from the dropdown menu at the top.

2.  2

    ### Add the key

    Under **Encryption keys**, click **Add key** and enter a **Display name**. If the dialog box asks for a provider, select **Google Cloud KMS** and click **Continue**.

3.  3

    ### Enter the key resource name

    Check that your key has the **Organization label** shown in the dialog box. Paste the key’s full resource name into **Key resource name** and click **Add**.

4.  4

    ### Verify the key

    In the **Encryption keys** list, click **Verify** next to the key. **Connected** appears when the check passes. If **Connection failed** appears instead, see [Troubleshoot CMEK](manage-claude-cmek-troubleshooting.md).

5.  5

    ### Attach the key to a workspace

    
    Attaching a key [can’t be undone](manage-claude-cmek-key-lifecycle.md#what-each-action-does). You can’t remove it from the workspace or replace it. If the key is deleted, Anthropic can’t recover the data it protects.

    1.  At the top of the Data retention page, select the workspace from the dropdown menu.
    2.  Under **Encryption key**, select the key and click **Save**.
    3.  Select the checkbox to confirm that you have read the CMEK documentation, then click **Confirm**.

    You see **Workspace settings updated.** Once the key [takes effect](manage-claude-cmek-how-it-works.md#when-your-key-takes-effect), your cloud provider’s audit log shows Anthropic’s calls to the key.

    In an organization with [legacy zero data retention (Legacy ZDR)](manage-claude-cmek-data-retention.md#zdr-organizations), after you select the workspace, select **Standard data retention** so that **Encryption key** appears. After you click **Save**, click **Accept** on the data retention terms.

Claude Enterprise

On Claude Enterprise, CMEK applies to the whole organization, and you can add only one key.



Adding a key [can’t be undone](manage-claude-cmek-key-lifecycle.md#what-each-action-does). You can’t remove it from the organization or replace it. If the key is deleted, Anthropic can’t recover the data it protects.

Adding the key [turns off or changes some features](manage-claude-cmek-coverage-claude-enterprise.md#turned-off-or-changed) for every user. To try CMEK first, use a separate organization.

1.  1

    ### Open the encryption key settings

    Open the [Data and privacy](https://claude.ai/admin-settings/data-privacy-controls) page under **Organization settings** in claude.ai and find **Encryption keys**.

2.  2

    ### Add the key

    Click **Add key**. Enter a **Display name** and select **Google Cloud KMS**. Select the checkbox to confirm that you have read the CMEK documentation, then click **Continue**.

3.  3

    ### Enter the key resource name

    Check that your key has the **Organization label** shown in the dialog box. Paste the key’s full resource name into **Key resource name** and click **Add**.

4.  4

    ### Confirm that the key was added

    The check can take up to 30 seconds. When **Encryption key configured.** appears, click **Done**. If **The encryption key couldn’t be added.** appears instead, [find the cause and retry](manage-claude-cmek-troubleshooting.md#claude-ai-add-fails).

    Your key protects data written from then on. Tell your users [which features changed](manage-claude-cmek-coverage-claude-enterprise.md#turned-off-or-changed).

[PreviousAWS KMS](manage-claude-cmek-aws-kms.md)[NextAzure Key Vault](manage-claude-cmek-azure-key-vault.md)
