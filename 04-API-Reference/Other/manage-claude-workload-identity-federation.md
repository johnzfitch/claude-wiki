---
title: "Workload Identity Federation - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/workload-identity-federation"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:27:20Z"
tags: ["api"]
---

2.  [Connect to the API](manage-claude-authentication.md)

# Workload Identity Federation

Authenticate workloads to the Claude API with short-lived identity tokens from your own identity provider instead of long-lived static API keys.

Workload Identity Federation (WIF) lets your workloads authenticate to the Claude API with short-lived OpenID Connect (OIDC) tokens instead of long-lived `sk-ant-...` API keys. The tokens come from an identity provider (IdP) you already operate: AWS IAM, Google Cloud, or any standards-compliant OIDC issuer such as GitHub Actions, Kubernetes, SPIFFE, Microsoft Entra ID, or Okta.

Your workload presents a signed JWT from your identity provider. Anthropic validates it against trust rules you configure in the Claude Console and returns a short-lived Anthropic access token bound to a service account in your organization. There are no static secrets to mint, store in CI, rotate, or leak.

Workload Identity Federation strengthens your security posture by replacing static API keys with tokens that expire in minutes rather than never. It is not a complete security solution on its own. Federated authentication is only as strong as the upstream identity provider that signs the JWT. Pair Workload Identity Federation with the controls your IdP already supports (workload identity binding, conditional access, audit logging) for defense in depth.

## Concepts

You configure three resources in the Claude Console before any workload can federate. Together they express “tokens signed by issuer X, with claims that look like Y, may act as service account Z.”

### Service accounts

