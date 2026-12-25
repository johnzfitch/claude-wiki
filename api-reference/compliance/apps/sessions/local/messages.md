---
title: "Messages"
source_url: https://platform.claude.com/docs/en/api/compliance/apps/sessions/local/messages
description: "Retrieve local session messages"
---

# Messages

## Retrieve local session messages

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

[Parameters, response and examples](messages/list.md)

## Domain types

### Message List Response

- `MessageListResponse object`

  A single user or assistant turn in a local session transcript.

  Fields: see [Retrieve local session messages](messages/list.md).
