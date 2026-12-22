---
title: "Apple Foundation Models - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/cli-sdks-libraries/libraries/apple-foundation-models"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:27:09Z"
tags: ["api", "authentication"]
---

2.  [SDKs](cli-sdks-libraries-overview.md)

# Apple Foundation Models

Use Claude on Apple platforms through the Foundation Models framework with the Claude for Foundation Models Swift package.

App.swiftSwift package

import FoundationModels

let session =

LanguageModelSession(…)

Feature of  
- [Messages API](../Guides/build-with-claude-working-with-messages.md)

Status  
Beta

Models  
- All models

Platforms  
- Claude API

[Availability details](#feature-availability)[Details](#feature-availability)

[Claude for Foundation Models](https://github.com/anthropics/ClaudeForFoundationModels) is a Swift package that makes Claude available as a server-side language model in Apple’s [Foundation Models](https://developer.apple.com/documentation/foundationmodels) framework. The package conforms Claude to the framework’s `LanguageModel` protocol, so you drive it with the same `LanguageModelSession` API you use for Apple’s on-device model: `respond(to:)`, streaming, guided generation, and tool calling all work the same way.

Requests go directly from your app to the Claude API; Apple is not in the request path and does not see prompts or responses. Usage is billed to your Anthropic account at [standard API pricing](../../17-Billing-Plans/about-claude-pricing.md), so your organization needs an available credit balance or an active billing method. Your app determines when to use Claude and when to use Apple’s on-device model: pass whichever model you want to each session.



**Beta.** This package targets the Foundation Models server-side language model API introduced in the OS 27 betas. APIs might change during the beta.



Claude for Foundation Models is **not** a general-purpose Messages API client. Its public surface is the Foundation Models provider conformance plus the configuration types that reach it (`ClaudeLanguageModel`, `ClaudeModel`, `AuthMode`, `ClaudeServerTool`). For direct access to the Messages API in another language, see the [Client SDKs](cli-sdks-libraries-overview.md#client-sdks).

## Requirements

- iOS 27, macOS 27, visionOS 27, or watchOS 27 (all in beta): the OS releases whose Foundation Models framework supports server-side language models
- Xcode 27 (beta)
- To ship: [App Attest, or a proxy on your own back end](#authentication)
- To develop without App Attest, which doesn’t work in the Simulator: a [Developer API key scoped to one workspace](manage-claude-api-keys.md#scope) from the [Claude Console](platform-claude-com-playground.md)

## Install the package

Add the package to your `Package.swift`:

```python
dependencies: [
  .package(url: "https://github.com/anthropics/ClaudeForFoundationModels.git", from: "0.1.0")
]
```



Or in Xcode: **File** \> **Add Package Dependencies…** and enter the repository URL.

Then add `ClaudeForFoundationModels` to your target’s dependencies and import it alongside `FoundationModels`:

```python
import FoundationModels
import ClaudeForFoundationModels
```



## Quick start

`ClaudeLanguageModel` is the entry point. Pass it to `LanguageModelSession` and use the session exactly as you would with any Foundation Models provider:

```python
import FoundationModels
import ClaudeForFoundationModels

let model = ClaudeLanguageModel(
  name: .sonnet5,
  auth: .apiKey(ProcessInfo.processInfo.environment["ANTHROPIC_API_KEY"] ?? "")
)

let session = LanguageModelSession(model: model)
let response = try await session.respond(to: "Plan a 4-day trip to Buenos Aires.")
print(response.content)
```



The initializer also accepts `baseURL` (default `https://api.anthropic.com`), `timeout`, and `serverTools` (see [Server-side tools](#server-side-tools)).

For a complete working program, the repository includes [`Examples/ClaudeExample`](https://github.com/anthropics/ClaudeForFoundationModels/tree/main/Examples/ClaudeExample), a runnable command-line target that streams a chat turn to the terminal, with a `--search` flag that enables server-side web search for the turn. Running it requires a macOS 27 host.

## Choosing a model

Model identifiers are values of `ClaudeModel`. Use a compiled-in constant, or construct one with explicit capabilities for an ID that isn’t compiled in (see [Capabilities](#capabilities)):

```python
ClaudeLanguageModel(name: .opus5_5, auth: auth)
```



Constants mirror API model IDs (`.opus5` is `claude-opus-5`) and carry each model’s capabilities. New models ship as new constants in package releases; check `ClaudeModel` in Xcode for the current list, and the [Models overview](../../20-Models/about-claude-models-overview.md) to compare models.

### Capabilities

Each `ClaudeModel` declares what it accepts: sampling parameters, effort levels, adaptive thinking, structured output, and image input. The package uses this to determine which request fields to send, because sending a field a model rejects is a hard error. The constants carry the right capabilities. For an ID that isn’t compiled in, declare what the model accepts (there is deliberately no shorthand that guesses):

```python
let model = ClaudeModel(
  id: "claude-experimental-x",
  capabilities: .init(samplingParams: false, effortLevels: [.low, .high])
)
ClaudeLanguageModel(name: model, auth: auth)
```



### Effort

Pin a Claude [effort level](../Guides/build-with-claude-effort.md) for every request with `fixedEffort:`. It takes precedence over the framework’s per-request reasoning hints. The framework’s named reasoning levels stop at high; to request more effort for a single request instead, pass a custom reasoning level naming the Claude effort (`.custom("xhigh")` or `.custom("max")`), which maps directly. When no effort is sent, the API uses the model’s default level, which differs by model (see [Effort levels](../Guides/build-with-claude-effort.md#effort-levels)):

```python
ClaudeLanguageModel(name: .opus5_5, auth: auth, fixedEffort: .xhigh)
```



The level must be one the model accepts. Each `ClaudeModel` declares which of the five levels (`low`, `medium`, `high`, `xhigh`, `max`) its model takes, if any: some models don’t accept effort at all.

### When to use Claude versus the on-device model

Apple’s on-device model is fast, private, and available offline, but it is sized for lightweight tasks. Escalate to Claude when you need larger context, frontier reasoning, or server-side tools such as web search and code execution. Because both use the same `LanguageModelSession` API, you can switch by swapping the `model:` argument.

## Authentication

Set the credential with the `auth:` parameter. Use `.appAttest` to ship without a back end, `.proxied` to route requests through your own back end, or `.apiKey` to iterate during development.

### App Attest

Each installation of your app uses Apple’s [App Attest](https://developer.apple.com/documentation/devicecheck/establishing-your-app-s-integrity) service to prove that it is a genuine, unmodified build of the app you registered. Anthropic then issues the device a short-lived access token that bills usage to your workspace. The app ships no API key, and there is no proxy for you to operate.

App Attest authentication is available only when your app sends its requests to the Claude API at `api.anthropic.com`.

To ship without running a back end, use `.appAttest`:

```python
ClaudeLanguageModel(
  name: .sonnet5,
  auth: .appAttest(clientID: "clid_...")
)
```



App Attest requires a physical device. The Simulator and hardware without a Secure Enclave can’t perform it. Use `.apiKey` while iterating in the Simulator and `.appAttest` when running on a device.

To set up App Attest, you need your Apple Developer Team ID and the admin role in your Claude Console organization. Configure your Xcode project and register your app in the [Claude Console](platform-claude-com-playground.md):

1.  In Xcode, add the **App Attest** capability to your app target under **Signing & Capabilities**.
2.  In the Claude Console, go to the [App integrations](https://platform.claude.com/keys/app-integrations) page (`platform.claude.com/keys/app-integrations`) and click **Create app integration**.
3.  Enter a name. From the **Workspace** dropdown menu, select the workspace to bill for the app’s usage. Each app integration belongs to one workspace, which you can’t change later.
4.  Enter your Apple Developer Team ID and one or more bundle IDs (up to 32), then click **Create app integration**.
5.  Copy the client ID (`clid_...`) from the integration’s **Overview** tab.
6.  In your app, pass the client ID to [`.appAttest(clientID:)`](cli-sdks-libraries-libraries-apple-foundation-models.md#app-attest-production).

The first time your app uses Claude on a device, the app requests a challenge from Anthropic, attests the device with Apple’s `DCAppAttestService`, and exchanges the verified attestation for an access token. The Claude for Foundation Models package runs this flow automatically and requests new tokens as they expire; there is no attestation code for you to write.

Tokens are scoped to your workspace, expire after 1 hour, and can only [send messages](../Endpoints/messages-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. and [count tokens](../Endpoints/platform-claude-com-messages-count-tokens.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return.. They carry no end-user identity: App Attest identifies your app, not the person using it, so handle any per-user logic in your app.

To stop a compromised or retired app, revoke its integration. Revocation is permanent and covers every bundle ID in the integration. It revokes the integration’s outstanding tokens, and devices can no longer request new ones.

1.  In the Claude Console, go to the [App integrations](https://platform.claude.com/keys/app-integrations) page (`platform.claude.com/keys/app-integrations`).
2.  Find the integration. The list covers every workspace in your organization, and the **Workspace** column shows which one each integration belongs to. To narrow the list to one workspace, select it in the **Workspace** filter.
3.  At the end of the integration’s row, open the **More actions** menu (three dots) and select **Revoke**, then confirm.

To restore access, create a new app integration and update your app to use its client ID.

### Proxy (production)

For production, route requests through your own back end with `.proxied`. The relay at `baseURL` adds the Claude API credential server-side, so the app ships no key. The `headers` you provide are sent on every request so your proxy can authorize the caller. Pass `[:]` if it needs none:

```python
ClaudeLanguageModel(
  name: .sonnet5,
  auth: .proxied(headers: ["X-App-Token": "..."]),
  baseURL: URL(string: "https://api.example.com/claude")!
)
```



Your proxy receives standard [Messages API](../Endpoints/messages-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. requests and attaches a [Workload Identity Federation](manage-claude-workload-identity-federation.md) access token or a Developer API key as `Authorization: Bearer <credential>`. It forwards them to `https://api.anthropic.com`.

### Developer API key (development)



Anyone can extract the key from a shipped app and make requests billed to your account. Use `.apiKey` only in development, and switch to App Attest or a proxy before release.

Pass a [Developer API key scoped to one workspace](manage-claude-api-keys.md#scope):

```python
ClaudeLanguageModel(name: .sonnet5, auth: .apiKey("YOUR_API_KEY"))
```



## Streaming

`streamResponse(to:)` returns the response incrementally. Each element is a cumulative snapshot of the response so far, not a delta:

```python
let stream = session.streamResponse(to: "Summarize today's top science stories.")
for try await partial in stream {
  print(partial.content)
}
```



## Structured output

Annotate a type with `@Generable` and request it with `generating:`. The model returns a value of that type through [structured outputs](../Guides/build-with-claude-structured-outputs.md):

```python
@Generable
struct Trip {
  @Guide(description: "Destination city") var destination: String
  @Guide(description: "Length in days") var days: Int
}

let response = try await session.respond(to: "Plan a trip to Tokyo.", generating: Trip.self)
print(response.content.destination)
```



Structured output requires a model whose capabilities include it (all compiled-in constants do). If the chosen model does not, the package throws `LanguageModelError.unsupportedGenerationGuide` rather than silently degrading.

## Tool use

### Client-side tools

The framework’s `tools:` array works unchanged. Conform your types to `Tool`, pass them to `LanguageModelSession`, and the framework runs them on the device when Claude calls them. See [Tool use with Claude](../Agents-Tools/agents-and-tools-tool-use-overview.md).

```python
let session = LanguageModelSession(model: model, tools: [FindRestaurantsTool()])
```



### Server-side tools

[Server tools](../Agents-Tools/agents-and-tools-tool-use-server-tools.md) (web search, web fetch, and code execution) run on Anthropic’s infrastructure within a single round trip, with nothing for the framework to call on the device. Configure them for each model with `serverTools:`:

```python
let model = ClaudeLanguageModel(
  name: .sonnet5,
  auth: auth,
  serverTools: [
    .webSearch(maxUses: 5),
    .codeExecution,
  ]
)
```



`.webSearch` and `.webFetch` accept optional `allowedDomains`, `blockedDomains`, and `maxUses`. Server tool activity surfaces in the transcript as `ClaudeServerToolSegment` custom segments.



`serverTools` is configured on `ClaudeLanguageModel` rather than on `LanguageModelSession` because the session type is Apple’s. To use different server-tool sets for each conversation, construct multiple `ClaudeLanguageModel` instances.

## Images

Models whose capabilities include image input declare the framework’s vision capability. Pass image content through the framework’s standard session API; the package converts it to the Claude API’s image format. See [Vision](../Guides/build-with-claude-vision.md) for image requirements.

## Error handling

The package maps Claude API errors onto Apple’s `LanguageModelError` cases where one fits: context-window overflow surfaces as `.contextSizeExceeded`, HTTP 429 as `.rateLimited`, a request past the configured timeout as `.timeout`. Provider errors with no framework equivalent surface as `ClaudeError`. Pattern-match to drive product flows:

```python
do {
  let response = try await session.respond(to: prompt)
  print(response.content)
} catch ClaudeError.missingCredential {
  // Prompt for a Developer API key.
} catch let error as LanguageModelError {
  // Framework-shaped errors (rate limits, guardrails, context-window overflow, decoding).
} catch {
  // Transport errors.
}
```



A common pattern is to catch `.rateLimited` and fall back to `SystemLanguageModel` for that turn, queue the request, or surface a retry affordance.

## Feature support

The package surfaces the Messages API capabilities that the Foundation Models provider protocol can express. Features with no representation in Apple’s protocol are not available through it, including:

- Prompt caching controls (the package applies prompt caching automatically; cache TTL and breakpoint placement are not configurable)
- Stop sequences
- Batch processing
- Files API
- Token counting
- Beta headers

## Additional resources

| Reference | Covers |
|----|----|
| [Apple Foundation Models documentation](https://developer.apple.com/documentation/foundationmodels) | `LanguageModelSession`, `@Generable`, `Transcript`, `Tool`, and the rest of the framework surface |
| [`ClaudeForFoundationModels` on GitHub](https://github.com/anthropics/ClaudeForFoundationModels) | Source, the runnable example, and the issue tracker |
| [Claude API reference](../Endpoints/overview.md) | The underlying Messages API |

The package is licensed under Apache 2.0. Bug reports are welcome through GitHub issues. External pull requests are not being accepted during the beta period.

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

Status  
Beta

API  
- Messages API

Models  
- All models

[PreviousRust (beta)](cli-sdks-libraries-sdks-rust.md)[NextOpenAI SDK compatibility](cli-sdks-libraries-libraries-openai-sdk.md)
