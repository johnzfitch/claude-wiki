# API reference

Every Claude API endpoint, plus errors, rate limits and versioning.

- [Beta headers](beta-headers.md): Access experimental features before they become part of the standard API with the `anthropic-beta` header or the SDK's `betas` parameter.
- [Beta](beta.md): Agents, Bedrock, Compliance, Deployment Runs, Deployments, Dreams, Environments, Files, Memory Stores, Messages, Models, Organization, Sessions, Skills, Tunnels, User Profiles, Vaults, Webhooks
- [IAM actions for Claude Platform on AWS](claude-platform-on-aws-iam-actions.md): IAM action reference for controlling access to Claude Platform on AWS through AWS policies.
- [Compliance API](compliance.md): Activities, Apps, Groups, Organizations
- [Claude API errors](errors.md): Understand the HTTP status codes, error response shape, and request IDs the Claude API returns, and handle errors with the SDK's typed exceptions.
- [Files](files.md): Delete File, Download File, List Files, Get File Metadata, Upload File
- [IAM permissions for Claude Models on Google Cloud (Anthropic managed)](google-cloud-managed-iam-permissions.md): Look up Google Cloud IAM permissions, predefined roles, and audit log types for Claude Models on Google Cloud (Anthropic managed).
- [Handle errors](handle-errors.md): Use the SDK to catch Claude API errors by error code, HTTP status, or connection failure and to handle an error that arrives in a stream.
- [IP addresses](ip-addresses.md): Anthropic services use fixed IP addresses for outbound and inbound connections. These addresses don't change without notice. Some traffic uses other addresses.
- [Messages](messages.md): Batches, Count tokens in a Message, Create a Message
- [Migrating to API version 2026-10-21](migration-2026-10-21.md): Upgrade a Claude API integration from API version 2023-06-01 to 2026-10-21: the SDK version to install and the code changes to make.
- [Models](models.md): List Models, Get a Model
- [Organization](organization.md): Academy, Analytics, API Keys, Compliance Settings, External Keys, Federation, Invites, Plugin Marketplaces, Plugins, Rate Limits, RBAC Groups, RBAC Roles, Get Current Organization, Service Accounts…
- [API overview](overview.md): Understand the Claude API's available endpoints, authentication headers, client SDKs, pagination, rate limits, and cloud platform access options.
- [Rate limits](rate-limits.md): To mitigate misuse and manage capacity on the API, limits are in place on how much an organization can use the Claude API.
- [Service tiers](service-tiers.md): Different tiers of service allow you to balance availability, performance, and predictable costs based on your application's needs.
- [Shared](shared.md)
- [Skills](skills.md): Create Skill, Delete Skill, List Skills, Get Skill, Versions
- [Supported regions](supported-regions.md): Check where Anthropic supports access to the Claude API.
- [User Profiles](user-profiles.md): Register the end customers that your platform serves, so each request can name who it's for.
- [API versions](versioning.md): When making API requests, you must send an `anthropic-version` request header. For example, `anthropic-version: 2026-10-21`. If you are using the client SDK, it sets this header for you.

## beta

- [Agents (Beta)](beta/agents.md): Archive Agent, Create Agent, List Agents, Get Agent, Update Agent, Versions
- [Bedrock (Beta)](beta/bedrock.md): Agents, Memory Stores, Sessions
- [Compliance (Beta)](beta/compliance.md): Review
- [Deployment Runs (Beta)](beta/deployment-runs.md): List Deployment Runs, Get Deployment Run
- [Deployments (Beta)](beta/deployments.md): Archive Deployment, Create Deployment, List Deployments, Pause Deployment, Get Deployment, Run Deployment Now, Unpause Deployment, Update Deployment
- [Dreams (Beta)](beta/dreams.md): Archive a Dream, Cancel a Dream, Create a Dream, List Dreams, Get a Dream
- [Environments (Beta)](beta/environments.md): Archive Environment, Create Environment, Delete Environment, List Environments, Get Environment, Update Environment, Work
- [Files (Beta)](beta/files.md): Delete File, Download File, List Files, Get File Metadata, Upload File
- [Memory Stores (Beta)](beta/memory-stores.md): Archive a Memory Store, Create a Memory Store, Delete a Memory Store, List Memory Stores, Memories, Memory Versions, Retrieve a Memory Store, Update a Memory Store
- [Messages (Beta)](beta/messages.md): Batches, Count tokens in a Message, Create a Message
- [Models (Beta)](beta/models.md): List Models, Get a Model
- [Organization (Beta)](beta/organization.md): Academy, Analytics, API Keys, Apps, Claude Code, Claude Tag, Compliance Settings, Connector Request Blocks, Connector Requests, Connectors, Cost Report, External Keys, External Storage, Federation…
- [Sessions (Beta)](beta/sessions.md): Archive Session, Create Session, Delete Session, Events, List Sessions, Resources, Get Session, Threads, Update Session
- [Skills (Beta)](beta/skills.md): Create Skill, Delete Skill, List Skills, Get Skill, Versions
- [Tunnels (Beta)](beta/tunnels.md): Archive Tunnel, Certificates, Create Tunnel, List Tunnels, Get Tunnel, Reveal Tunnel Token, Rotate Tunnel Token
- [User Profiles (Beta)](beta/user-profiles.md): Register the end customers that your platform serves, so each request can name who it's for.
- [Vaults (Beta)](beta/vaults.md): Archive a Vault, Create a Vault, Credentials, Delete a Vault, List Vaults, Retrieve a Vault, Update a Vault
- [Webhooks (Beta)](beta/webhooks.md)

## beta/agents

- [Archive Agent (Beta)](beta/agents/archive.md): POST /v1/agents/{agent_id}/archive
- [Create Agent (Beta)](beta/agents/create.md): POST /v1/agents
- [List Agents (Beta)](beta/agents/list.md): GET /v1/agents
- [Get Agent (Beta)](beta/agents/retrieve.md): GET /v1/agents/{agent_id}
- [Update Agent (Beta)](beta/agents/update.md): POST /v1/agents/{agent_id}
- [Versions (Beta)](beta/agents/versions.md): List Agent Versions

## beta/agents/versions

- [List Agent Versions (Beta)](beta/agents/versions/list.md): GET /v1/agents/{agent_id}/versions

## beta/bedrock

- [Agents (Amazon Bedrock) (Beta)](beta/bedrock/agents.md): To set up the client, see Claude Managed Agents for Amazon Bedrock.
- [Memory Stores (Amazon Bedrock) (Beta)](beta/bedrock/memory-stores.md): To set up the client, see Claude Managed Agents for Amazon Bedrock.
- [Sessions (Amazon Bedrock) (Beta)](beta/bedrock/sessions.md): To set up the client, see Claude Managed Agents for Amazon Bedrock.

## beta/bedrock/agents

- [Archive Agent (Amazon Bedrock) (Beta)](beta/bedrock/agents/archive.md): POST /anthropic/v1/agents/{agent_id}/archive
- [Create Agent (Amazon Bedrock) (Beta)](beta/bedrock/agents/create.md): POST /anthropic/v1/agents
- [List Agents (Amazon Bedrock) (Beta)](beta/bedrock/agents/list.md): GET /anthropic/v1/agents
- [Get Agent (Amazon Bedrock) (Beta)](beta/bedrock/agents/retrieve.md): GET /anthropic/v1/agents/{agent_id}
- [Update Agent (Amazon Bedrock) (Beta)](beta/bedrock/agents/update.md): POST /anthropic/v1/agents/{agent_id}
- [Versions (Amazon Bedrock) (Beta)](beta/bedrock/agents/versions.md): List Agent Versions

## beta/bedrock/agents/versions

- [List Agent Versions (Amazon Bedrock) (Beta)](beta/bedrock/agents/versions/list.md): GET /anthropic/v1/agents/{agent_id}/versions

## beta/bedrock/memory-stores

- [Archive a Memory Store (Amazon Bedrock) (Beta)](beta/bedrock/memory-stores/archive.md): POST /anthropic/v1/memory_stores/{memory_store_id}/archive
- [Create a Memory Store (Amazon Bedrock) (Beta)](beta/bedrock/memory-stores/create.md): POST /anthropic/v1/memory_stores
- [Delete a Memory Store (Amazon Bedrock) (Beta)](beta/bedrock/memory-stores/delete.md): DELETE /anthropic/v1/memory_stores/{memory_store_id}
- [List Memory Stores (Amazon Bedrock) (Beta)](beta/bedrock/memory-stores/list.md): GET /anthropic/v1/memory_stores
- [Memories (Amazon Bedrock) (Beta)](beta/bedrock/memory-stores/memories.md): Create a Memory, Delete a Memory, List Memories, Retrieve a Memory, Update a Memory
- [Memory Versions (Amazon Bedrock) (Beta)](beta/bedrock/memory-stores/memory-versions.md): List Memory Versions, Redact a Memory Version, Retrieve a Memory Version
- [Retrieve a Memory Store (Amazon Bedrock) (Beta)](beta/bedrock/memory-stores/retrieve.md): GET /anthropic/v1/memory_stores/{memory_store_id}
- [Update a Memory Store (Amazon Bedrock) (Beta)](beta/bedrock/memory-stores/update.md): POST /anthropic/v1/memory_stores/{memory_store_id}

## beta/bedrock/memory-stores/memories

- [Create a Memory (Amazon Bedrock) (Beta)](beta/bedrock/memory-stores/memories/create.md): POST /anthropic/v1/memory_stores/{memory_store_id}/memories
- [Delete a Memory (Amazon Bedrock) (Beta)](beta/bedrock/memory-stores/memories/delete.md): DELETE /anthropic/v1/memory_stores/{memory_store_id}/memories/{memory_id}
- [List Memories (Amazon Bedrock) (Beta)](beta/bedrock/memory-stores/memories/list.md): GET /anthropic/v1/memory_stores/{memory_store_id}/memories
- [Retrieve a Memory (Amazon Bedrock) (Beta)](beta/bedrock/memory-stores/memories/retrieve.md): GET /anthropic/v1/memory_stores/{memory_store_id}/memories/{memory_id}
- [Update a Memory (Amazon Bedrock) (Beta)](beta/bedrock/memory-stores/memories/update.md): POST /anthropic/v1/memory_stores/{memory_store_id}/memories/{memory_id}

## beta/bedrock/memory-stores/memory-versions

- [List Memory Versions (Amazon Bedrock) (Beta)](beta/bedrock/memory-stores/memory-versions/list.md): GET /anthropic/v1/memory_stores/{memory_store_id}/memory_versions
- [Redact a Memory Version (Amazon Bedrock) (Beta)](beta/bedrock/memory-stores/memory-versions/redact.md): POST /anthropic/v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}/redact
- [Retrieve a Memory Version (Amazon Bedrock) (Beta)](beta/bedrock/memory-stores/memory-versions/retrieve.md): GET /anthropic/v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}

## beta/bedrock/sessions

- [Archive Session (Amazon Bedrock) (Beta)](beta/bedrock/sessions/archive.md): POST /anthropic/v1/sessions/{session_id}/archive
- [Create Session (Amazon Bedrock) (Beta)](beta/bedrock/sessions/create.md): POST /anthropic/v1/sessions
- [Delete Session (Amazon Bedrock) (Beta)](beta/bedrock/sessions/delete.md): DELETE /anthropic/v1/sessions/{session_id}
- [Events (Amazon Bedrock) (Beta)](beta/bedrock/sessions/events.md): List Events, Send Events, Stream Events
- [List Sessions (Amazon Bedrock) (Beta)](beta/bedrock/sessions/list.md): GET /anthropic/v1/sessions
- [Get Session (Amazon Bedrock) (Beta)](beta/bedrock/sessions/retrieve.md): GET /anthropic/v1/sessions/{session_id}
- [Threads (Amazon Bedrock) (Beta)](beta/bedrock/sessions/threads.md): Archive Session Thread, Events, List Session Threads, Get Session Thread
- [Update Session (Amazon Bedrock) (Beta)](beta/bedrock/sessions/update.md): POST /anthropic/v1/sessions/{session_id}

## beta/bedrock/sessions/events

- [List Events (Amazon Bedrock) (Beta)](beta/bedrock/sessions/events/list.md): GET /anthropic/v1/sessions/{session_id}/events
- [Send Events (Amazon Bedrock) (Beta)](beta/bedrock/sessions/events/send.md): POST /anthropic/v1/sessions/{session_id}/events
- [Stream Events (Amazon Bedrock) (Beta)](beta/bedrock/sessions/events/stream.md): GET /anthropic/v1/sessions/{session_id}/events/stream

## beta/bedrock/sessions/threads

- [Archive Session Thread (Amazon Bedrock) (Beta)](beta/bedrock/sessions/threads/archive.md): POST /anthropic/v1/sessions/{session_id}/threads/{thread_id}/archive
- [Events (Amazon Bedrock) (Beta)](beta/bedrock/sessions/threads/events.md): List Session Thread Events, Stream Session Thread Events
- [List Session Threads (Amazon Bedrock) (Beta)](beta/bedrock/sessions/threads/list.md): GET /anthropic/v1/sessions/{session_id}/threads
- [Get Session Thread (Amazon Bedrock) (Beta)](beta/bedrock/sessions/threads/retrieve.md): GET /anthropic/v1/sessions/{session_id}/threads/{thread_id}

## beta/bedrock/sessions/threads/events

- [List Session Thread Events (Amazon Bedrock) (Beta)](beta/bedrock/sessions/threads/events/list.md): GET /anthropic/v1/sessions/{session_id}/threads/{thread_id}/events
- [Stream Session Thread Events (Amazon Bedrock) (Beta)](beta/bedrock/sessions/threads/events/stream.md): GET /anthropic/v1/sessions/{session_id}/threads/{thread_id}/stream

## beta/compliance

- [Review (Beta)](beta/compliance/review.md): Cases, Items, Notices

## beta/compliance/review

