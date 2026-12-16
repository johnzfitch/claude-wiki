---
title: "Send an end customer a link to the Verification Portal - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/user-profiles-verification-portal"
category: "04-API-Reference/Other"
fetched_at: "2026-12-16T06:21:43Z"
tags: ["api"]
---

# Send an end customer a link to the Verification Portal

Copy page



Send an end customer a Verification Portal link so a program they’re approved for, such as the Cyber Verification Program, can apply through your platform.

Copy page



Anthropic runs programs that give approved organizations more access. For example, the [Cyber Verification Program](https://support.claude.com/en/articles/14604842) lets vetted security teams work with reduced cyber safeguards. An end customer can use a program through your platform if their own organization is approved. You create an enrollment link for their user profile and give it to them. They then link the user profile to their own Anthropic organization in the Verification Portal, where organizations apply to programs. On some cloud platforms, you also have to [link your cloud accounts](#link-an-aws-account-or-google-cloud-project).

[User profiles](manage-claude-user-profiles.md) let Anthropic tell each end customer’s traffic apart from your own and from your other end customers’ traffic. A restriction or a ban can then apply to one user profile. You send a user profile’s ID on every request you make for its end customer. The user profile must exist before you can create a link for it. To create one, see [Create user profiles and attribute requests](manage-claude-user-profiles-attribute-requests.md).

You can skip creating an enrollment link if none of your end customers needs an Anthropic program through your platform. You can also skip it if creating enrollment links isn’t enabled for your organization.

## Create the link

To create an enrollment link for a user profile, call [`POST /v1/user_profiles/{id}/action_urls`](../Endpoints/user-profiles-action-urls-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. with the user profile’s ID in the path. In the request body, set `action.type` to `enroll_end_user`.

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

action_url = client.user_profiles.action_urls.create(
    "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    action={"type": "enroll_end_user"},
)

print(action_url.url)
```

The response contains the link and the time it stops working:

```python
{
  "type": "user_profile_action_url",
  "url": "https://portal.anthropic.com/enroll?enrollment_token=...",
  "expires_at": "2026-03-15T11:00:00Z"
}
```



The link works until the time in `expires_at`, about an hour after you create it. Create it when the end customer asks for it, such as when they click a button in your product. Don’t create it ahead of time and send it in an email they might read later. They can open the link more than once until it expires. If it has expired, create a new one: each call returns a fresh link. Creating a new link doesn’t cancel earlier ones.

Anyone who has the link can use it until it expires, so give it only to the end customer it’s for. Send it to an admin or owner of the end customer’s Anthropic organization, because only an admin or owner can link a user profile. Don’t parse the URL or build one yourself. Its format can change.

The call returns a `404` if creating enrollment links isn’t enabled for your organization. That’s the same status as for a user profile ID it can’t find, so check the ID first.

If you’re using Claude Platform on AWS, create the link with `POST /v1/user_profiles/{id}/enrollment_url` instead, and send the `anthropic-beta: user-profiles-2026-08-18` header. That request takes no body, and the response has the same `url` and `expires_at` fields. In the SDK and the CLI, that call is in the beta namespace: `client.beta.user_profiles.create_enrollment_url()`.

If you use a Microsoft Foundry deployment hosted on Anthropic, create the link from the Claude API organization that created the user profile. `POST /v1/user_profiles/{id}/action_urls` is not available on Microsoft Foundry.

## What the end customer sees

The link opens Anthropic’s Verification Portal at `portal.anthropic.com`. After the end customer logs in, the portal shows them the name of your Anthropic organization and the user profile’s ID.

1.  1

    ### Log in

    The end customer logs in with an Anthropic account. If they don’t already have one for the Claude Console or claude.ai, they create one at this step. The portal keeps its own login session, separate from the Claude Console and claude.ai. If they belong to more than one organization, they pick the one to link.

2.  2

    ### Link the user profile

    The portal shows a card titled **Link your partner profile**. It names your platform, the user profile’s ID, the end customer’s organization, and when the invitation expires. The end customer selects **Link profile** to accept or **Skip for now** to continue to the portal without linking.

    Only an admin or owner of the organization can link a user profile. Anyone else sees **Admin access needed** and can’t link it. They can switch to an organization where they are an admin or owner. Otherwise, tell the end customer that an admin or owner of their Anthropic organization has to open the link.

3.  3

    ### See the confirmation

    The portal confirms with **Profile linked**. The end customer stays in the portal, where they can view the programs available to their organization and apply for them.

If the link expires before an admin or owner opens it and logs in, the portal shows **This invitation has expired**. It also tells them to ask you for a new one.

A user profile links to one organization. If it’s already linked to a different one, the portal says **This partner profile is already linked to a different organization** and doesn’t link it. An admin or owner of the organization it’s linked to can unlink it under **Linked accounts** in the portal. After that, create a new link and send it to the end customer.

## After the end customer links the user profile

The portal doesn’t send the end customer back to your product, and Anthropic doesn’t tell you that the user profile was linked. Tell the end customer in your own interface to return when they have finished.

Linking doesn’t approve anything by itself. It connects the user profile to the end customer’s organization. Programs the organization is approved for then apply to requests that carry the user profile’s ID. The exception is Cyber Verification Program access levels. The end customer turns them on for each linked user profile on the program’s page in the portal. A level applies only where Anthropic allows it for your platform. The user profile has no field that says it is linked.

To see which programs apply to a user profile, [retrieve the user profile](../Endpoints/user-profiles-retrieve.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. and read `programs`. It has a key for each program, such as `cyber`, and every user profile has every key. Each key’s value is one of the following:

- `null`: Anthropic has no status to report for that program. Every key is `null` if Anthropic hasn’t enabled programs for your organization.
- An object: Its `status` is `active` when the program applies to the user profile, otherwise `pending` or `rejected`.

The end customer can see the linked user profile under **Linked accounts** in the portal.

## Link an AWS account or Google Cloud project

If you send user profile IDs to Claude Models on Google Cloud (Google managed) or Amazon Bedrock, you have to link your cloud accounts too. If an account or project isn’t linked, Anthropic can’t tie the user profile IDs on its requests to your user profiles. The [programs that apply to a user profile](#after-the-end-customer-links-the-profile) don’t take effect on those requests. What you link depends on the platform:

- **Claude Models on Google Cloud (Google managed):** Link each Google Cloud project that sends requests with user profile IDs to this platform. You don’t need to link a project you use only for your own usage.
- **Amazon Bedrock:** Link each AWS account that sends requests with user profile IDs to this platform. You don’t need to link an account you use only for your own usage.



You can’t unlink an account or project yourself, so pick the organization carefully before you link anything to it.

Linking an account or project has these steps:

1.  An admin or owner of the organization that creates your user profiles goes to **Linked accounts** in Anthropic’s Verification Portal at `portal.anthropic.com`. There, they start linking the account or project.
2.  Someone who can manage IAM in the AWS account or Google Cloud project follows the instructions that the portal provides.
3.  An admin or owner of the organization that creates your user profiles completes the verification in the portal. The link is complete when the portal shows the account or project as **Linked**.

## Next steps

For each field that a retrieved user profile contains, see the [Retrieve a user profile](../Endpoints/user-profiles-retrieve.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. reference.

To create user profiles and send their IDs on your requests, see [Create user profiles and attribute requests](manage-claude-user-profiles-attribute-requests.md). To keep them current, see [Manage user profiles](manage-claude-user-profiles-manage-profiles.md). On a cloud platform, see [Use user profiles on a cloud platform](manage-claude-user-profiles-platforms.md).
