---
title: "Sessions (Amazon Bedrock) (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/bedrock/sessions
description: "To set up the client, see Claude Managed Agents for Amazon Bedrock."
---

# Sessions (Amazon Bedrock) (Beta)

To set up the client, see [Claude Managed Agents for Amazon Bedrock](../../../api-guides/managed-agents/amazon-bedrock.md).

## Create Session

**POST** `/anthropic/v1/sessions`

Creates a session. In a session that has an `s3_mount` or `s3_object` resource, a request with `initial_events` tries to start the sandbox and does not wait for it: if the sandbox does not start, the session is still created. In such a session, `session.error` events report a failed mount or copy, or a `working_directory` that cannot be created, and can report other causes. Messages the session accepted in `initial_events` are kept if the sandbox does not start, so do not send them again. In a session with no S3 resource and no S3 skills folder, a request with `initial_events` can wait for the sandbox and fail if it does not start.

[Parameters, response and examples](sessions/create.md)

## List Sessions

**GET** `/anthropic/v1/sessions`

List Sessions

[Parameters, response and examples](sessions/list.md)

## Get Session

**GET** `/anthropic/v1/sessions/{session_id}`

Get Session

[Parameters, response and examples](sessions/retrieve.md)

## Update Session

**POST** `/anthropic/v1/sessions/{session_id}`

Update Session

[Parameters, response and examples](sessions/update.md)

## Delete Session

**DELETE** `/anthropic/v1/sessions/{session_id}`

Delete Session

[Parameters, response and examples](sessions/delete.md)

## Archive Session

**POST** `/anthropic/v1/sessions/{session_id}/archive`

Archive Session

[Parameters, response and examples](sessions/archive.md)

## Domain types

### Beta Managed Agents Bedrock Agent With Overrides Params

