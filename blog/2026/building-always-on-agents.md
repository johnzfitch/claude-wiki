---
title: "Building always-on agents"
source_url: https://claude.com/resources/articles/building-always-on-agents
description: "Learn the agentic AI architecture behind always-on agents: an event inbox, timers, memory, permissions, and an outbox, and how they fit together in one cycle."
published: 2026-11-13
---

# Building always-on agents

By William Hu

Always-on agents run indefinitely, deciding how and when to act across many sessions. This guide walks through their core primitives and how they fit together.

Over the past few months, we’ve seen a resurgence of always-on agents.

Always-on agents are stateful and proactive, meaning they manage context across sessions and take actions without direct supervision. Underneath, they run on the same [core loop](../../engineering/building-effective-agents.md) as other agents.

> **Definition: What is agentic AI architecture?**
>
> Agentic AI architecture is the system design around a model’s agent loop: the components that decide when the agent runs, what it can use and remember, what it’s allowed to do, and how its work reaches people.

The difference is the surrounding architecture, which is built from primitives that control when the agents wake up, what carries over between runs, and how their work reaches the user.

The resurgence is largely due to recent model advancements, which have made always-on agents more practical to run. First, the latest models have better judgment: they’re more reliable at understanding user intent and knowing when to check in. Second, intelligence is becoming cheaper, with long-horizon tasks benefiting the most. For example, on [one long-horizon coding benchmark](../../api-guides/about-claude/models/optimizing-for-cost-and-intelligence.md), Opus 5.5 cost 78% less per solved task than Opus 5, compared with 40% less on typical workloads.

