<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg">
  <img src="./banner.svg" alt="Claude Wiki: an unofficial Markdown mirror of Claude's docs, checked daily">
</picture>

<p align="center">
  <a href="./CHANGELOG.md"><b>What changed</b></a> &nbsp;&middot;&nbsp;
  <a href="#folders">Folders</a> &nbsp;&middot;&nbsp;
  <a href="#find-a-page">Find a page</a> &nbsp;&middot;&nbsp;
  <a href="#whats-in-here-and-what-isnt">What&rsquo;s in here</a> &nbsp;&middot;&nbsp;
  <a href="./AGENTS.md">For agents</a>
</p>

Thousands of pages of Claude docs as plain Markdown, one `.md` file per page, checked against the originals every day. Read them offline, grep them, diff them, or hand them to a model.

I didn't want tons of lines changing on every sync, so a file changes when its page changes, not because the sync ran. That keeps the [changelog](./CHANGELOG.md) clean and the diffs worth reading.

> [!NOTE]
> This is unofficial. It's not affiliated with or endorsed by Anthropic.

## Get it

```sh
git clone --depth 1 https://github.com/johnzfitch/claude-wiki.git && cd claude-wiki

grep -ril "prompt caching" api-guides            # full text, one folder
grep -i "rate limit" index.jsonl | jq -r .path   # titles and descriptions
```

Just browsing on GitHub? Press <kbd>t</kbd> and start typing a file name.

## Folders

Each binder on the shelf is one of these folders, and the more pages it has, the thicker it is. The orange sheets are the pages that changed on the date on the card. The pale ones sticking up changed in the days before that.

<table>
  <tr><th colspan="2" align="left">Building with Claude &nbsp;<sub>dark binders</sub></th></tr>
  <tr><td><a href="./claude-code/"><code>claude-code/</code></a></td><td>Setup, settings, hooks, plugins, workflows, cloud and enterprise</td></tr>
  <tr><td><a href="./agent-sdk/"><code>agent-sdk/</code></a></td><td>Claude Agent SDK, Python and TypeScript</td></tr>
  <tr><td><a href="./api-guides/"><code>api-guides/</code></a></td><td>Claude Platform guides: models, prompting, tools, managed agents, administration</td></tr>
  <tr><td><a href="./api-reference/"><code>api-reference/</code></a></td><td>Every API endpoint, plus errors, rate limits and versioning</td></tr>
  <tr><td><a href="./mcp/"><code>mcp/</code></a></td><td>Model Context Protocol: docs, every spec version, <abbr title="Specification Enhancement Proposals">SEPs</abbr>, registry, reference servers</td></tr>
  <tr><td><a href="./agent-skills/"><code>agent-skills/</code></a></td><td>The open Agent Skills format</td></tr>
  <tr><td><a href="./cookbook/"><code>cookbook/</code></a></td><td>Example notebooks, and Claude Code plugins, mods and commands, from GitHub</td></tr>
  <tr><td><a href="./claude-dev/"><code>claude-dev/</code></a></td><td>The developer blog on claude.dev, by year, with the Champion Kit and a gallery of Claude Code mods</td></tr>
  <tr><th colspan="2" align="left">Using Claude &nbsp;<sub>cream binders</sub></th></tr>
  <tr><td><a href="./release-notes/"><code>release-notes/</code></a></td><td>What Anthropic shipped, one page per change, by year</td></tr>
  <tr><td><a href="./claude-apps/"><code>claude-apps/</code></a></td><td>Claude on the web, desktop, Slack and Office: connectors, plugins, skills, Cowork, Claude Tag</td></tr>
  <tr><td><a href="./help/"><code>help/</code></a></td><td>Help Center: apps, plans, billing, accounts, connectors, and the Privacy Center</td></tr>
  <tr><td><a href="./academy/"><code>academy/</code></a></td><td>Claude Academy: step-by-step tutorials and use cases</td></tr>
  <tr><td><a href="./product/"><code>product/</code></a></td><td>Products, pricing, solutions, partners, community and contact pages, and the demos they show</td></tr>
  <tr><td><a href="./marketplace/"><code>marketplace/</code></a></td><td>Claude Marketplace: every plugin and connector by first letter, partner products, service partners</td></tr>
  <tr><td><a href="./blog/"><code>blog/</code></a></td><td>Articles from claude.com, by year</td></tr>
  <tr><td><a href="./customers/"><code>customers/</code></a></td><td>Case studies</td></tr>
  <tr><th colspan="2" align="left">Anthropic &nbsp;<sub>green binders</sub></th></tr>
  <tr><td><a href="./news/"><code>news/</code></a></td><td>Announcements, by year</td></tr>
  <tr><td><a href="./events/"><code>events/</code></a></td><td>Code with Claude talks by city with links to the recordings, webinars, other events</td></tr>
  <tr><td><a href="./research/"><code>research/</code></a></td><td>Research posts, by year</td></tr>
  <tr><td><a href="./engineering/"><code>engineering/</code></a></td><td>Engineering posts</td></tr>
  <tr><td><a href="./papers/"><code>papers/</code></a></td><td>Text of published PDFs: system cards, papers, policy documents</td></tr>
  <tr><td><a href="./company/"><code>company/</code></a></td><td>Policies, model overviews, programs, careers and open roles, the podcast</td></tr>
