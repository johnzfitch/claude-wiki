# API guides

Claude Platform guides: models, prompting, tools, managed agents, administration.

- [API usage primer for Claude](claude-api-primer.md): The basics of the Claude API on one page, written for Claude and other agents.
- [Get your Claude API key](get-api-key.md): Create a Developer API key for the Claude API in the Claude Console, store it safely, and set it in your environment.
- [Get started with Claude](get-started.md): Make your first call to the Claude API from your terminal or your own code.
- [Start building with Claude](home.md): Build with Claude models through the Messages API or Claude Managed Agents.

## about-claude

- [Additional resources](about-claude/additional-resources.md): Learning resources and documentation formats optimized for AI ingestion.
- [API credits for Max, Ultra, and Team plans](about-claude/api-credits-for-subscribers.md): Claim the monthly Claude Platform credits included with Claude Max, Ultra, and Team plans, and learn what they cover.
- [Glossary](about-claude/glossary.md): These concepts are not unique to Claude. This page presents a brief summary of key terms.
- [Model deprecations](about-claude/model-deprecations.md): See which Claude models are active, deprecated, or retired, and find retirement dates and recommended replacements for models and API parameters.
- [Pricing](about-claude/pricing.md): Learn about Anthropic's pricing structure for models and features

## about-claude/models

- [Choosing the right model](about-claude/models/choosing-a-model.md): Choosing a Claude model means balancing capabilities, speed, and cost. This guide covers the questions to ask, two ways to pick a starting model, and how to test the choice.
- [Migration guides](about-claude/models/migration-guide.md): Guides for migrating to the latest Claude models from previous Claude versions
- [Model IDs and versioning](about-claude/models/model-ids-and-versions.md): How Claude model IDs are structured and versioned, including the dateless format introduced with the Claude 4.6 generation and what it means for stability.
- [Optimizing for cost and intelligence](about-claude/models/optimizing-for-cost-and-intelligence.md): Balance cost and intelligence on the Claude Platform, with measured results for prompt caching, effort, model choice, output caps, and multimodel strategies.

## about-claude/use-case-guides

- [Commerce agent](about-claude/use-case-guides/commerce-agents.md): Build a shopping agent and a merchant agent on Claude using Claude for commerce, an open-source blueprint with working implementations on the Messages API, the Claude Agent SDK, and Claude Managed…
- [Content moderation](about-claude/use-case-guides/content-moderation.md): Content moderation is a critical aspect of maintaining a safe, respectful, and productive environment in digital applications. This guide discusses how Claude can be used to moderate content within…
- [Customer support agent](about-claude/use-case-guides/customer-support-chat.md): Build a customer support chatbot with Claude that answers product questions, stays on topic, and generates quotes through tool use.
- [Legal summarization](about-claude/use-case-guides/legal-summarization.md): This guide walks through how to use Claude's advanced natural language processing capabilities to efficiently summarize legal documents, extracting key information and expediting legal research. With…
- [Guides to common use cases](about-claude/use-case-guides/overview.md): Explore production guides for building common Claude use cases: ticket routing, customer support agents, content moderation, legal summarization, and commerce agents.
- [Ticket routing](about-claude/use-case-guides/ticket-routing.md): Classify customer support tickets by intent, urgency, and other criteria with Claude, then evaluate and improve the routing.

## agents-and-tools

- [MCP connector](agents-and-tools/mcp-connector.md): Connect to remote MCP servers directly from the Messages API without an MCP client, and allowlist, denylist, or configure individual tools.
- [Remote MCP servers](agents-and-tools/remote-mcp-servers.md): Connect Claude to third-party remote MCP servers through the MCP connector API. Browse example servers and review the steps to connect.

## agents-and-tools/agent-skills

- [Skill authoring best practices](agents-and-tools/agent-skills/best-practices.md): Learn how to write effective Skills that Claude can discover and use successfully.
- [Claude API skill](agents-and-tools/agent-skills/claude-api-skill.md): An open-source Agent Skill that provides Claude with up-to-date API reference material, SDK documentation, and best practices for building applications with the Claude API and Claude Managed Agents.
- [Skills for enterprise](agents-and-tools/agent-skills/enterprise.md): Governance, security review, evaluation, and organizational guidance for deploying Agent Skills at enterprise scale.
- [Agent Skills](agents-and-tools/agent-skills/overview.md): Agent Skills are modular capabilities that extend Claude's functionality. Each Skill packages instructions, metadata, and optional resources (scripts, templates) that Claude uses automatically when…
- [Get started with Agent Skills in the API](agents-and-tools/agent-skills/quickstart.md): Learn how to use Agent Skills to create documents with the Claude API in under 10 minutes.

## agents-and-tools/mcp-tunnels

- [MCP tunnel architecture on Claude Platform](agents-and-tools/mcp-tunnels/concepts.md): Canonical names for the parts of an MCP tunnel deployment, the two credential-provisioning modes, and the connection model.
- [Manage MCP tunnels on Claude Platform](agents-and-tools/mcp-tunnels/console.md): Create tunnels, register CA certificates, retrieve the tunnel token, and attach tunneled MCP servers to agents from the Claude Console.
- [Deploy MCP tunnels for Claude Platform with Docker Compose](agents-and-tools/mcp-tunnels/deploy-compose.md): Install the MCP tunnel stack on a VM using Docker Compose.
- [Deploy MCP tunnels for Claude Platform with Helm](agents-and-tools/mcp-tunnels/deploy-helm.md): Install the tunnel stack on a Kubernetes cluster using the Anthropic Helm chart.
- [MCP tunnels](agents-and-tools/mcp-tunnels/overview.md): Use MCP servers inside your private network with Claude Platform or Claude Enterprise.
- [MCP tunnels quickstart for Claude Platform](agents-and-tools/mcp-tunnels/quickstart.md): Connect Claude to a private MCP server using a local Docker Compose deployment.
- [MCP tunnels reference for Claude Platform](agents-and-tools/mcp-tunnels/reference.md): Proxy configuration fields, the Tunnels REST API, certificate requirements, and the setup component.
- [MCP tunnels security on Claude Platform](agents-and-tools/mcp-tunnels/security.md): Hardening guidance, credential rotation, breach response, and teardown for MCP tunnel deployments.
- [Troubleshoot MCP tunnels on Claude Platform](agents-and-tools/mcp-tunnels/troubleshooting.md): Diagnose connectivity, TLS, IP validation, and OAuth routing issues in a tunnel stack.

## agents-and-tools/mcp-tunnels/claude-enterprise

- [Add an MCP server to a tunnel in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/add-a-server.md): Add a route for another MCP server to a running tunnel, and add the server as a custom connector.
- [Apply a change to an MCP tunnel in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change.md): Deploy edited values or config files to a running MCP tunnel, and avoid a gap on a single Docker Compose host.
- [MCP tunnel certificate requirements in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements.md): The requirements that your own CA and server certificate must meet.
- [Your own certificates for MCP tunnels in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/certificates.md): Use your own certificate authority or server certificate with an MCP tunnel.
- [Check an MCP tunnel in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel.md): Check a tunnel's connection, test it with a tool call, find where a request failed, and print its CA fingerprint.
- [MCP tunnel stack configuration in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/configuration.md): Proxy settings, Helm chart values, upgrade options, registries and images, install names, and Argo CD behavior for the tunnel stack.
- [Wrong MCP tunnel domain or ID in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id.md): Steps to correct a tunnel domain or ID that setup stored.
- [Set up a forward proxy for an MCP tunnel in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy.md): Send the tunnel stack's outbound connections through your network's HTTP forward proxy, including one that intercepts TLS.
- [MCP tunnel limits and credentials in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/limits.md): The credentials that a tunnel uses, its maximums, and the limits that MCP servers must fit.
- [MCP tunnel expiry and renewal in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/maintain.md): Track when a tunnel's tokens and certificates expire, and check that the server certificate renews.
- [Add, check, and renew your own MCP tunnel certificates in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates.md): Add a CA to an MCP tunnel, check and renew a server certificate, or change the certificate option.
- [MCP tunnel migration in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/migration.md): Upgrade a tunnel to a new release, or move from a research preview tunnel in claude.ai.
- [MCP tunnel network requirements in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements.md): The outbound connections, IP allowlist behavior, and forward proxy settings that the tunnel stack needs.
- [Set up OAuth sign-in through an MCP tunnel in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/oauth.md): Make OAuth sign-in work for MCP servers reached through an MCP tunnel when the authorization server is private or blocks Anthropic.
- [MCP tunnels in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/overview.md): Let your organization's members use your private MCP servers from claude.ai.
- [MCP tunnel releases in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/releases.md): The supported releases with the versions and digests of the Helm chart, the tunnel client image, and the proxy image.
- [Remove an MCP tunnel in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/remove-a-tunnel.md): Remove a tunnel's connectors, stop its stack, archive it, and delete its credentials.
- [MCP tunnel setup repairs in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/repairs.md): Steps to run setup again or with a new token, revoke an unused CA, and switch to a CA that setup added.
- [Replace an MCP tunnel connect token in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token.md): Switch each install of a tunnel to a new connect token before an Owner revokes the old one.
- [Replace an MCP tunnel CA in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca.md): Move a running tunnel to a new certificate authority, whether setup created the CA or you supplied it.
- [Respond to a compromised MCP tunnel in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise.md): Archive and replace a compromised tunnel, or check each tunnel after an Owner account compromise.
- [Respond to a leaked MCP tunnel credential in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak.md): Revoke a leaked setup or connect token, check the tunnel for changes, and deploy new tokens.
- [MCP tunnel security model in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/security.md): What protects a request through an MCP tunnel, which threats remain, and what your organization is responsible for.
- [Set up an MCP tunnel in Claude Enterprise with Docker Compose](agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose.md): Create a tunnel in claude.ai, deploy the tunnel stack on a Linux host with Docker Compose, and add your MCP servers as connectors.
- [Set up an MCP tunnel in Claude Enterprise with Helm](agents-and-tools/mcp-tunnels/claude-enterprise/setup.md): Create a tunnel in claude.ai, deploy the tunnel stack to Kubernetes with Helm, Argo CD, or kubectl, and add your MCP servers as connectors.
- [MCP tunnels on several clusters or hosts in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/several-installs.md): Serve one tunnel from more than one cluster or host, and add or remove an install.
- [MCP tunnel troubleshooting in Claude Enterprise](agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting.md): Fix MCP tunnel problems: token and setup errors, a tunnel client that won't connect, stalled rollouts, routing and certificate failures, and OAuth errors.

## agents-and-tools/mcp-tunnels/claude-platform

- [MCP tunnels on Claude Platform](agents-and-tools/mcp-tunnels/claude-platform/overview.md): Call your private MCP servers from Claude Managed Agents or the Messages API.

## agents-and-tools/tool-use