- [Cases (Beta)](beta/compliance/review/cases.md): List Review Cases, Respond to Review Case, Get Review Case
- [Items (Beta)](beta/compliance/review/items.md): Get Review Item
- [Notices (Beta)](beta/compliance/review/notices.md): List Review Notices

## beta/compliance/review/cases

- [List Review Cases (Beta)](beta/compliance/review/cases/list.md): GET /v1/compliance/review/cases
- [Respond to Review Case (Beta)](beta/compliance/review/cases/respond.md): POST /v1/compliance/review/cases/{case_id}/respond
- [Get Review Case (Beta)](beta/compliance/review/cases/retrieve.md): GET /v1/compliance/review/cases/{case_id}

## beta/compliance/review/items

- [Get Review Item (Beta)](beta/compliance/review/items/retrieve.md): GET /v1/compliance/review/items/{item_id}

## beta/compliance/review/notices

- [List Review Notices (Beta)](beta/compliance/review/notices/list.md): GET /v1/compliance/review/notices

## beta/deployment-runs

- [List Deployment Runs (Beta)](beta/deployment-runs/list.md): GET /v1/deployment_runs
- [Get Deployment Run (Beta)](beta/deployment-runs/retrieve.md): GET /v1/deployment_runs/{deployment_run_id}

## beta/deployments

- [Archive Deployment (Beta)](beta/deployments/archive.md): POST /v1/deployments/{deployment_id}/archive
- [Create Deployment (Beta)](beta/deployments/create.md): POST /v1/deployments
- [List Deployments (Beta)](beta/deployments/list.md): GET /v1/deployments
- [Pause Deployment (Beta)](beta/deployments/pause.md): POST /v1/deployments/{deployment_id}/pause
- [Get Deployment (Beta)](beta/deployments/retrieve.md): GET /v1/deployments/{deployment_id}
- [Run Deployment Now (Beta)](beta/deployments/run.md): POST /v1/deployments/{deployment_id}/run
- [Unpause Deployment (Beta)](beta/deployments/unpause.md): POST /v1/deployments/{deployment_id}/unpause
- [Update Deployment (Beta)](beta/deployments/update.md): POST /v1/deployments/{deployment_id}

## beta/dreams

- [Archive a Dream (Beta)](beta/dreams/archive.md): POST /v1/dreams/{dream_id}/archive
- [Cancel a Dream (Beta)](beta/dreams/cancel.md): POST /v1/dreams/{dream_id}/cancel
- [Create a Dream (Beta)](beta/dreams/create.md): POST /v1/dreams
- [List Dreams (Beta)](beta/dreams/list.md): GET /v1/dreams
- [Get a Dream (Beta)](beta/dreams/retrieve.md): GET /v1/dreams/{dream_id}

## beta/environments

- [Archive Environment (Beta)](beta/environments/archive.md): POST /v1/environments/{environment_id}/archive
- [Create Environment (Beta)](beta/environments/create.md): POST /v1/environments
- [Delete Environment (Beta)](beta/environments/delete.md): DELETE /v1/environments/{environment_id}
- [List Environments (Beta)](beta/environments/list.md): GET /v1/environments
- [Get Environment (Beta)](beta/environments/retrieve.md): GET /v1/environments/{environment_id}
- [Update Environment (Beta)](beta/environments/update.md): POST /v1/environments/{environment_id}
- [Work (Beta)](beta/environments/work.md): Acknowledge Work, Record Heartbeat, List Work Items, Poll for Work, Get Work Item, Get Queue Statistics, Stop Work, Update Work Item

## beta/environments/work

- [Acknowledge Work (Beta)](beta/environments/work/ack.md): POST /v1/environments/{environment_id}/work/{work_id}/ack
- [Record Heartbeat (Beta)](beta/environments/work/heartbeat.md): POST /v1/environments/{environment_id}/work/{work_id}/heartbeat
- [List Work Items (Beta)](beta/environments/work/list.md): GET /v1/environments/{environment_id}/work
- [Poll for Work (Beta)](beta/environments/work/poll.md): GET /v1/environments/{environment_id}/work/poll
- [Get Work Item (Beta)](beta/environments/work/retrieve.md): GET /v1/environments/{environment_id}/work/{work_id}
- [Get Queue Statistics (Beta)](beta/environments/work/stats.md): GET /v1/environments/{environment_id}/work/stats
- [Stop Work (Beta)](beta/environments/work/stop.md): POST /v1/environments/{environment_id}/work/{work_id}/stop
- [Update Work Item (Beta)](beta/environments/work/update.md): POST /v1/environments/{environment_id}/work/{work_id}

## beta/files

- [Delete File (Beta)](beta/files/delete.md): DELETE /v1/files/{file_id}
- [Download File (Beta)](beta/files/download.md): GET /v1/files/{file_id}/content
- [List Files (Beta)](beta/files/list.md): GET /v1/files
- [Get File Metadata (Beta)](beta/files/retrieve-metadata.md): GET /v1/files/{file_id}
- [Upload File (Beta)](beta/files/upload.md): POST /v1/files

## beta/memory-stores

- [Archive a Memory Store (Beta)](beta/memory-stores/archive.md): POST /v1/memory_stores/{memory_store_id}/archive
- [Create a Memory Store (Beta)](beta/memory-stores/create.md): POST /v1/memory_stores
- [Delete a Memory Store (Beta)](beta/memory-stores/delete.md): DELETE /v1/memory_stores/{memory_store_id}
- [List Memory Stores (Beta)](beta/memory-stores/list.md): GET /v1/memory_stores
- [Memories (Beta)](beta/memory-stores/memories.md): Create a Memory, Delete a Memory, List Memories, Retrieve a Memory, Update a Memory
- [Memory Versions (Beta)](beta/memory-stores/memory-versions.md): List Memory Versions, Redact a Memory Version, Retrieve a Memory Version
- [Retrieve a Memory Store (Beta)](beta/memory-stores/retrieve.md): GET /v1/memory_stores/{memory_store_id}
- [Update a Memory Store (Beta)](beta/memory-stores/update.md): POST /v1/memory_stores/{memory_store_id}

## beta/memory-stores/memories

- [Create a Memory (Beta)](beta/memory-stores/memories/create.md): POST /v1/memory_stores/{memory_store_id}/memories
- [Delete a Memory (Beta)](beta/memory-stores/memories/delete.md): DELETE /v1/memory_stores/{memory_store_id}/memories/{memory_id}
- [List Memories (Beta)](beta/memory-stores/memories/list.md): GET /v1/memory_stores/{memory_store_id}/memories
- [Retrieve a Memory (Beta)](beta/memory-stores/memories/retrieve.md): GET /v1/memory_stores/{memory_store_id}/memories/{memory_id}
- [Update a Memory (Beta)](beta/memory-stores/memories/update.md): POST /v1/memory_stores/{memory_store_id}/memories/{memory_id}

## beta/memory-stores/memory-versions

- [List Memory Versions (Beta)](beta/memory-stores/memory-versions/list.md): GET /v1/memory_stores/{memory_store_id}/memory_versions
- [Redact a Memory Version (Beta)](beta/memory-stores/memory-versions/redact.md): POST /v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}/redact
- [Retrieve a Memory Version (Beta)](beta/memory-stores/memory-versions/retrieve.md): GET /v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}

## beta/messages

- [Batches (Beta)](beta/messages/batches.md): Cancel a Message Batch, Create a Message Batch, Delete a Message Batch, List Message Batches, Retrieve Message Batch results, Retrieve a Message Batch
- [Count tokens in a Message (Beta)](beta/messages/count-tokens.md): POST /v1/messages/count_tokens
- [Create a Message (Beta)](beta/messages/create.md): POST /v1/messages

## beta/messages/batches

- [Cancel a Message Batch (Beta)](beta/messages/batches/cancel.md): POST /v1/messages/batches/{message_batch_id}/cancel
- [Create a Message Batch (Beta)](beta/messages/batches/create.md): POST /v1/messages/batches
- [Delete a Message Batch (Beta)](beta/messages/batches/delete.md): DELETE /v1/messages/batches/{message_batch_id}
- [List Message Batches (Beta)](beta/messages/batches/list.md): GET /v1/messages/batches
- [Retrieve Message Batch results (Beta)](beta/messages/batches/results.md): GET /v1/messages/batches/{message_batch_id}/results
- [Retrieve a Message Batch (Beta)](beta/messages/batches/retrieve.md): GET /v1/messages/batches/{message_batch_id}

## beta/models

- [List Models (Beta)](beta/models/list.md): GET /v1/models
- [Get a Model (Beta)](beta/models/retrieve.md): GET /v1/models/{model_id}

## beta/organization

- [Academy (Beta)](beta/organization/academy.md): Enrollments
- [Analytics (Beta)](beta/organization/analytics.md): Apps, Artifacts, Connectors, Cost, Cost Report, Plugins, Projects, Skills, Summaries, Usage, Usage Report, User Cost Report, User Usage Report, Users
- [API Keys (Beta)](beta/organization/api-keys.md): List API Keys, Retrieve API Key (Admin API), Update API Key
- [Apps (Beta)](beta/organization/apps.md): Project Tag Keys, Projects
- [Claude Code (Beta)](beta/organization/claude-code.md): Managed Settings
- [Claude Tag (Beta)](beta/organization/claude-tag.md): Bundles, Slack Channels, Slack Workspaces
- [Compliance Settings (Beta)](beta/organization/compliance-settings.md): Get Compliance Settings, Update Compliance Settings
- [Connector Request Blocks (Beta)](beta/organization/connector-request-blocks.md): Delete Connector Request Block, List Connector Request Blocks, Get Connector Request Block, Set Connector Request Block
- [Connector Requests (Beta)](beta/organization/connector-requests.md): Approve Connector Request, Deny Connector Request, List Connector Requests, Requesters, Get Connector Request
- [Connectors (Beta)](beta/organization/connectors.md): List Connectors, RBAC Roles, Get Connector
- [Cost Report (Beta)](beta/organization/cost-report.md): Get Cost Report
- [External Keys (Beta)](beta/organization/external-keys.md): Create External Key, Delete External Key, List External Keys, Get External Key, Update External Key, Validate External Key
- [External Storage (Beta)](beta/organization/external-storage.md): Activate External Storage, Create External Storage, Delete External Storage, List External Storage, Get External Storage, Update External Storage
- [Federation (Beta)](beta/organization/federation.md): Issuers, Rules
- [Invites (Beta)](beta/organization/invites.md): Create Invite, Delete Invite, List Invites, Get Invite
- [IP Allowlist (Beta)](beta/organization/ip-allowlist.md): Get IP Allowlist, Replace IP Allowlist
- [MCP Tunnels (Beta)](beta/organization/mcp-tunnels.md): Archive Tunnel, List Tunnels, Get Tunnel, Reveal Tunnel Token, Rotate Tunnel Token, Tunnel Certificates
- [Plugin Marketplaces (Beta)](beta/organization/plugin-marketplaces.md): List Plugin Marketplaces, Get Plugin Marketplace, Update Plugin Marketplace, Validate Plugin Marketplace Archive, Validate Plugin Marketplace Repository
- [Plugins (Beta)](beta/organization/plugins.md): Create Plugin, Delete Plugin, Installation Settings, List Plugins, Get Plugin, Shares, Update Plugin, Versions
- [Providers (Beta)](beta/organization/providers.md): Google
- [Rate Limits (Beta)](beta/organization/rate-limits.md): List Organization Rate Limits
- [RBAC Groups (Beta)](beta/organization/rbac-groups.md): Create RBAC Group, Delete RBAC Group, List RBAC Groups, Members, Get RBAC Group, Update RBAC Group
- [RBAC Roles (Beta)](beta/organization/rbac-roles.md): List RBAC Roles, Permissions, Get RBAC Role
- [Get Current Organization (Beta)](beta/organization/retrieve.md): GET /v1/organizations/me
- [Service Accounts (Beta)](beta/organization/service-accounts.md): Archive Service Account, Create Service Account, List Service Accounts, Get Service Account, Update Service Account, Workspaces
- [Spend Limits (Beta)](beta/organization/spend-limits.md): Delete Spend Limit, Effective, Increase Requests, List Spend Limits, Get Spend Limit, Set Spend Limit
- [Telemetry Destinations (Beta)](beta/organization/telemetry-destinations.md): Create a Telemetry Destination, Delete a Telemetry Destination, List Telemetry Destinations, Retrieve a Telemetry Destination, Test a Telemetry Destination, Update a Telemetry Destination, Workspaces
- [Usage Report (Beta)](beta/organization/usage-report.md): Get Claude Code Usage Report, Get Messages Usage Report
- [Users (Beta)](beta/organization/users.md): List Users, Remove User, Get User, Sign Out User, Update User
- [Webhooks (Beta)](beta/organization/webhooks.md): Create Organization Webhook Endpoint, Delete Organization Webhook Endpoint, List Organization Webhook Endpoints, Regenerate Organization Webhook Endpoint Signing Secret, Get Organization Webhook…
- [Workspaces (Beta)](beta/organization/workspaces.md): Archive Workspace, Create Workspace, List Workspaces, Members, Rate Limits, Get Workspace, Service Accounts, Update Workspace

## beta/organization/academy

- [Enrollments (Beta)](beta/organization/academy/enrollments.md): List Academy Enrollments

## beta/organization/academy/enrollments

- [List Academy Enrollments (Beta)](beta/organization/academy/enrollments/list.md): GET /v1/organizations/academy/enrollments

## beta/organization/analytics

