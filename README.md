# Claude Wiki

An unofficial Markdown mirror of Anthropic's Claude documentation, checked against upstream every day. One plain `.md` file per upstream page, so it can be read offline, grepped, diffed, or handed to a model.

**[What changed →](./CHANGELOG.md)**

Not affiliated with or endorsed by Anthropic.

## Folders

| Building with Claude | |
|---|---|
| [`claude-code/`](./claude-code/) | Claude Code: setup, settings, hooks, plugins, workflows, cloud and enterprise |
| [`agent-sdk/`](./agent-sdk/) | Claude Agent SDK, Python and TypeScript |
| [`api-guides/`](./api-guides/) | Claude Platform guides: models, prompting, tools, managed agents, administration |
| [`api-reference/`](./api-reference/) | Every API endpoint, plus errors, rate limits and versioning |
| [`mcp/`](./mcp/) | Model Context Protocol: docs, every specification version, SEPs, registry, reference servers |
| [`agent-skills/`](./agent-skills/) | The open Agent Skills format |
| [`cookbook/`](./cookbook/) | Example notebooks, and Claude Code plugins, mods and commands, from GitHub |

| Using Claude | |
|---|---|
| [`release-notes/`](./release-notes/) | What Anthropic shipped, one page per change, by year |
| [`claude-apps/`](./claude-apps/) | Claude on the web, desktop, Slack and Office: connectors, plugins, skills, Cowork, Claude Tag |
| [`help/`](./help/) | Help Center: apps, plans, billing, accounts, connectors, and the Privacy Center |
| [`academy/`](./academy/) | Claude Academy: step-by-step tutorials and use cases |
| [`product/`](./product/) | Products, pricing, solutions, partners |
| [`blog/`](./blog/) | Articles from claude.com, by year |
| [`customers/`](./customers/) | Case studies |

| Anthropic | |
|---|---|
| [`news/`](./news/) | Announcements, by year |
| [`research/`](./research/) | Research posts, by year |
| [`engineering/`](./engineering/) | Engineering posts |
| [`papers/`](./papers/) | Text of published PDFs: system cards, papers, policy documents |
| [`company/`](./company/) | Policies, model overviews, programs |

Each of these folders opens with a list of its pages and what each one is about.

Some topics have two homes: how Claude works in Slack, Chrome or Office is documented in `claude-apps/`, and questions about using it are answered in `help/`.

## Finding a page

**From its address.** In the documentation of Claude Code and the API, the path mostly follows the address:

| Upstream | Here |
|---|---|
| `code.claude.com/docs/en/hooks` | `claude-code/hooks.md` |
| `code.claude.com/docs/en/agent-sdk/python` | `agent-sdk/python.md` |
| `platform.claude.com/docs/en/build-with-claude/prompt-caching` | `api-guides/build-with-claude/prompt-caching.md` |
| `platform.claude.com/docs/en/api/messages/create` | `api-reference/messages/create.md` |

Underscores become hyphens, and a few names are shortened. Other pages are filed by topic or year. So if there is no such file, look the address up:

```sh
grep -F '"https://www.anthropic.com/news/claude-opus-4-6"' index.jsonl | jq -r .path
```

This also finds many addresses that upstream has since redirected. Some sites moved as a whole; look their pages up under the new address:

| Old address | Look up |
|---|---|
| `claude.com/blog/X` | `claude.com/resources/articles/X` |
| `www.anthropic.com/engineering/X` | `www.anthropic.com/research/X` |
| `docs.anthropic.com/en/docs/claude-code/X` | `code.claude.com/docs/en/X` |
| `docs.anthropic.com/en/docs/X` | `platform.claude.com/docs/en/X` |
| `docs.anthropic.com/en/api/X` | `platform.claude.com/docs/en/api/X` |
| `support.anthropic.com/…` | `support.claude.com/…` |

`docs.claude.com` moved like `docs.anthropic.com`. For a Help Center article its number is enough: `grep -F '/articles/8114491-' index.jsonl`. If nothing is printed, search for the last part of the address. A page keeps its path once it is here, except in `papers/unsorted/`, where PDFs wait to be filed.

**From its words.**

```sh
git clone --depth 1 https://github.com/johnzfitch/claude-wiki.git && cd claude-wiki

grep -ril "prompt caching" api-guides            # full text, one folder
grep -i "rate limit" index.jsonl | jq -r .path   # titles and descriptions
```

[`index.jsonl`](./index.jsonl) has one line per page with its `path`, `url`, `title` and `description`, and where known `published`, `updated` and `aliases` (other addresses of the same page). [`llms.txt`](./llms.txt) is a short map for agents.

## What a page looks like

```markdown
---
title: "Hooks reference"
source_url: https://code.claude.com/docs/en/hooks
description: "Reference for Claude Code hook events, configuration schema, …"
updated: 2026-12-19
---

# Hooks reference
…
```

`updated` is the day the text last changed, not the day it was checked. A page without `updated` has not changed since 25 December 2026, when this mirror was rebuilt, and upstream gives no earlier date for it. Posts, release notes and papers whose date is known also carry `published`. Where upstream has no description, the page's first sentence stands in, and for a group of API endpoints the names of what is in it. Links between mirrored pages are relative; all others point at the original.

## Changelog

[`CHANGELOG.md`](./CHANGELOG.md) has one row per day with the highlights. Each day links to its own page, for example `changelog/2026-12/24.md`, which lists everything added, edited (with the headings touched and lines added and removed) or removed. Entries are only ever added.

The commit history works the same way: a day's commit contains that day's edits, so in a full clone (without `--depth 1`) `git log -p claude-code/hooks.md` is the page's real history. Besides those, a commit may re-point links to pages that were added or moved, or follow an improvement of the converter; neither changes `updated` nor counts as an update in the changelog. Before 25 December 2026 this repository used numbered folders; [this table](./changelog/old-paths.tsv) maps those paths to the new ones. Where the second column is empty, this mirror does not have the page; the third column is its address upstream.

## Sources

[platform.claude.com](https://platform.claude.com/docs), [code.claude.com](https://code.claude.com/docs), [support.claude.com](https://support.claude.com), [privacy.claude.com](https://privacy.claude.com), [academy.claude.com](https://academy.claude.com), [claude.com](https://claude.com) (with its [docs](https://claude.com/docs)), [anthropic.com](https://www.anthropic.com), [modelcontextprotocol.io](https://modelcontextprotocol.io), [agentskills.io](https://agentskills.io), and the documentation in these GitHub repositories: [`anthropics/claude-cookbooks`](https://github.com/anthropics/claude-cookbooks), [`anthropics/claude-code`](https://github.com/anthropics/claude-code), [`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official) and [`modelcontextprotocol/servers`](https://github.com/modelcontextprotocol/servers), plus the READMEs of the MCP Python and TypeScript SDKs. English pages only.

Not included: images and videos (`*[Image: …]*` holds the description of one); on claude.com the plugin marketplace, events, webinars and the web guides under `/resources/guides/` (some are in `papers/guides/` as PDFs); job pages; the courses of Claude Academy; and the developer blog on [claude.dev](https://claude.dev), whose terms do not allow republishing. The API reference is the language-neutral version; upstream also has a copy per SDK language.

Two things differ from upstream on purpose. Strings shaped like real credentials are cut after their prefix, as in `AKIA[REDACTED]`. And a few sentences that read as instructions for switching off an agent's safety controls are put in other words; `[reworded in this mirror]` follows each of them. The original is always at the page's `source_url`.

## License

The content belongs to Anthropic and remains under [Anthropic's terms](https://www.anthropic.com/terms); see [`LICENSE`](./LICENSE).
