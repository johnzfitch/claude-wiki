---
title: "End Enterprise Frontier Safeguards for a customer"
source_url: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-offboard
description: "Move a customer's traffic, end Enterprise Frontier Safeguards for them, or delete their user profile."
updated: 2026-12-18
---

# End Enterprise Frontier Safeguards for a customer

To end [Enterprise Frontier Safeguards (EFS)](platforms.md) for a customer, move their traffic off EFS. Then, unless you’ll serve them with zero data retention (ZDR), remove the [eligibility mark](platforms-onboard.md#2-create-and-mark-the-user-profile) from their [user profile](platforms.md#how-efs-for-your-customers-works). Deleting the user profile also removes the mark.

## Move a customer’s traffic off EFS

The [workspace without EFS](platforms-set-up.md#5-optional-create-a-workspace-for-customers-without-efs) doesn’t use a customer’s own bucket or key. It applies its own storage, retention, and [Anthropic Human Review](human-review-and-access-transparency.md#turn-off-anthropic-human-review) settings. For a customer with a [customer-held bucket](platforms.md#who-holds-the-key-and-bucket), that bucket and any key stay attached to their [linked workspace](platforms-customer-bucket-set-up.md#4-create-the-linked-workspace).

These steps move a customer’s traffic:

**1. Check for refusals**

Check [how to serve customers without EFS](platforms-eligibility-rules.md#customers-without-efs). The workspace without EFS can also refuse their requests once their approval ends.

**2. Ask the customer**

If the customer holds their own bucket, ask them before you move their traffic.

**3. Move the requests**

Send their requests through the workspace without EFS, and keep sending their user profile ID. For a customer moving to ZDR, use the [workspace for ZDR traffic](../user-profiles/check-eligibility.md#separate-eligible-traffic) unless the [rules for stopping ZDR](platforms-eligibility-rules.md#customers-who-get-zdr-instead-of-efs) apply.

## Remove the mark and keep the user profile

The same mark covers ZDR. If you’ll serve the customer with ZDR, keep the mark and only [move their traffic off EFS](#move-a-customers-traffic-off-efs).

For any other customer, these steps end EFS:

**1. Move the traffic**

Follow [Move a customer’s traffic off EFS](#move-a-customers-traffic-off-efs).

**2. Remove the mark**

Turn off **EFS eligible** on their user profile in the Claude Console, or [remove the mark with the API](../user-profiles/check-eligibility.md#if-you-need-to-remove-a-mark). That section is written for ZDR, but the EFS request is the same.

**3. Check the status**

Retrieve their user profile. `programs.efs` (csharp, go: `Programs.Efs`) usually becomes `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`) within seconds. If it still has a value after 10 minutes, some features might still be in effect, so contact your Anthropic account team.

If Anthropic approved [the customer’s own application](platforms-eligibility-rules.md#customers-who-apply-to-anthropic) too, `programs.efs` (csharp, go: `Programs.Efs`) can keep or regain its value, because removing your mark doesn’t end that approval. In that case, moving the traffic is what ends EFS through you.

## Delete a customer’s user profile

The API refuses to [delete a user profile](../user-profiles/manage-profiles.md#delete-a-user-profile) until you archive every [workspace linked to the user profile](platforms-customer-bucket-set-up.md#4-create-the-linked-workspace).

If you still serve the customer, their user profile shouldn’t change. If you need to replace it, stay within the [limit on changes](platforms-onboard.md#2-create-and-mark-the-user-profile). Deleting removes the mark, so first move a customer who keeps ZDR to a new, approved user profile.

> [!WARNING]
> Archiving can’t be undone. It stops requests, though not always at once. It doesn’t delete the workspace’s files or message batch results, and afterward you can’t download or delete them.

These steps delete a user profile that has a linked workspace:

**1. Stop requests and close Safety Cases**

Stop every request that carries the user profile ID. Then, have the customer [respond to open Safety Cases](flagged-cases.md#respond-to-a-safety-case) and wait until they close. After the bucket is detached, Anthropic might not read a response.

**2. Save or delete files**

Download the files and results that you need, and delete those that you must erase.

**3. Archive the workspaces**

[Archive each linked workspace](../workspaces.md#archive-a-workspace), following the [steps for an attached user profile](../user-profiles/manage-profiles.md#if-the-user-profile-is-attached-to-a-workspace). Archiving detaches the workspace’s bucket.

**4. Wait for the bucket**

If a bucket was attached, wait 3 hours. The API refuses the delete until then.

**5. Delete the user profile**

Send the delete request.

Have the customer keep the bucket, any key, and Anthropic’s access to both, as [Change or stop using your bucket](external-storage-manage.md#change-or-stop-using-your-bucket) describes. Before they remove that access, talk to your Anthropic account team.

## Related topics

- [Customer eligibility rules](platforms-eligibility-rules.md): Approved criteria, marks, and customers without EFS.
- [Manage customers](platforms-manage-customers.md): Approvals, Safety Cases, and failures.
- [Troubleshooting](platforms-troubleshooting.md): Refused changes, missing controls, and error codes.