- [Apps (Beta)](beta/organization/analytics/apps.md): Chat
- [Artifacts (Beta)](beta/organization/analytics/artifacts.md): Get Artifact Activity
- [Connectors (Beta)](beta/organization/analytics/connectors.md): Get Connector Usage
- [Cost Report (Beta)](beta/organization/analytics/cost-report.md): Get Cost Over Time
- [Cost (Beta)](beta/organization/analytics/cost.md): Get Cost By Dimension
- [Plugins (Beta)](beta/organization/analytics/plugins.md): Get Plugin Usage
- [Projects (Beta)](beta/organization/analytics/projects.md): Get Project Usage
- [Skills (Beta)](beta/organization/analytics/skills.md): Get Skill Usage
- [Summaries (Beta)](beta/organization/analytics/summaries.md): Get Activity Summaries
- [Usage Report (Beta)](beta/organization/analytics/usage-report.md): Get Token Usage Over Time
- [Usage (Beta)](beta/organization/analytics/usage.md): Get Token Usage By Dimension
- [User Cost Report (Beta)](beta/organization/analytics/user-cost-report.md): Get Per-User Cost
- [User Usage Report (Beta)](beta/organization/analytics/user-usage-report.md): Get Per-User Token Usage
- [Users (Beta)](beta/organization/analytics/users.md): List User Activity

## beta/organization/analytics/apps

- [Chat (Beta)](beta/organization/analytics/apps/chat.md): Projects

## beta/organization/analytics/apps/chat

- [Projects (Beta)](beta/organization/analytics/apps/chat/projects.md): Get Chat Project Usage

## beta/organization/analytics/apps/chat/projects

- [Get Chat Project Usage (Beta)](beta/organization/analytics/apps/chat/projects/list.md): GET /v1/organizations/analytics/apps/chat/projects

## beta/organization/analytics/artifacts

- [Get Artifact Activity (Beta)](beta/organization/analytics/artifacts/list.md): GET /v1/organizations/analytics/artifacts

## beta/organization/analytics/connectors

- [Get Connector Usage (Beta)](beta/organization/analytics/connectors/list.md): GET /v1/organizations/analytics/connectors

## beta/organization/analytics/cost

- [Get Cost By Dimension (Beta)](beta/organization/analytics/cost/list.md): GET /v1/organizations/analytics/cost

## beta/organization/analytics/cost-report

- [Get Cost Over Time (Beta)](beta/organization/analytics/cost-report/list.md): GET /v1/organizations/analytics/cost_report

## beta/organization/analytics/plugins

- [Get Plugin Usage (Beta)](beta/organization/analytics/plugins/list.md): GET /v1/organizations/analytics/plugins

## beta/organization/analytics/projects

- [Get Project Usage (Beta)](beta/organization/analytics/projects/list.md): GET /v1/organizations/analytics/projects

## beta/organization/analytics/skills

- [Get Skill Usage (Beta)](beta/organization/analytics/skills/list.md): GET /v1/organizations/analytics/skills

## beta/organization/analytics/summaries

- [Get Activity Summaries (Beta)](beta/organization/analytics/summaries/list.md): GET /v1/organizations/analytics/summaries

## beta/organization/analytics/usage

- [Get Token Usage By Dimension (Beta)](beta/organization/analytics/usage/list.md): GET /v1/organizations/analytics/usage

## beta/organization/analytics/usage-report

- [Get Token Usage Over Time (Beta)](beta/organization/analytics/usage-report/list.md): GET /v1/organizations/analytics/usage_report

## beta/organization/analytics/user-cost-report

- [Get Per-User Cost (Beta)](beta/organization/analytics/user-cost-report/list.md): GET /v1/organizations/analytics/user_cost_report

## beta/organization/analytics/user-usage-report

- [Get Per-User Token Usage (Beta)](beta/organization/analytics/user-usage-report/list.md): GET /v1/organizations/analytics/user_usage_report

## beta/organization/analytics/users

- [List User Activity (Beta)](beta/organization/analytics/users/list.md): GET /v1/organizations/analytics/users

## beta/organization/api-keys

- [List API Keys (Beta)](beta/organization/api-keys/list.md): GET /v1/organizations/api_keys
- [Retrieve API Key (Admin API) (Beta)](beta/organization/api-keys/retrieve.md): GET /v1/organizations/api_keys/{api_key_id}
- [Update API Key (Beta)](beta/organization/api-keys/update.md): POST /v1/organizations/api_keys/{api_key_id}

## beta/organization/apps

- [Project Tag Keys (Beta)](beta/organization/apps/project-tag-keys.md): List Project Tag Keys, Get Project Tag Key, Values
- [Projects (Beta)](beta/organization/apps/projects.md): Tags

## beta/organization/apps/project-tag-keys

- [List Project Tag Keys (Beta)](beta/organization/apps/project-tag-keys/list.md): GET /v1/organizations/apps/project_tag_keys
- [Get Project Tag Key (Beta)](beta/organization/apps/project-tag-keys/retrieve.md): GET /v1/organizations/apps/project_tag_keys/{project_tag_key_id}
- [Values (Beta)](beta/organization/apps/project-tag-keys/values.md): Add Project Tag Value, List Project Tag Values

## beta/organization/apps/project-tag-keys/values

- [Add Project Tag Value (Beta)](beta/organization/apps/project-tag-keys/values/create.md): POST /v1/organizations/apps/project_tag_keys/{project_tag_key_id}/values
- [List Project Tag Values (Beta)](beta/organization/apps/project-tag-keys/values/list.md): GET /v1/organizations/apps/project_tag_keys/{project_tag_key_id}/values

## beta/organization/apps/projects

- [Tags (Beta)](beta/organization/apps/projects/tags.md): Get Project Tags, Update Project Tags

## beta/organization/apps/projects/tags

- [Get Project Tags (Beta)](beta/organization/apps/projects/tags/retrieve.md): GET /v1/organizations/apps/projects/{claude_project_id}/tags
- [Update Project Tags (Beta)](beta/organization/apps/projects/tags/update.md): POST /v1/organizations/apps/projects/{claude_project_id}/tags

## beta/organization/claude-code

- [Managed Settings (Beta)](beta/organization/claude-code/managed-settings.md): Configuration, RBAC Group Default, RBAC Groups

## beta/organization/claude-code/managed-settings

- [Configuration (Beta)](beta/organization/claude-code/managed-settings/configuration.md): Get Claude Code Managed Settings Configuration, Update Claude Code Managed Settings Configuration
- [RBAC Group Default (Beta)](beta/organization/claude-code/managed-settings/rbac-group-default.md): Get RBAC Group Default Claude Code Managed Settings, Update RBAC Group Default Claude Code Managed Settings
- [RBAC Groups (Beta)](beta/organization/claude-code/managed-settings/rbac-groups.md): Delete RBAC Group Claude Code Managed Settings, List RBAC Group Claude Code Managed Settings, Get RBAC Group Claude Code Managed Settings, Set RBAC Group Claude Code Managed Settings

## beta/organization/claude-code/managed-settings/configuration

- [Get Claude Code Managed Settings Configuration (Beta)](beta/organization/claude-code/managed-settings/configuration/retrieve.md): GET /v1/organizations/claude_code/managed_settings/configuration
- [Update Claude Code Managed Settings Configuration (Beta)](beta/organization/claude-code/managed-settings/configuration/update.md): POST /v1/organizations/claude_code/managed_settings/configuration

## beta/organization/claude-code/managed-settings/rbac-group-default

- [Get RBAC Group Default Claude Code Managed Settings (Beta)](beta/organization/claude-code/managed-settings/rbac-group-default/retrieve.md): GET /v1/organizations/claude_code/managed_settings/rbac_group_default
- [Update RBAC Group Default Claude Code Managed Settings (Beta)](beta/organization/claude-code/managed-settings/rbac-group-default/update.md): POST /v1/organizations/claude_code/managed_settings/rbac_group_default

## beta/organization/claude-code/managed-settings/rbac-groups

- [Delete RBAC Group Claude Code Managed Settings (Beta)](beta/organization/claude-code/managed-settings/rbac-groups/delete.md): DELETE /v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}
- [List RBAC Group Claude Code Managed Settings (Beta)](beta/organization/claude-code/managed-settings/rbac-groups/list.md): GET /v1/organizations/claude_code/managed_settings/rbac_groups
- [Get RBAC Group Claude Code Managed Settings (Beta)](beta/organization/claude-code/managed-settings/rbac-groups/retrieve.md): GET /v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}
- [Set RBAC Group Claude Code Managed Settings (Beta)](beta/organization/claude-code/managed-settings/rbac-groups/set.md): POST /v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}

## beta/organization/claude-tag

- [Bundles (Beta)](beta/organization/claude-tag/bundles.md): Create Bundle, Credentials, Domains, List Bundles, Plugins, Repositories, Get Bundle, Targets, Update Bundle
- [Slack Channels (Beta)](beta/organization/claude-tag/slack-channels.md): Set Up Slack Channel, Remove Slack Channel, List Slack Channels, Get Slack Channel, Update Slack Channel
- [Slack Workspaces (Beta)](beta/organization/claude-tag/slack-workspaces.md): List Slack Workspaces, Get Slack Workspace, Update Slack Workspace

## beta/organization/claude-tag/bundles

- [Create Bundle (Beta)](beta/organization/claude-tag/bundles/create.md): POST /v1/organizations/claude_tag/bundles
- [Credentials (Beta)](beta/organization/claude-tag/bundles/credentials.md): Create Bundle Credential, Delete Bundle Credential, List Bundle Credentials, Get Bundle Credential, Update Bundle Credential
- [Domains (Beta)](beta/organization/claude-tag/bundles/domains.md): Create Bundle Domain, Delete Bundle Domain, List Bundle Domains, Get Bundle Domain, Update Bundle Domain
- [List Bundles (Beta)](beta/organization/claude-tag/bundles/list.md): GET /v1/organizations/claude_tag/bundles
- [Plugins (Beta)](beta/organization/claude-tag/bundles/plugins.md): Get Bundle Plugins, Update Bundle Plugins
- [Repositories (Beta)](beta/organization/claude-tag/bundles/repositories.md): Get Bundle Repositories, Update Bundle Repositories
- [Get Bundle (Beta)](beta/organization/claude-tag/bundles/retrieve.md): GET /v1/organizations/claude_tag/bundles/{bundle_id}
- [Targets (Beta)](beta/organization/claude-tag/bundles/targets.md): Attach Bundle, Detach Bundle, List Bundle Targets, Get Bundle Target
- [Update Bundle (Beta)](beta/organization/claude-tag/bundles/update.md): POST /v1/organizations/claude_tag/bundles/{bundle_id}

## beta/organization/claude-tag/bundles/credentials

- [Create Bundle Credential (Beta)](beta/organization/claude-tag/bundles/credentials/create.md): POST /v1/organizations/claude_tag/bundles/{bundle_id}/credentials
- [Delete Bundle Credential (Beta)](beta/organization/claude-tag/bundles/credentials/delete.md): DELETE /v1/organizations/claude_tag/bundles/{bundle_id}/credentials/{credential_id}
- [List Bundle Credentials (Beta)](beta/organization/claude-tag/bundles/credentials/list.md): GET /v1/organizations/claude_tag/bundles/{bundle_id}/credentials
- [Get Bundle Credential (Beta)](beta/organization/claude-tag/bundles/credentials/retrieve.md): GET /v1/organizations/claude_tag/bundles/{bundle_id}/credentials/{credential_id}
- [Update Bundle Credential (Beta)](beta/organization/claude-tag/bundles/credentials/update.md): POST /v1/organizations/claude_tag/bundles/{bundle_id}/credentials/{credential_id}

## beta/organization/claude-tag/bundles/domains

- [Create Bundle Domain (Beta)](beta/organization/claude-tag/bundles/domains/create.md): POST /v1/organizations/claude_tag/bundles/{bundle_id}/domains
- [Delete Bundle Domain (Beta)](beta/organization/claude-tag/bundles/domains/delete.md): DELETE /v1/organizations/claude_tag/bundles/{bundle_id}/domains/{domain_id}
- [List Bundle Domains (Beta)](beta/organization/claude-tag/bundles/domains/list.md): GET /v1/organizations/claude_tag/bundles/{bundle_id}/domains
- [Get Bundle Domain (Beta)](beta/organization/claude-tag/bundles/domains/retrieve.md): GET /v1/organizations/claude_tag/bundles/{bundle_id}/domains/{domain_id}
- [Update Bundle Domain (Beta)](beta/organization/claude-tag/bundles/domains/update.md): POST /v1/organizations/claude_tag/bundles/{bundle_id}/domains/{domain_id}

## beta/organization/claude-tag/bundles/plugins

- [Get Bundle Plugins (Beta)](beta/organization/claude-tag/bundles/plugins/retrieve.md): GET /v1/organizations/claude_tag/bundles/{bundle_id}/plugins
- [Update Bundle Plugins (Beta)](beta/organization/claude-tag/bundles/plugins/update.md): POST /v1/organizations/claude_tag/bundles/{bundle_id}/plugins

## beta/organization/claude-tag/bundles/repositories

- [Get Bundle Repositories (Beta)](beta/organization/claude-tag/bundles/repositories/retrieve.md): GET /v1/organizations/claude_tag/bundles/{bundle_id}/repositories
- [Update Bundle Repositories (Beta)](beta/organization/claude-tag/bundles/repositories/update.md): POST /v1/organizations/claude_tag/bundles/{bundle_id}/repositories

## beta/organization/claude-tag/bundles/targets

- [Attach Bundle (Beta)](beta/organization/claude-tag/bundles/targets/create.md): POST /v1/organizations/claude_tag/bundles/{bundle_id}/targets
- [Detach Bundle (Beta)](beta/organization/claude-tag/bundles/targets/delete.md): DELETE /v1/organizations/claude_tag/bundles/{bundle_id}/targets/{target_id}
- [List Bundle Targets (Beta)](beta/organization/claude-tag/bundles/targets/list.md): GET /v1/organizations/claude_tag/bundles/{bundle_id}/targets
- [Get Bundle Target (Beta)](beta/organization/claude-tag/bundles/targets/retrieve.md): GET /v1/organizations/claude_tag/bundles/{bundle_id}/targets/{target_id}