- `BetaManagedAgentsBedrockAgentWithOverridesParams object`

  Reference to an `agent` plus optional configuration overrides. Each provided field replaces the agent's value for this session; the agent resource is unchanged.

  - `type: "agent_with_overrides"`
  - `id: string`

    The `agent` ID.

  - `mcp_servers: optional array of BetaManagedAgentsGatewayMCPServerParams or null`

    Replacement MCP server list. Full replacement: the provided array becomes the MCP servers. Send an empty array or null to clear; omit to preserve the agent's servers. Maximum 20.

    - `BetaManagedAgentsAWSAgentCoreGatewayMCPServerParams object`

      MCP server connection through an Amazon Bedrock AgentCore gateway.

      - `type: "aws_agentcore_gateway"`
      - `gateway_arn: string`

        ARN of the gateway. Each server of an agent names a different gateway.

        minLength: 1, maxLength: 2048, pattern: `^arn:aws:bedrock-agentcore:[a-z]{2}(-[a-z]+)+-[0-9]:[0-9]{12}:gateway/([0-9a-z]-?){1,48}-[0-9a-z]{10}$`

      - `name: string`

        Unique name for this server, referenced by mcp_toolset configurations. 1-255 characters.

        minLength: 1, maxLength: 255

  - `model: optional string or BetaManagedAgentsBedrockModelConfigParams`

    Replacement model. Amazon Bedrock takes an inference profile ID, such as `us.anthropic.claude-sonnet-5-5`. The prefix of the ID, such as `us.`, `eu.` or `global.`, decides where the model runs. Amazon Bedrock refuses these with a 400 error: a Claude model name (`claude-sonnet-5-5`), an ID with no geography prefix (`anthropic.claude-sonnet-5-5`) and an inference profile ARN. Send the inference profile ID as a string, or as `id` in an object. Omit to use the agent's model.

    - `string`
    - `BetaManagedAgentsBedrockModelConfigParams object`

      An object that defines additional configuration control over model use

      - `id: string`

        The inference profile ID of the model, such as `us.anthropic.claude-sonnet-5-5`.

        minLength: 1, maxLength: 256

      - `effort: optional "low" or "medium" or "high" or 2 more or BetaManagedAgentsEffortLow or BetaManagedAgentsEffortMedium or 3 more or null`

        How hard Claude works on each inference call. Accepts a bare level string (`"high"`) or `{"type": "high"}`. When omitted, the model's default level applies, if the model has one. An agent update that omits it and sends the stored model ID keeps the stored level, if the model still accepts that level.

        - `"low"`

          Low effort. Favors latency over reasoning depth.

        - `"medium"`

          Medium effort. Balances latency and reasoning depth.

        - `"high"`

          High effort. Favors reasoning depth.

        - `"xhigh"`

          Extra-high effort. Not all models accept this level.

        - `"max"`

          Maximum effort. Favors reasoning depth over latency.

        - `BetaManagedAgentsEffortLow object`

          Low effort. Favors latency over reasoning depth.

          - `type: "low"`
        - `BetaManagedAgentsEffortMedium object`

          Medium effort. Balances latency and reasoning depth.

          - `type: "medium"`
        - `BetaManagedAgentsEffortHigh object`

          High effort. Favors reasoning depth.

          - `type: "high"`
        - `BetaManagedAgentsEffortXHigh object`

          Extra-high effort. Not all models accept this level.

          - `type: "xhigh"`
        - `BetaManagedAgentsEffortMax object`

          Maximum effort. Favors reasoning depth over latency.

          - `type: "max"`
  - `skills: optional array of BetaManagedAgentsSandboxSkillParams or null`

    Replacement list of skills folders. Full replacement: the provided array becomes the skills. Send an empty array or null to clear; omit to preserve the agent's skills. Maximum 20.

    - `BetaManagedAgentsSandboxPathSkillParams object`

      A folder in the session's sandbox that contains skills. The session's agent must have the `read` tool enabled.

      - `type: "sandbox_path"`
      - `path: string`

        Absolute path of the folder. Up to 1024 printable ASCII characters, with no ".." segment and no template variable. Not `/mnt/memory` or anything under it, because sessions write there.

        minLength: 1, maxLength: 1024, pattern: `^/[\x20-\x7E]*$`

    - `BetaManagedAgentsS3MountSkillParams object`

      An S3 folder that contains skills. It is mounted read-only at `mount_path` each time the session's sandbox starts. If S3 folders and files are not turned on for your account, any request that names this entry fails with a 400 error: ask your AWS contact. The session's `environment_id` must name an AgentCore Runtime on platform version V2, or an endpoint of one, and that runtime's image must be able to mount S3 folders (the Claude Managed Agents for Amazon Bedrock guide shows how to build one). Otherwise the create-session request fails with a 400 error, or every start of the sandbox fails with `s3_mount_error`. The session's agent must have the `read` tool enabled. The sandbox's execution role must be able to list and read the folder. That role is not the one in `execution_identity`.

      - `type: "s3_mount"`
      - `mount_path: string`

        Where the folder is mounted in the sandbox: a path under `/mnt/` of letters, digits, `.`, `_`, `-` and `/`, with no empty, "." or ".." segment and no trailing `/`. Up to 1024 characters, and up to 255 characters in each segment. A segment is the text between two `/`, or the text after the last `/`. Not `/mnt/workspace`, `/mnt/memory`, or anything under either.

        maxLength: 1024, pattern: `^/mnt(/[A-Za-z0-9._-]+)+$`

      - `region: string`

        AWS Region of the bucket, such as `us-east-1`.

        minLength: 1, maxLength: 32, pattern: `^[a-z]{2}(-[a-z]+)+-[0-9]+$`

      - `s3_uri: string`

        The S3 folder, as `s3://bucket/folder/` with one or more folder names. Up to 1024 characters, with any `{session_id}` filled in. The bucket must be a general purpose bucket. Use the bucket's name, not an access point alias. A folder name can be the template variable `{session_id}`. Send those characters as written: the service replaces them with each session's own ID when that session is created.

        maxLength: 1024, pattern: `^s3://[a-z0-9][a-z0-9.-]{1,61}[a-z0-9](/(\{session_id\}|[A-Za-z0-9][A-Za-z0-9._-]{0,254}))+/?$`

  - `system: optional string or null`

    Replacement system prompt. Up to 100,000 characters. Set to null to clear the agent's system prompt; omit to preserve it.

    maxLength: 100000

  - `tools: optional array of BetaManagedAgentsBedrockAgentToolParams or null`

    Replacement tool list. Full replacement: the provided array becomes the tool configuration. Send an empty array or null to clear; omit to preserve the agent's tools. Maximum 256. `web_fetch` and `web_search` are not supported on Amazon Bedrock: a `configs` entry that names either fails with a 400 error.

    - `BetaManagedAgentsAgentToolset20260401Params object`

      Configuration for built-in agent tools. Use this to enable or disable groups of tools available to the agent.

      - `type: "agent_toolset_20260401"`
      - `configs: optional array of BetaManagedAgentsAgentToolConfigParams`

        Per-tool configuration overrides.

        - `BetaManagedAgentsBashToolConfigParams object`

          Configuration override for the bash tool.

          - `type: optional "bash"`
          - `name: "bash"`

            Must be "bash".

          - `enabled: optional boolean or null`

            Whether this tool is enabled and available to Claude. Overrides the default_config setting.

          - `permission_policy: optional BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy or null`

            Permission policy for this tool. Controls whether tool calls are auto-approved or require confirmation.

            - `BetaManagedAgentsAlwaysAllowPolicy object`

              Tool calls are automatically approved without user confirmation.

              - `type: "always_allow"`
            - `BetaManagedAgentsAlwaysAskPolicy object`

              Tool calls require user confirmation before execution.

              - `type: "always_ask"`
            - `BetaManagedAgentsAutoPolicy object`

              The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

              - `type: "auto"`
        - `BetaManagedAgentsEditToolConfigParams object`

          Configuration override for the edit tool.

          - `type: optional "edit"`
          - `name: "edit"`

            Must be "edit".

          - `enabled: optional boolean or null`

            Whether this tool is enabled and available to Claude. Overrides the default_config setting.

          - `permission_policy: optional BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy or null`

            Permission policy for this tool. Controls whether tool calls are auto-approved or require confirmation.

            - `BetaManagedAgentsAlwaysAllowPolicy object`

              Tool calls are automatically approved without user confirmation.

            - `BetaManagedAgentsAlwaysAskPolicy object`

              Tool calls require user confirmation before execution.

            - `BetaManagedAgentsAutoPolicy object`

              The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

        - `BetaManagedAgentsReadToolConfigParams object`

          Configuration override for the read tool.

          - `type: optional "read"`
          - `name: "read"`

            Must be "read".

          - `enabled: optional boolean or null`

            Whether this tool is enabled and available to Claude. Overrides the default_config setting.

          - `permission_policy: optional BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy or null`

            Permission policy for this tool. Controls whether tool calls are auto-approved or require confirmation.

            - `BetaManagedAgentsAlwaysAllowPolicy object`

              Tool calls are automatically approved without user confirmation.

            - `BetaManagedAgentsAlwaysAskPolicy object`

              Tool calls require user confirmation before execution.

            - `BetaManagedAgentsAutoPolicy object`

              The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

        - `BetaManagedAgentsWriteToolConfigParams object`

          Configuration override for the write tool.

          - `type: optional "write"`
          - `name: "write"`

            Must be "write".

          - `enabled: optional boolean or null`

            Whether this tool is enabled and available to Claude. Overrides the default_config setting.

          - `permission_policy: optional BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy or null`

            Permission policy for this tool. Controls whether tool calls are auto-approved or require confirmation.

            - `BetaManagedAgentsAlwaysAllowPolicy object`

              Tool calls are automatically approved without user confirmation.

            - `BetaManagedAgentsAlwaysAskPolicy object`

              Tool calls require user confirmation before execution.

            - `BetaManagedAgentsAutoPolicy object`

              The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

        - `BetaManagedAgentsGlobToolConfigParams object`

          Configuration override for the glob tool.

          - `type: optional "glob"`
          - `name: "glob"`

            Must be "glob".

          - `enabled: optional boolean or null`

            Whether this tool is enabled and available to Claude. Overrides the default_config setting.

          - `permission_policy: optional BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy or null`

            Permission policy for this tool. Controls whether tool calls are auto-approved or require confirmation.

            - `BetaManagedAgentsAlwaysAllowPolicy object`

              Tool calls are automatically approved without user confirmation.

            - `BetaManagedAgentsAlwaysAskPolicy object`

              Tool calls require user confirmation before execution.

            - `BetaManagedAgentsAutoPolicy object`

              The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

        - `BetaManagedAgentsGrepToolConfigParams object`

          Configuration override for the grep tool.

          - `type: optional "grep"`
          - `name: "grep"`

            Must be "grep".

          - `enabled: optional boolean or null`

            Whether this tool is enabled and available to Claude. Overrides the default_config setting.

          - `permission_policy: optional BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy or null`

            Permission policy for this tool. Controls whether tool calls are auto-approved or require confirmation.

            - `BetaManagedAgentsAlwaysAllowPolicy object`

              Tool calls are automatically approved without user confirmation.

            - `BetaManagedAgentsAlwaysAskPolicy object`

              Tool calls require user confirmation before execution.

            - `BetaManagedAgentsAutoPolicy object`

              The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

        - `BetaManagedAgentsWebFetchToolConfigParams object`

          Configuration override for the web_fetch tool.

          - `type: optional "web_fetch"`
          - `name: "web_fetch"`

            Must be "web_fetch".

          - `allowed_domains: optional array of string`

            Only fetch URLs whose host is one of these domains or a subdomain of one. Each entry is a plain hostname like "docs.example.com" (no scheme, port, or path). At most 64 entries; an empty list is rejected (omit the field instead). Cannot be combined with blocked_domains.

          - `blocked_domains: optional array of string`

            Never fetch URLs whose host is one of these domains or a subdomain of one. Each entry is a plain hostname like "ads.example.com" (no scheme, port, or path). At most 64 entries; an empty list is rejected (omit the field instead). Cannot be combined with allowed_domains.

          - `enabled: optional boolean or null`

            Whether this tool is enabled and available to Claude. Overrides the default_config setting.

          - `max_content_tokens: optional number or null`

            Maximum number of tokens of fetched text content to include in context per call. Does not apply to binary content such as PDFs.

            format: int32

          - `permission_policy: optional BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy or null`

            Permission policy for this tool. Controls whether tool calls are auto-approved or require confirmation.

            - `BetaManagedAgentsAlwaysAllowPolicy object`

              Tool calls are automatically approved without user confirmation.

            - `BetaManagedAgentsAlwaysAskPolicy object`

              Tool calls require user confirmation before execution.

            - `BetaManagedAgentsAutoPolicy object`

              The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

          - `url_sources: optional BetaManagedAgentsWebFetchURLSourcesParams or null`

            Which sources contribute URLs the tool may fetch. Omit to allow every source.

            - `client_tool_results: optional BetaManagedAgentsWebFetchURLSourceToolFilterParams or null`

              Which custom tools' results contribute URLs that may be fetched: "all" (the default), "none", or an only or except list. Each name in a list must be a custom tool in the same tools array.

              - `BetaManagedAgentsWebFetchURLSourceShorthand = "all" or "none"`

                String form of a url_sources value that has no field other than its type: "all" means {"type": "all"} and "none" means {"type": "none"}.

                - `"all"`
                - `"none"`
              - `BetaManagedAgentsWebFetchURLSourceToolFilter = BetaManagedAgentsWebFetchURLSourceAll or BetaManagedAgentsWebFetchURLSourceNone or BetaManagedAgentsWebFetchURLSourceOnly or BetaManagedAgentsWebFetchURLSourceExcept`

                Which tools' results contribute URLs that may be fetched.

                - `BetaManagedAgentsWebFetchURLSourceAll object`

                  Every URL from this source may be fetched. This is the default.

                  - `type: "all"`
                - `BetaManagedAgentsWebFetchURLSourceNone object`

                  This source contributes no URLs that may be fetched.

                  - `type: "none"`
                - `BetaManagedAgentsWebFetchURLSourceOnly object`

                  Only the named tools' results contribute URLs that may be fetched.

                  - `type: "only"`
                  - `tools: array of BetaManagedAgentsWebFetchURLSourceToolReference`

                    The tools whose results contribute. Between 1 and 128 entries, each with a different name. An empty list is rejected; use "none" to allow no tool's results.

                    - `type: "tool_reference"`

                      Must be "tool_reference".

                    - `name: string`

                      Name of the tool. Compared exactly, so upper and lower case letters are different.

                      minLength: 1, maxLength: 128

                - `BetaManagedAgentsWebFetchURLSourceExcept object`

                  Every tool's results contribute URLs that may be fetched, except the named tools' results.

                  - `type: "except"`
                  - `tools: array of BetaManagedAgentsWebFetchURLSourceToolReference`

                    The tools whose results do not contribute. Between 1 and 128 entries, each with a different name. An empty list is rejected; use "all" to leave out no tool's results.

                    - `type: "tool_reference"`

                      Must be "tool_reference".

                    - `name: string`

                      Name of the tool. Compared exactly, so upper and lower case letters are different.

                      minLength: 1, maxLength: 128

            - `server_tool_results: optional BetaManagedAgentsWebFetchURLSourceToolFilterParams or null`

              Which of the web_search and web_fetch tools' results contribute URLs that may be fetched: "all" (the default), "none", or an only or except list. Each name in a list must be "web_search" or "web_fetch".

            - `user_input: optional BetaManagedAgentsWebFetchURLSourceUserInputParams or null`

              Whether URLs in the text of user messages may be fetched: "all" (the default) or "none".

              - `BetaManagedAgentsWebFetchURLSourceShorthand = "all" or "none"`

                String form of a url_sources value that has no field other than its type: "all" means {"type": "all"} and "none" means {"type": "none"}.

              - `BetaManagedAgentsWebFetchURLSourceUserInput = BetaManagedAgentsWebFetchURLSourceAll or BetaManagedAgentsWebFetchURLSourceNone`

                Whether URLs in the text of user messages may be fetched.

                - `BetaManagedAgentsWebFetchURLSourceAll object`

                  Every URL from this source may be fetched. This is the default.

                - `BetaManagedAgentsWebFetchURLSourceNone object`

                  This source contributes no URLs that may be fetched.

        - `BetaManagedAgentsWebSearchToolConfigParams object`

          Configuration override for the web_search tool.

          - `type: optional "web_search"`
          - `name: "web_search"`

            Must be "web_search".

          - `allowed_domains: optional array of string`

            Only return search results whose host is one of these domains or a subdomain of one. Each entry is a plain hostname like "docs.example.com" (no scheme or port; an optional path suffix is accepted). At most 64 entries; an empty list is rejected (omit the field instead). Cannot be combined with blocked_domains.

          - `blocked_domains: optional array of string`

            Never return search results whose host is one of these domains or a subdomain of one. Each entry is a plain hostname like "ads.example.com" (no scheme or port; an optional path suffix is accepted). At most 64 entries; an empty list is rejected (omit the field instead). Cannot be combined with allowed_domains.

          - `enabled: optional boolean or null`

            Whether this tool is enabled and available to Claude. Overrides the default_config setting.

          - `permission_policy: optional BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy or null`

            Permission policy for this tool. Controls whether tool calls are auto-approved or require confirmation.

            - `BetaManagedAgentsAlwaysAllowPolicy object`

              Tool calls are automatically approved without user confirmation.

            - `BetaManagedAgentsAlwaysAskPolicy object`

              Tool calls require user confirmation before execution.

            - `BetaManagedAgentsAutoPolicy object`

              The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

          - `user_location: optional BetaManagedAgentsUserLocation or null`

            Approximate user location for search result localization.

            - `type: "approximate"`

              Location precision. Only "approximate" is supported.

            - `city: optional string or null`

              City name.

              minLength: 1, maxLength: 255

            - `country: optional string or null`

              Two-letter ISO 3166-1 country code, uppercase.

              pattern: `^[A-Z]{2}$`

            - `region: optional string or null`

              Region or state name.

              minLength: 1, maxLength: 255

            - `timezone: optional string or null`

              IANA timezone identifier, e.g. "America/Los_Angeles".

              minLength: 1, maxLength: 255

      - `default_config: optional BetaManagedAgentsAgentToolsetDefaultConfigParams or null`

        Default configuration applied to all tools in this set.

        - `enabled: optional boolean or null`

          Whether tools are enabled and available to Claude by default. Defaults to true if not specified.

        - `permission_policy: optional BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy or null`

          Default permission policy for tools. Controls whether tool calls are auto-approved or require confirmation.

          - `BetaManagedAgentsAlwaysAllowPolicy object`

            Tool calls are automatically approved without user confirmation.

          - `BetaManagedAgentsAlwaysAskPolicy object`

            Tool calls require user confirmation before execution.

          - `BetaManagedAgentsAutoPolicy object`

            The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

    - `BetaManagedAgentsMCPToolsetParams object`

      Configuration for tools from an MCP server defined in `mcp_servers`.

      - `type: "mcp_toolset"`
      - `mcp_server_name: string`

        Name of the MCP server. Must match a server name from the mcp_servers array. 1-255 characters.

        minLength: 1, maxLength: 255

      - `configs: optional array of BetaManagedAgentsMCPToolConfigParams`

        Per-tool configuration overrides.

        - `name: string`

          Name of the MCP tool to configure. 1-128 characters.

          minLength: 1, maxLength: 128

        - `enabled: optional boolean or null`

          Whether this tool is enabled. Overrides the `default_config` setting.

        - `permission_policy: optional BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy or null`

          Permission policy for this tool. Overrides the `default_config` setting.

          - `BetaManagedAgentsAlwaysAllowPolicy object`

            Tool calls are automatically approved without user confirmation.

          - `BetaManagedAgentsAlwaysAskPolicy object`

            Tool calls require user confirmation before execution.

          - `BetaManagedAgentsAutoPolicy object`

            The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

      - `default_config: optional BetaManagedAgentsMCPToolsetDefaultConfigParams or null`

        Default configuration for all tools from this server.

        - `enabled: optional boolean or null`

          Whether tools are enabled by default. Defaults to true if not specified.

        - `permission_policy: optional BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy or null`

          Default permission policy for tools from this server.

          - `BetaManagedAgentsAlwaysAllowPolicy object`

            Tool calls are automatically approved without user confirmation.

          - `BetaManagedAgentsAlwaysAskPolicy object`

            Tool calls require user confirmation before execution.

          - `BetaManagedAgentsAutoPolicy object`

            The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

    - `BetaManagedAgentsCustomToolParams object`

      A custom tool that the API client runs rather than the agent. Calls reach the client as `agent.custom_tool_use` events, and each event says what the client does next. The tool's `permission_policy` sets how the server decides each call: it allows the call (`always_allow`), asks for a `user.tool_confirmation` first (`always_ask`), or judges each call and can allow it, ask or refuse it (`auto`).

      - `type: "custom"`
      - `description: string`

        Description of what the tool does, shown to the agent to help it decide when to use the tool.

        minLength: 1

      - `input_schema: BetaManagedAgentsCustomToolInputSchema`

        JSON Schema defining the expected input parameters for the tool.

        - `type: "object"`
        - `properties: optional map[unknown] or null`
        - `required: optional array of string or null`
      - `name: string`

        Unique name for the tool. 1-128 characters; letters, digits, underscores, and hyphens.

        minLength: 1, maxLength: 128, pattern: `^[a-zA-Z0-9_-]{1,128}$`

      - `permission_policy: optional BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy or null`

        Permission policy for this tool, evaluated by the server for each call. The decision is in `evaluated_permission` on the call's `agent.custom_tool_use` event. On allow the client runs the tool and sends `user.custom_tool_result`. On ask the client first answers with `user.tool_confirmation` naming the event id and, if it allowed the call, runs the tool and sends `user.custom_tool_result` for the same id. On deny the client does not run the tool: the server closes the call with an error result itself, any result the client sends for that id has no effect, and the agent continues. Defaults to always_allow.

        - `BetaManagedAgentsAlwaysAllowPolicy object`

          Tool calls are automatically approved without user confirmation.

        - `BetaManagedAgentsAlwaysAskPolicy object`

          Tool calls require user confirmation before execution.

        - `BetaManagedAgentsAutoPolicy object`

          The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

    - `BetaManagedAgentsMemoryToolset20261030Params object`

      Gives an agent the memory tools, through which it reads and writes the memory stores attached to its session. An entry with `type` alone enables every memory tool with `always_allow`.

      A thread is offered a memory tool only if its own agent's entry enables it and the session has a `memory_store` resource. A writing tool also needs a store attached `read_write`.

      - `type: "memory_toolset_20261030"`
      - `configs: optional array of BetaManagedAgentsMemoryToolConfigParams or null`

        Per-tool configuration overrides. Null is treated as an empty array.

        - `type: optional BetaManagedAgentsMemoryToolName`

          Optional. Must equal `name`.

          - `"memory_list"`
          - `"memory_read"`
          - `"memory_search"`
          - `"memory_write"`
          - `"memory_str_replace"`
          - `"memory_append"`
          - `"memory_delete"`
        - `name: BetaManagedAgentsMemoryToolName`

          The memory tool this entry configures. At most one entry per tool.

        - `enabled: optional boolean or null`

          Whether this tool is enabled and available to Claude. Overrides the default_config setting.

        - `permission_policy: optional BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy or null`

          Permission policy for this tool. Overrides the default_config setting.

          - `BetaManagedAgentsAlwaysAllowPolicy object`

            Tool calls are automatically approved without user confirmation.

          - `BetaManagedAgentsAlwaysAskPolicy object`

            Tool calls require user confirmation before execution.

          - `BetaManagedAgentsAutoPolicy object`

            The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

      - `default_config: optional BetaManagedAgentsAgentToolsetDefaultConfigParams or null`

        Default configuration applied to all tools in this set. Defaults: `enabled` true, `permission_policy` `always_allow`.

  - `version: optional number or null`

    The specific `agent` version to use. Omit, or send null, to use the latest version.

    format: int32