</table>

Open any folder and you get a list of its pages with a line on what each one is about.

Some topics live in two places. How Claude works in Slack, Chrome or Office is in `claude-apps/`, and the questions people have about using it are in `help/`.

## Find a page

### You have the address

For Claude Code and the API, the path mostly follows the URL:

| Upstream | Here |
|---|---|
| `code.claude.com/docs/en/hooks` | `claude-code/hooks.md` |
| `code.claude.com/docs/en/agent-sdk/python` | `agent-sdk/python.md` |
| `platform.claude.com/docs/en/build-with-claude/prompt-caching` | `api-guides/build-with-claude/prompt-caching.md` |
| `platform.claude.com/docs/en/api/messages/create` | `api-reference/messages/create.md` |

Underscores turn into hyphens and I shortened a few names. Everything else is filed by topic or year, so look it up:

```sh
grep -F '"https://www.anthropic.com/news/claude-opus-4-6"' index.jsonl | jq -r .path
```

This finds a lot of old addresses that redirect now, too. For a Help Center article the number is enough: `grep -F '/articles/8114491-' index.jsonl`. If nothing comes back, search for the last part of the address.

<details>
<summary><b>Got an old link?</b> Some sites moved as a whole. Look those up under the new address.</summary>

| Old address | Look up |
|---|---|
| `claude.com/blog/X` | `claude.com/resources/articles/X` |
| `www.anthropic.com/engineering/X` | `www.anthropic.com/research/X` |
| `docs.anthropic.com/en/docs/claude-code/X` | `code.claude.com/docs/en/X` |
| `docs.anthropic.com/en/docs/X` | `platform.claude.com/docs/en/X` |
| `docs.anthropic.com/en/api/X` | `platform.claude.com/docs/en/api/X` |
| `support.anthropic.com/…` | `support.claude.com/…` |

`docs.claude.com` moved the same way as `docs.anthropic.com`.

</details>

### You have a topic

Search [`index.jsonl`](./index.jsonl). It has one line per page with its `path`, `url`, `title` and `description`. Some also have `published`, `updated`, or `aliases`, which are other addresses of the same page.

Pointing an agent at this? Start it on [`AGENTS.md`](./AGENTS.md). [`llms.txt`](./llms.txt) is a short map of the folders.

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

<dl>
  <dt><code>source_url</code></dt>
  <dd>The original. Links to pages I have are relative, and all other links go to the original site.</dd>
  <dt><code>updated</code></dt>
  <dd>The day the text last changed, not the day it was checked. If it&rsquo;s missing, the page hasn&rsquo;t changed since I rebuilt this mirror on 25 December 2026, and Anthropic gives no earlier date.</dd>
  <dt><code>published</code></dt>
  <dd>On posts, release notes and papers, when the date is known.</dd>
  <dt><code>description</code></dt>
  <dd>Anthropic&rsquo;s own if there is one. Otherwise it&rsquo;s the first sentence of the page, or for a group of API endpoints, the names of what&rsquo;s in it.</dd>
