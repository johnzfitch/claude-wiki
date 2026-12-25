---
title: "Get started with Claude"
source_url: https://platform.claude.com/docs/en/get-started
description: "Make your first call to the Claude API from your terminal or your own code."
updated: 2026-12-06
---

# Get started with Claude

By the end of this quickstart, you’ll have sent Claude a question and gotten its answer. You create a Claude Console account and sign in with the `ant` CLI or create an API key. Then, you make one request with cURL, the `ant` CLI, or a short program that uses an Anthropic SDK.

## Before you begin

**1. Create a Claude Console account**

[Sign up](home.md) for a Claude Console account, or sign in to the one you have.

**2. Choose how to authenticate**

Signing in with the CLI is recommended for local development.

For code that runs in CI or on a server with an identity provider, set up [Workload Identity Federation](manage-claude/workload-identity-federation.md) instead. For other ways to authenticate, see [Authentication](manage-claude/authentication.md).

Follow the steps for one of the following options.

**CLI**

**3. Install the CLI**

**curl (macOS, Linux, WSL)**

```bash
curl -fsSL https://platform.claude.com/install/ant.sh | sh
```

**Homebrew (macOS)**

```bash
brew install anthropics/tap/ant
```

**go install**

You can also install the CLI from source with `go install`, which requires Go 1.26.11 or later.

```bash
go install github.com/anthropics/anthropic-cli/v2/cmd/ant@latest
```

`go install` places the binary in `$(go env GOPATH)/bin`. Add that directory to your `PATH` if it isn’t already there:

```bash
export PATH="$PATH:$(go env GOPATH)/bin"
```

On Windows, you can install the CLI inside [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/windows/wsl/install) with the curl command. If you sign in with the CLI inside WSL, also run your code there so that it finds your sign-in.

**4. Sign in**

**CLI**

```bash
ant auth login
```

Your browser opens. The first time you sign in, select an organization if you belong to more than one, and then a workspace.

After you sign in, the SDK and the CLI use your credentials automatically unless `ANTHROPIC_API_KEY` is set (see [Which credential is used](manage-claude/authentication.md#which-credential-is-used)).

**API key**

**3. Create an API key**

Create an API key by following the steps in [Get your Claude API key](get-api-key.md#create-a-developer-api-key).

**4. Set the environment variable**

Set the key as an environment variable for your current shell session:

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
```

The SDK and the CLI read `ANTHROPIC_API_KEY` automatically. To set it for every new shell or on Windows, see [API key](cli-sdks-libraries/cli/authentication.md#api-key) on the CLI authentication options page.

## Call the API

**cURL**

**5. Make your first API call**

**CLI**

Send a `POST` request to the Messages API, with [the access token from your CLI sign-in](cli-sdks-libraries/cli/scripting.md#authenticate-curl-requests-with-cli-credentials) as a bearer token:

**cURL**

```bash
curl https://api.anthropic.com/v1/messages \
  -H "content-type: application/json" \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 1000,
    "messages": [
      {
        "role": "user",
        "content": "What should I search for to find the latest developments in renewable energy?"
      }
    ]
  }'
```

**API key**

Send a `POST` request to the Messages API:

**cURL**

```bash
curl https://api.anthropic.com/v1/messages \
  -H "content-type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 1000,
    "messages": [
      {
        "role": "user",
        "content": "What should I search for to find the latest developments in renewable energy?"
      }
    ]
  }'
```

Claude returns a JSON response containing the assistant’s message:

**Output**

```json
{
  "model": "claude-opus-5-6",
  "id": "msg_013mHbppMPd2PrVJzGMZPt2D",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "Here are some effective search strategies to find the latest developments in renewable energy:\n\n## General Search Terms\n- \"Renewable energy news 2025\"\n- ..."
    }
  ],
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "stop_details": null,
  "usage": {
    "input_tokens": 21,
    "output_tokens": 305
  }
}
```

**CLI**

**5. Make your first API call**

**API key**

If you chose API key earlier, install the CLI first:

**CLI > curl (macOS, Linux, WSL)**

```bash
curl -fsSL https://platform.claude.com/install/ant.sh | sh
```

**CLI > Homebrew (macOS)**

```bash
brew install anthropics/tap/ant
```

**CLI > go install**

You can also install the CLI from source with `go install`, which requires Go 1.26.11 or later.

```bash
go install github.com/anthropics/anthropic-cli/v2/cmd/ant@latest
```

`go install` places the binary in `$(go env GOPATH)/bin`. Add that directory to your `PATH` if it isn’t already there:

```bash
export PATH="$PATH:$(go env GOPATH)/bin"
```

On Windows, you can install the CLI inside [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/windows/wsl/install) with the curl command. If you sign in with the CLI inside WSL, also run your code there so that it finds your sign-in.

Run `ant messages create` from your terminal:

**CLI**

```bash
ant messages create \
  --model claude-opus-5-6 \
  --max-tokens 1000 \
  --message '{
    role: user,
    content: "What should I search for to find the latest developments in renewable energy?"
  }'
