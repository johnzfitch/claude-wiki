---
title: "Form Creator"
source_url: https://claude.com/marketplace/plugins/form-creator
description: "Create Jotform forms and graded quizzes from a description or a file. Find an existing form, preview it, edit fields or notifications, and get a share link or embed code. Review responses, compare answers, and export selected submissions to CSV or Excel. Connect your Jotform account to work with forms you can access."
updated: 2026-12-28
---

# Form Creator

Create Jotform forms and graded quizzes from a description or a file. Find an existing form, preview it, edit fields or notifications, and get a share link or embed code. Review responses, compare answers, and export selected submissions to CSV or Excel. Connect your Jotform account to work with forms you can access.

[Add to Claude](https://claude.ai/plugins/id/109ec0f7-b2e3-4c73-b5ca-3833c959ee1b%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Jotform Inc.
- **Categories:** Files and documents, Tickets and tasks
- **Source:** [GitHub](https://github.com/jotform/mcp-server/tree/HEAD/integrations/claude/form-creator)
- **Listed:** November 2026
- **More info:** [Developer website](https://www.jotform.com/), [Documentation](https://www.jotform.com/developers/mcp/), [Support](https://www.jotform.com/answers/), [Privacy policy](https://www.jotform.com/privacy/), [Terms of service](https://www.jotform.com/terms/)

## What’s included

### Connectors

- **Jotform**: Connects to mcp.jotform.com
  - Plugin URL: `https://mcp.jotform.com/mcp-app`
  - Sign-in: Required
  - Tools: `create_form`, `edit_form`, `send_feedback`, `search`, `fetch`, `upload_file`, `create_quiz`, `clone_form`, `create_smart_pdf_form`, `open_form_builder`, `generate_qr_code`, `create_submission`, `list_submissions`, `export_submissions`, `analyze_submissions`, `display_form`, `get_teams`, `api_request`, `assign_form`, `get_embed_code`, `create_app`, `edit_app`, `download_app_mobile_export`, `create_sign_document`, `display_sign_document`, `edit_sign_document`, `update_sign_document_content`, `get_signers`, `update_signer`, `get_signing_status`, `send_for_signature`, `get_signing_links`, `list_sign_submissions`, `delete_asset`

### Skills

- **analyze-submissions**: Answer questions about what people answered on a form, such as counts, averages, ratings, trends, common themes or a summary, including this week's responses. Use when the user asks how many, how ofte…
- **create-form**: Create a new form, survey, registration, RSVP, feedback or order form, or a quiz, from a description, an uploaded file or a web page, or copy or import an existing form. Use when the user wants a new…
- **display-form**: Show an existing form so the user can see or try it. Use when the user asks to see, show, open, preview or view a specific form. Not for finding or listing forms (list-forms) or for sharing its link (…
- **edit-form**: Change an existing form, such as adding, removing or rewording questions and fields, or changing its conditions, design, settings or notifications, also from an uploaded file. Use when the user wants…
- **list-forms**: Find or list the user's forms by name, topic or date, or answer which forms they have. Use when the user asks what forms they have or looks for a form. Not for showing one form (display-form) or its r…
- **list-submissions**: Show the responses a form received, such as the latest entries or the ones from a date range. Use when the user wants to see or read individual submissions. For counts, averages, trends or a summary o…
- **share-form**: Give the link to an existing form, its website embed code or a QR code, or assign the form to someone by email. Use when the user asks for a form's link or wants to share, publish, embed or send a for…
- **submit-form**: Submit an entry to an existing form with answers the user provides. Use when the user asks to fill in, submit or add a response to a form for them. Not for reading responses (list-submissions) or chan…
- **use-a-file**: Get a file from the user for a tool that takes one, such as a PDF, Word document or image to build a form or a signing document from. Use whenever the user wants to start from or use a file, even one…