A **service account** (`svac_...`) is a named, non-human identity inside your Anthropic organization. It is the principal that a [service account key](manage-claude-api-keys.md#key-types) or a federated token acts as. Service accounts live at the organization level. Unlike a human user, a service account has no email, no password, and no Console login. Every service account is a member of your organization’s default workspace. To let a service account act in any other workspace, add it as a member of that workspace. This applies to federated tokens and to service account keys scoped to the organization.

Each federated token is scoped to one workspace. If the federation rule is enabled for one workspace, the token is scoped to that workspace. If the rule is enabled for all workspaces or for more than one, the exchange request must set `workspace_id` to one of them. Otherwise, the exchange fails. It also fails if the service account isn’t a member of the token’s workspace. A federated token follows its workspace’s rate limits and usage attribution, the same as an API key.

A workspace API key *is* a credential, whereas a service account *has* credentials. Because each workload authenticates as a named service account, you can more easily audit which workloads acted as which service account.

### Federation issuers

A **federation issuer** (`fdis_...`) registers an OIDC identity provider with your organization. Registering an issuer tells Anthropic “JWTs signed by this provider may assert workload identity for my org.”

An issuer has two pieces of configuration:

- **Issuer URL:** The exact `iss` claim value that appears in the provider’s JWTs, for example `https://token.actions.githubusercontent.com` or `https://oidc.eks.us-west-2.amazonaws.com/id/EXAMPLE`.
- **JWKS source:** How Anthropic fetches the public keys to verify JWT signatures. Use `discovery` (the default) for any provider that serves `/.well-known/openid-configuration` at its issuer URL. Use `explicit_url` to point at a JWKS endpoint directly. Use `inline` to upload the key set for issuers that are not reachable from the public internet, for example a private Kubernetes cluster.

Issuer and JWKS URLs must be `https`, on port 443, and use a public DNS hostname that resolves to public IP addresses. Anthropic does not accept IP literals. These constraints apply only to URLs Anthropic fetches. In `explicit_url` and `inline` modes, Anthropic compares the `issuer_url` as a string, and the URL may reference an internal hostname.

You typically register one issuer for each environment: your production EKS cluster, your staging cluster, and GitHub Actions are three separate issuers.

### Federation rules

A **federation rule** (`fdrl_...`) binds an issuer to a service account: “when a JWT from issuer X has claims that look like Y, mint a token for service account Z with scope S.”

A rule defines match conditions, a target, and the authorization scope and token lifetime that apply when the rule matches:

- **Match:** The conditions an incoming JWT must satisfy. You can match on a `subject_prefix`, an exact `audience`, a map of exact claim values, a [Common Expression Language (CEL)](https://cel.dev/) `condition` expression for complex logic, or any combination. A `subject_prefix` is an exact match, such as `system:serviceaccount:prod:worker`, or a prefix match with a trailing `*`. Set at least one of `subject_prefix`, `claims`, or `condition`. All configured matchers must pass for Anthropic to accept the JWT.
- **Target:** The service account the matched JWT maps to.
- **Authorization:** The OAuth `scope` granted on the minted token. The default is `workspace:developer`, which grants the same access as a workspace API key. Some products lock the scope when you create a rule from their flow. For example, the [MCP tunnels](../Agents-Tools/agents-and-tools-mcp-tunnels-overview.md) create-tunnel modal creates rules scoped to `workspace:manage_tunnels`. See [OAuth scopes](manage-claude-wif-reference.md#oauth-scopes). The rule also sets `token_lifetime_seconds` (60 to 86,400, default 3,600).

A single issuer can have many rules: one for each team, namespace, or permission level. Anthropic evaluates rules by ID. The client specifies which rule to use in the exchange request, and Anthropic verifies that the JWT satisfies that rule’s match criteria. There is no implicit rule search.

## How it works

1.  **Your IdP issues a JWT to the workload.** On most platforms, the JWT is already available to the workload through a Kubernetes projected service-account token, the Google Cloud metadata server, the Azure Instance Metadata Service (IMDS), or the GitHub Actions OIDC endpoint. The JWT’s `iss` claim identifies the provider, and its `sub` and other claims identify the specific workload.
2.  **The SDK exchanges the JWT for an Anthropic access token.** The SDK posts the JWT to `POST /v1/oauth/token` using the [RFC 7523](https://www.rfc-editor.org/rfc/rfc7523) `jwt-bearer` grant. Anthropic verifies the JWT against the issuer’s JWKS and the federation rule’s match conditions. It then returns a short-lived `sk-ant-oat01-...` token that acts on behalf of the rule’s target service account.
3.  **The SDK sends the token on every request and refreshes it before it expires.** Your application code constructs the client with no API key and calls the API as usual. The SDK reruns the exchange before the token expires.

## Set up federation

These steps are for workloads that call the Claude API directly. To call Claude through a cloud platform’s own endpoint, use that platform’s credentials instead. For example, Claude Models on Google Cloud (Anthropic managed) uses [Google Cloud credentials](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#authentication).

You need the admin role in your Anthropic organization. You also need an OIDC-capable identity provider with a reachable JWKS endpoint, or a JWKS document you can paste for air-gapped clusters. Your workload must be able to obtain an identity token from that provider.

The **Connect workload** wizard creates all three resources (the issuer, the service account, and the federation rule) in one guided flow, then verifies the connection end to end.

1.  1

    ### Open Connect workload

    In the Claude Console, go to the [Workload identity](https://platform.claude.com/keys/workload-identity) page (`platform.claude.com/keys/workload-identity`) and select **Connect workload**.

2.  2

    ### Choose your provider

    Select the tile for your identity provider: GitHub Actions, AWS, Google Cloud, Microsoft Entra ID, or Kubernetes. Each tile prefills the issuer URL pattern and the match fields that provider’s JWTs support. For any other standards-compliant provider (such as SPIFFE or Okta), select **Custom OIDC**.

3.  3

    ### Fill in the guided fields

    The wizard walks you through the provider-specific fields: the issuer configuration, the match conditions for incoming JWTs, and names for the service account and federation rule it creates. The wizard prefills `oauth_scope=workspace:developer` and `token_lifetime_seconds=600`. Adjust these if your workload needs a different scope or lifetime. When a request omits `token_lifetime_seconds`, the API default is 3,600 seconds.

4.  4

    ### Verify the issuer

    Optionally select **Verify issuer** to dry-run the issuer configuration before the wizard creates anything. Verification confirms Anthropic can fetch and parse the JWKS from the URLs you entered, which catches reachability and configuration mistakes early.

5.  5

    ### Test the connection

    The wizard creates the issuer, service account, and federation rule, then listens for a successful token exchange for 15 minutes. Trigger an exchange from your workload within that window (see [Authenticate from your workload](#authenticate-from-your-workload)) to confirm the setup works. If the window elapses, the resources persist. You can rerun the test from the federation rule’s detail page. Note the rule’s ID (`fdrl_...`) and the service account ID (`svac_...`) the wizard creates. Your workload passes both in every token-exchange request, along with your organization ID and, when the rule covers more than one workspace, your workspace ID.

To manage these resources programmatically, see [Manage WIF with the Admin API](manage-claude-wif-admin-api.md). For complete parameter details and response schemas, see the [Service accounts API reference](../Endpoints/organization-service-accounts.md), [Federation issuers API reference](../Endpoints/organization-federation-issuers.md), and [Federation rules API reference](../Endpoints/organization-federation-rules.md).

## Authenticate from your workload

With federation configured, your workload exchanges its IdP-issued JWT for an Anthropic token at runtime. The SDK handles the exchange and refresh loop for you. For debugging, or for a language without SDK support, [Token exchange request](manage-claude-wif-reference.md#token-exchange-request) lists the fields of the underlying HTTP request.

### Construct the SDK client

You can construct the client with explicit credentials or with no arguments. With no arguments, the SDK resolves credentials from environment variables or the active profile, as described under [Credential precedence](#credential-precedence). The zero-argument form is the recommended pattern for production workloads. Ship the same container image everywhere and inject `ANTHROPIC_FEDERATION_RULE_ID`, `ANTHROPIC_ORGANIZATION_ID`, `ANTHROPIC_SERVICE_ACCOUNT_ID`, `ANTHROPIC_WORKSPACE_ID`, and `ANTHROPIC_IDENTITY_TOKEN_FILE` for each environment.

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
from anthropic import Anthropic, WorkloadIdentityCredentials, IdentityTokenFile

client = Anthropic(
    credentials=WorkloadIdentityCredentials(
        identity_token_provider=IdentityTokenFile(
            "/var/run/secrets/anthropic.com/token"
        ),
        federation_rule_id="fdrl_...",
        organization_id="00000000-0000-0000-0000-000000000000",
        service_account_id="svac_...",
        workspace_id="wrkspc_...",
    ),
)

message = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello, Claude"}],
)
print(next(block.text for block in message.content if block.type == "text"))
```

The token-exchange response follows [RFC 6749 §5.1](https://www.rfc-editor.org/rfc/rfc6749#section-5.1). See [Token exchange response](manage-claude-wif-reference.md#token-exchange-response) for the field reference.

## Credential precedence

The SDK resolves credentials in a five-tier order: constructor arguments, then `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN`, then an explicit `ANTHROPIC_PROFILE`, then the federation environment variables, then the implicit active profile. The first source that yields a credential wins.



`ANTHROPIC_API_KEY` sits above the federation tiers, so a leftover key in the environment silently overrides federation. When migrating a workload from API keys to Workload Identity Federation, confirm `ANTHROPIC_API_KEY` is unset everywhere that workload runs (container environment, CI secrets, shell profiles). The CLI’s [`ant auth status`](cli-sdks-libraries-cli-authentication.md#check-authentication-status) command reports which source won.

For the full precedence table, the meaning of each tier, and the profile file schema, see [Credential precedence in the WIF reference](manage-claude-wif-reference.md#credential-precedence).

## Migrate from API keys

To switch an existing workload from a static API key to federation without downtime:

1.  **Configure federation in parallel.** Complete the steps in [Set up federation](#set-up-federation) and confirm the federation rule matches your workload’s token. Leave the existing `ANTHROPIC_API_KEY` in place for now.
2.  **Check which credential wins.** Run `ant auth status` from inside the workload (or inspect SDK debug logs). Because `ANTHROPIC_API_KEY` sits above the federation tiers in the precedence chain, the API key still wins at this stage.
3.  **Unset `ANTHROPIC_API_KEY` everywhere it is injected.** Remove it from CI secrets, container environment, and shell profiles (see the preceding warning). Rerun `ant auth status` and confirm the federation source now wins.
4.  **Delete the API key.** Once the workload is running on the federated token, delete the key on the [API keys](platform-claude-com-playground.md) page (`platform.claude.com/keys/api-keys`) in the Claude Console.

## Token lifetime and refresh

The minted Anthropic token’s lifetime is the lesser of (a) the rule’s `token_lifetime_seconds` (default 3,600 seconds) and (b) twice the remaining lifetime of the IdP JWT you presented. The result is never less than 60 seconds. The second bound prevents an Anthropic token from outliving the upstream identity it was derived from by more than a small margin.

The SDK caches the token and refreshes it on a two-tier schedule:

- **Advisory refresh** at expiry minus 120 seconds. The SDK attempts a new exchange. If the token endpoint is unreachable, the SDK continues serving the cached token, which is still valid for roughly 90 more seconds.
- **Mandatory refresh** at expiry minus 30 seconds. A failed exchange at this point results in an error. The cached token is too close to expiry to be safe.

Because the SDK rereads `ANTHROPIC_IDENTITY_TOKEN_FILE` on every exchange, it automatically picks up rotated projected tokens (Kubernetes service-account tokens, for example, rotate well before their `exp`).

By default, identity tokens that carry a `jti` claim are single-use. Each exchange must present a JWT that has not been exchanged before. Presenting the same JWT again fails with the reason `jti_reused` on the [authentication history page](https://platform.claude.com/keys/workload-identity?tab=history) in the Claude Console. If your workload fetches its own tokens from your identity provider, mint a fresh JWT for each exchange instead of reusing a cached one. Retry loops are the usual cause of reuse. The SDK rereads `ANTHROPIC_IDENTITY_TOKEN_FILE` on every exchange, so the file must hold a new token before each refresh. A refresh that rereads an unrotated token fails the same way, as does a restarted process that presents a token it already exchanged. Rotating the token well within the minted token’s lifetime keeps the file ahead of the refresh schedule. If your token source cannot rotate that often, you can disable `check_jti` for that issuer as a last resort. This removes replay protection for every rule on the issuer. See [JWT verification](manage-claude-wif-reference.md#jwt-verification) for details.

## Identity providers

Each guide covers where the JWT comes from on that platform, what its claims look like, and the issuer and rule configuration to register.



[AWS](manage-claude-wif-providers-aws.md)

STS web identity tokens, or EKS projected service-account tokens.



[Google Cloud](manage-claude-wif-providers-gcp.md)

Google-signed identity tokens from the metadata server.



[Microsoft Entra ID](manage-claude-wif-providers-azure.md)

Managed Identity (IMDS) and Entra Workload ID on AKS.


Keyless CI authentication with the Actions OIDC token.



[Kubernetes](manage-claude-wif-providers-kubernetes.md)

Self-managed and on-premise clusters using projected service-account tokens.

[SPIFFE](manage-claude-wif-providers-spiffe.md)

Workloads with SPIFFE JWT-SVIDs from SPIRE or another conformant issuer.



[Okta](manage-claude-wif-providers-okta.md)

Okta service applications using client-credentials flow.

## See also

- [Manage WIF with the Admin API](manage-claude-wif-admin-api.md): create issuers, service accounts, and rules from infrastructure as code
- [WIF reference](manage-claude-wif-reference.md): environment variables, profile file schema, validation rules, and error codes
- [Authentication](manage-claude-authentication.md): all the SDK’s authentication options
- [Admin API reference](../Admin/http-beta-organization.md): generated request and response schemas for every Admin API endpoint

[PreviousApp Attest](manage-claude-app-attest.md)[NextManage with the Admin API](manage-claude-wif-admin-api.md)
