---
title: "Sent"
source_url: https://claude.com/marketplace/plugins/sent-connector
description: "Send and manage customer messages across SMS, WhatsApp, and RCS. Build and manage production messaging agents and workflows."
updated: 2026-12-28
---

# Sent

Send and manage customer messages across SMS, WhatsApp, and RCS. Build and manage production messaging agents and workflows.

[Add to Claude](https://claude.ai/directory/61b2e77b-c7b5-4d25-92d1-5021054e9978)

- **Developer tier:** Verified
- **Categories:** Contacts and leads, Email and messages
- **Made by:** [Sent, Inc.](https://www.sent.dm/)
- **Sign-in:** Required
- **Plugin URL:** `https://mcp.sent.dm/mcp`
- **Listed:** August 2026
- **More info:** [Documentation](https://docs.sent.dm/), [Support](mailto:support@sent.dm), [Privacy policy](https://www.sent.dm/legal/privacy-policy)

Connect Claude to Sent to send text messages on SMS, WhatsApp, and RCS for messaging agents, notifications, reminders, alerts, one-time passcodes (OTP).

\- Messages: Send \[template messages\](https://docs.sent.dm/start/quickstart/first-template) to one or many recipients. Choose a channel or let smart routing choose it. Schedule sends up to 30 days ahead. View message content, channel, status, and delivery events: queued, sent, delivered, read, or failed. Opted-out recipients are blocked automatically.

\- Templates: Search by name, status, or category. Get templates and their variables by ID or name. Delete unused templates.

\- Contacts: Create contacts from phone numbers, up to 10 per call. List, view, and delete contacts. Check message counts and success rates by channel.

\- Compliance: Check SMS sender requirements by country and number type: 10DLC, toll-free, short code, local, mobile, or alphanumeric sender ID. Get a setup plan with the required fields.

\- Sender Profiles: Create, list, view, update, and delete profiles for your organization. Check channel readiness for each profile. Submit required documents in the Sent dashboard.

\- Phone number lookup: Check validity, carrier, line type, country, VoIP status, and porting details. Each lookup is paid.

\- Analytics: View the deliverability rate, message volume over time, and total contacts.

\- Account: Check account details, balance, onboarding, and KYC status.

\- Feedback: Send connector feedback to the Sent team.

Try asking:

\- "Send the \`order_shipped\` template to +14155550123 on WhatsApp, then check if it was delivered."

\- "What do I need to set up a 10DLC sender in the US?"

Claude can access only the Sent organization and Sender Profile you authorize. Messages go to real recipients. Creating a Sender Profile can claim a phone number and incur registration fees. Deleting one can disconnect WhatsApp and release its numbers.

## Tools

`account.get`, `balance.get`, `contacts.create_many`, `contacts.delete`, `contacts.get`, `contacts.list`, `contacts.message_summary`, `dashboard.contacts`, `dashboard.deliverability`, `dashboard.messages_sent`, `messages.activities.list`, `messages.get`, `messages.send`, `numbers.lookup`, `onboarding.status`, `templates.delete`, `templates.get`, `templates.get_by_name`, `templates.list`, `compliance.requirements`, `compliance.setup_plan`, `feedback.send`, `sender_profiles.list`, `sender_profiles.get`, `sender_profiles.update`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
