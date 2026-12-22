---
title: "Claude Tag Bundles - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/claude-tag-api/bundles"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:28:10Z"
tags: ["api"]
---

**Beta**The Claude Tag API is available to Claude Enterprise organizations only.

1.  [Admin](manage-claude-administering-claude.md)
2.  [Claude Tag API](manage-claude-claude-tag-api.md)

# Claude Tag Bundles

Find Bundles, attach them to Slack channels or workspaces, change their instructions, and detach them.

A Bundle is a named set of access, such as connectors, repositories, plugins, credentials, and domains, with optional instructions for Claude. Attach a Bundle to a Slack channel or workspace so that Claude can work with a team’s tools there.

## When to use Bundles

Use Bundles when you:

- Want Claude to have the same access in several channels or across a workspace
- Grant teams their tools from a pipeline
- Need to take back access that you gave a channel or workspace
- Need to update the instructions for a set of tools

To give instructions to one channel or workspace instead, [change Claude Tag settings](manage-claude-claude-tag-api-settings.md). If you already use Terraform, [manage Claude Tag with Terraform](manage-claude-claude-tag-api-terraform.md).

## How Bundles work

If you attach a Bundle named Support tools to your support channel, Claude can use it in that channel. If you attach it to the workspace, Claude can use it across the workspace, in public and private channels. Each attachment is called a Bundle target.

Organization owners and Claude Tag admins can [create a Bundle in claude.ai](https://claude.com/docs/claude-tag/admins/add-connections#create-a-bundle). They can delete one only there.

With the API, you attach or detach a Bundle. You can also change parts of it, including the following:

- [Instructions for Claude](#instructions)
- [GitHub repositories](manage-claude-claude-tag-bundle-repositories.md)
- [Plugins that a Bundle loads](manage-claude-claude-tag-bundle-plugins.md)

## Before you begin

In addition to the [Claude Tag API prerequisites](manage-claude-claude-tag-api.md#prerequisites), you need the following:

- **Scopes:** The Enterprise Admin API key in `ANTHROPIC_API_KEY` needs `read:claude_tag` to read and `write:claude_tag` to make changes.
- **A channel or workspace that’s set up:** Only [channels and workspaces that are set up](manage-claude-claude-tag-api-channel-rules.md#set-up-and-ownership) have an ID in the API. Attaching never sets a channel up.

## Find a Bundle

List your organization’s Bundles to get a Bundle’s ID, which starts with `capp_`:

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

bundles = client.beta.organization.claude_tag.bundles.list()

# Automatically fetches more pages as needed.
for bundle in bundles:
    print(f"{bundle.id}: {bundle.display_name}")
```

The response is a [paginated list](manage-claude-claude-tag-api-rules-and-limits.md#pagination), newest first:

Response



```python
{
  "data": [
    {
      "type": "bundle",
      "id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
      "display_name": "Support tools",
      "description": "Issue tracker and the support runbooks repository.",
      "instructions": "Check the support runbooks before you answer a customer question.",
      "created_at": "2026-09-12T08:15:30Z",
      "updated_at": "2026-09-30T13:02:47Z"
    }
  ],
  "next_page": null
}
```

To read one Bundle, send its ID:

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

bundle = client.beta.organization.claude_tag.bundles.retrieve(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
)

print(bundle.display_name)
```

## Attach a Bundle

A channel’s members can use its Bundles through Claude, so attach sensitive ones only to private channels.

To attach a Bundle to a channel, first [find the channel’s `slch_` ID](manage-claude-claude-tag-api-settings.md#change-a-channel), which isn’t Slack’s own ID. Send it as a Slack channel target:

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

target = client.beta.organization.claude_tag.bundles.targets.create(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    target={
        "type": "slack_channel",
        "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX",
    },
)

print(target.id)
```

The response is the Bundle target. To detach the Bundle later, you need the target’s ID and the Bundle’s:

Response



```python
{
  "type": "slack_channel",
  "id": "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
  "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX",
  "created_at": "2026-10-19T16:21:44Z"
}
```

A Bundle attached to a workspace also reaches its channels, including public ones. To attach one there, get the workspace’s `slws_` ID from [List Slack Workspaces](../Admin/beta-organization-claude-tag-slack-workspaces-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return.. Send it as a Slack workspace target:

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

target = client.beta.organization.claude_tag.bundles.targets.create(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    target={
        "type": "slack_workspace",
        "slack_workspace_id": "slws_011CZkZnWa7xPc3uJfZe5LgT",
    },
)

print(target.id)
```

After either request, Claude Tag tells [running sessions](https://claude.com/docs/claude-tag/concepts/glossary#session) in the channel or workspace that their access changed.

[Attaching a Bundle again](manage-claude-claude-tag-api-bundle-rules-and-limits.md#attachments) in the same place returns the existing Bundle target. If a request fails, find the fix in [Claude Tag API troubleshooting](manage-claude-claude-tag-api-troubleshooting.md).

## Change a Bundle’s instructions

A Bundle’s instructions are separate from a channel’s or workspace’s own. Every place where the Bundle is attached shares the same text.

To replace the instructions, send text that follows the [rules for Bundle instructions](manage-claude-claude-tag-api-bundle-rules-and-limits.md#instructions):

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

bundle = client.beta.organization.claude_tag.bundles.update(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    instructions="Look for an open issue before you file one.",
)

print(bundle.instructions)
```

Only sessions that start after the update get the new text.

To clear the instructions, send an empty string.

## Detach a Bundle

Detaching removes one attachment. Claude keeps the Bundle’s access through any other attachment, such as one on the channel’s workspace. Running sessions might also keep the Bundle’s plugins and instructions.

To check for other attachments and get the Bundle target’s ID, [see where a Bundle is attached](manage-claude-claude-tag-api-audit.md#bundle-attachments). Send that ID with the Bundle’s ID:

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

deleted_target = client.beta.organization.claude_tag.bundles.targets.delete(
    "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
    bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
)

print(deleted_target.bundle_target_id)
```

The response confirms that the Bundle target is deleted:

Response



```python
{
  "type": "bundle_target_deleted",
  "bundle_target_id": "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
  "id": "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH"
}
```

Claude Tag tells running sessions in the channel or workspace that their access changed.

## Considerations

Plan for the following:

- **Shared channels differ:** Sharing a channel with another workspace [changes which Bundles apply there](https://claude.com/docs/claude-tag/admins/attach-to-scope#attach-to-a-channel).
- **You can’t read a Bundle’s secrets:** No endpoint returns a credential’s secret.
- **Some Bundles change only in claude.ai:** Edit the contents of [Bundles that the API can’t change](manage-claude-claude-tag-api-bundle-rules-and-limits.md#claude-ai-only) there.
- **On-call attachments can’t change:** The API can’t attach or detach the Bundle of an [on-call setup](https://claude.com/docs/claude-tag/admins/setup-oncall). It also can’t change attachments where that setup manages the channel or workspace.

## Reference



[Bundle endpoints](../Admin/beta-organization-claude-tag-bundles.md)

List, get, update, attach, and detach Bundles



[Claude Tag Bundle rules and limits](manage-claude-claude-tag-api-bundle-rules-and-limits.md)

Look up attachment rules, text rules, and Bundles that you can’t change



[Claude Tag Activity Feed events](manage-claude-claude-tag-api-activity-feed-events.md)

Look up the events that a Bundle change records

[PreviousRemove a channel](manage-claude-claude-tag-api-remove-a-channel.md)[NextRepositories](manage-claude-claude-tag-bundle-repositories.md)
