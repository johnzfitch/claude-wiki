---
title: "Read Claude Academy enrollments with the Admin API - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/academy-enrollments"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:28:37Z"
tags: ["api"]
---

# Read Claude Academy enrollments with the Admin API

List which members of your Claude Enterprise organization took which Claude Academy courses. Read what changed since your last run.

[Claude Academy](https://academy.claude.com) is Anthropic’s site of courses on using Claude. An enrollment is one member’s record in one course. The Admin API lists your organization’s enrollments, so that your own systems can show who took which course and who completed it.

## When to use the enrollments endpoint

Use the enrollments endpoint when you:

- Want your learning management system to show the Claude Academy courses that members completed
- Want to match completed courses with your own list of teams or departments
- Want to recognize members who earn a badge

To see your organization’s report without writing code, [find **Org reports** in Claude Academy](https://academy.claude.com/help/faq#org-reports-access).

The enrollments endpoint is available only to Claude Enterprise organizations. It isn’t available to those with HIPAA readiness enabled.

## Before you begin

You need:

- **An Enterprise Admin API key** with the [`read:academy` scope](manage-claude-enterprise-admin-api-key-scopes.md#admin-api-claude-academy-enrollments). Ask your organization’s [primary owner](manage-claude-user-management.md#organization-roles) to [create one in claude.ai](manage-claude-admin-api-keys.md#create-a-key-for-a-claude-enterprise-organization). You can’t add the scope to an existing key, and the key reads only the organization that it’s created in.
- **The latest SDK or `ant` CLI**, if you use one. See [Client SDKs](cli-sdks-libraries-overview.md#client-sdks) or [CLI installation](cli-sdks-libraries-cli-quickstart.md#installation).

Anyone who has the key can read your members’ email addresses and course records, so store it in a secrets manager. The samples read it from the `ANTHROPIC_API_KEY` environment variable.

## List enrollments

This request lists enrollments, starting with the one that changed longest ago. In this order, your next run can start at the last enrollment that you read, and [read only what changed](#read-changes):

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

enrollments = client.organization.academy.enrollments.list(
    order_by="updated_at", order="asc", limit=1000
)

# Automatically fetches more pages as needed, so `limit` sets the page size, not the total.
for enrollment in enrollments:
    if enrollment.actor.type == "user_actor":
        print(
            f"{enrollment.actor.user_id}: {enrollment.course_id} "
            f"({enrollment.status.type}, {enrollment.updated_at.isoformat()})"
        )
```

Response



```python
{
  "data": [
    {
      "type": "academy_enrollment",
      "id": "acen_01HXYZABCDEFGH",
      "actor": {
        "type": "user_actor",
        "user_id": "user_01J3K4L5M6N7P8",
        "email_address": "sam@example.com"
      },
      "course_id": "acco_tk9do23ky8ac",
      "course_title": "Claude Code 101",
      "status": {
        "type": "completed",
        "completed_at": "2026-10-08T18:04:00Z"
      },
      "created_at": "2026-10-03T16:20:00Z",
      "updated_at": "2026-10-08T18:04:10.250000Z",
      "badge_issued_at": "2026-10-08T18:04:10Z"
    }
  ],
  "next_page": null
}
```

For what each field holds, see [Enrollment fields](manage-claude-academy-enrollments-fields-and-rules.md#fields). Anthropic can add types of actor, so check that `actor.type` is `user_actor` before you read the actor’s other fields.

If `data` is empty, no enrollments [count toward your organization](manage-claude-academy-enrollments-fields-and-rules.md#listed-enrollments).

## Check completions and badges

In each enrollment, check what you want to know:

- **Whether the member completed the course:** Check that `status.type` is `completed`. Don’t check the badge instead, because some courses have no badge, and a badge can be deleted or revoked.
- **Whether and when the member got the course’s badge:** Read `badge_issued_at`.

## Read only what changed

On each later run, filter by the largest `updated_at` that you’ve read so far. This request lists the enrollments that changed since then:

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

last_updated_at = "2026-10-08T18:04:10.250000Z"

enrollments = client.organization.academy.enrollments.list(
    updated_at_gte=last_updated_at,
    order_by="updated_at",
    order="asc",
    limit=1000,
)

# Automatically fetches more pages as needed, so `limit` sets the page size, not the total.
for enrollment in enrollments:
    if enrollment.actor.type == "user_actor":
        print(
            f"{enrollment.actor.user_id}: {enrollment.course_id} "
            f"({enrollment.status.type}, {enrollment.updated_at.isoformat()})"
        )
```

An enrollment keeps its `id` when it changes, so you can match it with what you read before.

The filter has these limits:

- It can also return enrollments that haven’t changed.
- It doesn’t report an enrollment that leaves the list, such as when a member leaves your organization or deletes their Claude Academy data.
- It might not return an enrollment when its member rejoins your organization, or when an email address or a course title changes.

[PreviousTroubleshoot the Plugins API](manage-claude-plugins-api-troubleshooting.md)[NextFields and rules](manage-claude-academy-enrollments-fields-and-rules.md)
