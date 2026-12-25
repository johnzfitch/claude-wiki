---
title: "Check which end customers are eligible - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/user-profiles/check-eligibility"
category: "04-API-Reference/Other"
fetched_at: "2026-12-23T06:26:17Z"
tags: ["api"]
---

2.  [User profiles](manage-claude-user-profiles.md)

# Check which end customers are eligible

Find out which end customers meet Anthropic’s eligibility criteria for zero data retention, from criteria in writing or the eligibility list.

Before you [offer zero data retention (ZDR)](manage-claude-user-profiles-offer-zero-data-retention.md) to your customers (“end customers”), check which of them are eligible. End customers are eligible if they have a direct agreement with you and meet Anthropic’s eligibility criteria. This check applies to [certain models](manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements). On the models it covers, you must use standard data retention for end customers who aren’t eligible.

If Anthropic told you that your end customers apply to Anthropic directly, follow [Let end customers apply for zero data retention](manage-claude-user-profiles-end-customer-applications.md) instead.

First, check your end customers against Anthropic’s criteria. One way is to match them against Anthropic’s eligibility list on your own systems. Then, [separate eligible traffic](#separate-eligible-traffic) from other traffic. After you create user profiles, you also mark the eligible end customers.

Complete the steps on this page before you offer an end customer ZDR on these models. If Anthropic has given you a later date for a specific model, complete them for that model by that date instead. You might need to accept the terms before that date.

## Before you begin

You need the following:

- **[Legacy ZDR](manage-claude-api-and-data-retention.md#zero-data-retention-zdr-scope), if you separate traffic by workspace:** If you don’t have it or aren’t sure, see [If you don’t have Legacy ZDR](#without-legacy-zdr).
- **Accepted terms:** You get the list only after your company accepts the **Platform Zero Data Retention terms**. See [Accept the terms](#accept-the-terms).
- **A list of your end customers:** Include the legal name and primary domain of each company.
- **A user profile for each end customer you mark:** See [Create user profiles and attribute requests](manage-claude-user-profiles-attribute-requests.md).
- **Credentials:** On your own machine, use [CLI sign-in](cli-sdks-libraries-cli-authentication.md). For a workload, use a [Workload Identity Federation token](manage-claude-workload-identity-federation.md#set-up-federation) with the `workspace:developer` scope. The credential needs the [developer role or higher](manage-claude-user-profiles-attribute-requests.md#which-role-a-credential-needs).

To have Claude Code write the code for this check, run `claude update`. Then, run this prompt in the repository that builds your requests. It doesn’t work when Claude Code runs through a cloud platform or a [Claude apps gateway](../../13-Enterprise-Admin/claude-apps-gateway.md) or when telemetry is off. Don’t paste end-customer names or the list into Claude Code.

/claude-api customer-zdr-eligibility

claude.ai/codeWeb



### Accept the terms

Accepting the **Platform Zero Data Retention terms** too early can give ZDR to end customers who aren’t eligible. Before you accept, read [Separate eligible traffic](#separate-eligible-traffic).

An admin of the organization that creates your user profiles accepts the terms under **Programs** in the Verification Portal. How to open the portal depends on where that organization is:

- **The Claude API:** Sign in to the [Verification Portal](https://portal.anthropic.com/programs/platform-terms) and select the organization. If you use Amazon Bedrock, [start in AWS](manage-claude-user-profiles-offer-zero-data-retention.md#set-up-zdr) instead.
- **Claude Platform on AWS:** [Sign in to the Claude Console from AWS](../Guides/build-with-claude-claude-platform-on-aws.md#signing-in) with the **Admin** role. Then, on the [Grants or Programs](https://platform.claude.com/settings/grants) page, click **Open Verification Portal**.
- **Claude Models on Google Cloud (Anthropic managed):** [Open the Claude Console from Google Cloud](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#using-the-claude-console). Then, on the [Grants or Programs](https://platform.claude.com/settings/grants) page, click **Open Verification Portal**.

If you offer ZDR from more than one organization, separate the traffic in all of them before you accept. Accepting in one linked organization can also turn on ZDR in the others. Accept in each unless [your organizations are linked](#linked-organizations).

Ask your account team before you continue in these cases:

- You accepted ZDR terms earlier or have only [non-promptable offerings](#if-your-end-users-cant-prompt-the-model). You might not need these terms.
- The portal doesn’t show the terms. On Claude Models on Google Cloud (Google managed), you might first need to [link a project](manage-claude-user-profiles-verification-portal.md#link-an-aws-account-or-google-cloud-project) for **Customer use**. Ask which project to link and see [Keep ZDR off a Google Cloud project](#keep-zdr-off-a-google-cloud-project).
- The portal offers to link your organization to another one. You can’t undo a link yourself.

## Check against the criteria

If Anthropic has approved your eligibility criteria in writing, apply them to each end customer. Otherwise, [get the list](#download-the-list).

Record the criteria, the date, and the result. When you [mark end customers who meet the criteria](#mark-each-eligible-end-customer), set the type to `policy`. For the others, [check the list](#download-the-list) too.

End customers on the list are eligible if they have a direct agreement with you. So are others with that agreement who meet criteria that Anthropic approved in writing. Don’t start serving anyone else with ZDR.

## Get the list

Anthropic publishes the list as a series of versions. Each version is one complete CSV file with its own ID, which starts with `elst_`. The list is confidential under your Agreement with Anthropic: use it only to check eligibility, and share it only with the people who need to see it within your organization to do that work.

[Download each version with the API](#download-with-the-api). If you can’t use the API, your account team can send you the list as a file. Ask them for the version’s ID too.

### Download the list with the API

The list requests work only on the Claude API. On a cloud platform, send them from your organization on the Claude API.

Download the list once for each version, not once for each end customer.

Getting the list takes two requests. Both need the `platform-efs-attestation-2026-11-05` beta, which the SDK and the CLI send for you.

First, [find the newest version](../Endpoints/beta-user-profiles-eligibility-lists-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. of the list for the `efs_edc_20261119` policy:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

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

If your end customers [apply to Anthropic directly](manage-claude-user-profiles-end-customer-applications.md), you don’t get the list, so the 404 error is expected.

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

Rust

LanguagePython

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

If the download returns a 404 error, find the newest version again and use its ID. Your organization can download up to five times a minute. Beyond that, the request returns a 429 error, so wait 60 seconds.

On either request, a 403 error means that the credential lacks the [role that these requests need](#before-you-begin). After a 503 error, try again.

## Match your end customers

The file has a header row and two columns: `legal_name` and `domains`. Semicolons separate a company’s domains, and some companies have none.

Compare the domain and legal name of each end customer with the list on your own systems. You can use your own tools or the matching script from your account team. You don’t send Anthropic the names of your end customers for this check.

| Result | Eligibility |
|----|----|
| The domain matches. | Eligible if the legal name on the list is the company that has the agreement with you. Otherwise, not eligible through the list. |
| Only the legal name matches. | Eligible after you verify that it’s the company that has the agreement with you. |
| Nothing matches. | Not eligible through the list. |

When you match end customers against the list, follow these rules:

- Use the company’s primary domain. Ignore personal email domains, such as `gmail.com`.
- Check each legal entity separately, including subsidiaries and government agencies. A match on a parent doesn’t cover related entities unless Anthropic confirms it in writing.
- Record the list version’s ID, the date, and the result for each end customer. You need the ID to [mark each eligible end customer](#mark-each-eligible-end-customer).

A match alone doesn’t turn on ZDR. To offer ZDR to an end customer, you also [mark them as eligible](#mark-each-eligible-end-customer) and [separate their traffic](#separate-eligible-traffic). End customers don’t have to do anything.

For end customers who don’t match, [apply any criteria that Anthropic approved in writing](#if-you-check-without-the-list). The list changes, so check them again [when there’s a new version](#when-theres-a-new-version).

## Separate eligible traffic

For the models that your terms cover, split traffic into two groups:

- Send requests for **eligible end customers** through a [workspace](manage-claude-workspaces.md) with ZDR.
- Send requests for **end customers who aren’t eligible** through a separate workspace with [30-day retention](manage-claude-api-and-data-retention.md#enable-30-day-retention-for-a-workspace).

If an eligible end customer serves Claude to their own customers, only their internal use can get ZDR. Send their other requests through the workspace with 30-day retention.

How you separate the groups depends on the platform:

- **The Claude API, Claude Platform on AWS, and Claude Models on Google Cloud (Anthropic managed):** Use a separate workspace for each group.
- **Amazon Bedrock:** Use a separate AWS account for each group, and send your Anthropic account team each group’s account IDs.
- **Claude Models on Google Cloud (Google managed):** Use a separate Google Cloud project for each group, and send your Anthropic account team each group’s project numbers, saying which group each one serves.
- **Microsoft Foundry:** Use a separate Azure subscription for each group, with eligible end customers in one that [has Legacy ZDR](manage-claude-microsoft-foundry-data-handling.md#legacy-zero-data-retention). Send your Anthropic account team each group’s subscription IDs.

Keep your own usage in a third workspace, account, project, or subscription. If you plan to adopt [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md), use a [separate organization](https://support.claude.com/en/articles/9796807-create-and-manage-workspaces-in-the-claude-console#h_816b6c2559) for your own usage instead, so you move your traffic only once. Plan that organization’s setup with your account team before you create it, because a new organization might start without Legacy ZDR.

With [Legacy ZDR](manage-claude-api-and-data-retention.md#zero-data-retention-zdr-scope), accepting the terms in the Verification Portal gives your workspaces access with ZDR to the models that your terms cover.



When access is on, it covers every workspace without 30-day retention in the organization that serves your end customers, including the Default Workspace. So set up the workspace for end customers who aren’t eligible before you send their requests to these models.

On any cloud platform, contact your Anthropic account team before you accept the terms, because they might need to set up access first. Until they confirm that ZDR is on there, don’t rely on it or move eligible traffic to that platform.

On Amazon Bedrock, Claude Models on Google Cloud (Google managed), and Microsoft Foundry, ZDR can cover the whole account, project, or subscription. It can turn on any time after you accept the terms. If end customers who aren’t eligible already use these models there, move their traffic before you accept or right away if you already accepted. For a model with a later date from Anthropic, you can move that model’s traffic by that date instead. On Amazon Bedrock, you might also have to opt in at AWS after you accept (see [Set up ZDR for your end customers](manage-claude-user-profiles-offer-zero-data-retention.md#set-up-zdr)).

### Keep ZDR off a Google Cloud project

On Claude Models on Google Cloud (Google managed), ZDR can cover every project that’s linked to your company, including projects that you or Anthropic link after you accept the terms. ZDR might also reach models that your terms don’t cover, and a project’s data retention setting in Google Cloud might not prevent it. You can’t undo ZDR there, and your account team might not be able to either.

So, use a new project for requests that shouldn’t get ZDR, such as when end customers who aren’t eligible use the models that your terms cover. Set it up to meet the [30-day data retention requirement](manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements) of the models that it uses. Ask your Anthropic account team to keep ZDR off that project, and don’t [link it in the Verification Portal](manage-claude-user-profiles-verification-portal.md#link-an-aws-account-or-google-cloud-project) until they confirm.

Before you accept the terms, you can instead ask your account team to keep ZDR off a linked project that these requests use. The whole project then has to meet the same retention requirement. Wait for their confirmation before you accept.

### Set up the workspaces

To set up the workspaces on the Claude API, Claude Platform on AWS, and Claude Models on Google Cloud (Anthropic managed), follow these steps:

1.  1

    ### Create the workspaces

    Have an organization admin [create a workspace](manage-claude-workspaces.md#create-a-workspace) for each group of traffic. Don’t use the Default Workspace for either group. On the Claude API, every user whose organization role allows API access can use the Default Workspace.

    A new workspace doesn’t copy other workspaces’ settings. Before you use it, check its [spend and rate limits](manage-claude-workspaces.md#setting-workspace-limits) and, if you use US-only inference, its [data residency settings](manage-claude-data-residency.md#workspace-level-restrictions). If you signed ZDR terms outside the portal, ask your account team before you send traffic through a new workspace.

2.  2

    ### Turn on 30-day retention

    
    If your [Business Associate Agreement (BAA)](../../15-Claude-AI-Features/covered-models-under-a-business-associate-agreement-baa-claude-help-center.md) covers protected health information (PHI) only when you use ZDR, don’t send PHI through a workspace with 30-day retention.

    Have an organization admin [turn on 30-day retention](manage-claude-api-and-data-retention.md#enable-30-day-retention-for-a-workspace) for the workspace for end customers who aren’t eligible.

    To use PHI with a model that [requires 30-day retention](manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements), ask your account team about a separate [HIPAA-ready organization](manage-claude-api-and-data-retention.md#hipaa-readiness). Don’t send PHI until they confirm it’s ready.

3.  3

    ### Set up workloads

    On the Claude API, give your workloads a credential for each workspace they use, such as a [service account’s federated token](manage-claude-workload-identity-federation.md#service-accounts). On Claude Models on Google Cloud (Anthropic managed) and Claude Platform on AWS, [each request names its workspace](manage-claude-workspaces.md#access-on-cloud-platforms) instead.

    If a workload serves more than one group, have it choose each request’s workspace from your eligibility results. A workload that changes workspaces can’t reach some resources from its old one, so check [which resources are scoped to a workspace](manage-claude-workspaces.md#api-keys-and-resource-scoping).

4.  4

    ### Test each workspace

    On the Claude API, send one request through each workspace. Until access is on, use a model that doesn’t [require data retention](manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements). Check that the [`anthropic-workspace-id` response header](manage-claude-workspaces.md#identify-the-workspace-behind-an-api-response) matches the workspace’s ID.

### Check that access is on

Before you move eligible traffic, check your setup. On Amazon Bedrock, Claude Models on Google Cloud (Google managed), and Microsoft Foundry, your Anthropic account team confirms that access is on. On the other platforms, confirm the retention settings and send a test request:

1.  1

    ### Confirm the retention settings

    Have an organization admin open the [Data retention](platform-claude-com-playground.md) page in the Claude Console. If the page has a dropdown menu at the top, select each workspace there.

    Confirm that the workspace for end customers who aren’t eligible has standard (30-day) data retention and that the one for eligible end customers doesn’t. A wrong setting doesn’t return an error.

2.  2

    ### Send a test request

    Send one request through the workspace for eligible end customers to a model that your terms cover. Until access is on, the request returns a `404` or the `400` error in [Model-specific data retention requirements](manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements). Don’t turn on 30-day retention in that workspace to clear the error.

If the error continues or that workspace has standard data retention, contact your account team.

When access is on, [mark eligible end customers](#mark-each-eligible-end-customer) and then move their traffic to the workspace with ZDR. Don’t tell end customers that ZDR applies until access is on and you’ve recorded that they’re eligible, marked them, and moved their traffic.

## Mark each eligible end customer

To offer ZDR to an end customer, mark them as eligible on their user profile. A mark covers only the end customer you checked, so don’t reuse their user profile for anyone else.

By marking end customers, you tell Anthropic that you established their eligibility as your terms require. If your terms require records, you also tell Anthropic that you hold them, and Anthropic might audit them.

[Update the user profile](../Endpoints/http-beta-user-profiles-update.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. with `POST /v1/user_profiles/{id}`. In `policy_attestations`, set `efs_edc_20261119` to `{"type": "list", "eligibility_list_id": "elst_..."}`, with the ID of the version you matched against. Other keys in `policy_attestations` stay as they are.

For an end customer who meets criteria that Anthropic approved in writing, set `efs_edc_20261119` to `{"type": "policy"}` instead.

In the sample, replace both IDs with your own. In the `anthropic-beta` header, send the `platform-efs-attestation-2026-11-05` beta and no beta whose name starts with `user-profiles-`. In the SDK and the CLI, call the beta method and pass the beta yourself:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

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

The response shows the mark in `policy_attestations`. To read it later, retrieve the user profile with the same beta header.

Then, [send the user profile’s ID](manage-claude-user-profiles-attribute-requests.md#attribute-each-request) on each request for this end customer.

If the update fails, check the status:

| Status | What it means |
|----|----|
| `400` | The beta header is missing. |
| `400` | The `elst_` ID isn’t a published version, or it’s a [retired version](#when-theres-a-new-version). |
| `400` | Your organization doesn’t have access to the list. |
| `400` | You sent the `policy` value, but your organization has to name a list version. |
| `403` | The credential lacks the [role it needs](manage-claude-user-profiles-attribute-requests.md#which-role-a-credential-needs). |
| `403` | Your organization can’t mark end customers. Check the same things as for a [404 error on the list](#download-with-the-api). |
| `503` | Anthropic couldn’t check your access. Try again. |

## Rules and special cases

### If you don’t have Legacy ZDR

To see whether you have Legacy ZDR, check a new workspace’s setting on the [Data retention](platform-claude-com-playground.md) page. Without Legacy ZDR, your workspaces have standard data retention, which accepting the terms alone doesn’t change. Ask your account team about getting Legacy ZDR before you separate traffic.

### If your organizations are linked

For organizations that are linked in the portal, accept the terms once in one that’s on the Claude API. That covers every linked organization that isn’t [HIPAA-ready](manage-claude-api-and-data-retention.md#hipaa-readiness) and is set to [**Customer use**](manage-claude-enterprise-frontier-safeguards-setup-console.md#accept-the-terms-steps). For an organization on a cloud platform, ask your account team to check that setting.

The person who accepts must be an admin of each linked organization, except those on Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), or Microsoft Foundry.

### If your end users can’t direct or prompt the model

End users are the people outside your company who use your product or service. If they can’t direct or prompt the model, [classify each offering](manage-claude-user-profiles-promptable-offerings.md#classify-an-offering) in your product. If your account team confirms that you have only non-promptable offerings, you don’t need the Platform Zero Data Retention terms for those offerings. Also, ask your account team how this check applies, how to separate traffic, and how many user profiles you need.

### When there’s a new version

Anthropic can add companies to the list and remove them, and each change is a new version. To find out whether there is one, repeat the first request in [Download the list with the API](#download-with-the-api). Then, compare the ID with the one you hold. When the ID changes, download the new file and use it for end customers you haven’t marked yet.

Anthropic can also retire a version. If you send a retired version’s ID to mark an end customer, the request returns a `400` error. Match the end customer against the newest version and mark them with that version’s ID.

A new or retired version doesn’t change the marks you already made, so you don’t need to send them again. An end customer who was eligible when you first served them with ZDR stays eligible, even if they come off the list. That holds unless Anthropic tells you otherwise. For Claude Opus 5.6, an end customer must be eligible when you first serve them with ZDR on or after February 1, 2027.

To end ZDR for an end customer, stop sending their requests with ZDR. [Remove their mark](#remove-a-mark) only if they don’t also [have Enterprise Frontier Safeguards through you](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md#customers-with-zdr).

### If you replace a user profile

An end customer’s user profile shouldn’t change. If you need to change it, don’t change it more than once in any 30-day period. [Mark the new user profile](#mark-each-eligible-end-customer) before you send its ID.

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

Rust

LanguagePython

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

[PreviousOffer zero data retention](manage-claude-user-profiles-offer-zero-data-retention.md)[NextEnd-customer applications](manage-claude-user-profiles-end-customer-applications.md)