- [Advisor tool](agents-and-tools/tool-use/advisor-tool.md): Pair a faster executor model with a higher-intelligence advisor model that provides strategic guidance mid-generation.
- [Async tool errors](agents-and-tools/tool-use/async-tool-errors.md): Find the fix and the cause of 400 errors that a Messages API request with async tools can return.
- [Build an async tool loop](agents-and-tools/tool-use/async-tool-loop.md): Write a complete Messages API loop that runs a slow tool in the background, answers wait calls, and ends each call that it stops.
- [Async tools with other features](agents-and-tools/tool-use/async-tools-with-other-features.md): Check whether a Messages API feature works with async tools, and which rules apply when it does.
- [Async tools](agents-and-tools/tool-use/async-tools.md): Answer a slow tool call on the Messages API right away, let Claude keep working, and send the tool's result when it's ready.
- [Bash tool](agents-and-tools/tool-use/bash-tool.md): Let Claude request shell commands that your application runs in a persistent bash session and returns as tool results.
- [Browser and computer use with the SDK toolsets](agents-and-tools/tool-use/browser-use-sdk.md): Run the browser use tool or the computer use tool from the Python or TypeScript SDK. The SDK runs the loop and the checks you configure, and you supply the browser or the desktop.
- [Browser use tool](agents-and-tools/tool-use/browser-use-tool.md): Let Claude navigate, read, and interact with webpages in your own browser environment with the browser use tool.
- [Tutorial: Build a tool-using agent](agents-and-tools/tool-use/build-a-tool-using-agent.md): A guided walkthrough from a single tool call to a production-ready agentic loop.
- [Code execution tool](agents-and-tools/tool-use/code-execution-tool.md): Run Python and Bash code in a sandboxed container to analyze data, generate files, and iterate on solutions.
- [Computer use tool](agents-and-tools/tool-use/computer-use-tool.md): Give Claude screenshot, mouse, and keyboard control of a desktop environment with the computer use tool, the computer_toolset_20260801 client toolset.
- [Define tools](agents-and-tools/tool-use/define-tools.md): Specify tool schemas, write effective descriptions, and control when Claude calls your tools.
- [Fine-grained tool streaming](agents-and-tools/tool-use/fine-grained-tool-streaming.md): Stream tool inputs without server-side JSON buffering for latency-sensitive applications.
- [Handle async tool output safely](agents-and-tools/tool-use/handle-async-tool-output-safely.md): Keep a risky step from running on a fake result or before its approval when tool calls are async.
- [Handle tool calls](agents-and-tools/tool-use/handle-tool-calls.md): Parse tool_use blocks, format tool_result responses, and handle errors with is_error.
- [How tool use works](agents-and-tools/tool-use/how-tool-use-works.md): Understand the tool use loop, where tools run, and when to use tools instead of prose.
- [Make tool calls async](agents-and-tools/tool-use/make-tool-calls-async.md): Declare the wait tool, answer a slow tool call with a running result, and send the tool's result when it's ready.
- [Manage async tool calls](agents-and-tools/tool-use/manage-async-tool-calls.md): Send progress updates, show Claude's text to the user, and end an async tool call early.
- [Manage tool context](agents-and-tools/tool-use/manage-tool-context.md): Choose among tool search, programmatic tool calling, prompt caching, and context editing to manage context bloat.
- [Memory tool](agents-and-tools/tool-use/memory-tool.md): Let Claude store and retrieve information across conversations by implementing the memory tool's file operations in your application.
- [Tool use with Claude](agents-and-tools/tool-use/overview.md): Connect Claude to external tools and APIs. See where tools run, when Claude calls them, and which tool fits your task.
- [Parallel tool use](agents-and-tools/tool-use/parallel-tool-use.md): Enable, format, and disable parallel tool calls, with message-history guidance and troubleshooting.
- [Programmatic tool calling](agents-and-tools/tool-use/programmatic-tool-calling.md): Let Claude call your tools from code in the code execution container, cutting model round trips and token use in multi-tool workflows.
- [Server tools](agents-and-tools/tool-use/server-tools.md): Work with tools that Anthropic runs: server_tool_use blocks, pause_turn continuation, mixed server and client tool turns, and domain filtering.
- [Strict tool use](agents-and-tools/tool-use/strict-tool-use.md): Enforce JSON Schema compliance on Claude's tool inputs.
- [Text editor tool](agents-and-tools/tool-use/text-editor-tool.md): Give Claude the Anthropic-defined text editor tool to view, create, and edit files, and handle its view, str_replace, create, and insert commands.
- [Tool combinations](agents-and-tools/tool-use/tool-combinations.md): Common Anthropic tool pairings for research agents, coding agents, and long-running agents.
- [Tool reference](agents-and-tools/tool-use/tool-reference.md): Directory of Anthropic-provided server tools, client tools, and client toolsets, plus reference for optional tool definition properties.
- [Tool runner (SDK)](agents-and-tools/tool-use/tool-runner.md): Use the SDK's tool runner to handle the agentic loop, error wrapping, and type safety automatically.
- [Tool search tool](agents-and-tools/tool-use/tool-search-tool.md): Scale to hundreds or thousands of tools by letting Claude search your tool catalog and load only the tools it needs.
- [Troubleshooting tool use](agents-and-tools/tool-use/troubleshooting-tool-use.md): Fix the most common tool-use errors with symptom-to-fix diagnostic tables.
- [Web fetch tool](agents-and-tools/tool-use/web-fetch-tool.md): Fetch and read content from specific URLs to augment Claude's context with live web content.
- [Web search tool](agents-and-tools/tool-use/web-search-tool.md): Give Claude access to current web content with cited sources, optional dynamic filtering, and domain controls.
- [Tool use with prompt caching](agents-and-tools/tool-use/with-prompt-caching.md): Cache tool definitions across turns and understand what invalidates your cache.

## build-with-claude

- [Batch processing](build-with-claude/batch-processing.md): Process large volumes of Messages requests asynchronously with the Message Batches API, cutting costs by 50 percent and increasing throughput.
- [Cache diagnostics](build-with-claude/cache-diagnostics.md): Diagnose unexpected prompt cache misses by comparing consecutive requests and identifying exactly where the prompt prefix diverged.
- [Citations](build-with-claude/citations.md): Ground Claude's responses in your source documents. Citations return the exact passages that support each claim, so you can verify answers and surface sources to your users.
- [Claude in Amazon Bedrock (bedrock-mantle)](build-with-claude/claude-in-amazon-bedrock.md): Call Claude through the Messages API on Amazon Bedrock's bedrock-mantle endpoint, with AWS-native authentication, billing, and security boundaries.
- [Claude in Microsoft Foundry](build-with-claude/claude-in-microsoft-foundry.md): Access Claude models through Microsoft Foundry with Azure-native endpoints and authentication.
- [Claude on Amazon Bedrock (bedrock-runtime)](build-with-claude/claude-on-amazon-bedrock-legacy.md): Use Claude models on Amazon Bedrock's bedrock-runtime endpoint, through the InvokeModel and Converse APIs.
- [Claude Platform on AWS](build-with-claude/claude-platform-on-aws.md): Access Claude's full platform capabilities through AWS with Anthropic-managed infrastructure.
- [Compaction in the background](build-with-claude/compaction-background.md): Request an on-demand compaction summary while the conversation continues on its full history, then swap the block in when it arrives.
- [Compaction that keeps recent turns](build-with-claude/compaction-keep-recent-turns.md): Summarize the older turns of a conversation with on-demand compaction and send the most recent turns after the summary, word for word.
- [Compaction on demand](build-with-claude/compaction-on-demand.md): Ask Claude to summarize a conversation when your application chooses, then continue from the summary.
- [Compaction and preserved thinking](build-with-claude/compaction-thinking-blocks.md): When thinking in turns kept after compaction, or after your own summary or cut, stays valid on models with preserved thinking, and how to check.
- [Compaction at a token threshold](build-with-claude/compaction-threshold.md): Have the API summarize older context automatically, inside an ordinary request, when the conversation reaches a token threshold you set.
- [Compaction overview](build-with-claude/compaction.md): Learn what compaction does, how compaction on demand and compaction at a token threshold differ, and which page covers your task.
- [Context editing](build-with-claude/context-editing.md): Automatically manage conversation context as it grows with context editing.
- [Context windows](build-with-claude/context-windows.md): Understand how the context window works, how extended thinking and tool use count toward it, and how to manage context as conversations grow.
- [Per-message effort](build-with-claude/effort-per-message.md): Use a system message to change the effort level partway through a conversation and keep the prompt cache.
- [Effort](build-with-claude/effort.md): Control how many tokens Claude uses when responding with the effort parameter, trading off between response thoroughness and token efficiency.
- [Embeddings](build-with-claude/embeddings.md): Text embeddings are numerical representations of text that let you measure semantic similarity. This guide introduces embeddings, their applications, and how to use embedding models for tasks such as…
- [Extended thinking](build-with-claude/extended-thinking.md): A deprecated setting for earlier models. Set a fixed thinking budget with budget_tokens where adaptive thinking isn't available.
- [Fallback credit](build-with-claude/fallback-credit.md): Retry a refused request on another model without paying to cache the conversation twice.
- [Fast mode](build-with-claude/fast-mode.md): Get up to 2.5x higher output tokens per second from supported Claude models.
- [Files API](build-with-claude/files.md): Upload files once, reference them by file_id in Messages requests, and download outputs created by skills or the code execution tool.
- [Stop reasons and fallback](build-with-claude/handling-stop-reasons.md): Learn what each stop_reason value means and how to handle truncation, tool use, paused turns, and refusals in your application.
- [Message threads](build-with-claude/message-threads.md): Give long-running agents a faster time to first token, especially in long conversations, by sending only the new messages on each request.
- [Build an orchestration mode](build-with-claude/mid-conversation-effort-example.md): Build a session-level mode that grants standing consent for multiagent fan-out, switched on and off with mid-conversation system messages.
- [Mid-conversation system messages and tool changes](build-with-claude/mid-conversation-system-messages.md): Change system instructions or tool availability partway through a conversation without invalidating the cached prefix that came before them.
- [Multilingual support](build-with-claude/multilingual-support.md): Claude excels at tasks across multiple languages, maintaining strong cross-lingual performance relative to English.
- [Features overview](build-with-claude/overview.md): Explore Claude's advanced features and capabilities.
- [PDF support](build-with-claude/pdf-support.md): Process PDFs with Claude: extract text, analyze charts, and understand visual content from your documents.
- [Preserved thinking](build-with-claude/preserved-thinking.md): On Claude models that run the prefix check, preserved thinking determines whether the model can use a thinking block you send back from an earlier turn.
- [Prompt caching](build-with-claude/prompt-caching.md): Cache prompt prefixes with `cache_control` to cut costs and latency, using automatic caching or explicit breakpoints with 5-minute or 1-hour TTLs.
- [Refusals and fallback](build-with-claude/refusals-and-fallback.md): What a declined request looks like, and how to get an answer from another model.
- [Resumable Messages pricing](build-with-claude/resumption-pricing.md): See how the API bills the requests of a resumed turn, and how to limit what a turn costs.
- [Refusals and fallback with Resumable Messages](build-with-claude/resumption-refusals.md): Look up how another model takes over a refused turn when the request enables Resumable Messages.
- [Resumable Messages requests and limits](build-with-claude/resumption-requests.md): Look up what a resuming request can change, the limits of a token, the server timeout, and the stops that have no token.
- [Resumable Messages responses and streams](build-with-claude/resumption-responses.md): Look up the fields of a paused response, the stop reasons of the last response, and the stream events.
- [Resumable Messages with other features](build-with-claude/resumption-special-cases.md): Look up the rules for the SDK, tools, message threads, Message Batches, and other features when a request enables Resumable Messages.
- [Resumable Messages troubleshooting](build-with-claude/resumption-troubleshooting.md): Continue a turn that has no resumption token, and fix a resuming request that fails.
- [Resumable Messages](build-with-claude/resumption.md): Continue a long response from where it stopped, with a resumption token.
- [Search results](build-with-claude/search-results.md): Get natural citations for RAG applications by providing search results with source attribution
- [Using Agent Skills with the API](build-with-claude/skills-guide.md): Learn how to use Agent Skills to extend Claude's capabilities through the API.
- [Streaming messages](build-with-claude/streaming.md): Stream Messages API responses incrementally with server-sent events, including text, tool use, and thinking deltas.
- [Structured outputs](build-with-claude/structured-outputs.md): Get responses from Claude as JSON that follows your schema.
- [Task budgets](build-with-claude/task-budgets.md): Give Claude an advisory token budget for the full agentic loop to help the model self-regulate on long agentic tasks.
- [Text watermark](build-with-claude/text-watermark.md): What Anthropic's text watermark leaves unchanged, where to find the models and platforms it covers, and which sampling parameters to omit if you rely on it.
- [Thinking troubleshooting](build-with-claude/thinking-troubleshooting.md): Fix empty or missing thinking blocks, cut-off answers, lost cache hits, and errors about thinking blocks.
- [Thinking](build-with-claude/thinking.md): Let Claude reason through a problem before it answers, and choose how much of that reasoning you see.
- [Token counting](build-with-claude/token-counting.md): Count the tokens in a message before you send it to Claude. Use token counts to manage rate limits and costs, make model routing decisions, and fit prompts to a target length.
- [Coordinates and bounding boxes](build-with-claude/vision-coordinates.md): How Claude resizes images, and how to work with the pixel coordinates it returns for bounding boxes, points, and UI elements.
- [Vision](build-with-claude/vision.md): Send images to Claude through the API and learn which limits and costs apply.
- [Using the Messages API](build-with-claude/working-with-messages.md): Request patterns for the Messages API: a basic request, multi-turn conversations, mid-conversation system messages, prefill and its alternatives, and images.

## build-with-claude/extended-thinking

- [Extended thinking migration](build-with-claude/extended-thinking/migration.md): Move requests that set budget_tokens to adaptive thinking and effort.
- [Extended thinking reference](build-with-claude/extended-thinking/reference.md): Budget rules, model support, interleaving, turn structure, and caching for extended thinking.
- [Extended thinking troubleshooting](build-with-claude/extended-thinking/troubleshooting.md): Fix errors about budget_tokens and "enabled", and thinking that's missing between tool calls.

## build-with-claude/fallback-credit

- [Fallback credit pricing](build-with-claude/fallback-credit/pricing.md): What the credit takes off a retry's bill, and where the response shows it.
- [Fallback credit redemption](build-with-claude/fallback-credit/redemption.md): When a refusal has a credit token, what a retry must match, and how each mode and platform handles it.
- [Fallback credit troubleshooting](build-with-claude/fallback-credit/troubleshooting.md): Fixes for a missing token, a credit that didn't apply, and each error that a retry can return.

## build-with-claude/google-cloud

- [Claude Models on Google Cloud (Anthropic managed)](build-with-claude/google-cloud/anthropic-managed.md): Claude Models on Google Cloud (Anthropic managed) is the Claude API, run by Anthropic and reached through your Google Cloud project.
- [Claude Models on Google Cloud (Google managed)](build-with-claude/google-cloud/google-managed.md): Set up Claude Models on Google Cloud (Google managed), which Google operates as part of Google Cloud's Agent Platform. Then, call Claude with the Anthropic SDK or cURL.
- [Claude Models on Google Cloud](build-with-claude/google-cloud/overview.md): Compare Claude Models on Google Cloud (Anthropic managed) and Claude Models on Google Cloud (Google managed), and find out which one you use.

## build-with-claude/preserved-thinking

