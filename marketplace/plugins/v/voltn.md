---
title: "Voltn"
source_url: https://claude.com/marketplace/plugins/voltn
description: "Search, read, organize and share your Voltn files from Claude, with each user's own permissions and a full audit trail."
updated: 2026-12-28
---

# Voltn

Search, read, organize and share your Voltn files from Claude, with each user's own permissions and a full audit trail.

[Add to Claude](https://claude.ai/directory/3e68e53b-9a3a-4f57-80da-9234a7e76be5)

- **Developer tier:** Verified
- **Categories:** Productivity
- **Made by:** [NetExplorer SAS](https://www.voltn.eu/)
- **Sign-in:** Required
- **Plugin URL:** `https://mcp.voltn.io/mcp`
- **Listed:** September 2026
- **More info:** [Documentation](https://www.voltn.eu/en/blog/netexplorer-mcp-connector-for-ai), [Support](mailto:support@voltn.eu), [Privacy policy](https://www.voltn.eu/en/legals/mcp-connector)

Voltn is a European file sharing and collaboration platform. This connector gives Claude secure access to your Voltn space, so you can work with your documents in natural language.

What you can do:

\- Find documents by name, full text or meaning, with date filters ("the contracts updated last month").

\- Read and summarize files: Word, PDF and text documents, including earlier versions.

\- Organize content: create folders, upload notes written by Claude, rename, move and copy files.

\- Share securely: create share links with precise permissions (preview only, download, password, expiration), send files by email, or request files from third parties through deposit links.

\- Stay in control: see who viewed or downloaded a share, the full activity of a file or folder, and its version history; extend or revoke links at any time.

Security by design:

\- Each user signs in with their own Voltn account through OAuth, and every action runs with their existing permissions.

\- The Voltn access token stays on the server and is never exposed to the AI.

\- Every action is recorded in Voltn's audit trail, including the connector's identity and the originating IP address.

\- The connector never deletes files or folders.

## Tools

`browse_folder`, `copy`, `create_deposit_link`, `create_folder`, `create_upload_link`, `download_file`, `file_activity`, `file_info`, `folder_activity`, `get_download_url`, `get_path`, `list_deposit_links`, `list_roots`, `list_shares`, `list_versions`, `move`, `read_file`, `recent_files`, `rename`, `request_files_by_email`, `resolve_path`, `revoke_deposit_link`, `revoke_share`, `search`, `share`, `share_activity`, `share_by_email`, `update_deposit_link`, `update_share`, `upload_file`, `web_link`, `whoami`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
