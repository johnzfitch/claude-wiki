---
title: "Workload authorization grants"
source_url: https://platform.claude.com/docs/en/managed-agents/workload-authorization-grants
description: "Let an agent call an OAuth-protected MCP server as itself, with no secret for you to store."
updated: 2026-12-18
---

# Workload authorization grants

> [!NOTE]
> Workload authorization grants are in beta and available by request. [Request access](https://claude.com/form/workload-authorization-grants) for your organization.

Workload authorization grants (WAG) are part of agent identity in Claude Managed Agents. They let an agent access an MCP server under its own identity, not as you. There’s no token or secret for you to create, store, or rotate. WAG is based on the [Workload Authorization Grant draft specification](https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/).

Use WAG when an agent doesn’t act for any one user, such as an agent that triages all new support tickets. In contrast, if an agent acts for a specific user, such as to read their email, store that user’s token instead (see [Authenticate with vaults](vaults.md)).

## How it works

You set up the credential once, and Anthropic gets an access token whenever an agent needs one:

1. **You add a `wag` credential to a vault.** The response includes an issuer URL that identifies your organization. You register that issuer with the MCP server’s authorization server.
2. **Anthropic signs a grant.** When a session calls the MCP server, Anthropic signs a grant, a short-lived JSON Web Token (JWT) that identifies the agent and your organization. For everything a grant includes, see [Grant claims](accept-workload-auth-grants.md#grant-claims).
3. **Anthropic exchanges the grant for an access token.** It sends the grant to the MCP server’s authorization server and receives an access token in return. It then calls the MCP server with that token.

## Before you begin

You need the following:

* **Access for your organization:** [Request access](https://claude.com/form/workload-authorization-grants) if you haven’t already.
* **An MCP server that supports WAG:** Check the server’s documentation to confirm support. If you run the server yourself, see [Accept workload authorization grants](accept-workload-auth-grants.md).
* **An agent that uses the server:** See [Declare MCP servers on the agent](mcp-connector.md#declare-mcp-servers-on-the-agent).
* **Permission to create vaults and credentials in the workspace where your agents run:** The `developer` organization role has this permission in the Default Workspace, and the [Workspace Developer role](../manage-claude/workspaces.md#workspace-roles-and-permissions) has it in other workspaces. Authenticate with [CLI sign-in](../cli-sdks-libraries/cli/authentication.md), [Workload Identity Federation](../manage-claude/workload-identity-federation.md), or a [Developer API key](../manage-claude/api-keys.md). Admin API keys aren’t supported.

## Set up the credential

**1. Create a vault**

[Create a vault](vaults.md#create-a-vault) for your `wag` credentials. A `wag` credential specifies which server to call, not which agent is calling. Agents that share the vault don’t share an identity: each agent’s grant carries its own agent ID, and each agent gets its own access token.

This example uses a token from [CLI sign-in](../cli-sdks-libraries/cli/authentication.md). On a server or in CI, use a token from [Workload Identity Federation](../manage-claude/workload-identity-federation.md) instead. You can also pass a Developer API key in this header.

**cURL**

```bash
curl --fail-with-body -sS https://api.anthropic.com/v1/vaults \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{"display_name": "Service accounts"}'
```

**CLI**

```bash
ant apply vaults/service_accounts.yaml
```

**`vaults/service_accounts.yaml`**

```yaml
# yaml-language-server: $schema=https://platform.claude.com/schemas/ant/beta/vault.json
display_name: Service accounts
```

[`ant apply`](../cli-sdks-libraries/cli/apply.md) creates the vault from `vaults/service_accounts.yaml`, prints its ID, and records it in `claude-lock.json`.

**Python**

```python
vault = client.beta.vaults.create(display_name="Service accounts")
print(vault.id)
```

**TypeScript**

```typescript
const vault = await client.beta.vaults.create({ display_name: "Service accounts" });
console.log(vault.id);
```

**C#**

```csharp
var vault = await client.Beta.Vaults.Create(new() { DisplayName = "Service accounts" });
Console.WriteLine(vault.ID);
```

**Go**

```go
vault, err := client.Beta.Vaults.New(ctx, anthropic.BetaVaultNewParams{
	DisplayName: "Service accounts",
})
if err != nil {
	panic(err)
}
fmt.Println(vault.ID)
```

**Java**

```java
var vault = client.beta().vaults().create(VaultCreateParams.builder()
    .displayName("Service accounts")
    .build());
IO.println(vault.id());
```

**PHP**

```php
$vault = $client->beta->vaults->create(displayName: 'Service accounts');
echo $vault->id . "\n";
```

**Ruby**

```ruby
vault = client.beta.vaults.create(display_name: "Service accounts")
puts vault.id
```

**Rust**

```rust
let params = VaultCreateParams::new("Service accounts");
let vault = client.beta().vaults().create(params).await?;
println!("{}", vault.id);
```

**Terraform**

```hcl
resource "anthropic_beta_vault" "service_accounts" {
  display_name = "Service accounts"
}
```

Copy the vault’s ID from the output. You use it in the next step.

**2. Add the credential to the vault**

Create a credential with `type` set to `wag` and the following fields. The MCP server’s documentation tells you which optional fields to set. These fields are immutable, so to change one, [replace the credential](#if-you-need-to-change-a-credential).

* **`mcp_server_url` (java: `mcpServerUrl`; php: `mcpServerURL`; csharp: `McpServerUrl`; go: `MCPServerURL`):** The server’s `https` URL, as declared on the agent.
* **`scope` (csharp, go: `Scope`) (optional):** The OAuth scopes to request, separated by spaces. The authorization server determines which scopes to grant. If you omit it, the authorization server applies its default scope or refuses the request.
* **`aud_tenant` (java, php: `audTenant`; csharp, go: `AudTenant`) (optional):** The identifier of your account on the authorization server, such as `acme-prod`. Set it if the server requires one, typically when you have [several accounts on one server](#if-you-have-several-accounts-on-one-server).

Before you run the example, replace the following values:

* **`vlt_011CZkZDLs7fYzm1hXNPeRjv`:** The ID of the vault you created.
* **`https://mcp.example.com/mcp`:** Your MCP server’s URL.
* **`tickets:read`:** The scopes to request. If you don’t need any, remove the field.

This example uses a token from [CLI sign-in](../cli-sdks-libraries/cli/authentication.md), but any of the [supported credentials](#before-you-begin) works in this header.

**cURL**

```bash
curl --fail-with-body -sS \
  https://api.anthropic.com/v1/vaults/vlt_011CZkZDLs7fYzm1hXNPeRjv/credentials \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{
    "display_name": "Tickets",
    "auth": {
      "type": "wag",
      "mcp_server_url": "https://mcp.example.com/mcp",
      "scope": "tickets:read"
    }
  }'
```

Pass `auth` with the `--auth` flag rather than through standard input. Some `ant` releases silently drop `scope` when it’s passed through standard input.

**CLI**

```bash
ant beta:vaults:credentials create \
  --vault-id vlt_011CZkZDLs7fYzm1hXNPeRjv \
  --display-name Tickets \
  --auth '{type: wag, mcp_server_url: "https://mcp.example.com/mcp", scope: "tickets:read"}'
```

**3. Copy your issuer URL**

Copy the `issuer` URL from the `auth` object in the response. It identifies your organization in every grant and doesn’t open in a browser. All of your `wag` credentials share the same issuer.

```json
{
  "type": "wag",
  "mcp_server_url": "https://mcp.example.com/mcp",
  "aud_tenant": null,
  "scope": "tickets:read",
  "issuer": "https://identity.anthropic.com/issuers/iss_abcdefghijklmnopqrstuv"
}
```

**4. Register the issuer with the authorization server**

Where you register your issuer depends on the MCP server. In the server’s documentation or admin settings, look for how to accept workload authorization grants. Register your full issuer URL there and give your agents access. If you run the server yourself, see [Trust a customer issuer](accept-workload-auth-grants.md#trust-a-customer-issuer).

You might also need the following:

* **Agent IDs:** Include every agent that calls the server in a [multiagent session](multiagent-orchestration.md#connect-agents-to-mcp-servers). An [inline agent](multiagent-orchestration.md#predefined-and-inline-agents) uses the identity of the session’s agent.
* **A workspace ID:** Use the ID of the [workspace where the sessions run](../manage-claude/workspaces.md). It covers every current and future agent in that workspace.

**5. Start a session with the vault**

[Reference the vault at session creation](vaults.md#reference-the-vault-at-session-creation), as you would any other vault.

## Check the result

Creating a credential doesn’t contact the server, so run a session to test the setup:

1. Send the session a message that requires one of the server’s tools. If the call requires approval, [confirm the tool call](events-and-streaming.md#confirm-a-tool-call).
2. In the [session’s events](events-and-streaming.md#list-past-events), look for an `agent.mcp_tool_result` event with the tool’s output. If you see an error instead, see [If a call fails](#if-a-call-fails).
3. If the MCP server provides logs or a dashboard, check that the call appears under the agent you expect.

The [validation endpoint for OAuth credentials](vaults.md#diagnose-an-oauth-refresh-failure) doesn’t support `wag` credentials.

## Technical details, rules, and special cases

### How tokens are shared and renewed

Anthropic requests an access token the first time a call needs one. It requests a new one when the token nears expiry or the server returns a 401. Each agent gets its own access token for each credential. All sessions for a single agent that use the credential share that token. An inline agent or an [outcome evaluation](define-outcomes.md) uses the token of the session’s agent.

### If a call fails

If Anthropic can’t get a valid token, or the MCP server rejects the token, the session reports an error:

* **While connecting to the server:** The session emits a [`session.error` event](mcp-connector.md#handle-connection-and-authentication-failures), and the turn continues without the server’s tools. The error type is `mcp_authentication_failed_error` for a refused grant or token, and `mcp_connection_failed_error` when the token endpoint is unavailable.
* **During a tool call:** The session emits an `agent.mcp_tool_result` event with `is_error` (java, php: `isError`; csharp, go: `IsError`) set.

To try again, send the session another message. After the authorization server refuses a grant, Anthropic backs off before it sends another one, even for new sessions. To request a new token immediately, [replace the credential](#if-you-need-to-change-a-credential).

Anthropic limits how many grants it signs for your organization each minute. If you exceed the limit, calls that need a new token fail until the next minute.

### If you have several accounts on one server

The name `aud_tenant` is short for “audience tenant.” The audience is the authorization server that receives the grant, and the tenant is your account on that server.

One authorization server often serves many accounts, and your issuer is the same for all of your accounts. For example, you might have two accounts with an issue tracker, `acme-prod` and `acme-sandbox`, behind the same MCP server URL. Create one credential for each account, in separate vaults, and set `aud_tenant` (java, php: `audTenant`; csharp, go: `AudTenant`) to that account’s identifier. The authorization server can then issue the token for the correct account. A session uses one credential for each server URL, so reference only the vault for the account you want.

### If you use an identity provider

Using an identity provider to control which agents get access is in beta. For integration details, mention your provider when you request access.

### If you need to change a credential

You can update `display_name` (java, php: `displayName`; csharp, go: `DisplayName`) and `metadata` (csharp, go: `Metadata`), but not the fields in `auth` (csharp, go: `Auth`). To change one of those fields, record the credential’s current values, archive or delete the credential, and create a new one. An archived `wag` credential has no value for `scope` (csharp, go: `Scope`), `aud_tenant` (java, php: `audTenant`; csharp, go: `AudTenant`), or `issuer` (csharp, go: `Issuer`).

### If another credential matches the same server

A `wag` credential follows the same rules as other MCP credentials. See [Add a credential](vaults.md#add-a-credential) for duplicates in one vault, and [Reference the vault at session creation](vaults.md#reference-the-vault-at-session-creation) for matches in several vaults.

### Field limits

| Field | Maximum | Format |
| --- | --- | --- |
| `mcp_server_url` (java: `mcpServerUrl`; php: `mcpServerURL`; csharp: `McpServerUrl`; go: `MCPServerURL`) | 2,047 characters | Default port, public ASCII hostname with no trailing dot, no username or password |
| `scope` (csharp, go: `Scope`) | 512 characters, 16 values | OAuth scope values, excluding scopes that Anthropic reserves |
| `aud_tenant` (java, php: `audTenant`; csharp, go: `AudTenant`) | 256 characters | Printable ASCII with no spaces |

The MCP server URL can’t point to an [MCP tunnel](../agents-and-tools/mcp-tunnels/overview.md).

## Availability

Workload authorization grants are in beta on every model.

### API support

#### Claude API

| API | Status | Models |
| --- | --- | --- |
| [Managed Agents](overview.md) | Beta | [All models](../models/overview.md) |

### Required beta headers

[Beta headers overview](../../api-reference/beta-headers.md)

Beta headers allow you to access experimental features and new model capabilities before they become part of the standard API.

* `managed-agents-2026-04-01`

### Data handling

[Data handling overview](../manage-claude/api-and-data-retention.md#feature-eligibility)

| Item | Zero data retention | HIPAA |
| --- | --- | --- |
| Status | Not eligible | Not eligible |
| Details | Not eligible for ZDR, except for self-hosted Managed Agents under Legacy ZDR. Sessions are stateful resources; transcripts persist until you delete them. [Learn more](self-hosted-data-and-access.md#how-long-data-is-kept) | Not eligible for HIPAA. Applies to all Managed Agents sub-features. |

Applicable endpoints:

* `/v1/agents`
* `/v1/sessions`
* `/v1/environments`

## Next steps

- [Permission policies](permission-policies.md): Control when the agent can run the server’s tools.