```

The CLI prints the JSON response:

**Output**

```json
{
  "model": "claude-opus-5-6",
  "id": "msg_01N1ycuCkM5Mzd7WhTU4fwST",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "Here are some effective search strategies to find the latest developments in renewable energy:\n\n## General Search Terms\n- \"Renewable energy news 2025\"\n- ..."
    }
  ],
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "stop_details": null,
  "usage": { "input_tokens": 21, "output_tokens": 305 }
}
```

**Python**

**5. Create a project and install the SDK**

```bash
mkdir claude-quickstart && cd claude-quickstart
python3 -m venv .venv && source .venv/bin/activate
pip install anthropic
```

**6. Create your code**

Create a file called `quickstart.py`:

**Python**

```python
import anthropic

client = anthropic.Anthropic()

message = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=1000,
    messages=[
        {
            "role": "user",
            "content": "What should I search for to find the latest developments in renewable energy?",
        }
    ],
)

for block in message.content:
    if block.type == "text":
        print(block.text)
```

**7. Run your code**

```bash
python quickstart.py
```

**Output**

```text
Here are some effective search strategies to find the latest developments in renewable energy:

## General Search Terms
- "Renewable energy news 2025"
- ...
```

**TypeScript**

**5. Create a project and install the SDK**

```bash
mkdir claude-quickstart && cd claude-quickstart
npm init -y
npm pkg set type=module
npm install @anthropic-ai/sdk
```

**6. Create your code**

Create a file called `quickstart.ts`:

**TypeScript**

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const message = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1000,
  messages: [
    {
      role: "user",
      content: "What should I search for to find the latest developments in renewable energy?"
    }
  ]
});

for (const block of message.content) {
  if (block.type === "text") {
    console.log(block.text);
  }
}
```

**7. Run your code**

```bash
npx tsx quickstart.ts
```

**Output**

```text
Here are some effective search strategies to find the latest developments in renewable energy:

## General Search Terms
- "Renewable energy news 2025"
- ...
```

**C#**

**5. Create a project and install the SDK**

Create a new console project and add the Anthropic package:

```bash
dotnet new console -n ClaudeQuickstart
cd ClaudeQuickstart
dotnet add package Anthropic
```

**6. Create your code**

Replace the contents of `Program.cs`:

**C#**

```csharp
using Anthropic;
using Anthropic.Models.Messages;

var client = new AnthropicClient();

var message = await client.Messages.Create(new MessageCreateParams
{
    Model = Model.ClaudeOpus5_6,
    MaxTokens = 1000,
    Messages =
    [
        new UserMessageParam
        {
            Content = "What should I search for to find the latest developments in renewable energy?",
        },
    ],
});

foreach (var block in message.Content)
{
    if (block.TryPickText(out var textBlock))
    {
        Console.WriteLine(textBlock.Text);
    }
}
```

**7. Run your code**

```bash
dotnet run
```

**Output**

```text
Here are some effective search strategies to find the latest developments in renewable energy:

## General Search Terms
- "Renewable energy news 2025"
- ...
```

**Go**

**5. Create a project and install the SDK**

Create a new module and add the Anthropic SDK:

```bash
mkdir claude-quickstart && cd claude-quickstart
go mod init claude-quickstart
go get github.com/anthropics/anthropic-sdk-go/v2
```

**6. Create your code**

Create a file called `main.go`:

**Go**

```go
package main

import (
	"context"
	"fmt"
	"log"

	"github.com/anthropics/anthropic-sdk-go/v2"
)

func main() {
	client := anthropic.NewClient()

	message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
		Model:     anthropic.ModelClaudeOpus5_6,
		MaxTokens: 1000,
		Messages: []anthropic.MessageParam{
			anthropic.NewUserMessage(anthropic.NewTextBlock("What should I search for to find the latest developments in renewable energy?")),
		},
	})
	if err != nil {
		log.Fatal(err)
	}

	for _, block := range message.Content {
		if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
			fmt.Println(textBlock.Text)
		}
	}
}
```

**7. Run your code**

```bash
go run .
```

**Output**

```text
Here are some effective search strategies to find the latest developments in renewable energy:

## General Search Terms
- "Renewable energy news 2025"
- ...
```

**Java**

**5. Set up your project**

