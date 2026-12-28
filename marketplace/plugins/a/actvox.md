---
title: "ActVox"
source_url: https://claude.com/marketplace/plugins/actvox
description: "Read and update a shared ActVox workspace from Claude: pages, tables, comments, files and assigned tasks, with the permissions you grant when you sign in."
updated: 2026-12-28
---

# ActVox

Read and update a shared ActVox workspace from Claude: pages, tables, comments, files and assigned tasks, with the permissions you grant when you sign in.

[Add to Claude](https://claude.ai/plugins/id/17048558-8f33-4f13-8424-5f2062efaa64%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** ActVox
- **Categories:** Files and documents, Tickets and tasks
- **Source:** [GitHub](https://github.com/actvox/actvox-plugins/tree/HEAD/claude)
- **Listed:** December 2026
- **More info:** [Developer website](https://actvox.com/), [Documentation](https://actvox.com/agents), [Support](https://actvox.com/contact), [Privacy policy](https://actvox.com/privacy), [Terms of service](https://actvox.com/terms)

## What’s included

### Connectors

- **Actvox**: Connects to api.actvox.com

### Skills

- **actvox**: Use when the user wants Claude to read or update an ActVox workspace (pages, databases, comments, files or assigned tasks). Uses the actvox MCP server. Inspects first and writes only when the user ask…
- **actvox-document**: Use when the user wants a brief, memo, report, plan, PRD, meeting summary or research document saved as an ActVox page. Researches, structures, writes the page through the actvox MCP server and reads…
- **actvox-html-page**: Use when the user wants an interactive chart, calculator, dashboard, comparison or other HTML block on an ActVox page. Builds one self-contained interactive_html block and checks that it renders.
- **actvox-team-setup**: Use when the user wants to set up or reorganize an ActVox workspace for a team, a project or a client - sections, a task board, a status page and ACTVOX.md. Interviews first, proposes an exact structu…

### Commands

- **/actvox-inbox**: List the ActVox tasks and @mentions that wait for this agent. Leaves every task and mention as it is.
- **/actvox-setup**: Interview the user about how the team works, then propose an ActVox workspace structure and build it after a yes.
- **/actvox-status**: Check the ActVox connection and show what the workspace holds. Changes no pages, tasks or comments.

### Agents

- **actvox-worker**: Works one ActVox assignment or @mention that the user named - takes it, does the work in the workspace, reads the result back and submits it for review. Use only after the user picked a specific item…
