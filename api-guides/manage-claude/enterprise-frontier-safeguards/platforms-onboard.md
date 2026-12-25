---
title: "Onboard a customer to Enterprise Frontier Safeguards"
source_url: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-onboard
description: "Check that a customer is eligible, create and mark their user profile, wait for approval, and send their requests."
updated: 2026-12-18
---

# Onboard a customer to Enterprise Frontier Safeguards

Onboarding asks Anthropic to approve a customer’s [user profile](platforms.md#how-efs-for-your-customers-works) for [Enterprise Frontier Safeguards (EFS)](platforms.md). Until that approval, Anthropic can refuse the customer’s requests in a workspace with EFS on.

If Anthropic told you that your customers apply directly, you don’t need the eligibility list or the matching script. Follow [Onboard a customer who applies to Anthropic](#onboard-a-customer-who-applies-to-anthropic) in place of steps 1–3.

## Prerequisites

You need four things:

* **Setup:** Your organization is [set up to offer EFS](platforms-set-up.md).
* **Eligibility list:** The newest version of [Anthropic’s eligibility list](../user-profiles/check-eligibility.md#download-the-list-with-the-api). Download each version once and store its ID. The requests are the same as for zero data retention (ZDR). You get access once you’re approved and have accepted the EFS terms.
* **Matching script:** The script and its instructions, from your Anthropic account team.
* **Credential:** A [credential for onboarding calls](platforms-workspace-rules.md#credentials-for-onboarding-calls) from the organization that carries your customers’ traffic, with the [Developer role or higher](../user-profiles/attribute-requests.md#which-role-a-credential-needs).

## 1. Check that the customer is eligible

Only a customer who has a direct agreement with you can be eligible. Treat any other as a [customer without EFS](platforms-eligibility-rules.md#customers-without-efs).

If you have [criteria that Anthropic approved in writing](platforms-eligibility-rules.md#criteria-that-anthropic-approved-in-writing), apply them before the list.

Match the customer against the list on your own systems. Use the matching script, or apply the rules in its instructions with your own tools. The check doesn’t send Anthropic your customer list or any customer’s name.

For a customer with a direct agreement, the match has two outcomes:

* **On the list:** They’re eligible, so you can mark them. They have [nothing to complete with Anthropic](platforms-eligibility-rules.md#your-mark-and-verification-links).
* **Not on the list:** Ask your account team. Until Anthropic approves them, treat them as a [customer without EFS](platforms-eligibility-rules.md#customers-without-efs).

The list is confidential under your Agreement with Anthropic: use it only to check eligibility, and share it only with the people who need to see it within your organization to do that work.

## 2. Create and mark the user profile

Create a single user profile for each customer. Mark it as eligible, because being on the list doesn’t give EFS approval. If the customer serves Claude to their own customers, [use two user profiles](platforms-eligibility-rules.md#customers-who-serve-claude-to-their-own-customers) instead.

Your mark covers only that customer, so don’t reuse the user profile for another one. A customer’s user profile shouldn’t change. If you need to change it, don’t change it more than once in any 30-day period.

By marking a customer, you tell Anthropic that you established their eligibility as the EFS terms require, and that you hold the required records. Anthropic might audit those records.

For a customer who [buys API access from you](../user-profiles/attribute-requests.md#decide-who-gets-a-user-profile), create the user profile with the API, because the Claude Console can’t set `access_type` (java, php: `accessType`; csharp, go: `AccessType`).

**Claude Console**

As an Organization Admin, follow **Add user profile** on the [User profiles](https://platform.claude.com/user-profiles) page, or open an existing user profile and turn on **EFS eligible**. If you matched an older list version, select it under **Eligibility list version**, because the newest is preselected.

If a control doesn’t appear, follow the [fixes for missing controls](platforms-troubleshooting.md#a-control-is-missing-in-the-claude-console).

**API**

If the customer has none, [create a user profile](../user-profiles/attribute-requests.md#send-the-create-request). Then, [mark the user profile as eligible](../user-profiles/check-eligibility.md#mark-each-eligible-end-customer) with the same request as for ZDR.

You can also [create and mark in one request](platforms-eligibility-rules.md#one-request-that-creates-and-marks).

Store the user profile ID with your customer record.

## 3. Wait for Anthropic’s approval

Anthropic usually decides within seconds and can still decline a customer you marked. The Console shows **Pending** or **Rejected** but nothing for an approval. To see an approval, retrieve the user profile with `GET /v1/user_profiles/{id}` and read `programs.efs` (csharp, go: `Programs.Efs`):

This sample gets an access token from [CLI sign-in](../../cli-sdks-libraries/cli/authentication.md). A workload, such as a server, sends its [federation token](../workload-identity-federation.md#authenticate-from-your-workload) in the `Authorization` header instead.

**cURL**

```bash
curl "https://api.anthropic.com/v1/user_profiles/$PROFILE_ID" \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21"
```

**CLI**

```bash
ant user-profiles retrieve --user-profile-id "$PROFILE_ID"
```

**Python**

```python
client = anthropic.Anthropic()

profile = client.user_profiles.retrieve(profile_id)

print(profile.programs)
```

**TypeScript**

```typescript
const client = new Anthropic();

const profile = await client.userProfiles.retrieve(profileId);

console.log(profile.programs);
```

**C#**

```csharp
AnthropicClient client = new();

var profile = await client.UserProfiles.Retrieve(profileId);

Console.WriteLine(profile.Programs);
```

**Go**

```go
client := anthropic.NewClient()

profile, err := client.UserProfiles.Get(
	context.Background(),
	profileID,
	anthropic.UserProfileGetParams{},
)
if err != nil {
	log.Fatal(err)
}

fmt.Println(profile.Programs.RawJSON())
```

**Java**

```java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

var profile = client.userProfiles().retrieve(profileId);

IO.println(profile.programs());
```

**PHP**

```php
$client = new Client();

$profile = $client->userProfiles->retrieve($profileId);

echo json_encode($profile->programs, JSON_PRETTY_PRINT), PHP_EOL;
```

**Ruby**

```ruby
client = Anthropic::Client.new

profile = client.user_profiles.retrieve(profile_id)

puts profile.programs
```

**Rust**

```rust
let client = Client::from_env()?;

let profile = client.user_profiles().retrieve(&profile_id).await?;

println!("{:#?}", profile.programs);
```

Then, act on `programs.efs.status` (csharp, go: `Programs.Efs.Status`):

| Status | What to do |
| --- | --- |
| `pending` | Not decided.<br>Keep their requests out of the workspace with EFS on.<br>Check later. If it stays `pending`, see the [fix for a mark under the ZDR terms](platforms-troubleshooting.md#a-customers-feature-stays-inactive). |
| `active` | Approved.<br>Continue once the [`storage` and `human_review_exemption` features](platforms-status-fields-and-events.md#the-programsefs-field) are `active`. |
| `rejected` | Declined or withdrawn.<br>Treat them as a [customer without EFS](platforms-eligibility-rules.md#customers-without-efs).<br>Marking again doesn’t change this. |

If `programs.efs` (csharp, go: `Programs.Efs`) is `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`) or a feature stays `inactive`, follow the fixes for a [customer with no status](platforms-troubleshooting.md#a-customer-has-no-status) or a [feature that stays inactive](platforms-troubleshooting.md#a-customers-feature-stays-inactive).

If the customer holds their own key and bucket, [set up the customer’s bucket and key](platforms-customer-bucket-set-up.md) next.

## 4. Add the user profile ID to every request

Never send [protected health information](platforms-set-up.md#4-create-the-workspace-that-has-efs-on) to a workspace with EFS on. For your first customer, [verify the setup](#verify) before you send real requests.

[Send the customer’s user profile ID](../user-profiles/attribute-requests.md#attribute-each-request) in the `anthropic-user-profile-id` header, through the [workspace for that request](platforms-workspace-rules.md#the-workspace-for-a-request):

| Request for | Send it through |
| --- | --- |
| A customer whose bucket you hold | The workspace with EFS on |
| A customer who holds their own bucket | The customer’s [linked workspace](platforms-customer-bucket-set-up.md#4-create-the-linked-workspace) |
| A [customer who gets ZDR instead of EFS](platforms-eligibility-rules.md#customers-who-get-zdr-instead-of-efs) | The [workspace for ZDR traffic](../user-profiles/check-eligibility.md#separate-eligible-traffic) |
| A [customer with neither EFS nor ZDR](platforms-eligibility-rules.md#customers-without-efs) | The workspace without EFS |
| Your own use | Your [internal organization](platforms-internal-organization.md), with no user profile ID |

For each response with a `msg_...` message ID, log that ID with the user profile ID. The log can help you trace [Safety Cases](platforms-manage-customers.md#review-your-customers-safety-cases) and [Access Transparency records](platforms-manage-customers.md#trace-an-access-transparency-record-to-a-customer) to a customer.

## Verify

If you hold the bucket, send test requests with the customer’s user profile ID through the workspace with EFS on. Anthropic attributes them to that customer, so use harmless test content.

The setup works when new objects appear under `slab/` or `safeguards-data/slab/` in your bucket. Wait 10 minutes after the first new object before you send real traffic. If none appear, follow the checks for an [Amazon S3 bucket](external-storage.md#confirm-that-the-change-took-effect) or a [Cloud Storage bucket](external-storage.md#confirm-that-objects-arrive).

Two cases use another check:

* **Another workspace already sends data to your bucket:** Follow the EFS setup guide’s [Check your setup](setup-console.md#5-check-your-setup) section.
* **The customer holds their own bucket:** Use the [check for a linked workspace](platforms-customer-bucket-set-up.md#verify).

## Onboard a customer who applies to Anthropic

For [customers who apply to Anthropic](platforms-eligibility-rules.md#customers-who-apply-to-anthropic), these steps replace steps 1–3. When you [set up your organization](platforms-set-up.md), accept the EFS terms, even if you accepted the ZDR terms.

For a [non-promptable offering](../user-profiles/promptable-offerings.md), check [which customers you can serve with EFS](../user-profiles/promptable-offerings/requirements.md#end-customers-you-can-serve) before you send any links.

Until the last step, serve the customer as a [customer without EFS](platforms-eligibility-rules.md#customers-without-efs). These steps onboard one customer:

1. If the customer has none, [create a user profile](../user-profiles/attribute-requests.md#send-the-create-request) with `access_type` (java, php: `accessType`; csharp, go: `AccessType`; cli: `--access-type`) set to `application`. If they serve Claude to their own customers, [use two user profiles](platforms-eligibility-rules.md#customers-who-serve-claude-to-their-own-customers).
2. Send the customer [Apply from a vendor’s link](apply-from-a-link.md). Unless they tell you that they already linked the user profile for their internal use, [create an enrollment link](../user-profiles-verification-portal.md#create-the-link) for it when they’re ready.
3. On a schedule, [retrieve the user profile](#3-wait-for-anthropics-approval) and check its `storage`, `cmek`, and `human_review_exemption` [feature statuses](platforms-status-fields-and-events.md#the-programsefs-field). All three become `active` after Anthropic approves the customer and the customer accepts the EFS terms in the Verification Portal. The response might not show a decline, so ask the customer where their application stands.
4. [Set up the customer’s bucket and key](platforms-customer-bucket-set-up.md).
5. Continue at [Add the user profile ID to every request](#4-add-the-user-profile-id-to-every-request).

Keep checking those three features. Use EFS for the customer only while they stay `active`. To end EFS, [move the traffic](platforms-offboard.md#move-a-customers-traffic-off-efs).

## Reference

- [Workspace and platform rules](platforms-workspace-rules.md): Credentials, Access Transparency, and other platforms.
- [Status fields and events](platforms-status-fields-and-events.md): Status values, features, and the change event.

## Related topics

- [Customer eligibility rules](platforms-eligibility-rules.md): Approved criteria, marks, and customers without EFS.
- [Manage customers](platforms-manage-customers.md): Approvals, Safety Cases, and failures.
- [Use a customer’s own bucket and key](platforms-customer-bucket.md): When it fits, and what your customer can see.
