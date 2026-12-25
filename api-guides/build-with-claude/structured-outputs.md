---
title: "Structured outputs"
source_url: https://platform.claude.com/docs/en/build-with-claude/structured-outputs
description: "Get responses from Claude as JSON that follows your schema."
updated: 2026-12-06
---

# Structured outputs

If your code parses Claude’s answer, one missing field can break the step that comes next. Structured outputs make Claude’s responses follow a specific schema, so your code can parse them. They include two features: JSON outputs (`output_config.format`), which set the format of Claude’s response, and strict tool use. This page covers JSON outputs.

## When to use structured outputs

Use structured outputs when you:

* Need to [extract data](structured-outputs/extract-data.md) from text or images
* Want content [sorted into categories](structured-outputs/classify-content.md)
* Generate structured reports or [format API responses](structured-outputs/format-api-responses.md)
* Get invalid JSON, missing fields, inconsistent types, or other schema violations, even with careful prompting

If invalid tool inputs break your application, use [strict tool use](../agents-and-tools/tool-use/strict-tool-use.md) (`strict: true`) to guarantee schema validation on tool names and inputs. You can use JSON outputs and strict tool use independently or together in the same request. With both, Claude might call the tool first (a `tool_use` block) or respond with the JSON (a `text` block), so check each block’s type.

If you use Claude 5.5 or an earlier model, see [Structured outputs on Claude 5.5 and earlier](structured-outputs/earlier-models.md).

## How structured outputs work

To pull a name and an email address out of a sales email, you describe those two fields, and Claude’s answer is JSON with those fields. You describe the structure as a JSON schema or as a type in your language, and send it with the request. Claude returns JSON that follows your schema in the response’s text content block.