## beta/organization/claude-tag/slack-channels

- [Set Up Slack Channel (Beta)](beta/organization/claude-tag/slack-channels/create.md): POST /v1/organizations/claude_tag/slack_channels
- [Remove Slack Channel (Beta)](beta/organization/claude-tag/slack-channels/delete.md): DELETE /v1/organizations/claude_tag/slack_channels/{id}
- [List Slack Channels (Beta)](beta/organization/claude-tag/slack-channels/list.md): GET /v1/organizations/claude_tag/slack_channels
- [Get Slack Channel (Beta)](beta/organization/claude-tag/slack-channels/retrieve.md): GET /v1/organizations/claude_tag/slack_channels/{id}
- [Update Slack Channel (Beta)](beta/organization/claude-tag/slack-channels/update.md): POST /v1/organizations/claude_tag/slack_channels/{id}

## beta/organization/claude-tag/slack-workspaces

- [List Slack Workspaces (Beta)](beta/organization/claude-tag/slack-workspaces/list.md): GET /v1/organizations/claude_tag/slack_workspaces
- [Get Slack Workspace (Beta)](beta/organization/claude-tag/slack-workspaces/retrieve.md): GET /v1/organizations/claude_tag/slack_workspaces/{id}
- [Update Slack Workspace (Beta)](beta/organization/claude-tag/slack-workspaces/update.md): POST /v1/organizations/claude_tag/slack_workspaces/{id}

## beta/organization/compliance-settings

- [Get Compliance Settings (Beta)](beta/organization/compliance-settings/retrieve.md): GET /v1/organizations/compliance_settings
- [Update Compliance Settings (Beta)](beta/organization/compliance-settings/update.md): POST /v1/organizations/compliance_settings

## beta/organization/connector-request-blocks

- [Delete Connector Request Block (Beta)](beta/organization/connector-request-blocks/delete.md): DELETE /v1/organizations/connector_request_blocks/{directory_connector_id}
- [List Connector Request Blocks (Beta)](beta/organization/connector-request-blocks/list.md): GET /v1/organizations/connector_request_blocks
- [Get Connector Request Block (Beta)](beta/organization/connector-request-blocks/retrieve.md): GET /v1/organizations/connector_request_blocks/{directory_connector_id}
- [Set Connector Request Block (Beta)](beta/organization/connector-request-blocks/set.md): POST /v1/organizations/connector_request_blocks/{directory_connector_id}

## beta/organization/connector-requests

- [Approve Connector Request (Beta)](beta/organization/connector-requests/approve.md): POST /v1/organizations/connector_requests/{directory_connector_id}/approve
- [Deny Connector Request (Beta)](beta/organization/connector-requests/deny.md): POST /v1/organizations/connector_requests/{directory_connector_id}/deny
- [List Connector Requests (Beta)](beta/organization/connector-requests/list.md): GET /v1/organizations/connector_requests
- [Requesters (Beta)](beta/organization/connector-requests/requesters.md): List Connector Request Requesters
- [Get Connector Request (Beta)](beta/organization/connector-requests/retrieve.md): GET /v1/organizations/connector_requests/{directory_connector_id}

## beta/organization/connector-requests/requesters

- [List Connector Request Requesters (Beta)](beta/organization/connector-requests/requesters/list.md): GET /v1/organizations/connector_requests/{directory_connector_id}/requesters

## beta/organization/connectors

- [List Connectors (Beta)](beta/organization/connectors/list.md): GET /v1/organizations/connectors
- [RBAC Roles (Beta)](beta/organization/connectors/rbac-roles.md): List Connector RBAC Roles
- [Get Connector (Beta)](beta/organization/connectors/retrieve.md): GET /v1/organizations/connectors/{connector_id}

## beta/organization/connectors/rbac-roles

- [List Connector RBAC Roles (Beta)](beta/organization/connectors/rbac-roles/list.md): GET /v1/organizations/connectors/{connector_id}/rbac_roles

## beta/organization/cost-report

- [Get Cost Report (Beta)](beta/organization/cost-report/retrieve.md): GET /v1/organizations/cost_report

## beta/organization/external-keys

- [Create External Key (Beta)](beta/organization/external-keys/create.md): POST /v1/organizations/external_keys
- [Delete External Key (Beta)](beta/organization/external-keys/delete.md): DELETE /v1/organizations/external_keys/{external_key_id}
- [List External Keys (Beta)](beta/organization/external-keys/list.md): GET /v1/organizations/external_keys
- [Get External Key (Beta)](beta/organization/external-keys/retrieve.md): GET /v1/organizations/external_keys/{external_key_id}
- [Update External Key (Beta)](beta/organization/external-keys/update.md): POST /v1/organizations/external_keys/{external_key_id}
- [Validate External Key (Beta)](beta/organization/external-keys/validate.md): POST /v1/organizations/external_keys/{external_key_id}/validate

## beta/organization/external-storage

- [Activate External Storage (Beta)](beta/organization/external-storage/activate.md): POST /v1/organizations/external_storage/{external_storage_id}/activate
- [Create External Storage (Beta)](beta/organization/external-storage/create.md): POST /v1/organizations/external_storage
- [Delete External Storage (Beta)](beta/organization/external-storage/delete.md): DELETE /v1/organizations/external_storage/{external_storage_id}
- [List External Storage (Beta)](beta/organization/external-storage/list.md): GET /v1/organizations/external_storage
- [Get External Storage (Beta)](beta/organization/external-storage/retrieve.md): GET /v1/organizations/external_storage/{external_storage_id}
- [Update External Storage (Beta)](beta/organization/external-storage/update.md): POST /v1/organizations/external_storage/{external_storage_id}

## beta/organization/federation

- [Issuers (Beta)](beta/organization/federation/issuers.md): Archive Federation Issuer, Create Federation Issuer, List Federation Issuers, Get Federation Issuer, Update Federation Issuer
- [Rules (Beta)](beta/organization/federation/rules.md): Archive Federation Rule, Create Federation Rule, List Federation Rules, Get Federation Rule, Update Federation Rule, Workspaces

## beta/organization/federation/issuers

- [Archive Federation Issuer (Beta)](beta/organization/federation/issuers/archive.md): POST /v1/organizations/federation_issuers/{federation_issuer_id}/archive
- [Create Federation Issuer (Beta)](beta/organization/federation/issuers/create.md): POST /v1/organizations/federation_issuers
- [List Federation Issuers (Beta)](beta/organization/federation/issuers/list.md): GET /v1/organizations/federation_issuers
- [Get Federation Issuer (Beta)](beta/organization/federation/issuers/retrieve.md): GET /v1/organizations/federation_issuers/{federation_issuer_id}
- [Update Federation Issuer (Beta)](beta/organization/federation/issuers/update.md): POST /v1/organizations/federation_issuers/{federation_issuer_id}

## beta/organization/federation/rules

- [Archive Federation Rule (Beta)](beta/organization/federation/rules/archive.md): POST /v1/organizations/federation_rules/{federation_rule_id}/archive
- [Create Federation Rule (Beta)](beta/organization/federation/rules/create.md): POST /v1/organizations/federation_rules
- [List Federation Rules (Beta)](beta/organization/federation/rules/list.md): GET /v1/organizations/federation_rules
- [Get Federation Rule (Beta)](beta/organization/federation/rules/retrieve.md): GET /v1/organizations/federation_rules/{federation_rule_id}
- [Update Federation Rule (Beta)](beta/organization/federation/rules/update.md): POST /v1/organizations/federation_rules/{federation_rule_id}
- [Workspaces (Beta)](beta/organization/federation/rules/workspaces.md): Add Federation Rule Workspace, List Federation Rule Workspaces, Remove Federation Rule Workspace

## beta/organization/federation/rules/workspaces

- [Add Federation Rule Workspace (Beta)](beta/organization/federation/rules/workspaces/add.md): POST /v1/organizations/federation_rules/{federation_rule_id}/workspaces
- [List Federation Rule Workspaces (Beta)](beta/organization/federation/rules/workspaces/list.md): GET /v1/organizations/federation_rules/{federation_rule_id}/workspaces
- [Remove Federation Rule Workspace (Beta)](beta/organization/federation/rules/workspaces/remove.md): DELETE /v1/organizations/federation_rules/{federation_rule_id}/workspaces/{workspace_id}

## beta/organization/invites

- [Create Invite (Beta)](beta/organization/invites/create.md): POST /v1/organizations/invites
- [Delete Invite (Beta)](beta/organization/invites/delete.md): DELETE /v1/organizations/invites/{invite_id}
- [List Invites (Beta)](beta/organization/invites/list.md): GET /v1/organizations/invites
- [Get Invite (Beta)](beta/organization/invites/retrieve.md): GET /v1/organizations/invites/{invite_id}

## beta/organization/ip-allowlist

- [Get IP Allowlist (Beta)](beta/organization/ip-allowlist/retrieve.md): GET /v1/organizations/ip_allowlist
- [Replace IP Allowlist (Beta)](beta/organization/ip-allowlist/update.md): POST /v1/organizations/ip_allowlist

## beta/organization/mcp-tunnels

- [Archive Tunnel (Beta)](beta/organization/mcp-tunnels/archive.md): POST /v1/organizations/tunnels/{tunnel_id}/archive
- [List Tunnels (Beta)](beta/organization/mcp-tunnels/list.md): GET /v1/organizations/tunnels
- [Get Tunnel (Beta)](beta/organization/mcp-tunnels/retrieve.md): GET /v1/organizations/tunnels/{tunnel_id}
- [Reveal Tunnel Token (Beta)](beta/organization/mcp-tunnels/reveal-token.md): POST /v1/organizations/tunnels/{tunnel_id}/reveal_token
- [Rotate Tunnel Token (Beta)](beta/organization/mcp-tunnels/rotate-token.md): POST /v1/organizations/tunnels/{tunnel_id}/rotate_token
- [Tunnel Certificates (Beta)](beta/organization/mcp-tunnels/tunnel-certificates.md): Archive Tunnel Certificate, Create Tunnel Certificate, List Tunnel Certificates, Get Tunnel Certificate

## beta/organization/mcp-tunnels/tunnel-certificates

- [Archive Tunnel Certificate (Beta)](beta/organization/mcp-tunnels/tunnel-certificates/archive.md): POST /v1/organizations/tunnels/{tunnel_id}/certificates/{certificate_id}/archive
- [Create Tunnel Certificate (Beta)](beta/organization/mcp-tunnels/tunnel-certificates/create.md): POST /v1/organizations/tunnels/{tunnel_id}/certificates
- [List Tunnel Certificates (Beta)](beta/organization/mcp-tunnels/tunnel-certificates/list.md): GET /v1/organizations/tunnels/{tunnel_id}/certificates
- [Get Tunnel Certificate (Beta)](beta/organization/mcp-tunnels/tunnel-certificates/retrieve.md): GET /v1/organizations/tunnels/{tunnel_id}/certificates/{certificate_id}

## beta/organization/plugin-marketplaces

- [List Plugin Marketplaces (Beta)](beta/organization/plugin-marketplaces/list.md): GET /v1/organizations/plugin_marketplaces
- [Get Plugin Marketplace (Beta)](beta/organization/plugin-marketplaces/retrieve.md): GET /v1/organizations/plugin_marketplaces/{marketplace_id}
- [Update Plugin Marketplace (Beta)](beta/organization/plugin-marketplaces/update.md): POST /v1/organizations/plugin_marketplaces/{marketplace_id}
- [Validate Plugin Marketplace Archive (Beta)](beta/organization/plugin-marketplaces/validate-archive.md): POST /v1/organizations/plugin_marketplaces/validate_archive
- [Validate Plugin Marketplace Repository (Beta)](beta/organization/plugin-marketplaces/validate-repository.md): POST /v1/organizations/plugin_marketplaces/validate_repository

## beta/organization/plugins

- [Create Plugin (Beta)](beta/organization/plugins/create.md): POST /v1/organizations/plugins
- [Delete Plugin (Beta)](beta/organization/plugins/delete.md): DELETE /v1/organizations/plugins/{plugin_id}
- [Installation Settings (Beta)](beta/organization/plugins/installation-settings.md): List Plugin Installation Settings, Remove Plugin Installation Setting, Set Plugin Installation Setting
- [List Plugins (Beta)](beta/organization/plugins/list.md): GET /v1/organizations/plugins
- [Get Plugin (Beta)](beta/organization/plugins/retrieve.md): GET /v1/organizations/plugins/{plugin_id}
- [Shares (Beta)](beta/organization/plugins/shares.md): List Plugin Shares
- [Update Plugin (Beta)](beta/organization/plugins/update.md): POST /v1/organizations/plugins/{plugin_id}
- [Versions (Beta)](beta/organization/plugins/versions.md): Create Plugin Version, Download Plugin Version Archive, List Plugin Versions, Get Plugin Version

## beta/organization/plugins/installation-settings

- [List Plugin Installation Settings (Beta)](beta/organization/plugins/installation-settings/list.md): GET /v1/organizations/plugins/{plugin_id}/installation_settings
- [Remove Plugin Installation Setting (Beta)](beta/organization/plugins/installation-settings/remove.md): DELETE /v1/organizations/plugins/{plugin_id}/installation_settings/{target}
- [Set Plugin Installation Setting (Beta)](beta/organization/plugins/installation-settings/update.md): POST /v1/organizations/plugins/{plugin_id}/installation_settings/{target}

## beta/organization/plugins/shares

- [List Plugin Shares (Beta)](beta/organization/plugins/shares/list.md): GET /v1/organizations/plugins/{plugin_id}/shares

## beta/organization/plugins/versions

