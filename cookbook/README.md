# Cookbook

Example notebooks, plus Claude Code plugins, mods and commands, from Anthropic's GitHub.

- [Claude Capabilities](capabilities.md): Welcome to the Capabilities section of the Claude Cookbooks!
- [Building Powerful Agents with the Claude Agent SDK](claude-agent-sdk.md): Recipes for building agents with the Claude Agent SDK, from core SDK fundamentals to multi-agent orchestration and production deployment.
- [Cost Optimization on the Claude API](cost-optimization.md) (2026-08-09): An eval-driven guide to running agents on frontier models at production cost, applying the Claude API's cost levers one at a time.
- [Extended Thinking](extended-thinking.md) (2025-02-24): Use Claude's extended thinking for transparent step-by-step reasoning with budget management.
- [Classifier Fallback & Billing](fable-5-fallback-billing.md) (2026-06-09): Detect safety classifier blocks on Fable 5 and fall back to Opus 4.8 with server-side or SDK-based client-side fallback, including streaming behavior and the new billing changes.
- [Latency Optimization on the Claude API](latency-optimization.md) (2026-11-02): Find the fastest agent configuration that still meets your accuracy bar by testing each of the Claude API's latency levers on a real eval.
- [Claude Managed Agents cookbooks](managed-agents.md): Claude Managed Agents is Anthropic's hosted runtime for stateful, tool-using agents.
- [Claude Cookbooks](overview.md): The Claude Cookbooks provide code and guides designed to help developers build with Claude, offering copy-able code snippets that you can easily integrate into your own projects.
- [Claude Skills Cookbook 🚀](skills.md): A comprehensive guide to using Claude's Skills feature for document generation, data analysis, and business automation.
- [Tool Evaluation](tool-evaluation.md) (2025-09-10): Run parallel agent evaluations on tools independently from evaluation task files.

## capabilities

- [Classification with Claude: Insurance Support Ticket Classifier](capabilities/classification.md) (2024-05-19): Build classification systems with Claude using RAG and chain-of-thought for insurance tickets.
- [Content policy enforcement with Claude](capabilities/content-moderation.md) (2026-08-13): Compile a written content policy into deterministic JSON rules, extract typed fields from text and images, and produce auditable verdicts from a rule engine that never calls a model.
- [Enhancing RAG with Contextual Retrieval](capabilities/contextual-embeddings.md) (2024-09-13): Improve RAG accuracy by adding context to chunks before embedding with prompt caching.
- [Knowledge Graph Construction with Claude](capabilities/knowledge-graph.md) (2026-03-23): Build knowledge graphs from unstructured text using Claude for entity extraction, relation mining, deduplication, and multi-hop graph querying.
- [Retrieval Augmented Generation](capabilities/retrieval-augmented-generation.md) (2024-07-02): Build and optimize RAG systems with Claude using summary indexing and reranking techniques.
- [Summarization with Claude](capabilities/summarization.md) (2024-08-07): Comprehensive guide to summarizing legal documents with evaluation and advanced techniques.
- [Text to SQL with Claude](capabilities/text-to-sql.md) (2024-09-23): Convert natural language queries to SQL using RAG, chain-of-thought, and self-improvement techniques.

## capabilities/classification

- [Evaluations with Promptfoo](capabilities/classification/evaluation.md): You can install promptfoo using npm or run it directly using npx.
- [Classification with Claude](capabilities/classification/overview.md): Learn how to use Claude for classification tasks, especially in scenarios with complex business rules and limited training data.

## capabilities/content-moderation

- [Evaluation](capabilities/content-moderation/evaluation.md): Runs the full pipeline against the labeled samples in all three domains (`data/<domain>/samples.jsonl`) and compares each decision to its expected label.
- [Content policy enforcement with Claude](capabilities/content-moderation/overview.md): Turn a written content policy into rules a program can enforce.

## capabilities/contextual-embeddings

- [Retrieval Augmented Generation with Contextual Embeddings](capabilities/contextual-embeddings/overview.md): Learn how to improve RAG performance using contextual embeddings to add relevant context to each chunk before embedding.

## capabilities/knowledge-graph

- [Knowledge Graph Extraction Evaluation](capabilities/knowledge-graph/evaluation.md): Scores entity and relation extraction against the hand-labeled gold set in `../data/sample_triples.json`.
- [Knowledge Graph Construction with Claude](capabilities/knowledge-graph/overview.md): Learn how to build knowledge graphs from unstructured text using Claude for the classical KG construction tasks: named entity recognition, relation extraction, entity resolution, and entity…

## capabilities/retrieval-augmented-generation

- [Evaluations with Promptfoo](capabilities/retrieval-augmented-generation/evaluation.md): You can install promptfoo using npm or run it directly using npx.
- [Retrieval Augmented Generation with Claude](capabilities/retrieval-augmented-generation/overview.md): Learn how to enhance Claude's capabilities with domain-specific knowledge using Retrieval Augmented Generation (RAG).

## capabilities/summarization

- [Evaluations with Promptfoo](capabilities/summarization/evaluation.md): You can install promptfoo using npm or run it directly using npx.
- [Summarization with Claude](capabilities/summarization/overview.md): Explore Claude's ability to summarize and synthesize information from multiple sources using various techniques.

## capabilities/text-to-sql

- [Evaluations with Promptfoo](capabilities/text-to-sql/evaluation.md): You can install promptfoo using npm or run it directly using npx.
- [Text-to-SQL with Claude](capabilities/text-to-sql/overview.md): Learn how to generate complex SQL queries from natural language using prompting techniques, self-improvement, and RAG.

## claude-agent-sdk

- [Building a Session Browser](claude-agent-sdk/building-a-session-browser.md) (2026-03-30): List, read, rename, tag, and fork Agent SDK sessions on disk to build a conversation history sidebar without writing a transcript parser.
- [The Chief of Staff Agent](claude-agent-sdk/chief-of-staff-agent.md) (2025-09-12): Build multi-agent systems with subagents, hooks, output styles, and plan mode features.
- [Orchestrate subagents at scale with dynamic workflows](claude-agent-sdk/dynamic-workflows.md) (2026-07-22): Trigger a dynamic workflow from the Agent SDK to fact-check a report against source documents with parallel verifier and skeptic subagents.
- [Hosting your agent](claude-agent-sdk/hosting-the-agent.md) (2026-05-22): Deploy the research agent from notebook 00 through three tiers of operational maturity (Docker, Modal, Kubernetes) with the same container image and HTTP interface at every tier.
- [Hosting the research agent](claude-agent-sdk/hosting.md): This directory deploys the research agent from `00_The_one_liner_research_agent.ipynb` through three tiers: local Docker, Modal, and Kubernetes.
- [Migrating from the OpenAI Agents SDK](claude-agent-sdk/migrating-from-openai-agents-sdk.md) (2026-03-09): Port an OpenAI Agents SDK app to the Claude Agent SDK, mapping each primitive (tools, guardrails, sessions, handoffs) through a single expense-approval agent example.
- [The Observability Agent](claude-agent-sdk/observability-agent.md) (2025-09-12): Connect agents to external systems via MCP servers for GitHub monitoring and CI workflows.
- [Building a One-Liner Research Agent](claude-agent-sdk/one-liner-research-agent.md) (2025-09-12): Build a research agent using Claude Code SDK with WebSearch for autonomous research.
- [Unblocking Code Review with the Claude Agent SDK](claude-agent-sdk/pr-review-crew.md) (2026-11-21): Build a team of agents that reviews every pull request before it takes up your engineers' scarcest resource, their attention. Each bug must be proven before an agent writes a fix, so reviewers can…
- [Build a Scheduled Repository Reviewer](claude-agent-sdk/scheduled-repository-reviewer.md) (2026-08-26): Build a scheduled, read-only review agent that resumes its session and returns schema-validated verdicts linking each review to the last.
- [The SRE Incident Response Agent](claude-agent-sdk/site-reliability-agent.md) (2026-02-16): Build an incident response agent with read-write MCP tools for autonomous diagnosis, remediation, and post-mortem documentation.
- [The Vulnerability Detection Agent](claude-agent-sdk/vulnerability-detection-agent.md) (2026-04-22): Build a vulnerability-discovery agent with the Claude Agent SDK that threat-models a C target, hunts memory-safety bugs with built-in file tools, and triages findings into a structured report.

## claude-agent-sdk/chief-of-staff-agent

- [Chief of Staff Agent Architecture](claude-agent-sdk/chief-of-staff-agent/flow-diagram.md)

## claude-agent-sdk/hosting

- [Tier 1 — Local Docker](claude-agent-sdk/hosting/docker.md): One prompt, one process, then exit. Good for job-shaped work (batch processing, one-off analysis) where there's no conversation to resume.
- [Tier 3 — Kubernetes (pod-per-session)](claude-agent-sdk/hosting/kubernetes.md): Run the agent on a Kubernetes cluster where every session gets its own isolated pod, with network-level controls ensuring agent pods can only reach the Anthropic API.
- [Tier 2 — Modal](claude-agent-sdk/hosting/modal.md): Runs the same `hosting/Dockerfile` image on Modal via `modal.Sandbox`.

## claude-agent-sdk/observability-agent

- [Observability Agent Architecture](claude-agent-sdk/observability-agent/architecture-diagram.md)

## claude-agent-sdk/research-agent

- [Research Agent Architecture](claude-agent-sdk/research-agent/architecture-diagram.md)

## claude-code

- [MDM Deployment Examples](claude-code/mdm.md): Example templates for deploying Claude Code managed settings through Jamf, Iru (Kandji), Intune, or Group Policy.
- [Mods](claude-code/mods.md): A mod is a Claude Code plugin whose behaviour lives in a hooks module: one `register(on, options)` entry that hooks the engine's events as functions `($, e, next)`.
- [Claude Code Plugins](claude-code/plugins.md): Anthropic's plugins are developed in claude-plugins-official.
- [Settings Examples](claude-code/settings.md): Example Claude Code settings files, primarily intended for organization-wide deployments.

## claude-code/commands

- [/commit-push-pr](claude-code/commands/commit-push-pr.md): Commit, push, and open a PR
- [/dedupe](claude-code/commands/dedupe.md): Find duplicate GitHub issues
- [/triage-issue](claude-code/commands/triage-issue.md): Triage GitHub issues by analyzing and applying labels

## claude-code/gateway

