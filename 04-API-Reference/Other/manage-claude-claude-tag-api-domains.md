---
title: "Manage a Claude Tag Bundle's domains - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/claude-tag-api/domains"
category: "04-API-Reference/Other"
fetched_at: "2026-12-23T06:26:27Z"
tags: ["api"]
---

**Beta**The Claude Tag API is available to Claude Enterprise organizations only.

1.  [Admin](manage-claude-administering-claude.md)
2.  [Claude Tag API](manage-claude-claude-tag-api.md)

# Manage a Claude Tag Bundle’s domains

Allow or block Claude’s requests to a host, and read, update, or delete a Bundle’s domain entries.

A domain entry allows or blocks Claude’s network requests to the hosts that it names. Add entries to a [Claude Tag Bundle](manage-claude-claude-tag-api-bundles.md) to control which services Claude can reach.

## When to use domain entries

Use domain entries when you:

- Want Claude to call a service that needs no credential, such as a status API
- Need to stop Claude’s requests to a host
- Must audit which hosts a Bundle allows or blocks

If the service needs a key or password, [add a credential](manage-claude-claude-tag-api-credentials.md#add) instead. Requests that a credential matches need no domain entry.

## How domain entries work

Suppose Claude runs `curl` in your support channel to check `status.example.com`. The request goes through [Agent Proxy](https://claude.com/docs/claude-tag/concepts/glossary#agent-proxy), Claude Tag’s network layer. An allow entry that matches the request lets it through, and a block entry refuses it.

If several entries or credentials match, the [order of precedence](manage-claude-claude-tag-api-domain-rules.md#order) puts a channel’s Bundles ahead of its workspace’s. At the same level, a block entry wins.

If nothing matches, Agent Proxy follows the network access setting of the [channel’s environment](https://claude.com/docs/claude-tag/concepts/glossary#environment), the sandbox that Claude works in. But if an entry names `status.example.com` and allows only some methods (the default) or paths, Agent Proxy refuses unmatched requests to that host.

## Before you begin

In addition to the [Claude Tag API prerequisites](manage-claude-claude-tag-api.md#prerequisites), you need the following:

- **Scopes:** The Enterprise Admin API key in `ANTHROPIC_API_KEY` needs `read:claude_tag` to read and `write:claude_tag` to make changes.
- **A Bundle ID:** [Find a Bundle](manage-claude-claude-tag-api-bundles.md#list-bundles) to get its `capp_` ID.
- **An attachment:** [Attach the Bundle](manage-claude-claude-tag-api-bundles.md#attach) to each channel or workspace where its entries should apply.

## Allow a host

Add an allow entry to let Claude reach a host. By default, it allows only `GET`, `HEAD`, and `OPTIONS` requests on port 443.



If the environment already allows the host, an [allow entry can take access away](manage-claude-claude-tag-api-domain-rules.md#allow-side-effects), such as by breaking client certificates or refusing `POST` requests. To keep a method or port working, list it in the [match fields](manage-claude-claude-tag-api-domain-rules.md#match).

Send the hosts with the `allow` action:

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

domain = client.beta.organization.claude_tag.bundles.domains.create(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    match={"hosts": ["status.example.com"]},
    action={"type": "allow"},
)

print(domain.id)
```

The response is the entry with its ID and the defaults filled in:

Response



```python
{
  "type": "bundle_domain",
  "id": "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "match": {
    "hosts": ["status.example.com"],
    "ports": [443],
    "methods": ["GET", "HEAD", "OPTIONS"],
    "path_patterns": null,
    "condition": null
  },
  "action": { "type": "allow" },
  "read_only": false,
  "created_at": "2026-12-16T10:12:45Z",
  "updated_at": "2026-12-16T10:12:45Z"
}
```

To match subdomains, use a [wildcard host](manage-claude-claude-tag-api-domain-rules.md#hosts). To match only some paths, add [path patterns](manage-claude-claude-tag-api-domain-rules.md#path-patterns).

If your request fails, see [Claude Tag API troubleshooting](manage-claude-claude-tag-api-troubleshooting.md#domain-errors).

## Block a host

Add a block entry to refuse requests to a host that Claude could otherwise reach. By default, it matches every port, method, and path.



A block entry doesn’t stop every way of reaching a host, such as opening a page with Claude’s fetch tool. Before you rely on one, check the [requests that domain entries don’t cover](manage-claude-claude-tag-api-domain-rules.md#not-covered).

Send the hosts with the `block` action:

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

domain = client.beta.organization.claude_tag.bundles.domains.create(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    match={"hosts": ["uploads.example.com"]},
    action={"type": "block"},
)

print(domain.id)
```

A channel’s Bundle can allow a host that its workspace’s Bundle blocks, so check every Bundle to [keep a host blocked everywhere](manage-claude-claude-tag-api-domain-rules.md#blocked-everywhere).

[Blocking only part of a host](manage-claude-claude-tag-api-domain-rules.md#block-side-effects) is less dependable and can break some tools.

## Read a Bundle’s domain entries

List the entries to audit them or find an ID:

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

domains = client.beta.organization.claude_tag.bundles.domains.list(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
)

# Automatically fetches more pages as needed.
for domain in domains:
    print(domain.id, domain.match.hosts)
```

The response is a [paginated list](manage-claude-claude-tag-api-rules-and-limits.md#pagination), newest first. It includes entries added in claude.ai. Some can be [read-only entries](manage-claude-claude-tag-api-domain-rules.md#read-only), which the API can’t update or delete.

The list leaves out hosts that credentials allow, so also [read the Bundle’s credentials](manage-claude-claude-tag-api-credentials.md#read).

To read one entry, send its ID:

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

domain = client.beta.organization.claude_tag.bundles.domains.retrieve(
    "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
    bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
)

print(domain.match.hosts)
```

## Update a domain entry

Update an entry to change which requests it matches. Fields that you leave out keep their values, and each list that you send replaces the stored list. This request keeps the hosts and adds `POST` to the methods:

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

domain = client.beta.organization.claude_tag.bundles.domains.update(
    "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
    bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
    match={"methods": ["GET", "HEAD", "OPTIONS", "POST"]},
)

print(domain.match.methods)
```

The entry keeps its ID. [Switching between allow and block](manage-claude-claude-tag-api-domain-rules.md#updates) requires more fields.

## Delete a domain entry

After you delete an entry, the remaining entries, credentials, and environment determine whether Claude can reach its hosts.



Deleting either kind of entry can widen Claude’s access, because the environment might allow requests that the entry stopped.

Send the entry’s ID:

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

deleted = client.beta.organization.claude_tag.bundles.domains.delete(
    "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
    bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
)

print(deleted.bundle_domain_id)
```

The response confirms the deletion:

Response



```python
{
  "type": "bundle_domain_deleted",
  "bundle_domain_id": "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e"
}
```

## Considerations

Plan for the following:

- **The API can widen Claude’s network access:** An Enterprise Admin API key with the `write:claude_tag` scope can allow hosts and delete block entries that aren’t read-only, whoever added them. Limit who holds such a key.
- **A block entry can prevent new credentials:** If any of your Bundles blocks a host on port 443, adding a credential for that host returns [`credential_host_restricted`](manage-claude-claude-tag-api-troubleshooting.md#credential-host-restricted). Existing credentials follow the order of precedence.
- **Entries need Agent Proxy:** A [self-hosted environment](manage-claude-claude-tag-api-domain-rules.md#self-hosted) might bypass it.
- **Changes affect work in progress:** They reach existing and new Slack threads within about a minute.
- **Some organizations can’t add or update entries:** [Organizations with restricted changes](manage-claude-claude-tag-api-bundle-rules-and-limits.md#restricted-organizations) include ones that store data outside the US.
- **Some Bundles change only in claude.ai:** [Bundles that the API can’t change](manage-claude-claude-tag-api-bundle-rules-and-limits.md#claude-ai-only) include the one that an [on-call setup](https://claude.com/docs/claude-tag/admins/setup-oncall) attaches.

## Reference



[Claude Tag domain fields and rules](manage-claude-claude-tag-api-domain-rules.md)

Look up endpoints, match fields, the order of precedence, and limits



[Claude Tag Activity Feed events](manage-claude-claude-tag-api-activity-feed-events.md)

Look up the events that a domain change records

[PreviousCredentials](manage-claude-claude-tag-api-credentials.md)[NextRead-only mode](manage-claude-claude-tag-api-read-only-mode.md)