### Beta Managed Agents Bedrock Delta Type

- `BetaManagedAgentsBedrockDeltaType = "agent.message" or "agent.thinking"`
  - `"agent.message"`
  - `"agent.thinking"`

### Beta Managed Agents Bedrock Memory Store Resource

- `BetaManagedAgentsBedrockMemoryStoreResource object`

  A memory store attached to an agent session on Amazon Bedrock. `name` and `description` are copied from the memory store when the session is created.

  - `type: "memory_store"`
  - `id: string`

    Unique identifier of the resource.

    pattern: `^sesrsc_(local_)?01[1-9A-HJ-NP-Za-km-z]{22}$`

  - `access: "read_write" or "read_only"`

    Access mode for the store. `read_write` if the request didn't set it.

    - `"read_write"`
    - `"read_only"`
  - `created_at: string`

    When the resource was created.

    format: date-time

  - `description: string`

    Description of the memory store when the session was created. Empty string when the store has none.

  - `instructions: string or null`

    Per-attachment guidance for the agent on how to use this store. Null if unset.

  - `memory_store_id: string`

    ID of the attached memory store (`memstore_...`).

  - `name: string`

    Display name of the memory store when the session was created.

  - `updated_at: string`

    When the resource was last updated.

    format: date-time

### Beta Managed Agents Bedrock Session

