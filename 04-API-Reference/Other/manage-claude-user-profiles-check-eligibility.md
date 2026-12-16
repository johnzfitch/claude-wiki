---
title: "Check which end customers are eligible - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/user-profiles/check-eligibility"
category: "04-API-Reference/Other"
fetched_at: "2026-12-16T06:21:17Z"
tags: ["api"]
---

# Check which end customers are eligible

Copy page



Find out which end customers meet Anthropic’s eligibility criteria for zero data retention, from criteria in writing or the eligibility list.

Copy page



Before you offer zero data retention (ZDR) to your customers (“end customers”), check which of them are eligible. End customers are eligible if they meet Anthropic’s eligibility criteria. This check applies to [certain models](manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements). On the models it covers, you must use standard data retention for end customers who aren’t eligible.

First, check your end customers against Anthropic’s criteria. One way to check is Anthropic’s eligibility list, which you match against on your own systems. Then, [separate eligible traffic](#separate-eligible-traffic) from other traffic. After you create user profiles, you also mark the eligible end customers.

## Before you begin

You need the following:

- **Accepted terms:** You get the list only after you accept the terms that cover your end customers’ traffic. Terms that you accepted earlier might not count. Look for **Platform Zero Data Retention terms** in the [Verification Portal](https://portal.anthropic.com). If you don’t see them there, ask your account team. If you signed ZDR terms outside the portal, ask your account team first, because you might have nothing new to accept. Before you accept, read [Separate eligible traffic](#separate-eligible-traffic).
- **An admin who can accept the terms:** This person must be an admin of every organization that your company has linked in the portal. Organizations on Claude Models on Google Cloud (Anthropic managed) and Claude Platform on AWS don’t count.
- **A list of your end customers:** Include the legal name and primary domain of each company.
- **To mark end customers, a user profile for each one:** See [Create user profiles and attribute requests](manage-claude-user-profiles-attribute-requests.md).
- **Credentials:** On your own machine, use [CLI sign-in](cli-sdks-libraries-cli-authentication.md). For a workload, use a [workload identity federation token](manage-claude-workload-identity-federation.md#set-up-federation) with the `workspace:developer` scope. The credential needs the [developer role or higher](manage-claude-user-profiles-attribute-requests.md#which-role-a-credential-needs).

To have Claude Code write the code for this check, run `claude update`. Then, run this prompt in the repository that builds your requests. It doesn’t work when Claude Code runs through a cloud platform or a [Claude apps gateway](../../13-Enterprise-Admin/claude-apps-gateway.md) or when telemetry is off. Don’t paste end-customer names or the list into Claude Code.

Let Claude Code write the code for the eligibility check

/claude-api customer-zdr-eligibility

claude.ai/codeWeb



## Check against the criteria

This section is for platforms whose eligibility criteria Anthropic has already approved in writing. If you don’t have approved criteria, use the list: see [Get the list](#download-the-list).

Apply your criteria to each end customer. Record the criteria, the date, and the result. When you [mark these end customers](#mark-each-eligible-end-customer), set the type to `policy`. For end customers who don’t meet the criteria, [get the list](#download-the-list) and check it too.

End customers on the list are eligible if they have a direct agreement with you. Don’t start serving any others with ZDR unless they meet criteria that Anthropic approved in writing.

## Get the list

After you accept the terms, [download each version with the API](#download-with-the-api). If you can’t use the API, your account team can send you the list as a file. Ask them for the version’s ID too.

Anthropic publishes the list as a series of versions. Each version is one complete CSV file with its own ID, which starts with `elst_`. The list is confidential under your Agreement with Anthropic: use it only to check eligibility, and share it only with the people who need to see it within your organization to do that work.

### Download the list with the API

The list requests work only on the Claude API. On a cloud platform, send them from your organization on the Claude API. If you don’t have one, ask your account team for the file.

Download the list once for each version, not once for each end customer.

Both requests need the `platform-efs-attestation-2026-11-05` beta, which you also send when you mark an end customer. For these two requests, the SDK and the CLI send it for you.

First, [find the newest version](../Endpoints/beta-user-profiles-eligibility-lists-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return.. In `policy`, send `efs_edc_20261119`, the name of the Anthropic policy that the list belongs to. You use the same name when you mark an end customer:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
client = anthropic.Anthropic()

page = client.beta.user_profiles.eligibility_lists.list(
    policy="efs_edc_20261119",
    limit=1,
)

for version in page.data:
    print(version.id, version.file.size_bytes, version.file.sha256)
```

The response holds the newest version:

```python
{
  "data": [
    {
      "type": "eligibility_list",
      "id": "elst_011CZkZEw1jJdr7oATSiWoB2",
      "policy": "efs_edc_20261119",
      "file": {
        "size_bytes": 8012345,
        "sha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"
      },
      "created_at": "2026-12-01T17:00:00Z"
    }
  ],
  "next_page": null
}
```



If this request returns a 404 error, check that you accepted the terms. Also check that the credential belongs to the organization that serves your end customers. Access can take a few minutes. If the error continues, or if the `data` list is empty, ask your account team.

Then, [download that version’s file](../Endpoints/beta-user-profiles-eligibility-lists-download.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. with the `id` from the response:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
client = anthropic.Anthropic()

file = client.beta.user_profiles.eligibility_lists.download(
    "elst_011CZkZEw1jJdr7oATSiWoB2"
)

file.write_to_file("eligibility_list.csv")
```

Before you use the file, check that its size and SHA-256 hash match `size_bytes` and `sha256`. If either value differs, download the whole file again.

Store the version’s ID with your results. You name it when you [mark the end customer](#mark-each-eligible-end-customer).

If the download returns a 404 error, find the newest version again and use its ID. Your organization can download up to 5 times a minute. Beyond that, the request returns a 429 error, so wait 60 seconds.

On either request, a 403 error means that the credential lacks the [role that these requests need](#before-you-begin). After a 503 error, try again.

## Match your end customers

The file has a header row and two columns: `legal_name` and `domains`. Semicolons separate a company’s domains, and some companies have none.

Compare the domain and legal name of each end customer with the list on your own systems. You can use your own tools or the matching script from your account team. You don’t send Anthropic the names of your end customers for this check.

| Result | Eligibility |
|----|----|
| The domain matches. | Eligible if the legal name on the list is the company that has the agreement with you. Otherwise, not eligible through the list. |
| Only the legal name matches. | Eligible after you verify that it’s the company that has the agreement with you. |
| Nothing matches. | Not eligible through the list. |

Follow these rules when you match end customers:

- Use the company’s primary domain. Ignore personal email domains, such as `gmail.com`.
- Check each legal entity separately, including subsidiaries and government agencies. A match on a parent doesn’t cover related entities unless Anthropic confirms it in writing.
- Record the list version, the date, and the result for each end customer.

A match alone doesn’t turn on ZDR. To offer ZDR to an end customer, you also [mark them as eligible](#mark-each-eligible-end-customer) and [separate their traffic](#separate-eligible-traffic). End customers don’t have to do anything.

For end customers who don’t match, [apply any criteria that Anthropic approved in writing](#if-you-check-without-the-list). Anthropic can add companies to the list, so also see [When there’s a new version](#when-theres-a-new-version).

## Separate eligible traffic

For the models that your terms cover, send requests for eligible end customers through a [workspace](manage-claude-workspaces.md) with ZDR. Send requests for end customers who aren’t eligible through a separate workspace with [30-day retention](manage-claude-api-and-data-retention.md#enable-30-day-retention-for-a-workspace).

If an eligible end customer serves Claude to their own customers, only their internal use can get ZDR. Send their other requests through the workspace with 30-day retention.

Accepting the terms in the Verification Portal turns on access to these models with ZDR for your workspaces. When access is on, it covers every workspace without 30-day retention in the organization that serves your end customers, including the Default Workspace. So set up the workspace for end customers who aren’t eligible before you send their requests to these models.

A workspace that you create for this doesn’t copy settings from your other workspaces. Before you send requests through it, check its [data residency settings](manage-claude-data-residency.md#workspace-level-restrictions) if you use US-only inference. Also check its [spend and rate limits](manage-claude-workspaces.md#setting-workspace-limits).

Where you separate these two groups depends on your platform:

- **The Claude API, Claude Platform on AWS, and Claude Models on Google Cloud (Anthropic managed):** Use a separate workspace for each group.
- **Amazon Bedrock:** Ask your account team.
- **Claude Models on Google Cloud (Google managed):** Ask your account team.
- **Microsoft Foundry:** Ask your account team.

On any cloud platform, contact your Anthropic account team before you accept the terms, because they might need to set up access first. On Amazon Bedrock, Claude Models on Google Cloud (Google managed), and Microsoft Foundry, accepting the terms doesn’t turn on access with ZDR by itself. Before you move eligible traffic to any cloud platform, wait for your Anthropic account team to confirm that access with ZDR is on.

If your own usage is in the same organization as end-customer traffic, send it through a third workspace. If you plan to adopt [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md), use a separate organization for your own usage instead. That way, you move your traffic only once.

To set up workspaces, follow these steps:

1.  1

    ### Create the workspaces

    Have an organization admin [create a workspace](manage-claude-workspaces.md#create-a-workspace) for each group of traffic. Don’t use the Default Workspace for either group, because it always follows the organization’s data retention setting.

2.  2

    ### Turn on 30-day retention

    This step is only for organizations with a [Legacy ZDR arrangement](manage-claude-api-and-data-retention.md#zero-data-retention-zdr-scope). In other organizations, workspaces have standard data retention, and accepting the terms doesn’t change that. Contact your account team to get ZDR, and then return to this step. If you aren’t sure which applies to you, check the new workspace’s setting on the [Data retention](platform-claude-com-playground.md) page in the Claude Console.

    Have an organization admin [turn on 30-day retention](manage-claude-api-and-data-retention.md#enable-30-day-retention-for-a-workspace) for the workspace that serves end customers who aren’t eligible.

3.  3

    ### Set up your workloads

    On the Claude API, give your workloads a credential for each workspace they send requests through. Use a [service account’s federated token](manage-claude-workload-identity-federation.md#service-accounts) or a [Developer API key](manage-claude-api-keys.md#scope). On Claude Models on Google Cloud (Anthropic managed) and Claude Platform on AWS, [each request names its workspace](manage-claude-workspaces.md#access-on-cloud-platforms) instead.

    If a workload serves more than one group, have it choose the workspace for each request from your eligibility results. A workload that moves to a new workspace can’t reach some resources from its old one, so check [which resources are scoped to a workspace](manage-claude-workspaces.md#api-keys-and-resource-scoping).

4.  4

    ### Test each workspace

    On the Claude API, send one request through each workspace. Until access is on, use a model that doesn’t [require data retention](manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements). Check that the [`anthropic-workspace-id` response header](manage-claude-workspaces.md#identify-the-workspace-behind-an-api-response) matches that workspace’s ID.

### Check that access is on

Before you move eligible traffic, check your setup:

1.  Have an organization admin open the [Data retention](platform-claude-com-playground.md) page in the Claude Console. If the page has a dropdown menu at the top, select each workspace there.
2.  Confirm that the workspace for end customers who aren’t eligible has standard data retention, and that the one for eligible end customers doesn’t. A wrong setting doesn’t return an error.
3.  Send one request through the workspace for eligible end customers to a model that your terms cover. Until access is on, the request returns a `404` or `400` error. For the `400` error, see [Model-specific data retention requirements](manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements).

Don’t turn on 30-day retention in that workspace to clear the error. If the error continues, or if that workspace has standard data retention, contact your account team. On Amazon Bedrock, Claude Models on Google Cloud (Google managed), and Microsoft Foundry, ask your account team how to check.

When access is on, move eligible traffic to the workspace for eligible end customers. Don’t tell an end customer that ZDR applies until access is on and you’ve recorded that they’re eligible, marked them, and moved their traffic.

## Mark each eligible end customer

To offer ZDR to an end customer, mark them as eligible on their user profile. A mark covers only the end customer you checked, so don’t reuse a user profile. A mark doesn’t move traffic, so you still need [separate workspaces](#separate-eligible-traffic).

By marking end customers, you tell Anthropic that you established their eligibility as your terms require. If your terms require records, you also tell Anthropic that you hold them, and Anthropic might audit them. Before you [remove a mark](#remove-a-mark), stop sending that end customer’s requests with ZDR.

[Update the user profile](../Endpoints/http-beta-user-profiles-update.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. with `POST /v1/user_profiles/{id}`. In `policy_attestations`, set `efs_edc_20261119` to `{"type": "list", "eligibility_list_id": "elst_..."}`, with the ID of the version you matched against. Other keys in `policy_attestations` stay as they are.

For an end customer who meets criteria that Anthropic approved in writing, set `efs_edc_20261119` to `{"type": "policy"}` instead.

Use your own user profile ID in place of the one in the sample. If you send the `list` value, also use your own version ID. In the `anthropic-beta` header, send the `platform-efs-attestation-2026-11-05` beta and no beta whose name starts with `user-profiles-`. In the SDK and the CLI, call the beta method and pass the beta yourself:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
client = anthropic.Anthropic()

profile = client.beta.user_profiles.update(
    "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    policy_attestations={
        "efs_edc_20261119": {
            "type": "list",
            "eligibility_list_id": "elst_011CZkZEw1jJdr7oATSiWoB2",
        },
    },
    betas=["platform-efs-attestation-2026-11-05"],
)

print(profile.policy_attestations)
```

The response shows the mark in `policy_attestations`. To read it later, retrieve the user profile with the same beta header. If the update fails, check the status:

| Status | What it means |
|----|----|
| `400` | The beta header is missing, the ID isn’t a published version or is a [retired one](#when-theres-a-new-version), or your organization doesn’t have access to the list. Or, you sent the `policy` value, but your organization has to name a list version. A test organization also gets a `400`. |
| `403` | The credential lacks the role, or your organization can’t mark end customers. For the second case, check the same things as for a [404 error on the list](#download-with-the-api). |
| `503` | Anthropic couldn’t check your access. Try again. |

Then, [send the user profile’s ID](manage-claude-user-profiles-attribute-requests.md#attribute-each-request) on each request for this end customer.

## Rules and special cases

### If your end users can’t prompt the model

End users are the people outside your company who use your product or service. If your end users can’t prompt the model, ask your account team how this check applies to you and how to separate that traffic.

### When there’s a new version

Anthropic can add companies to the list and remove them, and each change is a new version. To find out whether there is one, repeat the first request in [Download the list with the API](#download-with-the-api). Then, compare the ID with the one you hold. When the ID changes, download the new file and use it for end customers you haven’t marked yet.

Anthropic can also retire a version. If you send a retired version’s ID to mark an end customer, the request returns a `400` error. Match the end customer against the newest version and mark them with that version’s ID.

A new or retired version doesn’t change the marks you already made, so you don’t need to send them again. An end customer who was eligible when you first served them with ZDR stays eligible unless Anthropic tells you otherwise. This holds even if they come off the list. If the end customer should no longer have ZDR, [remove their mark](#remove-a-mark).

### If you need to remove a mark

First, stop sending that end customer’s requests with ZDR. Removing the mark doesn’t do this for you. Then, update the user profile with the same beta that you used to [mark the end customer](#mark-each-eligible-end-customer), and set `efs_edc_20261119` to `null`:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
client = anthropic.Anthropic()

profile = client.beta.user_profiles.update(
    "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    policy_attestations={"efs_edc_20261119": None},
    betas=["platform-efs-attestation-2026-11-05"],
)

print(profile.policy_attestations)
```

The response no longer shows `efs_edc_20261119` in `policy_attestations`.
