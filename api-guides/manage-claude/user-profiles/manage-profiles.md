---
title: "Manage user profiles"
source_url: https://platform.claude.com/docs/en/manage-claude/user-profiles/manage-profiles
description: "Check whether Anthropic has restricted or banned a user profile, update a user profile when an end customer's details change, and delete a user profile."
updated: 2026-12-24
---

# Manage user profiles

After you [create a user profile for each end customer](attribute-requests.md#create-a-user-profile-for-each-end-customer), you can check whether Anthropic has restricted or banned any of those user profiles. You can also update a user profile when an end customer’s details change. You can delete the user profile when they leave or ask you to erase their data.

## Before you begin

You need two things:

* **The user profile’s ID:** The `uprof_` ID you stored when you created the user profile. The examples on this page read it from a variable.
* **Credentials for the organization that created the user profile:** Use the ones you created the user profile with (see [Create user profiles and attribute requests](attribute-requests.md#before-you-begin)).

## Check whether Anthropic has restricted or banned a user profile

Anthropic can restrict or ban one of your user profiles. An enforcement action (“action”) is a restriction or a ban on a user profile. While an action is open, Anthropic can refuse some or all inference requests that carry the user profile’s ID. Your other end customers’ requests aren’t affected.

* **A restriction** limits how Anthropic serves the end customer until it ends, and some of their requests might still succeed.
* **A ban** means that Anthropic has stopped serving the end customer where the ban applies and doesn’t plan to serve them there again. It has no end date, and they can’t clear it.

### Find user profiles that have an open action

There are two ways to check:

* **One user profile:** Retrieve it with [`GET /v1/user_profiles/{id}`](../../../api-reference/user-profiles/retrieve.md).
* **Every user profile that has an open action:** [List your user profiles](../../../api-reference/user-profiles/list.md) with `enforcement_status[]=restricted` and `enforcement_status[]=banned`.

A list response might hold no user profiles or fewer than `limit` before the list ends, so keep requesting pages until `next_page` is `null`.

To find out when an action opens or ends, list your user profiles at regular intervals. Compare `enforcement_status` and `enforcement_actions` with what you saw last time. If a user profile drops out of the list, it either shows no open action or was deleted.

Anthropic doesn’t send webhook events for these changes.

### Read the enforcement fields

Each user profile in a create, retrieve, update, or list response carries two fields, `enforcement_status` and `enforcement_actions`.

The following example shows these two fields on a retrieved user profile and leaves out most of its other fields:

```json
{
  "type": "user_profile",
  "id": "uprof_011CZkZCu8hGbp5mYRQgUmz9",
  "enforcement_status": "restricted",
  "enforcement_actions": [
    {
      "type": "restriction",
      "id": "enac_011CZkZEq4TnWb7xLfRgPm2v",
      "reason": "fraud_or_abuse",
      "action": null,
      "opened_at": "2026-10-02T19:30:00Z",
      "expires_at": null
    }
  ]
}
```

`enforcement_status` summarizes the open actions in one value:

* `unrestricted`: The user profile shows no open action.
* `restricted`: At least one action is open and none of them is a ban. If a restriction has an end date, you don’t need to stop serving the end customer. Such a restriction might cover only some models.
* `banned`: A ban is open.

`enforcement_actions` lists the open actions and is empty when there are none. Each action has these fields:

* `type`: `restriction` or `ban`.
* `id`: The action’s ID, which starts with `enac_`.
* `reason`: Why Anthropic opened the action. It’s one of `unsupported_region`, `fraud_or_abuse`, `high_harm`, `usage_policy_violation`, `account_compromise`, or `unspecified`.
* `action`: What the end customer can do to clear the action. It’s always `null`.
* `opened_at`: When Anthropic opened the action.
* `expires_at`: When the action ends by itself. It’s `null` when the action has no end date.

Anthropic can add values to these fields, so make sure your code can handle a [value it doesn’t recognize](#if-a-field-has-a-value-that-you-dont-recognize). An action drops off the `enforcement_actions` list once it ends, so if you need a history, store the actions you read.

Even when `enforcement_status` is `unrestricted`, Anthropic can refuse a request that carries the user profile’s ID for a reason that the enforcement fields don’t show. If you ask Anthropic about a refused request, include its [request ID](../../../api-reference/errors.md#request-id) and the user profile’s ID.

On Claude Platform on AWS, the enforcement fields don’t always report actions (see [If you use Claude Platform on AWS](#if-you-use-claude-platform-on-aws)). If a response has neither `enforcement_status` nor `enforcement_actions`, see [If the enforcement fields are missing](#if-the-enforcement-fields-are-missing).

## Update a user profile

Update a user profile when the end customer’s details or account status change, for example when a company rebrands or you suspend an account. [`POST /v1/user_profiles/{id}`](../../../api-reference/user-profiles/update.md) changes only the fields you send:

* `name` and [`access_type`](attribute-requests.md#decide-who-gets-a-user-profile) replace the stored value.
* Each field you send in [`external_user_details`](attribute-requests.md#details-that-a-user-profile-can-hold) replaces the stored value. You can’t clear a value, because the API rejects `null` with a `400`.
* `metadata` merges key by key. A key you send overwrites its stored value, an empty string deletes the key, and any key you leave out stays as it is.

The following example marks the account as suspended and deletes a `trial_cohort` metadata key:

This sample and others like it on this page send an access token from `ANTHROPIC_AUTH_TOKEN`, such as a [Workload Identity Federation](../workload-identity-federation.md#authenticate-from-your-workload) token. Set that variable only in the shell where you run them. The SDK and the CLI also read it, and it takes precedence over federation environment variables and federation profiles.

**cURL**

```bash
curl "https://api.anthropic.com/v1/user_profiles/$PROFILE_ID" \
  -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "external_user_details": {"account_status": "suspended"},
    "metadata": {"trial_cohort": ""}
  }'
```

**CLI**

```bash
ant user-profiles update \
  --user-profile-id "$PROFILE_ID" \
  --external-user-details '{account_status: suspended}' \
  --metadata '{trial_cohort: ""}'
```

**Python**

```python
client = anthropic.Anthropic()

profile = client.user_profiles.update(
    profile_id,
    external_user_details={"account_status": "suspended"},
    metadata={"trial_cohort": ""},
)

print(profile)
```

**TypeScript**

```typescript
const client = new Anthropic();

const profile = await client.userProfiles.update(profileId, {
  external_user_details: { account_status: "suspended" },
  metadata: { trial_cohort: "" }
});

console.log(profile);
```

**C#**

```csharp
AnthropicClient client = new();

var profile = await client.UserProfiles.Update(profileId, new()
{
    ExternalUserDetails = new()
    {
        AccountStatus = UserProfileExternalUserAccountStatus.Suspended
    },
    Metadata = new Dictionary<string, string> { ["trial_cohort"] = "" }
});

Console.WriteLine(profile);
```

**Go**

```go
client := anthropic.NewClient()

profile, err := client.UserProfiles.Update(
	context.Background(),
	profileID,
	anthropic.UserProfileUpdateParams{
		ExternalUserDetails: anthropic.UserProfileExternalUserDetailsParams{
			AccountStatus: anthropic.UserProfileExternalUserAccountStatusSuspended,
		},
		Metadata: map[string]string{"trial_cohort": ""},
	},
)
if err != nil {
	log.Fatal(err)
}

fmt.Println(profile)
```

**Java**

```java
import com.anthropic.core.JsonValue;
import com.anthropic.models.userprofiles.UserProfileExternalUserAccountStatus;
import com.anthropic.models.userprofiles.UserProfileExternalUserDetailsParams;
import com.anthropic.models.userprofiles.UserProfileUpdateParams;

void main() {
    AnthropicClient client = AnthropicOkHttpClient.fromEnv();

    var params = UserProfileUpdateParams.builder()
        .userProfileId(profileId)
        .externalUserDetails(UserProfileExternalUserDetailsParams.builder()
            .accountStatus(UserProfileExternalUserAccountStatus.SUSPENDED)
            .build())
        .metadata(UserProfileUpdateParams.Metadata.builder()
            .putAdditionalProperty("trial_cohort", JsonValue.from(""))
            .build())
        .build();
    var profile = client.userProfiles().update(params);

    IO.println(profile);
}
```

**PHP**

```php
$client = new Client();

$profile = $client->userProfiles->update(
    $profileId,
    externalUserDetails: ['accountStatus' => 'suspended'],
    metadata: ['trial_cohort' => ''],
);

echo json_encode($profile, JSON_PRETTY_PRINT), PHP_EOL;
```

**Ruby**

```ruby
client = Anthropic::Client.new

profile = client.user_profiles.update(
  profile_id,
  external_user_details: { account_status: :suspended },
  metadata: { trial_cohort: "" }
)

puts profile
```

**Rust**

```rust
let client = Client::from_env()?;

let details = UserProfileExternalUserDetailsParams::new()
    .account_status(UserProfileExternalUserAccountStatus::Suspended);
let params = UserProfileUpdateParams::new(&profile_id)
    .external_user_details(details)
    .metadata([("trial_cohort", "")]);
let profile = client.user_profiles().update(params).await?;

println!("{profile:#?}");
```

`enforcement_status` is separate from `external_user_details.account_status`, which records your own decision about the account. Anthropic sets `enforcement_status` and `enforcement_actions`, so if a create or update request includes either of these fields, the API returns a `400`.

## Delete a user profile

[`DELETE /v1/user_profiles/{id}`](../../../api-reference/user-profiles/delete.md) deletes a user profile and the details you supplied for it, including `name`, `external_user_details`, and `metadata`. It doesn’t remove the trust and safety records that Anthropic keeps about that user profile ID.

A delete doesn’t remove your workspaces or the data stored in them, such as files and message batch results.

Delete a user profile when an end customer closes their account or asks you to erase their data:

* **The end customer leaves:** Stop sending the user profile’s ID on their requests, and then delete the user profile.
* **The end customer stays with you after an erasure request:** If you offer them zero data retention (ZDR), first see [If you replace a user profile](check-eligibility.md#if-you-replace-a-user-profile). Create a new user profile, switch their requests to its ID, and then delete the old user profile.

If the user profile is attached to a workspace, the API refuses the delete with a `400` until you archive that workspace. Archiving a workspace can’t be undone. It stops all requests through that workspace, and you can no longer reach its files or batch results. Before you switch IDs or delete, see [If the user profile is attached to a workspace](#if-the-user-profile-is-attached-to-a-workspace).

> [!WARNING]
> You can’t undo a delete.

The following example deletes a user profile:

**cURL**

```bash
curl -X DELETE "https://api.anthropic.com/v1/user_profiles/$PROFILE_ID" \
  -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
  -H "anthropic-version: 2026-10-21"
```

**CLI**

```bash
ant user-profiles delete --user-profile-id "$PROFILE_ID"
```

**Python**

```python
client = anthropic.Anthropic()

deleted = client.user_profiles.delete(profile_id)

print(deleted.id)
```

**TypeScript**

```typescript
const client = new Anthropic();

const deleted = await client.userProfiles.delete(profileId);

console.log(deleted.id);
```

**C#**

```csharp
AnthropicClient client = new();

var deleted = await client.UserProfiles.Delete(profileId);

Console.WriteLine(deleted.ID);
```

**Go**

```go
client := anthropic.NewClient()

deleted, err := client.UserProfiles.Delete(
	context.Background(),
	profileID,
	anthropic.UserProfileDeleteParams{},
)
if err != nil {
	log.Fatal(err)
}

fmt.Println(deleted.ID)
```

**Java**

```java
void main() {
    AnthropicClient client = AnthropicOkHttpClient.fromEnv();

    var deleted = client.userProfiles().delete(profileId);

    IO.println(deleted.id());
}
```

**PHP**

```php
$client = new Client();

$deleted = $client->userProfiles->delete($profileId);

echo $deleted->id, PHP_EOL;
```

**Ruby**

```ruby
client = Anthropic::Client.new

deleted = client.user_profiles.delete(profile_id)

puts deleted.id
```

**Rust**

```rust
let client = Client::from_env()?;

let deleted = client.user_profiles().delete(profile_id).await?;

println!("{}", deleted.id);
```

The response repeats the ID with `"type": "user_profile_deleted"`. If a delete returns a server error, retry it. If the retry returns a `404`, the first delete went through.

After a delete, the user profile endpoints return a `404` for that ID. For up to about 10 minutes, inference requests that carry the deleted ID can still succeed. After that, the [platforms that check the ID on every request](attribute-requests.md#if-a-request-returns-a-400) reject them with a `400`. On every platform, stop sending the deleted ID.

## Rules and special cases

### If the user profile is attached to a workspace

Archive every workspace that has the user profile attached, and then delete the user profile. The following steps use the [Admin API](../admin-api.md), which needs admin access. You can also archive a workspace in the Claude Console.

If the end customer stays with you, first set up a new workspace for their new user profile and move their requests to it. You can’t change a workspace’s [attached user profile](attribute-requests.md#if-a-workspace-has-a-user-profile-attached), and files and other data don’t move between workspaces. Then, follow these steps for the old user profile.

1. [List your workspaces](../../../api-reference/organization/workspaces/list.md), read every page, and look for the user profile’s ID in `user_profile_id`. On Claude Platform on AWS, list the workspaces in each AWS account and region that you use.
2. Take what you still need out of each workspace, and delete anything that you have to erase. Archiving doesn’t delete a workspace’s files or message batch results, and afterward you can’t download or delete them.
3. You can’t undo this step, and it stops all requests through the workspace. [Archive each workspace](../workspaces.md#archive-a-workspace).
4. Delete the user profile. Send the request through a workspace that isn’t archived. If the API returns a `400`, follow its message, which can give a time to wait before you retry.

After the delete, each archived workspace still shows the deleted ID in its `user_profile_id` field, and you can’t clear it.

### If a field has a value that you don’t recognize

Treat a value you don’t recognize as follows:

| Field | Treat the value as |
| --- | --- |
| `enforcement_status` | `restricted` |
| `enforcement_actions[].type` | `restriction` |
| `enforcement_actions[].reason` | `unspecified` |
| `enforcement_actions[].action` | `null` |

### If you check `updated_at` for changes

Don’t rely on `updated_at` to spot a change, because changes to `enforcement_status` and `enforcement_actions` don’t reliably update it. For what to compare instead, see [Find user profiles that have an open action](#find-user-profiles-that-have-an-open-action).

### If the enforcement fields are missing

If a response has neither `enforcement_status` nor `enforcement_actions`, check the request’s `anthropic-beta` header. The `user-profiles-2026-09-04` beta and any earlier user profiles beta leave both fields out and make the `enforcement_status[]` list filter return a `400`. Remove that beta, but keep any other betas.

With the SDK or the CLI, call `client.user_profiles` (typescript: `client.userProfiles`; csharp, go: `client.UserProfiles`; java: `client.userProfiles()`; php: `$client->userProfiles`; cli: `ant user-profiles`; rust: `client.user_profiles()`) instead of `client.beta.user_profiles` (typescript: `client.beta.userProfiles`; csharp, go: `client.Beta.UserProfiles`; java: `client.beta().userProfiles()`; php: `$client->beta->userProfiles`; cli: `ant beta:user-profiles`; rust: `client.beta().user_profiles()`). Some releases of the beta namespace add a user profiles beta to the header on their own.

### If you use Claude Platform on AWS

On [Claude Platform on AWS](../../build-with-claude/claude-platform-on-aws.md), don’t rely on the enforcement fields to report actions. A user profile there can show an open action, or it can show `unrestricted` and an empty `enforcement_actions` while one is open.
