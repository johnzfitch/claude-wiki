---
title: "List Agents (Amazon Bedrock) (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/bedrock/agents/list
description: "GET /anthropic/v1/agents"
---

# List Agents (Amazon Bedrock) (Beta)

**GET** `/anthropic/v1/agents`

List Agents

## Query parameters

- `"created_at[gte]": optional string`

  Return agents created at or after this time (inclusive).

  format: date-time

- `"created_at[lte]": optional string`

  Return agents created at or before this time (inclusive).

  format: date-time

- `include_archived: optional boolean`

  Include archived agents in results. Defaults to false.

- `limit: optional number`

  Maximum results per page. Default 20, maximum 100.

  format: int32

- `page: optional string`

  Opaque pagination cursor from a previous response.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  This endpoint is in beta: requests must send `managed-agents-2026-04-01` in this header.

  All values: [Anthropic Beta](../../../beta.md#anthropic-beta)

## Returns

- `data: array of BetaManagedAgentsBedrockAgentListItem`

  List of agents.

  - `type: "agent"`
  - `id: string`

    Unique identifier of the agent.

    pattern: `^agent_(local_)?01[1-9A-HJ-NP-Za-km-z]{22}$`

  - `archived_at: string or null`

    When the agent was archived. Null if not archived.

    format: date-time

  - `created_at: string`

    When version 1 was created. The same on every version.

    format: date-time

  - `model: BetaManagedAgentsBedrockAgentListItemModel`

    Model the agent uses. A list returns only the model's `id`.

    - `id: BetaManagedAgentsModel`

      The model that will power your agent.

      See [models](../../../../api-guides/models/overview.md) for additional details and options.

      - `"claude-opus-5-6"`

        Powerful intelligence for coding, knowledge work, and long-running agents

      - `"claude-sonnet-5-6"`

        Efficient model for coding and agents

      - `"claude-fable-5-2"`

        Built for the most ambitious work in coding, enterprise workflows, and the sciences

      - `"claude-haiku-5-5"`

        Fastest model for high-volume, real-time tasks

      - `"claude-sonnet-5-5"`

        Efficient model for coding and agents

      - `"claude-opus-5-5"`

        Powerful intelligence for coding, knowledge work, and long-running agents

      - `"claude-fable-5-1"`

        Frontier intelligence for ambitious tasks across coding, scientific discovery, and enterprise workflows

      - `"claude-sonnet-5"`

        Efficient model for coding and agents

      - `"claude-fable-5"`

        Next generation of intelligence for the hardest knowledge work and coding problems

      - `"claude-opus-5"`

        Powerful intelligence for long-running agents and coding

      - `"claude-opus-4-8"`

        Powerful intelligence for long-running agents and coding

      - `"claude-opus-4-7"`

        Powerful intelligence for long-running agents and coding

      - `"claude-opus-4-6"`

        Powerful intelligence for long-running agents and coding

      - `"claude-sonnet-4-6"`

        Best combination of speed and intelligence

      - `"claude-haiku-4-5"`
      - `"claude-haiku-4-5-20251001"`
      - `"claude-opus-4-5"`

        **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

        Powerful intelligence for long-running agents and coding

      - `"claude-opus-4-5-20251101"`

        **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

        Powerful intelligence for long-running agents and coding

      - `string`
  - `name: string`

    Human-readable name of the agent.

  - `resource_arn: string or null`

    ARN of the agent itself, not of an IAM role. It never changes. Null for an agent that was created without one.

    maxLength: 512

  - `updated_at: string`

    When this version was written.

    format: date-time

  - `version: number`

    The version of the agent that this item shows. In the list of agents, it is the agent's current version. In the list of an agent's versions, each item shows a different version. Starts at 1 and increments when an update changes the agent.

    format: int32

- `next_page: optional string or null`

  Opaque cursor for the next page. Null or omitted when there are no more results.

  pattern: `^page_[A-Za-z0-9_-]+$`

## Example

```bash
curl https://bedrock.$AWS_REGION.amazonaws.com/anthropic/v1/agents \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: managed-agents-2026-04-01' \
    --aws-sigv4 "aws:amz:$AWS_REGION:bedrock" \
    --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
    -H "x-amz-security-token: $AWS_SESSION_TOKEN"
```

### Response (200)

```json
{
  "data": [
    {
      "id": "agent_011CZkYpogX7uDKUyvBTophP",
      "archived_at": null,
      "created_at": "2026-03-15T10:00:00Z",
      "model": {
        "id": "us.anthropic.claude-sonnet-5-5"
      },
      "name": "My First Agent",
      "resource_arn": null,
      "type": "agent",
      "updated_at": "2026-03-15T10:00:00Z",
      "version": 1
    }
  ],
  "next_page": "page_N"
}
```