- [Create Plugin Version (Beta)](beta/organization/plugins/versions/create.md): POST /v1/organizations/plugins/{plugin_id}/versions
- [Download Plugin Version Archive (Beta)](beta/organization/plugins/versions/download.md): GET /v1/organizations/plugins/{plugin_id}/versions/{version}/content
- [List Plugin Versions (Beta)](beta/organization/plugins/versions/list.md): GET /v1/organizations/plugins/{plugin_id}/versions
- [Get Plugin Version (Beta)](beta/organization/plugins/versions/retrieve.md): GET /v1/organizations/plugins/{plugin_id}/versions/{version}

## beta/organization/providers

- [Google (Beta)](beta/organization/providers/google.md): Projects

## beta/organization/providers/google

- [Projects (Beta)](beta/organization/providers/google/projects.md): Data Controls

## beta/organization/providers/google/projects

- [Data Controls (Beta)](beta/organization/providers/google/projects/data-controls.md): Get Google-Managed Project Data Controls, Update Google-Managed Project Data Controls

## beta/organization/providers/google/projects/data-controls

- [Get Google-Managed Project Data Controls (Beta)](beta/organization/providers/google/projects/data-controls/retrieve.md): GET /v1/organizations/providers/google/projects/{project_number}/data_controls
- [Update Google-Managed Project Data Controls (Beta)](beta/organization/providers/google/projects/data-controls/update.md): POST /v1/organizations/providers/google/projects/{project_number}/data_controls

## beta/organization/rate-limits

- [List Organization Rate Limits (Beta)](beta/organization/rate-limits/list.md): GET /v1/organizations/rate_limits

## beta/organization/rbac-groups

- [Create RBAC Group (Beta)](beta/organization/rbac-groups/create.md): POST /v1/organizations/rbac_groups
- [Delete RBAC Group (Beta)](beta/organization/rbac-groups/delete.md): DELETE /v1/organizations/rbac_groups/{rbac_group_id}
- [List RBAC Groups (Beta)](beta/organization/rbac-groups/list.md): GET /v1/organizations/rbac_groups
- [Members (Beta)](beta/organization/rbac-groups/members.md): Add RBAC Group Member, List RBAC Group Members, Remove RBAC Group Member
- [Get RBAC Group (Beta)](beta/organization/rbac-groups/retrieve.md): GET /v1/organizations/rbac_groups/{rbac_group_id}
- [Update RBAC Group (Beta)](beta/organization/rbac-groups/update.md): POST /v1/organizations/rbac_groups/{rbac_group_id}

## beta/organization/rbac-groups/members

- [Add RBAC Group Member (Beta)](beta/organization/rbac-groups/members/add.md): POST /v1/organizations/rbac_groups/{rbac_group_id}/members
- [List RBAC Group Members (Beta)](beta/organization/rbac-groups/members/list.md): GET /v1/organizations/rbac_groups/{rbac_group_id}/members
- [Remove RBAC Group Member (Beta)](beta/organization/rbac-groups/members/remove.md): DELETE /v1/organizations/rbac_groups/{rbac_group_id}/members/{user_id}

## beta/organization/rbac-roles

- [List RBAC Roles (Beta)](beta/organization/rbac-roles/list.md): GET /v1/organizations/rbac_roles
- [Permissions (Beta)](beta/organization/rbac-roles/permissions.md): List RBAC Role Permissions
- [Get RBAC Role (Beta)](beta/organization/rbac-roles/retrieve.md): GET /v1/organizations/rbac_roles/{rbac_role_id}

## beta/organization/rbac-roles/permissions

- [List RBAC Role Permissions (Beta)](beta/organization/rbac-roles/permissions/list.md): GET /v1/organizations/rbac_roles/{rbac_role_id}/permissions

## beta/organization/service-accounts

- [Archive Service Account (Beta)](beta/organization/service-accounts/archive.md): POST /v1/organizations/service_accounts/{service_account_id}/archive
- [Create Service Account (Beta)](beta/organization/service-accounts/create.md): POST /v1/organizations/service_accounts
- [List Service Accounts (Beta)](beta/organization/service-accounts/list.md): GET /v1/organizations/service_accounts
- [Get Service Account (Beta)](beta/organization/service-accounts/retrieve.md): GET /v1/organizations/service_accounts/{service_account_id}
- [Update Service Account (Beta)](beta/organization/service-accounts/update.md): POST /v1/organizations/service_accounts/{service_account_id}
- [Workspaces (Beta)](beta/organization/service-accounts/workspaces.md): Add Workspace To Service Account, List Workspaces For Service Account, Remove Workspace From Service Account

## beta/organization/service-accounts/workspaces

- [Add Workspace To Service Account (Beta)](beta/organization/service-accounts/workspaces/add.md): POST /v1/organizations/service_accounts/{service_account_id}/workspaces
- [List Workspaces For Service Account (Beta)](beta/organization/service-accounts/workspaces/list.md): GET /v1/organizations/service_accounts/{service_account_id}/workspaces
- [Remove Workspace From Service Account (Beta)](beta/organization/service-accounts/workspaces/remove.md): DELETE /v1/organizations/service_accounts/{service_account_id}/workspaces/{workspace_id}

## beta/organization/spend-limits

- [Delete Spend Limit (Beta)](beta/organization/spend-limits/delete.md): DELETE /v1/organizations/spend_limits/{spend_limit_id}
- [Effective (Beta)](beta/organization/spend-limits/effective.md): List Effective Spend Limits
- [Increase Requests (Beta)](beta/organization/spend-limits/increase-requests.md): Approve Spend Limit Increase Request, Deny Spend Limit Increase Request, List Spend Limit Increase Requests, Get Spend Limit Increase Request
- [List Spend Limits (Beta)](beta/organization/spend-limits/list.md): GET /v1/organizations/spend_limits
- [Get Spend Limit (Beta)](beta/organization/spend-limits/retrieve.md): GET /v1/organizations/spend_limits/{spend_limit_id}
- [Set Spend Limit (Beta)](beta/organization/spend-limits/set.md): POST /v1/organizations/spend_limits

## beta/organization/spend-limits/effective

- [List Effective Spend Limits (Beta)](beta/organization/spend-limits/effective/list.md): GET /v1/organizations/spend_limits/effective

## beta/organization/spend-limits/increase-requests

- [Approve Spend Limit Increase Request (Beta)](beta/organization/spend-limits/increase-requests/approve.md): POST /v1/organizations/spend_limit_increase_requests/{spend_limit_increase_request_id}/approve
- [Deny Spend Limit Increase Request (Beta)](beta/organization/spend-limits/increase-requests/deny.md): POST /v1/organizations/spend_limit_increase_requests/{spend_limit_increase_request_id}/deny
- [List Spend Limit Increase Requests (Beta)](beta/organization/spend-limits/increase-requests/list.md): GET /v1/organizations/spend_limit_increase_requests
- [Get Spend Limit Increase Request (Beta)](beta/organization/spend-limits/increase-requests/retrieve.md): GET /v1/organizations/spend_limit_increase_requests/{spend_limit_increase_request_id}

## beta/organization/telemetry-destinations

- [Create a Telemetry Destination (Beta)](beta/organization/telemetry-destinations/create.md): POST /v1/organizations/telemetry_destinations
- [Delete a Telemetry Destination (Beta)](beta/organization/telemetry-destinations/delete.md): DELETE /v1/organizations/telemetry_destinations/{destination_id}
- [List Telemetry Destinations (Beta)](beta/organization/telemetry-destinations/list.md): GET /v1/organizations/telemetry_destinations
- [Retrieve a Telemetry Destination (Beta)](beta/organization/telemetry-destinations/retrieve.md): GET /v1/organizations/telemetry_destinations/{destination_id}
- [Test a Telemetry Destination (Beta)](beta/organization/telemetry-destinations/test.md): POST /v1/organizations/telemetry_destinations/{destination_id}/test
- [Update a Telemetry Destination (Beta)](beta/organization/telemetry-destinations/update.md): POST /v1/organizations/telemetry_destinations/{destination_id}
- [Workspaces (Beta)](beta/organization/telemetry-destinations/workspaces.md): Add a Telemetry Destination Workspace, List Telemetry Destination Workspaces, Remove a Telemetry Destination Workspace

## beta/organization/telemetry-destinations/workspaces

- [Add a Telemetry Destination Workspace (Beta)](beta/organization/telemetry-destinations/workspaces/add.md): POST /v1/organizations/telemetry_destinations/{destination_id}/workspaces/{workspace_id}
- [List Telemetry Destination Workspaces (Beta)](beta/organization/telemetry-destinations/workspaces/list.md): GET /v1/organizations/telemetry_destinations/{destination_id}/workspaces
- [Remove a Telemetry Destination Workspace (Beta)](beta/organization/telemetry-destinations/workspaces/remove.md): DELETE /v1/organizations/telemetry_destinations/{destination_id}/workspaces/{workspace_id}

## beta/organization/usage-report

- [Get Claude Code Usage Report (Beta)](beta/organization/usage-report/retrieve-claude-code.md): GET /v1/organizations/usage_report/claude_code
- [Get Messages Usage Report (Beta)](beta/organization/usage-report/retrieve-messages.md): GET /v1/organizations/usage_report/messages

## beta/organization/users

- [List Users (Beta)](beta/organization/users/list.md): GET /v1/organizations/users
- [Remove User (Beta)](beta/organization/users/remove.md): DELETE /v1/organizations/users/{user_id}
- [Get User (Beta)](beta/organization/users/retrieve.md): GET /v1/organizations/users/{user_id}
- [Sign Out User (Beta)](beta/organization/users/sign-out.md): POST /v1/organizations/users/{user_id}/sign_out
- [Update User (Beta)](beta/organization/users/update.md): POST /v1/organizations/users/{user_id}

## beta/organization/webhooks

- [Create Organization Webhook Endpoint (Beta)](beta/organization/webhooks/create.md): POST /v1/organizations/webhooks
- [Delete Organization Webhook Endpoint (Beta)](beta/organization/webhooks/delete.md): DELETE /v1/organizations/webhooks/{webhook_endpoint_id}
- [List Organization Webhook Endpoints (Beta)](beta/organization/webhooks/list.md): GET /v1/organizations/webhooks
- [Regenerate Organization Webhook Endpoint Signing Secret (Beta)](beta/organization/webhooks/regenerate-signing-secret.md): POST /v1/organizations/webhooks/{webhook_endpoint_id}/regenerate_signing_secret
- [Get Organization Webhook Endpoint (Beta)](beta/organization/webhooks/retrieve.md): GET /v1/organizations/webhooks/{webhook_endpoint_id}
- [Update Organization Webhook Endpoint (Beta)](beta/organization/webhooks/update.md): POST /v1/organizations/webhooks/{webhook_endpoint_id}

## beta/organization/workspaces

- [Archive Workspace (Beta)](beta/organization/workspaces/archive.md): POST /v1/organizations/workspaces/{workspace_id}/archive
- [Create Workspace (Beta)](beta/organization/workspaces/create.md): POST /v1/organizations/workspaces
- [List Workspaces (Beta)](beta/organization/workspaces/list.md): GET /v1/organizations/workspaces
- [Members (Beta)](beta/organization/workspaces/members.md): Create Workspace Member, List Workspace Members, Delete Workspace Member, Get Workspace Member, Update Workspace Member
- [Rate Limits (Beta)](beta/organization/workspaces/rate-limits.md): List Workspace Rate Limits, Set Workspace Rate Limits
- [Get Workspace (Beta)](beta/organization/workspaces/retrieve.md): GET /v1/organizations/workspaces/{workspace_id}
- [Service Accounts (Beta)](beta/organization/workspaces/service-accounts.md): Create Service Account Workspace Member, List Service Account Workspace Members, Delete Service Account Workspace Member, Get Service Account Workspace Member, Update Service Account Workspace Member
- [Update Workspace (Beta)](beta/organization/workspaces/update.md): POST /v1/organizations/workspaces/{workspace_id}

## beta/organization/workspaces/members

- [Create Workspace Member (Beta)](beta/organization/workspaces/members/add.md): POST /v1/organizations/workspaces/{workspace_id}/members
- [List Workspace Members (Beta)](beta/organization/workspaces/members/list.md): GET /v1/organizations/workspaces/{workspace_id}/members
- [Delete Workspace Member (Beta)](beta/organization/workspaces/members/remove.md): DELETE /v1/organizations/workspaces/{workspace_id}/members/{user_id}
- [Get Workspace Member (Beta)](beta/organization/workspaces/members/retrieve.md): GET /v1/organizations/workspaces/{workspace_id}/members/{user_id}
- [Update Workspace Member (Beta)](beta/organization/workspaces/members/update.md): POST /v1/organizations/workspaces/{workspace_id}/members/{user_id}

## beta/organization/workspaces/rate-limits

- [List Workspace Rate Limits (Beta)](beta/organization/workspaces/rate-limits/list.md): GET /v1/organizations/workspaces/{workspace_id}/rate_limits
- [Set Workspace Rate Limits (Beta)](beta/organization/workspaces/rate-limits/update.md): POST /v1/organizations/workspaces/{workspace_id}/rate_limits/{rate_limit_id}

## beta/organization/workspaces/service-accounts

- [Create Service Account Workspace Member (Beta)](beta/organization/workspaces/service-accounts/add.md): POST /v1/organizations/workspaces/{workspace_id}/service_accounts
- [List Service Account Workspace Members (Beta)](beta/organization/workspaces/service-accounts/list.md): GET /v1/organizations/workspaces/{workspace_id}/service_accounts
- [Delete Service Account Workspace Member (Beta)](beta/organization/workspaces/service-accounts/remove.md): DELETE /v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}
- [Get Service Account Workspace Member (Beta)](beta/organization/workspaces/service-accounts/retrieve.md): GET /v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}
- [Update Service Account Workspace Member (Beta)](beta/organization/workspaces/service-accounts/update.md): POST /v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}

## beta/sessions