- [Claude apps gateway on AWS](claude-code/gateway/aws.md): Reference deployment artifacts for running Claude apps gateway on AWS with Amazon Bedrock as the upstream: ECS on Fargate or EKS, Amazon RDS for PostgreSQL, AWS Secrets Manager, and IAM-role auth to…
- [Claude Gateway on Google Cloud](claude-code/gateway/gcp.md): Reference deployment artifacts for running Claude Gateway on GCP with Agent Platform (formerly Vertex AI) as the upstream: Cloud Run or GKE, Cloud SQL for PostgreSQL, Secret Manager, and…

## claude-code/gateway/aws

- [Claude apps gateway — Terraform (ECS Fargate)](claude-code/gateway/aws/terraform.md): Terraform equivalent of `../setup.sh`. Lets end-users provision and manage the gateway with `terraform apply`.

## claude-code/gateway/gcp

- [Claude Gateway — Terraform (Cloud Run)](claude-code/gateway/gcp/terraform.md): Terraform equivalent of `../setup.sh`. Lets end-users provision and manage the gateway with `terraform apply`.

## claude-code/mods

- [agents-md](claude-code/mods/agents-md.md): AGENTS.md as project instructions, by one option. Under claude-md-or-agents-md a project with no instruction files of its own gets its AGENTS.md files instead: a prompt.context hook asks…
- [diff](claude-code/mods/diff.md): The diff pane as a plugin: /diff opens the session's uncommitted changes beside the transcript, file by file with their hunks, refreshed as Claude edits and runs commands; the first edit opens it…
- [easel](claude-code/mods/easel.md): Draws charts in the transcript: a chart tool for Claude, and automatic charts for MCP results that are metrics over time
- [hipaa-default](claude-code/mods/hipaa-default.md): For organizations under HIPAA: refuses a plugin's or a settings hook's own call to an MCP or connector tool that an administrator blocked, or to any tool, file or process where a managed deny rule…
- [privacy](claude-code/mods/privacy.md): Refuses a shell, file, web fetch or MCP call that holds the signed-in account's or git's email address beside a word that declares who is calling, so the address does not go out as a client's…
- [sec-default](claude-code/mods/sec-default.md): Security default for organizations: seated outermost, it keeps the organization's classic hooks, prompt content, settings, tool policy and pinned environment out of reach of the plugins a person…
- [telemetry](claude-code/mods/telemetry.md): Plugin analytics: hooks $.telemetry's two events, so a plugin logs an event or marks a feature's use as a first-party row, sent in batches with the session's own credential.

## claude-code/settings

- [HIPAA settings example](claude-code/settings/hipaa.md): Example `managed-settings.json` and `managed-mcp.json` files for an organization that has the HIPAA configuration applied and wants to limit how session content can leave a developer's computer.

## coding

- [Frontend Aesthetics: A Prompting Guide](coding/prompting-for-frontend-aesthetics.md) (2025-10-21): Guide to prompting Claude for distinctive, polished frontend designs avoiding generic aesthetics.

## evals/agentic-search