- `BetaManagedAgentsBedrockSession object`

  A Managed Agents `session` on Amazon Bedrock.

  - `type: "session"`
  - `id: string`

    Unique identifier of the session.

    maxLength: 64, pattern: `^sesn_(local_)?01[1-9A-HJ-NP-Za-km-z]{22,}$`

  - `agent: BetaManagedAgentsBedrockSessionAgent`

    The session's copy of its agent.

    - `type: "agent"`
    - `id: string`

      Unique identifier of the agent.

    - `description: string or null`

      Description of what the agent does. Null if unset.

    - `mcp_servers: array of BetaManagedAgentsGatewayMCPServer`

      MCP servers the agent connects to.

      - `BetaManagedAgentsAWSAgentCoreGatewayMCPServer object`

        MCP server connection through an Amazon Bedrock AgentCore gateway as returned in API responses.

        - `type: "aws_agentcore_gateway"`
        - `gateway_arn: string`

          ARN of the gateway.

        - `name: string`

          Unique name of this server, referenced by mcp_toolset configurations.

    - `model: BetaManagedAgentsModelConfig`

      Model the agent uses.

      - `id: BetaManagedAgentsModel`

        The model that will power your agent.

        See [models](../../../api-guides/models/overview.md) for additional details and options.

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
      - `effort: optional BetaManagedAgentsEffortLow or BetaManagedAgentsEffortMedium or BetaManagedAgentsEffortHigh or 2 more`

        How hard Claude works on each inference call. One of `low`, `medium`, `high`, `xhigh`, `max`. Always present; resolved to the per-model default at save time when not supplied.

        - `BetaManagedAgentsEffortLow object`

          Low effort. Favors latency over reasoning depth.

          - `type: "low"`
        - `BetaManagedAgentsEffortMedium object`

          Medium effort. Balances latency and reasoning depth.

          - `type: "medium"`
        - `BetaManagedAgentsEffortHigh object`

          High effort. Favors reasoning depth.

          - `type: "high"`
        - `BetaManagedAgentsEffortXHigh object`

          Extra-high effort. Not all models accept this level.

          - `type: "xhigh"`
        - `BetaManagedAgentsEffortMax object`

          Maximum effort. Favors reasoning depth over latency.

          - `type: "max"`
      - `inference_geo: optional string`

        Geographic region for model inference. When unset, requests fall through to the workspace's default_inference_geo.

      - `speed: optional "standard" or "fast"`

        Inference speed mode. `fast` provides significantly faster output token generation at premium pricing. Defaults to `standard`. Not all models support `fast`; invalid combinations are rejected at create time.

        - `"standard"`
        - `"fast"`
    - `multiagent: BetaManagedAgentsBedrockSessionMultiagent or null`

      Resolved multiagent orchestration configuration. Null when the agent is single-threaded.

      - `BetaManagedAgentsBedrockSessionMultiagentCoordinator object`

        Resolved coordinator topology with full agent definitions for each roster member.

        - `type: "coordinator"`
        - `agents: array of BetaManagedAgentsBedrockSessionRosterEntry`

          Full `agent` definitions the coordinator may spawn as session threads.

          - `BetaManagedAgentsBedrockSessionThreadAgent object`

            Resolved `agent` definition for a single `session_thread` on Amazon Bedrock. Snapshot of the agent at thread creation time. The multiagent roster is not repeated here; read it from the session's `agent`.

            - `type: "agent"`
            - `id: string`

              Unique identifier of the agent.

            - `description: string or null`

              Description of what the agent does. Null if unset.

            - `mcp_servers: array of BetaManagedAgentsGatewayMCPServer`

              MCP servers the agent connects to.

              - `BetaManagedAgentsAWSAgentCoreGatewayMCPServer object`

                MCP server connection through an Amazon Bedrock AgentCore gateway as returned in API responses.

            - `model: BetaManagedAgentsModelConfig`

              Model the agent uses.

            - `name: string`

              Human-readable name of the agent.

            - `skills: array of BetaManagedAgentsSandboxSkill`

              Folders of skills available to the agent, with `{session_id}` filled in.

              - `BetaManagedAgentsSandboxPathSkill object`

                A folder in the session's sandbox that contains skills, as returned in API responses.

                - `type: "sandbox_path"`
                - `path: string`

                  Absolute path of the folder.

              - `BetaManagedAgentsS3MountSkill object`

                An S3 folder that contains skills, as returned in API responses.

                - `type: "s3_mount"`
                - `mount_path: string`

                  Where the folder is mounted in the sandbox.

                - `region: string`

                  AWS Region of the bucket.

                - `s3_uri: string`

                  The S3 folder, with exactly one trailing `/`. `{session_id}` is returned as written.

            - `system: string or null`

              System prompt. Null if unset.

            - `tools: array of BetaManagedAgentsBedrockAgentTool`

              Tool configurations available to the agent.

              - `BetaManagedAgentsAgentToolset20260401 object`
                - `type: "agent_toolset_20260401"`
                - `configs: array of BetaManagedAgentsAgentToolConfig`
                  - `BetaManagedAgentsBashToolConfig object`

                    Configuration for the bash tool.

                    - `type: "bash"`
                    - `enabled: boolean`
                    - `name: "bash"`
                    - `permission_policy: BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy`

                      Permission policy for tool execution.

                      - `BetaManagedAgentsAlwaysAllowPolicy object`

                        Tool calls are automatically approved without user confirmation.

                        - `type: "always_allow"`
                      - `BetaManagedAgentsAlwaysAskPolicy object`

                        Tool calls require user confirmation before execution.

                        - `type: "always_ask"`
                      - `BetaManagedAgentsAutoPolicy object`

                        The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

                        - `type: "auto"`
                  - `BetaManagedAgentsEditToolConfig object`

                    Configuration for the edit tool.

                    - `type: "edit"`
                    - `enabled: boolean`
                    - `name: "edit"`
                    - `permission_policy: BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy`

                      Permission policy for tool execution.

                      - `BetaManagedAgentsAlwaysAllowPolicy object`

                        Tool calls are automatically approved without user confirmation.

                      - `BetaManagedAgentsAlwaysAskPolicy object`

                        Tool calls require user confirmation before execution.

                      - `BetaManagedAgentsAutoPolicy object`

                        The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

                  - `BetaManagedAgentsReadToolConfig object`

                    Configuration for the read tool.

                    - `type: "read"`
                    - `enabled: boolean`
                    - `name: "read"`
                    - `permission_policy: BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy`

                      Permission policy for tool execution.

                      - `BetaManagedAgentsAlwaysAllowPolicy object`

                        Tool calls are automatically approved without user confirmation.

                      - `BetaManagedAgentsAlwaysAskPolicy object`

                        Tool calls require user confirmation before execution.

                      - `BetaManagedAgentsAutoPolicy object`

                        The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

                  - `BetaManagedAgentsWriteToolConfig object`

                    Configuration for the write tool.

                    - `type: "write"`
                    - `enabled: boolean`
                    - `name: "write"`
                    - `permission_policy: BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy`

                      Permission policy for tool execution.

                      - `BetaManagedAgentsAlwaysAllowPolicy object`

                        Tool calls are automatically approved without user confirmation.

                      - `BetaManagedAgentsAlwaysAskPolicy object`

                        Tool calls require user confirmation before execution.

                      - `BetaManagedAgentsAutoPolicy object`

                        The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

                  - `BetaManagedAgentsGlobToolConfig object`

                    Configuration for the glob tool.

                    - `type: "glob"`
                    - `enabled: boolean`
                    - `name: "glob"`
                    - `permission_policy: BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy`

                      Permission policy for tool execution.

                      - `BetaManagedAgentsAlwaysAllowPolicy object`

                        Tool calls are automatically approved without user confirmation.

                      - `BetaManagedAgentsAlwaysAskPolicy object`

                        Tool calls require user confirmation before execution.

                      - `BetaManagedAgentsAutoPolicy object`

                        The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

                  - `BetaManagedAgentsGrepToolConfig object`

                    Configuration for the grep tool.

                    - `type: "grep"`
                    - `enabled: boolean`
                    - `name: "grep"`
                    - `permission_policy: BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy`

                      Permission policy for tool execution.

                      - `BetaManagedAgentsAlwaysAllowPolicy object`

                        Tool calls are automatically approved without user confirmation.

                      - `BetaManagedAgentsAlwaysAskPolicy object`

                        Tool calls require user confirmation before execution.

                      - `BetaManagedAgentsAutoPolicy object`

                        The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

                  - `BetaManagedAgentsWebFetchToolConfig object`

                    Configuration for the web_fetch tool.

                    - `type: "web_fetch"`
                    - `enabled: boolean`
                    - `name: "web_fetch"`
                    - `permission_policy: BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy`

                      Permission policy for tool execution.

                      - `BetaManagedAgentsAlwaysAllowPolicy object`

                        Tool calls are automatically approved without user confirmation.

                      - `BetaManagedAgentsAlwaysAskPolicy object`

                        Tool calls require user confirmation before execution.

                      - `BetaManagedAgentsAutoPolicy object`

                        The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

                    - `url_sources: BetaManagedAgentsWebFetchURLSources or null`

                      Which sources contribute URLs the tool may fetch, always in the object form. Null when not set, which allows every source.

                      - `client_tool_results: BetaManagedAgentsWebFetchURLSourceToolFilter or null`

                        Which custom tools' results contribute URLs that may be fetched. Null when not set, which allows every custom tool's results.

                        - `BetaManagedAgentsWebFetchURLSourceAll object`

                          Every URL from this source may be fetched. This is the default.

                          - `type: "all"`
                        - `BetaManagedAgentsWebFetchURLSourceNone object`

                          This source contributes no URLs that may be fetched.

                          - `type: "none"`
                        - `BetaManagedAgentsWebFetchURLSourceOnly object`, described above
                        - `BetaManagedAgentsWebFetchURLSourceExcept object`, described above
                      - `server_tool_results: BetaManagedAgentsWebFetchURLSourceToolFilter or null`

                        Which of the web_search and web_fetch tools' results contribute URLs that may be fetched. Null when not set, which allows both.

                      - `user_input: BetaManagedAgentsWebFetchURLSourceUserInput or null`

                        Whether URLs in the text of user messages may be fetched. Null when not set, which allows them.

                        - `BetaManagedAgentsWebFetchURLSourceAll object`

                          Every URL from this source may be fetched. This is the default.

                        - `BetaManagedAgentsWebFetchURLSourceNone object`

                          This source contributes no URLs that may be fetched.

                    - `allowed_domains: optional array of string`
                    - `blocked_domains: optional array of string`
                    - `max_content_tokens: optional number or null`

                      format: int32

                  - `BetaManagedAgentsWebSearchToolConfig object`

                    Configuration for the web_search tool.

                    - `type: "web_search"`
                    - `enabled: boolean`
                    - `name: "web_search"`
                    - `permission_policy: BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy`

                      Permission policy for tool execution.

                      - `BetaManagedAgentsAlwaysAllowPolicy object`

                        Tool calls are automatically approved without user confirmation.

                      - `BetaManagedAgentsAlwaysAskPolicy object`

                        Tool calls require user confirmation before execution.

                      - `BetaManagedAgentsAutoPolicy object`

                        The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

                    - `allowed_domains: optional array of string`
                    - `blocked_domains: optional array of string`
                    - `user_location: optional BetaManagedAgentsUserLocation or null`

                      Approximate user location for search result localization.

                      - `type: "approximate"`

                        Location precision. Only "approximate" is supported.

                      - `city: optional string or null`

                        City name.

                        minLength: 1, maxLength: 255

                      - `country: optional string or null`

                        Two-letter ISO 3166-1 country code, uppercase.

                        pattern: `^[A-Z]{2}$`

                      - `region: optional string or null`

                        Region or state name.

                        minLength: 1, maxLength: 255

                      - `timezone: optional string or null`

                        IANA timezone identifier, e.g. "America/Los_Angeles".

                        minLength: 1, maxLength: 255

                - `default_config: BetaManagedAgentsAgentToolsetDefaultConfig`

                  Resolved default configuration for agent tools.

                  - `enabled: boolean`
                  - `permission_policy: BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy`

                    Permission policy for tool execution.

                    - `BetaManagedAgentsAlwaysAllowPolicy object`

                      Tool calls are automatically approved without user confirmation.

                    - `BetaManagedAgentsAlwaysAskPolicy object`

                      Tool calls require user confirmation before execution.

                    - `BetaManagedAgentsAutoPolicy object`

                      The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

              - `BetaManagedAgentsMCPToolset object`
                - `type: "mcp_toolset"`
                - `configs: array of BetaManagedAgentsMCPToolConfig`
                  - `enabled: boolean`
                  - `name: string`
                  - `permission_policy: BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy`

                    Permission policy for tool execution.

                    - `BetaManagedAgentsAlwaysAllowPolicy object`

                      Tool calls are automatically approved without user confirmation.

                    - `BetaManagedAgentsAlwaysAskPolicy object`

                      Tool calls require user confirmation before execution.

                    - `BetaManagedAgentsAutoPolicy object`

                      The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

                - `default_config: BetaManagedAgentsMCPToolsetDefaultConfig`

                  Resolved default configuration for all tools from an MCP server.

                  - `enabled: boolean`
                  - `permission_policy: BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy`

                    Permission policy for tool execution.

                    - `BetaManagedAgentsAlwaysAllowPolicy object`

                      Tool calls are automatically approved without user confirmation.

                    - `BetaManagedAgentsAlwaysAskPolicy object`

                      Tool calls require user confirmation before execution.

                    - `BetaManagedAgentsAutoPolicy object`

                      The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

                - `mcp_server_name: string`
              - `BetaManagedAgentsCustomTool object`

                A custom tool as returned in API responses.

                - `type: "custom"`
                - `description: string`
                - `input_schema: BetaManagedAgentsCustomToolInputSchema`

                  JSON Schema for custom tool input parameters.

                  - `type: "object"`
                  - `properties: optional map[unknown] or null`
                  - `required: optional array of string or null`
                - `name: string`
                - `permission_policy: optional BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy`

                  Permission policy for this tool. Can be absent when none was set, which means always_allow.

                  - `BetaManagedAgentsAlwaysAllowPolicy object`

                    Tool calls are automatically approved without user confirmation.

                  - `BetaManagedAgentsAlwaysAskPolicy object`

                    Tool calls require user confirmation before execution.

                  - `BetaManagedAgentsAutoPolicy object`

                    The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

              - `BetaManagedAgentsMemoryToolset20261030 object`

                The memory toolset of an agent, with every default filled in.

                - `type: "memory_toolset_20261030"`
                - `configs: array of BetaManagedAgentsMemoryToolConfig`

                  The entries the request sent, in its order. Empty if it sent none.

                  - `type: BetaManagedAgentsMemoryToolName`

                    The same value as `name`.

                    - `"memory_list"`
                    - `"memory_read"`
                    - `"memory_search"`
                    - `"memory_write"`
                    - `"memory_str_replace"`
                    - `"memory_append"`
                    - `"memory_delete"`
                  - `enabled: boolean`
                  - `name: BetaManagedAgentsMemoryToolName`

                    Memory tool identifier. `memory_list`, `memory_read` and `memory_search` read. `memory_write`, `memory_str_replace`, `memory_append` and `memory_delete` write.

                  - `permission_policy: BetaManagedAgentsAlwaysAllowPolicy or BetaManagedAgentsAlwaysAskPolicy or BetaManagedAgentsAutoPolicy`

                    Permission policy for tool execution.

                    - `BetaManagedAgentsAlwaysAllowPolicy object`

                      Tool calls are automatically approved without user confirmation.

                    - `BetaManagedAgentsAlwaysAskPolicy object`

                      Tool calls require user confirmation before execution.

                    - `BetaManagedAgentsAutoPolicy object`

                      The server decides each tool call individually: it judges, from the tool, its input, and the session content so far, whether the call is safe to execute or high-risk, and evaluates it to allow when judged safe and to deny when judged high-risk. A call the server cannot reach a judgement on evaluates to ask, or for some causes to deny, for example when the organization is out of credits or has reached a spend limit.

                - `default_config: BetaManagedAgentsAgentToolsetDefaultConfig`

                  Resolved default configuration for agent tools.

            - `version: number`

              Version of the agent the snapshot was taken from.

              format: int32

    - `name: string`

      Human-readable name of the agent.

    - `skills: array of BetaManagedAgentsSandboxSkill`

      Folders of skills available to the agent, with `{session_id}` filled in.

      - `BetaManagedAgentsSandboxPathSkill object`

        A folder in the session's sandbox that contains skills, as returned in API responses.

      - `BetaManagedAgentsS3MountSkill object`

        An S3 folder that contains skills, as returned in API responses.

    - `system: string or null`

      System prompt. Null if unset.

    - `tools: array of BetaManagedAgentsBedrockAgentTool`

      Tool configurations available to the agent.

      - `BetaManagedAgentsAgentToolset20260401 object`
      - `BetaManagedAgentsMCPToolset object`
      - `BetaManagedAgentsCustomTool object`

        A custom tool as returned in API responses.

      - `BetaManagedAgentsMemoryToolset20261030 object`

        The memory toolset of an agent, with every default filled in.

    - `version: number`

      Version of the agent the session was created from.

      format: int32

  - `archived_at: string or null`

    When the session was archived. Null if not archived.

    format: date-time

  - `budget: BetaManagedAgentsBudgetLimit or null`

    The session's enforced spend ceiling, or null when no budget is set. The field can also be absent: read that as no budget.

    - `type: "limit"`
    - `max_list_cost: BetaMonetaryAmount`

      Maximum list cost the session may accrue. List price is used regardless of any negotiated discount, so the cap fires at or before the actual charge.

      - `amount: string`

        Amount in minor units of the currency, as an integer decimal string with no leading zeros: "2500" is $25.00 and "50" is fifty cents. A string rather than a number so no float rounding is ever applied.

        maxLength: 19, pattern: `^(0|[1-9]\d*)$`

      - `currency: BetaCurrency`

        Uppercase ISO-4217 currency code. `USD` is the only currency currently supported; the accepted set is closed and grows only when a new currency is priced.

  - `created_at: string`

    When the session was created.

    format: date-time

  - `created_by: BetaManagedAgentsCallerIdentity or null`

    The caller that created the session. Null when no creator was recorded.

    - `BetaManagedAgentsPersonActor object`

      A person who signed in through an identity provider.

      - `type: "person_actor"`
      - `issuer: string`

        The person's identity provider.

        maxLength: 512

      - `subject: string`

        The person's subject at that identity provider.

        maxLength: 1024

    - `BetaManagedAgentsRoleActor object`

      An IAM role.

      - `type: "role_actor"`
      - `arn: string`

        The IAM role's ARN.

        maxLength: 768

      - `role_id: string`

        The IAM role's unique ID.

        maxLength: 128

    - `BetaManagedAgentsIAMUserActor object`

      An IAM user.

      - `type: "iam_user_actor"`
      - `arn: string`

        The IAM user's ARN at the time of the request. Renaming the user changes its ARN and not its ID.

        maxLength: 768

      - `iam_user_id: string`

        The IAM user's unique ID.

        maxLength: 128

    - `BetaManagedAgentsRootUserActor object`

      The root user of an AWS account.

      - `type: "root_user_actor"`
      - `arn: string`

        The root user's ARN.

        maxLength: 768

  - `environment_id: string`

    ARN of the sandbox where the session's built-in tools run.

  - `metadata: map[string]`

    Arbitrary key-value metadata.

  - `outcome_evaluations: array of BetaManagedAgentsOutcomeEvaluationResource`

    Per-outcome evaluation state. Amazon Bedrock does not support outcomes, so the list is empty unless the session already holds one.

    - `type: "outcome_evaluation"`
    - `completed_at: string or null`

      When the outcome reached a terminal result. Null while `pending`/`running`/`evaluating`.

      format: date-time

    - `description: string`

      What the agent should produce.

    - `explanation: string or null`

      Grader's verdict text from the most recent evaluation. For `satisfied`, explains why criteria are met; for `needs_revision` (intermediate), what's missing; for `failed`, why unrecoverable.

    - `iteration: number`

      0-indexed revision cycle the outcome is currently on.

      format: int32

    - `outcome_id: string`

      Server-generated outc_ ID for this outcome.

    - `result: string`

      Current evaluation state. `pending` before the agent begins work; `running` while producing or revising; `evaluating` while the grader scores; `satisfied`/`max_iterations_reached`/`failed`/`interrupted` are terminal.

  - `resource_arn: string or null`

    ARN of the session itself, not of an IAM role. It never changes. Null for a session that was created without one.

    maxLength: 512

  - `resources: array of BetaManagedAgentsBedrockSessionResource`

    Resources of the session's sandbox. They cannot be changed after the session is created.

    - `BetaManagedAgentsBedrockMemoryStoreResource object`, described above
    - `BetaManagedAgentsS3MountResource object`

      An S3 folder mounted into the session's sandbox.

      - `type: "s3_mount"`
      - `id: string`

        Unique identifier of the resource.

        pattern: `^sesrsc_(local_)?01[1-9A-HJ-NP-Za-km-z]{22}$`

      - `created_at: string`

        When the resource was created.

        format: date-time

      - `description: string or null`

        What the folder holds. Null if unset.

      - `instructions: string or null`

        How the agent should use the folder. Null if unset.

      - `is_output: boolean`

        Whether the agent writes finished work here.

      - `mount_as: "read_write" or "read_only"`

        The mode the folder is mounted in each time the sandbox starts, as set when the session was created. It does not report the folder's current mode.

        - `"read_write"`
        - `"read_only"`
      - `mount_path: string`

        Where the folder is mounted in the sandbox.

      - `region: string`

        AWS Region of the bucket.

      - `s3_uri: string`

        The S3 folder, with `{session_id}` filled in and exactly one trailing `/`.

      - `updated_at: string`

        When the resource was last updated.

        format: date-time

    - `BetaManagedAgentsS3ObjectResource object`

      One S3 object copied into the session's sandbox.

      - `type: "s3_object"`
      - `id: string`

        Unique identifier of the resource.

        pattern: `^sesrsc_(local_)?01[1-9A-HJ-NP-Za-km-z]{22}$`

      - `created_at: string`

        When the resource was created.

        format: date-time

      - `description: string or null`

        What the file holds. Null if unset.

      - `instructions: string or null`

        How the agent should use the file. Null if unset.

      - `mount_path: string`

        Full path of the copied file in the sandbox.

      - `region: string`

        AWS Region of the bucket.

      - `s3_uri: string`

        The S3 object, with `{session_id}` filled in.

      - `updated_at: string`

        When the resource was last updated.

        format: date-time

    - `BetaManagedAgentsSandboxPathResource object`

      A folder or file that the session's sandbox already holds.

      - `type: "sandbox_path"`
      - `id: string`

        Unique identifier of the resource.

        pattern: `^sesrsc_(local_)?01[1-9A-HJ-NP-Za-km-z]{22}$`

      - `created_at: string`

        When the resource was created.

        format: date-time

      - `description: string or null`

        What the path holds. Null if unset.

      - `instructions: string or null`

        How the agent should use the path. Null if unset.

      - `is_output: boolean`

        Whether the agent writes finished work here.

      - `path: string`

        Absolute path of the folder or file.

      - `updated_at: string`

        When the resource was last updated.

        format: date-time

  - `stats: BetaManagedAgentsSessionStats`

    Timing statistics for the session.

    - `active_seconds: optional number`

      Cumulative time in seconds the session spent in `running` status. Excludes idle time.

      format: double

    - `duration_seconds: optional number`

      Elapsed time since session creation in seconds. For terminated sessions, frozen at the final update.

      format: double

  - `status: "rescheduling" or "running" or "idle" or "terminated"`

    Current status of the session.

    - `"rescheduling"`

      Transient error occurred, retrying automatically.

    - `"running"`

      Agent is actively executing.

    - `"idle"`

      Agent is waiting for input, including user messages or tool confirmations. Sessions start in idle.

    - `"terminated"`

      Session has ended, either due to an error or completion.

  - `title: string or null`

    Human-readable session title. Null until set.

  - `updated_at: string`

    When the session was last updated.

    format: date-time

  - `usage: BetaManagedAgentsSessionUsage`

    Cumulative token usage for the session.

    - `active_seconds: optional number`

      Cumulative time in seconds during which the session had at least one thread in running status. Overlapping activity from concurrent threads is counted once, unlike `stats.active_seconds`, which sums each thread's own active time. This is the duration the session's runtime cost is priced on.

      format: double

    - `cache_creation: optional BetaManagedAgentsCacheCreationUsage`

      Tokens used to create prompt cache entries, broken down by cache TTL.

      - `ephemeral_1h_input_tokens: optional number`

        Tokens used to create 1-hour ephemeral cache entries.

        format: int64

      - `ephemeral_5m_input_tokens: optional number`

        Tokens used to create 5-minute ephemeral cache entries.

        format: int64

    - `cache_read_input_tokens: optional number`

      Total tokens read from prompt cache.

      format: int64

    - `input_tokens: optional number`

      Total input tokens consumed across all turns.

      format: int64

    - `list_cost: optional BetaMonetaryAmount or null`

      Cumulative list cost of the session across all turns, priced at public list rates. Absent until cost tracking is available for the session.

    - `output_tokens: optional number`

      Total output tokens generated across all turns.

      format: int64

    - `server_tool_use: optional BetaManagedAgentsServerToolUsage or null`

      Cumulative server-executed tool usage across all turns. Absent until server-tool tracking is available for the session.

      - `web_fetch_requests: optional number`

        Number of server-executed web fetch requests.

        format: int32

      - `web_search_requests: optional number`

        Number of server-executed web search requests.

        format: int32

  - `working_directory: string`

    Absolute path in the sandbox where the session's built-in tools start.

  - `execution_identity: optional BetaManagedAgentsBedrockExecutionIdentity or null`

    The IAM role that the session runs as, as an object: `{"type": "aws_role", "role_arn": "<role ARN>"}`. The role is set when the session is created and does not change. It is not the execution role of the sandbox that `environment_id` names. This field is null only for a session that was stored with no role, which no request can create.

    - `BetaManagedAgentsAWSRoleExecutionIdentity object`

      An AWS IAM role principal as returned in API responses.

      - `type: "aws_role"`
      - `role_arn: string`

        The IAM role's ARN.