- [Archive Session (Beta)](beta/sessions/archive.md): POST /v1/sessions/{session_id}/archive
- [Create Session (Beta)](beta/sessions/create.md): POST /v1/sessions
- [Delete Session (Beta)](beta/sessions/delete.md): DELETE /v1/sessions/{session_id}
- [Events (Beta)](beta/sessions/events.md): List Events, Send Events, Stream Events
- [List Sessions (Beta)](beta/sessions/list.md): GET /v1/sessions
- [Resources (Beta)](beta/sessions/resources.md): Add Session Resource, Delete Session Resource, List Session Resources, Get Session Resource, Update Session Resource
- [Get Session (Beta)](beta/sessions/retrieve.md): GET /v1/sessions/{session_id}
- [Threads (Beta)](beta/sessions/threads.md): Archive Session Thread, Events, List Session Threads, Get Session Thread
- [Update Session (Beta)](beta/sessions/update.md): POST /v1/sessions/{session_id}

## beta/sessions/events

- [List Events (Beta)](beta/sessions/events/list.md): GET /v1/sessions/{session_id}/events
- [Send Events (Beta)](beta/sessions/events/send.md): POST /v1/sessions/{session_id}/events
- [Stream Events (Beta)](beta/sessions/events/stream.md): GET /v1/sessions/{session_id}/events/stream

## beta/sessions/resources

- [Add Session Resource (Beta)](beta/sessions/resources/add.md): POST /v1/sessions/{session_id}/resources
- [Delete Session Resource (Beta)](beta/sessions/resources/delete.md): DELETE /v1/sessions/{session_id}/resources/{resource_id}
- [List Session Resources (Beta)](beta/sessions/resources/list.md): GET /v1/sessions/{session_id}/resources
- [Get Session Resource (Beta)](beta/sessions/resources/retrieve.md): GET /v1/sessions/{session_id}/resources/{resource_id}
- [Update Session Resource (Beta)](beta/sessions/resources/update.md): POST /v1/sessions/{session_id}/resources/{resource_id}

## beta/sessions/threads

- [Archive Session Thread (Beta)](beta/sessions/threads/archive.md): POST /v1/sessions/{session_id}/threads/{thread_id}/archive
- [Events (Beta)](beta/sessions/threads/events.md): List Session Thread Events, Stream Session Thread Events
- [List Session Threads (Beta)](beta/sessions/threads/list.md): GET /v1/sessions/{session_id}/threads
- [Get Session Thread (Beta)](beta/sessions/threads/retrieve.md): GET /v1/sessions/{session_id}/threads/{thread_id}

## beta/sessions/threads/events

- [List Session Thread Events (Beta)](beta/sessions/threads/events/list.md): GET /v1/sessions/{session_id}/threads/{thread_id}/events
- [Stream Session Thread Events (Beta)](beta/sessions/threads/events/stream.md): GET /v1/sessions/{session_id}/threads/{thread_id}/stream

## beta/skills

- [Create Skill (Beta)](beta/skills/create.md): POST /v1/skills
- [Delete Skill (Beta)](beta/skills/delete.md): DELETE /v1/skills/{skill_id}
- [List Skills (Beta)](beta/skills/list.md): GET /v1/skills
- [Get Skill (Beta)](beta/skills/retrieve.md): GET /v1/skills/{skill_id}
- [Versions (Beta)](beta/skills/versions.md): Create Skill Version, Delete Skill Version, Download Skill Version Content, List Skill Versions, Get Skill Version

## beta/skills/versions

- [Create Skill Version (Beta)](beta/skills/versions/create.md): POST /v1/skills/{skill_id}/versions
- [Delete Skill Version (Beta)](beta/skills/versions/delete.md): DELETE /v1/skills/{skill_id}/versions/{version}
- [Download Skill Version Content (Beta)](beta/skills/versions/download.md): GET /v1/skills/{skill_id}/versions/{version}/content
- [List Skill Versions (Beta)](beta/skills/versions/list.md): GET /v1/skills/{skill_id}/versions
- [Get Skill Version (Beta)](beta/skills/versions/retrieve.md): GET /v1/skills/{skill_id}/versions/{version}

## beta/tunnels

- [Archive Tunnel (Beta)](beta/tunnels/archive.md): POST /v1/tunnels/{tunnel_id}/archive
- [Certificates (Beta)](beta/tunnels/certificates.md): Archive Tunnel Certificate, Create Tunnel Certificate, List Tunnel Certificates, Get Tunnel Certificate
- [Create Tunnel (Beta)](beta/tunnels/create.md): POST /v1/tunnels
- [List Tunnels (Beta)](beta/tunnels/list.md): GET /v1/tunnels
- [Get Tunnel (Beta)](beta/tunnels/retrieve.md): GET /v1/tunnels/{tunnel_id}
- [Reveal Tunnel Token (Beta)](beta/tunnels/reveal-token.md): POST /v1/tunnels/{tunnel_id}/reveal_token
- [Rotate Tunnel Token (Beta)](beta/tunnels/rotate-token.md): POST /v1/tunnels/{tunnel_id}/rotate_token

## beta/tunnels/certificates

- [Archive Tunnel Certificate (Beta)](beta/tunnels/certificates/archive.md): POST /v1/tunnels/{tunnel_id}/certificates/{certificate_id}/archive
- [Create Tunnel Certificate (Beta)](beta/tunnels/certificates/create.md): POST /v1/tunnels/{tunnel_id}/certificates
- [List Tunnel Certificates (Beta)](beta/tunnels/certificates/list.md): GET /v1/tunnels/{tunnel_id}/certificates
- [Get Tunnel Certificate (Beta)](beta/tunnels/certificates/retrieve.md): GET /v1/tunnels/{tunnel_id}/certificates/{certificate_id}

## beta/user-profiles

- [Action URLs (Beta)](beta/user-profiles/action-urls.md): Create Action URL
- [Create Enrollment URL (Beta)](beta/user-profiles/create-enrollment-url.md): POST /v1/user_profiles/{user_profile_id}/enrollment_url
- [Create User Profile (Beta)](beta/user-profiles/create.md): POST /v1/user_profiles
- [Delete User Profile (Beta)](beta/user-profiles/delete.md): DELETE /v1/user_profiles/{user_profile_id}
- [Eligibility Lists (Beta)](beta/user-profiles/eligibility-lists.md): Download Eligibility List, List Eligibility Lists, Get Eligibility List
- [List User Profiles (Beta)](beta/user-profiles/list.md): GET /v1/user_profiles
- [Providers (Beta)](beta/user-profiles/providers.md): Google
- [Get User Profile (Beta)](beta/user-profiles/retrieve.md): GET /v1/user_profiles/{user_profile_id}
- [Update User Profile (Beta)](beta/user-profiles/update.md): POST /v1/user_profiles/{user_profile_id}

## beta/user-profiles/action-urls

- [Create Action URL (Beta)](beta/user-profiles/action-urls/create.md): POST /v1/user_profiles/{user_profile_id}/action_urls

## beta/user-profiles/eligibility-lists

- [Download Eligibility List (Beta)](beta/user-profiles/eligibility-lists/download.md): GET /v1/user_profiles/eligibility_lists/{eligibility_list_id}/content
- [List Eligibility Lists (Beta)](beta/user-profiles/eligibility-lists/list.md): GET /v1/user_profiles/eligibility_lists
- [Get Eligibility List (Beta)](beta/user-profiles/eligibility-lists/retrieve.md): GET /v1/user_profiles/eligibility_lists/{eligibility_list_id}

## beta/user-profiles/providers

- [Google (Beta)](beta/user-profiles/providers/google.md): Data Controls

## beta/user-profiles/providers/google

- [Data Controls (Beta)](beta/user-profiles/providers/google/data-controls.md): Get Google-Managed Data Controls, Update Google-Managed Data Controls

## beta/user-profiles/providers/google/data-controls

- [Get Google-Managed Data Controls (Beta)](beta/user-profiles/providers/google/data-controls/retrieve.md): GET /v1/user_profiles/{user_profile_id}/providers/google/data_controls
- [Update Google-Managed Data Controls (Beta)](beta/user-profiles/providers/google/data-controls/update.md): POST /v1/user_profiles/{user_profile_id}/providers/google/data_controls

## beta/vaults

- [Archive a Vault (Beta)](beta/vaults/archive.md): POST /v1/vaults/{vault_id}/archive
- [Create a Vault (Beta)](beta/vaults/create.md): POST /v1/vaults
- [Credentials (Beta)](beta/vaults/credentials.md): Archive a Credential, Create a Credential, Delete a Credential, List Credentials, Validate an MCP OAuth Credential, Retrieve a Credential, Update a Credential
- [Delete a Vault (Beta)](beta/vaults/delete.md): DELETE /v1/vaults/{vault_id}
- [List Vaults (Beta)](beta/vaults/list.md): GET /v1/vaults
- [Retrieve a Vault (Beta)](beta/vaults/retrieve.md): GET /v1/vaults/{vault_id}
- [Update a Vault (Beta)](beta/vaults/update.md): POST /v1/vaults/{vault_id}

## beta/vaults/credentials

- [Archive a Credential (Beta)](beta/vaults/credentials/archive.md): POST /v1/vaults/{vault_id}/credentials/{credential_id}/archive
- [Create a Credential (Beta)](beta/vaults/credentials/create.md): POST /v1/vaults/{vault_id}/credentials
- [Delete a Credential (Beta)](beta/vaults/credentials/delete.md): DELETE /v1/vaults/{vault_id}/credentials/{credential_id}
- [List Credentials (Beta)](beta/vaults/credentials/list.md): GET /v1/vaults/{vault_id}/credentials
- [Validate an MCP OAuth Credential (Beta)](beta/vaults/credentials/mcp-oauth-validate.md): POST /v1/vaults/{vault_id}/credentials/{credential_id}/mcp_oauth_validate
- [Retrieve a Credential (Beta)](beta/vaults/credentials/retrieve.md): GET /v1/vaults/{vault_id}/credentials/{credential_id}
- [Update a Credential (Beta)](beta/vaults/credentials/update.md): POST /v1/vaults/{vault_id}/credentials/{credential_id}

## claude-code

- [Trigger a routine through the API](claude-code/routines-fire.md): Start a Claude Code routine session on demand by sending an authenticated POST request.

## compliance

- [Activities](compliance/activities.md): Query compliance activities
- [Apps](compliance/apps.md): Artifacts, Chats, Code, Projects, Sessions
- [Groups](compliance/groups.md): List Compliance Groups, Members, Get Compliance Group
- [Organizations](compliance/organizations.md): List organizations, Roles, Security Posture, Settings, User Preferences, Users

## compliance/activities

- [Query compliance activities](compliance/activities/list.md): GET /v1/compliance/activities

## compliance/apps

- [Artifacts](compliance/apps/artifacts.md): Download artifact content, Get artifact metadata
- [Chats](compliance/apps/chats.md): Delete chat, Files, Generated Files, List chats, Messages
- [Code](compliance/apps/code.md): Artifacts
- [Projects](compliance/apps/projects.md): Attachments, Collaborators, Delete project, Documents, List projects, Get project details
- [Sessions](compliance/apps/sessions.md): Local, Remote

## compliance/apps/artifacts

- [Download artifact content](compliance/apps/artifacts/download.md): GET /v1/compliance/apps/artifacts/{artifact_version_id}/content
- [Get artifact metadata](compliance/apps/artifacts/retrieve.md): GET /v1/compliance/apps/artifacts/{artifact_version_id}

## compliance/apps/chats

- [Delete chat](compliance/apps/chats/delete.md): DELETE /v1/compliance/apps/chats/{claude_chat_id}
- [Files](compliance/apps/chats/files.md): Delete file, Download file content, Get file metadata
- [Generated Files](compliance/apps/chats/generated-files.md): Download a Claude-generated file, Get Claude-generated file metadata
- [List chats](compliance/apps/chats/list.md): GET /v1/compliance/apps/chats
- [Messages](compliance/apps/chats/messages.md): Get chat messages

## compliance/apps/chats/files

- [Delete file](compliance/apps/chats/files/delete.md): DELETE /v1/compliance/apps/chats/files/{claude_file_id}
- [Download file content](compliance/apps/chats/files/download.md): GET /v1/compliance/apps/chats/files/{claude_file_id}/content
- [Get file metadata](compliance/apps/chats/files/retrieve.md): GET /v1/compliance/apps/chats/files/{claude_file_id}

## compliance/apps/chats/generated-files

- [Download a Claude-generated file](compliance/apps/chats/generated-files/download.md): GET /v1/compliance/apps/chats/generated-files/{claude_gen_file_id}/content
- [Get Claude-generated file metadata](compliance/apps/chats/generated-files/retrieve.md): GET /v1/compliance/apps/chats/generated-files/{claude_gen_file_id}

## compliance/apps/chats/messages

- [Get chat messages](compliance/apps/chats/messages/list.md): GET /v1/compliance/apps/chats/{claude_chat_id}/messages

## compliance/apps/code

- [Artifacts](compliance/apps/code/artifacts.md): Delete Code Artifact, Download Code Artifact Content, List Code Artifacts, Download Code Artifact Version Content

## compliance/apps/code/artifacts

- [Delete Code Artifact](compliance/apps/code/artifacts/delete.md): DELETE /v1/compliance/apps/code/artifacts/{artifact_id}
- [Download Code Artifact Content](compliance/apps/code/artifacts/download.md): GET /v1/compliance/apps/code/artifacts/{artifact_id}/content
- [List Code Artifacts](compliance/apps/code/artifacts/list.md): GET /v1/compliance/apps/code/artifacts
- [Download Code Artifact Version Content](compliance/apps/code/artifacts/retrieve-version.md): GET /v1/compliance/apps/code/artifacts/{artifact_id}/versions/{version_id}

## compliance/apps/projects

