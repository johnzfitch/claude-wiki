---
title: "Troubleshoot Enterprise Frontier Safeguards for your customers - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:27:14Z"
tags: ["api", "enterprise"]
---

2.  [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md)
3.  [For your customers (beta)](manage-claude-enterprise-frontier-safeguards-platforms.md)

# Troubleshoot Enterprise Frontier Safeguards for your customers

Fix refused changes, missing controls, unapproved user profiles, and errors with a customer’s bucket or key.

These fixes apply when you [offer Enterprise Frontier Safeguards (EFS) to your customers](manage-claude-enterprise-frontier-safeguards-platforms.md). First, make sure that you use the latest version of the [client SDK](cli-sdks-libraries-overview.md) or the [`ant` CLI](cli-sdks-libraries-cli-quickstart.md). The eligibility list and marking samples need it.

## Anthropic refuses a change to a workspace

| What Anthropic refused | Fix |
|----|----|
| Turning on EFS or turning off [Anthropic Human Review](manage-claude-enterprise-frontier-safeguards-human-review-and-access-transparency.md#turn-off-anthropic-human-review) while the Compliance API is off | [Turn on the Compliance API](manage-claude-compliance-api-access.md#set-up-the-compliance-api). |
| Turning on EFS or turning off Human Review on the Default Workspace | Use a workspace other than the Default Workspace. |
| Attaching a bucket or key while Human Review is still on | With the Admin API, attach the bucket and turn off Human Review in one request that [sets both storage fields](manage-claude-enterprise-frontier-safeguards-external-storage.md#api-attach-transcripts). |

## You can’t download the eligibility list or mark a customer

If your customers [apply to Anthropic directly](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md#customers-who-apply), you don’t get the list or mark customers. The 404 error on the newest list version and the 403 error on a mark are expected and need no fix.

[TABLE]

## A control is missing in the Claude Console

[TABLE]

## A customer has no status

The customer’s [EFS status](manage-claude-enterprise-frontier-safeguards-platforms-status-fields-and-events.md#programs-field), `programs.efs`, is `None` if your organization isn’t set up for programs or the customer isn’t marked as eligible. A `None` value doesn’t say whether Anthropic declined the user profile. For a marked user profile, a decline normally reads `rejected`.

A customer who [applies to Anthropic directly](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md#customers-who-apply) has no mark, so only the first of the following steps applies. Until Anthropic approves them, their status can be empty. If the status is still empty after that step, ask the customer where their application stands.

If you expected a status, these steps find the cause:

1.  1

    ### Read the status again

    Retrieve the individual user profile without any beta whose name starts with `user-profiles-`, because some of those betas leave out `programs`.

2.  2

    ### Look for the mark

    Retrieve it again with the `platform-efs-attestation-2026-11-05` beta and read `policy_attestations`. Without that beta, `policy_attestations` might be empty, so the response can’t confirm a mark. A mark made in the Console might have the type `unspecified`, and it still counts.

3.  3

    ### Mark the customer if needed

    If the customer has no mark and you found them eligible, follow [Create and mark the user profile](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md#mark-eligible). Don’t mark a [user profile for your whole application](manage-claude-enterprise-frontier-safeguards-platforms-whole-application.md).

4.  4

    ### Ask your account team

    If `programs.efs` is still `None` for a marked customer, ask your account team.

## A customer’s feature stays `inactive`

If one of the [features that a customer’s approval covers](manage-claude-enterprise-frontier-safeguards-platforms-status-fields-and-events.md#programs-field), such as `storage`, stays `inactive`, check for these causes:

[TABLE]

## A bucket’s activation is refused after you deleted the customer’s user profile

Delete the bucket’s registration, then [register the customer’s bucket again](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket-set-up.md#connect-the-bucket) with their current user profile and a new bucket name. Give your customer the new file and commands from **Finish setup**.

## You can’t respond to a Safety Case or read a message

[TABLE]

Retrying doesn’t fix the 404 error in two cases:

- A Console Admin API key can’t read a message in the organization that carries your customers’ traffic.
- No key can read a message from a workspace that is or was linked to a user profile.

## Registering a webhook endpoint returns a 403 or 404 error

Check the [organization webhook errors](manage-claude-organization-webhooks.md#errors). If that section doesn’t explain the error, ask your Anthropic account team.

## Errors

### `storage_not_approved` and other approval errors

In a workspace with EFS on, Anthropic can refuse a request with a 400 error. Its `error.details.error_code` is one of these:

- `storage_not_approved`
- `human_review_exemption_not_approved`
- `access_transparency_not_approved`

Check for these causes. Two of them involve the `storage` and `human_review_exemption` features.

| Cause | Fix |
|----|----|
| No approved user profile ID | Check that the request carries an [approved user profile ID](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md#check-status). |
| Your own request | Don’t send your own requests through that workspace. |
| An inactive feature | If either feature is still `inactive` after a few minutes, follow the [fix for an inactive feature](#feature-stays-inactive). |
| Continued refusals | If refusals continue a few minutes after both features are `active`, ask your account team. |

Don’t use this error to find unapproved user profiles, because some of their requests might not be refused. EFS still applies to those, and the workspace’s bucket holds their safety data.

The workspace without EFS can return `access_transparency_not_approved` too. For those requests, follow [Customers without EFS](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md#customers-without-efs).

### `storage_not_ready`

If Messages API requests return this 503 error after a workspace gets a bucket, try again in a minute. Before you send real traffic, [verify the setup](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md#test-your-setup).

### `grant_required`

You can get this error when you register a customer’s bucket with their user profile ID. Contact your Anthropic account team. Don’t retry without the user profile ID.

### `key_profile_mismatch`

You can get this error when you attach a customer’s key. If the external key’s `user_profile_id` is wrong or missing and no workspace uses the key, you can [delete the external key](../Endpoints/organization-external-keys-delete.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. and [add the customer’s key again](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket-set-up.md#add-the-key).

## More on EFS for your customers



[Offer EFS to your customers](manage-claude-enterprise-frontier-safeguards-platforms.md)

How it works, and which path fits.



[Set up your organization](manage-claude-enterprise-frontier-safeguards-platforms-set-up.md)

Terms, bucket, and workspaces, once.

## Reference

[Workspace and platform rules](manage-claude-enterprise-frontier-safeguards-platforms-workspace-rules.md)

Credentials, Access Transparency, and other platforms.



[Status fields and events](manage-claude-enterprise-frontier-safeguards-platforms-status-fields-and-events.md)

Status values, features, and the change event.

[PreviousOn Google Cloud (Google managed)](manage-claude-enterprise-frontier-safeguards-platforms-claude-on-google-cloud.md)[NextWorkspaces and platforms](manage-claude-enterprise-frontier-safeguards-platforms-workspace-rules.md)