- [Change tools or instructions without failing the prefix check](build-with-claude/preserved-thinking/change-tools-or-instructions.md): Send an instruction, tool, reminder, or summary, resume a saved conversation, or pass on other people's requests, so that Claude keeps its earlier thinking.
- [Fix a thinking block bound to a different conversation](build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation.md): Get a conversation going again after the 400 error that says a thinking block is bound to a different conversation, find what your code changed, and test that the change is gone.
- [Prefix checks on thinking blocks](build-with-claude/preserved-thinking/prefix-checks.md): What the prefix check compares, which models run it, what happens when a request fails it, and how to handle the 400 error and the case with no error.

## build-with-claude/prompt-engineering

- [Prompting best practices](build-with-claude/prompt-engineering/claude-prompting-best-practices.md): Comprehensive guide to prompt engineering techniques for Claude's latest models, covering clarity, examples, XML structuring, thinking, and agentic systems.
- [Prompt engineering overview](build-with-claude/prompt-engineering/overview.md): Learn when prompt engineering is the right solution, and find Claude prompting techniques and interactive tutorials.
- [Prompting Claude Fable 5.1](build-with-claude/prompt-engineering/prompting-claude-fable-5-1.md): Behavioral differences and prompting patterns for Claude Fable 5.1 and Claude Mythos 5.1, covering effort, progress updates, tool-call batching, conversation history, writing style, formatting, task…
- [Prompting Claude Fable 5.2](build-with-claude/prompt-engineering/prompting-claude-fable-5-2.md): Prompting patterns specific to Claude Fable 5.2 and Claude Mythos 5.2: effort, early stopping, approvals, code ownership, progress updates, subagents, caution that builds up, prompts and harnesses…
- [Prompting Claude Fable 5](build-with-claude/prompt-engineering/prompting-claude-fable-5.md): Behavioral differences and prompting patterns for Claude Fable 5 and Claude Mythos 5, covering effort, instruction following, long runs, memory, and scaffolding changes.
- [Prompting Claude Haiku 5.5](build-with-claude/prompt-engineering/prompting-claude-haiku-5-5.md): Prompting patterns specific to Claude Haiku 5.5: effort, search, JSON output with your own tools, early stopping, coding verification, mid-turn user messages, system prompt adherence in chatbots…
- [Prompting Claude Opus 4.8](build-with-claude/prompt-engineering/prompting-claude-opus-4-8.md): Behavioral differences and prompting patterns for Claude Opus 4.8, covering verbosity, effort calibration, tool use, subagents, and frontend defaults.
- [Prompting Claude Opus 5.5](build-with-claude/prompt-engineering/prompting-claude-opus-5-5.md): Behavioral differences from Claude Opus 5 and the prompting and harness patterns that address them: effort calibration, thinking behavior in API integrations and chat, progress updates, unattended…
- [Prompting Claude Opus 5.6](build-with-claude/prompt-engineering/prompting-claude-opus-5-6.md): Prompting patterns specific to Claude Opus 5.6: how to calibrate effort, steer agentic work, shape written and visual output, and handle refusals.
- [Prompting Claude Opus 5](build-with-claude/prompt-engineering/prompting-claude-opus-5.md): Behavioral differences and prompting patterns for Claude Opus 5, covering response verbosity, agentic narration, task scoping, subagent delegation, self-correction, and output artifacts when thinking…
- [Prompting Claude Sonnet 5.5](build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5.md): Prompting patterns specific to Claude Sonnet 5.5: effort, initiative and scope, running without up-front thinking, JSON output, progress updates, tool use, mid-turn messages, coding verification…
- [Prompting Claude Sonnet 5.6](build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6.md): Prompting patterns specific to Claude Sonnet 5.6: calibrate effort and thinking, guide long-running agents, and shape responses.
- [Prompting Claude Sonnet 5](build-with-claude/prompt-engineering/prompting-claude-sonnet-5.md): Behavioral differences and prompting patterns for Claude Sonnet 5, covering effort, adaptive thinking defaults, and tool use.

## build-with-claude/refusals-and-fallback

- [Client-side fallback](build-with-claude/refusals-and-fallback/client-side-fallback.md): Have the SDK retry a refused request on the models that you list.
- [Refusals and fallback examples](build-with-claude/refusals-and-fallback/examples.md): See refusal handling and fallback in use, with a sample and its result.
- [Refusals and fallback pricing](build-with-claude/refusals-and-fallback/pricing.md): Which refusals are billed, and what a retry on another model adds.
- [Refusals and fallback reference](build-with-claude/refusals-and-fallback/reference.md): Look up the fields, rules, and limits of refusals, fallback, and fallback credit.
- [Server-side fallback](build-with-claude/refusals-and-fallback/server-side-fallback.md): Have the API retry a refused request on another model and return one response.
- [Refusals and fallback troubleshooting](build-with-claude/refusals-and-fallback/troubleshooting.md): Fixes for empty responses, repeated refusals, and refusals that no fallback retried.

## build-with-claude/refusals-and-fallback/client-side-fallback

- [Client-side fallback reference](build-with-claude/refusals-and-fallback/client-side-fallback/reference.md): The middleware's names and options in each SDK, its retry rules, and how it differs by language.
- [Client-side fallback troubleshooting](build-with-claude/refusals-and-fallback/client-side-fallback/troubleshooting.md): Fixes for refusals that the middleware didn't retry and for errors on the retry.

## build-with-claude/refusals-and-fallback/examples

- [Recovering from a rejected fallback credit retry](build-with-claude/refusals-and-fallback/examples/recovering-rejected-fallback-credit.md): Step down through simpler retries when the API rejects a credit token, without running server tools twice.
- [Retrying refused batch requests](build-with-claude/refusals-and-fallback/examples/retrying-refused-batch-requests.md): Find the refused requests in a batch's results and send them to another model in a second batch.
- [Retrying a refused request on another model](build-with-claude/refusals-and-fallback/examples/retrying-refused-request-another-model.md): Detect a refusal in your own code, send the request to a second model, and keep the conversation there.
- [Streaming a response with server-side fallback](build-with-claude/refusals-and-fallback/examples/streaming-response-server-side-fallback.md): Show text as it streams, mark the point where another model takes over, and find the model that answered.

## build-with-claude/refusals-and-fallback/reference

- [Refusal categories](build-with-claude/refusals-and-fallback/reference/categories.md): What each value of the refusal category covers, which models return it, and how to handle it.
- [Fallback models](build-with-claude/refusals-and-fallback/reference/fallback-models.md): Which models can take over a refused request, and what to change in the request when they do.
- [Fallback with fast mode](build-with-claude/refusals-and-fallback/reference/fast-mode.md): Which speed a fallback attempt runs at, and what to set for each way of falling back.
- [Refusal responses](build-with-claude/refusals-and-fallback/reference/responses.md): The fields of a refusal, when it arrives, and how it shows in batches, threads, compaction, and Managed Agents.

## build-with-claude/refusals-and-fallback/server-side-fallback

- [Server-side fallback pricing](build-with-claude/refusals-and-fallback/server-side-fallback/pricing.md): How each attempt of a request is billed, and where the response reports it.
- [Server-side fallback requests](build-with-claude/refusals-and-fallback/server-side-fallback/requests.md): The rules for the fallbacks field, how each attempt's settings resolve, and how it works with other features.
- [Server-side fallback responses](build-with-claude/refusals-and-fallback/server-side-fallback/responses.md): What a response holds after a fallback, with and without streaming, and what to send back on the next turn.
- [Server-side fallback troubleshooting](build-with-claude/refusals-and-fallback/server-side-fallback/troubleshooting.md): Fixes for requests that didn't fall back, responses from an unexpected model, and errors on the fallbacks field.

## build-with-claude/structured-outputs

- [Classifying content with structured outputs](build-with-claude/structured-outputs/classify-content.md): Classify feedback by category, tags, and sentiment in JSON that matches a schema.
- [Structured outputs on Claude 5.5 and earlier](build-with-claude/structured-outputs/earlier-models.md): How responses, schema rules, complexity limits, and schema caching differ for structured outputs on Claude 5.5 and earlier models.
- [Extracting data with structured outputs](build-with-claude/structured-outputs/extract-data.md): Extract invoice fields from unstructured text into JSON that matches a schema.
- [Formatting API responses with structured outputs](build-with-claude/structured-outputs/format-api-responses.md): Generate an API-ready response body in JSON that matches a schema.
- [Using a raw JSON schema for structured outputs](build-with-claude/structured-outputs/raw-json-schema.md): Send a JSON schema from a file, an OpenAPI spec, or code that builds it at runtime.
- [Structured outputs schema rules](build-with-claude/structured-outputs/schema-rules.md): The JSON Schema features that structured outputs support, property order, complexity limits, and schema compilation.
- [Structured outputs SDK helpers](build-with-claude/structured-outputs/sdk-helpers.md): How the SDKs transform schemas for structured outputs, and the schema options in Java, PHP, and Ruby.
- [Troubleshooting structured outputs](build-with-claude/structured-outputs/troubleshooting.md): Fix responses that don't match your schema, unexpected values, and schema errors.

## build-with-claude/thinking

- [Adaptive thinking](build-with-claude/thinking/adaptive.md): Claude determines for each request whether to think and how much. Steer it with effort and with your prompt.
- [Thinking examples](build-with-claude/thinking/examples.md): See thinking in use, with a sample and its result.
- [Thinking FAQ](build-with-claude/thinking/faq.md): Short answers about what thinking shows, what it costs, and what to store and send back.
- [Interleaved thinking](build-with-claude/thinking/interleaved.md): Claude thinks between tool calls, so that each step builds on what the last result showed.
- [Thinking pricing](build-with-claude/thinking/pricing.md): How thinking tokens are billed, where the response reports them, and how to limit what thinking costs.
- [Progress updates](build-with-claude/thinking/progress-updates.md): Show the short notes that Claude writes between tool calls, and keep its reasoning hidden.
- [Thinking reference](build-with-claude/thinking/reference.md): Look up the fields, rules, and limits of thinking.
- [Thinking titles](build-with-claude/thinking/titles.md): Stream short status lines that say what Claude is working on while it thinks.
- [Turn off thinking](build-with-claude/thinking/turn-off.md): Get an answer with no up-front thinking, on the models that allow it.

## build-with-claude/thinking/examples

- [Comparing effort levels](build-with-claude/thinking/examples/comparing-effort-levels.md): Send one prompt at every effort level and compare tokens and time.
- [Reading the requests of a Messages API tool loop](build-with-claude/thinking/examples/reading-the-requests-of-a-tool-loop.md): Follow the two requests and responses behind one tool call, field by field.
- [Reminding a quiet agent to send progress updates](build-with-claude/thinking/examples/reminding-quiet-agent-send-progress.md): Count silent tool-calling steps, and send a turn-scoped system message that asks Claude for an update.
- [Streaming thinking summaries](build-with-claude/thinking/examples/streaming-thinking-summaries.md): Show a summary of Claude's thinking as it arrives, and then the answer.
- [Build an agent that thinks across tool calls](build-with-claude/thinking/examples/think-with-tools-across-turns.md): Build a small inventory agent that reasons between tool calls and keeps its reasoning from one turn to the next.

## build-with-claude/thinking/progress-updates

- [Progress updates reference](build-with-claude/thinking/progress-updates/reference.md): Which models write progress updates, where the blocks sit, how they stream, and how to handle responses that stop early.

## build-with-claude/thinking/reference

- [Thinking blocks](build-with-claude/thinking/reference/blocks.md): The thinking and redacted thinking blocks in a response, their summaries and signatures, how they stream, and how to send them back.
- [Thinking configuration](build-with-claude/thinking/reference/configuration.md): The thinking field, what each model does with each value, display defaults, and the limits that apply with thinking.
- [Thinking context and caching](build-with-claude/thinking/reference/context-and-caching.md): Which earlier thinking blocks each model keeps, how thinking counts against the context window, and what invalidates the prompt cache.
- [Thinking with tool use](build-with-claude/thinking/reference/tool-use.md): How thinking works in a tool loop, with the blocks to send back, changes during a turn, tool choice, and where thinking appears.

## build-with-claude/thinking/turn-off

- [Turn off thinking troubleshooting](build-with-claude/thinking/turn-off/troubleshooting.md): Fix errors about "disabled" and "between_tools", and output problems when thinking is off.

## cli-sdks-libraries

- [SDK middleware](cli-sdks-libraries/middleware.md): Intercept and modify the SDK's requests and responses.
- [SDKs, CLI, and libraries](cli-sdks-libraries/overview.md): Official tools for building with the Claude API: client SDKs, the ant CLI, the Terraform provider, and framework-specific libraries.

## cli-sdks-libraries/cli

- [Manage resources as code with ant apply](cli-sdks-libraries/cli/apply.md): Declare agents, environments, skills, memory stores, deployments, and vaults as files in your repository and keep the API's resources in sync with them using ant apply.
- [CLI authentication options](cli-sdks-libraries/cli/authentication.md): Authenticate the ant CLI with interactive sign-in, API keys, named profiles, and Workload Identity Federation.
- [CLI quickstart](cli-sdks-libraries/cli/quickstart.md): Install the ant command-line tool, authenticate, and send your first request to the Claude API.
- [CLI scripting and automation](cli-sdks-libraries/cli/scripting.md): Version-control API resources as files with ant apply, chain ant CLI commands in scripts, operate on resources from Claude Code, and authenticate curl calls with CLI credentials.
- [Connect to a Managed Agents session from your terminal](cli-sdks-libraries/cli/sessions-connect.md): Attach the ant CLI to a Claude Managed Agents session to follow its transcript live, send messages, allow or deny tool calls, or open the session viewer in your browser.
- [Using the CLI](cli-sdks-libraries/cli/using.md): Command structure, output formats, GJSON transforms, request bodies, and debugging for the ant CLI.

