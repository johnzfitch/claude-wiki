---
title: "Padlet"
source_url: https://claude.com/marketplace/plugins/padlet-mcp
description: "Create and manage padlets"
updated: 2026-12-28
---

# Padlet

Create and manage padlets

[Add to Claude](https://claude.ai/directory/618a4a60-3705-448f-b86f-b43e85fb37ba)

- **Developer tier:** Verified
- **Categories:** Education
- **Made by:** [Wallwisher, Inc.](https://padlet.com/)
- **Sign-in:** Required
- **Plugin URL:** `https://mcp.padlet.com/`
- **Listed:** July 2026
- **More info:** [Documentation](https://padlet.help/l/en/article/pofbiabhv1-mcp-server), [Support](mailto:hello@padlet.com), [Privacy policy](https://legal.padlet.com/privacy)

Padlet is a visual board platform used by teachers, students, and teams to collect, organize, and share content on collaborative boards called padlets. The Padlet connector links the user's own Padlet account via OAuth so they can work with their padlets directly in conversation.

With this connector, users can:

\- Create padlets and organize them with sections, layouts, wallpapers, and appearance settings.

\- Add, edit, arrange, pin, and sort posts, and draw connections between posts on Freeform boards.

\- Read, search, and summarize board content, including AI analysis of images, videos, audio, and document attachments.

\- Comment on posts and moderate discussion.

\- Manage sharing settings by modifying permissions, passwords, collaborators, and email invitations.

\- Schedule automations such as timed freezes, and freeze or unfreeze boards on demand.

\- Grade student submissions and sync grades to a connected LMS (e.g. Canvas or Schoology) via LTI.

\- For school and team library admins: manage membership and invitations, per-role permissions, SSO configuration (OAuth providers and SAML), approved email domains, content safety, and allowed attachment types.

The connector does not yet fully support Padlet's Sandbox (whiteboard) format; it works with Padlet's other board formats.

All actions run against the authenticated user's Padlet account and respect Padlet's permission model — the connector can only see and change what the signed-in user could see and change in Padlet itself. Deletions of posts and sections are soft-deletes that can be restored with a dedicated restore tool, and the small number of irreversible operations (deleting comments, automations, or custom fields, removing collaborators, invitations, or approved domains) are annotated as destructive so the assistant confirms with the user before proceeding.

## Tools

`add_comment_to_post`, `add_library_approved_domain`, `analyze_post_attachments`, `bulk_invite_library_members`, `complete_library_onboarding_step`, `create_automation`, `create_library_saml_connection`, `create_padlet`, `create_padlet_arcade_activity`, `create_post_connection`, `create_posts`, `delete_automations`, `delete_comment`, `delete_custom_fields`, `delete_post_connection`, `freeze_padlet`, `get_comment_url`, `get_current_user_info`, `get_library_approved_domains`, `get_library_attachment_type_settings`, `get_library_content_safety`, `get_library_info`, `get_library_invite_links`, `get_library_oauth_settings`, `get_library_onboarding_flow`, `get_library_permissions`, `get_library_saml_settings`, `get_padlet_access_settings`, `get_padlet_automations`, `get_padlet_content`, `get_padlet_content_settings`, `get_post_url`, `get_reaction_url`, `get_student_portfolio_overview`, `get_time`, `get_wall_url`, `get_whiteboard_tool_settings`, `grade_posts`, `invite_email_as_padlet_collaborator`, `list_padlets`, `list_student_comments`, `list_student_posts`, `pin_post`, `remake_padlet`, `remove_library_approved_domains`, `remove_library_email_invites`, `restore_posts_and_sections`, `search_walls`, `send_library_email_invites`, `sync_grades_to_lms`, `update_auto_remake_settings`, `update_breakout_settings`, `update_delete_padlet_collaborator_user`, `update_library_attachment_type`, `update_library_content_safety`, `update_library_invite_links`, `update_library_oauth_settings`, `update_library_permission`, `update_library_saml_connection`, `update_padlet_access_settings`, `update_padlet_appearance`, `update_padlet_content_settings`, `update_padlet_icon`, `update_padlet_layout`, `update_padlet_map_style`, `update_padlet_post_properties`, `update_padlet_post_sort`, `update_padlet_settings`, `update_padlet_title_description`, `update_padlet_wallpaper`, `update_posts`, `update_section`, `update_submission_form_settings`, `update_whiteboard_tool_settings`, `validate_saml_metadata_url`, `web_search`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
