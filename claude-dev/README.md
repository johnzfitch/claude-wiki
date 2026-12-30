# claude.dev

Anthropic's blog for developers, by year; the Champion Kit and a gallery of Claude Code mods.

## 2026

- [Getting the most out of Opus 5.6](2026/getting-the-most-out-of-opus-5-6.md) (2026-12-21): How to hand Opus 5.6 bigger jobs, work from drawings and screenshots, and keep long runs in check.
- [Rethinking Claude Code best practices](2026/rethinking-claude-code-best-practices.md) (2026-12-16): Our best practices moved from the prompt to your setup. Here’s how to set up long-running sessions that are more secure, stay on task, and end up with code that passes your checks.
- [Our PRs doubled every 45 days. Here's how code review kept up.](2026/our-prs-doubled-every-45-days.md) (2026-12-08): From June to October, across the Claude Code CLI and the Claude web, desktop, and mobile apps, the rate at which we revert changes went down by about two thirds, while we landed more than seven times…
- [Unhobbling agent harnesses](2026/unhobbling-agent-harnesses.md) (2026-12-08): Common anti-patterns to avoid.
- [A practical guide to shipping with Claude Code](2026/the-work-after-you-open-a-pr.md) (2026-11-24): After you open a pull request, hand the follow up to Claude Code using /ship. Here's how to dial in your preferences to stay in flow.
- [Using a "chaos loop" to harden the Claude Docs launch: 60 server errors across billions of requests](2026/chaos-loop-claude-docs-launch.md) (2026-11-17): Claude Docs is a doc editor that you, your teammates, and Claude all work in together. The interesting part is that a Claude session anywhere, from chat to Claude Code, can open the same doc and…
- [How the Claude Code team thinks about verification](2026/claude-code-team-thinks-verification.md) (2026-11-16): How end-to-end, property and differential tests let coding agents verify their work with evidence, and what the Claude Code team does to keep its verifiers honest.
- [Safely scaling multi-agent teams with Claude Fable 5.2](2026/safely-scaling-multi-agent-teams.md) (2026-11-09): How a team of 1,000 agents running an early version of Claude Fable 5.2 reproduced a formal proof of Fermat's Last Theorem with general tools, a shared database, and layered safety controls.
- [Which Claude model should you build with? Fable, Opus, Sonnet, or Haiku](2026/which-claude-model-should-you-build-with.md) (2026-11-09): Which Claude model to pick, what they cost, and how to use them together.
- [How the Claude Code team does code review](2026/solving-code-review-at-anthropic.md) (2026-10-15): How do you review code at the volume agents produce it? On the Claude Code team, once we had high coverage and deep reviews, we started optimizing for the minimum amount of human review time that…
- [Building effective agent automations](2026/building-effective-agent-automations.md) (2026-10-08): A reference implementation walkthrough with common failure modes
- [Claude Code in the cloud: a field guide to cloud sessions](2026/claude-code-in-the-cloud.md) (2026-10-06): What changes when Claude Code runs on its own machine, the workflows where that pays off, and how to connect GitHub on the first try.
- [Getting started with Claude Code mods](2026/getting-started-with-claude-code-mods.md) (2026-10-01): Build your first Claude Code mod from an empty folder, then see what else the API can do.
- [Automating eval design and hillclimbing with Claude](2026/automating-eval-design-and-hillclimbing.md) (2026-09-28): Principles for designing evals and hillclimbing against them without fooling yourself, and how the claude-api skill's build-eval and hillclimb commands put them to work.
- [Building with Claude Sonnet 5.5](2026/building-with-claude-sonnet-5-5.md) (2026-09-28): When to choose Sonnet over Opus, what it costs, and how to tune it.
- [Using Claude Code: Spending your effort](2026/spending-your-effort.md) (2026-09-25): What effort really is and when to use which level in Claude Code, from my own tests of three builds and a deep dive into Terminal-Bench 3.0 on Opus 5.5 and Fable 5.1.
- [What a task costs on Opus 5.5](2026/what-a-task-costs-on-opus-5-5.md) (2026-09-25): Opus 5.5 costs less per token than Opus 5.
- [How we made claude.ai 3x faster in two weeks](2026/how-we-made-claude-ai-faster.md) (2026-09-23): Once Claude can measure something, it can make it faster. So we kept finding more things to measure.
- [Getting the most out of Opus 5.5 in Claude and Claude Code](2026/getting-the-most-out-of-opus-5-5.md) (2026-09-22): How to prompt Opus 5.5, steer a long run, and check your results in Claude apps and Claude Code.
- [The new rules of context engineering for Claude 5 generation models](2026/new-rules-of-context-engineering.md) (2026-07-24): We removed over 80% of Claude Code's system prompt for more advanced models. How to apply the lessons we learned to your own context engineering in Claude Code and with your own agents.
- [Lessons from building Claude Code: How we use skills](2026/lessons-how-we-use-skills.md) (2026-06-03): What we learned building and scaling hundreds of skills internally at Anthropic.
- [A harness for every task: dynamic workflows in Claude Code](2026/harness-every-task-dynamic-workflows.md) (2026-06-02): Claude Code can now write and orchestrate its own multi-agent harness on the fly. Here's how dynamic workflows work, and the patterns that get the most out of them.
- [Using Claude Code: The unreasonable effectiveness of HTML](2026/unreasonable-effectiveness-of-html.md) (2026-05-20): How and why members of the Claude Code team use HTML instead of Markdown to produce richer, more readable, and easily shareable outputs.
- [Lessons from building Claude Code: Prompt caching is everything](2026/lessons-prompt-caching-is-everything.md) (2026-04-30): Best practices for optimizing prompt caching in Claude Code, including how to most effectively structure your prompt, use tools, and layer on compaction.
- [Seeing like an agent: how we design tools in Claude Code](2026/seeing-like-an-agent.md) (2026-04-10): Learn how the Claude Code team designs, tests, and evolves tools by thinking from the model's point of view.

- [Claude Code Champion Kit](champion-kit.md): For the engineer everyone asks about Claude Code: demos for your repo, a playbook, a plugin that does the prep, and a report for your lead.
- [mods](mods.md): Mods are small TypeScript functions that ship inside Claude Code plugins. See the mods Claude Code launches with, and how to build your own.
- [claude.dev Terms of Use](terms.md): Terms of use for claude.dev.
