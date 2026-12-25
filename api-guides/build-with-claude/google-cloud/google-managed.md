---
title: "Claude Models on Google Cloud (Google managed)"
source_url: https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/google-managed
description: "Set up Claude Models on Google Cloud (Google managed), which Google operates as part of Google Cloud's Agent Platform. Then, call Claude with the Anthropic SDK or cURL."
updated: 2026-12-18
---

# Claude Models on Google Cloud (Google managed)

[Claude Models on Google Cloud](overview.md) compares the two Google Cloud offerings. It also shows how to tell which one you use.

## Before making API calls

To use Claude Models on Google Cloud (Google managed), you need:

1. A Google Cloud project that can use Agent Platform. For setup steps, see Google Cloud’s [Anthropic Claude models on Agent Platform](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude) page.

2. The [gcloud CLI](https://cloud.google.com/sdk/docs/install) installed, for local development.

3. For the identity making the calls, an IAM role that includes the `aiplatform.endpoints.predict` permission, such as Agent Platform User (`roles/aiplatform.user`). For details, see [Enable partner models](https://docs.cloud.google.com/gemini/platform/models/partner-models/enable-partner-models) in Google Cloud’s documentation.

4. Google Cloud credentials for that identity:

   * **SDK:** The client uses Application Default Credentials. To set them up, you might need to run `gcloud auth application-default login`.
   * **cURL:** You can get a token from `gcloud auth print-access-token`. That command uses the gcloud CLI’s own login, so run `gcloud auth login` or `gcloud init` first.

5. For any example that calls Claude Opus 5.6, a project with [data sharing turned on](#turn-on-data-sharing-for-claude-opus-56) or zero data retention approved for that model. Otherwise, requests return a 403 error.

### Install an SDK

The [client SDK](../../cli-sdks-libraries/overview.md) supports Claude Models on Google Cloud (Google managed) through `AnthropicVertex` (csharp: `AnthropicVertexClient`; go: `vertex.WithGoogleAuth()`; java: `VertexBackend`; php: `Anthropic\Vertex\Client`; ruby: `Anthropic::VertexClient`; rust: `vertex::Client`). Install the package that provides it:

**Python**

```bash
pip install -U "anthropic[vertex]"
```

**TypeScript**

```bash
npm install @anthropic-ai/vertex-sdk
```

**C#**

```bash
dotnet add package Anthropic.Vertex
```

**Go**

```bash
go get github.com/anthropics/anthropic-sdk-go/v2
go get github.com/anthropics/anthropic-sdk-go/v2/vertex
```

**Java**

**Java > Gradle**

```kotlin
implementation("com.anthropic:anthropic-java:3.27.0")
implementation("com.anthropic:anthropic-java-vertex:3.27.0")
```

**Java > Maven**

```xml
<dependency>
    <groupId>com.anthropic</groupId>
    <artifactId>anthropic-java</artifactId>
    <version>3.27.0</version>
</dependency>
<dependency>
    <groupId>com.anthropic</groupId>
    <artifactId>anthropic-java-vertex</artifactId>
    <version>3.27.0</version>
</dependency>
```

**PHP**

```bash
composer require anthropic-ai/sdk google/auth
```

**Ruby**

```bash
bundle add anthropic
bundle add googleauth
```

**Rust**

```bash
cargo add anthropic --features vertex
cargo add tokio --features macros,rt-multi-thread
```

The `ant` CLI doesn’t support Claude Models on Google Cloud (Google managed).

## Making requests

Requests to Claude Models on Google Cloud (Google managed) go to an Agent Platform endpoint URL that ends in `:rawPredict`. Streaming requests use `:streamRawPredict` instead.

A request is nearly identical to a [Messages API](../../../api-reference/messages/create.md) request. It differs in two main ways:

* **Model:** The endpoint URL names the model. In a cURL request, leave `model` out of the body.
* **Version:** In a cURL request, pass `anthropic_version` in the body and not as a header. Set it to `vertex-2023-10-16` or to [API version `2026-10-21`](../../../api-reference/migration-2026-10-21.md).

The SDK handles both differences for you. It moves your `model` value into the URL and sets `anthropic_version` to the API version that it uses with the Claude API. For the model IDs to pass, see [API model IDs](#api-model-ids).

The following examples use the [global endpoint](#global-multi-region-and-regional-endpoints), and the SDK client authenticates with [Application Default Credentials](#before-making-api-calls):

**cURL**

```bash
curl https://aiplatform.googleapis.com/v1/projects/MY_PROJECT_ID/locations/global/publishers/anthropic/models/claude-opus-5-6:rawPredict \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json" \
  -d '{
    "anthropic_version": "2026-10-21",
    "messages": [{"role": "user", "content": "Hey Claude!"}],
    "max_tokens": 1024
  }'
```

**CLI**

The `ant` CLI doesn’t support Claude Models on Google Cloud (Google managed).

**Python**

```python
from anthropic import AnthropicVertex

project_id = "MY_PROJECT_ID"
region = "global"

client = AnthropicVertex(project_id=project_id, region=region)

message = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": "Hey Claude!",
        }
    ],
)
print(message)
```

**TypeScript**

```typescript
import { AnthropicVertex } from "@anthropic-ai/vertex-sdk";

const projectId = "MY_PROJECT_ID";
const region = "global";

// Goes through the standard `google-auth-library` flow.
const client = new AnthropicVertex({
  projectId,
  region
});

const result = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1024,
  messages: [
    {
      role: "user",
      content: "Hey Claude!"
    }
  ]
});
console.log(JSON.stringify(result, null, 2));
```

**C#**

```csharp
using Anthropic.Models.Messages;
using Anthropic.Vertex;

var projectId = "MY_PROJECT_ID";
var region = "global";

var client = new AnthropicVertexClient(new AnthropicVertexCredentials(region, projectId));

var parameters = new MessageCreateParams
{
    Model = Model.ClaudeOpus5_6,
    MaxTokens = 1024,
    Messages = [new UserMessageParam { Content = "Hey Claude!" }]
};

var message = await client.Messages.Create(parameters);
Console.WriteLine(message);
```

**Go**

```go
import (
	"context"
	"fmt"

	"github.com/anthropics/anthropic-sdk-go/v2"
	"github.com/anthropics/anthropic-sdk-go/v2/vertex"
)

func main() {
	// Uses Application Default Credentials. Arguments: context, region, project ID.
	client := anthropic.NewClient(
		vertex.WithGoogleAuth(context.Background(), "global", "MY_PROJECT_ID"),
	)

	message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
		Model:     anthropic.ModelClaudeOpus5_6,
		MaxTokens: 1024,
		Messages: []anthropic.MessageParam{
			anthropic.NewUserMessage(anthropic.NewTextBlock("Hey Claude!")),
		},
	})
	if err != nil {
		panic(err)
	}
	fmt.Printf("%+v\n", message)
}
```

**Java**

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import com.anthropic.models.messages.Message;
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.Model;
import com.anthropic.vertex.backends.VertexBackend;
import com.google.auth.oauth2.GoogleCredentials;

void main() throws Exception {
    AnthropicClient client = AnthropicOkHttpClient.builder()
        .backend(
            VertexBackend.builder()
                .googleCredentials(GoogleCredentials.getApplicationDefault())
                .region("global")
                .project("MY_PROJECT_ID")
                .build()
        )
        .build();

    Message message = client
        .messages()
        .create(
            MessageCreateParams.builder()
                .model(Model.CLAUDE_OPUS_5_6)
                .maxTokens(1024)
                .addUserMessage("Hey Claude!")
                .build()
        );

    IO.println(message);
}
```

**PHP**

```php
use Anthropic\Messages\Model;
use Anthropic\Messages\TextBlock;
use Anthropic\Vertex\Client;

$client = Client::fromEnvironment(
    region: 'global',
    projectId: 'MY_PROJECT_ID',
);

$message = $client->messages->create(
    maxTokens: 1024,
    messages: [
        ['role' => 'user', 'content' => 'Hey Claude!']
    ],
    model: Model::CLAUDE_OPUS_5_6,
);

foreach ($message->content as $block) {
    if ($block instanceof TextBlock) {
        echo $block->text . PHP_EOL;
    }
}
```

**Ruby**

```ruby
require "anthropic"

client = Anthropic::VertexClient.new(
  region: "global",
  project_id: "MY_PROJECT_ID"
)

message = client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hey Claude!" }]
)

message.content.grep(Anthropic::Models::TextBlock).each { |block| puts block.text }
```

**Rust**

```rust
use anthropic::{
    platforms::vertex,
    types::messages::{MessageCreateParams, MessageParam, Model},
};

let client = vertex::ClientBuilder::from_env()
    .region("global")
    .project("MY_PROJECT_ID")
    .build()?;

let question = MessageParam::user("Hey Claude!");
let params = MessageCreateParams::builder()
    .model(Model::ClaudeOpus5_6)
    .max_tokens(1024)
    .messages([question])
    .build();
let message = client.messages().create(params).await?;
println!("{message:#?}");
```

### API model IDs

| Model | Agent Platform API model ID |
| :--- | :--- |
| Claude Fable 5.2 | `claude-fable-5-2` |
| Claude Mythos 5.2 ([limited availability](../../../help/safeguards/cyber-verification-program.md)) | `claude-mythos-5-2` |
| Claude Fable 5.1 | `claude-fable-5-1` |
| Claude Mythos 5.1 ([limited availability](../../../help/safeguards/cyber-verification-program.md)) | `claude-mythos-5-1` |
| Claude Fable 5 | `claude-fable-5` |
| Claude Mythos 5 ([limited availability](../../../help/safeguards/cyber-verification-program.md)) | `claude-mythos-5` |
| Claude Opus 5.6 | `claude-opus-5-6` |
| Claude Opus 5.5 | `claude-opus-5-5` |
| Claude Opus 5 | `claude-opus-5` |
| Claude Opus 4.8 | `claude-opus-4-8` |
| Claude Opus 4.7 | `claude-opus-4-7` |
| Claude Opus 4.6 | `claude-opus-4-6` |
| Claude Opus 4.5 ([deprecated](../../about-claude/model-deprecations.md)) | `claude-opus-4-5@20251101` |
| Claude Opus 4.1 ([deprecated](../../about-claude/model-deprecations.md)) | `claude-opus-4-1@20250805` |
| Claude Opus 4 ([deprecated](../../about-claude/model-deprecations.md)) | `claude-opus-4@20250514` |
| Claude Sonnet 5.6 | `claude-sonnet-5-6` |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` |
| Claude Sonnet 5 | `claude-sonnet-5` |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` |
| Claude Sonnet 4 ([deprecated](../../about-claude/model-deprecations.md)) | `claude-sonnet-4@20250514` |
| Claude Haiku 5.5 | `claude-haiku-5-5` |
| Claude Haiku 4.5 | `claude-haiku-4-5@20251001` |

Claude Models on Google Cloud (Google managed) offers different Claude models in different regions. To check which models a region offers, search “Claude” in [Model Garden](https://cloud.google.com/model-garden) or see Google Cloud’s [Anthropic Claude models on Agent Platform](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude) page.

Google sets the lifecycle dates for the models that Claude Models on Google Cloud (Google managed) serves. These dates can differ from the Claude API schedule. For a model’s current retirement date, see Google Cloud’s [Anthropic Claude models on Agent Platform](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude) page. For what Deprecated and Retired mean, see [Model deprecations](../../about-claude/model-deprecations.md).

> [!NOTE]
> Claude Mythos Preview is a research preview. Claude Models on Google Cloud (Google managed) offers it to invited customers. For more information, see [Project Glasswing](../../../company/glasswing.md).

Let Claude Code migrate your code to a newer model

```text
/claude-api migrate this project to the latest Claude Opus model
```

## Global, multi-region, and regional endpoints

Claude Models on Google Cloud (Google managed) offers three endpoint types. You choose one with the region value you pass when you create the client. In a cURL request, the endpoint type sets the host and the `locations` segment of the URL.

| Endpoint type | Region value | Host |
| --- | --- | --- |
| **Global** (recommended) | `"global"` | `aiplatform.googleapis.com` |
| **Multi-region** | `"us"` or `"eu"` | `aiplatform.us.rep.googleapis.com`<br>`aiplatform.eu.rep.googleapis.com` |
| **Regional** | A region, such as `"us-east5"` | `{region}-aiplatform.googleapis.com` |

The endpoint types differ in where they send requests:

* **Global:** Requests go to any region with available capacity. Use it when you want maximum availability and data residency is flexible.
* **Multi-region:** Requests go to any region in the United States (`"us"`) or the European Union (`"eu"`). Use it when you need data residency within a broad geography and higher availability than a single region.
* **Regional:** Requests go only to the region you name, such as `"us-east5"` or `"europe-west1"`. Use it when you need single-region data residency or must meet strict compliance mandates.

Regional endpoints serve Claude Sonnet 4.6 and earlier models only. For newer models, use a global or multi-region endpoint.

On Claude 4.5 and later models, multi-region and regional endpoints [cost 10 percent more](../../about-claude/pricing.md#cloud-platform-pricing) than global endpoints. For regional endpoints, the premium reflects infrastructure costs for dedicated regional capacity.

All three endpoint types take pay-as-you-go traffic. To see which ones offer provisioned throughput for a model, open its page from [Anthropic’s Claude on Google Cloud models](https://docs.cloud.google.com/gemini/platform/models/partner-models/claude).

The following examples use the `us` multi-region endpoint. The highlighted lines set the region. For a full request on the global endpoint, see [Making requests](#making-requests).

**cURL**

```bash
# The multi-region identifier, "us" or "eu", appears in the hostname and in the path
curl https://aiplatform.us.rep.googleapis.com/v1/projects/MY_PROJECT_ID/locations/us/publishers/anthropic/models/claude-opus-5-6:rawPredict \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json" \
  -d '{
    "anthropic_version": "2026-10-21",
    "messages": [{"role": "user", "content": "Hey Claude!"}],
    "max_tokens": 1024
  }'
```

**CLI**

The `ant` CLI doesn’t support Claude Models on Google Cloud (Google managed).

**Python**

```python
from anthropic import AnthropicVertex

project_id = "MY_PROJECT_ID"
region = "us"  # Multi-region identifier: "us" or "eu"

client = AnthropicVertex(project_id=project_id, region=region)
```

**TypeScript**

```typescript
import { AnthropicVertex } from "@anthropic-ai/vertex-sdk";

const projectId = "MY_PROJECT_ID";
const region = "us"; // Multi-region identifier: "us" or "eu"

const client = new AnthropicVertex({
  projectId,
  region
});
```

**C#**

```csharp
using Anthropic.Vertex;

var projectId = "MY_PROJECT_ID";
var region = "us"; // Multi-region identifier: "us" or "eu"

var client = new AnthropicVertexClient(new AnthropicVertexCredentials(region, projectId));
```

**Go**

```go
import (
	"context"

	"github.com/anthropics/anthropic-sdk-go/v2"
	"github.com/anthropics/anthropic-sdk-go/v2/vertex"
)

func main() {
	// Multi-region identifier: "us" or "eu"
	client := anthropic.NewClient(
		vertex.WithGoogleAuth(context.Background(), "us", "MY_PROJECT_ID"),
	)
	// ...
}
```

**Java**

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import com.anthropic.vertex.backends.VertexBackend;
import com.google.auth.oauth2.GoogleCredentials;

void main() throws Exception {
    // Multi-region identifier: "us" or "eu"
    AnthropicClient client = AnthropicOkHttpClient.builder()
        .backend(
            VertexBackend.builder()
                .googleCredentials(GoogleCredentials.getApplicationDefault())
                .region("us")
                .project("MY_PROJECT_ID")
                .build()
        )
        .build();
}
```

**PHP**

```php
use Anthropic\Vertex\Client;

$client = Client::fromEnvironment(
    region: 'us', // Multi-region identifier: "us" or "eu"
    projectId: 'MY_PROJECT_ID',
);
```

**Ruby**

```ruby
require "anthropic"

client = Anthropic::VertexClient.new(
  region: "us", # Multi-region identifier: "us" or "eu"
  project_id: "MY_PROJECT_ID"
)
```

**Rust**

```rust
use anthropic::platforms::vertex;

let client = vertex::ClientBuilder::from_env()
    .region("us") // Multi-region identifier: "us" or "eu"
    .project("MY_PROJECT_ID")
    .build()?;
```

## Feature support

Features supported on Claude Models on Google Cloud (Google managed) include the following:

* [Messages API](../../../api-reference/messages/create.md)

* [Prompt caching](../prompt-caching.md)

* [Thinking](../thinking.md)

* [Tool use](../../agents-and-tools/tool-use/overview.md), including these tools:

  * [Bash tool](../../agents-and-tools/tool-use/bash-tool.md)
  * [Browser use tool](../../agents-and-tools/tool-use/browser-use-tool.md)
  * [Computer use tool](../../agents-and-tools/tool-use/computer-use-tool.md)
  * [Memory tool](../../agents-and-tools/tool-use/memory-tool.md)
  * [Text editor tool](../../agents-and-tools/tool-use/text-editor-tool.md)
  * [Web search tool](../../agents-and-tools/tool-use/web-search-tool.md)

* [Citations](../citations.md)

* [Structured outputs](../structured-outputs.md)

* [Resumable Messages](../resumption.md), in beta

* [Fast mode](../fast-mode.md) on [supported models](../fast-mode.md#availability)

[Features overview](../overview.md) lists every feature. Each feature’s page shows whether Claude Models on Google Cloud (Google managed) supports it.

### Features not supported

Claude Models on Google Cloud (Google managed) doesn’t support the following:

* **Input sources:** The Files API and URL sources for images and documents
* **Server-side tools:** Code execution, web fetch, and advisor
* **Agent infrastructure:** Agent Skills, MCP connector, and programmatic tool calling
* **API endpoints:** Message Batches API, Models API, Admin API, Compliance API, and Usage and Cost API
* **Claude Managed Agents**
* **Server-side fallback:** The [`fallbacks` parameter](../refusals-and-fallback/server-side-fallback.md)

Instead of server-side fallback, use the [client-side fallback](../refusals-and-fallback/client-side-fallback.md) pattern.

### Context window

On Claude Models on Google Cloud (Google managed), Claude 4.6 and later models and Claude Mythos Preview have a [1M-token context window](../context-windows.md). Other Claude models have a 200k-token context window.

Agent Platform limits request payloads to 30 MB. When you send large documents or many images, you might reach this limit before the token limit.

## Billing, rate limits, and logging

### Rate limits

Google Cloud manages rate limits and quotas for Claude Models on Google Cloud (Google managed). For details, including how to request a quota increase, see Google Cloud’s [Quotas for Anthropic Claude models](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude/quotas) page.

### Billing

Google Cloud invoices you for Claude Models on Google Cloud (Google managed). For prices, see Google Cloud’s [Generative AI pricing](https://cloud.google.com/vertex-ai/generative-ai/pricing#claude-models) page. Prices also depend on the endpoint type. See [Global, multi-region, and regional endpoints](#global-multi-region-and-regional-endpoints).

### Data retention

Google Cloud governs data handling for Claude Models on Google Cloud (Google managed). For details, see [Agent Platform and zero data retention](https://cloud.google.com/vertex-ai/generative-ai/docs/data-governance).

[Covered Models](../../manage-claude/api-and-data-retention.md#model-specific-data-retention-requirements), including Claude Opus 5.6, require 30-day data retention unless you qualify to use them with zero data retention. If you need zero data retention, ask your account team whether you qualify.

To meet the retention requirement for Claude Opus 5.6, turn on data sharing. For another Covered Model, open its page from [Anthropic’s Claude on Google Cloud models](https://docs.cloud.google.com/gemini/platform/models/partner-models/claude) and follow the steps to enable it.

#### Turn on data sharing for Claude Opus 5.6

Requests to Claude Opus 5.6 return a 403 error until you turn on data sharing. The error message includes `requires data sharing`. Projects approved to use the model with zero data retention are exempt.

> [!WARNING]
> Data sharing gives Anthropic access to your prompts to this model and its responses. If you need zero data retention, leave data sharing off and contact your Google Cloud or Anthropic account team.

To turn on data sharing:

1. In Model Garden, consent to the Advanced AI Safety Addendum for your project.

2. On the [Claude Opus 5.6 model card](https://console.cloud.google.com/agent-platform/publishers/anthropic/model-garden/claude-opus-5-6), click **Enable**, answer the questions, and accept the terms. If you have a private offer, accept it in Cloud Marketplace instead and enable the model’s location with the `enableModel` API.

3. For each location that you use, such as `global` or `us`, [send a `setPublisherModelConfig` request](https://docs.cloud.google.com/gemini/platform/models/capabilities/request-response-logging#share-requests-responses-with-maas-partners) for `claude-opus-5-6` with these fields:

   * Set `publisherModelConfig.dataSharingEnabledProvider` to `ANTHROPIC`.
   * Set `updateMask` to `dataSharingEnabledProvider`. Without this field, the request replaces your other settings for the model, such as logging.

VPC Service Controls blocks data sharing by default. If it protects your project, file a support case with Google Cloud to allow data sharing.

### Monitoring and logging

To log prompts and completions for Claude Models on Google Cloud (Google managed), use Agent Platform’s [request-response logging service](https://cloud.google.com/vertex-ai/generative-ai/docs/multimodal/request-response-logging).

Anthropic recommends that you keep at least the last 30 days of logs. The logs help you understand your activity and investigate possible misuse.

> [!NOTE]
> Turning on this service doesn’t give Google or Anthropic any access to your content.

[Data sharing](#turn-on-data-sharing-for-claude-opus-56) is a separate setting. To keep data sharing on when you change logging, set `updateMask` to `loggingConfig` in your `setPublisherModelConfig` request.

## Migrating from Claude Models on Google Cloud (Anthropic managed)

For what changes when you move, see [How the two Google Cloud offerings differ](overview.md#how-the-two-google-cloud-offerings-differ). To move to Claude Models on Google Cloud (Google managed), follow these steps:

**1. Set up access**

Check that your project and the identity that makes the calls meet the requirements in [Before making API calls](#before-making-api-calls).

**2. Install the SDK package**

Install the package that provides the client for Claude Models on Google Cloud (Google managed). See [Install an SDK](#install-an-sdk).

**3. Replace the import and the client**

Change the code that imports and creates your client. Use `AnthropicVertex` (csharp: `AnthropicVertexClient`; go: `vertex.WithGoogleAuth()`; java: `VertexBackend`; php: `Anthropic\Vertex\Client`; ruby: `Anthropic::VertexClient`; rust: `vertex::Client`) in place of `AnthropicGoogleCloud` (csharp: `AnthropicGoogleCloudClient`; go: `googlecloud.NewClient()`; java: `GoogleCloudBackend`; php: `Anthropic\GoogleCloud\Client`; ruby: `Anthropic::GoogleCloudClient`; rust: `google_cloud::Client`). A cURL request needs a new URL, new headers, and a new body. The following code creates the client for Claude Models on Google Cloud (Anthropic managed) that you use today:

**cURL**

```bash
curl "https://claude.googleapis.com/v1/projects/$ANTHROPIC_GOOGLE_CLOUD_PROJECT/locations/global/workspaces/$ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID/invoke/v1/messages" \
  -H "Authorization: Bearer $(gcloud auth application-default print-access-token)" \
  -H "content-type: application/json" \
  -H "anthropic-version: 2026-10-21" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 1024,
    "messages": [
      {"role": "user", "content": "Hello, Claude"}
    ]
  }'
```

**CLI**

```bash
ant messages create \
  --model claude-opus-5-6 \
  --max-tokens 1024 \
  --message '{role: user, content: "Hello, Claude"}'
```

**Python**

```python
from anthropic import AnthropicGoogleCloud

client = AnthropicGoogleCloud()
```

**TypeScript**

```typescript
import { AnthropicGoogleCloud } from "@anthropic-ai/google-cloud-sdk";

const client = new AnthropicGoogleCloud();
```

**C#**

```csharp
using Anthropic.GoogleCloud;

var client = new AnthropicGoogleCloudClient();
```

**Go**

```go
import (
	"context"

	"github.com/anthropics/anthropic-sdk-go/v2/googlecloud"
)

func main() {
	client, err := googlecloud.NewClient(context.Background(), googlecloud.ClientConfig{})
	if err != nil {
		panic(err)
	}
	// ...
}
```

**Java**

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import com.anthropic.googlecloud.backends.GoogleCloudBackend;

void main() {
    AnthropicClient client = AnthropicOkHttpClient.builder()
        .backend(GoogleCloudBackend.fromEnv())
        .build();
}
```

**PHP**

```php
use Anthropic\GoogleCloud\Client;

$client = new Client();
```

**Ruby**

```ruby
require "anthropic"

client = Anthropic::GoogleCloudClient.new
```

**Rust**

```rust
use anthropic::platforms::google_cloud;

let client = google_cloud::Client::from_env()?;
```

The following code creates the client for Claude Models on Google Cloud (Google managed). It uses the global endpoint. For the other endpoint types, see [Global, multi-region, and regional endpoints](#global-multi-region-and-regional-endpoints).

**cURL**

```bash
curl https://aiplatform.googleapis.com/v1/projects/MY_PROJECT_ID/locations/global/publishers/anthropic/models/claude-opus-5-6:rawPredict \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json" \
  -d '{
    "anthropic_version": "2026-10-21",
    "messages": [{"role": "user", "content": "Hey Claude!"}],
    "max_tokens": 1024
  }'
```

**CLI**

The `ant` CLI doesn’t support Claude Models on Google Cloud (Google managed). Use cURL or an SDK instead.

**Python**

```python
from anthropic import AnthropicVertex

project_id = "MY_PROJECT_ID"
region = "global"

client = AnthropicVertex(project_id=project_id, region=region)
```

**TypeScript**

```typescript
import { AnthropicVertex } from "@anthropic-ai/vertex-sdk";

const projectId = "MY_PROJECT_ID";
const region = "global";

const client = new AnthropicVertex({
  projectId,
  region
});
```

**C#**

```csharp
using Anthropic.Vertex;

var projectId = "MY_PROJECT_ID";
var region = "global";

var client = new AnthropicVertexClient(new AnthropicVertexCredentials(region, projectId));
```

**Go**

```go
import (
	"context"

	"github.com/anthropics/anthropic-sdk-go/v2"
	"github.com/anthropics/anthropic-sdk-go/v2/vertex"
)

func main() {
	// Uses Application Default Credentials. Arguments: context, region, project ID.
	client := anthropic.NewClient(
		vertex.WithGoogleAuth(context.Background(), "global", "MY_PROJECT_ID"),
	)
	// ...
}
```

**Java**

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import com.anthropic.vertex.backends.VertexBackend;
import com.google.auth.oauth2.GoogleCredentials;

void main() throws Exception {
    AnthropicClient client = AnthropicOkHttpClient.builder()
        .backend(
            VertexBackend.builder()
                .googleCredentials(GoogleCredentials.getApplicationDefault())
                .region("global")
                .project("MY_PROJECT_ID")
                .build()
        )
        .build();
}
```

**PHP**

```php
use Anthropic\Vertex\Client;

$client = Client::fromEnvironment(
    region: 'global',
    projectId: 'MY_PROJECT_ID',
);
```

**Ruby**

```ruby
require "anthropic"

client = Anthropic::VertexClient.new(
  region: "global",
  project_id: "MY_PROJECT_ID"
)
```

**Rust**

```rust
use anthropic::platforms::vertex;

let client = vertex::ClientBuilder::from_env()
    .region("global")
    .project("MY_PROJECT_ID")
    .build()?;
```

This code passes your project ID and a region when it creates the client. Replace `MY_PROJECT_ID` with your project ID. The Messages API calls that you make with the client stay as they are. The exceptions are the model IDs and features in the next step.

**4. Check model IDs and features**

* **Model IDs:** If you use a model earlier than Claude 4.6, replace the hyphen before the snapshot date in its ID with `@`. For example, `claude-haiku-4-5-20251001` becomes `claude-haiku-4-5@20251001`. For the models and their IDs, see [API model IDs](#api-model-ids).
* **Features:** Check that the features your code uses aren’t listed in [Features not supported](#features-not-supported).

**5. Run a test request**

Run the request in [Making requests](#making-requests) to check that your setup works. Then run your own code. Before you move production traffic, read about [rate limits for Claude Models on Google Cloud (Google managed)](#rate-limits).

## Next steps

- [Features overview](../overview.md): Explore Claude’s features.
- [Anthropic Claude models on Agent Platform](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude): Check which Claude models each region offers, and their retirement dates.
- [Agent Platform documentation](https://cloud.google.com/vertex-ai/docs): Read Google Cloud’s Agent Platform documentation.
- [Global endpoint for Claude models](https://cloud.google.com/blog/products/ai-machine-learning/global-endpoint-for-claude-models-generally-available-on-vertex-ai): Read Google Cloud’s blog post about the global endpoint for Claude models.