You need a JDK (25 or later) and either [Gradle](https://gradle.org/install/) or [Maven](https://maven.apache.org/install.html) on your `PATH`. Create a directory for your project with a Java source directory inside it:

```bash
mkdir -p claude-quickstart/src/main/java && cd claude-quickstart
```

Then add a build file. Find the current SDK version on [Maven Central](https://central.sonatype.com/artifact/com.anthropic/anthropic-java).

**Java > Gradle**

Save this as `build.gradle.kts`:

```kotlin
plugins {
    application
}

repositories {
    mavenCentral()
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(25)
    }
}

dependencies {
    implementation("com.anthropic:anthropic-java:3.27.0")
}

application {
    mainClass = "QuickStart"
}
```

**Java > Maven**

Save this as `pom.xml`:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.example</groupId>
  <artifactId>quickstart</artifactId>
  <version>1.0-SNAPSHOT</version>
  <properties>
    <maven.compiler.release>25</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>
  <dependencies>
    <dependency>
      <groupId>com.anthropic</groupId>
      <artifactId>anthropic-java</artifactId>
      <version>3.27.0</version>
    </dependency>
  </dependencies>
</project>
```

**6. Create your code**

Save this as `QuickStart.java` in your project’s Java source directory (usually `src/main/java/`):

**Java**

```java
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import com.anthropic.models.messages.Message;
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.Model;

static void main() {
    var client = AnthropicOkHttpClient.fromEnv();

    var params = MessageCreateParams.builder()
        .model(Model.CLAUDE_OPUS_5_6)
        .maxTokens(1000)
        .addUserMessage(
            "What should I search for to find the latest developments in renewable energy?"
        )
        .build();

    Message message = client.messages().create(params);
    for (var block : message.content()) {
        block.text().ifPresent(textBlock -> IO.println(textBlock.text()));
    }
}
```

**7. Run your code**

**Java > Gradle**

```bash
gradle run
```

**Java > Maven**

```bash
mvn compile exec:java -Dexec.mainClass=QuickStart
```

**Output**

```text
Here are some effective search strategies to find the latest developments in renewable energy:

## General Search Terms
- "Renewable energy news 2025"
- ...
```

**PHP**

**5. Create a project and install the SDK**

```bash
mkdir claude-quickstart && cd claude-quickstart
composer require "anthropic-ai/sdk" "guzzlehttp/guzzle:^7"
```

**6. Create your code**

Create a file called `quickstart.php`:

**PHP**

```php
<?php
require 'vendor/autoload.php';

use Anthropic\Client;
use Anthropic\Messages\Model;
use Anthropic\Messages\TextBlock;

$client = new Client();

$message = $client->messages->create(
    model: Model::CLAUDE_OPUS_5_6,
    maxTokens: 1000,
    messages: [
        [
            'role' => 'user',
            'content' => 'What should I search for to find the latest developments in renewable energy?',
        ],
    ],
);

foreach ($message->content as $block) {
    if ($block instanceof TextBlock) {
        echo $block->text . PHP_EOL;
    }
}
```

**7. Run your code**

```bash
php quickstart.php
```

**Output**

```text
Here are some effective search strategies to find the latest developments in renewable energy:

## General Search Terms
- "Renewable energy news 2025"
- ...
```

**Ruby**

**5. Create a project and install the SDK**

```bash
mkdir claude-quickstart && cd claude-quickstart
bundle init
bundle add anthropic
```

**6. Create your code**

Create a file called `quickstart.rb`:

**Ruby**

```ruby
require "anthropic"

client = Anthropic::Client.new

message = client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 1000,
  messages: [
    {
      role: "user",
      content: "What should I search for to find the latest developments in renewable energy?"
    }
  ]
)

message.content.each do |block|
  puts block.text if block.is_a?(Anthropic::Models::TextBlock)
end
```

**7. Run your code**

```bash
bundle exec ruby quickstart.rb
```

**Output**

```text
Here are some effective search strategies to find the latest developments in renewable energy:

## General Search Terms
- "Renewable energy news 2025"
- ...
```

**Rust**

**5. Create a project and install the SDK**

```bash
cargo new claude-quickstart && cd claude-quickstart
cargo add anthropic
cargo add tokio --features macros,rt-multi-thread
```

**6. Create your code**

Replace the contents of `src/main.rs`:

**Rust**

```rust
use anthropic::{
    Client,
    types::messages::{MessageCreateParams, MessageParam, Model},
};

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;

    let question = MessageParam::user(
        "What should I search for to find the latest developments in renewable energy?",
    );
    let params = MessageCreateParams::builder()
        .model(Model::ClaudeOpus5_6)
        .max_tokens(1000)
        .messages([question])
        .build();
    let message = client.messages().create(params).await?;

    println!("{}", message.text());
    Ok(())
}
```

**7. Run your code**

```bash
cargo run
```

**Output**

```text
Here are some effective search strategies to find the latest developments in renewable energy:

## General Search Terms
- "Renewable energy news 2025"
- ...
```

## Next steps

You made your first API call. Next, learn the Messages API patterns you’ll use in every Claude integration.

- [Using the Messages API](build-with-claude/working-with-messages.md): Learn multi-turn conversations, system prompts, stop reasons, and other core patterns.

Once you’re comfortable with the basics, explore further:

- [Models overview](models/overview.md): Compare Claude models by capability and cost.
- [Features overview](build-with-claude/overview.md): Browse all Claude capabilities: tools, context management, structured outputs, and more.
- [Client SDKs](cli-sdks-libraries/overview.md): Reference documentation for Python, TypeScript, C#, and other client libraries.
- [Authentication](manage-claude/authentication.md): Compare CLI sign-in, Workload Identity Federation, App Attest, and API keys.
