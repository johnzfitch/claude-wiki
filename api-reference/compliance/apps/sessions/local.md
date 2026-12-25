---
title: "Local"
source_url: https://platform.claude.com/docs/en/api/compliance/apps/sessions/local
description: "List local sessions, Messages, Retrieve a local session"
---

# Local

## List local sessions

**GET** `/v1/compliance/apps/sessions/local`

List local sessions across the organizations the key may read.

Results are ordered by `created_at` descending. Pagination is
forward-only via `next_page`; there is no reverse cursor.

[Parameters, response and examples](local/list.md)

## Retrieve a local session

**GET** `/v1/compliance/apps/sessions/local/{local_session_id}`

Retrieve one local session.

The response is the same session object the list endpoint returns,
with `user.email_address` resolved the same way. Retention is
enforced when the response is served: a session whose every
inference call has aged out returns 404.

[Parameters, response and examples](local/retrieve.md)

## Domain types

### Local Retrieve Response

- `LocalRetrieveResponse object`

  A session that a user ran on their own computer in a Claude app while
  signed in with their organization account.

  Fields: see [Retrieve a local session](local/retrieve.md).

### Local List Response

- `LocalListResponse object`

  A session that a user ran on their own computer in a Claude app while
  signed in with their organization account.

  Fields: see [List local sessions](local/list.md).

## Local › Messages

### Retrieve local session messages

**GET** `/v1/compliance/apps/sessions/local/{local_session_id}/messages`

Read one local session's transcript, oldest-first by default.

Retention is enforced read-side: turns at or before the child
organization's retention boundary are never returned; a session
that straddles the boundary carries one leading
`content_unavailable` placeholder (`reason: "retention_elapsed"`)
in their place. The boundary is pinned on the walk's first page and
honored for 24 hours: a cursor older than that is rejected with an
explicit 400; restart the walk to read under the current boundary.

On a very large session, some pages are too large to read and return a
400; retrying does not help. If the request used `order=desc`, read the
session oldest first from its first page instead (omit `order` and
`page`, then follow `next_page`). Rarely, an oldest-first page returns
this 400 too; contact Anthropic support and quote the `request-id`
response header.

[Parameters, response and examples](local/messages/list.md)