- [Attachments](compliance/apps/projects/attachments.md): List project attachments
- [Collaborators](compliance/apps/projects/collaborators.md): List project collaborators
- [Delete project](compliance/apps/projects/delete.md): DELETE /v1/compliance/apps/projects/{project_id}
- [Documents](compliance/apps/projects/documents.md): Delete project document, Get project document metadata, Get project document content
- [List projects](compliance/apps/projects/list.md): GET /v1/compliance/apps/projects
- [Get project details](compliance/apps/projects/retrieve.md): GET /v1/compliance/apps/projects/{project_id}

## compliance/apps/projects/attachments

- [List project attachments](compliance/apps/projects/attachments/list.md): GET /v1/compliance/apps/projects/{project_id}/attachments

## compliance/apps/projects/collaborators

- [List project collaborators](compliance/apps/projects/collaborators/list.md): GET /v1/compliance/apps/projects/{project_id}/collaborators

## compliance/apps/projects/documents

- [Delete project document](compliance/apps/projects/documents/delete.md): DELETE /v1/compliance/apps/projects/documents/{document_id}
- [Get project document metadata](compliance/apps/projects/documents/metadata.md): GET /v1/compliance/apps/projects/documents/{document_id}/metadata
- [Get project document content](compliance/apps/projects/documents/retrieve.md): GET /v1/compliance/apps/projects/documents/{document_id}

## compliance/apps/sessions

- [Local](compliance/apps/sessions/local.md): List local sessions, Messages, Retrieve a local session
- [Remote](compliance/apps/sessions/remote.md): List remote sessions, Messages

## compliance/apps/sessions/local

- [List local sessions](compliance/apps/sessions/local/list.md): GET /v1/compliance/apps/sessions/local
- [Messages](compliance/apps/sessions/local/messages.md): Retrieve local session messages
- [Retrieve a local session](compliance/apps/sessions/local/retrieve.md): GET /v1/compliance/apps/sessions/local/{local_session_id}

## compliance/apps/sessions/local/messages

- [Retrieve local session messages](compliance/apps/sessions/local/messages/list.md): GET /v1/compliance/apps/sessions/local/{local_session_id}/messages

## compliance/apps/sessions/remote

- [List remote sessions](compliance/apps/sessions/remote/list.md): GET /v1/compliance/apps/sessions/remote
- [Messages](compliance/apps/sessions/remote/messages.md): Retrieve remote session messages

## compliance/apps/sessions/remote/messages

- [Retrieve remote session messages](compliance/apps/sessions/remote/messages/list.md): GET /v1/compliance/apps/sessions/remote/{claude_remote_session_id}/messages

## compliance/groups

- [List Compliance Groups](compliance/groups/list.md): GET /v1/compliance/groups
- [Members](compliance/groups/members.md): List Compliance Group Members
- [Get Compliance Group](compliance/groups/retrieve.md): GET /v1/compliance/groups/{group_id}

## compliance/groups/members

- [List Compliance Group Members](compliance/groups/members/list.md): GET /v1/compliance/groups/{group_id}/members

## compliance/organizations

- [List organizations](compliance/organizations/list.md): GET /v1/compliance/organizations
- [Roles](compliance/organizations/roles.md): List Compliance Roles, Permissions, Get Compliance Role
- [Security Posture](compliance/organizations/security-posture.md): Get an organization's security posture
- [Settings](compliance/organizations/settings.md): Get effective organization settings
- [User Preferences](compliance/organizations/user-preferences.md): List organization members' personal preferences
- [Users](compliance/organizations/users.md): List organization users

## compliance/organizations/roles

- [List Compliance Roles](compliance/organizations/roles/list.md): GET /v1/compliance/organizations/{org_uuid}/roles
- [Permissions](compliance/organizations/roles/permissions.md): List Compliance Role Permissions
- [Get Compliance Role](compliance/organizations/roles/retrieve.md): GET /v1/compliance/organizations/{org_uuid}/roles/{role_id}

## compliance/organizations/roles/permissions

- [List Compliance Role Permissions](compliance/organizations/roles/permissions/list.md): GET /v1/compliance/organizations/{org_uuid}/roles/{role_id}/permissions

## compliance/organizations/security-posture