### Beta Managed Agents Bedrock Session Agent

- `BetaManagedAgentsBedrockSessionAgent object`

  Resolved `agent` definition for a `session` on Amazon Bedrock. Snapshot of the `agent` at `session` creation time.

  - `type: "agent"`
  - `id: string`

    Unique identifier of the agent.

  - `description: string or null`

    Description of what the agent does. Null if unset.

  - `mcp_servers: array of BetaManagedAgentsGatewayMCPServer`

    MCP servers the agent connects to.

    - `BetaManagedAgentsAWSAgentCoreGatewayMCPServer object`, described above
  - `model: BetaManagedAgentsModelConfig`

    Model the agent uses.

    - `id: BetaManagedAgentsModel`

      The model that will power your agent.

      See [models](../../../api-guides/models/overview.md) for additional details and options.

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
    - `effort: optional BetaManagedAgentsEffortLow or BetaManagedAgentsEffortMedium or BetaManagedAgentsEffortHigh or 2 more`

      How hard Claude works on each inference call. One of `low`, `medium`, `high`, `xhigh`, `max`. Always present; resolved to the per-model default at save time when not supplied.

      - `BetaManagedAgentsEffortLow object`

        Low effort. Favors latency over reasoning depth.

        - `type: "low"`
      - `BetaManagedAgentsEffortMedium object`

        Medium effort. Balances latency and reasoning depth.

        - `type: "medium"`
      - `BetaManagedAgentsEffortHigh object`

        High effort. Favors reasoning depth.

        - `type: "high"`
      - `BetaManagedAgentsEffortXHigh object`

        Extra-high effort. Not all models accept this level.

        - `type: "xhigh"`
      - `BetaManagedAgentsEffortMax object`

        Maximum effort. Favors reasoning depth over latency.

        - `type: "max"`
    - `inference_geo: optional string`

      Geographic region for model inference. When unset, requests fall through to the workspace's default_inference_geo.

    - `speed: optional "standard" or "fast"`

      Inference speed mode. `fast` provides significantly faster output token generation at premium pricing. Defaults to `standard`. Not all models support `fast`; invalid combinations are rejected at create time.

      - `"standard"`
      - `"fast"`
  - `multiagent: BetaManagedAgentsBedrockSessionMultiagent or null`

    Resolved multiagent orchestration configuration. Null when the agent is single-threaded.

    - `BetaManagedAgentsBedrockSessionMultiagentCoordinator object`, described above
  - `name: string`

    Human-readable name of the agent.

  - `skills: array of BetaManagedAgentsSandboxSkill`

    Folders of skills available to the agent, with `{session_id}` filled in.

    - `BetaManagedAgentsSandboxPathSkill object`

      A folder in the session's sandbox that contains skills, as returned in API responses.

    - `BetaManagedAgentsS3MountSkill object`

      An S3 folder that contains skills, as returned in API responses.

  - `system: string or null`

    System prompt. Null if unset.

  - `tools: array of BetaManagedAgentsBedrockAgentTool`

    Tool configurations available to the agent.

    - `BetaManagedAgentsAgentToolset20260401 object`
    - `BetaManagedAgentsMCPToolset object`
    - `BetaManagedAgentsCustomTool object`

      A custom tool as returned in API responses.

    - `BetaManagedAgentsMemoryToolset20261030 object`

      The memory toolset of an agent, with every default filled in.

  - `version: number`

    Version of the agent the session was created from.

    format: int32