## cli-sdks-libraries/libraries

- [Apple Foundation Models](cli-sdks-libraries/libraries/apple-foundation-models.md): Use Claude on Apple platforms through the Foundation Models framework with the Claude for Foundation Models Swift package.
- [OpenAI SDK compatibility](cli-sdks-libraries/libraries/openai-sdk.md): Anthropic provides a compatibility layer that lets you use the OpenAI SDK to test the Claude API. With a few code changes, you can evaluate Anthropic model capabilities.

## cli-sdks-libraries/sdks

- [C# SDK](cli-sdks-libraries/sdks/csharp.md): Install and configure the Anthropic C# SDK for .NET applications with IChatClient integration
- [Go SDK](cli-sdks-libraries/sdks/go.md): Install and configure the Anthropic Go SDK with context-based cancellation and functional options
- [Java SDK](cli-sdks-libraries/sdks/java.md): Install and configure the Anthropic Java SDK with builder patterns and async support
- [PHP SDK](cli-sdks-libraries/sdks/php.md): Install and configure the Anthropic PHP SDK with value objects and builder patterns
- [Python SDK](cli-sdks-libraries/sdks/python.md): Install and configure the Anthropic Python SDK with sync and async client support
- [Ruby SDK](cli-sdks-libraries/sdks/ruby.md): Install and configure the Anthropic Ruby SDK with Sorbet types, streaming helpers, and connection pooling
- [Rust SDK](cli-sdks-libraries/sdks/rust.md): Install and configure the Anthropic Rust SDK with async calls, typed requests and responses, and streaming helpers
- [Terraform provider](cli-sdks-libraries/sdks/terraform.md): Install the Anthropic Terraform provider, sign in, and apply a first configuration.
- [TypeScript SDK](cli-sdks-libraries/sdks/typescript.md): Install and configure the Anthropic TypeScript SDK for Node.js, Deno, Bun, and browser environments

## cli-sdks-libraries/sdks/terraform

- [Authenticate the Terraform provider](cli-sdks-libraries/sdks/terraform/authentication.md): Give the Terraform provider a credential in a pipeline or at a terminal, and use more than one identity.
- [How the Terraform provider behaves](cli-sdks-libraries/sdks/terraform/behavior.md): Facts to look up about the Anthropic Terraform provider: where it finds credentials, what destroy does, and what state holds.
- [Operate the Terraform provider](cli-sdks-libraries/sdks/terraform/operations.md): Tasks for after the first apply: import existing resources, keep state and plans safe, and turn on logs.

## manage-claude

- [Read Claude Academy enrollments with the Admin API](manage-claude/academy-enrollments.md): List which members of your Claude Enterprise organization took which Claude Academy courses. Read what changed since your last run.
- [Verify Access Transparency events with the transparency log](manage-claude/access-transparency-log.md): Use signed checkpoints and Merkle proofs from the Compliance API to verify that no Access Transparency event was removed or altered after it was committed to the log.
- [Access Transparency](manage-claude/access-transparency.md): Receive an audit record of human access to your organization's data by Anthropic personnel through the Compliance API.
- [Admin API keys and tokens](manage-claude/admin-api-keys.md): Get the credential a program uses to manage your Claude Console or Claude Enterprise organization: an Admin API key or a token with the org:admin scope.
- [Admin API](manage-claude/admin-api.md): Manage organization members, workspaces, invites, and API keys programmatically with the Admin API, using an Admin API key, an `org:admin` OAuth token, or a personal or service account key.
- [Administering Claude](manage-claude/administering-claude.md): Find out which kind of Claude organization you have, how its parts fit together, and where to start managing it.
- [Analytics APIs](manage-claude/analytics-api.md): Understand which analytics API and API key your organization needs, then provision access to Claude Code productivity metrics or Claude Enterprise engagement and adoption data.
- [API and data retention](manage-claude/api-and-data-retention.md): Learn about how Anthropic's APIs and associated features retain data, including information about zero data retention (ZDR) and HIPAA-ready API access.
- [Developer API keys](manage-claude/api-keys.md): Compare the types of Developer API key, use a key, select a workspace, and manage expiration.
- [App Attest for iOS and macOS apps](manage-claude/app-attest.md): Let genuine installations of your iOS or macOS app call the Claude API without shipping an API key or running a proxy, using Apple's App Attest service.
- [Authentication](manage-claude/authentication.md): Choose how your code authenticates to call Claude: CLI sign-in, Workload Identity Federation, App Attest, or a Developer API key.
- [Claude Code Analytics API](manage-claude/claude-code-analytics-api.md): Programmatically access your organization's Claude Code usage analytics and productivity metrics with the Claude Code Analytics Admin API.
- [Claude Tag API](manage-claude/claude-tag-api.md): Change and audit Claude Tag's settings for Slack channels and workspaces, and control what Claude can access in them.
- [Manage a Claude Tag Bundle's plugins](manage-claude/claude-tag-bundle-plugins.md): Read, add, and remove the plugins that a Bundle loads, or stop a plugin from loading in Slack.
- [Manage a Claude Tag Bundle's repositories](manage-claude/claude-tag-bundle-repositories.md): Read and replace the GitHub repositories a Bundle lets Claude write to or only read.
- [Add and attach an encryption key with the Admin API](manage-claude/cmek-admin-api.md): Create, validate, and attach a customer-managed encryption key with three Admin API calls.
- [Limit an AWS KMS key to specific workspaces](manage-claude/cmek-aws-kms-workspaces.md): Add a key policy condition that names the workspaces allowed to use your AWS KMS key.
- [Set up CMEK with AWS KMS](manage-claude/cmek-aws-kms.md): Create an AWS KMS key, give Anthropic access to it, and put it to use in Claude Platform or Claude Enterprise.
- [Set up CMEK with Azure Key Vault](manage-claude/cmek-azure-key-vault.md): Create an Azure Key Vault key, give Anthropic access to it, and put it to use in Claude Platform or Claude Enterprise.
- [Set up CMEK on Claude Platform on AWS](manage-claude/cmek-claude-platform-on-aws.md): Create an AWS KMS key in your AWS account and attach it to a workspace on Claude Platform on AWS.
- [What CMEK covers on Claude Enterprise](manage-claude/cmek-coverage-claude-enterprise.md): Look up which Claude Enterprise data your key encrypts, what turns off or changes, and what stays under Anthropic's key.
- [What CMEK covers on Claude Platform](manage-claude/cmek-coverage-claude-platform.md): Look up which Claude Platform data your key encrypts, what turns off or changes, and what stays under Anthropic's key.
- [CMEK, data retention, and ZDR](manage-claude/cmek-data-retention.md): Why a workspace with a key retains data, what that means for ZDR, and what Anthropic can preserve outside your key.
- [Set up CMEK with Google Cloud KMS](manage-claude/cmek-google-cloud-kms.md): Create a Google Cloud KMS key, give Anthropic access to it, and put it to use in Claude Platform, Claude Enterprise, or Claude Models on Google Cloud (Anthropic managed).
- [How CMEK works](manage-claude/cmek-how-it-works.md): How your key protects stored data, what one key covers, when it takes effect, and what you can see.
- [What happens when you rotate, disable, or delete your encryption key](manage-claude/cmek-key-lifecycle.md): What each action on your key does to your data, how soon, and whether you can undo it.
- [Troubleshoot CMEK](manage-claude/cmek-troubleshooting.md): Find the cause and fix for a CMEK error message, a failed verification, or an unexpected log entry.
- [Customer-managed encryption keys](manage-claude/cmek.md): Use a key you hold in your own cloud to encrypt data that Claude stores.
- [Query the Activity Feed](manage-claude/compliance-activity-feed.md): Retrieve, filter, and paginate your organization's Compliance API Activity Feed.
- [Set up the Compliance API](manage-claude/compliance-api-access.md): Enable the Compliance API for your organization, then create a Compliance Access Key (with scoped permissions) or an Admin API key, and learn which to use.
- [Compliance API](manage-claude/compliance-api.md): Programmatic access to your organization's Claude activity, chats, files, projects, sessions in Claude apps, and users for compliance, audit, and governance.
- [Retrieve and delete chats, files, and projects](manage-claude/compliance-content-data.md): Access chat content, file attachments, and projects for claude.ai organizations through the Compliance API.
- [Handle Compliance API errors](manage-claude/compliance-errors.md): Compliance API error responses by HTTP status code, with the cause and fix for each.
- [Compliance API FAQ](manage-claude/compliance-faq.md): Answers to common questions about Compliance API access, scopes, retention, and integration.
- [Design your compliance integration](manage-claude/compliance-integration-patterns.md): Choose between polling and cursor-driven Activity Feed consumption, correlate Compliance API events with your SIEM, and plan retention.
- [List organizations, users, roles, groups, and settings](manage-claude/compliance-org-data.md): Enumerate organizations under your parent organization (their users, roles, and groups) and read each organization's effective settings through the Compliance API.
- [Retrieve session transcripts](manage-claude/compliance-sessions.md): List the sessions your users run in Claude apps and agents, such as Claude Cowork and Claude Code, and retrieve their transcripts through the Compliance API.
- [Data residency](manage-claude/data-residency.md): Manage where model inference runs and where data is stored with geographic controls.
- [Enterprise Admin API key scopes](manage-claude/enterprise-admin-api-key-scopes.md): See what Enterprise Admin API key scopes allow, who can select them, and which organizations a key reaches.
- [Configure Inference hooks](manage-claude/inference-hooks-configuration.md): Connect your AI security server, control enforcement and rollout, and, in beta, check uploaded files and their Microsoft Purview sensitivity labels (MIP labels).
- [Develop an Inference hooks integration](manage-claude/inference-hooks-endpoint.md): Build the AI security server that receives signed Inference hooks requests, verifies them, and returns allow or deny verdicts.
- [File checks (beta)](manage-claude/inference-hooks-file-checks.md): Check files that members upload on claude.ai with your AI security server before they're stored.
- [Inference hooks](manage-claude/inference-hooks.md): Send governed prompts and tool calls, and, in beta, details of some uploaded files, to your organization's AI security server for an allow or deny verdict before Claude acts on them.
- [Manage the IP allowlist with the Admin API](manage-claude/ip-allowlist-api.md): Read and replace your organization's IP allowlist from the systems that manage your networks.
- [IP allowlisting](manage-claude/ip-allowlist.md): Secure your organization by limiting access to specific IP addresses that you trust.
- [Linked cloud accounts](manage-claude/linked-cloud-accounts.md): Link an AWS account, Google Cloud project, or Azure subscription to your Anthropic organization, so that the programs you're approved for can apply where you use Claude.
- [Data handling on Claude in Microsoft Foundry](manage-claude/microsoft-foundry-data-handling.md): Data use terms, account identifiers, retention settings, legacy zero data retention, and HIPAA readiness for calls to Claude through Microsoft Foundry.
- [OpenTelemetry tracing for the Claude API](manage-claude/opentelemetry.md): Trace your Messages API requests, tool uses, and Managed Agents sessions with OpenTelemetry spans from the Anthropic SDK and the Claude API.
- [Organization webhooks](manage-claude/organization-webhooks.md): Register webhook endpoints for events about your organization's user profiles, customer-managed encryption keys, and customer-owned storage, and respond to each event.
- [Plugins API](manage-claude/plugins-api.md): Inventory and manage the plugins in your Claude Enterprise organization: upload plugins and versions, choose the version members are served, control who can use each plugin, download plugin files for…
- [Classify Claude Enterprise usage and cost with project tags](manage-claude/project-tags.md): Track spend by cost center or any other category. Tag claude.ai projects through the Admin API, and reports group your Claude Enterprise usage and cost by project tag.
- [Rate Limits API](manage-claude/rate-limits-api.md): Programmatically read your organization's API rate limits and set workspace rate limits with the Rate Limits API.
- [Spend Limits API](manage-claude/spend-limits-api.md): Set a spend limit on each Claude Enterprise member, see where each member's spend limit is inherited from, and review or act on members' requests for a higher limit.
- [Usage and Cost Analytics API](manage-claude/usage-cost-analytics-api.md): Query token usage and cost for your Claude Console or Claude Enterprise organization by model, workspace, API key, actor, and more.
- [Usage and Cost API (legacy)](manage-claude/usage-cost-api.md): The Usage and Cost API is the legacy API for usage and cost reports in Claude Console organizations. For new integrations, use the Usage and Cost Analytics API, which is in beta.
- [User management](manage-claude/user-management.md): Manage the people in your Claude Enterprise organization with the Admin API: list members and change roles, send and withdraw invites, manage groups, and read custom roles.
- [Send an end customer a link to the Verification Portal](manage-claude/user-profiles-verification-portal.md): Send an end customer a Verification Portal link so a program they're approved for, such as the Cyber Verification Program, can apply through your platform.
- [User profiles](manage-claude/user-profiles.md): User profiles let Anthropic tell your customers' traffic apart without requiring you to disclose identifying information. Then, a restriction or ban can apply to one user profile, not your whole…
- [Manage WIF with the Admin API](manage-claude/wif-admin-api.md): Create and manage Workload Identity Federation service accounts, issuers, and rules programmatically for infrastructure-as-code and CI workflows.
- [WIF reference](manage-claude/wif-reference.md): Environment variables, validation rules, profile configuration, and error reference for Workload Identity Federation.
- [Workload Identity Federation](manage-claude/workload-identity-federation.md): Authenticate workloads to the Claude API with short-lived identity tokens from your own identity provider instead of long-lived static API keys.
- [Workspaces](manage-claude/workspaces.md): Organize API keys, manage team access, and control costs with workspaces.

## manage-claude/academy-enrollments

- [Claude Academy enrollment fields and rules](manage-claude/academy-enrollments/fields-and-rules.md): What each field of an enrollment holds, which enrollments the Admin API lists, what a request can set, and how to fix errors.

## manage-claude/claude-tag-api

- [Claude Tag Activity Feed events](manage-claude/claude-tag-api/activity-feed-events.md): The events that a Claude Tag change records and how to read their fields.
- [Audit Claude Tag settings](manage-claude/claude-tag-api/audit.md): See which settings apply in each channel, where each comes from, and where Bundles are attached.
- [Claude Tag Bundle rules and limits](manage-claude/claude-tag-api/bundle-rules-and-limits.md): Rules and limits for a Bundle's attachments, instructions, repositories, and plugins, and the Bundles and organizations for which the API refuses changes.
- [Claude Tag Bundles](manage-claude/claude-tag-api/bundles.md): Find Bundles, attach them to Slack channels or workspaces, change their instructions, and detach them.
- [Claude Tag channel and workspace rules](manage-claude/claude-tag-api/channel-rules.md): Rules for Slack channels and workspaces in the Claude Tag API: setup, lookups, objects, ID changes, channel removal, Enterprise Grid, and group direct messages.
- [Claude Tag credential fields and rules](manage-claude/claude-tag-api/credential-rules.md): Endpoints, fields, and types for a Bundle's credentials, with limits and the rules for hosts, paths, updates, and read-only credentials.
- [Manage a Claude Tag Bundle's credentials](manage-claude/claude-tag-api/credentials.md): Add, read, update, and delete the credentials that Claude uses to call outside services through a Bundle.
- [Claude Tag domain fields and rules](manage-claude/claude-tag-api/domain-rules.md): Endpoints and fields for a Bundle's domain entries, with the order of precedence and the requests that entries don't cover.
- [Manage a Claude Tag Bundle's domains](manage-claude/claude-tag-api/domains.md): Allow or block Claude's requests to a host, and read, update, or delete a Bundle's domain entries.
- [Claude Tag read-only mode rules](manage-claude/claude-tag-api/read-only-mode-rules.md): The manual changes that claude.ai and Slack refuse while read-only mode is on, and the ones that they allow.
- [Claude Tag read-only mode](manage-claude/claude-tag-api/read-only-mode.md): Stop most manual changes in claude.ai and Slack so your pipeline is the main source of settings.
- [Remove a channel from Claude Tag](manage-claude/claude-tag-api/remove-a-channel.md): Delete a Slack channel's settings, sessions, and memory from Claude Tag.
- [Claude Tag API rules and limits](manage-claude/claude-tag-api/rules-and-limits.md): Rules that apply across Claude Tag API endpoints: scopes, headers, tasks that stay in claude.ai, IDs, repeated changes, pagination, rate limits, and unrecognized values.
- [Claude Tag setting values and inheritance](manage-claude/claude-tag-api/setting-values.md): Each Claude Tag setting's values, name in claude.ai, rules for changes, inheritance, and sources.
- [Change Claude Tag settings](manage-claude/claude-tag-api/settings.md): Change or clear Claude Tag settings on Slack channels and workspaces, turn Claude on only in approved channels, and sync settings from version control.
- [Claude Tag Terraform rules](manage-claude/claude-tag-api/terraform-rules.md): The Claude Tag resources and data sources in Terraform, and the rules for what an apply clears, keeps, and removes.
- [Manage Claude Tag with Terraform](manage-claude/claude-tag-api/terraform.md): Declare and import Slack channel and workspace settings, and stop managing or remove a channel.
- [Claude Tag API troubleshooting](manage-claude/claude-tag-api/troubleshooting.md): Fix a failed Claude Tag API request by its HTTP status or error code.

## manage-claude/compliance-security-posture

- [Attestation retention and encryption](manage-claude/compliance-security-posture/attestation-retention.md): Look up what Anthropic stores when someone attests on the Security posture page, for how long, and how your data-handling settings apply.
- [Check stored Security posture events against current results](manage-claude/compliance-security-posture/check-events-against-results.md): Once a day, compare the attestation activities your SIEM has stored with the endpoint's current results and decide which mismatches need a person.
- [Detect changes in Security posture](manage-claude/compliance-security-posture/detect-changes.md): Start from sample detection rules for Security posture activities in your SIEM: accepted risks, controls attested as Failed, unexpected editors, bursts of changes, and attestations that end…
- [Security posture events reference](manage-claude/compliance-security-posture/events-reference.md): Look up the Activity Feed activities that record changes on the Security posture page: their fields and values, an example of each, and what the feed does not record.
- [Map Security posture events to OCSF](manage-claude/compliance-security-posture/ocsf-mapping.md): Map each Security posture activity in the Compliance API to its Open Cybersecurity Schema Framework (OCSF) class and attributes before you store it.
- [Security posture in the Compliance API](manage-claude/compliance-security-posture/overview.md): Understand what the Compliance API exposes about the Security posture page (Security Center) in claude.ai and where to start.
- [Refused saves on the Security posture page](manage-claude/compliance-security-posture/refused-saves.md): Learn why the Security posture page refuses to save an attestation and what to do first for each message.
- [Security posture results reference](manage-claude/compliance-security-posture/results-reference.md): Look up the Compliance API endpoint that returns an organization's current Security posture results: the request, the response fields, what each status means, and the errors.
- [Roles for the Security posture page](manage-claude/compliance-security-posture/roles.md): Learn what each role lets a member do on the Security posture page and who can read, change, and delete its comments.
- [Send Security posture events to your SIEM](manage-claude/compliance-security-posture/send-events.md): Request the Security posture activities from the Compliance API Activity Feed, read one of them field by field, and keep your SIEM current with a scheduled read that catches late activities.

## manage-claude/enterprise-frontier-safeguards

- [Apply from a vendor's link](manage-claude/enterprise-frontier-safeguards/apply-from-a-link.md): Link your organization to a vendor and apply to Anthropic for zero data retention or Enterprise Frontier Safeguards on the requests that you send through its product.
- [Apply for Enterprise Frontier Safeguards](manage-claude/enterprise-frontier-safeguards/apply.md): Apply for Enterprise Frontier Safeguards and Enterprise Data Controls, or for an exemption to use Covered Models under Legacy zero data retention, in one application.
- [Use a customer-managed key](manage-claude/enterprise-frontier-safeguards/customer-managed-keys.md): Encrypt your data using a key you hold in your own key management service.
- [Customer-owned storage](manage-claude/enterprise-frontier-safeguards/customer-owned-storage.md): Keep data in a bucket in your own cloud account.
- [Use the Cyber Verification Program with Enterprise Frontier Safeguards](manage-claude/enterprise-frontier-safeguards/cyber-verification-program.md): Find where you can use the Cyber Verification Program with Enterprise Frontier Safeguards, and what it needs on your platform or with Legacy ZDR.
- [Manage customer-owned storage](manage-claude/enterprise-frontier-safeguards/external-storage-manage.md): Check your bucket's status, fix the bucket if it stops working, and change or stop using it.
- [Set up customer-owned storage](manage-claude/enterprise-frontier-safeguards/external-storage.md): Create a bucket in your own cloud account, connect it in the Claude Console, and confirm that your Sealed Safety Data arrives in it.
- [Enterprise Frontier Safeguards FAQ](manage-claude/enterprise-frontier-safeguards/faq.md): Short answers to common questions about Enterprise Frontier Safeguards, with links to the details.
- [Review Safety Cases](manage-claude/enterprise-frontier-safeguards/flagged-cases.md): How your team receives, investigates, and responds to the Safety Cases that Anthropic sends, and where to get help.
- [Human Review and Access Transparency](manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency.md): Turn off Anthropic Human Review and check your record of Anthropic's access to your data.
- [Enterprise Frontier Safeguards](manage-claude/enterprise-frontier-safeguards/overview.md): Zero Data Retention (ZDR) for eligible organizations that use Claude's most capable models, with Sealed Safety Data in your own cloud account.
- [Offer Enterprise Frontier Safeguards on Amazon Bedrock](manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock.md): Become an Enterprise Frontier Safeguards platform on Amazon Bedrock, onboard each end customer, send their requests, and review Safety Cases.
- [Offer Enterprise Frontier Safeguards on Claude Models on Google Cloud (Google managed)](manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud.md): Set up your Google Cloud project as an Enterprise Frontier Safeguards platform, onboard each end customer, and send their requests.
- [Set up a customer's own bucket and key](manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up.md): Connect a bucket and key that your customer holds, and link a workspace with Enterprise Frontier Safeguards to that customer.
- [Customer-held bucket lookup, linked workspaces, and setup files](manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files.md): Look up a customer's registered buckets, turn on Enterprise Frontier Safeguards in a workspace already linked to a customer, and review the Amazon S3 setup files.
- [Use a customer's own bucket and key](manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket.md): When a customer should hold their own bucket and key for Enterprise Frontier Safeguards, and what their team can read in that bucket.
- [Customer eligibility rules for Enterprise Frontier Safeguards](manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules.md): How written criteria and your mark work, and how to serve customers who don't get Enterprise Frontier Safeguards.
- [Get Enterprise Frontier Safeguards for your internal organization](manage-claude/enterprise-frontier-safeguards/platforms-internal-organization.md): If you serve Claude to your own customers, get Enterprise Frontier Safeguards for your own internal use of Claude.
- [Manage customers on Enterprise Frontier Safeguards](manage-claude/enterprise-frontier-safeguards/platforms-manage-customers.md): Track approvals, review Safety Cases, trace access records, and respond when a customer's key or bucket fails.
- [End Enterprise Frontier Safeguards for a customer](manage-claude/enterprise-frontier-safeguards/platforms-offboard.md): Move a customer's traffic, end Enterprise Frontier Safeguards for them, or delete their user profile.
- [Onboard a customer to Enterprise Frontier Safeguards](manage-claude/enterprise-frontier-safeguards/platforms-onboard.md): Check that a customer is eligible, create and mark their user profile, wait for approval, and send their requests.
- [Set up your organization to offer Enterprise Frontier Safeguards](manage-claude/enterprise-frontier-safeguards/platforms-set-up.md): Accept the terms, connect your bucket, and create the workspaces that carry your customers' traffic. You do this once.
- [Enterprise Frontier Safeguards status fields and events](manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events.md): Look up a customer's status values, features, and status change events when you offer Enterprise Frontier Safeguards.
- [Troubleshoot Enterprise Frontier Safeguards for your customers](manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting.md): Fix refused changes, missing controls, unapproved user profiles, and errors with a customer's bucket or key.
- [Use one user profile for your whole application](manage-claude/enterprise-frontier-safeguards/platforms-whole-application.md): Get one user profile approved for your whole application, when your path needs no eligibility check, and send its ID on every request.
- [Workspace and platform rules for offering Enterprise Frontier Safeguards](manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules.md): Look up credentials, workspace choice, Access Transparency, existing workspaces, and other platforms when you offer Enterprise Frontier Safeguards.
- [Offer Enterprise Frontier Safeguards to your customers](manage-claude/enterprise-frontier-safeguards/platforms.md): If you serve Claude to your own customers, choose how to set up Enterprise Frontier Safeguards for them.
- [Safety Case files](manage-claude/enterprise-frontier-safeguards/safety-case-files.md): The files that Anthropic writes to your Case bucket and the response file that your team writes back.
- [Safety Cases API troubleshooting](manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting.md): Fix Safety Cases API requests that fail, and investigate flagged messages that you can't read.
- [Safety Cases API](manage-claude/enterprise-frontier-safeguards/safety-cases-api.md): List, read, and respond to Safety Cases over HTTP with the Compliance API.
- [Enterprise Frontier Safeguards on Amazon Bedrock](manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock.md): Find AWS's setup guide for Enterprise Frontier Safeguards on Amazon Bedrock.
- [Set up Enterprise Frontier Safeguards on Claude Platform on AWS](manage-claude/enterprise-frontier-safeguards/setup-claude-platform-on-aws.md): Turn on Enterprise Frontier Safeguards for a Claude Platform on AWS workspace and choose its storage and key.
- [Set up Enterprise Frontier Safeguards on Claude Platform](manage-claude/enterprise-frontier-safeguards/setup-console.md): Turn on Enterprise Frontier Safeguards for a Claude Platform workspace and choose its storage and key.
- [Enterprise Frontier Safeguards on Google Cloud's Agent Platform](manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform.md): Get access to Enterprise Frontier Safeguards on Google Cloud's Agent Platform, and find the API that sets a project's keys and buckets.
- [Set up Enterprise Frontier Safeguards on Claude Models on Google Cloud (Anthropic managed)](manage-claude/enterprise-frontier-safeguards/setup-google-cloud-anthropic-managed.md): Turn on Enterprise Frontier Safeguards for a workspace on Claude Models on Google Cloud (Anthropic managed), and choose its storage and key.

## manage-claude/linked-cloud-accounts

- [Link a cloud account](manage-claude/linked-cloud-accounts/setup.md): Identify an AWS account, Google Cloud project, or Azure subscription in the Verification Portal, grant verification access in your cloud, and verify.
- [Linked cloud accounts troubleshooting](manage-claude/linked-cloud-accounts/troubleshooting.md): Fix an AWS account, Google Cloud project, or Azure subscription that won't verify or link in the Verification Portal.

## manage-claude/oauth-apps

- [Claude buttons](manage-claude/oauth-apps/buttons.md): Add a Claude button for sign-in or Linked billing to your application.
- [OAuth endpoints and parameters](manage-claude/oauth-apps/endpoints-and-parameters.md): The endpoints, parameters, scopes, OAuth tokens, lifetimes, and errors of Claude Platform OAuth, in the order a request uses them.
- [Linked billing](manage-claude/oauth-apps/linked-billing.md): Learn who pays, which customers are eligible, and whose terms apply so that you can decide whether Linked billing fits your business.
- [Claude Platform OAuth](manage-claude/oauth-apps/overview.md): Let your users sign in or pay for usage with their Claude account.
- [Sign-in scopes, tokens, and claims](manage-claude/oauth-apps/sign-in-claude-scopes-tokens-claims.md): Look up the scopes, tokens, claims, and errors for signing in with Claude.
- [Test and turn on sign-up from your connector](manage-claude/oauth-apps/sign-in-from-your-connector-test.md): Test sign-up from your connector, turn it on for your users, and fix common problems.
- [Let people sign up from your connector](manage-claude/oauth-apps/sign-in-from-your-connector.md): Let new users sign up for your application while they add your connector in Claude.
- [Sign-in connections](manage-claude/oauth-apps/sign-in-with-claude-connections.md): Find a user's link to your app, unlink them, and handle a link that ends.
- [How to sign users in](manage-claude/oauth-apps/sign-in-with-claude-flow.md): Add the code that signs users in to your application with Claude.
- [Verify ID token signatures](manage-claude/oauth-apps/sign-in-with-claude-id-token-signatures.md): Check that an ID token came from Anthropic, and fix algorithm errors.
- [Set up and publish your sign-in app](manage-claude/oauth-apps/sign-in-with-claude-setup.md): Create your OAuth app, test it, and open it to your users.
- [Let people sign in with Claude](manage-claude/oauth-apps/sign-in-with-claude.md): Let your users sign up for or sign in to your application with Claude, from your connector or your homepage.

## manage-claude/oauth-apps/linked-billing

- [Use a separate credential for each customer](manage-claude/oauth-apps/linked-billing/credential-for-each-customer.md): Call Claude with each customer's own OAuth access token, so that code you don't fully control can bill only that customer.
- [Linked billing errors](manage-claude/oauth-apps/linked-billing/errors.md): Find what to do about each error that linking or billing a customer can return, with its causes in the order to check them.
- [Link and bill a customer](manage-claude/oauth-apps/linked-billing/link-and-bill-a-customer.md): Send a customer to approve your OAuth app, save the connection, and bill Claude API requests to their Claude organization.
- [Manage linked customers](manage-claude/oauth-apps/linked-billing/manage-customers.md): Check and manage linked customers: see their usage, unlink them or link them again, and move them to another organization or off their API key.
- [Set up your app for Linked billing](manage-claude/oauth-apps/linked-billing/set-up-your-app.md): Register your product as an OAuth app in the Claude Console and give your back end an identity that can bill your customers with Linked billing.
- [Test and publish your app](manage-claude/oauth-apps/linked-billing/test-and-publish.md): Add test users, publish your Linked billing app so that any eligible customer can link it, and change the app once customers depend on it.
- [What your customers see](manage-claude/oauth-apps/linked-billing/what-your-customers-see.md): Explain Linked billing to your customers: the approval page, their spend cap for your app, how a connection ends, and the emails they get.

## manage-claude/opentelemetry

- [Set up OpenTelemetry with the Claude API](manage-claude/opentelemetry/api.md): Add a destination to send OpenTelemetry traces of your Messages API requests and Managed Agents sessions to your observability platform.
- [Set up OpenTelemetry with the Anthropic SDK](manage-claude/opentelemetry/sdk.md): Trace the Anthropic SDK's requests and tool uses, and send the spans to your observability platform.

## manage-claude/plugins-api

- [Troubleshoot the Plugins API](manage-claude/plugins-api/troubleshooting.md): What to do when a content scan blocks a plugin version, when a scan ends errored, or when an upload through the Plugins API fails and you need to know whether it was stored.

## manage-claude/project-tags

- [Project IDs for project tags](manage-claude/project-tags/project-ids.md): Where to get claude.ai project IDs for the project tag endpoints, and how protected, upgraded, and archived projects behave.
- [Project tag rules and limits](manage-claude/project-tags/rules-and-limits.md): The endpoints, limits, and rules of the Admin API for project tags, including archiving and report timing.
- [Project tags troubleshooting](manage-claude/project-tags/troubleshooting.md): Fix errors from the Admin API for project tags, and find out why a report shows usage under an unexpected value.

## manage-claude/usage-cost-analytics-api

- [Report usage and cost by project and project tag](manage-claude/usage-cost-analytics-api/projects-and-project-tags.md): Track spend by project or cost code. Break down Claude Enterprise usage and cost by claude.ai project or by project tag.

## manage-claude/usage-cost-analytics-api/projects-and-project-tags

- [Include chat and session tags in a report](manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags.md): Report Claude Enterprise usage and cost by tag, such as a cost code, across projects, chats, and sessions.
- [Rules and limits for reports by project and project tag](manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits.md): The parameters, limits, and rules for grouping and filtering usage and cost by project and project tag, including parent organizations and upgraded projects.
- [Troubleshoot reports by project and project tag](manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting.md): Fix errors from requests that group or filter by project or project tag, and find out why rows are null, changed, or don't add up.

## manage-claude/user-profiles

- [Create user profiles and attribute requests](manage-claude/user-profiles/attribute-requests.md): Create a user profile for each end customer and send its ID on every request for them. A safety restriction or ban can then apply to that one user profile.
- [Check which end customers are eligible](manage-claude/user-profiles/check-eligibility.md): Find out which end customers meet Anthropic's eligibility criteria for zero data retention, from criteria in writing or the eligibility list.
- [Let end customers apply for zero data retention](manage-claude/user-profiles/end-customer-applications.md): Send end customers a link to apply to Anthropic for zero data retention (ZDR) and move their traffic after Anthropic approves them.
- [How user profiles work](manage-claude/user-profiles/how-user-profiles-work.md): User profiles let Anthropic tell your customers' traffic apart from yours and from each other, with no identifying information required. Learn when you need them.
- [Manage user profiles](manage-claude/user-profiles/manage-profiles.md): Check whether Anthropic has restricted or banned a user profile, update a user profile when an end customer's details change, and delete a user profile.
- [Offer zero data retention to your end customers](manage-claude/user-profiles/offer-zero-data-retention.md): Accept the terms, check which end customers are eligible, and split traffic into workspaces so you can offer them zero data retention (ZDR).
- [Use user profiles on a cloud platform](manage-claude/user-profiles/platforms.md): Where to create user profiles, what to link first, and how to send a user profile ID on each cloud platform that offers Claude.
- [Promptable and non-promptable offerings](manage-claude/user-profiles/promptable-offerings.md): Classify an offering as promptable or non-promptable before you serve end customers with Enterprise Frontier Safeguards or zero data retention.

## manage-claude/user-profiles/promptable-offerings

- [Examples of promptable and non-promptable offerings](manage-claude/user-profiles/promptable-offerings/examples.md): Typical promptable and non-promptable offerings and similar products that get different classifications.
- [Guardrails that make an offering non-promptable](manage-claude/user-profiles/promptable-offerings/guardrails.md): Guardrails that limit instructions or output and keep those limits working, so that an offering stays non-promptable.
- [Requirements for promptable and non-promptable offerings](manage-claude/user-profiles/promptable-offerings/requirements.md): Which end customers each kind of offering can serve, how many user profiles each kind needs, and the organization rule that applies to both.

## manage-claude/wif-providers

- [Use WIF with AWS](manage-claude/wif-providers/aws.md): Authenticate AWS workloads on Lambda, EC2, ECS, or EKS to the Claude API with Workload Identity Federation and STS-issued identity tokens.
- [Use WIF with Microsoft Entra ID](manage-claude/wif-providers/azure.md): Federate Azure managed identities and Entra Workload Identity with the Claude API so your Azure workloads can call Claude without static API keys.
- [Use WIF with Google Cloud](manage-claude/wif-providers/gcp.md): Federate Google Cloud workloads (Cloud Run, Cloud Functions, App Engine, GCE, GKE) to the Claude API using Google-signed identity tokens instead of static API keys.
- [Use WIF with GitHub Actions](manage-claude/wif-providers/github-actions.md): Authenticate GitHub Actions workflows to the Claude API with short-lived identity tokens instead of long-lived API keys.
- [Use WIF with Kubernetes](manage-claude/wif-providers/kubernetes.md): Authenticate to the Claude API from self-managed Kubernetes clusters using projected service account tokens.
- [Use WIF with Okta](manage-claude/wif-providers/okta.md): Federate Okta service application identities to the Claude API with Workload Identity Federation.
- [Use WIF with SPIFFE](manage-claude/wif-providers/spiffe.md): Authenticate SPIFFE workloads to the Claude API using JWT-SVIDs from SPIRE or any other SPIFFE-conformant issuer.

## managed-agents

- [Accept workload authorization grants](managed-agents/accept-workload-auth-grants.md): Set up an OAuth authorization server and an MCP server to give Claude Managed Agents access through workload authorization grants.
- [Define your agent](managed-agents/agent-setup.md): Create a reusable, versioned agent configuration.
- [Claude Managed Agents for Amazon Bedrock](managed-agents/amazon-bedrock.md): Set up the SDK to call Claude Managed Agents on Amazon Bedrock, and see what differs from the other guides.
- [Errors in sessions with async tools](managed-agents/async-tools-errors.md): Find the fix and the cause of errors that you can get in a session with async tools.
- [Async tools with other session features](managed-agents/async-tools-features.md): Check whether a Claude Managed Agents feature works with async tools, and which rules apply when it does.
- [Manage a session with async tools](managed-agents/async-tools-manage.md): Send a message, get a report, end work early, or reconnect while a session's tool calls run.
- [Script and thread rules for async tools](managed-agents/async-tools-rules.md): Look up how scripts, shell commands, thread status, closed calls, and stops work in a session with async tools.
- [Run a session with async tools](managed-agents/async-tools-run.md): Turn on async tools when you create a session, and answer each tool call when its event arrives.
- [Use async tools safely](managed-agents/async-tools-safety.md): Keep a risky step from running before its approval in a session with async tools.
- [Build a client for async tools](managed-agents/async-tools-tutorial.md): Write a complete program that runs a slow custom tool in the background and messages the agent while the tool runs.
- [Async tools in Claude Managed Agents](managed-agents/async-tools.md): Let the agent keep working and respond to your messages while its tool calls run.
- [Session budgets](managed-agents/budgets.md): Cap a session's spend with a hard dollar budget enforced at public list rates.
- [Choosing an agent environment](managed-agents/choosing-an-environment.md): Decide whether Claude Managed Agents tools and code run in an Anthropic-managed cloud environment or a self-hosted sandbox, and see what changes if you switch.
- [Cloud sandbox reference](managed-agents/cloud-sandboxes-reference.md): Pre-installed packages, databases, and utilities available in cloud sandboxes.
- [Define outcomes](managed-agents/define-outcomes.md): Tell the agent what 'done' looks like, and let it iterate until it gets there.
- [Dreams](managed-agents/dreams.md): Let Claude review past sessions to curate an agent's memory and surface new insights.
- [Cloud environment setup](managed-agents/environments.md): Customize cloud sandboxes for your sessions.
- [Preview responses with event deltas](managed-agents/event-deltas.md): Render the agent's response text as a live preview while the model is still generating it.
- [Session event stream](managed-agents/events-and-streaming.md): Send events, stream responses, and interrupt or redirect your session while it runs.
- [Adding files](managed-agents/files.md): Upload files and mount them in your sandbox for reading and processing.
- [Accessing GitHub](managed-agents/github.md): Connect your agent to GitHub repositories for cloning, reading, and creating pull requests.
- [Claude API restrictions in limited sandboxes](managed-agents/limited-sandbox-api-calls.md): Check whether the Claude API rejects calls from your limited cloud sandboxes, how the errors look, and what to do about them.
- [MCP connector](managed-agents/mcp-connector.md): Connect MCP servers to your agents for access to external tools and data sources.
- [Using agent memory](managed-agents/memory.md): Give your agents persistent memory that survives across sessions using memory stores.
- [Migration](managed-agents/migration.md): Move an existing agent built on the Messages API or the Claude Agent SDK to Claude Managed Agents.
- [Multiagent orchestration](managed-agents/multiagent-orchestration.md): Coordinate multiple agents within a single session.
- [Build in Console](managed-agents/onboarding.md): Create, test, and iterate on agents visually in the Claude Console, then run them from your code with the API.
- [Claude Managed Agents overview](managed-agents/overview.md): Pre-built, configurable agent harness that runs in managed infrastructure. Best for long-running tasks and asynchronous work.
- [Permission policies](managed-agents/permission-policies.md): Control which agent, MCP, and custom tool calls can run.
- [Get started with Claude Managed Agents](managed-agents/quickstart.md): Create your first autonomous agent.
- [Reference](managed-agents/reference.md): Event types, self-hosted worker CLI flags, supported MCP server types, rate limits, and branding guidelines for Claude Managed Agents.
- [Scheduled deployments](managed-agents/scheduled-deployments.md): Create and manage deployments with the Claude API: run an agent on a recurring cron schedule and inspect its run history.
- [Review and monitor agent sessions](managed-agents/secure-deployment-monitoring.md): Optionally review each session's events with an offline job. Watch webhooks for sessions that need attention, and see what Managed Agents keeps and for how long.
- [Security risks and sandbox boundaries](managed-agents/secure-deployment-risks.md): Why an agent's settings matter for security, and what the Managed Agents sandbox can and cannot do.
- [Secure your Managed Agents deployment](managed-agents/secure-deployment.md): The settings that limit what your agents can reach and do, and that protect your Claude API credentials, most important first.
- [Data and access in self-hosted Claude Managed Agents](managed-agents/self-hosted-data-and-access.md): What self-hosted Claude Managed Agents sends outside your network, where its log, traces, and metrics go, how long data is kept, who can reach the server, and how to keep tenants apart.
- [Custom tools in self-hosted sandboxes](managed-agents/self-hosted-sandboxes-custom-tools.md): Serve custom tools from a self-hosted sandbox worker, and wrap an MCP server inside your network as custom tools without running a tunnel.
- [Memory stores in self-hosted sandboxes](managed-agents/self-hosted-sandboxes-memory.md): Attach memory stores to Claude Managed Agents sessions that run in self-hosted sandboxes: prepare the host, configure sync, and handle read-only stores and conflicts.
- [Monitor and troubleshoot self-hosted workers](managed-agents/self-hosted-sandboxes-operations.md): Read queue depth, stop sessions and workers without losing work, and fix common self-hosted sandbox failures.
- [Run one sandbox per session](managed-agents/self-hosted-sandboxes-per-session.md): Give each session its own self-hosted sandbox with the Helm chart on Kubernetes, a spawn script, or the SDK poller.
- [Self-hosted worker reference](managed-agents/self-hosted-sandboxes-reference.md): Reference for self-hosted sandbox workers: ant CLI flags, environment variables, host requirements, filesystem paths, and SDK helper options.
- [Security model](managed-agents/self-hosted-sandboxes-security.md): Shared responsibility model for self-hosted sandbox environments.
- [Deploy self-hosted workers](managed-agents/self-hosted-sandboxes-workers.md): Choose how self-hosted sandbox workers claim work and where sessions run, then run an always-on worker or trigger workers from webhooks.
- [Self-hosted sandboxes](managed-agents/self-hosted-sandboxes.md): Run Claude Managed Agents sessions in self-hosted sandboxes, keeping tool execution, files, and network egress in your own infrastructure.
- [Self-hosted Claude Managed Agents](managed-agents/self-hosted.md): Host the Claude Managed Agents service and its sandboxes on your own infrastructure. Learn who hosts each part, when to choose this option, and where to start.
- [Inspect sessions and track usage](managed-agents/session-observability.md): Inspect a session in the Claude Console, read its token usage and list cost, and debug unexpected agent behavior.
- [Session operations](managed-agents/session-operations.md): Retrieve, list, update, archive, and delete Claude Managed Agents sessions.
- [Session threads](managed-agents/session-threads.md): List, interrupt, and archive the threads of a multiagent session, read their events, and handle tool permissions across them.
- [Start a session](managed-agents/sessions.md): Create a session to run your agent and start running tasks.
- [Skills](managed-agents/skills.md): Attach pre-built or custom skills to an agent in Claude Managed Agents to give it reusable, filesystem-based expertise for domain-specific workflows.
- [Restrict web search and web fetch domains](managed-agents/tools-web-restrictions.md): Control which sites an agent's web search and web fetch tools can reach, cap fetched content, and localize search results.
- [Tools](managed-agents/tools.md): Configure tools available to your agent.
- [Authenticate with vaults](managed-agents/vaults.md): Register per-user credentials when creating sessions.
- [Subscribe to webhooks](managed-agents/webhooks.md): Get notified when major events occur without polling.
- [Workflow runs](managed-agents/workflow-runs.md): Follow an agent's workflow runs: their states and events, when the work is done, requests while a run is open, budgets, and limits.
- [Workload authorization grants](managed-agents/workload-auth-grants.md): Let an agent call an OAuth-protected MCP server as itself, with no secret for you to store.

## managed-agents/limited-sandbox-api-calls

- [Move Claude API calls out of limited sandboxes](managed-agents/limited-sandbox-api-calls/migration.md): Find the keys and Claude API calls in your limited cloud sandboxes, move the calls out, and remove other organizations' keys.
- [Claude API calls that fail from limited sandboxes](managed-agents/limited-sandbox-api-calls/rejected-calls.md): The Claude API calls that fail from limited cloud sandboxes, their errors, when the errors apply, and related calls that are not affected.
- [Troubleshoot Claude API calls from limited sandboxes](managed-agents/limited-sandbox-api-calls/troubleshooting.md): Match an error from a Claude API call in a limited cloud sandbox to its cause and fix.

## managed-agents/self-hosted

- [Set up Keycloak for workload authorization grants](managed-agents/self-hosted/accept-workload-auth-grants-keycloak.md): Set up a Keycloak realm as the authorization server for the grants that a self-hosted Claude Managed Agents deployment signs.
- [Accept workload authorization grants](managed-agents/self-hosted/accept-workload-auth-grants.md): Set up an OAuth authorization server and an MCP server for the grants that a self-hosted Claude Managed Agents deployment signs.
- [Agent identity and credentials](managed-agents/self-hosted/agent-identity.md): Have your self-hosted Claude Managed Agents server sign a short-lived token that names each agent, keep vault credentials in your secret manager, and keep secrets out of sandboxes with the egress…
- [Call the API on a self-hosted server](managed-agents/self-hosted/call-the-api.md): Point the official SDK, cURL, or the ant CLI at your self-hosted Claude Managed Agents server, start a session, and read the agent's reply. Then connect workers of your own, if you need them.
- [Configuration reference](managed-agents/self-hosted/configuration-reference.md): See where the settings of a self-hosted Claude Managed Agents server go, and look up each setting's key, environment variable, default, and purpose.
- [Single sign-on](managed-agents/self-hosted/configure.md): Let people and services call your self-hosted Claude Managed Agents server with tokens from your identity provider.
- [Use the console on your server](managed-agents/self-hosted/console.md): Set up sign-in for the console on your self-hosted Claude Managed Agents server, then create agents and run sessions in a browser.
- [Differences from the hosted service](managed-agents/self-hosted/differences.md): See which features only self-hosted Claude Managed Agents has, which hosted features it doesn't have, which behave differently, and which need a server setting first.
- [Dynamic workflows for self-hosted Claude Managed Agents](managed-agents/self-hosted/dynamic-workflows.md): See where workflow scripts run on your server, limit what a run spends, end a run, or turn dynamic workflows off.
- [Email](managed-agents/self-hosted/email.md): Connect your self-hosted Claude Managed Agents server to an SMTP server so that it can send risk detection alerts and tell you when it pauses an agent.
- [Files API for self-hosted Claude Managed Agents](managed-agents/self-hosted/files.md): Give your server a file store so that clients can give files to an agent and download the files that it writes.
- [Git repositories for self-hosted Claude Managed Agents](managed-agents/self-hosted/git-repositories.md): Choose which Git hosts your agents can clone from and which branches they can push to.
- [Inference provider](managed-agents/self-hosted/inference-provider.md): Send model calls from your self-hosted Claude Managed Agents server to Amazon Bedrock, Claude Models on Google Cloud (Google managed), Microsoft Foundry, or a model gateway that you run, instead of…
- [Keep a pause through a database restore](managed-agents/self-hosted/keep-a-pause-through-a-database-restore.md): Learn how to keep agents paused when you restore the database of a self-hosted Claude Managed Agents server.
- [Deploy on Kubernetes](managed-agents/self-hosted/kubernetes.md): Install the self-hosted Claude Managed Agents server and its sandboxes on a Kubernetes cluster with the two Helm charts in the release archive, then run a first session in a sandbox pod.
- [MCP servers for self-hosted Claude Managed Agents](managed-agents/self-hosted/mcp-servers.md): Choose which MCP servers your agents can connect to, including MCP servers on your private network.
- [Pause an agent on your server](managed-agents/self-hosted/pause-an-agent.md): Learn how to pause and unpause an agent on a self-hosted Claude Managed Agents server, and what a pause doesn't stop.
- [Get started with self-hosted Claude Managed Agents](managed-agents/self-hosted/quickstart.md): Start self-hosted Claude Managed Agents on one machine with Docker Compose and run a first session in a sandbox container.
- [Restore a database backup](managed-agents/self-hosted/restore-a-backup.md): Replace the database of a self-hosted Claude Managed Agents deployment with a backup and start the release that the backup came from.
- [Risk detection](managed-agents/self-hosted/risk-detection.md): Turn on risk detection to have Claude review your agents' sessions every day, alert you to high-risk behavior, and pause risky agents automatically.
- [Roll back an upgrade](managed-agents/self-hosted/roll-back.md): Return a self-hosted Claude Managed Agents deployment to the release that it ran before an upgrade, with or without restoring the database backup.
- [Sandbox files and time limit in self-hosted Claude Managed Agents](managed-agents/self-hosted/sandbox-files.md): Move files in and out of a session, see how long they last, and prepare for the 1-hour limit on a sandbox.
- [Scheduled deployments for self-hosted Claude Managed Agents](managed-agents/self-hosted/scheduled-deployments.md): Check that scheduled runs start on your server, see whose access they use, and stop the runs of someone who leaves.
- [Stop a sandbox on your server](managed-agents/self-hosted/stop-a-sandbox.md): Learn how to stop a sandbox by hand on a self-hosted Claude Managed Agents server when a pause doesn't stop it.
- [Self-hosted Claude Managed Agents troubleshooting](managed-agents/self-hosted/troubleshooting.md): Fix failed upgrades and rollbacks, stalled sessions, and missing tools in self-hosted Claude Managed Agents.
- [Upgrade self-hosted Claude Managed Agents](managed-agents/self-hosted/upgrade.md): Upgrade a self-hosted Claude Managed Agents deployment on Kubernetes or on Docker Compose to the current release from any earlier one.
- [Web tools for self-hosted Claude Managed Agents](managed-agents/self-hosted/web-tools.md): Turn on web search and web fetch for your agents and limit which sites they can read.
- [Workload authorization grants](managed-agents/self-hosted/workload-auth-grants.md): Have your self-hosted Claude Managed Agents server get an OAuth access token for each agent, so that agents can call MCP servers that an authorization server protects.

## managed-agents/self-hosted/inference-provider

- [Feature support by inference provider](managed-agents/self-hosted/inference-provider/feature-support.md): Check which inference providers support web tools, inference regions, model fallback, and fast mode in self-hosted Claude Managed Agents.

## managed-agents/self-hosted/kubernetes

- [Run sandboxes under runc](managed-agents/self-hosted/kubernetes/runc.md): Set up sandboxes as ordinary containers on Kubernetes nodes that can't run gVisor or Kata.

## managed-agents/self-hosted/risk-detection

- [Investigate a flagged agent](managed-agents/self-hosted/risk-detection/investigate-a-flagged-agent.md): Read a risk detection finding, check its evidence, pause the agent, and apply the recommended fix.
- [Risk detection pricing](managed-agents/self-hosted/risk-detection/pricing.md): See how risk detection is billed, which sessions a check reviews, and how to control spend.
- [Risk detection settings, results, and limits](managed-agents/self-hosted/risk-detection/settings-and-limits.md): Look up risk detection settings, access by role, risk levels, emails, limits, availability, and data handling.
- [Turn on risk detection for your agents](managed-agents/self-hosted/risk-detection/setup.md): Choose the agents that risk detection reviews, run your first check, see the results, and turn on automatic pause.
- [Risk detection troubleshooting](managed-agents/self-hosted/risk-detection/troubleshooting.md): Fix risk detection checks that don't run or finish, and emails that don't arrive.

## managed-agents/self-hosted/upgrade

- [Special cases for self-hosted upgrades](managed-agents/self-hosted/upgrade/special-cases.md): Look up the extra upgrade work for particular Kubernetes, Docker Compose, database, sign-in, and network setups of self-hosted Claude Managed Agents.

## models

- [Models overview](models/overview.md): Claude is a family of state-of-the-art large language models developed by Anthropic. This guide introduces the available models and compares their performance.

## models/fable-5

- [Claude Fable 5](models/fable-5/overview.md): Claude Fable 5 reference: lifecycle status, model IDs on every platform, context window, output limits, pricing, and migration resources. Claude Fable 5 is a legacy model, and Claude Fable 5.2 is the…

## models/fable-5-1

- [Claude Fable 5.1](models/fable-5-1/overview.md): Claude Fable 5.1 reference: lifecycle status, model IDs on every platform, context window, output limits, pricing, and migration resources. Claude Fable 5.1 is a legacy model, and Claude Fable 5.2 is…

## models/fable-5-2

- [Claude Fable 5.2 and Claude Mythos 5.2 migration guide](models/fable-5-2/migration-guide.md): Switch to Claude Fable 5.2 and Claude Mythos 5.2 from Claude Fable 5.1, Claude Mythos 5.1, or another Claude Fable, Claude Mythos, or Claude Opus model with this migration guide. The guidance to…
- [Claude Fable 5.2](models/fable-5-2/overview.md): An overview of Claude Fable 5.2: what it's for, model IDs on every platform, context window, output limits, pricing, availability, and resources for building with it.
- [What's new in Claude Fable 5.2](models/fable-5-2/whats-new-fable-5-2.md): Breaking changes, feature support, pricing, and availability for Claude Fable 5.2 and Claude Mythos 5.2, compared with Claude Fable 5.1 and Claude Mythos 5.1.

## models/haiku-4-5

- [Claude Haiku 4.5](models/haiku-4-5/overview.md): Claude Haiku 4.5 reference: lifecycle status, model IDs on every platform, context window, output limits, pricing, and migration resources. Claude Haiku 4.5 is a legacy model; Claude Haiku 5.5 is the…

## models/haiku-5-5

- [Claude Haiku 5.5 migration guide](models/haiku-5-5/migration-guide.md): Switch to Claude Haiku 5.5 from earlier Haiku models with this migration guide. The guidance to enable Claude Haiku 5.5 includes the new model ID, settings that return errors, thinking changes, and a…
- [Claude Haiku 5.5](models/haiku-5-5/overview.md): An overview of Claude Haiku 5.5: what it's for, model IDs on every platform, context window, output limits, pricing, availability, and the guides and resources for building with it.
- [What's new in Claude Haiku 5.5](models/haiku-5-5/whats-new-haiku-5-5.md): Overview of new capabilities, breaking changes, and behavior changes in Claude Haiku 5.5, with a link to each feature's guide and to the migration guide for code changes.

## models/mythos-5

- [Claude Mythos 5](models/mythos-5/overview.md): Claude Mythos 5 reference: the same model as Claude Fable 5, offered for defensive cybersecurity work to organizations verified through Anthropic's verification programs. Model IDs, specifications…

## models/mythos-5-1

- [Claude Mythos 5.1](models/mythos-5-1/overview.md): Claude Mythos 5.1 reference: the same model as Claude Fable 5.1, available only to organizations verified through Anthropic's verification programs. Model IDs, specifications, pricing, and migration…

## models/mythos-5-2

- [Claude Mythos 5.2](models/mythos-5-2/overview.md): Claude Mythos 5.2 is the same model as Claude Fable 5.2, available only to organizations verified through Anthropic's verification programs. Model IDs, specifications, pricing, and how to request…

## models/opus-4-5

- [Claude Opus 4.5](models/opus-4-5/overview.md): Claude Opus 4.5 reference: lifecycle status, model IDs on every platform, context window, output limits, pricing, and migration resources. Claude Opus 4.5 is a deprecated model on the Claude API…

## models/opus-4-6

- [Claude Opus 4.6](models/opus-4-6/overview.md): Claude Opus 4.6 reference: lifecycle status, model IDs on every platform, context window, output limits, pricing, and migration resources. Claude Opus 4.6 is a legacy model; Claude Opus 5.6 is the…

## models/opus-4-7

- [Claude Opus 4.7](models/opus-4-7/overview.md): Claude Opus 4.7 reference: lifecycle status, model IDs on every platform, context window, output limits, pricing, and migration resources. Claude Opus 4.7 is a legacy model; Claude Opus 5.6 is the…

## models/opus-4-8

- [Claude Opus 4.8](models/opus-4-8/overview.md): Claude Opus 4.8 reference: lifecycle status, model IDs on every platform, context window, output limits, pricing, and migration resources. Claude Opus 4.8 is a legacy model; Claude Opus 5.6 is the…

## models/opus-5

- [Claude Opus 5](models/opus-5/overview.md): Claude Opus 5 reference: lifecycle status, model IDs on every platform, context window, output limits, pricing, and migration resources. Claude Opus 5 is a legacy model; Claude Opus 5.6 is the…

## models/opus-5-5

- [Claude Opus 5.5](models/opus-5-5/overview.md): Claude Opus 5.5 reference: lifecycle status, model IDs on every platform, context window, output limits, pricing, and migration resources. Claude Opus 5.5 is a legacy model; Claude Opus 5.6 is the…

## models/opus-5-6

- [Claude Opus 5.6 migration guide](models/opus-5-6/migration-guide.md): Switch to Claude Opus 5.6 from Claude Opus 5.5, earlier Opus models, or Claude Sonnet 5 or later with this migration guide. The guidance to enable Claude Opus 5.6 includes the new model ID, thinking…
- [Claude Opus 5.6](models/opus-5-6/overview.md): Claude Opus 5.6 at a glance: what it's for, model IDs on every platform, context window, output limits, pricing, availability, and the guides and resources for building with it.
- [What's new in Claude Opus 5.6](models/opus-5-6/whats-new-opus-5-6.md): What changes from Claude Opus 5.5 to Claude Opus 5.6: breaking changes, behavior differences, new capabilities, feature support, and refusals.

## models/sonnet-4-6

- [Claude Sonnet 4.6](models/sonnet-4-6/overview.md): Claude Sonnet 4.6 reference: lifecycle status, model IDs on every platform, context window, output limits, pricing, and migration resources. Claude Sonnet 4.6 is a legacy model; Claude Sonnet 5.6 is…

## models/sonnet-5

- [Claude Sonnet 5](models/sonnet-5/overview.md): Claude Sonnet 5 reference: lifecycle status, model IDs on every platform, context window, output limits, pricing, and migration resources. Claude Sonnet 5 is a legacy model; Claude Sonnet 5.6 is the…

## models/sonnet-5-5

- [Claude Sonnet 5.5](models/sonnet-5-5/overview.md): Claude Sonnet 5.5 reference: lifecycle status, model IDs on every platform, context window, output limits, pricing, and migration resources. Claude Sonnet 5.5 is a legacy model; Claude Sonnet 5.6 is…

## models/sonnet-5-6

- [Claude Sonnet 5.6 migration guide](models/sonnet-5-6/migration-guide.md): Switch to Claude Sonnet 5.6 from earlier Sonnet models or a Haiku model with this migration guide. The guidance to enable Claude Sonnet 5.6 includes the new model ID, settings that return errors…
- [Claude Sonnet 5.6](models/sonnet-5-6/overview.md): Claude Sonnet 5.6 at a glance: what it's for, model IDs on every platform, context window, output limits, pricing, availability, and the guides and resources for building with it.
- [What's new in Claude Sonnet 5.6](models/sonnet-5-6/whats-new-sonnet-5-6.md): What changes from Claude Sonnet 5.5 to Claude Sonnet 5.6: breaking changes, behavior differences, feature support, and refusals.

## release-notes

- [Claude Platform release notes](release-notes/overview.md): Updates to the Claude Platform, including the Claude API, client SDKs, and the Claude Console.

## release-notes/system-prompts

- [Claude Fable 5.1 system prompts](release-notes/system-prompts/claude-fable-5-1.md): See updates to the core system prompt for Claude Fable 5.1 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Fable 5.2 system prompts](release-notes/system-prompts/claude-fable-5-2.md): See updates to the core system prompt for Claude Fable 5.2 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Fable 5 system prompts](release-notes/system-prompts/claude-fable-5.md): See updates to the core system prompt for Claude Fable 5 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Haiku 3.5 system prompts](release-notes/system-prompts/claude-haiku-3-5.md): See updates to the core system prompt for Claude Haiku 3.5 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Haiku 3 system prompts](release-notes/system-prompts/claude-haiku-3.md): See updates to the core system prompt for Claude Haiku 3 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Haiku 4.5 system prompts](release-notes/system-prompts/claude-haiku-4-5.md): See updates to the core system prompt for Claude Haiku 4.5 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Haiku 5.5 system prompts](release-notes/system-prompts/claude-haiku-5-5.md): See updates to the core system prompt for Claude Haiku 5.5 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Opus 3 system prompts](release-notes/system-prompts/claude-opus-3.md): See updates to the core system prompt for Claude Opus 3 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Opus 4.1 system prompts](release-notes/system-prompts/claude-opus-4-1.md): See updates to the core system prompt for Claude Opus 4.1 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Opus 4.5 system prompts](release-notes/system-prompts/claude-opus-4-5.md): See updates to the core system prompt for Claude Opus 4.5 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Opus 4.6 system prompts](release-notes/system-prompts/claude-opus-4-6.md): See updates to the core system prompt for Claude Opus 4.6 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Opus 4.7 system prompts](release-notes/system-prompts/claude-opus-4-7.md): See updates to the core system prompt for Claude Opus 4.7 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Opus 4.8 system prompts](release-notes/system-prompts/claude-opus-4-8.md): See updates to the core system prompt for Claude Opus 4.8 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Opus 4 system prompts](release-notes/system-prompts/claude-opus-4.md): See updates to the core system prompt for Claude Opus 4 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Opus 5.5 system prompts](release-notes/system-prompts/claude-opus-5-5.md): See updates to the core system prompt for Claude Opus 5.5 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Opus 5.6 system prompts](release-notes/system-prompts/claude-opus-5-6.md): See updates to the core system prompt for Claude Opus 5.6 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Opus 5 system prompts](release-notes/system-prompts/claude-opus-5.md): See updates to the core system prompt for Claude Opus 5 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Sonnet 3.5 system prompts](release-notes/system-prompts/claude-sonnet-3-5.md): See updates to the core system prompt for Claude Sonnet 3.5 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Sonnet 3.7 system prompts](release-notes/system-prompts/claude-sonnet-3-7.md): See updates to the core system prompt for Claude Sonnet 3.7 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Sonnet 4.5 system prompts](release-notes/system-prompts/claude-sonnet-4-5.md): See updates to the core system prompt for Claude Sonnet 4.5 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Sonnet 4.6 system prompts](release-notes/system-prompts/claude-sonnet-4-6.md): See updates to the core system prompt for Claude Sonnet 4.6 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Sonnet 4 system prompts](release-notes/system-prompts/claude-sonnet-4.md): See updates to the core system prompt for Claude Sonnet 4 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Sonnet 5.5 system prompts](release-notes/system-prompts/claude-sonnet-5-5.md): See updates to the core system prompt for Claude Sonnet 5.5 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Sonnet 5.6 system prompts](release-notes/system-prompts/claude-sonnet-5-6.md): See updates to the core system prompt for Claude Sonnet 5.6 on claude.ai, the Claude iOS app, and the Claude Android app.
- [Claude Sonnet 5 system prompts](release-notes/system-prompts/claude-sonnet-5.md): See updates to the core system prompt for Claude Sonnet 5 on claude.ai, the Claude iOS app, and the Claude Android app.
- [System prompts](release-notes/system-prompts/overview.md): See updates to the core system prompts on claude.ai, the Claude iOS app, and the Claude Android app.

