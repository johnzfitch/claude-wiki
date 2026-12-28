---
title: "Flipsnack"
source_url: https://claude.com/marketplace/plugins/flipsnack
description: "Find, create, update, share, embed, and get analytics for the flipbooks in your Flipsnack account."
updated: 2026-12-28
---

# Flipsnack

Find, create, update, share, embed, and get analytics for the flipbooks in your Flipsnack account.

[Add to Claude](https://claude.ai/directory/9b325066-4e82-4cd9-b8ca-3effd6fbb88a)

- **Developer tier:** Verified
- **Categories:** Commerce & shopping, Communication, Creative, Media & entertainment, Sales & marketing
- **Made by:** [Flipsnack](https://www.flipsnack.com/)
- **Sign-in:** Required
- **Plugin URL:** `https://mcp.flipsnack.com/mcp`
- **Listed:** October 2026
- **More info:** [Documentation](https://help.flipsnack.com/en/how-to-connect-and-use-the-flipsnack-app-in-claude), [Support](mailto:contact@flipsnack.com), [Privacy policy](https://legal.flipsnack.com/privacy-policy)

Flipsnack is a platform for creating, publishing, and sharing digital flipbooks such as catalogs, magazines, brochures, and reports. This connector lets you work with the flipbook collections in your Flipsnack account from Claude.

What you can do:

\- List and search your collections by status, folder, or keyword, and open the full details of any collection, including its direct link

\- Create a new collection by importing a PDF from a public URL

\- Update a collection's title, description, visibility, and display settings such as player look and feel, controls, background color, auto-flip, and password

\- Control who can read a private collection: view or replace its list of allowed readers

\- Share a published collection by email, using your workspace's brand settings

\- Move a collection to the Flipsnack trash, from where it can be restored

\- Generate the HTML embed code for a collection, with fixed or responsive dimensions and a starting page

\- Read analytics for one collection (impressions, views, time spent, downloads, with an optional date range and per-page breakdown), for one reader of a collection, or totals for your whole account

The connector uses Flipsnack's own API. You sign in with your Flipsnack account through OAuth, and every call is limited to the account you signed in with. Updating a collection, replacing its reader permissions, and deleting it are marked as destructive, so Claude asks before running them.

Requires admin access to a Flipsnack workspace on a paid plan.

## Tools

`collection_create`, `collection_delete`, `collection_get_collection`, `collection_get_embed`, `collection_get_list`, `collection_get_permissions`, `collection_get_reader_stats`, `collection_get_stats`, `collection_send_email`, `collection_set_permissions`, `collection_update`, `user_get_stats`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
