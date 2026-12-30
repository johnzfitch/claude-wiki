---
title: "Unhobbling agent harnesses"
source_url: https://claude.dev/blog/unhobbling-agent-harnesses
description: "Common anti-patterns to avoid."
published: 2026-12-08
updated: 2026-12-30
---

# Unhobbling agent harnesses

Common anti-patterns to avoid.

Author: Lance Martin (Member of Technical Staff)

Agent harnesses need to balance *adding structure* with *getting out of Claude’s way*.

Harness engineering often involves *adding structure*, such as prescriptive instructions, to patch model limitations or fix observed agent failures. But, as Claude gets more capable, it’s important to *get out of Claude’s way* by removing structure that is no longer helpful (Figure 1).

This article identifies several harness anti-patterns that hobble frontier models. We also share two commands, [harness-audit and prompt-audit](#applying-this-guidance), in the [claude-api skill](https://github.com/anthropics/skills/tree/main/skills/claude-api) to help you find and fix them.

[Video: The “goldilocks” zone of harness structure changes from model to model.](https://claude.dev/media/ed673d996eff9552dbc1d0c6153c8fd47d3117c597fa7895be4d9cc88924e1a7.mp4) — A conceptual plot of performance against harness structure. A newer model’s curve peaks higher and at less structure than an earlier model’s, so the harness that was just right for the earlier model now over-constrains the newer one.

## Patching a gap that Claude no longer has

Claude has gotten better at checking its work and longer-horizon tasks, which has turned yesterday’s best practices into today’s anti-patterns. The patches below now often add cost without adding any performance gains.

### Verification rituals

Earlier Claude models [would call work completed without checking it](../../engineering/effective-harnesses-long-running-agents.md). To address this, harnesses added structure in the form of prescriptive instructions like “double-check your work.”

More advanced models, starting with the Opus 5 release, began to check their own work without being asked. We now recommend in our documentation to [remove these types of verification ritual instructions](../../api-guides/build-with-claude/prompt-engineering/prompting-claude-opus-5.md#task-scope-and-over-verification).

To demonstrate the negative effects, we used a verification ritual on a toy support-desk benchmark. When we injected a ritual telling Claude Opus 5.5 to look an order up again after any refund or escalation, we saw cost increase \~23% due to unnecessary lookups without any gain in performance (Figure 2).

*[Image: An agent loop in which a double-check line in the prompt adds a repeat order lookup. A bar chart shows cost per ticket rising 23%, from 1.59¢ without the ritual to 1.95¢ with it.]*

*On a support-desk benchmark, a verification ritual telling the agent to look the order up again after any refund or escalation raised cost by \~23% per ticket on average across all 44 tickets.*

### Redundant review steps

Earlier Claude models were less reliable at long-horizon tasks. This could be mitigated with harnesses that added structure such as prompting Claude to review *intermediate* actions or work stages to steer its next decision. For example, when building a game maker with Claude Opus 4.5, [we added an evaluator agent](../../engineering/harness-design-long-running-apps.md) to test the app after each build stage.

With Claude Opus 4.6, we moved this evaluator from the intermediate build stages to a single work completion check of the final application. Now you can use harness features, such as [`/goal`](../../claude-code/goal.md) in Claude Code and [dynamic workflows](../../api-guides/managed-agents/workflow-runs.md) in Claude Managed Agents (beta), to do those final completion checks.

On our support-desk benchmark, a reviewer that checks every tool call raised cost per ticket by \~89% and didn’t improve accuracy (Figure 3).

*[Image: An agent loop in which a reviewer model checks every tool call before it reaches the tools. A bar chart shows cost per ticket rising 89%, from 1.81¢ without the reviewer to 3.42¢ with it.]*

*On our support-desk benchmark, a reviewer model checking every tool call raised cost \~89% per ticket on average over the baseline harness.*

### Reasoning scaffolds

Before built-in thinking, Claude could only reason in its visible output. Harnesses added structure that told Claude to think out loud or brainstorm in specific `<brainstorm>` tags. Later, harnesses also could use dedicated [“think” tools](../../engineering/claude-think-tool.md) to enable thinking between tool calls.

Starting with Claude 4 models, [interleaved thinking](../../api-guides/build-with-claude/extended-thinking.md) let Claude reason between tool calls natively, and dedicated think tools became unnecessary in most cases. With [Opus 5.5](../../api-guides/build-with-claude/prompt-engineering/prompting-claude-opus-5-5.md), instructions that ask Claude to write out its reasoning may even cause a request to be declined.

## Telling Claude how to solve problems

Structure can prescribe how Claude solves a problem, but now Claude can often find a better solution on its own (Figure 4).

[Video: Harnesses can constrain Claude by specifying a particular way to solve problems](https://claude.dev/media/be194e02c6999b9f745be927c743ef70c5516f51234b81de6518c56cbce82017.mp4) — An agent loop with a “Fixed steps” box on the tool call. Beside it, a long five-step route and Claude’s shorter two-step path both lead from Start to Done.

### Fixed process guidance

Earlier Claude models often needed guidance on how to do a task. Harnesses added this structure in code, such as a [workflow](../../engineering/building-effective-agents.md) with a fixed order of steps, or as rules. In our game maker, Claude Opus 4.5 needed [long builds split into sprints](../../engineering/harness-design-long-running-apps.md) to stay coherent, and Claude Code used rules to prevent mistakes such as deleting files.

For models like Claude Opus 5 and Claude Fable 5, Claude Code removed [over 80% of its system prompt](new-rules-of-context-engineering.md), including many fixed rules, with no measurable loss on coding evaluations. The change moved judgment from the prompt to Claude.

For example, the old Claude Code system prompt told Claude to avoid comments by default. That rule was decided in advance, so it could be wrong for a codebase with detailed docstrings. The prompt that replaced it told Claude to match the surrounding code’s “comment density, naming, and idiom,” so Claude decided based on the codebase context.

Our formalizations of [Fermat’s Last Theorem](safely-scaling-multi-agent-teams.md) (FLT) show a similar shift. In our [first formalization](../../research/2026/formalizing-fermats-last-theorem.md), agents lost track of the project in several early attempts. We added structure by switching to Prove2Me, a platform that organized how agents split and tracked the work. An internal research model roughly comparable to Claude Fable 5.1 then completed the proof. In a [later run](safely-scaling-multi-agent-teams.md), we replaced Prove2Me with general tools, like git and a SQL database. An early version of Fable 5.2 chose how to coordinate the team (Figure 5). Starting with parts of the earlier proof, the team finished faster and used one-third of the output tokens.

[Video: For the formalization of FLT, we gave Claude a database but did not tell Claude how to use it. The lead agent set up tables that the 1,000-agent team wrote to (red) and read from (green).](https://claude.dev/media/996a30494cb2f3ede1c24e67fe2c93f6e9129a71e844fe732131edd6a2acaf38.mp4) — Animation of a 30-hour run. A database starts empty. The lead agent sets up tables called announce, assign, notes, subtasks and landed, and other tables follow. A team of 1,000 agents writes to the tables, shown as red lines running down from the team to each table, and reads from them, shown as green lines running down from each table to the same team. By hour 30 the count is 36,612 writes and 311,734 reads. Notes is the busiest table, with 20,625 writes and 177,177 reads.

### Narrow tools

Tools shape how Claude solves a problem by determining which actions it can take. Narrow tools can help less capable models by making a specific action easy to find and use. For example, a messaging tool gives agents a clear way to communicate.

But as Claude gets more capable, [a narrow tool can become a ceiling](seeing-like-an-agent.md) because its author decides in advance what it can do. More capable models can make better use of general tools, which often pair a simple interface Claude understands well with a wide range of uses.

In our [FLT](safely-scaling-multi-agent-teams.md) work, we gave agents a shared SQL database instead of a messaging tool. Claude created database tables for announcements, assignments, notes, subtasks, and finished work (Figure 5).

### Mis-calibrated sub-agents

Harnesses can also shape how Claude solves problems by dividing the work. With earlier models, harnesses sometimes added structure that split context across pre-defined sub-agent roles and enforced sub-agent delegation decisions.

Claude has gotten better at context management and [delegates to sub-agents without being told](../../api-guides/build-with-claude/prompt-engineering/claude-prompting-best-practices.md#subagent-orchestration). Across several enterprise deployments, we [found](../../blog/2026/when-to-fold-subagents-into-main-loop.md) that a single agent using skills to manage its context often outperformed a pre-defined team of specialist sub-agents.

On our support-desk benchmark, requiring Claude to send fact-finding to a specialist, rather than just making one available, raised cost per ticket by \~55%. The specialist ran its own lookups, and Claude often looked up the same order anyway (Figure 6).

*[Image: An agent loop in which a must-delegate line in the prompt sends work to a specialist agent that runs its own lookups, while Claude’s own lookups continue. A bar chart shows cost per ticket rising 55%, from 1.63¢ without the mandate to 2.52¢ with it.]*

*On our support-desk benchmark, a mandate to delegate fact-finding to a specialist raised average cost per ticket \~55% over the same harness with the specialist offered but not required.*

## Hiding or distorting resource signals

To decide how to solve a problem, Claude often benefits from knowing how much time it has, how much it can spend, and how hard to work. Harnesses can hide or distort these signals (Figure 7).

[Video: Claude can’t plan around a limit it can’t see, and a limit that’s too small stops the work early](https://claude.dev/media/9dba267cb8c0784bcc275a54cac28d852db79741caf18053a2f1eaf6b43e43b1.mp4) — Three paths from Claude to Done. A hidden limit cuts the work off, a visible limit that is too small makes Claude wrap up early, and a visible limit sized to the work lets it finish.

### Undersized token budgets

Harnesses can add structure that limits Claude’s work output, such as a fixed token budget. Token use varies by model and a budget sized for one model may be too small for another.

For example, thinking, which can increase output [tokens per request](../../api-guides/models/opus-5-6/migration-guide.md), was off by default with Claude Opus 4.8 and earlier Opus models. With Opus 5.5, it’s always on.

When a budget is too small for the task, Claude may stop before the work is done. On our support-desk benchmark, we gave Claude a 6,000-token budget for a shift of 12 tickets and showed it a countdown.

Nothing enforced the limit, but as the countdown ran low, Claude stopped and wrote hand-off notes that nothing picked up. It resolved only 41% of the last five tickets in each shift, compared with 100% for a 40,000-token budget (Figure 8).

*[Image: An agent loop in which a 6,000-token countdown arrives with tool results and Claude writes a hand-off note that nothing picks up. A bar chart shows late-shift tickets resolved falling 59 points, from 100% with a 40,000-token budget to 41% with a 6,000-token budget.]*

*On our toy support-desk benchmark, a 6,000-token budget for a shift of 12 tickets left 37 of 90 late-shift tickets resolved (41%), against 90 of 90 with the same countdown from 40,000 tokens. Late shift means the last five tickets, over 18 shifts.*

### No sense of time

Harnesses can add structure that limits how long Claude can work, such as a timeout. Without a clock that shows elapsed time against that limit, Claude can misjudge how long it has worked. It may start work it can’t finish before the timeout, or stop when it still has time to check its work.

Opus 5.5 is [highly responsive to elapsed time](../../api-guides/build-with-claude/prompt-engineering/prompting-claude-opus-5-5.md#time-signals-for-multiagent-harnesses) when a harness shows it. This is useful for managing sub-agents, where Claude has to make decisions about how to use its allotted time. With a time budget, Claude can pace its work and keep more sub-agents working in parallel to finish sooner.

### Boosters

Earlier models were less responsive to instructions. Harnesses added structure to elicit effort from Claude, including instruction boosters like IMPORTANT, MUST, or CRITICAL.

Claude has since become [more responsive](../../api-guides/build-with-claude/prompt-engineering/claude-prompting-best-practices.md#tool-usage) to the system prompt, and you can use the [effort parameter](../../api-guides/build-with-claude/effort.md) to control how much work it does. Boosters are now a secondary, uncalibrated effort signal. In our support-desk benchmark, “be extra careful on every ticket” added a check of the customer’s refund history on refund tickets, raising cost about 11% (Figure 9).

*[Image: An agent loop in which a be-extra-careful line in the prompt adds a refund-history check. A bar chart shows cost per ticket rising 11%, from 1.59¢ without the booster to 1.77¢ with it.]*

*On our support-desk benchmark, a booster telling the agent to be extra careful on every ticket raised cost 11% per ticket on average.*

## Adding and removing structure

### Overall guidance

Here is our current guidance for how to resolve and avoid these anti-patterns.

**Verification**

- [Run checks](claude-code-team-thinks-verification.md) on finished work against clear completion criteria.
- Send specific verification failures back to Claude, and limit retries.
- Avoid redundant verification instructions or intermediate quality review steps.

**Effort**

- Control how hard Claude works with [effort](../../api-guides/build-with-claude/effort.md).
- Avoid boosters (IMPORTANT, MUST, CRITICAL) and scripted reasoning.
- If work looks shallow, try higher effort before adding instructions.

**Process guidance**

- Give Claude the goal, [the reasons behind it](../../api-guides/build-with-claude/prompt-engineering/claude-prompting-best-practices.md#add-context-to-improve-performance), and completion criteria.
- Avoid prescribing steps unless their order or completeness matters.
- Remove outdated rules.
- For the rules you keep, say when they apply and why.

**Tool design**

- Give Claude general tools with simple interfaces (e.g., shell or SQL).
- Avoid overlapping, single-purpose tools.
- Keep narrow tools that enforce a boundary or that testing shows are useful.

**Multi-agent**

- Tell Claude [when sub-agent delegation is worthwhile](../../api-guides/build-with-claude/prompt-engineering/prompting-claude-opus-5.md#controlling-subagent-spawning).
- Avoid mandatory delegation.
- Let Claude [divide work by the context each part needs](../../blog/2026/when-to-fold-subagents-into-main-loop.md).
- Avoid fixed sub-agent roles (e.g., roles that mirror your org chart).

**Resource signals and persistence**

- Show Claude the real time and token limits it should plan around.
- Say whether to finish quickly or use the resources available.
- If Claude [stops early](../../api-guides/build-with-claude/prompt-engineering/prompting-claude-fable-5-2.md), name the kinds of stops to avoid, but keep required approvals.
- Avoid resource limits that are too small for the task, but keep hard limits as backstops.

### Applying this guidance

We also capture this guidance in a [skill](https://github.com/anthropics/skills/tree/main/skills/claude-api) that can be run in Claude Code. To [audit your Claude Code instructions](rethinking-claude-code-best-practices.md#remove-unnecessary-instructions), such as `CLAUDE.md` and skills, update in your terminal, run this in a session:

```text
$ claude update
$ claude
> /doctor prompt-audit
```

For custom harnesses built on [Claude Platform](../../api-guides/home.md), run the following commands in your agent’s working directory to check prompts, tool descriptions, or skills:

```text
$ claude update
$ claude
> /claude-api prompt-audit
```

You can also check the harness code itself for anti-patterns:

```text
> /claude-api harness-audit
```

We planted eight anti-patterns in our support-desk benchmark one at a time and ran the matching audit on each. On average, the audit commands reduced cost per ticket by about 23% (Figure 10). We planted these patterns ourselves, so treat this as illustrative.

*[Image: Two bar charts. Cost per ticket is 2.23 cents with the anti-patterns and 1.72 cents after the audits, down 23%. Accuracy is 99.1% with the anti-patterns and 99.9% after the audits, up 0.8 points.]*

*On our support-desk benchmark, the audits cut cost per ticket by about 23% and accuracy rose around 0.8 points. Each bar averages five prompt and three harness patterns, each injected and measured separately.*

We’ve found these guidelines to be generally useful, but they may not apply to every harness. To measure the effect on your own harness, run evals before and after applying the audits’ suggested changes, and compare score and cost. To find problems with your harness outside the scope of the guidance here, let Claude tell you.

In unattended runs, give Claude a tool to report problems with its task or environment, such as a missing file, a credential that doesn’t work, or a tool that fails without an error. These reports can reveal harness problems you might otherwise miss. `/claude-api harness-audit` suggests adding this tool to unattended harnesses that don’t have one. If your project keeps the reports, the audit uses them as evidence.

Over time, this guidance and the “goldilocks” zone of harness structure change as Claude gets more capable. These commands are updated to capture our best, current guidance, so you can continue to use these commands to calibrate your prompts and harnesses to Claude’s capabilities.
