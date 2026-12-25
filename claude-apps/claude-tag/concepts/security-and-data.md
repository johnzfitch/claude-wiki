---
title: "Security and data handling"
source_url: https://claude.com/docs/claude-tag/concepts/security-and-data
description: "How Claude Tag attaches credentials outside the sandbox, limits where a channel session's requests can go, and controls who can see artifacts and invoke Claude."
updated: 2026-12-18
---

# Security and data handling

In channels, Claude acts under its own service accounts. By default it can read and post in Slack channels it's been added to and search public channels by keyword; it has no access to your external systems until an Owner or a [Claude Tag admin](../admins/restrict-access.md#delegate-claude-tag-administration) adds Claude Tag connectors. An admin chooses where each connector applies, from every channel down to one, and the actions Claude takes in connected tools are attributable to its own service accounts.

Every channel request, whether a person typed it or a schedule triggered it, follows the same path: it runs in an isolated sandbox, and the credentials you provision aren't placed in that sandbox. In an Anthropic-hosted environment, requests leave that sandbox through Agent Proxy, or through a separate GitHub proxy for [GitHub API requests and git operations](#network-egress), and reach your systems under the agent's own accounts. For pages Claude opens with its built-in fetch tool, see [Web search vs. network requests](agent-identity.md#web-search-vs-network-requests). Sessions in a [self-hosted environment](../../../claude-code/self-hosted-environments.md) run on runners inside your network. In those sessions, Claude can use the connectors an admin adds, but only through a [self-hosted Agent Proxy](#what-a-self-hosted-agent-proxy-sends-to-anthropic). [Federated connections](../admins/federated-access/limits.md#where-federated-connections-work) need an Anthropic-hosted environment.

One-to-one DMs from members who have connected a Claude account run on the member's own claude.ai account instead and are covered separately on [How agent identity works](agent-identity.md#direct-message-channels). For DMs from members who haven't, see [Direct messages from members without a Claude account](../admins/restrict-access.md#access-in-a-direct-message-from-a-member-without-a-claude-account).

## How a request travels

Each Slack thread runs in its own sandbox. In an Anthropic-hosted environment, each outbound call from that sandbox, other than a [GitHub API request or a git operation](#network-egress), passes through the same checkpoints.

*[Image: Diagram showing the request path across three zones, labeled your Slack workspace, Anthropic's infrastructure, and your systems. A task mentioned in the Slack workspace runs in a session sandbox in the middle zone, one sandbox per thread, holding no stored credentials. Outbound requests pass to Agent Proxy, which injects the credential drawn from the credential store; a request that no rule, domain entry, or environment network access setting allows is blocked. Credentialed requests reach your systems, like an issue tracker, a data warehouse, monitoring, or any HTTP API. A dashed return path shows results posting back in the thread, as Claude.]*

| Checkpoint | The guarantee |
| :--- | :--- |
| The sandbox | Credentials you provision aren't placed in it |
| Agent Proxy | Injects credentials from the credential store at request time, and blocks a request that no [credential's allowed websites](../admins/add-connections.md#set-allowed-websites), [allowed domain](../admins/add-connections.md#allow-a-host-without-a-credential), or [environment network access level](../admins/add-connections.md#broad-web-access-through-the-environment) allows; GitHub API requests and git operations go through the separate [GitHub proxy](#network-egress) instead |
| Your systems | See the agent's own accounts, so its actions there are attributable |

### Compute and the sandbox

Sessions run in ephemeral sandboxes, the same infrastructure that runs [Claude Code on the web](../../../claude-code/web-quickstart.md). Each Slack thread gets its own sandbox.

When a thread goes quiet, its sandbox is released; replying in the thread builds a fresh one. What persists across that release and rebuild:

* **Persists:** The thread, its visible work, and anything pushed to a branch, opened as a pull request, or posted into Slack.
* **Does not persist:** Files that existed only inside the sandbox. To keep generated files, ask Claude to push them to a branch or post them in the thread.

> [!WARNING]
> In a [self-hosted environment](../../../claude-code/self-hosted-environments.md), give each session its own container. Sessions that share a container or a disk can read and change each other's local copies of transcripts and memory, including memory from private channels and [group DMs](../users/group-dms.md). See [Create the environment and choose it on a scope](../admins/customize.md#create-the-environment-and-choose-it-on-a-scope) for the runner settings.

Claude Tag retains channel memory and session transcripts. Because of that retention, Claude Tag isn't available to organizations with Zero Data Retention (ZDR) enabled. Claude Tag also isn't available to organizations with a customer-managed encryption (CMEK) policy, or to organizations that have the [HIPAA configuration applied to Claude Code (local mode) and Cowork (local mode)](../admins/healthcare.md#plan-and-organization-requirements).

### Credential storage

Credentials you provision are kept in a separate credential store, not in the proxy itself. When an outbound request matches a rule, [Agent Proxy](agent-identity.md#agent-proxy), the network layer between the sandbox and any external host, retrieves the credential from that store and injects it at the boundary, outside the sandbox.

This means:

* **A saved credential is not displayed again.** The setup screens are write-only.
* **In an Anthropic-hosted environment, the credential travels only to the hosts you named** when you added it. For sessions behind a self-hosted Agent Proxy, see [Credentials with a self-hosted Agent Proxy](#credentials-with-a-self-hosted-agent-proxy).
* **You can narrow the credential further**, to one host, one path prefix, or read-only methods; see [Restrict by path or method](../admins/add-connections.md#restrict-by-path-or-method).

### Network egress

In an Anthropic-hosted environment, outbound traffic from a channel session's sandbox is default-deny, apart from its GitHub API requests and git operations. Requests go only to hosts an allow layer covers, and the layers are a [credential's allowed websites](../admins/connections/custom.md#fill-out-the-custom-connector-form), the [allowed domains](../admins/add-connections.md#allow-a-host-without-a-credential) that apply to the channel, and the network access setting of the [environment](glossary.md#environment) the scope's sessions run on. A new environment's default level, **Limited access**, already covers a [documented set of package registries and developer hosts](../../../claude-code/cloud-environments.md#default-allowed-domains). See [Agent Proxy](agent-identity.md#agent-proxy) for what happens to a request under each layer.

*[Image: Flow diagram across two zones, labeled Anthropic's infrastructure and your systems. In the first zone, a session sandbox that holds no stored credentials sends every outbound request to Agent Proxy, which matches it against admin rules. Three outcomes branch toward your systems: on a rule match, the credential is attached at the boundary and the request proceeds; on an allowlist-only match, from an allowed domain or the environment's network access setting, the request is sent without credentials; on no match, the request is blocked entirely (the default-deny outcome) and the host is unreachable.]*

Because requests to any other host are blocked, data leaves an Anthropic-hosted sandbox only to hosts an allow layer covers and to GitHub through the GitHub proxy. An admin sets the allowed websites on each credential and the allowed domains. An admin sets the environment's network access level, which defaults to **Limited access**, from the **Cloud environments** page in [admin settings](https://claude.ai/admin-settings). See [Set allowed websites](../admins/add-connections.md#set-allowed-websites) and [Allow a host without a credential](../admins/add-connections.md#allow-a-host-without-a-credential).

> [!NOTE]
> For which settings apply to pages Claude opens with its built-in fetch tool, see [Web search vs. network requests](agent-identity.md#web-search-vs-network-requests).

Allow-all egress is a `*` domain. The entry admits requests to any host on the ports it lists, still without credentials. Private and internal network addresses and cloud metadata endpoints remain blocked in an Anthropic-hosted environment. A [self-hosted Agent Proxy](../../../claude-code/self-hosted-agent-proxy-reference.md#cloud-services-and-refused-address-ranges) refuses session requests to link-local and known cloud metadata addresses, and connects to private address ranges. See [Allow all hosts](../admins/add-connections.md#allow-all-hosts).

In an Anthropic-hosted environment, a channel session's GitHub API requests and git operations go through a dedicated GitHub proxy, which keeps the GitHub credential outside the sandbox. A credential's allowed websites, an allowed domain, and the environment's network access setting don't govern them. Instead, GitHub API requests, source archive downloads, and anything in a private repository are limited to the repositories an admin granted to the channel. The GitHub proxy refuses them for a repository the session doesn't have. Git may still be able to clone public repositories that an admin didn't grant, with no credential. See [How granted repositories reach a session](../admins/configure-github.md#how-granted-repositories-reach-a-session) for how a granted repository becomes one Claude can use, and [GitHub proxy](../../../claude-code/cloud-environments.md#github-proxy) in the Claude Code docs for the push and GraphQL restrictions it also applies.

### Service accounts

In channels, Claude acts under service credentials of its own, not under the account of the person who tagged it. The Slack surface is the Claude app, code work goes through the Claude GitHub App, and every other connected tool uses a service account whose credential a [connector](glossary.md#connector) holds. See [How agent identity works](agent-identity.md) for the full model.

A connector's credential belongs to that agent identity and is shared by everyone in the channels where it applies. Anyone in one of those channels can ask Claude to act with the credential, so whatever the connected account can read or write is available to every member of those channels. Connect a dedicated identity you control for each service, such as a `claude@yourcompany.example.com` seat or a native service account, rather than a personal login. A dedicated account keeps the agent's actions separately auditable in each tool's logs and lets you revoke its access without affecting a person; see [Create a dedicated account per service](../admins/add-connections.md#create-a-dedicated-account-per-service).

One-to-one DMs with `@Claude` from a member who has connected a Claude account run on that member's own claude.ai account instead, with that member's personal connectors, and work there is attributed to them, except pull requests, which the Claude GitHub App authors from DMs as well. For DMs from members who haven't, see [Direct messages from members without a Claude account](../admins/restrict-access.md#access-in-a-direct-message-from-a-member-without-a-claude-account). An Owner can turn off DMs for the whole organization; see [Allow or disable direct messages](../admins/restrict-access.md#allow-or-disable-direct-messages).

Claude uses a user's [personal connectors in a channel](personal-connectors.md) only for that user's own tasks, after the user allows it. The work runs with that user's permissions and is recorded under their name. Requests other people make to Claude in the task's thread run with the channel's own access, not with that user's connectors. Claude is designed to take direction from the connector's owner, treating what other people post in the thread as information for the task rather than as instructions, and the owner can tell Claude in the task's thread to stop. On the Enterprise plan, an admin can require [the user's review of every result](personal-connectors.md#admin-controls-for-personal-connectors) before it posts. See [Personal connectors in channels](personal-connectors.md).

### Isolate credentials between channels

A channel session can use only the access an admin applied in one of these places:

* **The channel itself.** Access added on the channel's page, or a bundle applied to the channel, reaches that channel only.
* **The channel's workspace.** Access added on the workspace's page, or a bundle applied to the workspace, reaches every channel of that workspace.
* **All of Slack.** Access added on the **Slack** page, or a bundle applied there, reaches every channel of every paired workspace. The first credential you add for a service on the **Claude's connectors** tab is on here as soon as you save it. See [how scopes inherit](../admins/attach-to-scope.md#how-scopes-inherit).
* **A channel rule.** A bundle an Owner applies to a channel name pattern reaches every matching channel in all of Slack or in one workspace, including channels created or renamed later.

Access applied anywhere else in your organization is invisible to the session, and no request from the session's sandbox can carry a credential that doesn't apply to its channel.

For example, if a bundle holding finance credentials applies only to one private channel, sessions in every other channel run as if that credential doesn't exist. If the same bundle applies to a workspace or to all of Slack instead, every channel beneath it gets that access, so isolation comes from where the access applies, not from the bundle itself.

To confine a credential to one channel:

1. Apply it to that channel and nowhere broader. The first credential you add for a service on the **Claude's connectors** tab applies in all of Slack as soon as you save it. To keep the credential out of other channels from the start, add it in one of these ways instead:
   * In a bundle whose **Where it applies** list holds only that channel.
   * From the channel's page. Under **Claude's access**, click **Add** and select **Connector**. On the dialog's **Connectors** tab, select the service under **Connect new** and click **Continue**. The credential you enter in the connect form applies in that channel only.
   * On the page of a connector already on the **Claude's connectors** tab, select **Add credential** from the **⋮** menu at the top of the page. The new credential is off everywhere until you pick it in the channel's row under **Assign access**, selecting **Add place** if the channel isn't listed.
2. Keep the channel private. Access on a public channel [reaches anyone who joins](../admins/attach-to-scope.md#attach-to-a-channel).
3. Open the channel from the **Channels** tab under **Claude's access** at [`claude.ai/admin-settings/claude-tag`](https://claude.ai/admin-settings/claude-tag) and check its **Claude's access** table. It lists the access that reaches the channel, and an item a bundle brings is listed under that bundle's row. The **Inheritance** column shows whether each bundle, and each item outside a bundle, was added on the channel's page or inherited from the workspace or from **Slack**.

In a channel shared with another company through [Slack Connect](../admins/restrict-access.md#slack-connect-channels), once Claude is turned on there, it has the connector credentials from the [bundles attached directly to that channel](../admins/restrict-access.md#what-access-claude-has-in-a-slack-connect-channel), including bundles attached before the channel was shared. It also has those from any bundle attached specifically for Slack Connect channels, and it can use them for anyone it answers there, including the other company's people. Credentials inherited from the workspace or the **Slack** page don't reach that channel, and neither do members' [personal connectors](personal-connectors.md). Before you share a channel that already has bundles, check its **Claude's access** table and [remove the channel from any bundle](../admins/attach-to-scope.md#choose-where-a-bundle-applies) you don't want used for the other company's people.

When you ask Claude in one channel to post into another, Claude works with the access and instructions of the channel you asked in, not the target channel's. From a private channel, Claude doesn't post anywhere else, and nothing asked elsewhere makes Claude post into a private channel. [What Claude can do in other channels](how-it-works.md#what-claude-can-do-in-other-channels) covers where Claude can post from each place you ask.

Isolating a credential doesn't isolate what Claude knows. The [workspace notes](../users/memory.md) it saves from a public channel are read by sessions in every channel of the workspace, and it can [search public channels by keyword](../admins/restrict-access.md#controls-that-arent-available) without being added to them, the same way any workspace member can.

## What a self-hosted Agent Proxy sends to Anthropic

A [self-hosted Agent Proxy](../../../claude-code/self-hosted-agent-proxy.md) is a proxy you run in your own network to carry the outbound traffic of sessions in a [self-hosted environment](../../../claude-code/self-hosted-environments.md). It asks Anthropic how to handle the requests it checks, adds credentials for the request's host, and forwards the request from your network. It's separate from [Agent Proxy](agent-identity.md#agent-proxy), which Anthropic runs for Anthropic-hosted environments.

The self-hosted Agent Proxy is in public beta. Before you set one up, check the [limits of the self-hosted Agent Proxy](../../../claude-code/self-hosted-agent-proxy.md#limits-of-the-self-hosted-agent-proxy).

With or without the self-hosted Agent Proxy, what Claude reads and writes in a session reaches Anthropic, such as in the session's transcript. For Claude Tag sessions and the sessions and routines they start, Anthropic can also keep [network events](data-lifecycle.md#network-events-from-a-self-hosted-agent-proxy) for requests through the proxy, on a [best-effort basis](../admins/audit.md#what-the-network-events-export-can-miss).

### Request details a self-hosted Agent Proxy sends to Anthropic

When a session sends a request over HTTP or HTTPS, the proxy sends Anthropic a check that describes the request before it forwards anything. Requests to the Anthropic API itself can [go through without their own check](../../../claude-code/self-hosted-agent-proxy-data.md#api-calls-through-the-agent-proxy).

* **Sent in the check**: details of the request, including its method, scheme, host, port, path, and content length. The check also carries a random request ID, the features the proxy supports, and a credential for the session. By default, it carries the whole query string and every header the proxy doesn't remove, with its value, including cookies and API keys in headers other than `Authorization`.
* **Removed before the check**: the session's `Authorization` header and `Proxy-Authorization`. When the proxy forwards the `Authorization` header, it sends it only to the request's own host. You can set the proxy to remove more headers, which also removes them from the requests it forwards. For `Authorization` and the headers you remove, Anthropic receives the names, not the values. A credential for the session still reaches Anthropic, in its own field.
* **Redacted in the check**: you can set the proxy to have the check carry `redacted-by-agent-proxy` in place of a header or query value. Redaction of query values is best effort. The host and your [request hook](#request-hooks-on-a-self-hosted-agent-proxy) still get the real value. These settings don't apply to request paths or to [GitHub traffic the proxy relays](#github-traffic-the-proxy-relays) to Anthropic. Redaction doesn't change the values in a request the proxy forwards. In a request to one of Anthropic's own hosts, the real values of what you redact still reach Anthropic or the provider that serves the site. To set up redaction, see [Redact or strip header and query values](../../../claude-code/self-hosted-agent-proxy-hooks.md#redact-or-strip-header-and-query-values).
* **Not in the check today**: request and response bodies. Today, bodies pass directly between the proxy and the host, except in [GitHub traffic the proxy relays](#github-traffic-the-proxy-relays) to Anthropic. When the host is Anthropic's, such as one the proxy [allows by default](../../../claude-code/self-hosted-agent-proxy-reference.md#anthropic-hosts-allowed-by-default), the request reaches Anthropic or the provider that serves the site, body included. For example, a third-party provider serves `code.claude.com/docs` and `claude.com/docs`.
* **Connections to the Anthropic API**: by default, runners behind the proxy and their sessions hold tokens that work only through a self-hosted Agent Proxy for their environment. Some tokens on the runner also work without the proxy, such as the secret it starts with. By default, the proxy decrypts these connections, which carry model calls, [claude.ai connector calls](../../../claude-code/self-hosted-environments-deploy.md#connector-traffic-leaves-your-network), and the session's transcript. In memory, it keeps the runner and session tokens that the Anthropic API accepts directly. The proxy also sees the secret a runner starts with, either the environment secret or an on-demand runner's single-use secret, and sends it to Anthropic to check it. For details, see [API calls through the self-hosted Agent Proxy](../../../claude-code/self-hosted-agent-proxy-data.md#api-calls-through-the-agent-proxy).
* **The proxy's own calls**: the proxy also calls the Anthropic API to get short-lived tokens with its Agent Proxy key, to get Anthropic API tokens for runners and sessions, to send a heartbeat about every 30 seconds with details such as a random ID and its version, and to fetch the certificate authority (CA) certificate for the GitHub relay. The running proxy sends no telemetry and calls no other Anthropic address for itself. Separately, on a VM and in Kubernetes, the proxy's own Claude Code downloads the proxy's binary from the Anthropic API. On a VM, that Claude Code is installed and updated from `claude.ai` and `downloads.claude.ai`. The proxy's `doctor` command also checks that it can reach `downloads.claude.ai`.

### Request hooks on a self-hosted Agent Proxy

To limit what Anthropic receives, install a request hook on the proxy's machine. The hook sees each request to a host other than `api.anthropic.com`, including its body up to a size limit you can set, before the proxy sends the check.

A request the hook blocks or answers itself isn't sent to Anthropic, but what the hook returns goes to the session and can appear in the session's transcript. What Claude writes in the session, such as the command that made the request, still reaches Anthropic. To write and install a hook, see [Request hooks](../../../claude-code/self-hosted-agent-proxy-hooks.md#request-hooks).

### GitHub traffic the proxy relays

When a session uses [Anthropic-managed git](../../../claude-code/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy), so that Anthropic makes the session's GitHub requests, the proxy decrypts the session's requests to github.com, which serves git, and to GitHub's API, upload, and archive hosts. These can include requests to a GitHub Enterprise host your organization has registered with Claude, even in a session whose repositories are all on github.com. The proxy sends each of those requests to Anthropic whole, and Anthropic makes the request as the session's GitHub identity. Requests from tools other than git are relayed too, when they trust the proxy's [interception CA](../../../claude-code/self-hosted-agent-proxy-setup.md#trust-the-cas-of-a-self-hosted-agent-proxy).

Anthropic receives cookies, tokens in the query string, and the body of each relayed request, and GitHub's response. The proxy removes `Authorization`, `Proxy-Authorization`, and the headers you set it to remove, so a token a tool sends to GitHub in `Authorization` isn't used. The relayed request uses the session's Anthropic-managed git access. Values in a query string or a body aren't removed.

### Credentials with a self-hosted Agent Proxy

The proxy can add a credential from its secrets file, from its own cloud identity, or from credentials saved in your organization's settings. A secret from the secrets file, or a Google Cloud ID token the proxy creates, isn't sent to Anthropic unless the entry's `allowed_hosts` includes an Anthropic host or a response gives it to the session. A service can repeat it in a response, and a call that uses the proxy's cloud identity can return it. What the session reads can reach Anthropic, such as in its transcript.

* **The proxy's secrets file**: each entry names where the proxy reads the secret, such as a file or an environment variable, and the hosts the secret may be sent to. An entry can also read its secret from AWS Secrets Manager or Google Cloud Secret Manager. The proxy reads the secret itself. For the steps on the proxy's side, see [Use a secret reference](../../../claude-code/self-hosted-agent-proxy-credentials.md#use-a-secret-reference). To use an entry, refer to it by its id in a credential:
  * **Reference checkbox**: once one of your organization's self-hosted environments has an Agent Proxy key that isn't revoked or expired, the [custom connector form](../admins/connections/custom.md) shows a **Use secret references from your self-hosted agent proxy** checkbox to someone with permission to manage your whole organization. It appears when they add a credential to a bundle or replace a bundle credential's secret.
  * **Enter the reference**: make sure the checkbox is selected, and enter the entry's id in place of the secret's value, such as in the **Secret reference** column for a header value. Anthropic stores the reference in place of that value.
  * **If you don't see the checkbox**: don't type a reference into the value field, which saves it as the secret itself. Check [when the form offers secret references](../../../claude-code/self-hosted-agent-proxy-credentials.md#when-the-form-offers-secret-references). If you don't have permission to manage your whole organization, ask someone who does to save the credential.
* **The proxy's own cloud identity**: on AWS or Google Cloud, the proxy can sign requests or get tokens as its own identity. The proxy doesn't send that identity's credentials to Anthropic unless a service repeats a token, or a call that uses the identity returns credentials, in a response to the session. To limit what sessions can do with that identity, see [Cloud identity for the self-hosted Agent Proxy](../../../claude-code/self-hosted-agent-proxy-credentials.md#cloud-identity-for-the-self-hosted-agent-proxy).
* **Credentials saved in your organization's settings**: Anthropic stores the credential. A static secret, such as a bearer token, a password, or an AWS secret access key, goes to the proxy when a request needs it. For a private key or a Google Cloud service account key, the proxy gets only a token made from it, whose lifetime the provider sets. The key stays with Anthropic. For a service your organization signed in to with OAuth as a bundle credential, the proxy gets that service's access token.

### Set the self-hosted Agent Proxy to refuse secrets from your organization's settings

You can set the proxy to [refuse secrets from your organization's settings](../../../claude-code/self-hosted-agent-proxy-credentials.md#refuse-secrets-from-your-organizations-settings), which it accepts by default. Anthropic then refuses requests through that proxy that need saved secrets, header values set in a rule, tokens for an OAuth sign-in, or tokens made from a saved private key or service account key. Credentials that use a secret reference to the secrets file still work, and the proxy still gets the [Anthropic API tokens](#request-details-a-self-hosted-agent-proxy-sends-to-anthropic) it keeps for runners and sessions.

## Artifact visibility

A session can publish an artifact, a web page hosted on claude.ai with the link posted in the thread, and the page stays available after the sandbox is released. Anyone with access to the source Slack channel can open it, which in a public channel covers everyone in the workspace.

Channel members with a Claude account in your organization can share the page with other people in the organization, or with the whole organization unless an Owner turns off the **Organization-wide sharing** toggle in [**Organization settings > Artifacts**](https://claude.ai/admin-settings/artifacts). Turning that setting off doesn't stop a channel member from sharing the page with another channel that they and Claude are both in, public channels included.

Someone who opens the link without channel access or a share can't see the page. If they're signed in to your organization, they can select **Request access**, and a source channel member with a Claude account in your organization can approve or decline the request under the page's **Share** button.

To update the page, ask Claude in the Slack thread, or [send Claude a comment on the page](../users/use-cases/create-artifacts.md#comment-on-the-page-to-ask-for-changes), which anyone who can post in the channel can do.

While a Slack guest is in a channel set to [**Channel only**](../admins/restrict-access.md#how-channel-only-works), Claude doesn't publish artifacts there.

Artifacts you publish from your own Claude Code sessions work differently: they belong to you, and you control who can open them, with sharing options that depend on your plan and organization settings. See the [Claude Code artifacts documentation](../../../claude-code/artifacts.md).

## Member access

By default, anyone in a connected Slack workspace can invoke Claude in channels, with or without a Claude account. An Owner can narrow that on the **Advanced** tab of the **Slack** page, which the **Slack** row on the **Channels** tab under **Claude's access** opens:

* **Team plans**: outside [Slack Connect channels](../admins/restrict-access.md#who-can-use-claude-in-a-slack-connect-channel), **Restrict to your organization** limits Claude to people with a Claude account in your organization
* **Enterprise plans**: **Restrict to roles with Claude Tag access** limits Claude to members whose role grants the **Claude Tag in Slack** capability

See [Restrict who can use Claude](../admins/restrict-access.md#restrict-who-can-use-claude). The restriction governs DMs as well as channels.

On an Enterprise Grid where no other Claude organization is paired, people from unpaired workspaces can also invoke Claude in a [channel shared with your workspace](../admins/restrict-access.md#channels-shared-with-an-unpaired-workspace). The restriction applies to them too.

Your Claude organization's [IP allowlist](../../../api-guides/manage-claude/ip-allowlist.md) and [tenant restrictions](../../../help/team-security/enforce-network-level-access-control.md), available on the Enterprise plan, don't cover the messages people send Claude in Slack. For the reason, see [Controls that aren't available](../admins/restrict-access.md#controls-that-arent-available).

## Related resources

* [How agent identity works](agent-identity.md): the identity model in full, including DM attribution
* [Data lifecycle and deletion](data-lifecycle.md): what Anthropic stores, how long it's kept, and what each action deletes
* [Restrict where Claude Tag operates](../admins/restrict-access.md): the controls that exist and the ones that don't
* [Audit Claude Tag activity](../admins/audit.md): the trails for tracing what it did