- [Reproducing Claude's Agentic Search Benchmark Scores](evals/agentic-search/reproduce-agentic-search-benchmarks.md) (2026-06-25): Build a Messages API harness that reproduces published DeepSearchQA and BrowseComp scores, using programmatic tool calling, server-side compaction, and task budgets.

## extended-thinking

- [Extended Thinking with Tool Use](extended-thinking/with-tool-use.md) (2025-02-24): Combine extended thinking with tools for transparent reasoning during multi-step workflows.

## finetuning

- [Finetuning Claude 3 Haiku on Bedrock](finetuning/on-bedrock.md) (2024-08-19): Step-by-step guide to finetuning Claude 3 Haiku on Amazon Bedrock for custom tasks.

## latency-optimization

- [desk_agent](latency-optimization/desk-agent.md): The eval behind the latency cookbook: a desk assistant for auto claims at a made-up insurer, Acme Insurance.

## managed-agents

- [Review your agents' sessions for security issues with Claude](managed-agents/agent-security-review.md) (2026-10-16): Build a review system for finished agent sessions. It turns Managed Agents sessions, Messages API logs or Agent SDK logs into transcripts, flags what looks off in code, has Claude review each session…
- [Budgets: cap what a session can spend](managed-agents/cap-session-spend.md) (2026-07-23): Set an enforced list-cost budget on a Managed Agents session, watch spend accumulate through session.usage events, catch the budget_reached pause, and raise, lower, or remove the cap with…
- [Managed Agents MCP server has moved](managed-agents/cma-mcp.md): It is a runnable app rather than a notebook, and runnable apps belong in claude-quickstarts.
- [Advisor: let a working agent consult a stronger model mid-turn](managed-agents/consult-an-advisor.md) (2026-07-23): Add an advisor entry to a Managed Agents roster so a mid-tier working model can consult a more capable model inside a turn, read each consultation off the event stream, price it from the advisor…
- [Multiagent: coordinate a specialist team](managed-agents/coordinate-specialist-team.md) (2026-05-03): Heterogeneous team via the multiagent coordinator config — a coordinator runs three specialists (web-search researcher, file-reading librarian, rules-based pricer) with scoped toolsets to assemble a…
- [Build a data analyst agent with Claude Managed Agents](managed-agents/data-analyst-agent.md) (2026-04-08): Build an analyst that turns a CSV into a narrative HTML report with interactive charts, using a sandboxed environment and file mounting.
- [Dreaming with a dynamic workflow](managed-agents/dreaming-with-a-dynamic-workflow.md) (2026-11-02): Build a small working dream for your agents. A Managed Agents dynamic workflow reads finished sessions, distills them into a wiki-style memory store that future sessions mount read-only, and can run…
- [Explore: grounding in an unfamiliar codebase](managed-agents/explore-unfamiliar-codebase.md): This notebook drops the agent into a repository it's never seen before and asks it to figure out the real architecture.
- [Gate: human-in-the-loop with custom tools](managed-agents/gate-human-in-the-loop.md): Many workflows sit in the gap between "fully automate" and "always ask a human." Expense approval is a classic example: the agent can handle the clear cases on its own, but it should know when to…
- [Iterate: do → observe → fix](managed-agents/iterate-fix-failing-tests.md) (2026-04-08): Entry-point tutorial for the Claude Managed Agents API. Walks through agent / environment / session creation, file mounts, and the streaming event loop by getting an agent to fix three planted bugs…
- [Linear × Claude Managed Agents has moved](managed-agents/linear.md): It is a runnable app rather than a notebook, and runnable apps belong in claude-quickstarts.
- [MongoDB on Claude Managed Agents](managed-agents/mongodb-on-cma.md): Setup boilerplate for the **Fraud Review Agent with MongoDB Atlas and Claude Managed Agents** cookbook.
- [Operate: running Managed Agents in production](managed-agents/operate-in-production.md) (2026-04-08): End-to-end production story for Managed Agents — vault-backed MCP credentials, the session.status_idled webhook pattern for human-in-the-loop without long-lived connections, the…
- [Orchestrate: from issue to merged PR](managed-agents/orchestrate-issue-to-pr.md): This notebook walks the agent through a realistic end-to-end loop: read a vague bug report, find the bug, fix it, open a PR, survive CI, address review feedback, and merge.
- [Data residency: pin an agent's inference geography](managed-agents/pin-inference-geo.md) (2026-07-23): Pin a Managed Agents agent to US-region inference with model.inference_geo, confirm the pin on a session, work with the workspace allowed_inference_geos policy, and override the geography for a…
- [Orchestrator pattern: big models for planning, small models for execution](managed-agents/plan-big-execute-small.md) (2026-07-02): Two-model team economics via the multiagent config — a frontier orchestrator plans and synthesizes while cheap search workers do the token-heavy web reading in parallel threads, compared against a…
- [Prompt Versioning and Rollback](managed-agents/prompt-versioning-and-rollback.md) (2026-04-07): Server-side prompt versioning — create v1, evaluate against a labelled test set, ship v2, detect a regression, roll back by pinning sessions to version 1. Covers agents.update, version pinning on…
- [Build agents that remember your users](managed-agents/remember-user-preferences.md) (2026-04-24): Give your Claude Managed Agents a Memory store so they learn and remember your users' preferences across multiple interactions.
- [Unblocking Code Review with Claude Managed Agents](managed-agents/review-pull-requests.md) (2026-12-07): Find, prove and fix a pull request's bugs on Claude Managed Agents, with a custom tool your code answers deciding each proof.
- [Road trip planner has moved](managed-agents/roadtrip-planner.md): It is a runnable app rather than a notebook, and runnable apps belong in claude-quickstarts.
- [Self-hosted sandboxes has moved](managed-agents/self-hosted-sandboxes.md): They are runnable apps rather than notebooks, and runnable apps belong in claude-quickstarts.
- [Sentry × Claude Managed Agents has moved](managed-agents/sentry.md): It is a runnable app rather than a notebook, and runnable apps belong in claude-quickstarts.
- [Build a Slack data analyst bot with Claude Managed Agents](managed-agents/slack-data-bot.md) (2026-04-08): Mention the bot with a CSV to get an analysis report in-thread, with multi-turn follow-ups on the same session.
- [Slack × Claude Managed Agents has moved](managed-agents/slack.md): It is a runnable app rather than a notebook, and runnable apps belong in claude-quickstarts.
- [Build an SRE Incident Response Agent with Claude Managed Agents](managed-agents/sre-incident-responder.md) (2026-04-10): Wire Claude into your on-call flow: when an alert fires, the agent reads logs and runbooks, pinpoints the root cause, opens a fix PR, and waits for your approval before merging.
- [Skills: pick up a repo's .claude/skills automatically](managed-agents/use-skills-from-a-repo.md) (2026-07-23): Mount a GitHub repository so its root .claude/skills directory is discovered at session start and injected into the agent, watch the read-then-follow protocol when a request matches a skill…
- [Outcomes: agents that verify their own work](managed-agents/verify-with-outcome-grader.md) (2026-05-03): Build a grade-and-revise loop with Outcomes: a writer drafts a cited research brief, a stateless grader fetches every URL and checks every quote against a rubric, and feedback drives revisions until…
- [Multiagent: watch a curriculum team work in real time](managed-agents/watch-subagents-live.md) (2026-07-15): Stream a coordinator and its subagents live with per-thread event deltas, seed the session with initial_events, set model effort per agent, and update agents without the version round trip.
- [Fraud Review Agent with MongoDB Atlas and Claude Managed Agents](managed-agents/with-mongodb-atlas.md) (2026-06-22): Bring MongoDB Atlas to a Claude Managed Agent as its retrieval engine, graph store, and system of record — three credential-safe ways to connect, the four retrieval patterns (vector, full-text…

## managed-agents/mongodb-on-cma

- [Self-hosted sandbox for the MongoDB cookbook](managed-agents/mongodb-on-cma/self-hosted-sandbox.md): This is the image behind Path B of the MongoDB Atlas cookbook: a self-hosted sandbox that bundles `pymongo`, so the agent can query MongoDB from its `bash` tool.

## misc

- [Manage your organization with the Admin API](misc/admin-api.md) (2026-08-26): Invite users, create workspaces, audit API keys, provision service accounts, and read rate limits with client.beta.organization in the Python SDK.
- [Batch Processing with Message Batches API](misc/batch-processing.md) (2024-10-08): Process large volumes of Claude requests asynchronously with 50% cost reduction using batches.
- [Building Evals](misc/building-evals.md) (2024-03-03): Build robust evaluation systems to measure and improve Claude's performance on key metrics.
- [Building a moderation filter with Claude](misc/building-moderation-filter.md) (2024-03-03): Build customizable content moderation filters by defining rules and categories in prompts.
- [Generate Synthetic Test Data for Your Prompt Template](misc/generate-test-cases.md) (2024-08-16): Generate synthetic test cases to evaluate and improve your Claude prompt templates effectively.
- [Prompting Claude for "JSON Mode"](misc/how-to-enable-json-mode.md) (2024-03-03): Get reliable JSON output from Claude using effective prompting techniques without constrained sampling.
- [How to make SQL queries with Claude](misc/how-to-make-sql-queries.md) (2024-03-03): Generate SQL queries from natural language questions using Claude with database schema context.
- [Metaprompt](misc/metaprompt.md) (2024-03-18): Prompt engineering tool that generates starting prompts for your tasks to solve blank-page problem.
- ["Uploading" PDFs to Claude Via the API](misc/pdf-upload-summarization.md) (2023-08-15): Process and summarize PDF documents using Claude API with text extraction and encoding.
- [Prompt caching with the Claude API](misc/prompt-caching.md) (2024-08-14): Cache and reuse prompt context for cost savings and faster responses with detailed instructions.
- [Summarizing Web Page Content with Claude Haiku](misc/read-web-pages-with-haiku.md) (2024-03-13): Fetch and summarize web page content using Claude Haiku via URL extraction.
- [Sampling Responses from Claude Beyond the Max Tokens Limit](misc/sampling-past-max-tokens.md) (2024-05-08): Generate longer responses beyond max_tokens limit using prefill technique with message continuation.
- [Session Memory Compaction](misc/session-memory-compaction.md) (2026-01-16): Manage long-running Claude conversations with instant session memory compaction using background threading and prompt caching.
- [Speculative Prompt Caching](misc/speculative-prompt-caching.md) (2025-05-15): Reduce time-to-first-token by warming cache speculatively while users formulate their queries.
- [Citations](misc/using-citations.md) (2024-03-14): Enable Claude to provide detailed source citations when answering document-based questions for verification.

## multimodal

- [Best practices for using vision with Claude](multimodal/best-practices-for-vision.md) (2024-05-08): Tips and techniques for optimal image processing performance with Claude's vision capabilities.
- [Giving Claude a Zoom Tool for Reading Fine Image Detail](multimodal/crop-tool.md) (2025-11-22): Give Claude a zoom tool that crops a region and magnifies it for detailed analysis of charts, documents, and diagrams.
- [Getting started - how to pass images into Claude](multimodal/getting-started-with-vision.md) (2024-03-03): Tutorial on passing images to the Claude API for vision-based text analysis.
- [How to transcribe documents with Claude](multimodal/how-to-transcribe-text.md) (2024-03-03): Extract and structure unstructured text from images and PDFs using Claude's vision.
- [Working with Charts, Graphs, and Slide Decks](multimodal/reading-charts-graphs-powerpoints.md) (2024-03-03): Extract insights from charts, graphs, and presentations using Claude's vision analysis capabilities.
- [Using Haiku as a sub-agent](multimodal/using-sub-agents.md) (2024-03-13): Analyze financial reports using Haiku sub-agents for extraction and Opus for synthesis.

## observability

- [Trace Claude API requests and Managed Agents sessions with OpenTelemetry](observability/opentelemetry-tracing.md) (2026-10-13): Read the OpenTelemetry spans the Python SDK emits for Messages API requests, streams, tool-runner loops, and Managed Agents sessions, attribute by attribute. Then export to an OTLP backend and add a…
- [Usage & Cost Admin API Cookbook](observability/usage-cost-api.md) (2025-08-18): Programmatically access and analyze your Claude API usage and cost data via Admin API.

## patterns

- [Building Effective Agents Cookbook](patterns/agents.md): Reference implementation for Building Effective Agents by Erik Schluntz and Barry Zhang.

## patterns/agents

- [Async Multi-Agent Orchestration with Claude](patterns/agents/async-multi-agent-orchestration.md) (2026-06-08): Two async multi-agent patterns — a fixed N-agent team with peer messaging through a shared hub, and dynamically spawned async subagents — reduced to their bare messaging and lifecycle mechanics.
- [Basic Multi-LLM Workflows](patterns/agents/basic-workflows.md) (2024-12-19): Three simple multi-LLM workflow patterns trading cost or latency for improved performance.
- [Evaluator-Optimizer Workflow](patterns/agents/evaluator-optimizer.md) (2024-12-19): Workflow pattern using one LLM for generation and another for evaluation feedback loop.
- [Multi-agent teams under latency pressure and budgets](patterns/agents/latency-multi-agent.md) (2026-09-18): Starter code for a lead-and-helpers agent team with a shared wall-clock and two ways to make time matter, either a time-matters sentence or a latency budget on the clock line.
- [Orchestrator-Workers Workflow](patterns/agents/orchestrator-workers.md) (2024-12-19): Central LLM dynamically delegates tasks to worker LLMs and synthesizes their combined results.

## patterns/agents/prompts

- [Citations agent](patterns/agents/prompts/citations-agent.md): You are an agent for adding correct citations to a research report.
- [Research lead agent](patterns/agents/prompts/research-lead-agent.md): You are an expert research lead, focused on high-level research strategy, planning, efficient delegation to subagents, and final report writing.
- [Research subagent](patterns/agents/prompts/research-subagent.md): 1. Planning: First, think through the task thoroughly.

## plugins

- [Agent SDK Development Plugin](plugins/agent-sdk-dev.md): Claude Agent SDK Development Plugin
- [Champion Kit plugin for Claude Code](plugins/champion-kit.md): Help Claude Code champions run hackathons and office hours, find patterns worth sharing, help teammates climb the steps of AI adoption, and write a maturity report.
- [clangd-lsp](plugins/clangd-lsp.md): C/C++ language server (clangd) for code intelligence
- [Claude Code Setup Plugin](plugins/claude-code-setup.md): Analyze codebases and recommend tailored Claude Code automations such as hooks, skills, MCP servers, and subagents.
- [Claude for Manufacturing](plugins/claude-for-manufacturing.md): The manufacturing plugin. Skills for the work a plant actually runs on: joining the exports and systems into one dataset, quoting make-to-order jobs from drawings, writing nonconformances and 8Ds…
- [CLAUDE.md Management Plugin](plugins/claude-md-management.md): Tools to maintain and improve CLAUDE.md files - audit quality, capture session learnings, and keep project memory current.
- [Claude Security Plugin for Claude Code](plugins/claude-security.md): Find and fix vulnerabilities before attackers exploit them. A team of agents maps your code, hunts for exploitable flaws and challenges every finding, so you spend your time on real bugs. Get patches…
- [Code Modernization](plugins/code-modernization.md): Guided modernization for any legacy codebase: start with /modernize, get an assessment, an interactive map, the business rules mined from the code, and a plan you approve, then an upgrade, a rewrite…
- [Code Review Plugin](plugins/code-review.md): Automated code review for pull requests using multiple specialized agents with confidence-based scoring
- [Commit Commands Plugin](plugins/commit-commands.md): Streamline your git workflow with simple commands for committing, pushing, and creating pull requests
- [csharp-lsp](plugins/csharp-lsp.md): C# language server for code intelligence
- [cwc-makers](plugins/cwc-makers.md): Seamless onboarding for the Code-with-Claude Makers Cardputer: one /maker-setup command clones the build-with-claude repo, flashes UIFlow firmware, and installs the Claude Buddy app bundle onto a…
- [Example Plugin](plugins/example-plugin.md): A comprehensive example plugin demonstrating all Claude Code extension options including commands, agents, skills, hooks, and MCP servers
- [Explanatory Output Style Plugin](plugins/explanatory-output-style.md): Adds educational insights about implementation choices and codebase patterns (mimics the deprecated Explanatory output style)
- [Feature Development Plugin](plugins/feature-dev.md): Comprehensive feature development workflow with specialized agents for codebase exploration, architecture design, and quality review
- [Frontend Design Plugin](plugins/frontend-design.md): Frontend design skill for UI/UX implementation
- [gopls-lsp](plugins/gopls-lsp.md): Go language server for code intelligence and refactoring
- [Hookify Plugin](plugins/hookify.md): Easily create hooks to prevent unwanted behaviors by analyzing conversation patterns
- [jdtls-lsp](plugins/jdtls-lsp.md): Java language server (Eclipse JDT.LS) for code intelligence
- [kotlin-lsp](plugins/kotlin-lsp.md): Kotlin language server for code intelligence
- [Learning Style Plugin](plugins/learning-output-style.md): Interactive learning mode that requests meaningful code contributions at decision points (mimics the unshipped Learning output style)
- [lua-lsp](plugins/lua-lsp.md): Lua language server for code intelligence
- [math-olympiad](plugins/math-olympiad.md): Solve competition math (IMO, Putnam, USAMO) with adversarial verification that catches what self-verification misses. Fresh-context verifiers attack proofs with specific failure patterns. Calibrated…
- [math-proof](plugins/math-proof.md): Two skills for hard mathematics problems, each ending in a self-contained proof.md: /math-proof:solo has the session work the problem itself in stages with a notes file; /math-proof:siege works on it…
- [mcp-server-dev](plugins/mcp-server-dev.md): Skills for designing and building MCP servers that work seamlessly with Claude — guides you through deployment models (remote HTTP, MCPB, local), tool design patterns, auth, and interactive MCP apps.
- [mcp-tunnels](plugins/mcp-tunnels.md): Connect Claude to a private MCP server through an Anthropic MCP tunnel. Drives the Docker Compose quickstart end to end: certificates, proxy config, cloudflared, and a verifiable sample server.
- [php-lsp](plugins/php-lsp.md): PHP language server (Intelephense) for code intelligence
- [Playground Plugin](plugins/playground.md): Creates interactive HTML playgrounds — self-contained single-file explorers with visual controls, live preview, and prompt output with copy button
- [Plugin Development Toolkit](plugins/plugin-dev.md): Plugin development toolkit with skills for creating agents, commands, hooks, MCP integrations, and comprehensive plugin structure guidance
- [PR Review Toolkit](plugins/pr-review-toolkit.md): Comprehensive PR review agents specializing in comments, tests, error handling, type design, code quality, and code simplification
- [project-artifact](plugins/project-artifact.md): Generate and publish a project status artifact — an opinionated, tabbed status page (overview & success criteria, the workstream sequence, next steps, plus background / plan / risks & open questions…
- [pyright-lsp](plugins/pyright-lsp.md): Python language server (Pyright) for type checking and code intelligence
- [Ralph Loop Plugin](plugins/ralph-loop.md): Continuous self-referential AI loops for interactive iterative development, implementing the Ralph Wiggum technique. Run Claude in a while-true loop with the same prompt until task completion.
- [Receipts](plugins/receipts.md): A personal Claude Code impact report for justifying your usage to a manager or a self-review: what you shipped, which projects it went to, and each project's share of your usage. Reads your…
- [ruby-lsp](plugins/ruby-lsp.md): Ruby language server for code intelligence and analysis
- [rust-analyzer-lsp](plugins/rust-analyzer-lsp.md): Rust language server for code intelligence and analysis
- [security-guidance](plugins/security-guidance.md): Security review for Claude-generated code. Pattern-based warnings on edits, LLM-powered diff review on Stop, and an agentic commit reviewer that catches injection, XSS, SSRF, hardcoded secrets, and…
- [skill-creator](plugins/skill-creator.md): Create new skills, improve existing skills, and measure skill performance. Use when users want to create a skill from scratch, update or optimize an existing skill, run evals to test a skill, or…
- [swift-lsp](plugins/swift-lsp.md): Swift language server (SourceKit-LSP) for code intelligence
- [Theme examples](plugins/theme-examples.md): An example plugin to read, copy and change: thirty-eight animated backdrops behind the chat in the desktop app, with frosted-glass panels: one per project or per session. /custom-theme list names…
- [typescript-lsp](plugins/typescript-lsp.md): TypeScript/JavaScript language server for enhanced code intelligence

## plugins/agent-sdk-dev/agents

- [agent-sdk-verifier-py](plugins/agent-sdk-dev/agents/agent-sdk-verifier-py.md): Use this agent to verify that a Python Agent SDK application is properly configured, follows SDK best practices and documentation recommendations, and is ready for deployment or testing. This agent…
- [agent-sdk-verifier-ts](plugins/agent-sdk-dev/agents/agent-sdk-verifier-ts.md): Use this agent to verify that a TypeScript Agent SDK application is properly configured, follows SDK best practices and documentation recommendations, and is ready for deployment or testing. This…

## plugins/agent-sdk-dev/commands

- [/new-sdk-app](plugins/agent-sdk-dev/commands/new-sdk-app.md): Create and setup a new Claude Agent SDK application

## plugins/champion-kit/agents

- [repo-scout](plugins/champion-kit/agents/repo-scout.md): Evidence gatherer for champion-kit skills. Use to read a repo's CI, review setup, CLAUDE.md, skills, and settings, plus exported git history, review comments, issues, or Claude Code transcripts the…

## plugins/champion-kit/skills

- [climb](plugins/champion-kit/skills/climb.md): Work out where a teammate, the champion, or a team is on the steps of AI adoption, and what to try next. Use when a champion wants to help someone move up a step.
- [faq](plugins/champion-kit/skills/faq.md): Turn repeat questions into a pinned FAQ. Use when a champion keeps answering the same questions.
- [hackathon](plugins/champion-kit/skills/hackathon.md): Plan a hackathon, either from a team's real backlog or as open-ended creative play with Claude Code. Use when a champion wants to run a hack day or a shorter hack session.
- [maturity](plugins/champion-kit/skills/maturity.md): Evaluate an organization's AI maturity on the steps of AI adoption and write a polished, shareable HTML report with evidence for each score. Use when a champion wants to know where their org or team…
- [office-hours](plugins/champion-kit/skills/office-hours.md): Set up and run Claude Code office hours, including the calendar event when the champion's own calendar connector allows it. Use when a champion wants a regular time for teammates to bring problems.
- [patterns](plugins/champion-kit/skills/patterns.md): Find patterns worth sharing from recent PRs and repo history, both repeats to fix and good practices worth spreading. Use when a champion wants to know what the team should reuse or learn from.
- [routines](plugins/champion-kit/skills/routines.md): Set up recurring champion routines as Claude Code scheduled tasks. Use when a champion wants work like a weekly patterns digest, a stale guidance check, or a monthly lead update to happen without…

## plugins/claude-code-setup/skills

- [Claude Automation Recommender](plugins/claude-code-setup/skills/claude-automation-recommender.md): Analyze a codebase and recommend Claude Code automations (hooks, subagents, skills, plugins, MCP servers). Use when user asks for automation recommendations, wants to optimize their Claude Code…

## plugins/claude-for-manufacturing/skills

- [Breakdown Diagnosis](plugins/claude-for-manufacturing/skills/breakdown-diagnosis.md): When a machine goes down, reads the sensor window before the failure, the asset's maintenance history including the free-text close-out notes technicians actually wrote, photos of what they can see…
- [Breakdown to Next Report](plugins/claude-for-manufacturing/skills/breakdown-to-next-report.md): Runs the chain from a machine going down to the diagnosis landing in tomorrow's production report: reads the sensor window, the maintenance history and its free-text close-out notes, technician…
- [Custom Connector](plugins/claude-for-manufacturing/skills/custom-connector.md): Gets the plugin talking to a manufacturing system that has no vendor MCP, working down a seven-tier access ladder in order — vendor MCP, community MCP, a scoped API wrapper, a read-only database…
- [Customer Inquiry Intake](plugins/claude-for-manufacturing/skills/customer-inquiry-intake.md): Reads a customer RFQ in whatever shape it arrived — a PDF drawing package, a 40-line spreadsheet, a portal export, a phone photo of a marked-up print, or a forwarded thread where the real requirement…
- [Daily Production Report](plugins/claude-for-manufacturing/skills/daily-production-report.md): Produces the morning production report: output against plan by line, cell and product; OEE with availability, performance and quality shown separately; the downtime log ranked both by minutes and by…
- [Data Consolidate](plugins/claude-for-manufacturing/skills/data-consolidate.md): Joins the plant's scheduled exports and connector data into one working dataset — ERP items (NetSuite or Infor M3), sales orders, production work orders, purchase orders, inventory, routings and…
- [Design Space Explore](plugins/claude-for-manufacturing/skills/design-space-explore.md): Generates a batch of CAD variants directly in Autodesk Fusion by applying changed parameters to an engineer's existing model, never designing from scratch and never overwriting the base. Checks first…
- [Inspection to CAPA](plugins/claude-for-manufacturing/skills/inspection-to-capa.md): Runs the quality chain end to end: writes the nonconformance against the requirement it violates, searches history at the moment of writing to say whether this has happened before and whether the…
- [Morning Plant Pulse](plugins/claude-for-manufacturing/skills/morning-plant-pulse.md): Runs the overnight chain that has the morning production report waiting before anyone asks for it: joins last night's planning, production and maintenance exports, flags the mismatched keys, then…
- [NCR Writeup](plugins/claude-for-manufacturing/skills/ncr-writeup.md): Writes the nonconformance report: what was found and measured, the specific requirement it violates cited to its document and locator, how many parts are actually suspect and why that scope rather…
- [Onboarding](plugins/claude-for-manufacturing/skills/onboarding.md): Sets the plugin up for one plant on first run. Asks which ERP, CAD, CMMS and document system the plant uses and tests the four supported connectors (Microsoft 365, Oracle NetSuite, Infor M3, Autodesk…
- [Quote Build](plugins/claude-for-manufacturing/skills/quote-build.md): Produces the make-to-order quote from the intake form, comparable prior jobs and cost history, with every number traced to where it came from — material at the price actually paid on a named purchase…
- [RFQ to Quote](plugins/claude-for-manufacturing/skills/rfq-to-quote.md): Runs the whole RFQ-to-quote chain end to end: reads the inquiry and its drawings, checks it against what the plant can build, drafts the questions back, returns a provisional bid/no-bid, pulls cost…
- [Root Cause and CAPA](plugins/claude-for-manufacturing/skills/root-cause-capa.md): Reads sensor history, inspection measurements, maintenance records and prior tickets onto one verified timeline, runs the pattern checks in code rather than by eye — SPC drift, clustering by lot…
- [Supplier-Caused Escape to Alternate Source](plugins/claude-for-manufacturing/skills/supplier-escape-to-alternate-source.md): Runs the cross-area chain from a nonconformance traced to purchased material through to an alternate-source RFQ: writes the NCR and its containment, establishes root cause against the supplier rather…
- [Supplier Quote Request](plugins/claude-for-manufacturing/skills/supplier-quote-request.md): Builds the RFQ package that goes out to suppliers — drawing and specification at the verified current revision, the demand picture, the quality clause list, commercial terms, and a mandated response…
- [Trade Study Report](plugins/claude-for-manufacturing/skills/trade-study-report.md): Turns a filled-in trade study matrix and its analysis results into a scored comparison and a decision memo, with every score cited to its source. Runs the sensitivity analysis every time — where the…

## plugins/claude-md-management/commands

- [/revise-claude-md](plugins/claude-md-management/commands/revise-claude-md.md): Update CLAUDE.md with learnings from this session

## plugins/claude-md-management/skills

- [CLAUDE.md Improver](plugins/claude-md-management/skills/claude-md-improver.md): Audit and improve CLAUDE.md files in repositories. Use when user asks to check, audit, update, improve, or fix CLAUDE.md files. Scans for all CLAUDE.md files, evaluates quality against templates…

## plugins/claude-security

- [Attack surface analysis: the details](plugins/claude-security/attack-surface.md): An attack surface analysis follows the method in Anthropic's research post Using Claude to reduce the attack surface of code, by reading your code: it leaves out that method's checks that build and…
- [Claude Security Plugin for Claude Code in GitHub Actions](plugins/claude-security/ci.md): This action scans code for security vulnerabilities in two ways.
- [Run a scan in a full-screen view](plugins/claude-security/tui.md): With `--tui`, the `claude-security` command starts a scan of your repository with the Claude Security plugin, and shows its progress full screen.

## plugins/claude-security/agents

- [attack-surface-redactor](plugins/claude-security/agents/attack-surface-redactor.md): Restricted agent dispatched by the attack-surface-analysis skill to replace the credential values in a finished attack surface analysis's result files with [REDACTED]; not for direct invocation.
- [Attack surface analysis: stage agent](plugins/claude-security/agents/attack-surface-stage.md): Runs one stage of an attack surface analysis end to end and returns that stage's report as its final message, for the session to save; dispatched by the attack-surface-analysis skill, not for direct…
- [Attack surface analysis: clean agent](plugins/claude-security/agents/attack-surface-verifier.md): Tries to prove the claims of one attack surface analysis stage wrong, with no sight of that stage's reasoning; dispatched within the attack-surface-analysis skill, not for direct invocation, scanning…
- [claude-security](plugins/claude-security/agents/claude-security.md): The orchestrator of the Claude Security plugin, for use only as the main agent of a session (claude --agent claude-security:claude-security), where it runs a scan end to end and can turn its findings…
- [explore](plugins/claude-security/agents/explore.md): Read-only code explorer that the plugin's other agents dispatch to map a codebase — locate files, trace how a flow is wired, find every caller of a symbol, answer "where does X happen".
- [finding-explainer](plugins/claude-security/agents/finding-explainer.md): Restricted agent dispatched by the GitHub Action's scan to explain one finding in plain words for the pull request's review; not for direct invocation.
- [patch-generator](plugins/claude-security/agents/patch-generator.md): Implements the fix for one finding inside a scratch workspace clone, staged for review and delivery as a patch file; dispatched by the fix job, not for direct invocation.
- [patch-verifier](plugins/claude-security/agents/patch-verifier.md): The single verifier per fix round — reviews the workspace's staged diff against the finding, runs the tests, and states the three confidence claims a patch file must earn; dispatched by the fix job…
- [scan-component-researcher](plugins/claude-security/agents/scan-component-researcher.md): Restricted read-only vulnerability researcher dispatched by the Claude Security plugin's scan workflow to review one component of a repository; not for direct invocation or general exploration.
- [scan-context](plugins/claude-security/agents/scan-context.md): Restricted read-only agent dispatched by the Claude Security plugin's scan workflow to summarize the documents that guide a scan; not for direct invocation.
- [scan-inventory](plugins/claude-security/agents/scan-inventory.md): Restricted read-only planner dispatched by the Claude Security plugin's scan workflow to split the repository into components, brief each component's researcher and account for every top-level…
- [scan-loader](plugins/claude-security/agents/scan-loader.md): Restricted read-only loader dispatched by the Claude Security scan workflow to return one JSON file from the run directory; not for direct invocation.
- [scan-path-checker](plugins/claude-security/agents/scan-path-checker.md): Restricted read-only agent dispatched by the Claude Security plugin's scan workflow to check whether a few files of the scan root exist and to return one line of others; not for direct invocation.
- [scan-redactor](plugins/claude-security/agents/scan-redactor.md): Restricted agent dispatched by the Claude Security scan jobs to replace the credential values in a finished scan's report files with [REDACTED]; not for direct invocation.
- [scan-researcher](plugins/claude-security/agents/scan-researcher.md): Restricted read-only vulnerability researcher dispatched by the Claude Security scan workflow; not for direct invocation or general exploration.
- [scan-sheet-researcher](plugins/claude-security/agents/scan-sheet-researcher.md): Restricted security researcher dispatched by the Claude Security plugin's scan workflow for one job of a scan; not for direct invocation or general exploration.
- [scan-verifier](plugins/claude-security/agents/scan-verifier.md): Restricted read-only verifier dispatched by the Claude Security scan workflow to vote on one candidate finding; not for direct invocation.

## plugins/claude-security/skills

- [Attack Surface Analysis](plugins/claude-security/skills/attack-surface-analysis.md): Attack surface analysis: a long audit in three stages (default attack surface reduction, early reachability audit, configuration interaction audit) that ends in reports and patch files, with every…
- [GitHub Action scan](plugins/claude-security/skills/ci-review.md): The scan that the plugin's GitHub Action runs.
- [Claude Security](plugins/claude-security/skills/claude-security.md): Claude Security: scan the codebase (the whole repository or a scoped part of it), scan changes (this branch's or a pull request's diff, or one commit), triage existing findings (another scanner's…
- [Claude Security: the hosted product](plugins/claude-security/skills/hosted.md): Hosted Claude Security: list what it has open for this repository, show one of its findings from a link or an ID (also to fix it), check on a project, or say how to add this repository. Load it…
- [install-cli](plugins/claude-security/skills/install-cli.md): Write the claude-security command to ~/.local/bin, to run a scan by name from your shell.
- [Claude Security plugin: the threat model](plugins/claude-security/skills/threat-model.md): Claude Security plugin: create or update a repository's threat model, or check the findings of a report that this plugin wrote against how the system is deployed.

## plugins/code-modernization/agents

- [architecture-critic](plugins/code-modernization/agents/architecture-critic.md): Reviews proposed target architectures and transformed code against modern best practice. Adversarial — looks for over-engineering, missed requirements, and simpler alternatives.
- [business-rules-extractor](plugins/code-modernization/agents/business-rules-extractor.md): Mines domain logic, calculations, validations, and policies from legacy code into testable Given/When/Then specifications. Use when you need to separate "what the business requires" from "how the old…
- [legacy-analyst](plugins/code-modernization/agents/legacy-analyst.md): Deep-reads legacy codebases (COBOL, Java, .NET, Node, anything) to build structural and behavioral understanding. Use for discovery, dependency mapping, dead-code detection, and "what does this…
- [scaffolder](plugins/code-modernization/agents/scaffolder.md): Scaffolds one service of a reimagined system from the approved architecture and spec — project skeleton, domain model, API stubs, executable acceptance tests. Write access is scoped to its own…
- [security-auditor](plugins/code-modernization/agents/security-auditor.md): Adversarial security reviewer — OWASP Top 10, CWE, dependency CVEs, secrets, injection. Use for security debt scanning and pre-modernization hardening.
- [test-engineer](plugins/code-modernization/agents/test-engineer.md): Writes characterization, contract, and equivalence tests that pin down legacy behavior so transformation can be proven correct. Use before any rewrite.
- [uplift-migrator](plugins/code-modernization/agents/uplift-migrator.md): Migrates ONE project/module of an in-flight same-stack version uplift by applying a proven pilot playbook — minimal diff, then runs that unit's real build to prove it. Refuses to migrate anything if…
- [version-delta-analyst](plugins/code-modernization/agents/version-delta-analyst.md): Identifies the breaking changes between two versions of the SAME stack (e.g. .NET Framework → modern .NET, Java 8 → a current LTS, Spring Boot 2 → the current release) that actually bite a given…

## plugins/code-modernization/commands

- [/modernize-assess](plugins/code-modernization/commands/modernize-assess.md): What am I dealing with? Inventory, complexity, debt, security and a recommended modernization pattern
- [/modernize-brief](plugins/code-modernization/commands/modernize-brief.md): Write the phased Modernization Brief — the plan a steering committee approves and the build commands execute against
- [/modernize-extract-rules](plugins/code-modernization/commands/modernize-extract-rules.md): Mine the business rules out of the code into testable Given/When/Then rule cards with file:line citations
- [/modernize-harden](plugins/code-modernization/commands/modernize-harden.md): Security scan of the legacy system with a reviewable remediation patch (OWASP, CWE, CVEs, secrets, injection)
- [/modernize-map](plugins/code-modernization/commands/modernize-map.md): Show me the structure — dependencies, data flow, entry points and business flows, as an interactive map
- [/modernize-preflight](plugins/code-modernization/commands/modernize-preflight.md): Run this first — checks the environment, records where the code lives, and says what to fix before anything else runs
- [/modernize-reimagine](plugins/code-modernization/commands/modernize-reimagine.md): Rebuild the system from its extracted intent on a new architecture, with two human checkpoints
- [/modernize-review](plugins/code-modernization/commands/modernize-review.md): Confirm or correct the business rules that need a person's judgement; the plan and the build read your answers
- [/modernize-status](plugins/code-modernization/commands/modernize-status.md): Where am I? Progress, what is stale, and the exact next command to run — start here when unsure
- [/modernize-transform](plugins/code-modernization/commands/modernize-transform.md): Rewrite one legacy module in the target stack, with tests that prove it behaves the same
- [/modernize-uplift](plugins/code-modernization/commands/modernize-uplift.md): Same-stack version uplift (e.g. .NET Framework to modern .NET, Java 8 to the current LTS) — keep the code, fix the version deltas, prove nothing changed
- [/modernize-verify](plugins/code-modernization/commands/modernize-verify.md): Prove the modernized code behaves like the legacy, with an independent re-check and one verdict per module
- [/modernize](plugins/code-modernization/commands/modernize.md): Start here — say what you want done with your code and get the plan and the first step

## plugins/code-review/commands

- [/code-review](plugins/code-review/commands/code-review.md): Code review a pull request

## plugins/code-simplifier/agents

- [code-simplifier](plugins/code-simplifier/agents/code-simplifier.md): Simplifies and refines code for clarity, consistency, and maintainability while preserving all functionality. Focuses on recently modified code unless instructed otherwise.

## plugins/commit-commands/commands

- [/clean_gone](plugins/commit-commands/commands/clean-gone.md): Cleans up all git branches marked as [gone] (branches that have been deleted on the remote but still exist locally), including removing associated worktrees.
- [/commit-push-pr](plugins/commit-commands/commands/commit-push-pr.md): Commit, push, and open a PR
- [/commit](plugins/commit-commands/commands/commit.md): Create a git commit

## plugins/cwc-makers/commands

- [/maker-setup](plugins/cwc-makers/commands/maker-setup.md): Onboard a Code-with-Claude Makers Cardputer — fetch the build-with-claude repo, flash firmware, and install the Claude Buddy apps.

## plugins/cwc-makers/skills

- [Cardputer Buddy app bundle](plugins/cwc-makers/skills/cardputer-buddy.md): Iterate on the Cardputer-Adv MicroPython app bundle (Claude Buddy, Snake, Hello) after the device is already provisioned via m5-onboard. Use when the user wants to add a new app, push a single…
- [M5Stack Onboarding](plugins/cwc-makers/skills/m5-onboard.md): End-to-end onboarding for a freshly-plugged-in M5Stack ESP32 device (Cardputer, Cardputer-Adv, Core, CoreS3, Stick) — detect on USB, flash UIFlow 2.0 firmware, and install the Claude Buddy…

## plugins/example-plugin/commands

- [Example Command (Legacy commands/ Format)](plugins/example-plugin/commands/example-command.md): An example slash command that demonstrates command frontmatter options (legacy format)

## plugins/example-plugin/skills

- [Example Command (Skill Format)](plugins/example-plugin/skills/example-command.md): An example user-invoked skill that demonstrates frontmatter options and the skills/&lt;name>/SKILL.md layout
- [Example Skill](plugins/example-plugin/skills/example-skill.md): This skill should be used when the user asks to "demonstrate skills", "show skill format", "create a skill template", or discusses skill development patterns. Provides a reference template for…

## plugins/feature-dev/agents

- [code-architect](plugins/feature-dev/agents/code-architect.md): Designs feature architectures by analyzing existing codebase patterns and conventions, then providing comprehensive implementation blueprints with specific files to create/modify, component designs…
- [code-explorer](plugins/feature-dev/agents/code-explorer.md): Deeply analyzes existing codebase features by tracing execution paths, mapping architecture layers, understanding patterns and abstractions, and documenting dependencies to inform new development
- [code-reviewer](plugins/feature-dev/agents/code-reviewer.md): Reviews code for bugs, logic errors, security vulnerabilities, code quality issues, and adherence to project conventions, using confidence-based filtering to report only high-priority issues that…

## plugins/feature-dev/commands

- [Feature Development](plugins/feature-dev/commands/feature-dev.md): Guided feature development with codebase understanding and architecture focus

## plugins/frontend-design/skills

- [Frontend Design](plugins/frontend-design/skills/frontend-design.md): Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. Helps with aesthetic direction, typography, and making choices that don't read as templated…

## plugins/hookify/agents

- [conversation-analyzer](plugins/hookify/agents/conversation-analyzer.md): Use this agent when analyzing conversation transcripts to find behaviors worth preventing with hooks. Typical triggers include the /hookify command being invoked without arguments, or the user…

## plugins/hookify/commands

- [Configure Hookify Rules](plugins/hookify/commands/configure.md): Enable or disable hookify rules interactively
- [Hookify Plugin Help](plugins/hookify/commands/help.md): Get help with the hookify plugin
- [Hookify - Create Hooks from Unwanted Behaviors](plugins/hookify/commands/hookify.md): Create hooks to prevent unwanted behaviors from conversation analysis or explicit instructions
- [List Hookify Rules](plugins/hookify/commands/list.md): List all configured hookify rules

## plugins/hookify/skills

- [Writing Hookify Rules](plugins/hookify/skills/writing-rules.md): This skill should be used when the user asks to "create a hookify rule", "write a hook rule", "configure hookify", "add a hookify rule", or needs guidance on hookify rule syntax and patterns.

## plugins/math-olympiad/skills

- [Math Olympiad Solver](plugins/math-olympiad/skills/math-olympiad.md): Solve competition math problems (IMO, Putnam, USAMO, AIME) with adversarial verification that catches the errors self-verification misses. Activates when asked to 'solve this IMO problem', 'prove…

## plugins/math-proof/agents

- [math-proof-judge](plugins/math-proof/agents/math-proof-judge.md): The math-proof judge: it plans each round's questions, reads the answers, keeps the summary and ledger, and writes up, revises and finalizes proof.md. It does one step per launch and is launched only…
- [math-proof-worker-deep](plugins/math-proof/agents/math-proof-worker-deep.md): The higher-effort math-proof worker, used from the escalation round on (round 4, unless the siege setting ESC_ROUND says otherwise). It answers one self-contained question from a file, writing its…
- [math-proof-worker](plugins/math-proof/agents/math-proof-worker.md): A math-proof worker: it answers one self-contained question from a file, writing its answer to a file as it reasons. It has no memory between questions and is launched only by the math-proof plugin's…

## plugins/math-proof/skills

- [math-proof: siege](plugins/math-proof/skills/siege.md): Work on one hard mathematics problem in rounds: each round a judge writes a few self-contained questions, independent workers answer them, and the judge keeps a ledger of what is proved, refuted and…
- [math-proof: solo](plugins/math-proof/skills/solo.md): Work on one hard mathematics problem in this session yourself, with no sub-agents: reason in stages, record each settled step in a notes file so that nothing written is lost if a response is cut off…

## plugins/mcp-server-dev/skills

- [Build an MCP App (Interactive UI Widgets)](plugins/mcp-server-dev/skills/build-mcp-app.md): This skill should be used when the user wants to build an "MCP app", add "interactive UI" or "widgets" to an MCP server, "render components in chat", build "MCP UI resources", make a tool that shows…
- [Build an MCP Server](plugins/mcp-server-dev/skills/build-mcp-server.md): This skill should be used when the user asks to "build an MCP server", "create an MCP", "make an MCP integration", "wrap an API for Claude", "expose tools to Claude", "make an MCP app", or discusses…
- [Build an MCPB (Bundled Local MCP Server)](plugins/mcp-server-dev/skills/build-mcpb.md): This skill should be used when the user wants to "package an MCP server", "bundle an MCP", "make an MCPB", "ship a local MCP server", "distribute a local MCP", discusses ".mcpb files", mentions…

## plugins/mcp-server-dev/skills/build-mcp-app/references

- [Abuse protection for authless hosted servers](plugins/mcp-server-dev/skills/build-mcp-app/references/abuse-protection.md): An authless StreamableHTTP server is reachable by anything on the internet.
- [ext-apps messaging — widget ↔ host ↔ server](plugins/mcp-server-dev/skills/build-mcp-app/references/apps-sdk-messages.md): The `@modelcontextprotocol/ext-apps` package provides the `App` class (browser side) and `registerAppTool`/`registerAppResource` helpers (server side).
- [Connector-directory submission checklist](plugins/mcp-server-dev/skills/build-mcp-app/references/directory-checklist.md): Pre-flight before submitting a remote MCP app to the Claude connector directory.
- [Iframe sandbox constraints](plugins/mcp-server-dev/skills/build-mcp-app/references/iframe-sandbox.md): MCP-app widgets run inside a sandboxed `<iframe>` in the host (Claude Desktop, claude.ai).
- [Payload budgeting](plugins/mcp-server-dev/skills/build-mcp-app/references/payload-budgeting.md): Hosts cap tool-result text. claude.ai and Claude Desktop truncate at roughly 150,000 characters; Claude Code at ~25k tokens.
- [Widget Templates](plugins/mcp-server-dev/skills/build-mcp-app/references/widget-templates.md): Minimal HTML scaffolds for the common widget shapes.

## plugins/mcp-server-dev/skills/build-mcp-server/references

- [Auth for MCP Servers](plugins/mcp-server-dev/skills/build-mcp-server/references/auth.md): Auth is the reason most people end up needing a remote server even when a local one would be simpler.
- [Deploy to Cloudflare Workers](plugins/mcp-server-dev/skills/build-mcp-server/references/deploy-cloudflare-workers.md): Fastest path from zero to a live `https://` MCP URL.
- [Elicitation — spec-native user input](plugins/mcp-server-dev/skills/build-mcp-server/references/elicitation.md): Elicitation lets a server pause mid-tool-call and ask the user for structured input.
- [Remote Streamable-HTTP MCP Server — Scaffold](plugins/mcp-server-dev/skills/build-mcp-server/references/remote-http-scaffold.md): Minimal working servers in both recommended frameworks.
- [Resources & Prompts — the other two primitives](plugins/mcp-server-dev/skills/build-mcp-server/references/resources-and-prompts.md): Most servers only need tools. Reach for these when the shape of your integration doesn't fit "Claude calls a function."
- [Server capabilities — the rest of the spec](plugins/mcp-server-dev/skills/build-mcp-server/references/server-capabilities.md): Features beyond the three core primitives.
- [Tool Design — Writing Tools Claude Uses Correctly](plugins/mcp-server-dev/skills/build-mcp-server/references/tool-design.md): Tool schemas and descriptions are prompt engineering.
- [Version pins](plugins/mcp-server-dev/skills/build-mcp-server/references/versions.md): Every version-sensitive claim in this skill, in one place.

## plugins/mcp-server-dev/skills/build-mcpb/references

- [Local MCP Security](plugins/mcp-server-dev/skills/build-mcpb/references/local-security.md): Claude drives it. That combination means: tool inputs are untrusted, even though they come from an AI the user trusts.
- [MCPB Manifest Schema (v0.4)](plugins/mcp-server-dev/skills/build-mcpb/references/manifest-schema.md): Validated against `github.com/anthropics/mcpb/schemas/mcpb-manifest-v0.4.schema.json`.

## plugins/mcp-tunnels/commands

- [Create a Docker MCP tunnel](plugins/mcp-tunnels/commands/create-docker-mcp-tunnel.md): Stand up an Anthropic MCP tunnel locally with Docker Compose so Claude can call a private MCP server (manual-credentials quickstart).

## plugins/playground/skills

- [Playground Builder](plugins/playground/skills/playground.md): Creates interactive HTML playgrounds — self-contained single-file explorers that let users configure something visually through controls, see a live preview, and copy out a prompt. Use when the user…

## plugins/plugin-dev/agents

- [agent-creator](plugins/plugin-dev/agents/agent-creator.md): Use this agent when the user asks to "create an agent", "generate an agent", "build a new agent", "make me an agent that...", or describes agent functionality they need. Trigger when user wants to…
- [plugin-validator](plugins/plugin-dev/agents/plugin-validator.md): Use this agent when the user asks to "validate my plugin", "check plugin structure", "verify plugin is correct", "validate plugin.json", "check plugin files", or mentions plugin validation. Also…
- [skill-reviewer](plugins/plugin-dev/agents/skill-reviewer.md): Use this agent when the user has created or modified a skill and needs quality review, asks to "review my skill", "check skill quality", "improve skill description", or wants to ensure skill follows…

## plugins/plugin-dev/commands

- [Plugin Creation Workflow](plugins/plugin-dev/commands/create-plugin.md): Guided end-to-end plugin creation workflow with component design, implementation, and validation

## plugins/plugin-dev/skills

- [Agent Development for Claude Code Plugins](plugins/plugin-dev/skills/agent-development.md): This skill should be used when the user asks to "create an agent", "add an agent", "write a subagent", "agent frontmatter", "when to use description", "agent examples", "agent tools", "agent colors"…
- [Command Development for Claude Code](plugins/plugin-dev/skills/command-development.md): This skill should be used when the user asks to "create a slash command", "add a command", "write a custom command", "define command arguments", "use command frontmatter", "organize commands"…
- [Hook Development for Claude Code Plugins](plugins/plugin-dev/skills/hook-development.md): This skill should be used when the user asks to "create a hook", "add a PreToolUse/PostToolUse/Stop hook", "validate tool use", "implement prompt-based hooks", "use ${CLAUDE_PLUGIN_ROOT}", "set up…
- [MCP Integration for Claude Code Plugins](plugins/plugin-dev/skills/mcp-integration.md): This skill should be used when the user asks to "add MCP server", "integrate MCP", "configure MCP in plugin", "use .mcp.json", "set up Model Context Protocol", "connect external service", mentions…
- [Plugin Settings Pattern for Claude Code Plugins](plugins/plugin-dev/skills/plugin-settings.md): This skill should be used when the user asks about "plugin settings", "store plugin configuration", "user-configurable plugin", ".local.md files", "plugin state files", "read YAML frontmatter"…
- [Plugin Structure for Claude Code](plugins/plugin-dev/skills/plugin-structure.md): This skill should be used when the user asks to "create a plugin", "scaffold a plugin", "understand plugin structure", "organize plugin components", "set up plugin.json", "use ${CLAUDE_PLUGIN_ROOT}"…
- [Skill Development for Claude Code Plugins](plugins/plugin-dev/skills/skill-development.md): This skill should be used when the user wants to "create a skill", "add a skill to plugin", "write a new skill", "improve skill description", "organize skill content", or needs guidance on skill…

## plugins/plugin-dev/skills/agent-development/examples

- [AI-Assisted Agent Generation Template](plugins/plugin-dev/skills/agent-development/examples/agent-creation-prompt.md): Use this template to generate agents using Claude with the agent creation system prompt.
- [Complete Agent Examples](plugins/plugin-dev/skills/agent-development/examples/complete-agent-examples.md): Full, production-ready agent examples for common use cases.

## plugins/plugin-dev/skills/agent-development/references

- [Agent Creation System Prompt](plugins/plugin-dev/skills/agent-development/references/agent-creation-system-prompt.md): This is the system prompt to drive AI-assisted agent generation.
- [System Prompt Design Patterns](plugins/plugin-dev/skills/agent-development/references/system-prompt-design.md): Complete guide to writing effective agent system prompts that enable autonomous, high-quality operation.
- [Agent Triggering: Best Practices](plugins/plugin-dev/skills/agent-development/references/triggering-examples.md): Complete guide to writing trigger descriptions that cause an agent to be dispatched reliably.

## plugins/plugin-dev/skills/command-development

- [Command Development Skill](plugins/plugin-dev/skills/command-development/overview.md): Comprehensive guidance on creating Claude Code slash commands, including file format, frontmatter options, dynamic arguments, and best practices.

## plugins/plugin-dev/skills/command-development/examples

- [Plugin Command Examples](plugins/plugin-dev/skills/command-development/examples/plugin-commands.md): Practical examples of commands designed for Claude Code plugins, demonstrating plugin-specific patterns and features.
- [Simple Command Examples](plugins/plugin-dev/skills/command-development/examples/simple-commands.md): Basic slash command patterns for common use cases.

## plugins/plugin-dev/skills/command-development/references

- [Advanced Workflow Patterns](plugins/plugin-dev/skills/command-development/references/advanced-workflows.md): Multi-step command sequences and composition patterns for complex workflows.
- [Command Documentation Patterns](plugins/plugin-dev/skills/command-development/references/documentation-patterns.md): Strategies for creating self-documenting, maintainable commands with excellent user experience.
- [Command Frontmatter Reference](plugins/plugin-dev/skills/command-development/references/frontmatter-reference.md): Complete reference for YAML frontmatter fields in slash commands.
- [Interactive Command Patterns](plugins/plugin-dev/skills/command-development/references/interactive-commands.md): Comprehensive guide to creating commands that gather user feedback and make decisions through the AskUserQuestion tool.
- [Marketplace Considerations for Commands](plugins/plugin-dev/skills/command-development/references/marketplace-considerations.md): Guidelines for creating commands designed for distribution and marketplace success.
- [Plugin-Specific Command Features Reference](plugins/plugin-dev/skills/command-development/references/plugin-features-reference.md): This reference covers features and patterns specific to commands bundled in Claude Code plugins.
- [Command Testing Strategies](plugins/plugin-dev/skills/command-development/references/testing-strategies.md): Comprehensive strategies for testing slash commands before deployment and distribution.

## plugins/plugin-dev/skills/hook-development

- [Hook Development Utility Scripts](plugins/plugin-dev/skills/hook-development/scripts.md): These scripts help validate, test, and lint hook implementations before deployment.

## plugins/plugin-dev/skills/hook-development/references

- [Advanced Hook Use Cases](plugins/plugin-dev/skills/hook-development/references/advanced.md): This reference covers advanced hook patterns and techniques for sophisticated automation workflows.
- [Migrating from Basic to Advanced Hooks](plugins/plugin-dev/skills/hook-development/references/migration.md): This guide shows how to migrate from basic command hooks to advanced prompt-based hooks for better maintainability and flexibility.
- [Common Hook Patterns](plugins/plugin-dev/skills/hook-development/references/patterns.md): This reference provides common, proven patterns for implementing Claude Code hooks.

## plugins/plugin-dev/skills/mcp-integration/references

- [MCP Authentication Patterns](plugins/plugin-dev/skills/mcp-integration/references/authentication.md): Complete guide to authentication methods for MCP servers in Claude Code plugins.
- [MCP Server Types: Deep Dive](plugins/plugin-dev/skills/mcp-integration/references/server-types.md): Complete reference for all MCP server types supported in Claude Code plugins.
- [Using MCP Tools in Commands and Agents](plugins/plugin-dev/skills/mcp-integration/references/tool-usage.md): Complete guide to using MCP tools effectively in Claude Code plugin commands and agents.

## plugins/plugin-dev/skills/plugin-settings/examples

- [Create Plugin Settings](plugins/plugin-dev/skills/plugin-settings/examples/create-settings-command.md): Create plugin settings file with user preferences
- [Example Plugin Settings File](plugins/plugin-dev/skills/plugin-settings/examples/example-settings.md): Changes require Claude Code restart - hooks can't be hot-swapped.

## plugins/plugin-dev/skills/plugin-settings/references

- [Settings File Parsing Techniques](plugins/plugin-dev/skills/plugin-settings/references/parsing-techniques.md): Complete guide to parsing `.claude/plugin-name.local.md` files in bash scripts.
- [Real-World Plugin Settings Examples](plugins/plugin-dev/skills/plugin-settings/references/real-world-examples.md): Detailed analysis of how production plugins use the `.claude/plugin-name.local.md` pattern.

## plugins/plugin-dev/skills/plugin-structure

- [Plugin Structure Skill](plugins/plugin-dev/skills/plugin-structure/overview.md): Comprehensive guidance on Claude Code plugin architecture, directory layout, and best practices.

## plugins/plugin-dev/skills/plugin-structure/examples

- [Advanced Plugin Example](plugins/plugin-dev/skills/plugin-structure/examples/advanced-plugin.md): A complex, enterprise-grade plugin with MCP integration and advanced organization.
- [Minimal Plugin Example](plugins/plugin-dev/skills/plugin-structure/examples/minimal-plugin.md): A bare-bones plugin with a single command.
- [Standard Plugin Example](plugins/plugin-dev/skills/plugin-structure/examples/standard-plugin.md): A well-structured plugin with commands, agents, and skills.

## plugins/plugin-dev/skills/plugin-structure/references

- [Component Organization Patterns](plugins/plugin-dev/skills/plugin-structure/references/component-patterns.md): Advanced patterns for organizing plugin components effectively.
- [Plugin Manifest Reference](plugins/plugin-dev/skills/plugin-structure/references/manifest-reference.md): Complete reference for `plugin.json` configuration.

## plugins/plugin-dev/skills/skill-development/references

- [Skill Creator](plugins/plugin-dev/skills/skill-development/references/skill-creator-original.md): Guide for creating effective skills. This skill should be used when users want to create a new skill (or update an existing skill) that extends Claude's capabilities with specialized knowledge…

## plugins/pr-review-toolkit/agents

- [code-reviewer](plugins/pr-review-toolkit/agents/code-reviewer.md): Use this agent when you need to review code for adherence to project guidelines, style guides, and best practices. This agent should be used proactively after writing or modifying code, especially…
- [code-simplifier](plugins/pr-review-toolkit/agents/code-simplifier.md): Use this agent when code has been written or modified and needs to be simplified for clarity, consistency, and maintainability while preserving all functionality. This agent should be triggered…
- [comment-analyzer](plugins/pr-review-toolkit/agents/comment-analyzer.md): Use this agent when you need to analyze code comments for accuracy, completeness, and long-term maintainability. This includes (1) after generating large documentation comments or docstrings, (2)…
- [pr-test-analyzer](plugins/pr-review-toolkit/agents/pr-test-analyzer.md): Use this agent when you need to review a pull request for test coverage quality and completeness. This agent should be invoked after a PR is created or updated to ensure tests adequately cover new…
- [silent-failure-hunter](plugins/pr-review-toolkit/agents/silent-failure-hunter.md): Use this agent when reviewing code changes in a pull request to identify silent failures, inadequate error handling, and inappropriate fallback behavior. This agent should be invoked proactively…
- [type-design-analyzer](plugins/pr-review-toolkit/agents/type-design-analyzer.md): Use this agent when you need expert analysis of type design in your codebase. Specifically use it (1) when introducing a new type to ensure it follows best practices for encapsulation and invariant…

## plugins/pr-review-toolkit/commands

- [Comprehensive PR Review](plugins/pr-review-toolkit/commands/review-pr.md): Comprehensive PR review using specialized agents

## plugins/project-artifact/skills

- [project-artifact — an opinionated project status page](plugins/project-artifact/skills/project-artifact.md): Generate and publish a project status artifact — an opinionated, tabbed status page for a project too big for one update (overview & success criteria, the workstream sequence, next steps, plus…

## plugins/ralph-loop/commands

- [Cancel Ralph](plugins/ralph-loop/commands/cancel-ralph.md): Cancel active Ralph Loop
- [Ralph Loop Plugin Help](plugins/ralph-loop/commands/help.md): Explain Ralph Loop plugin and available commands
- [Ralph Loop Command](plugins/ralph-loop/commands/ralph-loop.md): Start Ralph Loop in current session

## plugins/receipts/skills

- [/receipts — personal Claude Code impact report](plugins/receipts/skills/receipts.md): Generate a personal Claude Code usage & impact report ("receipts") from this machine's local session transcripts — for justifying Claude Code usage/spend to a manager, self-review, or "what have I…

## plugins/session-report/skills

- [Session Report](plugins/session-report/skills/session-report.md): Generate an explorable HTML report of Claude Code session usage (tokens, cache, subagents, skills, expensive prompts) from ~/.claude/projects transcripts.

## plugins/skill-creator/skills

- [Skill Creator](plugins/skill-creator/skills/skill-creator.md): Create new skills, modify and improve existing skills, and measure skill performance. Use when users want to create a skill from scratch, edit, or optimize an existing skill, run evals to test a…

## plugins/skill-creator/skills/skill-creator/agents

- [Post-hoc Analyzer Agent](plugins/skill-creator/skills/skill-creator/agents/analyzer.md): Analyze blind comparison results to understand WHY the winner won and generate improvement suggestions.
- [Blind Comparator Agent](plugins/skill-creator/skills/skill-creator/agents/comparator.md): Compare two outputs WITHOUT knowing which skill produced them.
- [Grader Agent](plugins/skill-creator/skills/skill-creator/agents/grader.md): Evaluate expectations against an execution transcript and outputs.

## plugins/skill-creator/skills/skill-creator/references

- [JSON Schemas](plugins/skill-creator/skills/skill-creator/references/schemas.md): This document defines the JSON schemas used by skill-creator.

## skills

- [Building Custom Skills for Claude](skills/custom-development.md) (2025-10-15): Create, deploy, and manage custom skills extending Claude with specialized organizational workflows.
- [Claude Skills for Financial Applications](skills/financial-applications.md) (2025-10-15): Build financial dashboards and portfolio analytics using Claude's Excel, PowerPoint, PDF skills.
- [Introduction to Claude Skills](skills/introduction.md) (2025-10-14): Create documents, analyze data, automate workflows with Claude's Excel, PowerPoint, PDF skills.

## skills/custom-skills

- [Financial Ratio Calculator Skill](skills/custom-skills/analyzing-financial-statements.md): This skill calculates key financial ratios and metrics from financial statement data for investment analysis
- [Corporate Brand Guidelines Skill](skills/custom-skills/applying-brand-guidelines.md): This skill applies consistent corporate branding and styling to all generated documents including colors, fonts, layouts, and messaging
- [Financial Modeling Suite](skills/custom-skills/creating-financial-models.md): This skill provides an advanced financial modeling suite with DCF analysis, sensitivity testing, Monte Carlo simulations, and scenario planning for investment decisions

## skills/custom-skills/applying-brand-guidelines

- [Brand Guidelines Reference](skills/custom-skills/applying-brand-guidelines/reference.md)

## third-party

- [Deepgram \<> Claude Cookbooks](third-party/deepgram.md): Deepgram is a foundational AI company providing the speech-to-text, text-to-speech, text-to-text and language intelligence capabilities you need to make your data readable and actionable by human or…
- [ElevenLabs \<> Claude Cookbooks](third-party/elevenlabs.md): ElevenLabs provides AI-powered speech-to-text and text-to-speech APIs for creating natural-sounding voice applications with advanced features like voice cloning and streaming synthesis.
- [LlamaIndex \<> Claude Cookbooks](third-party/llamaindex.md): LlamaIndex is a data framework for LLM-based applications that benefit from context augmentation.

## third-party/deepgram

- [Transcribe an audio file with Deepgram & use Anthropic to prepare interview questions!](third-party/deepgram/prerecorded-audio.md) (2024-04-10): Transcribe audio with Deepgram and generate interview questions using Claude for preparation.

## third-party/elevenlabs

- [Low Latency Voice Assistant with ElevenLabs and Claude](third-party/elevenlabs/low-latency-stt-claude-tts.md) (2025-11-24): Build a low-latency voice assistant using ElevenLabs for speech-to-text and text-to-speech combined with Claude.

## third-party/llamaindex

- [RAG Pipeline with LlamaIndex](third-party/llamaindex/basic-rag-with-llamaindex.md) (2024-03-01): Build basic RAG pipeline with LlamaIndex for document retrieval and question answering.
- [Multi-Document Agents](third-party/llamaindex/multi-document-agents.md) (2024-03-02): Build RAG for large document collections using DocumentAgents with ReAct Agent pattern.
- [Multi-Modal](third-party/llamaindex/multi-modal.md) (2024-03-08): Use LlamaIndex's Anthropic MultiModal LLM abstraction for image understanding and reasoning.
- [ReAct Agent](third-party/llamaindex/react-agent.md) (2024-03-02): Create ReAct agents with LlamaIndex for tool-based reasoning and action workflows.
- [RouterQuery Engine](third-party/llamaindex/router-query-engine.md) (2024-03-01): Route queries to different indices using LlamaIndex RouterQueryEngine for multi-document search.
- [SubQuestionQueryEngine](third-party/llamaindex/subquestion-query-engine.md) (2024-03-01): Decompose complex queries into sub-questions across multiple documents using LlamaIndex engine.

## third-party/mongodb

- [How to Build A RAG System Using Claude And MongoDB](third-party/mongodb/rag-using-mongodb.md) (2024-03-06): Build chatbot RAG system with Claude and MongoDB using tech news as knowledge base.

## third-party/pinecone

- [Claude RAG Agents with LangChain v1](third-party/pinecone/claude-3-rag-agent.md) (2024-03-14): Build RAG agents with Claude using LangChain v1's updated agent framework patterns.
- [Retrieval-Augmented Generation using Pinecone](third-party/pinecone/rag-using-pinecone.md) (2024-02-18): Connect Claude with Pinecone vector database for retrieval-augmented generation and semantic search.

## third-party/voyageai

- [Embeddings](third-party/voyageai/how-to-create-embeddings.md): Text embeddings are numerical representations of text strings, represented as a vector of floating point numbers.

## third-party/wolframalpha

- [Using the Wolfram Alpha LLM API as a Tool with Claude](third-party/wolframalpha/using-llm-api.md) (2024-04-03): Integrate Wolfram Alpha LLM API as Claude tool for computational queries and answers.

## tool-use

- [Automatic Context Compaction](tool-use/automatic-context-compaction.md) (2025-11-24): Manage context limits in long-running agentic workflows by automatically compressing conversation history.
- [Using a Calculator Tool with Claude](tool-use/calculator-tool.md) (2024-04-03): Provide Claude with calculator tool for arithmetic operations and mathematical problem solving.
- [Context Engineering for AI Agents: Memory vs. Compaction vs. Tool Clearing](tool-use/context-engineering.md) (2026-03-20): Compare context engineering strategies for long-running agents and learn when each applies, what it costs, and how they compose.
- [Creating a Customer Service Agent with Client-Side Tools](tool-use/customer-service-agent.md) (2024-04-03): Build customer service chatbot with Claude using tools for customer lookup and order management.
- [Extracting Structured JSON using Claude and Tool Use](tool-use/extracting-structured-json.md) (2024-04-03): Extract structured JSON data from various inputs using Claude's tool use capabilities.
- [Context Editing & Memory for Long-Running Agents](tool-use/memory-cookbook.md) (2025-05-22): Build AI agents with persistent memory using Claude's memory tool and context editing.
- [Encouraging parallel tool calls with a batch tool](tool-use/parallel-tools.md) (2025-03-05): Use a batch tool meta-pattern to encourage Claude to make parallel tool calls in a single turn.
- [Programatic Tool Calling (PTC) with the Claude API](tool-use/programmatic-tool-calling-ptc.md) (2025-11-24): Reduce latency and token consumption by letting Claude write code that calls tools programmatically in the code execution environment.
- [Threat Intelligence Enrichment Agent](tool-use/threat-intel-enrichment-agent.md) (2026-04-07): Build an agent that autonomously investigates IOCs by querying multiple threat intel sources, cross-referencing findings, mapping to MITRE ATT&CK, and producing structured reports for SIEM and SOAR…
- [Tool choice](tool-use/tool-choice.md) (2024-05-15): Control how Claude selects tools using tool_choice parameter for forced or auto selection.
- [Tool Search: Alternate Approaches](tool-use/tool-search-alternate-approaches.md): Users have a lot of flexibility to design tool search to keep Claude's context (and Messages requests) as focused as possible.
- [Tool Search with Embeddings: Scaling Claude to Thousands of Tools](tool-use/tool-search-with-embeddings.md) (2025-11-24): Scale Claude applications to thousands of tools using semantic embeddings for dynamic tool discovery.
- [Using Vision with Tools](tool-use/vision-with-tools.md) (2024-05-15): Combine Claude's vision with tools to extract structured data from images like nutrition labels.
- [Note-Saving Tool with Pydantic and Anthropic Tool Use](tool-use/with-pydantic.md) (2024-04-12): Create validated tools using Pydantic models for type-safe Claude tool use interactions.