## resources

- [Model cards](resources/overview.md): Model cards with detailed documentation for Claude models.

## test-and-evaluate

- [Define success criteria and build evaluations](test-and-evaluate/develop-tests.md): Define measurable success criteria for your LLM application and build evaluations to test it, from exact match checks to LLM-based grading.

## test-and-evaluate/strengthen-guardrails

- [Streaming refusals](test-and-evaluate/strengthen-guardrails/handle-streaming-refusals.md): How a stream ends when a safety classifier stops it, and what to do with the text that you already showed.
- [Increase output consistency](test-and-evaluate/strengthen-guardrails/increase-consistency.md): Make Claude's outputs more consistent by specifying exact formats, prefilling responses, constraining with examples, and grounding answers in retrieval.
- [Mitigate jailbreaks and prompt injections](test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks.md): Defend your application against jailbreaks and prompt injection with input screening, hardened system prompts, and safe handling of untrusted tool content.
- [Reduce hallucinations](test-and-evaluate/strengthen-guardrails/reduce-hallucinations.md): Minimize hallucinations in Claude's outputs by allowing uncertainty, grounding responses in direct quotes, and verifying claims with citations.
- [Reducing latency](test-and-evaluate/strengthen-guardrails/reduce-latency.md): Reduce Claude's response latency by choosing a faster model such as Claude Haiku 5.5, trimming prompt and output tokens, and streaming responses.
- [Reduce prompt leak](test-and-evaluate/strengthen-guardrails/reduce-prompt-leak.md): Reduce the risk of prompt leaks by separating context from user queries, filtering Claude's outputs, and auditing prompts, without degrading task performance.
