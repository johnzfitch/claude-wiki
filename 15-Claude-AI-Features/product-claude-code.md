---
title: "Claude Code by Anthropic | AI coding agent and assistant"
source_url: "https://www.anthropic.com/product/claude-code"
category: "15-Claude-AI-Features"
fetched_at: "2026-12-23T06:26:53Z"
last_modified: "Wed, 23 Dec 2026 06:20:34 GMT"
tags: ["agents", "claude-ai", "claude-code", "slack"]
---

# Claude Code

Hand Claude a bug fix, test, or multi-day migration. You set its permissions. Steer and review from your desktop, terminal, IDE, Slack, or the web.

[Download for macOS](https://claude.ai/claude-code/desktop-download?platform=mac&utm_source=claude_code&utm_medium=product_page&utm_content=hero)[Read documentation](../02-Claude-Code-CLI/code-home.md)

(opens in new tab)

Available for macOS, Linux, and Windows.

Other ways to use Claude Code:

- [Terminal (opens in new tab)](../01-Getting-Started/quickstart.md#step-1-install-claude-code)
- [Web (opens in new tab)](https://claude.ai/code)
- [iOS (opens in new tab)](https://apps.apple.com/us/app/claude-by-anthropic/id6473753684)
- [Android (opens in new tab)](https://play.google.com/store/apps/details?id=com.anthropic.claude)
- [GitHub (opens in new tab)](../02-Claude-Code-CLI/github-actions.md)
- [VS Code (opens in new tab)](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code)
- [JetBrains (opens in new tab)](https://plugins.jetbrains.com/plugin/27310-claude-code-beta-)
- [Slack (opens in new tab)](https://slack.com/oauth/v2/authorize?client_id=1601185624273.8899143856786&scope=app_mentions:read,assistant:write,channels:history,channels:read,chat:write,files:read,files:write,groups:history,groups:read,im:history,im:read,im:write,mpim:history,reactions:write,users:read,users:read.email,commands,search:read.public&user_scope=bookmarks:read,channels:history,channels:read,chat:write,emoji:read,files:read,groups:history,groups:read,groups:write,im:history,im:read,im:write,links:read,mpim:history,mpim:read,mpim:write,mpim:write.topic,pins:read,reactions:read,reactions:write,remote_files:read,team:read,users:read,users:read.email,search:read.public,search:read.private,search:read.im,search:read.mpim,search:read.files,search:read.users,canvases:read,canvases:write)

New

ProjectsNew

Artifacts

Customize

More

Pinned

Add a dark mode toggle to settings

Scheduled

Weekly dependency audit

Recents

Fix the double-charge bug in checkout

Write tests for the payments module

Explain what this repo does

Layout's broken on mobile

Debug flaky CI tests

Susan Sample

acme-storefront/Fix the double-charge bug in checkout

We're seeing duplicate charges when customers double-click the pay button. Can you find and fix it?

I can reproduce it: the checkout form fires two `POST /charges` requests when the button is clicked twice before the first response lands. Tracing where the idempotency key should be.

just now

Read 3 files, searched the checkout flow

Ran agent · Reproduce the double-submit against a test charge

Root cause: `createCharge()` generates a new idempotency key per call instead of per checkout session, so the gateway treats the second click as a fresh charge. Fixing that and disabling the button while a charge is in flight.

just now

Edited **charges.ts** +9 -3

Auto

Opus

Extra high

New

ProjectsNew

Artifacts

Customize

More

Pinned

Add a dark mode toggle to settings

Scheduled

Weekly dependency audit

Recents

Fix the double-charge bug in checkout

Write tests for the payments module

Explain what this repo does

Layout's broken on mobile

Debug flaky CI tests

Susan Sample

acme-dashboard/Add a dark mode toggle to settings

Add a dark mode toggle to the settings page. Should remember the choice and follow the system default until they pick one.

There's already a `ThemeProvider` wrapping the app but it's hard-wired to light. I'll lift the mode into context, persist it to `localStorage`, and add a Light / Dark segmented control under **Settings → Appearance**.

just now

Read 4 files, searched the codebase

Edited **ThemeProvider.tsx** +18 -2

src/theme/ThemeProvider.tsx

10`export`` ``function`` ``ThemeProvider``({``children``}:`` ``{``children``:`` ``ReactNode``})`` ``{`

11+` ``const`` ``prefersDark`` ``=`` ``useMediaQuery``('(``prefers``-``color``-``scheme``:`` ``dark``)')`

12` ``const`` ``stored`` ``=`` ``localStorage``.``getItem``('``theme``')`

13+` ``const`` ``[``mode``,`` ``setMode``]`` ``=`` ``useState``(``stored`` ``??`` ``(``prefersDark`` ``?`` ``'dark'`` ``:`` ``'light'``))`

14` `

15+` ``useEffect``(()`` ``=>`` ``{`

16+` ``localStorage``.``setItem``('``theme``',`` ``mode``)`

17+` ``},`` ``[``mode``])`

18` `

19` ``return`` ``(`

20` ``<``ThemeContext``.``Provider`` ``value``={{``mode``,`` ``setMode``}}>`

21` ``{``children``}`

Edited **settings.tsx** +21 -0

Edited **tokens.css** +24 -0

Ran 2 commands

Done — the **Appearance** section now has the toggle. Preview's on the right; flip it and the whole app should follow. Reduce-motion and density rows are stubbed so the page doesn't look bare.

just now

\#112acme-dashboardclaude/settings-dark-mode-Xk4fq CI

Auto

Opus

Extra high

localhost:5173/settings

Appearance

Theme

Choose how the dashboard looks.

Light

Dark

Density

Compact rows for power users.

Default

Compact

Reduce motion

Disable animations and transitions.

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

## Get started with Claude Code

Team & Enterprise

Individual

### Team

Claude Code for every seat, with self-serve seat management and up to \$500 per month in pooled API credits.

\$20

Per seat / month if billed annually. For teams of 2 to 150.

[Get Team plan (opens in new tab)](https://claude.ai/upgrade?initialPlanType=team)

### Enterprise

Everything in Team, plus Claude Security, usage and ROI analytics, role-based access, spend limits, and custom data controls. [Learn more](https://www.anthropic.com/product/claude-code/enterprise)

[Get Enterprise plan (opens in new tab)](https://claude.ai/create/enterprise)

### Available on Team and Enterprise

[See all features and pricing](https://www.anthropic.com/pricing#team-&-enterprise)

- Code Review
- Claude Code on web and mobile
- Claude Cowork
- Claude Design, Slides, and Docs

Deploying through the API or a cloud provider? [See your options](../02-Claude-Code-CLI/third-party-integrations.md)

[Usage limits apply](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work). Prices shown don't include applicable tax. Price and plans are subject to change at Anthropic's discretion.

[Usage limits apply](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work). Price and plans are subject to change at Anthropic's discretion.

## Latest feature announcements


### **Projects:** Run related work as parallel threads. Now in beta on Team and Enterprise.

Blog Nov 30, 2026


### **Skills over MCP:** MCP servers can now ship skills alongside their tools. Now in public beta.

Blog Nov 24, 2026


### **Claude Ship:** Review pull requests, handle fixes, and apply your team’s approval policy. Now in beta on Team and Enterprise.

Blog Nov 23, 2026

[View changelog](https://www.anthropic.com/changelog?product=claude-code)

## What Claude Code can take on

Claude Code builds the plan, asks clarifying questions, and handles work that runs for hours or days.

Get Claude Code

- [Desktop](https://www.anthropic.com/download?from=claude_code)
- [VS Code](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code)
- [JetBrains](https://plugins.jetbrains.com/plugin/27310-claude-code-beta-)
- [On the web](https://claude.ai/code)
- [Slack](https://slack.com/oauth/v2/authorize?client_id=1601185624273.8899143856786&scope=app_mentions:read,assistant:write,channels:history,channels:read,chat:write,files:read,files:write,groups:history,groups:read,im:history,im:read,im:write,mpim:history,reactions:write,users:read,users:read.email,commands,search:read.public&user_scope=bookmarks:read,channels:history,channels:read,chat:write,emoji:read,files:read,groups:history,groups:read,groups:write,im:history,im:read,im:write,links:read,mpim:history,mpim:read,mpim:write,mpim:write.topic,pins:read,reactions:read,reactions:write,remote_files:read,team:read,users:read,users:read.email,search:read.public,search:read.private,search:read.im,search:read.mpim,search:read.files,search:read.users,canvases:read,canvases:write)

curl -fsSL https://claude.ai/install.sh \| bash

Or read the [documentation](../02-Claude-Code-CLI/code-home.md)

[Try Claude Code (opens in new tab)](https://claude.ai/code)[Developer docs (opens in new tab)](../02-Claude-Code-CLI/code-home.md)

Onboarding

Triage issues

Migrate code

``` Terminal-module-scss-module__gNncDq__pre
I'm new to this codebase. Can you explain it to me?

⏺︎ I'll analyze the Excalidraw codebase structure and provide a high-level overview.

⏺︎ Analyze(what: "Excalidraw codebase structure and provide a high-level overview of what it is, its main components, and how they're organized. Focus on understanding the project's purpose, architecture, and key features.")

Excalidraw is an open-source virtual whiteboard application with a hand-drawn style. It's designed for creating diagrams, wireframes, and collaborative drawings.

## Purpose
- Web-based drawing tool with infinite canvas
- Hand-drawn aesthetic with support for shapes, arrows, text
- End-to-end encrypted collaboration
- Works offline as a PWA (Progressive Web App)

## Architecture
The project is organized as a monorepo with these main components:

1. Core Package (packages/excalidraw)
- React component library for embedding Excalidraw in any application
- Handles drawing, rendering, and core functionality
- Uses roughjs for the hand-drawn style
- Includes export capabilities (PNG, SVG)

2. Web Application (excalidraw-app/)
- Full-featured web app at excalidraw.com
- Built on top of the core package
- Adds collaboration features, local storage, sharing

3. Support Packages
- common - Shared utilities and constants
- element - Element manipulation and type definitions
- math - Mathematical functions for drawing
- utils - General utility functions

4. Examples
- Integration examples (Next.js, browser script)
- Shows how to embed Excalidraw in different environments

5. Documentation (dev-docs/)
- API documentation
- Integration guides
- Component documentation

## Key Features
- Real-time collaboration with end-to-end encryption
- Export to various formats (PNG, SVG, JSON)
- Customizable drawing tools (rectangle, circle, arrows, freehand)
- Dark mode support
- Localization
- Library of shapes and components
- Arrow bindings and labels
- Image support

## Technology Stack
- React for UI
- TypeScript for type safety
- Firebase for collaboration backend
- Jotai for state management
- Vite for development and building
- IndexedDB/LocalStorage for offline storage

The architecture allows for both using Excalidraw as a component in other applications and as a standalone web application with additional features.
```

- ### Code onboarding

  Claude Code maps and explains large codebases in a few seconds. It uses agentic search to understand project structure and dependencies without you having to manually select context files.

- ### Turn issues into PRs

  Stop bouncing between tools. Claude Code works with GitHub, GitLab, and your command line tools to read issues, write code, run tests, and open pull requests. For Team and Enterprise plans using GitHub, [Code Review](https://www.anthropic.com/product/code-review) checks pull requests for bugs, and [Claude Ship](https://www.anthropic.com/product/claude-ship) (beta) helps get them ready to merge.

- ### Run multi-hour refactors and migrations

  Claude Code is designed to follow imports across the repo, run your tests, and keep going when something breaks, checking with you when it needs a decision.

## Meets you where you code

**Claude Code**

Opus · Claude Max

~/acme/apps

the login test fails in CI, can you fix it?

**Bash**(gh run view 482136 --log-failed)

FAIL login.test.ts: 401 Unauthorized

**Update**(src/auth/request.ts)

Added **1** line, removed **1** line

41 async function request(url) {

42 - const { token } = session

42 + const { token } = await refresh(session)

43 return fetch(url, withAuth(token))

44 }

The token expired mid-test. It now refreshes first.

✻︎ Baked for 14s

commit and open a PR

auto mode on(shift+tab to cycle)

### Start in your terminal

Super powerful terminal integration. Works with all your CLI tools alongside popular IDEs.

curl -fsSL https://claude.ai/install.sh \| bash

Or read the [documentation](../02-Claude-Code-CLI/code-home.md)

[Try Claude Code (opens in new tab)](https://claude.ai/code)[Developer docs (opens in new tab)](../02-Claude-Code-CLI/code-home.md)

apps

TSlocalizationUtils.ts

Claude Code

can you add tests for @localizationUtils.ts?

Read

localizationUtils.ts

src

Write

localizationUtils.test.ts

src

``` EditorScene-module-scss-module__7W_QyW__code
import { getSymbol } from './localizationUtils';

describe('getSymbol', () => {
  it('finds the symbol for a code', () => {
    expect(getSymbol('EUR')).toBe('€');
  });
});
```

Pondering…

Queue another message…

Opus MediumlocalizationUtils.tsAuto

### Integrate with your editor

A native extension for VS Code (+ Cursor, Devin Desktop), and a terminal plugin for JetBrains IDEs.

[VS Code (opens in new tab)](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code)[JetBrains (opens in new tab)](https://plugins.jetbrains.com/plugin/27310-claude-code-beta-)

**acme/apps** / Fix menu focus

The Tab key skips the menu. Can you fix it?

I can reproduce it. `Nav.tsx` stops every Tab press while the menu is open, so focus never reaches its links.

src/components/Nav.tsx

18 function onKeyDown(event) {

19 - if (event.key === 'Tab') event.preventDefault()

19 + if (event.key === 'Escape') closeMenu()

20 }

The change is small: Escape closes the menu, and Tab moves on its own again.

The mobile menu has the same bug. Fix it too?

Describe a task or ask a question

9:41

**Fix menu focus**

The Tab key skips the menu. Can you fix it?

Edited a file

Fixed. Tab reaches every link, and Escape closes the menu.

The mobile menu has the same bug. Fix it too?

*1*Yes, fix both

*2*Not in this PR

### Access anywhere

Quick access from browser, mobile app, or Claude on desktop. Great for parallel work or on-the-go coding.

[Open in browser (opens in new tab)](https://claude.ai/code)[Download app](https://www.anthropic.com/download?from=claude_code)

## Kick off coding tasks in Slack

[Add to Slack (opens in new tab)](https://slack.com/oauth/v2/authorize?client_id=1601185624273.8899143856786&scope=app_mentions:read,assistant:write,channels:history,channels:read,chat:write,files:read,files:write,groups:history,groups:read,im:history,im:read,im:write,mpim:history,reactions:write,users:read,users:read.email,commands,search:read.public&user_scope=bookmarks:read,channels:history,channels:read,chat:write,emoji:read,files:read,groups:history,groups:read,groups:write,im:history,im:read,im:write,links:read,mpim:history,mpim:read,mpim:write,mpim:write.topic,pins:read,reactions:read,reactions:write,remote_files:read,team:read,users:read,users:read.email,search:read.public,search:read.private,search:read.im,search:read.mpim,search:read.files,search:read.users,canvases:read,canvases:write)[Learn more](https://www.anthropic.com/claude-for-slack)

## What developers are saying

- 

  > “Claude Code has dramatically accelerated our team's coding efficiency. I can now write EDA code in a notebook—pulling data, training a model, and evaluating it with basic metrics—and then ask Claude to convert that into a Metaflow pipeline. This process saves 1-2 days of routine (and often boring!) work per model.”

  Anton Biryukov, Staff Software Engineer

  [Read story](https://www.anthropic.com/customers/ramp)

- 

  > “With Claude, we're not just automating customer service—we're elevating it to truly human quality. This lets support teams think more strategically about customer experience and what makes interactions genuinely valuable.”

  Fergal Reid, VP of AI

  [Read story](../18-Industry-UseCases/customers-intercom.md)

- 

  > “Claude Code is moving our team up a level: we decide what needs to happen, and smooth the process so it can build and verify end-to-end. A big part of my job now is to keep as many instances of Claude Code busy as possible.”

  Simon Last, Co-founder

  [Read story](../18-Industry-UseCases/notion.md)

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

- 

## Connects with your favorite command line tools

Your terminal is where real work happens. Claude Code connects with the tools that power development—deployment, databases, monitoring, version control. Rather than adding another interface to juggle, it enhances your existing stack.

## FAQ

### How do I get started with Claude?

You can access Claude Code with a Claude Pro, Max, or Ultra plan, a Team or Enterprise plan, or a Claude Console account. [Download Claude Code](../02-Claude-Code-CLI/code-home.md) and sign in with your respective Claude or Console credentials.

### What kind of tasks can Claude Code handle?

Claude Code can handle routine work like bug fixes and testing, and larger jobs like refactors and new features that are long-running and asynchronous.

You set the direction as the architect and orchestrator, and Claude Code does the work. Describe what you want and it plans, writes code, runs tests, and opens pull requests. It can work on several tasks at once, and surface decisions you need to make for it to keep going.

### How does Claude Code work with my existing tools?

Claude Code runs in your terminal and works alongside your preferred IDE and development tools without requiring you to change your workflow. Claude Code can also use command line tools (like Git) and MCP servers (like GitHub) to extend its own capabilities using your tools.

### Is Claude Code secure?

Claude Code is designed to work within limits you set. Permission modes, allow and deny rules, and hooks decide what runs with or without your approval. In auto mode, safeguards check higher-risk actions before they run and block the ones they flag as risky. In independent evaluation, we and external red teams were not able to demonstrate a successful prompt injection attack against Claude Code in auto mode. Auto mode relies on classification systems and does not eliminate risk.

### What are the system requirements to run Claude Code?

Claude Code works on macOS, Linux, and Windows. [See full system requirements](../01-Getting-Started/setup.md#system-requirements).

### How much does Claude Code cost?

When used with a Claude Console account, Claude Code consumes API tokens at [standard API pricing](../17-Billing-Plans/pricing.md#api).

### Does Claude Code work with the Claude desktop app?

Yes. Pro, Max, Ultra, Team, and Enterprise users can access Claude Code on the [Claude desktop app](https://claude.com/download?from=claude_code).

### What is fast mode on Claude Code?

Fast mode is a high-speed configuration for select Claude models, delivering lower-latency responses at a higher cost per token. You can use it in Claude Code:

- On consumption-based plans.
- Via usage credits for users on subscription plans.

See [the docs](../02-Claude-Code-CLI/fast-mode.md) for supported models and pricing.

## Get the technical rundown


### Claude Code documentation

Developer docs


### Common workflows

Developer docs


### Technical blog for people building with Claude

claude.dev


### Using CLAUDE.md files

Blog


### Introduction to agentic coding

Blog


### Fix software bugs faster with Claude

Blog

## Create what’s exciting. Maintain what’s essential.

Use Claude Code where you work

Get Claude Code

- [Desktop](https://www.anthropic.com/download?from=claude_code)
- [VS Code](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code)
- [JetBrains](https://plugins.jetbrains.com/plugin/27310-claude-code-beta-)
- [On the web](https://claude.ai/code)
- [Slack](https://slack.com/oauth/v2/authorize?client_id=1601185624273.8899143856786&scope=app_mentions:read,assistant:write,channels:history,channels:read,chat:write,files:read,files:write,groups:history,groups:read,im:history,im:read,im:write,mpim:history,reactions:write,users:read,users:read.email,commands,search:read.public&user_scope=bookmarks:read,channels:history,channels:read,chat:write,emoji:read,files:read,groups:history,groups:read,groups:write,im:history,im:read,im:write,links:read,mpim:history,mpim:read,mpim:write,mpim:write.topic,pins:read,reactions:read,reactions:write,remote_files:read,team:read,users:read,users:read.email,search:read.public,search:read.private,search:read.im,search:read.mpim,search:read.files,search:read.users,canvases:read,canvases:write)

curl -fsSL https://claude.ai/install.sh \| bash

Or read the [documentation](../02-Claude-Code-CLI/code-home.md)

[Try Claude Code (opens in new tab)](https://claude.ai/code)[Developer docs (opens in new tab)](../02-Claude-Code-CLI/code-home.md)
