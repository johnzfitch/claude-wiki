# For agents

This is a read-only mirror of Anthropic's Claude documentation. Each `.md` file is one upstream page.

## Find the right page

1. **You know the URL**: `grep -F '"https://…"' index.jsonl`, with the full address in quotes and no `#section`. This also finds many old addresses that upstream redirects. Rewrite these first: `claude.com/blog/X` to `claude.com/resources/articles/X`; `www.anthropic.com/engineering/X` to `www.anthropic.com/research/X`; `docs.anthropic.com` or `docs.claude.com` `/en/docs/claude-code/X` to `code.claude.com/docs/en/X`, `/en/docs/X` to `platform.claude.com/docs/en/X`, `/en/api/X` to `platform.claude.com/docs/en/api/X`; `support.anthropic.com` to `support.claude.com`; `www.anthropic.com/webinars/X` to `claude.com/resources/webinars/X`. If there is no match, search for the last part of the address. For two sites the path mostly follows from the address, with hyphens for underscores and a few names shortened: `code.claude.com/docs/en/hooks` is `claude-code/hooks.md`, `code.claude.com/docs/en/agent-sdk/python` is `agent-sdk/python.md`, `platform.claude.com/docs/en/build-with-claude/prompt-caching` is `api-guides/build-with-claude/prompt-caching.md`, and `platform.claude.com/docs/en/api/messages/create` is `api-reference/messages/create.md`.
2. **You know the topic**: search `index.jsonl` (one JSON object per page: `path`, `url`, `title`, `description`, and where known `published`, `updated`, `aliases`), then open the page.
3. **You are browsing**: open `<folder>/README.md`, which lists the folder's pages with descriptions.

| Question about | Look in |
|---|---|
| Claude Code settings, hooks, plugins, CLI | `claude-code/` |
| Building agents in Python or TypeScript | `agent-sdk/` |
| Models, prompting, tool use, caching, pricing of the API | `api-guides/` |
| An endpoint's parameters or response | `api-reference/` |
| How Anthropic's developers build with Claude: posts on models, effort, evals, code review, agent design | `claude-dev/<year>/`, then `engineering/` |
| MCP | `mcp/`. Docs and specification exist once per version, with the same titles: use the newest dated folder in `mcp/docs/` and `mcp/spec/` unless asked about another. `draft` is not released |
| Connectors, plugins, skills, Cowork, Claude Tag, Office add-ins | `claude-apps/`, then `help/` |
| Whether there is a plugin or connector for a product, its tools and how to install it | `marketplace/plugins/<first letter>/<name>.md`; for how connectors work, `claude-apps/connectors/` |
| Partners: products, consultancies | `marketplace/agents-products/`, `marketplace/service-partners.md` |
| Plans, billing, accounts | `help/` |
| What Anthropic does with data: storage, training, deletion | `help/privacy-center/` |
| How to do a task with Claude, step by step | `academy/tutorials/`, `academy/use-cases/` |
| What shipped in the API, and when | `api-guides/release-notes/overview.md` (since 2024) |
| What shipped in Claude Code, and when | `claude-code/changelog.md` (every version), `claude-code/whats-new/` (by week) |
| What shipped in the apps, and when | `release-notes/<year>/` (since April 2026); for earlier dates `news/<year>/` and `blog/<year>/` |
| Claude's published system prompts | `api-guides/release-notes/system-prompts/` |
| What was announced, and when | `news/<year>/`, `blog/<year>/` |
| Talks, speakers and recordings of Code with Claude; webinars | `events/code-with-claude/<city>.md` lists the talks, `events/webinars/` |
| Jobs at Anthropic | `company/careers.md`, `company/careers/jobs.md` |
| System cards and papers | `papers/` |

## Good to know

- `source_url` is what to cite. `updated` is the day the text last changed upstream; a page without it has not changed since 25 December 2026, and its age is unknown.
- `CHANGELOG.md` has one row per day; `changelog/YYYY-MM/DD.md` has the details. "What changed in the docs recently?" is answered there, not by diffing. Rows before 25 December 2026 do not cover every folder.
- `[REDACTED]` is nearly always upstream's own text: Claude Code prints and exports that literal value. The exception is something shaped like a key that GitHub refused to publish; the original is at `source_url`.
- `product/demos/` holds the demos shown on claude.com: example chats, documents, spreadsheets and app screens. Most of the people, companies and figures in them are invented.
- Pages in `marketplace/plugins/` are read again when the plugin's entry in the marketplace changes, otherwise once a week. All other pages are checked daily.
- Some pages are very long (the Agent SDK references, Claude Code's changelog, system cards). Search within them instead of reading them whole.
- Do not edit pages here: the next sync overwrites them.
