---
title: "Epiq Discover"
source_url: https://claude.com/marketplace/plugins/epiq-discover
description: "Tools for the Epiq Discover eDiscovery platform."
updated: 2026-12-28
---

# Epiq Discover

Tools for the Epiq Discover eDiscovery platform.

[Add to Claude](https://claude.ai/directory/23cc0628-7fda-4688-a427-24eea0a3f478)

- **Developer tier:** Verified
- **Categories:** Legal
- **Made by:** [Epiq](https://www.epiqglobal.com/)
- **Sign-in:** Required
- **Plugin URL:** `https://orchestrate-mcp-eqd.epiqglobal.com/mcp`
- **Listed:** October 2026
- **More info:** [Documentation](https://docs.eghlpshield.com/help/discover-mcp/Content/Discover/About-Epiq-Discover-MCP.htm), [Support](mailto:EpiqServiceCloudSupport@epiqglobal.com), [Privacy policy](https://www.epiqglobal.com/en-us/privacy-statement)

Every call runs as the authenticated user; results are scoped to their permissions.

Workflow: resolve the project first (list_projects, set_active_project), then act. Tools accept names — project, saved search, folder, tag, coding form, production template — and resolve them server-side; ambiguous names return the candidate list.

Capabilities: projects (list / create / overview), Data Hub files (browse / manage / delete), search (ad-hoc + saved), reports, Early Data Assessment, email-domain analysis and flagging, document retrieval (metadata / text / markup) and history, tagging and coding, coding-form management, promotion to review, heavy document jobs (OCR, imaging, exports, near-dupe + threading), summarization, and Bates-numbered productions.

Long-running operations return a job handle — poll with get_jobs (waitUntilDone works well for short jobs); finished jobs carry a downloadHandle for their output.

Destructive tools (create_project, run_document_action, create_production, delete_file) require human approval.

## Tools

`analyze_domains`, `assess_data`, `browse_files`, `create_production`, `create_project`, `delete_file`, `download_document`, `export_data_assessment`, `generate_report`, `get_document`, `get_document_history`, `get_jobs`, `get_project_overview`, `list_custodians_and_sources`, `list_fields`, `list_job_templates`, `list_productions`, `list_projects`, `list_tags`, `manage_coding_forms`, `manage_files`, `manage_folders`, `manage_job`, `manage_saved_searches`, `promote_to_review`, `run_document_action`, `run_filter`, `save_search`, `search_documents`, `set_active_project`, `set_domain_type`, `start_processing`, `summarize_document`, `tag_documents`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