In rare cases, a response might not match your schema. On models later than Claude 5.5, a stop reason can tell you when. To learn more, see [Troubleshooting structured outputs](structured-outputs/troubleshooting.md#the-stop-reason-is-schema_enforcement_failed).

The response schema applies only to Claude’s direct output, not to tool calls, tool results, or [thinking](thinking.md). Claude can think freely and still produce structured output in the final response.

## Basic usage

Send your schema in `output_config.format` with `type: "json_schema"`, and read the JSON from the response. SDK helpers set this field for you and parse the response into your type.

**cURL**

This request sends the access token from your [CLI sign-in](../manage-claude/authentication.md#sign-in-with-the-cli). A workload, such as a CI job, uses a token from [Workload Identity Federation](../manage-claude/workload-identity-federation.md#authenticate-from-your-workload) instead. If you have a Developer API key, [send the key in place of the token](../manage-claude/api-keys.md#run-the-docs-samples-with-a-key).

```bash
curl https://api.anthropic.com/v1/messages \
  -H "content-type: application/json" \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 1024,
    "messages": [
      {
        "role": "user",
        "content": "Extract the key information from this email: John Smith (john@example.com) is interested in our Enterprise plan and wants to schedule a demo for next Tuesday at 2pm."
      }
    ],
    "output_config": {
      "format": {
        "type": "json_schema",
        "schema": {
          "type": "object",
          "properties": {
            "name": {"type": "string"},
            "email": {"type": "string"},
            "plan_interest": {"type": "string"},
            "demo_requested": {"type": "boolean"}
          },
          "required": ["name", "email", "plan_interest", "demo_requested"],
          "additionalProperties": false
        }
      }
    }
  }'
```

Claude returns JSON like this in the response’s text content block:

**Output**

```json
{
  "name": "John Smith",
  "email": "john@example.com",
  "plan_interest": "Enterprise",
  "demo_requested": true
}
```

**CLI**

```bash
ant messages create <<'YAML'
model: claude-opus-5-6
max_tokens: 1024
messages:
  - role: user
    content: >-
      Extract the key information from this email: John Smith
      (john@example.com) is interested in our Enterprise plan and wants
      to schedule a demo for next Tuesday at 2pm.
output_config:
  format:
    type: json_schema
    schema:
      type: object
      properties:
        name: {type: string}
        email: {type: string}
        plan_interest: {type: string}
        demo_requested: {type: boolean}
      required: [name, email, plan_interest, demo_requested]
      additionalProperties: false
YAML
```

Claude returns JSON like this in the response’s text content block:

**Output**

```json
{
  "name": "John Smith",
  "email": "john@example.com",
  "plan_interest": "Enterprise",
  "demo_requested": true
}
```

**Python**

```python
from pydantic import BaseModel
# ...


class ContactInfo(BaseModel):
    name: str
    email: str
    plan_interest: str
    demo_requested: bool


client = Anthropic()

response = client.messages.parse(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": (
                "Extract the key information from this email: "
                "John Smith (john@example.com) is interested in our Enterprise plan "
                "and wants to schedule a demo for next Tuesday at 2pm."
            ),
        }
    ],
    output_format=ContactInfo,
)

print(response.parsed_output)
```

Pass a [Pydantic](https://docs.pydantic.dev/) model to `client.messages.parse()`, the recommended method, as `output_format`. The SDK transforms the model’s schema, sends it as `output_config.format`, validates the response, and returns the parsed model in `parsed_output`.

The previous example outputs:

**Output**

```text
name='John Smith' email='john@example.com' plan_interest='Enterprise' demo_requested=True
```

**TypeScript**

```typescript
import { z } from "zod";
import { zodOutputFormat } from "@anthropic-ai/sdk/helpers/zod";

const ContactInfoSchema = z.object({
  name: z.string(),
  email: z.string(),
  plan_interest: z.string(),
  demo_requested: z.boolean()
});

const client = new Anthropic();

const response = await client.messages.parse({
  model: "claude-opus-5-6",
  max_tokens: 1024,
  messages: [
    {
      role: "user",
      content:
        "Extract the key information from this email: " +
        "John Smith (john@example.com) is interested in our Enterprise plan " +
        "and wants to schedule a demo for next Tuesday at 2pm."
    }
  ],
  output_config: { format: zodOutputFormat(ContactInfoSchema) }
});

// Automatically parsed and validated
console.log(response.parsed_output);
```

Wrap a [Zod](https://zod.dev/) schema in `zodOutputFormat()` and pass it to `client.messages.parse()` as `output_config.format`. `zodOutputFormat()` transforms the schema, and `parse()` validates the response and returns the parsed result in `parsed_output`, typed to match the schema.

The previous example outputs:

**Output**

```text
{
  name: 'John Smith',
  email: 'john@example.com',
  plan_interest: 'Enterprise',
  demo_requested: true
}
```

**C#**

```csharp
using Anthropic;
using Anthropic.Models.Messages;
using Anthropic.Services;

var client = new AnthropicClient();

var response = await client.Messages.Create<ContactInfo>(new MessageCreateParams
{
    Model = Model.ClaudeOpus5_6,
    MaxTokens = 1024,
    Messages = [
        new UserMessageParam
        {
            Content = "Extract the key information from this email: "
                + "John Smith (john@example.com) is interested in our Enterprise plan "
                + "and wants to schedule a demo for next Tuesday at 2pm."
        }
    ],
});

if (response.Content.Select(block => block.Parsed()).OfType<ContactInfo>().FirstOrDefault() is { } contact)
{
    Console.WriteLine(contact);
}

public record ContactInfo
{
    public string Name { get; set; } = "";
    public string Email { get; set; } = "";
    public string PlanInterest { get; set; } = "";
    public bool DemoRequested { get; set; }
}
```

Pass a plain C# class or record to the generic `Create<T>()` overload. The SDK derives a JSON schema from the type, transforms it, and parses each text block back into it.

The previous example outputs:

**Output**

```text
ContactInfo { Name = John Smith, Email = john@example.com, PlanInterest = Enterprise, DemoRequested = True }
```

**Go**

```go
type ContactInfo struct {
	Name          string `json:"name"`
	Email         string `json:"email"`
	PlanInterest  string `json:"plan_interest"`
	DemoRequested bool   `json:"demo_requested"`
}

func main() {
	client := anthropic.NewClient()

	var contact ContactInfo
	_, err := client.Beta.Messages.New(context.Background(), anthropic.BetaMessageNewParams{
		Model:     anthropic.ModelClaudeOpus5_6,
		MaxTokens: 1024,
		Messages: []anthropic.BetaMessageParam{
			anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(
				"Extract the key information from this email: " +
					"John Smith (john@example.com) is interested in our Enterprise plan " +
					"and wants to schedule a demo for next Tuesday at 2pm.",
			)),
		},
		OutputConfig: anthropic.BetaOutputConfigParam{
			Format: anthropic.BetaJSONOutputFormatParam{Schema: &contact},
		},
	})
	if err != nil {
		panic(err)
	}

	fmt.Printf("%#v\n", contact)
}
```

The SDK generates and transforms the JSON schema from the struct and unmarshals the response into it. Passing a struct as the schema is in beta in Go, so this example uses `client.Beta.Messages.New`. To use the stable `client.Messages.New`, pass a [raw JSON schema](structured-outputs/raw-json-schema.md).

The previous example outputs:

**Output**

```text
main.ContactInfo{Name:"John Smith", Email:"john@example.com", PlanInterest:"Enterprise", DemoRequested:true}
```

**Java**

```java
static class ContactInfo {
    public String name;
    public String email;
    public String plan_interest;
    public boolean demo_requested;
}

void main() throws Exception {
    AnthropicClient client = AnthropicOkHttpClient.fromEnv();

    StructuredMessageCreateParams<ContactInfo> params = MessageCreateParams.builder()
        .model(Model.CLAUDE_OPUS_5_6)
        .maxTokens(1024)
        .addUserMessage("Extract the key information from this email: "
            + "John Smith (john@example.com) is interested in our Enterprise plan "
            + "and wants to schedule a demo for next Tuesday at 2pm.")
        .outputConfig(ContactInfo.class)
        .build();

    StructuredMessage<ContactInfo> response = client.messages().create(params);
    ContactInfo contact = response.content().stream()
        .flatMap(block -> block.text().stream())
        .findFirst().orElseThrow().text();
    IO.println(new ObjectMapper().writeValueAsString(contact));
}
```

When you pass a Java class to `outputConfig()`, the SDK derives a JSON schema from it and validates the schema. The builder then produces a `StructuredMessageCreateParams<T>`. Rather than transforming the schema, the SDK’s local validation rejects [constraints not supported by the API](structured-outputs/schema-rules.md#json-schema-limitations). Read the parsed result with `response.content().stream().flatMap(block -> block.text().stream()).findFirst().orElseThrow().text()`.

The previous example outputs:

**Output**

```json
{"name":"John Smith","email":"john@example.com","plan_interest":"Enterprise","demo_requested":true}
```

Declare your schema classes as top-level classes or `static` nested classes. For the reason and for more options, see [Java SDK helpers](structured-outputs/sdk-helpers.md#java).

**PHP**

```php
use Anthropic\Lib\Concerns\StructuredOutputModelTrait;
use Anthropic\Lib\Contracts\StructuredOutputModel;

$client = new Client();

class ContactInfo implements StructuredOutputModel
{
    use StructuredOutputModelTrait;

    public string $name;
    public string $email;
    public string $plan_interest;
    public bool $demo_requested;
}

$message = $client->messages->create(
    maxTokens: 1024,
    messages: [
        [
            'role' => 'user',
            'content' => 'Extract the key information from this email: '
                . 'John Smith (john@example.com) is interested in our Enterprise plan '
                . 'and wants to schedule a demo for next Tuesday at 2pm.',
        ],
    ],
    model: 'claude-opus-5-6',
    outputConfig: ['format' => ContactInfo::class],
);

$contact = $message->parsedOutput();
if ($contact instanceof ContactInfo) {
    var_dump($contact);
}
```

Define a class that implements `StructuredOutputModel` and uses `StructuredOutputModelTrait`, and pass its name in `outputConfig: ['format' => MyClass::class]`. The SDK derives a JSON schema from the class’s PHP 8 property types, transforms it, and returns a typed instance from `$message->parsedOutput()`.

`parsedOutput()` returns your model instance on success, or `null` (or an error array) if parsing fails. Use `instanceof` to narrow the type before accessing fields.

The previous example outputs:

**Output**

```text
object(ContactInfo)#42 (4) {
  ["name"]=>
  string(10) "John Smith"
  ["email"]=>
  string(16) "john@example.com"
  ["plan_interest"]=>
  string(10) "Enterprise"
  ["demo_requested"]=>
  bool(true)
}
```

For type mapping and constraints, see [PHP SDK helpers](structured-outputs/sdk-helpers.md#php).

**Ruby**

```ruby
client = Anthropic::Client.new

class ContactInfo < Anthropic::BaseModel
  required :name, String
  required :email, String
  required :plan_interest, String
  required :demo_requested, Anthropic::Boolean
end

message = client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 1024,
  messages: [{
    role: "user",
    content: "Extract the key information from this email: " \
      "John Smith (john@example.com) is interested in our Enterprise plan " \
      "and wants to schedule a demo for next Tuesday at 2pm."
  }],
  output_config: { format: ContactInfo }
)

contact = message.parsed_output
puts contact
```

Define a class that extends `Anthropic::BaseModel` and pass it to `messages.create()` as `output_config: { format: Model }`. The SDK derives a JSON schema from the class, transforms it, and assigns the parsed result to the response’s `parsed_output` attribute as a typed Ruby object.

The previous example outputs:

**Output**

```text
{name: "John Smith", email: "john@example.com", plan_interest: "Enterprise", demo_requested: true}
```

For typed arrays, enums, and unions, see [Ruby SDK helpers](structured-outputs/sdk-helpers.md#ruby).

**Rust**

```rust
// cargo add anthropic schemars serde --features anthropic/schemars,serde/derive
use anthropic::{
    Client,
    types::messages::{MessageCreateParams, MessageParam, Model},
};
use schemars::JsonSchema;
use serde::Deserialize;

#[derive(Debug, Deserialize, JsonSchema)]
struct ContactInfo {
    name: String,
    email: String,
    plan_interest: String,
    demo_requested: bool,
}

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;

    let prompt = "Extract the key information from this email: \
        John Smith (john@example.com) is interested in our Enterprise plan \
        and wants to schedule a demo for next Tuesday at 2pm.";
    let question = MessageParam::user(prompt);
    let params = MessageCreateParams::builder()
        .model(Model::ClaudeOpus5_6)
        .max_tokens(1024)
        .messages([question])
        .build();
    let response = client.messages().parse::<ContactInfo>(params).await?;
    println!("{:?}", response.parsed_output?);
    Ok(())
}
```

Derive `Deserialize` and `JsonSchema` (from the [`schemars` crate](https://docs.rs/schemars)) for your type, and name it in `parse()`. The SDK transforms the type’s schema, sends it as `output_config.format`, and returns the deserialized value in `parsed_output`.

The previous example outputs:

**Output**

```text
ContactInfo { name: "John Smith", email: "john@example.com", plan_interest: "Enterprise", demo_requested: true }
```

List every key of an object in your schema, because a map, dictionary, or record type lists no keys for Claude to fill. For what to use when you don’t know the keys, see [Objects with arbitrary keys](structured-outputs/schema-rules.md#objects-with-arbitrary-keys) in Structured outputs schema rules.

## Considerations

* **Stop reasons:** Check the [stop reason](handling-stop-reasons.md) before you parse. A refusal or the token limit can end a response early.
* **Unenforced values:** The API doesn’t enforce [string lengths](structured-outputs/schema-rules.md#unsupported-features) or [some nonstandard keywords](structured-outputs/schema-rules.md#nonstandard-keywords). Check these values in your code. The same applies to strict tool inputs.
* **Server tools:** With [server tools](../agents-and-tools/tool-use/server-tools.md), read the JSON from the last `text` block. An earlier block can hold JSON or text that Claude wrote around a tool call, such as a web search. The Python and TypeScript parse helpers read the first `text` block, so call `client.messages.create()` for these requests.
* **Schema support:** Structured outputs support standard JSON Schema, subject to the [JSON Schema limitations](structured-outputs/schema-rules.md#json-schema-limitations) and [complexity limits](structured-outputs/schema-rules.md#schema-complexity-limits).
* **Latency:** The API [compiles a JSON output schema](structured-outputs/schema-rules.md#schema-compilation) before Claude runs, which can add latency for a large schema.
* **Token costs:** Claude automatically receives an additional system prompt that explains the output format. It raises your input token count slightly, and costs tokens like any other system prompt. For token rates, see [Pricing](../about-claude/pricing.md).
* **Billing:** You might be billed in the [rare case when Claude isn’t able to match your schema](structured-outputs/troubleshooting.md#the-stop-reason-is-schema_enforcement_failed).
* **Prompt caching:** Changing `output_config.format` invalidates any [prompt cache](prompt-caching.md) for that conversation thread.

## Streaming structured outputs

Structured outputs stream in pieces whose size might change. During a long pause, the API sends [`ping` events](streaming.md#ping-events). They can be 30 seconds apart, so set idle timeouts higher than that.

* **JSON outputs** arrive one key and value at a time. After its first 200 bytes, a long string value usually arrives word by word.
* **Strict tool inputs** can arrive all at once at the end of the call or one parameter at a time. See [Streaming strict tool calls](../agents-and-tools/tool-use/strict-tool-use.md#streaming-strict-tool-calls).

In JSON outputs, the following values can arrive all at once:

* A list of strings or numbers
* A string with `enum`, `const`, `format`, or `pattern`
* Any long string on Claude Models on Google Cloud (Google managed) or Amazon Bedrock

Check the stop reason in the `message_delta` event before you use the output.

## Feature compatibility

Structured outputs work with these features:

* **[Batch processing](batch-processing.md):** Process structured outputs at scale with a 50 percent discount
* **[Token counting](token-counting.md):** Count tokens without compiling the schema
* **[Streaming](streaming.md):** Receive structured outputs in pieces (see [Streaming structured outputs](#streaming-structured-outputs))

JSON outputs are incompatible with these features:

* **[Citations](citations.md):** Citations require interleaving citation blocks with text, which conflicts with strict JSON schema constraints. The API returns a 400 error if you enable citations with `output_config.format`. With web search, the request succeeds, but the JSON carries no citations. To extract structured data with a citation for each value, see [Get structured data with citations](citations.md#get-structured-data-with-citations).
* **Message prefilling:** You can’t prefill Claude’s response in a request that uses JSON outputs.

## Migrate from the beta

Move your schema from the API’s `output_format` field to `output_config.format`, which doesn’t require a beta header. The `output_format` field is deprecated. To use it anyway, add the `structured-outputs-2025-11-13` beta header. Without that header, the API returns a 400 error.

In the Python SDK (v1.0 and later), a schema dictionary passed as `output_format={...}` raises a `TypeError`. Use `output_config` instead. A Pydantic model passed as `output_format=Model` to `parse()` or `stream()` works with no change and no beta header, because the SDK sends it as `output_config`. For a full `output_config.format` request, see [Using a raw JSON schema for structured outputs](structured-outputs/raw-json-schema.md).

## Availability

Structured outputs are available on every model and eligible for HIPAA readiness.

### API support

* **[Managed Agents](../managed-agents/overview.md)**: Not available.

#### Claude API, [Amazon Bedrock](claude-in-amazon-bedrock.md), [Amazon Bedrock (bedrock-runtime)](claude-on-amazon-bedrock-legacy.md), [Claude Platform on AWS](claude-platform-on-aws.md), [Claude Models on Google Cloud (Anthropic managed)](google-cloud/anthropic-managed.md), [Claude Models on Google Cloud (Google managed)](google-cloud/google-managed.md), [Microsoft Foundry](claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Available | [All models](../models/overview.md) |

### Data handling

[Data handling overview](../manage-claude/api-and-data-retention.md#feature-eligibility)

| Item | Zero data retention | HIPAA |
| --- | --- | --- |
| Status | Eligible (qualified; restrictions apply to [Covered Models](../manage-claude/api-and-data-retention.md#model-specific-data-retention-requirements)) | Eligible |
| Details | Your prompts and Claude’s outputs are not stored. Only the JSON schema is cached, for up to 24 hours since last use. This also covers strict tool use (`strict: true` on tools), which uses the same grammar pipeline. [Learn more](#data-handling) | PHI must not be included in JSON schema definitions; see PHI handling guidelines. [Learn more](../manage-claude/api-and-data-retention.md#phi-handling-guidelines) |

Applicable endpoints:

* `/v1/messages`

Prompts and responses are processed with ZDR when using structured outputs. They are not retained beyond the API response unless a model’s own [data retention requirements](../manage-claude/api-and-data-retention.md#model-specific-data-retention-requirements) apply, or where needed to comply with law or combat misuse. The JSON schema itself is temporarily cached for up to 24 hours since last use for optimization purposes.

Structured outputs are HIPAA eligible, but **PHI must not be included in JSON schema definitions**. The API compiles JSON schemas into grammars that are cached separately from message content, and these cached schemas do not receive the same PHI protections as prompts and responses. Do not include PHI in schema property names, `enum` values, `const` values, or `pattern` regular expressions. PHI should only appear in message content (prompts and responses), where it is protected under HIPAA safeguards.

## Next steps

- [Using a raw JSON schema for structured outputs](structured-outputs/raw-json-schema.md): Send a schema from a file, an OpenAPI spec, or code.
- [Extracting data with structured outputs](structured-outputs/extract-data.md): Turn unstructured text into typed fields.
- [Classifying content with structured outputs](structured-outputs/classify-content.md): Sort content into categories.
- [Formatting API responses with structured outputs](structured-outputs/format-api-responses.md): Generate API-ready responses.
- [Structured outputs schema rules](structured-outputs/schema-rules.md): Supported JSON Schema features, property order, complexity limits, and schema compilation.
- [Structured outputs SDK helpers](structured-outputs/sdk-helpers.md): How the SDKs transform schemas, and the Java, PHP, and Ruby options.
- [Troubleshooting structured outputs](structured-outputs/troubleshooting.md): Fix cut-off JSON, schema errors, and unexpected values.
- [Tool use with Claude](../agents-and-tools/tool-use/overview.md): Connect Claude to external tools and APIs. Learn where tools run and how the agentic loop works.
