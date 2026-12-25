---
title: "Network requirements"
source_url: https://claude.com/docs/claude-tag/admins/network-requirements
description: "Claude Tag in an Anthropic-hosted environment reaches your services from Anthropic's published outbound IP addresses, over HTTP and HTTPS only."
updated: 2026-12-24
---

# Network requirements

If your sessions run in an Anthropic-hosted environment and a service you want to connect (a data warehouse, an internal API, a GitHub organization with an IP allow list) restricts access by source IP, add Anthropic's outbound IP addresses to its allowlist. For sessions behind a [self-hosted Agent Proxy](../concepts/security-and-data.md#what-a-self-hosted-agent-proxy-sends-to-anthropic), check [where requests come from](#add-anthropics-outbound-ip-addresses-to-your-allowlist). Share this page with the team that manages the allowlist.

## Add Anthropic's outbound IP addresses to your allowlist

In an Anthropic-hosted environment, requests from Claude to your services originate from Anthropic's network. The addresses are on [Anthropic's list of outbound IP addresses](../../../api-reference/ip-addresses.md#outbound-ip-addresses). Check it when you create the rule. When sessions run behind a [self-hosted Agent Proxy](../concepts/security-and-data.md#what-a-self-hosted-agent-proxy-sends-to-anthropic), the requests that the proxy forwards come from your own network. Some requests, such as [GitHub traffic the proxy relays](../concepts/security-and-data.md#github-traffic-the-proxy-relays), still come from Anthropic's network.

The addresses are shared across Anthropic services, and dedicated per-organization addresses aren't available, so the allowlist entries admit Anthropic's infrastructure as a whole. Your credential's [allowed websites](add-connections.md#set-allowed-websites) are what scope which of *your* systems Claude can call. For GitHub, the repositories you granted to the channel do that scoping instead, except that git may still be able to clone public repositories you didn't grant; see [Network egress](../concepts/security-and-data.md#network-egress).

> [!NOTE]
> If your Google Cloud project uses VPC Service Controls, an IP-based access level doesn't admit Claude's requests through a BigQuery connection or a Google Cloud identity. Add ingress rules for the [BigQuery connection](connections/bigquery.md#allow-the-connection-through-a-vpc-service-controls-perimeter) or the [Google Cloud identity](federated-access/gcp.md#allow-the-connection-through-a-vpc-service-controls-perimeter) instead.

## Internet reachability

> [!WARNING]
> A connected service that Claude reaches from an Anthropic-hosted environment must accept traffic from the internet (restricted by IP allowlist if you like). A service reachable only inside your private network can't be connected from that environment; private networking such as PrivateLink or VPC peering is not supported.

In an Anthropic-hosted environment, [Agent Proxy](../concepts/agent-identity.md#agent-proxy) carries HTTP and HTTPS only. A service reachable only over another protocol, such as SSH or a database's native wire protocol, can't be connected; put an HTTP API in front of it instead.

## IP allowlist vs. allowed websites

The IP allowlist on your service and the [allowed websites](add-connections.md#set-allowed-websites) on a connection are opposite sides of the same boundary:

|  | IP allowlist | Allowed websites |
| :--- | :--- | :--- |
| **Who configures it** | Your team, on your service | You, on the connection in Claude |
| **What it decides** | Which networks may reach the service | Which hosts a credential may be sent to |

## Events and webhooks

Events from connected services, like GitHub activity, are delivered directly to Anthropic, so there is no inbound listener to configure on your side.

## IP allowlist and tenant restrictions for your Claude organization

Your Claude organization's [IP allowlist](../../../api-guides/manage-claude/ip-allowlist.md) and [tenant restrictions](../../../help/team-security/enforce-network-level-access-control.md), available on the Enterprise plan, don't cover the messages people send Claude in Slack. For the reason, see [Controls that aren't available](restrict-access.md#controls-that-arent-available).

## Related resources

* [Add connections](add-connections.md#set-allowed-websites): the allowed-websites setting (the other direction: what Claude is allowed to reach)
* [Allow a host without a credential](add-connections.md#allow-a-host-without-a-credential): how hosts become reachable from a channel, including [allow-all egress](add-connections.md#allow-all-hosts)
* [How agent identity works](../concepts/agent-identity.md): how credentials are injected at the network boundary
* [Setup overview](setup-overview.md): back to the console flow once the allowlist is in place
