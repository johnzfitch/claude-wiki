---
title: "Messages"
source_url: https://platform.claude.com/docs/en/api/compliance/apps/sessions/remote/messages
description: "Retrieve remote session messages"
---

# Messages

## Retrieve remote session messages

**GET** `/v1/compliance/apps/sessions/remote/{claude_remote_session_id}/messages`

Retrieve one remote session's transcript: user prompts, assistant
responses, and tool calls and results. Thinking blocks and images are
not included. Some notes for the assistant that Claude's apps add to a user's
message, without showing them to the user, are withheld: such a `text` block
is returned empty with `added_as_context: true`. Other added text is returned
in full.

For some products, a session is returned as the messages of the user's chat
instead. Message text that the product did not show the user is left out. See
`truncated` and `content_unavailable`. An entry can also stand for input
outside the chat, such as a task or a reaction. Of a voice call, only what was
saved to the chat is returned. Such a session can gain messages without its
`updated_at` changing, so read it again periodically.

Such a session can also hold the assistant's tool calls, whether or not the
user saw them. A call is an `assistant` entry with `tool_use` blocks, and has
the arguments that the assistant asked for, before any change by the user. Its
result is a `user` entry with `tool_result` blocks and `sent_by_user_id` null,
and can include sensitive data and other people's messages. A block whose
arguments or result are withheld has `truncated` true, and an `assistant`
entry with `content_unavailable` true can stand for withheld calls. Entries
with `role` `control` hold permission requests and answers. Calls and
approvals can be incomplete, and neither an `allow` nor a result proves that a
call ran.

Messages are returned oldest first by default; pass `order=desc` to
reverse. Pagination uses the same `page`/`next_page` scheme as the
list endpoint, with at most `limit` messages per page (default 100,
maximum 1000); keep paginating until `next_page` is null.
`tool_use_input_max_bytes` and `tool_result_max_bytes` cap how many
bytes of each tool-use input and each tool-result text item are
returned; a block shortened by either cap carries `truncated: true`.

The response embeds the session's metadata under `session` alongside
the paginated `data` array. On this endpoint `session.user.email_address`
and `session.started_by_user` are always null; read them from the list
endpoint instead.

Returns 404 while the session is still `pending`, for deleted sessions,
and for sessions outside the organizations the key may read. A
malformed session identifier returns 400.

Returns 403 with the `error_code` `organization_compliance_restricted` in
`error.details` when the session's organization, or the key's own
organization, has compliance settings that do not allow its remote
sessions to be read through the Compliance API. A retry does not help
until those settings change.

[Parameters, response and examples](messages/list.md)

## Domain types

### Message List Response

- `MessageListResponse object`

  A single entry in a remote session transcript.

  `content` is a discriminated union of `text`, `tool_use`, `tool_result`
  and `control` blocks.

  Fields: see [Retrieve remote session messages](messages/list.md).
