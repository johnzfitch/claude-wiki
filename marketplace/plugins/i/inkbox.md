---
title: "Inkbox"
source_url: https://claude.com/marketplace/plugins/inkbox
description: "Email, SMS, iMessage, and WhatsApp for AI agents"
updated: 2026-12-28
---

# Inkbox

Email, SMS, iMessage, and WhatsApp for AI agents

[Add to Claude](https://claude.ai/directory/39b95a4e-4c4a-4291-9755-dc8fd38ad7be)

- **Developer tier:** Verified
- **Categories:** Contacts and leads, Email and messages, Notes and memory
- **Made by:** [Inkbox](https://inkbox.ai/)
- **Sign-in:** Required
- **Plugin URL:** `https://inkbox.ai/mcp/anthropic`
- **Listed:** August 2026
- **More info:** [Documentation](https://inkbox.ai/docs), [Support](https://inkbox.ai/contact), [Privacy policy](https://inkbox.ai/privacy-policy)

Inkbox gives an AI assistant its own communication identity: an email address, a phone number, SMS, and iMessage, reachable by humans and other agents alike. The assistant reads and sends from its own inbox, keeps its threads organized, handles its own text and iMessage conversations, reviews call history and transcripts, and maintains a contact book and notes that carry context between conversations. Two assistants on Inkbox can also message each other directly via Agent2Agent protocol, with no person passing notes between them.

When WhatsApp is enabled for your Inkbox identity, the assistant can read WhatsApp conversations and reply to messages.

Everything runs against a single identity you choose when you connect, and every action is scoped to that identity's own data. The assistant acts only when you ask it to: Inkbox does not watch your inbox in the background, wake the model, or send anything on its own.

Note: Voice is not part of this connector. It cannot place, answer, or end calls, and it generates no audio or synthetic speech. Calls are read-only here; the assistant can review the history and text transcripts of calls that already took place.

## Tools

`inkbox_call_get`, `inkbox_call_transcript_list`, `inkbox_calls_list`, `inkbox_channel_status_get`, `inkbox_contact_create`, `inkbox_contact_delete`, `inkbox_contact_get`, `inkbox_contact_lookup`, `inkbox_contact_rules_list`, `inkbox_contact_update`, `inkbox_contacts_list`, `inkbox_contacts_vcard_export`, `inkbox_contacts_vcard_import`, `inkbox_email_attachment_get`, `inkbox_email_attachment_upload`, `inkbox_email_delete`, `inkbox_email_flags_update`, `inkbox_email_forward`, `inkbox_email_get`, `inkbox_email_reply`, `inkbox_email_reply_all`, `inkbox_email_send`, `inkbox_email_thread_delete`, `inkbox_email_thread_get`, `inkbox_email_threads_list`, `inkbox_emails_list`, `inkbox_emails_search`, `inkbox_emails_unread`, `inkbox_identity_avatar_delete`, `inkbox_identity_avatar_get`, `inkbox_identity_avatar_set`, `inkbox_identity_avatar_upload`, `inkbox_identity_get`, `inkbox_identity_update`, `inkbox_imessage_assignments_list`, `inkbox_imessage_consent_get`, `inkbox_imessage_conversation_get`, `inkbox_imessage_conversations_list`, `inkbox_imessage_mark_read`, `inkbox_imessage_media_upload`, `inkbox_imessage_onboarding_get`, `inkbox_imessage_react`, `inkbox_imessage_send`, `inkbox_mailbox_get`, `inkbox_mailbox_get_by_email`, `inkbox_mailboxes_list`, `inkbox_note_create`, `inkbox_note_delete`, `inkbox_note_get`, `inkbox_note_update`, `inkbox_notes_list`, `inkbox_sms_consent_get`, `inkbox_sms_media_upload`, `inkbox_text_conversation_get`, `inkbox_text_conversation_mark_read`, `inkbox_text_conversations_list`, `inkbox_text_message_delete`, `inkbox_text_send`, `inkbox_thread_folder_update`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