### Beta Managed Agents Bedrock Session Agent Update

- `BetaManagedAgentsBedrockSessionAgentUpdate object`

  Mid-session agent configuration update. Only `tools` and `mcp_servers` are updatable. Full replacement: the provided array becomes the new value. To preserve existing entries, GET the session, modify the array, and POST it back.

  - `mcp_servers: optional array of BetaManagedAgentsGatewayMCPServerParams or null`

    Replacement MCP server list. Full replacement: the provided array becomes the new value. Send an empty array or null to clear; omit to preserve.

    - `BetaManagedAgentsAWSAgentCoreGatewayMCPServerParams object`, described above
  - `tools: optional array of BetaManagedAgentsBedrockAgentToolParams or null`

    Replacement tool list. Full replacement: the provided array becomes the new value. Send an empty array or null to clear; omit to preserve. `web_fetch` and `web_search` are not supported on Amazon Bedrock: a `configs` entry that names either fails with a 400 error.

    - `BetaManagedAgentsAgentToolset20260401Params object`, described above
    - `BetaManagedAgentsMCPToolsetParams object`, described above
    - `BetaManagedAgentsCustomToolParams object`, described above
    - `BetaManagedAgentsMemoryToolset20261030Params object`, described above

### Beta Managed Agents Bedrock Session Initial Event Params

- `BetaManagedAgentsBedrockSessionInitialEventParams = BetaManagedAgentsBedrockUserMessageEventParams`

  An event sent to the `session` immediately after it is created on Amazon Bedrock.

  - `BetaManagedAgentsBedrockUserMessageEventParams object`

    Parameters for sending a user message to the session.

    - `type: "user.message"`
    - `content: array of BetaManagedAgentsBedrockUserContentBlock`

      Array of content blocks for the user message.

      - `BetaManagedAgentsTextBlock object`

        Regular text content.

        - `type: "text"`
        - `text: string`

          The text content.

          minLength: 1

      - `BetaManagedAgentsBedrockImageBlock object`

        Image content, specified directly as base64 data. Amazon Bedrock does not take an image by URL or by file ID.

        - `type: "image"`
        - `source: BetaManagedAgentsBedrockImageSource`

          The source of the image data.

          - `BetaManagedAgentsBase64ImageSource object`

            Base64-encoded image data.

            - `type: "base64"`
            - `data: string`

              Base64-encoded image data.

              minLength: 1

            - `media_type: string`

              MIME type of the image (e.g., "image/png", "image/jpeg", "image/gif", "image/webp").

              minLength: 1

      - `BetaManagedAgentsBedrockDocumentBlock object`

        Document content, specified directly as base64 data or as text. Amazon Bedrock does not take a document by URL or by file ID. A base64 document must be a PDF, with `media_type` set to `application/pdf`.

        - `type: "document"`
        - `source: BetaManagedAgentsBedrockDocumentSource`

          The source of the document data.

          - `BetaManagedAgentsBase64DocumentSource object`

            Base64-encoded document data.

            - `type: "base64"`
            - `data: string`

              Base64-encoded document data.

              minLength: 1

            - `media_type: string`

              MIME type of the document (e.g., "application/pdf").

              minLength: 1

          - `BetaManagedAgentsPlainTextDocumentSource object`

            Plain text document content.

            - `type: "text"`
            - `data: string`

              The plain text content.

              minLength: 1

            - `media_type: "text/plain"`

              MIME type of the text content. Must be "text/plain".

        - `context: optional string or null`

          Additional context about the document for the model.

        - `title: optional string or null`

          The title of the document.

### Beta Managed Agents Bedrock Session List Item

- `BetaManagedAgentsBedrockSessionListItem object`

  A Managed Agents `session` on Amazon Bedrock, as the list of sessions returns it. This type has only these fields. Of a session's resources, a list shows only the memory stores, each as its type tag and two IDs. To read the other fields, such as `metadata`, `stats`, the full `agent` and every resource in full, retrieve the session by its `id`.

  - `type: "session"`
  - `id: string`

    Unique identifier of the session.

    maxLength: 64, pattern: `^sesn_(local_)?01[1-9A-HJ-NP-Za-km-z]{22,}$`

  - `agent: BetaManagedAgentsBedrockSessionListItemAgent`

    The ID and the version of the agent that the session was created from. Retrieve the session to read its copy of the agent.

    - `id: string`

      Unique identifier of the agent.

    - `version: number`

      Version of the agent the session was created from.

      format: int32

  - `archived_at: string or null`

    When the session was archived. Null if not archived.

    format: date-time

  - `created_at: string`

    When the session was created.

    format: date-time

  - `created_by_me: boolean`

    True when the caller that made this list request created the session. Otherwise false.

  - `resource_arn: string or null`

    ARN of the session itself, not of an IAM role. It never changes. Null for a session that was created without one.

    maxLength: 512

  - `resources: array of BetaManagedAgentsBedrockSessionListItemResource`

    The session's memory store resources, each as its type tag and two IDs. A list shows no other kind of resource: a session whose resources are all of other kinds has an empty list here. Retrieve the session to read every resource in full.

    - `BetaManagedAgentsBedrockSessionListItemMemoryStoreResource object`

      A memory store attached to a `session`, as the list of sessions on Amazon Bedrock returns it: the type tag and the two IDs only. Retrieve the session to read the resource's other fields.

      - `type: "memory_store"`
      - `id: string`

        Unique identifier of the resource.

        pattern: `^sesrsc_(local_)?01[1-9A-HJ-NP-Za-km-z]{22}$`

      - `memory_store_id: string`

        ID of the attached memory store (`memstore_...`).

  - `status: "rescheduling" or "running" or "idle" or "terminated"`

    Current status of the session.

    - `"rescheduling"`

      Transient error occurred, retrying automatically.

    - `"running"`

      Agent is actively executing.

    - `"idle"`

      Agent is waiting for input, including user messages or tool confirmations. Sessions start in idle.

    - `"terminated"`

      Session has ended, either due to an error or completion.

  - `title: string or null`

    Human-readable session title. Null until set.

  - `updated_at: string`

    When the session was last updated.

    format: date-time

  - `usage: BetaManagedAgentsBedrockSessionListItemUsage or null`

    Cumulative token usage for the session. A list returns only `input_tokens` and `output_tokens`.

    - `input_tokens: optional number`

      Total input tokens consumed across all turns.

      format: int64

    - `output_tokens: optional number`

      Total output tokens generated across all turns.

      format: int64

### Beta Managed Agents Bedrock Session List Item Agent

- `BetaManagedAgentsBedrockSessionListItemAgent object`

  The agent of a `session` in the list of sessions on Amazon Bedrock: its ID and version only.

  - `id: string`

    Unique identifier of the agent.

  - `version: number`

    Version of the agent the session was created from.

    format: int32

### Beta Managed Agents Bedrock Session List Item Memory Store Resource

- `BetaManagedAgentsBedrockSessionListItemMemoryStoreResource object`, described above

### Beta Managed Agents Bedrock Session List Item Resource

- `BetaManagedAgentsBedrockSessionListItemResource = BetaManagedAgentsBedrockSessionListItemMemoryStoreResource`

  A resource of a `session`, as the list of sessions on Amazon Bedrock returns it.

  - `BetaManagedAgentsBedrockSessionListItemMemoryStoreResource object`, described above

### Beta Managed Agents Bedrock Session List Item Usage

- `BetaManagedAgentsBedrockSessionListItemUsage object`

  Cumulative token usage for a `session` in the list of sessions on Amazon Bedrock: the input and output token counts only. Retrieve the session to read the other counts.

  - `input_tokens: optional number`

    Total input tokens consumed across all turns.

    format: int64

  - `output_tokens: optional number`

    Total output tokens generated across all turns.

    format: int64

### Beta Managed Agents Bedrock Session Multiagent