Customers have started to ask us how to integrate this type of experience into their own products. Some companies want to make their existing agents more proactive, while others are looking to [build them from the ground up](https://claude.dev/blog/building-effective-agent-automations/).

This post breaks down the primitives behind always-on agents and walks through how they fit together.

## The cycle behind the always-on agent

An always-on agent runs as a repeating cycle of brief runs separated by long stretches asleep. An always-on agent is not actually “always on.” This is just a description of the user experience.

Each period of work is called a **run**: the agent receives an event, completes its task, and then saves information about what happened. A run works inside a **session**, which is the transcript of messages and tool calls. Once the run is finished, the agent goes back to sleep, and the cycle repeats indefinitely.

*[Image: Animated diagram of an always-on agent’s timeline: long stretches asleep with no tokens spent, broken by brief runs. Each run has four steps: an event arrives, a session starts, the agent loop runs, and the run writes back to stored state that carries over between runs.]*

## The core primitives

The surrounding architecture of an always-on agent has five core primitives: an event inbox, timers, memory, permissions, and an outbox.

> **Ways to build**
>
> You can custom build these using the Messages API or [Agent SDK](../2025/building-agents-claude-agent-sdk.md), or use Claude Managed Agents (beta) to run the loop and access hosted components for scheduling, memory, and permissions.
>
> The first option provides you the most flexibility, but also the most ownership, over the [agent infrastructure](dont-let-infrastructure-slow-agent-build.md). The second option can accelerate your build, but you may still need to build some pieces yourself. The article below assumes a custom build. We walk through the Claude Managed Agents approach at the end.

Let’s take a look at each component.

### Event inbox

The event inbox is a durable list that every event source writes to, so a single worker can start runs without losing or duplicating events. Most AI agents only run when the user sends a message. In contrast, always-on agents can be triggered by many types of events, including webhooks, scheduled tasks, and background jobs.

One tempting approach is to have each event source call the agent directly, but that has a few failure modes. For example, two events arriving at the same time can start competing runs, and a crash can lose an event entirely.

This is where the event inbox comes in. Instead of calling the agent, every source sends an event to an inbox, where a worker picks it up.

The simplest version has three components:

- A durable list of events, usually a database table;
- A handler, usually an HTTP endpoint, that writes events to the list; and
- A worker, usually a background service, that reads from the list.

The inbox should track the status of each event, and events can be deduplicated based on unique identifiers from the source. A relational database works well for the inbox, with every event appended as a new row. We recommend starting with one inbox per user, but you can split this further if you need more parallelism.

*[Image: Diagram of the event inbox. A handler (an HTTP endpoint) writes each event to the inbox, a database table that tracks status and drops duplicates, and wakes the worker. The worker reads what’s pending, starts the run, waits for it to finish, and marks the events done.]*

When a new event comes in, the handler writes the event to the inbox and wakes the worker. The worker reads whatever is pending and starts a run. Events that continue earlier work, such as a reply from the user, resume an existing session, while everything else starts a new session.

From there, the worker passes the events to the agent loop, waits for the run to finish, and marks the corresponding events as done. The implementation details can get tricky, so here are a few best practices:

- **The handler should acknowledge events quickly**. Some sources, such as webhook providers, treat slow responses as failures. The handler can still run lightweight checks, but any deeper verification, such as checking for prompt injection, should be done during the run.
- **The inbox should be the source of truth**. When the worker is woken up, it should pull the latest events from the inbox first. That way, if the worker dies mid-run, a new one can pick up the same event and retry.
- **An inbox should only have one active worker at a time**. This prevents two runs from duplicating work or overwriting each other. When a new event shows up mid-run, you can either push it to the next run, fold it into the current run, or interrupt and restart.
- **The worker should batch pending events together.** For example, if the user sends several messages in a row, the worker can merge them into a single run, so the agent only needs to reply once.

### Timers

Together with the event inbox, timers let always-on agents be proactive. Timers generally fall into one of two categories: **follow-ups** or **schedules**. A follow-up is a deadline that the agent sets for itself, such as checking in on a reply. A schedule, on the other hand, is a recurring task that happens on a known cadence, such as a daily newsletter.

Timers live in their own durable store, usually another database table, separate from the inbox. The inbox should only hold events that are ready to be worked on. A follow-up and a schedule can share a similar schema, but a schedule needs to track its recurrence as well.

*[Image: Diagram of timers. A run sets a timer in a database table, either a follow-up set by the agent or a schedule set by the user. A scheduler finds what’s due and adds an event to the event inbox, which starts the next run.]*

A timer doesn’t initiate a run on its own. Instead, a scheduler, usually a background service, polls the store at a fixed interval and fires anything that’s due. On each pass, the scheduler:

1. Scans the store and finds timers that are due.
2. Updates each timer based on its category.
   1. A follow-up should be marked as done.
   2. A schedule should get its due time updated to the next occurrence.
3. Adds an event to the inbox and wakes the worker.

For the scheduler, you can either build your own service or use a durable execution engine.

### Memory

Always-on agents work across many disjointed runs and rely on memory to maintain continuity.

Similar to the event inbox and timers, memory should have its own store. In our products, such as Claude Code’s [auto memory](../../claude-code/memory.md) and the Messages API’s [memory tool](../../api-guides/agents-and-tools/tool-use/memory-tool.md), this is implemented as a directory of files. For an always-on agent, the directories should map to durable storage, usually a database or an object store. This way memories outlive the worker.

As a rule of thumb, memory should only hold what the agent can’t look up again. If something already lives in another system, such as an issue tracker, you should save a pointer instead. Here is a breakdown of the types of memory an always-on agent should store:

- **User instructions:** Any instructions from the user about agent behavior should be saved in their own file and loaded at the start of every run. The user won’t always be around to steer the agent, so the instructions have to carry over between runs.
- **User notes:** The agent should save what it’s learned about the user, such as their role, their preferences, or any corrections they’ve given. You can start with one file and move to several small files as the notes grow. In the latter case, only an index is loaded at the start of each run, but the agent can pull the individual files into context when it needs more details.
- **Past messages:** The agent should keep track of what it’s already told the user so nothing is repeated. It can either store this in a separate file that’s loaded at the start of each run, or have the worker load the agent’s last few messages with the user.
- **Task progress:** For each ongoing task, the agent should keep a progress file that covers what’s been done and what’s left. Any new run can then read that file and pick up where the previous run left off. Similar to user notes, only an index is loaded at the start of each run, but the agent can pull the individual files into context when it needs more details.

The diagram below shows one example setup.

*[Image: Diagram of an example memory setup as a directory of files. instructions.md, index.md, and reported.md are loaded at the start of every run, while the notes/ and progress/ folders are read when needed. The agent writes to memory during the run.]*

All of the above describes memory that’s saved during a run. You can also add dreaming, which reviews past sessions to curate memories. Dreaming can replace outdated entries and find patterns that only show up across many runs. If you’re interested in learning more, our [post on agent memory](../../engineering/components-of-agent-memory.md) covers this in more detail.

#### Inside the context window

Before doing any work, the agent loads the system prompt, tool definitions, and memory files. This initial context “overhead” is included in every run, so we recommend keeping it lean and using [prompt caching](../../api-guides/build-with-claude/prompt-caching.md) to lower costs.

A new session starts only with this context overhead and the events that triggered the run. An existing session, on the other hand, brings back the messages and tool calls from its earlier runs.

If a session becomes too long, you can either [compact the older messages](../../api-guides/build-with-claude/compaction.md) or start a new session. Both approaches lose detail, so anything that needs to persist should be saved to memory along the way.

*[Image: Animated chart of context used over time. A fixed band for the system prompt, tools, and memory is present on every run. An existing session brings back its whole transcript and grows until compaction turns the older transcript into a summary.]*

### Permissions

Permissions are where always-on agents carry the most risk. A run [holds the user’s access](agent-identity-access-model.md) and, by design, operates unattended. For each tool call, the agent needs to decide whether to proceed on its own, block it, or wait for approval.

The components for permissions are the same ones other agents use:

- **Credential store:** Always-on agents often need sensitive user credentials like passwords or access tokens to be useful. The [recommended pattern](../../agent-sdk/secure-deployment.md#credential-management) is a proxy outside the agent’s environment that adds credentials to outgoing requests. The agent sends requests without credentials, and the proxy injects the real credentials before forwarding.
- **Auto mode:** An always-on agent should be able to [work without constant user input](auto-mode-in-production.md). We’ve already tackled a version of this problem with [auto mode](../../engineering/claude-code-auto-mode.md) in Claude Code. Auto mode uses [classifiers to review higher-risk actions](enterprise-guide-securing-coding-agents.md#03-the-judgment-layer) and block the ones they identify as dangerous so Claude can find a safer approach. User review, however, is still necessary for the most important decisions.
- **Deferred tool calls:** In Claude Code, [a hook can defer a tool call](../../claude-code/hooks.md#defer-a-tool-call-for-later) and wait for additional input from the user. The same pattern applies to always-on agents, which may need clarification or approval before taking certain actions. When a call is deferred, the run ends and the session is saved mid-call. The request is shown to the user (e.g., through an interactive card built with [MCP Apps](../../mcp/extensions/apps/overview.md)), and their answer comes back as an event in the inbox. That event starts a new run, which resumes the saved session with the user’s input. While the deferred call waits for a response, the worker can pick up other events, so the agent isn’t blocked.

### Outbox

The outbox is where an always-on agent’s finished work waits to be delivered, so the user gets the outcome rather than a live stream of every step. With most AI agents, the response is streamed to the user as it’s generated, so they can follow along as Claude reasons through the problem, calls tools, and writes its answer.

Always-on agents, on the other hand, do most of their work in the background. The user gets the outcome and a few details, rather than the entire step-by-step breakdown.

*[Image: Diagram of the outbox. A run ends with nothing to say, a send tool call, or a deferred tool call that asks the user. Messages go to the outbox, a database table, and a dispatcher delivers them to the user. A deferred request can go through the outbox or be shown in your own interface.]*

A run can end in one of three ways:

- The agent sends a message to the outbox,
- The agent decides that nothing needs to be sent, or
- The agent uses a deferred tool call to request permission or additional input.

Most always-on agents can get by with a “send” tool that delivers the message directly to the user. You only need a formal outbox when you want to pace your agent’s messages or allow your agent to recover from errors.

The outbox is a separate table of outgoing messages, analogous to the event inbox. There’s also a dispatcher, usually a background service, that’s analogous to the worker. The dispatcher reads the pending messages, decides what to deliver, and sends those to the user. A request from a deferred tool call can either go through the outbox or be shown directly in the interface.

Beyond delivery, it’s important to tune how many messages the agent sends. An agent that sends too many becomes noisy, while an agent that doesn’t send enough misses things that the user needs to know. We recommend [building evals](https://claude.dev/blog/automating-eval-design-and-hillclimbing/) to find the right balance. In practice, it’s better for the agent to start quiet and then earn more of the user’s attention over time.

| Primitive | What it does | Where it lives | What runs it |
| --- | --- | --- | --- |
| Event inbox | Holds events that are ready to start a run. | A durable list, usually a database table. | Read by a worker. |
| Timers | Hold follow-ups and schedules until they are due. | Stored separately from the inbox. | Polled by a scheduler. |
| Memory | Carries what the agent can’t look up again across runs. | A directory of files on durable storage, usually a database or object store. | Used by the agent during each run. |
| Permissions | Decide whether each tool call proceeds, is blocked or waits for approval. | A credential proxy, auto mode classifiers and deferred tool calls. | Applied during the run. |
| Outbox | Holds outgoing messages until they are delivered. | A database table. | Delivered by a dispatcher. |

## How everything fits together

Here is how the five primitives fit together for a custom build:

*[Image: Animated diagram of how the five primitives fit together. Timers and the event inbox start a run, the run works with memory and permissions inside a session, and the outbox delivers messages to the user, whose answer comes back as an event.]*

Every run starts with an event from the inbox, whether it’s a user message, a webhook, or a timer. When the worker picks up an event, it kicks off a run and wakes the agent in a new or existing session. The agent reads its memory to get a baseline, works within its permissions to take actions, and then updates its memory with anything it has learned. Once the run is finished, the agent pushes a row to the outbox, and the dispatcher delivers the message to the user.

Together, these form a cycle. A run can set a timer that wakes the agent again later, and when the user replies to a message, their answer comes back as an event in the inbox. Each run is brief, but the cycle keeps going indefinitely, and that’s what makes the agent feel like it’s always on.

> **Managed option: Always-on agents with Claude Managed Agents**
>
> Claude Managed Agents helps resolve some of the most challenging aspects of always-on agents such as memory, reliability, and security.
>
> **Memory**
>
> If you are building with Claude Managed Agents, the memory store infrastructure is built and hosted by Anthropic (or on your own environment if you self-host). You create the store, seed the instructional files, and attach it to your agent’s sessions.
>
> Claude Managed Agents can keep memory in sync across every run and version all changes. You can also choose [whether a store is read-only](../../api-guides/managed-agents/memory.md#attach-a-memory-store-to-a-session), which is important when the agent handles external content. [Dreaming](../../api-guides/managed-agents/dreams.md) is also supported in research preview.
>
> **Stateful**
>
> Claude Managed Agents [decouples the brain from the hands](../../engineering/managed-agents.md), meaning the harness, the sandbox, and the session log are separate. If a sandbox fails, the harness can provision another. If the harness fails, a new one can resume from the last event in the log.
>
> **Security**
>
> The permissions and security infrastructure is where building with Claude Managed Agents saves the most time and complexity. The credential store is handled by the [vault](../../api-guides/managed-agents/vaults.md) while [permission policies](../../api-guides/managed-agents/permission-policies.md) can check for dangerous actions and allow you to defer tool calls.
>
> **Timers and client host**
>
> You can use [scheduled deployments](../../api-guides/managed-agents/scheduled-deployments.md) for a **schedule timer**, which starts a session directly without going through the inbox. You still build follow-up timers, the inbox, and, if you need one, the outbox, as described above.
>
> To get started, see [how to build a scheduled agent with Claude Managed Agents](https://claude.dev/blog/building-effective-agent-automations/).

*[Image: Animated diagram of an always-on agent built with Claude Managed Agents. Schedules, memory, permissions, and the session and run are built in; follow-up timers, the event inbox, and the outbox are parts you build. A scheduled deployment starts a session directly, without going through the inbox.]*

> **Going further: Single agent vs. multi-agent: which architecture does an always-on agent need?**
>
> Most agents should start as a single agent, and only split work across multiple agents when the task is broad enough to justify the extra tokens. For more details check out [Building agents: When to fold subagents into your main agent loop](when-to-fold-subagents-into-main-loop.md).

## Acknowledgements

*Written by William Hu. Special thanks to Rodrigo Olivares and Michael Segner for their contributions.*