</dl>

Once a page is here, its path stays put. The one exception is `papers/unsorted/`, where PDFs wait until I file them.

## Changelog

[`CHANGELOG.md`](./CHANGELOG.md) has one row per day with the highlights. Click a date, like [24 December](./changelog/2026-12/24.md), and you get everything that was added, edited or removed, which headings were touched, and how many lines changed. I only ever add to it.

The commits work the same way. One day's commit is that day's edits, so in a full clone (skip `--depth 1`) this is the page's real history:

```sh
git log -p claude-code/hooks.md
```

<details>
<summary>Two kinds of commits that aren&rsquo;t edits by Anthropic</summary>

A commit can also re-point links to pages that were added or moved, or pick up a fix to my converter. Neither one changes `updated` or counts as an update in the changelog.

</details>

<details>
<summary>Looking for the old numbered folders?</summary>

Before 25 December 2026 this repo used folders like `04-API-Reference/`. [This table](./changelog/old-paths.tsv) maps every old path to the new one. If the second column is empty, I don't have that page any more, and the third column is its address upstream.

</details>

## What's in here, and what isn't

It all comes from Anthropic's own sites and GitHub repos, plus the MCP and Agent Skills ones. English only.

Everything is checked daily, with one exception. There are about 2,400 plugin pages, so I read one again when its entry in the marketplace's list changes, and otherwise once a week.

<details>
<summary><b>Every source</b></summary>

- **Docs:** [platform.claude.com](https://platform.claude.com/docs), [code.claude.com](https://code.claude.com/docs), [claude.com/docs](https://claude.com/docs), [modelcontextprotocol.io](https://modelcontextprotocol.io), [agentskills.io](https://agentskills.io)
- **Help:** [support.claude.com](https://support.claude.com), [privacy.claude.com](https://privacy.claude.com), [academy.claude.com](https://academy.claude.com)
- **Sites:** [claude.com](https://claude.com), [claude.dev](https://claude.dev), [anthropic.com](https://www.anthropic.com)
- **GitHub:** the docs in [`claude-cookbooks`](https://github.com/anthropics/claude-cookbooks), [`claude-code`](https://github.com/anthropics/claude-code), [`claude-plugins-official`](https://github.com/anthropics/claude-plugins-official) and [`modelcontextprotocol/servers`](https://github.com/modelcontextprotocol/servers), and the READMEs of the MCP Python and TypeScript SDKs

</details>

<details>
<summary><b>What I leave out</b></summary>

- Images and videos. Where a picture had a description, it's kept as `*[Image: …]*`.
- The web guides (`/resources/guides/`) on claude.com. Some of them are in `papers/guides/` as PDFs.
- What moves by itself in the marketplace: install counts, version numbers, the popular and trending lists, and the plugins suggested next to another. Links to a plugin's source lead to its latest files, not to a fixed commit.
- Which filters each service partner is listed under. You get the filters.
- Job ads. The list of open roles is in `company/careers/jobs.md`, and each one links to its ad.
- Sign-up and contact forms. For most you get the text around them, but not for webinars and events.
- Formulas in the example spreadsheets. You get the values.
- The courses of Claude Academy.
- The titles of some charts on claude.dev, and the calculator in [one post](./claude-dev/2026/what-a-task-costs-on-opus-5-5.md). The Markdown that Anthropic serves doesn't have them.
- The per-language copies of the API reference. You get the language-neutral one.

</details>

I don't edit what Anthropic wrote, I only turn it into Markdown. There's one thing I can't get around: GitHub refuses to publish anything shaped like a live key, even a made-up one in a paper. When that happens, you'll see `[REDACTED]` in its place, and the original is at the page's `source_url`.

## License

The content belongs to Anthropic and stays under [Anthropic's terms](https://www.anthropic.com/terms). See [`LICENSE`](./LICENSE).