- [Get an organization's security posture](compliance/organizations/security-posture/retrieve.md): GET /v1/compliance/organizations/{organization_id}/security_posture

## compliance/organizations/settings

- [Get effective organization settings](compliance/organizations/settings/retrieve.md): GET /v1/compliance/organizations/{organization_id}/settings

## compliance/organizations/user-preferences

- [List organization members' personal preferences](compliance/organizations/user-preferences/list.md): GET /v1/compliance/organizations/{org_uuid}/user_preferences

## compliance/organizations/users

- [List organization users](compliance/organizations/users/list.md): GET /v1/compliance/organizations/{org_uuid}/users

## files

- [Delete File](files/delete.md): DELETE /v1/files/{file_id}
- [Download File](files/download.md): GET /v1/files/{file_id}/content
- [List Files](files/list.md): GET /v1/files
- [Get File Metadata](files/retrieve-metadata.md): GET /v1/files/{file_id}
- [Upload File](files/upload.md): POST /v1/files

## messages

- [Batches](messages/batches.md): Cancel a Message Batch, Create a Message Batch, Delete a Message Batch, List Message Batches, Retrieve Message Batch results, Retrieve a Message Batch
- [Count tokens in a Message](messages/count-tokens.md): POST /v1/messages/count_tokens
- [Create a Message](messages/create.md): POST /v1/messages

## messages/batches

- [Cancel a Message Batch](messages/batches/cancel.md): POST /v1/messages/batches/{message_batch_id}/cancel
- [Create a Message Batch](messages/batches/create.md): POST /v1/messages/batches
- [Delete a Message Batch](messages/batches/delete.md): DELETE /v1/messages/batches/{message_batch_id}
- [List Message Batches](messages/batches/list.md): GET /v1/messages/batches
- [Retrieve Message Batch results](messages/batches/results.md): GET /v1/messages/batches/{message_batch_id}/results
- [Retrieve a Message Batch](messages/batches/retrieve.md): GET /v1/messages/batches/{message_batch_id}

## models

- [List Models](models/list.md): GET /v1/models
- [Get a Model](models/retrieve.md): GET /v1/models/{model_id}

## opentelemetry

- [OpenTelemetry span reference](opentelemetry/spans.md): The OpenTelemetry spans and span attributes that the Claude API and the Anthropic SDK emit.

## organization

- [Academy](organization/academy.md): Enrollments
- [Analytics](organization/analytics.md): Apps, Artifacts, Connectors, Plugins, Skills, Summaries, Users
- [API Keys](organization/api-keys.md): List API Keys, Retrieve API Key (Admin API), Update API Key
- [Compliance Settings](organization/compliance-settings.md): Get Compliance Settings, Update Compliance Settings
- [External Keys](organization/external-keys.md): Create External Key, Delete External Key, List External Keys, Get External Key, Update External Key, Validate External Key
- [Federation](organization/federation.md): Issuers, Rules
- [Invites](organization/invites.md): Create Invite, Delete Invite, List Invites, Get Invite
- [Plugin Marketplaces](organization/plugin-marketplaces.md): List Plugin Marketplaces, Get Plugin Marketplace, Update Plugin Marketplace, Validate Plugin Marketplace Archive, Validate Plugin Marketplace Repository
- [Plugins](organization/plugins.md): Create Plugin, Delete Plugin, Installation Settings, List Plugins, Get Plugin, Shares, Update Plugin, Versions
- [Rate Limits](organization/rate-limits.md): List Organization Rate Limits
- [RBAC Groups](organization/rbac-groups.md): Create RBAC Group, Delete RBAC Group, List RBAC Groups, Members, Get RBAC Group, Update RBAC Group
- [RBAC Roles](organization/rbac-roles.md): List RBAC Roles, Permissions, Get RBAC Role
- [Get Current Organization](organization/retrieve.md): GET /v1/organizations/me
- [Service Accounts](organization/service-accounts.md): Archive Service Account, Create Service Account, List Service Accounts, Get Service Account, Update Service Account, Workspaces
- [Spend Limits](organization/spend-limits.md): Effective, Increase Requests
- [Telemetry Destinations](organization/telemetry-destinations.md): Create a Telemetry Destination, Delete a Telemetry Destination, List Telemetry Destinations, Retrieve a Telemetry Destination, Test a Telemetry Destination, Update a Telemetry Destination, Workspaces
- [Users](organization/users.md): List Users, Remove User, Get User, Update User
- [Workspaces](organization/workspaces.md): Archive Workspace, Create Workspace, List Workspaces, Members, Rate Limits, Get Workspace, Service Accounts, Update Workspace

## organization/academy

- [Enrollments](organization/academy/enrollments.md): List Academy Enrollments

## organization/academy/enrollments

- [List Academy Enrollments](organization/academy/enrollments/list.md): GET /v1/organizations/academy/enrollments

## organization/analytics

- [Apps](organization/analytics/apps.md): Chat
- [Artifacts](organization/analytics/artifacts.md): Get Artifact Activity
- [Connectors](organization/analytics/connectors.md): Get Connector Usage
- [Plugins](organization/analytics/plugins.md): Get Plugin Usage
- [Skills](organization/analytics/skills.md): Get Skill Usage
- [Summaries](organization/analytics/summaries.md): Get Activity Summaries
- [Users](organization/analytics/users.md): List User Activity

## organization/analytics/apps

- [Chat](organization/analytics/apps/chat.md): Projects

## organization/analytics/apps/chat

- [Projects](organization/analytics/apps/chat/projects.md): Get Chat Project Usage

## organization/analytics/apps/chat/projects

- [Get Chat Project Usage](organization/analytics/apps/chat/projects/list.md): GET /v1/organizations/analytics/apps/chat/projects

## organization/analytics/artifacts

- [Get Artifact Activity](organization/analytics/artifacts/list.md): GET /v1/organizations/analytics/artifacts

## organization/analytics/connectors

- [Get Connector Usage](organization/analytics/connectors/list.md): GET /v1/organizations/analytics/connectors

## organization/analytics/plugins

- [Get Plugin Usage](organization/analytics/plugins/list.md): GET /v1/organizations/analytics/plugins

## organization/analytics/skills

- [Get Skill Usage](organization/analytics/skills/list.md): GET /v1/organizations/analytics/skills

## organization/analytics/summaries

- [Get Activity Summaries](organization/analytics/summaries/list.md): GET /v1/organizations/analytics/summaries

## organization/analytics/users

- [List User Activity](organization/analytics/users/list.md): GET /v1/organizations/analytics/users

## organization/api-keys

- [List API Keys](organization/api-keys/list.md): GET /v1/organizations/api_keys
- [Retrieve API Key (Admin API)](organization/api-keys/retrieve.md): GET /v1/organizations/api_keys/{api_key_id}
- [Update API Key](organization/api-keys/update.md): POST /v1/organizations/api_keys/{api_key_id}

## organization/compliance-settings

- [Get Compliance Settings](organization/compliance-settings/retrieve.md): GET /v1/organizations/compliance_settings
- [Update Compliance Settings](organization/compliance-settings/update.md): POST /v1/organizations/compliance_settings

## organization/external-keys

- [Create External Key](organization/external-keys/create.md): POST /v1/organizations/external_keys
- [Delete External Key](organization/external-keys/delete.md): DELETE /v1/organizations/external_keys/{external_key_id}
- [List External Keys](organization/external-keys/list.md): GET /v1/organizations/external_keys
- [Get External Key](organization/external-keys/retrieve.md): GET /v1/organizations/external_keys/{external_key_id}
- [Update External Key](organization/external-keys/update.md): POST /v1/organizations/external_keys/{external_key_id}
- [Validate External Key](organization/external-keys/validate.md): POST /v1/organizations/external_keys/{external_key_id}/validate

## organization/federation

- [Issuers](organization/federation/issuers.md): Archive Federation Issuer, Create Federation Issuer, List Federation Issuers, Get Federation Issuer, Update Federation Issuer
- [Rules](organization/federation/rules.md): Archive Federation Rule, Create Federation Rule, List Federation Rules, Get Federation Rule, Update Federation Rule, Workspaces

## organization/federation/issuers

- [Archive Federation Issuer](organization/federation/issuers/archive.md): POST /v1/organizations/federation_issuers/{federation_issuer_id}/archive
- [Create Federation Issuer](organization/federation/issuers/create.md): POST /v1/organizations/federation_issuers
- [List Federation Issuers](organization/federation/issuers/list.md): GET /v1/organizations/federation_issuers
- [Get Federation Issuer](organization/federation/issuers/retrieve.md): GET /v1/organizations/federation_issuers/{federation_issuer_id}
- [Update Federation Issuer](organization/federation/issuers/update.md): POST /v1/organizations/federation_issuers/{federation_issuer_id}

## organization/federation/rules

- [Archive Federation Rule](organization/federation/rules/archive.md): POST /v1/organizations/federation_rules/{federation_rule_id}/archive
- [Create Federation Rule](organization/federation/rules/create.md): POST /v1/organizations/federation_rules
- [List Federation Rules](organization/federation/rules/list.md): GET /v1/organizations/federation_rules
- [Get Federation Rule](organization/federation/rules/retrieve.md): GET /v1/organizations/federation_rules/{federation_rule_id}
- [Update Federation Rule](organization/federation/rules/update.md): POST /v1/organizations/federation_rules/{federation_rule_id}
- [Workspaces](organization/federation/rules/workspaces.md): Add Federation Rule Workspace, List Federation Rule Workspaces, Remove Federation Rule Workspace

## organization/federation/rules/workspaces

- [Add Federation Rule Workspace](organization/federation/rules/workspaces/add.md): POST /v1/organizations/federation_rules/{federation_rule_id}/workspaces
- [List Federation Rule Workspaces](organization/federation/rules/workspaces/list.md): GET /v1/organizations/federation_rules/{federation_rule_id}/workspaces
- [Remove Federation Rule Workspace](organization/federation/rules/workspaces/remove.md): DELETE /v1/organizations/federation_rules/{federation_rule_id}/workspaces/{workspace_id}

## organization/invites

- [Create Invite](organization/invites/create.md): POST /v1/organizations/invites
- [Delete Invite](organization/invites/delete.md): DELETE /v1/organizations/invites/{invite_id}
- [List Invites](organization/invites/list.md): GET /v1/organizations/invites
- [Get Invite](organization/invites/retrieve.md): GET /v1/organizations/invites/{invite_id}

## organization/plugin-marketplaces

- [List Plugin Marketplaces](organization/plugin-marketplaces/list.md): GET /v1/organizations/plugin_marketplaces
- [Get Plugin Marketplace](organization/plugin-marketplaces/retrieve.md): GET /v1/organizations/plugin_marketplaces/{marketplace_id}
- [Update Plugin Marketplace](organization/plugin-marketplaces/update.md): POST /v1/organizations/plugin_marketplaces/{marketplace_id}
- [Validate Plugin Marketplace Archive](organization/plugin-marketplaces/validate-archive.md): POST /v1/organizations/plugin_marketplaces/validate_archive
- [Validate Plugin Marketplace Repository](organization/plugin-marketplaces/validate-repository.md): POST /v1/organizations/plugin_marketplaces/validate_repository

## organization/plugins

- [Create Plugin](organization/plugins/create.md): POST /v1/organizations/plugins
- [Delete Plugin](organization/plugins/delete.md): DELETE /v1/organizations/plugins/{plugin_id}
- [Installation Settings](organization/plugins/installation-settings.md): List Plugin Installation Settings, Remove Plugin Installation Setting, Set Plugin Installation Setting
- [List Plugins](organization/plugins/list.md): GET /v1/organizations/plugins
- [Get Plugin](organization/plugins/retrieve.md): GET /v1/organizations/plugins/{plugin_id}
- [Shares](organization/plugins/shares.md): List Plugin Shares
- [Update Plugin](organization/plugins/update.md): POST /v1/organizations/plugins/{plugin_id}
- [Versions](organization/plugins/versions.md): Create Plugin Version, Download Plugin Version Archive, List Plugin Versions, Get Plugin Version

## organization/plugins/installation-settings

- [List Plugin Installation Settings](organization/plugins/installation-settings/list.md): GET /v1/organizations/plugins/{plugin_id}/installation_settings
- [Remove Plugin Installation Setting](organization/plugins/installation-settings/remove.md): DELETE /v1/organizations/plugins/{plugin_id}/installation_settings/{target}
- [Set Plugin Installation Setting](organization/plugins/installation-settings/update.md): POST /v1/organizations/plugins/{plugin_id}/installation_settings/{target}

## organization/plugins/shares

- [List Plugin Shares](organization/plugins/shares/list.md): GET /v1/organizations/plugins/{plugin_id}/shares

## organization/plugins/versions

- [Create Plugin Version](organization/plugins/versions/create.md): POST /v1/organizations/plugins/{plugin_id}/versions
- [Download Plugin Version Archive](organization/plugins/versions/download.md): GET /v1/organizations/plugins/{plugin_id}/versions/{version}/content
- [List Plugin Versions](organization/plugins/versions/list.md): GET /v1/organizations/plugins/{plugin_id}/versions
- [Get Plugin Version](organization/plugins/versions/retrieve.md): GET /v1/organizations/plugins/{plugin_id}/versions/{version}

## organization/rate-limits

- [List Organization Rate Limits](organization/rate-limits/list.md): GET /v1/organizations/rate_limits

## organization/rbac-groups

- [Create RBAC Group](organization/rbac-groups/create.md): POST /v1/organizations/rbac_groups
- [Delete RBAC Group](organization/rbac-groups/delete.md): DELETE /v1/organizations/rbac_groups/{rbac_group_id}
- [List RBAC Groups](organization/rbac-groups/list.md): GET /v1/organizations/rbac_groups
- [Members](organization/rbac-groups/members.md): Add RBAC Group Member, List RBAC Group Members, Remove RBAC Group Member
- [Get RBAC Group](organization/rbac-groups/retrieve.md): GET /v1/organizations/rbac_groups/{rbac_group_id}
- [Update RBAC Group](organization/rbac-groups/update.md): POST /v1/organizations/rbac_groups/{rbac_group_id}

## organization/rbac-groups/members

- [Add RBAC Group Member](organization/rbac-groups/members/add.md): POST /v1/organizations/rbac_groups/{rbac_group_id}/members
- [List RBAC Group Members](organization/rbac-groups/members/list.md): GET /v1/organizations/rbac_groups/{rbac_group_id}/members
- [Remove RBAC Group Member](organization/rbac-groups/members/remove.md): DELETE /v1/organizations/rbac_groups/{rbac_group_id}/members/{user_id}

## organization/rbac-roles

- [List RBAC Roles](organization/rbac-roles/list.md): GET /v1/organizations/rbac_roles
- [Permissions](organization/rbac-roles/permissions.md): List RBAC Role Permissions
- [Get RBAC Role](organization/rbac-roles/retrieve.md): GET /v1/organizations/rbac_roles/{rbac_role_id}

## organization/rbac-roles/permissions

- [List RBAC Role Permissions](organization/rbac-roles/permissions/list.md): GET /v1/organizations/rbac_roles/{rbac_role_id}/permissions

## organization/service-accounts

- [Archive Service Account](organization/service-accounts/archive.md): POST /v1/organizations/service_accounts/{service_account_id}/archive
- [Create Service Account](organization/service-accounts/create.md): POST /v1/organizations/service_accounts
- [List Service Accounts](organization/service-accounts/list.md): GET /v1/organizations/service_accounts
- [Get Service Account](organization/service-accounts/retrieve.md): GET /v1/organizations/service_accounts/{service_account_id}
- [Update Service Account](organization/service-accounts/update.md): POST /v1/organizations/service_accounts/{service_account_id}
- [Workspaces](organization/service-accounts/workspaces.md): Add Workspace To Service Account, List Workspaces For Service Account, Remove Workspace From Service Account

## organization/service-accounts/workspaces

- [Add Workspace To Service Account](organization/service-accounts/workspaces/add.md): POST /v1/organizations/service_accounts/{service_account_id}/workspaces
- [List Workspaces For Service Account](organization/service-accounts/workspaces/list.md): GET /v1/organizations/service_accounts/{service_account_id}/workspaces
- [Remove Workspace From Service Account](organization/service-accounts/workspaces/remove.md): DELETE /v1/organizations/service_accounts/{service_account_id}/workspaces/{workspace_id}

## organization/spend-limits

- [Effective](organization/spend-limits/effective.md): List Effective Spend Limits
- [Increase Requests](organization/spend-limits/increase-requests.md): Approve Spend Limit Increase Request, Deny Spend Limit Increase Request, List Spend Limit Increase Requests, Get Spend Limit Increase Request

## organization/spend-limits/effective

- [List Effective Spend Limits](organization/spend-limits/effective/list.md): GET /v1/organizations/spend_limits/effective

## organization/spend-limits/increase-requests

- [Approve Spend Limit Increase Request](organization/spend-limits/increase-requests/approve.md): POST /v1/organizations/spend_limit_increase_requests/{spend_limit_increase_request_id}/approve
- [Deny Spend Limit Increase Request](organization/spend-limits/increase-requests/deny.md): POST /v1/organizations/spend_limit_increase_requests/{spend_limit_increase_request_id}/deny
- [List Spend Limit Increase Requests](organization/spend-limits/increase-requests/list.md): GET /v1/organizations/spend_limit_increase_requests
- [Get Spend Limit Increase Request](organization/spend-limits/increase-requests/retrieve.md): GET /v1/organizations/spend_limit_increase_requests/{spend_limit_increase_request_id}

## organization/telemetry-destinations

- [Create a Telemetry Destination](organization/telemetry-destinations/create.md): POST /v1/organizations/telemetry_destinations
- [Delete a Telemetry Destination](organization/telemetry-destinations/delete.md): DELETE /v1/organizations/telemetry_destinations/{destination_id}
- [List Telemetry Destinations](organization/telemetry-destinations/list.md): GET /v1/organizations/telemetry_destinations
- [Retrieve a Telemetry Destination](organization/telemetry-destinations/retrieve.md): GET /v1/organizations/telemetry_destinations/{destination_id}
- [Test a Telemetry Destination](organization/telemetry-destinations/test.md): POST /v1/organizations/telemetry_destinations/{destination_id}/test
- [Update a Telemetry Destination](organization/telemetry-destinations/update.md): POST /v1/organizations/telemetry_destinations/{destination_id}
- [Workspaces](organization/telemetry-destinations/workspaces.md): Add a Telemetry Destination Workspace, List Telemetry Destination Workspaces, Remove a Telemetry Destination Workspace

## organization/telemetry-destinations/workspaces

- [Add a Telemetry Destination Workspace](organization/telemetry-destinations/workspaces/add.md): POST /v1/organizations/telemetry_destinations/{destination_id}/workspaces/{workspace_id}
- [List Telemetry Destination Workspaces](organization/telemetry-destinations/workspaces/list.md): GET /v1/organizations/telemetry_destinations/{destination_id}/workspaces
- [Remove a Telemetry Destination Workspace](organization/telemetry-destinations/workspaces/remove.md): DELETE /v1/organizations/telemetry_destinations/{destination_id}/workspaces/{workspace_id}

## organization/users

- [List Users](organization/users/list.md): GET /v1/organizations/users
- [Remove User](organization/users/remove.md): DELETE /v1/organizations/users/{user_id}
- [Get User](organization/users/retrieve.md): GET /v1/organizations/users/{user_id}
- [Update User](organization/users/update.md): POST /v1/organizations/users/{user_id}

## organization/workspaces

- [Archive Workspace](organization/workspaces/archive.md): POST /v1/organizations/workspaces/{workspace_id}/archive
- [Create Workspace](organization/workspaces/create.md): POST /v1/organizations/workspaces
- [List Workspaces](organization/workspaces/list.md): GET /v1/organizations/workspaces
- [Members](organization/workspaces/members.md): Create Workspace Member, List Workspace Members, Delete Workspace Member, Get Workspace Member, Update Workspace Member
- [Rate Limits](organization/workspaces/rate-limits.md): List Workspace Rate Limits, Set Workspace Rate Limits
- [Get Workspace](organization/workspaces/retrieve.md): GET /v1/organizations/workspaces/{workspace_id}
- [Service Accounts](organization/workspaces/service-accounts.md): Create Service Account Workspace Member, List Service Account Workspace Members, Delete Service Account Workspace Member, Get Service Account Workspace Member, Update Service Account Workspace Member
- [Update Workspace](organization/workspaces/update.md): POST /v1/organizations/workspaces/{workspace_id}

## organization/workspaces/members

- [Create Workspace Member](organization/workspaces/members/add.md): POST /v1/organizations/workspaces/{workspace_id}/members
- [List Workspace Members](organization/workspaces/members/list.md): GET /v1/organizations/workspaces/{workspace_id}/members
- [Delete Workspace Member](organization/workspaces/members/remove.md): DELETE /v1/organizations/workspaces/{workspace_id}/members/{user_id}
- [Get Workspace Member](organization/workspaces/members/retrieve.md): GET /v1/organizations/workspaces/{workspace_id}/members/{user_id}
- [Update Workspace Member](organization/workspaces/members/update.md): POST /v1/organizations/workspaces/{workspace_id}/members/{user_id}

## organization/workspaces/rate-limits

- [List Workspace Rate Limits](organization/workspaces/rate-limits/list.md): GET /v1/organizations/workspaces/{workspace_id}/rate_limits
- [Set Workspace Rate Limits](organization/workspaces/rate-limits/update.md): POST /v1/organizations/workspaces/{workspace_id}/rate_limits/{rate_limit_id}

## organization/workspaces/service-accounts

- [Create Service Account Workspace Member](organization/workspaces/service-accounts/add.md): POST /v1/organizations/workspaces/{workspace_id}/service_accounts
- [List Service Account Workspace Members](organization/workspaces/service-accounts/list.md): GET /v1/organizations/workspaces/{workspace_id}/service_accounts
- [Delete Service Account Workspace Member](organization/workspaces/service-accounts/remove.md): DELETE /v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}
- [Get Service Account Workspace Member](organization/workspaces/service-accounts/retrieve.md): GET /v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}
- [Update Service Account Workspace Member](organization/workspaces/service-accounts/update.md): POST /v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}

## skills

- [Create Skill](skills/create.md): POST /v1/skills
- [Delete Skill](skills/delete.md): DELETE /v1/skills/{skill_id}
- [List Skills](skills/list.md): GET /v1/skills
- [Get Skill](skills/retrieve.md): GET /v1/skills/{skill_id}
- [Versions](skills/versions.md): Create Skill Version, Delete Skill Version, List Skill Versions, Get Skill Version

## skills/versions

- [Create Skill Version](skills/versions/create.md): POST /v1/skills/{skill_id}/versions
- [Delete Skill Version](skills/versions/delete.md): DELETE /v1/skills/{skill_id}/versions/{version}
- [List Skill Versions](skills/versions/list.md): GET /v1/skills/{skill_id}/versions
- [Get Skill Version](skills/versions/retrieve.md): GET /v1/skills/{skill_id}/versions/{version}

## user-profiles

- [Action URLs](user-profiles/action-urls.md): Create Action URL
- [Create User Profile](user-profiles/create.md): POST /v1/user_profiles
- [Delete User Profile](user-profiles/delete.md): DELETE /v1/user_profiles/{user_profile_id}
- [List User Profiles](user-profiles/list.md): GET /v1/user_profiles
- [Get User Profile](user-profiles/retrieve.md): GET /v1/user_profiles/{user_profile_id}
- [Update User Profile](user-profiles/update.md): POST /v1/user_profiles/{user_profile_id}

## user-profiles/action-urls

- [Create Action URL](user-profiles/action-urls/create.md): POST /v1/user_profiles/{user_profile_id}/action_urls