- `BetaManagedAgentsBedrockSessionMultiagent = BetaManagedAgentsBedrockSessionMultiagentCoordinator`

  Resolved multiagent orchestration configuration as returned on a `session` on Amazon Bedrock.

  - `BetaManagedAgentsBedrockSessionMultiagentCoordinator object`

    Resolved coordinator topology with full agent definitions for each roster member.

    - `type: "coordinator"`
    - `agents: array of BetaManagedAgentsBedrockSessionRosterEntry`

      Full `agent` definitions the coordinator may spawn as session threads.

      - `BetaManagedAgentsBedrockSessionThreadAgent object`

        Resolved `agent` definition for a single `session_thread` on Amazon Bedrock. Snapshot of the agent at thread creation time. The multiagent roster is not repeated here; read it from the session's `agent`.

        - `type: "agent"`
        - `id: string`

          Unique identifier of the agent.

        - `description: string or null`

          Description of what the agent does. Null if unset.

        - `mcp_servers: array of BetaManagedAgentsGatewayMCPServer`

          MCP servers the agent connects to.

          - `BetaManagedAgentsAWSAgentCoreGatewayMCPServer object`, described above
        - `model: BetaManagedAgentsModelConfig`

          Model the agent uses.

          - `id: BetaManagedAgentsModel`

            The model that will power your agent.

            See [models](../../../api-guides/models/overview.md) for additional details and options.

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
          - `effort: optional BetaManagedAgentsEffortLow or BetaManagedAgentsEffortMedium or BetaManagedAgentsEffortHigh or 2 more`

            How hard Claude works on each inference call. One of `low`, `medium`, `high`, `xhigh`, `max`. Always present; resolved to the per-model default at save time when not supplied.

            - `BetaManagedAgentsEffortLow object`

              Low effort. Favors latency over reasoning depth.

              - `type: "low"`
            - `BetaManagedAgentsEffortMedium object`

              Medium effort. Balances latency and reasoning depth.

              - `type: "medium"`
            - `BetaManagedAgentsEffortHigh object`

              High effort. Favors reasoning depth.

              - `type: "high"`
            - `BetaManagedAgentsEffortXHigh object`

              Extra-high effort. Not all models accept this level.

              - `type: "xhigh"`
            - `BetaManagedAgentsEffortMax object`

              Maximum effort. Favors reasoning depth over latency.

              - `type: "max"`
          - `inference_geo: optional string`

            Geographic region for model inference. When unset, requests fall through to the workspace's default_inference_geo.

          - `speed: optional "standard" or "fast"`

            Inference speed mode. `fast` provides significantly faster output token generation at premium pricing. Defaults to `standard`. Not all models support `fast`; invalid combinations are rejected at create time.

            - `"standard"`
            - `"fast"`
        - `name: string`

          Human-readable name of the agent.

        - `skills: array of BetaManagedAgentsSandboxSkill`

          Folders of skills available to the agent, with `{session_id}` filled in.

          - `BetaManagedAgentsSandboxPathSkill object`

            A folder in the session's sandbox that contains skills, as returned in API responses.

            - `type: "sandbox_path"`
            - `path: string`

              Absolute path of the folder.

          - `BetaManagedAgentsS3MountSkill object`, described above
        - `system: string or null`

          System prompt. Null if unset.

        - `tools: array of BetaManagedAgentsBedrockAgentTool`

          Tool configurations available to the agent.

          - `BetaManagedAgentsAgentToolset20260401 object`, described above
          - `BetaManagedAgentsMCPToolset object`, described above
          - `BetaManagedAgentsCustomTool object`, described above
          - `BetaManagedAgentsMemoryToolset20261030 object`, described above
        - `version: number`

          Version of the agent the snapshot was taken from.

          format: int32

### Beta Managed Agents Bedrock Session Multiagent Coordinator

- `BetaManagedAgentsBedrockSessionMultiagentCoordinator object`, described above

### Beta Managed Agents Bedrock Session Resource

- `BetaManagedAgentsBedrockSessionResource = BetaManagedAgentsBedrockMemoryStoreResource or BetaManagedAgentsS3MountResource or BetaManagedAgentsS3ObjectResource or BetaManagedAgentsSandboxPathResource`

  A resource of a session's sandbox on Amazon Bedrock, as returned in API responses.

  - `BetaManagedAgentsBedrockMemoryStoreResource object`, described above
  - `BetaManagedAgentsS3MountResource object`, described above
  - `BetaManagedAgentsS3ObjectResource object`, described above
  - `BetaManagedAgentsSandboxPathResource object`, described above

### Beta Managed Agents Bedrock Session Resource Params

- `BetaManagedAgentsBedrockSessionResourceParams = BetaManagedAgentsMemoryStoreResourceParam or BetaManagedAgentsS3MountResourceParams or BetaManagedAgentsS3ObjectResourceParams or BetaManagedAgentsSandboxPathResourceParams`

  A resource for a session's sandbox on Amazon Bedrock. With any type but `memory_store`, the session's agent must have the `read` tool enabled, or the create-session request fails with a 400 error.

  - `BetaManagedAgentsMemoryStoreResourceParam object`

    Parameters for attaching a memory store to an agent session.

    - `type: "memory_store"`
    - `memory_store_id: string`

      The memory store ID (memstore_...). Must belong to the caller's organization and workspace.

      pattern: `^memstore_[a-zA-Z0-9_]+$`

    - `access: optional "read_write" or "read_only" or null`

      Access mode for the mounted store. Defaults to read_write. read_only mounts the store as a read-only filesystem.

      - `"read_write"`
      - `"read_only"`
    - `instructions: optional string or null`

      Per-attachment guidance for the agent on how to use this store. Rendered into the memory section of the system prompt. Max 4096 chars.

      maxLength: 4096

  - `BetaManagedAgentsS3MountResourceParams object`

    An S3 folder to mount into the session's sandbox. It is mounted each time the sandbox starts. If S3 folders and files are not turned on for your account, the create-session request fails with a 400 error: ask your AWS contact. The session's `environment_id` must name an AgentCore Runtime on platform version V2, or an endpoint of one, and that runtime's image must be able to mount S3 folders (the Claude Managed Agents for Amazon Bedrock guide shows how to build one). Otherwise the create-session request fails with a 400 error, or every start of the sandbox fails with `s3_mount_error`. The session's agent must have the `read` tool enabled.

    - `type: "s3_mount"`
    - `mount_as: "read_write" or "read_only"`

      The mode the folder is mounted in each time the sandbox starts. Required, so no folder starts writable unless you ask for it. In a `read_write` folder a tool can create, replace and delete files, but cannot append to or rename them. A save that appends, renames or changes a file in place fails and can leave the file empty, so a tool should build the file elsewhere and copy it in.

      This is only the starting mode. Code in the sandbox may be able to mount the folder again in the other mode, and can call S3 directly as the execution role of the sandbox that `environment_id` names. That role is not the one in `execution_identity`. To keep a folder read-only, give the sandbox's execution role no write access to it.

      In either mode, the sandbox's execution role must be able to list and read the folder. A folder that it can write but not read can mount while it is empty, and then fail at every start with `s3_access_denied_error` once it holds a file.

      - `"read_write"`
      - `"read_only"`
    - `mount_path: string`

      Where the folder is mounted in the sandbox: a path under `/mnt/` of letters, digits, `.`, `_`, `-` and `/`, with no empty, "." or ".." segment and no trailing `/`. Up to 1024 characters, and up to 255 characters in each segment. A segment is the text between two `/`, or the text after the last `/`. Not `/mnt/workspace` or anything under it.

      maxLength: 1024, pattern: `^/mnt(/[A-Za-z0-9._-]+)+$`

    - `region: string`

      AWS Region of the bucket, such as `us-east-1`.

      minLength: 1, maxLength: 32, pattern: `^[a-z]{2}(-[a-z]+)+-[0-9]+$`

    - `s3_uri: string`

      The S3 folder, as `s3://bucket/folder/` with one or more folder names. Up to 1024 characters, with any `{session_id}` filled in. The bucket must be a general purpose bucket. Use the bucket's name, not an access point alias. A folder name can be the template variable `{session_id}`. Send those characters as written: the service replaces them with the session's ID when the session is created.

      maxLength: 1024, pattern: `^s3://[a-z0-9][a-z0-9.-]{1,61}[a-z0-9](/(\{session_id\}|[A-Za-z0-9][A-Za-z0-9._-]{0,254}))+/?$`

    - `description: optional string or null`

      What the folder holds. Given to the model as context. Up to 1024 characters.

      maxLength: 1024

    - `instructions: optional string or null`

      How the agent should use the folder. Given to the model as context. Up to 4096 characters.

      maxLength: 4096

    - `is_output: optional boolean or null`

      Whether the agent writes finished work here. If true, the model is told to put finished work there. Defaults to false, which null also selects. Needs `mount_as` to be `read_write`.

  - `BetaManagedAgentsS3ObjectResourceParams object`

    One S3 object to copy into the session's sandbox. It is copied when the sandbox first starts, and again at a later start only if the copy is gone. To keep a changed file, have the agent save it in an `s3_mount` folder mounted `read_write`. An object can be up to 100 MB, and the objects of one session up to 250 MB in all, where 1 MB is 1,000,000 bytes. If S3 folders and files are not turned on for your account, the create-session request fails with a 400 error: ask your AWS contact. The session's `environment_id` must name an AgentCore Runtime on platform version V2, or an endpoint of one, and that runtime's image must support S3 folders and files (the Claude Managed Agents for Amazon Bedrock guide shows how to build one). Otherwise the create-session request fails with a 400 error, or every start of the sandbox fails with `s3_copy_error`. The session's agent must have the `read` tool enabled. The sandbox's execution role must be able to read the object. That role is not the one in `execution_identity`.

    - `type: "s3_object"`
    - `mount_path: string`

      Full path of the copied file, its name included: a path under `/mnt/` of letters, digits, `.`, `_`, `-` and `/`, with no empty, "." or ".." segment and no trailing `/`. Up to 1024 characters, and up to 255 characters in each segment. A segment is the text between two `/`, or the text after the last `/`. Not `/mnt/workspace` itself; a path under it is accepted. The copy fails with `s3_copy_error` if the session's tools cannot write there, so use a path they can write to, such as one under `/mnt/workspace`. It fails with `mount_path_conflict_error` if the path is on storage shared between sessions.

      maxLength: 1024, pattern: `^/mnt(/[A-Za-z0-9._-]+)+$`

    - `region: string`

      AWS Region of the bucket, such as `us-east-1`.

      minLength: 1, maxLength: 32, pattern: `^[a-z]{2}(-[a-z]+)+-[0-9]+$`

    - `s3_uri: string`

      The S3 object, as `s3://bucket/name` or `s3://bucket/folder/name`, with no trailing `/`. Up to 1024 bytes in total, with any `{session_id}` filled in, and up to 255 bytes in each name after the bucket. The bucket must be a general purpose bucket. Use the bucket's name, not an access point alias.

      Each folder name must begin with an ASCII letter or digit and hold only ASCII letters, digits, `.`, `_` and `-`.

      The object's own name is accepted if it follows the same rule. Other names can fail with a 400 error, as `Q3 report.xlsx` does, and a retry does not help. Copy the object to a name that follows the rule, and send that name. For more on object names, see the Claude Managed Agents for Amazon Bedrock guide.

      Any name after the bucket can instead be exactly the template variable `{session_id}`, with no other text in that name. Send those characters as written: the service replaces them with the session's ID when the session is created.

      maxLength: 1024, pattern: `^s3://[a-z0-9][a-z0-9.-]{1,61}[a-z0-9]/((\{session_id\}|[A-Za-z0-9][A-Za-z0-9._-]{0,254})/)*(\{session_id\}|[^\x00-\x20\x22-\x25\x2A\x2D\x2F\x3C\x3E\x3F\x5B-\x5E\x60\x7B-\x9F][^\x00-\x1F\x22-\x25\x2A\x2F\x3C\x3E\x3F\x5B-\x5E\x60\x7B-\x9F]{0,254})$`

    - `description: optional string or null`

      What the file holds. Given to the model as context. Up to 1024 characters.

      maxLength: 1024

    - `instructions: optional string or null`

      How the agent should use the file. Given to the model as context. Up to 4096 characters.

      maxLength: 4096

  - `BetaManagedAgentsSandboxPathResourceParams object`

    A folder or file that the session's sandbox already holds. Nothing is mounted, and the path is not checked to exist. The session's agent must have the `read` tool enabled.

    - `type: "sandbox_path"`
    - `path: string`

      Absolute path of the folder or file. Up to 1024 printable ASCII characters, with no ".." segment and no template variable.

      minLength: 1, maxLength: 1024, pattern: `^/[\x20-\x7E]*$`

    - `description: optional string or null`

      What the path holds. Given to the model as context. Up to 1024 characters.

      maxLength: 1024

    - `instructions: optional string or null`

      How the agent should use the path. Given to the model as context. Up to 4096 characters.

      maxLength: 4096

    - `is_output: optional boolean or null`

      Whether the agent writes finished work here. If true, the model is told to put finished work there. Defaults to false, which null also selects.

