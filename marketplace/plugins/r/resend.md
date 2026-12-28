---
title: "Resend"
source_url: https://claude.com/marketplace/plugins/resend
description: "Send and receive emails, build with React Email, follow deliverability best practices"
updated: 2026-12-28
---

# Resend

Send and receive emails, build with React Email, follow deliverability best practices

[Add to Claude](https://claude.ai/plugins/id/0a996bca-47f3-4310-b586-390359048799%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install resend@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** APIs, Email and messages
- **Source:** [GitHub](https://github.com/resend/resend-skills)
- **Listed:** April 2026
- **More info:** [Developer website](https://resend.com/)

Agent skills for working with Resend to send and receive emails — email API integration, agent inbox, CLI, React Email components, and deliverability best practices. Includes the Resend MCP server.

## What’s included

### Connectors

- **Resend**: Connects to mcp.resend.com
  - Plugin URL: `https://mcp.resend.com/`
  - Sign-in: Required
  - Tools: `add-contact-to-segment`, `cancel-email`, `compose-broadcast`, `compose-template`, `connect-to-editor`, `create-api-key`, `create-automation`, `create-broadcast`, `create-contact`, `create-contact-import`, `create-contact-property`, `create-domain`, `create-domain-claim`, `create-segment`, `create-template`, `create-topic`, `create-webhook`, `disconnect-from-editor`, `duplicate-template`, `get-automation`, `get-automation-runs`, `get-broadcast`, `get-contact`, `get-contact-import`, `get-contact-property`, `get-domain`, `get-domain-claim`, `get-email`, `get-log`, `get-received-email`, `get-received-email-attachment`, `get-segment`, `get-sent-email-attachment`, `get-template`, `get-tiptap-json-content`, `get-topic`, `get-webhook`, `list-api-keys`, `list-broadcasts`, `list-contact-imports`, `list-contact-properties`, `list-contact-segments`, `list-contact-topics`, `list-contacts`, `list-domains`, `list-emails`, `list-logs`, `list-oauth-grants`, `list-received-email-attachments`, `list-received-emails`, `list-segments`, `list-sent-email-attachments`, `list-templates`, `list-topics`, `list-webhooks`, `manage-events`, `publish-template`, `remove-api-key`, `remove-automation`, `remove-broadcast`, `remove-contact`, `remove-contact-from-segment`, `remove-contact-property`, `remove-domain`, `remove-segment`, `remove-template`, `remove-topic`, `remove-webhook`, `revoke-oauth-grant`, `send-batch-emails`, `send-broadcast`, `send-email`, `send-event`, `update-automation`, `update-broadcast`, `update-contact`, `update-contact-property`, `update-contact-topics`, `update-domain`, `update-email`, `update-template`, `update-topic`, `update-webhook`, `verify-domain`, `verify-domain-claim`

### Skills

- **agent-email-inbox**: Use when building any system where email content triggers actions — AI agent inboxes, automated support handlers, email-to-task pipelines, or any workflow processing untrusted inbound email. Always us…
- **email-best-practices**: Use when building email features, emails going to spam, high bounce rates, setting up SPF/DKIM/DMARC authentication, implementing email capture, ensuring compliance (CAN-SPAM, GDPR, CASL), handling we…
- **react-email**: Use when building HTML email templates with React components, adding a visual email editor to an application using the React Email visual editor, rendering emails to HTML, or sending emails with Resen…
- **resend**: Use when working with the Resend email API — sending transactional emails (single or batch), receiving inbound emails via webhooks, managing email templates, tracking delivery events, managing domains…
- **resend-cli**: Operate the Resend platform from the terminal — send emails (including React Email .tsx templates via --react-email), manage domains, contacts, broadcasts, templates, webhooks, API keys, logs, automat…