### Beta Managed Agents Bedrock Session Roster Entry

- `BetaManagedAgentsBedrockSessionRosterEntry = BetaManagedAgentsBedrockSessionThreadAgent`

  A session-resolved multiagent roster entry.

  - `BetaManagedAgentsBedrockSessionThreadAgent object`, described above

### Beta Managed Agents Bedrock Session Thread Agent

- `BetaManagedAgentsBedrockSessionThreadAgent object`, described above

### Beta Managed Agents Bedrock Session Updated Event

- `BetaManagedAgentsBedrockSessionUpdatedEvent object`

  Emitted when a session update changed at least one field. The new configuration applies from the next turn.

  - `type: "session.updated"`
  - `id: string`

    Unique identifier for this event.

    pattern: `^sevt_(local_)?01[1-9A-HJ-NP-Za-km-z]{22}$`

  - `processed_at: string`

    Timestamp when the update was applied.

    format: date-time

  - `sent_by: BetaManagedAgentsCallerIdentity or null`

    The caller that made the update. Null when none was recorded.

    - `BetaManagedAgentsPersonActor object`, described above
    - `BetaManagedAgentsRoleActor object`, described above
    - `BetaManagedAgentsIAMUserActor object`, described above
    - `BetaManagedAgentsRootUserActor object`, described above
  - `agent: optional BetaManagedAgentsBedrockSessionAgent`

    The session's effective agent configuration after the update. Present only when the update changed `agent` (tools or mcp_servers); when present it is the full materialised snapshot, not a diff.

    - `type: "agent"`
    - `id: string`

      Unique identifier of the agent.

    - `description: string or null`

      Description of what the agent does. Null if unset.

    - `mcp_servers: array of BetaManagedAgentsGatewayMCPServer`

      MCP servers the agent connects to.

      - `BetaManagedAgentsAWSAgentCoreGatewayMCPServer object`, described above
    - `model: BetaManagedAgentsModelConfig`

      Model the agent uses.

      - `id: BetaManagedAgentsModel`

        The model that will power your agent.

        See [models](../../../api-guides/models/overview.md) for additional details and options.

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
      - `effort: optional BetaManagedAgentsEffortLow or BetaManagedAgentsEffortMedium or BetaManagedAgentsEffortHigh or 2 more`

        How hard Claude works on each inference call. One of `low`, `medium`, `high`, `xhigh`, `max`. Always present; resolved to the per-model default at save time when not supplied.

        - `BetaManagedAgentsEffortLow object`

          Low effort. Favors latency over reasoning depth.

          - `type: "low"`
        - `BetaManagedAgentsEffortMedium object`

          Medium effort. Balances latency and reasoning depth.

          - `type: "medium"`
        - `BetaManagedAgentsEffortHigh object`

          High effort. Favors reasoning depth.

          - `type: "high"`
        - `BetaManagedAgentsEffortXHigh object`

          Extra-high effort. Not all models accept this level.

          - `type: "xhigh"`
        - `BetaManagedAgentsEffortMax object`

          Maximum effort. Favors reasoning depth over latency.

          - `type: "max"`
      - `inference_geo: optional string`

        Geographic region for model inference. When unset, requests fall through to the workspace's default_inference_geo.

      - `speed: optional "standard" or "fast"`

        Inference speed mode. `fast` provides significantly faster output token generation at premium pricing. Defaults to `standard`. Not all models support `fast`; invalid combinations are rejected at create time.

        - `"standard"`
        - `"fast"`
    - `multiagent: BetaManagedAgentsBedrockSessionMultiagent or null`

      Resolved multiagent orchestration configuration. Null when the agent is single-threaded.

      - `BetaManagedAgentsBedrockSessionMultiagentCoordinator object`, described above
    - `name: string`

      Human-readable name of the agent.

    - `skills: array of BetaManagedAgentsSandboxSkill`

      Folders of skills available to the agent, with `{session_id}` filled in.

      - `BetaManagedAgentsSandboxPathSkill object`

        A folder in the session's sandbox that contains skills, as returned in API responses.

      - `BetaManagedAgentsS3MountSkill object`

        An S3 folder that contains skills, as returned in API responses.

    - `system: string or null`

      System prompt. Null if unset.

    - `tools: array of BetaManagedAgentsBedrockAgentTool`

      Tool configurations available to the agent.

      - `BetaManagedAgentsAgentToolset20260401 object`
      - `BetaManagedAgentsMCPToolset object`
      - `BetaManagedAgentsCustomTool object`

        A custom tool as returned in API responses.

      - `BetaManagedAgentsMemoryToolset20261030 object`

        The memory toolset of an agent, with every default filled in.

    - `version: number`

      Version of the agent the session was created from.

      format: int32

  - `budget: optional BetaManagedAgentsBudgetLimit or null`

    The session's budget after the update: the new budget when set or replaced, or null when the update removed it. Present only when the update changed the budget.

    - `type: "limit"`
    - `max_list_cost: BetaMonetaryAmount`

      Maximum list cost the session may accrue. List price is used regardless of any negotiated discount, so the cap fires at or before the actual charge.

      - `amount: string`

        Amount in minor units of the currency, as an integer decimal string with no leading zeros: "2500" is $25.00 and "50" is fifty cents. A string rather than a number so no float rounding is ever applied.

        maxLength: 19, pattern: `^(0|[1-9]\d*)$`

      - `currency: BetaCurrency`

        Uppercase ISO-4217 currency code. `USD` is the only currency currently supported; the accepted set is closed and grows only when a new currency is priced.

  - `metadata: optional map[string]`

    The session's full metadata after the update, when this field has entries. If the field is absent or `{}`, the metadata did not change or was cleared. To get the metadata, read the session.

  - `title: optional string`

    The session's new title. Present only when the update changed it.

### Beta Managed Agents Bedrock System Message Event

- `BetaManagedAgentsBedrockSystemMessageEvent object`

  A mid-conversation system message event. Carries system-role content that is appended to the session as a `role: "system"` turn.

  - `type: "system.message"`
  - `id: string`

    Unique identifier for this event.

    pattern: `^sevt_(local_)?01[1-9A-HJ-NP-Za-km-z]{22}$`

  - `content: array of BetaManagedAgentsSystemContentBlock`

    System content blocks. Text-only.

    - `type: "text"`
    - `text: string`

      The text content.

      minLength: 1

  - `sent_by: BetaManagedAgentsCallerIdentity or null`

    The caller that sent this event. Null when no sender was recorded.

    - `BetaManagedAgentsPersonActor object`, described above
    - `BetaManagedAgentsRoleActor object`, described above
    - `BetaManagedAgentsIAMUserActor object`, described above
    - `BetaManagedAgentsRootUserActor object`, described above
  - `processed_at: optional string`

    Timestamp when this system message was processed. Omitted while the event is queued.

    format: date-time

### Beta Managed Agents S3 Mount Resource

- `BetaManagedAgentsS3MountResource object`, described above

### Beta Managed Agents S3 Mount Resource Params

- `BetaManagedAgentsS3MountResourceParams object`, described above

### Beta Managed Agents S3 Object Resource

- `BetaManagedAgentsS3ObjectResource object`, described above

### Beta Managed Agents S3 Object Resource Params

- `BetaManagedAgentsS3ObjectResourceParams object`, described above

### Beta Managed Agents Sandbox Path Resource

- `BetaManagedAgentsSandboxPathResource object`, described above

### Beta Managed Agents Sandbox Path Resource Params

- `BetaManagedAgentsSandboxPathResourceParams object`, described above

## Sessions › Events

### List Events

**GET** `/anthropic/v1/sessions/{session_id}/events`

Lists the session's events. The result of a built-in tool call can be a `user.tool_result` event or an `agent.tool_result` event, so handle both.

[Parameters, response and examples](sessions/events/list.md)

### Send Events

**POST** `/anthropic/v1/sessions/{session_id}/events`

Sends events to the session. Unless it holds only `user.interrupt` events, the request tries to start the session's sandbox if none is running. In a session that has an `s3_mount` or `s3_object` resource, the request does not wait for the sandbox: if the sandbox does not start, the request still succeeds. In such a session, `session.error` events report a failed mount or copy, or a `working_directory` that cannot be created, and can report other causes. Messages the session accepted are kept if the sandbox does not start, so do not send them again. In a session with no S3 resource and no S3 skills folder, the request can wait for the sandbox and fail if it does not start.

[Parameters, response and examples](sessions/events/send.md)

### Stream Events

**GET** `/anthropic/v1/sessions/{session_id}/events/stream`

Streams the session's events. The result of a built-in tool call can be a `user.tool_result` event or an `agent.tool_result` event, so handle both.

[Parameters, response and examples](sessions/events/stream.md)

## Sessions › Threads

### List Session Threads

**GET** `/anthropic/v1/sessions/{session_id}/threads`

List Session Threads

[Parameters, response and examples](sessions/threads/list.md)

### Get Session Thread

**GET** `/anthropic/v1/sessions/{session_id}/threads/{thread_id}`

Get Session Thread

[Parameters, response and examples](sessions/threads/retrieve.md)

### Archive Session Thread

**POST** `/anthropic/v1/sessions/{session_id}/threads/{thread_id}/archive`

Archive Session Thread

[Parameters, response and examples](sessions/threads/archive.md)

## Sessions › Threads › Events

### List Session Thread Events

**GET** `/anthropic/v1/sessions/{session_id}/threads/{thread_id}/events`

Lists the thread's events. The result of a built-in tool call can be a `user.tool_result` event or an `agent.tool_result` event, so handle both.

[Parameters, response and examples](sessions/threads/events/list.md)

### Stream Session Thread Events

**GET** `/anthropic/v1/sessions/{session_id}/threads/{thread_id}/stream`

Streams the thread's events. The result of a built-in tool call can be a `user.tool_result` event or an `agent.tool_result` event, so handle both.

[Parameters, response and examples](sessions/threads/events/stream.md)
