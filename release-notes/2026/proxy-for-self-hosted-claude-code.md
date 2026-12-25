---
title: "The self-hosted Agent Proxy for Claude Code is now available in beta"
source_url: https://claude.com/changelog/proxy-for-self-hosted-claude-code
description: "The self-hosted Agent Proxy for Claude Code is now in beta, and it lets sessions on your self-hosted runners use your internal APIs and tools without being given your services' credentials."
published: 2026-12-18
---

# The self-hosted Agent Proxy for Claude Code is now available in beta

The self-hosted Agent Proxy for Claude Code is now in beta, and it lets sessions on your self-hosted runners use your internal APIs and tools without being given your services' credentials.

You can now run the [self-hosted Agent Proxy](../../claude-code/self-hosted-agent-proxy.md), a Linux program, in your network between self-hosted Claude Code sessions and the services they call. It checks each request with Anthropic's servers and adds your credentials to allowed requests.

The proxy runs in your network, but some session data still reaches Anthropic, including request details that can contain cookies or API keys. [See what the proxy sends](../../claude-code/self-hosted-agent-proxy-data.md). Without network rules that limit your runners to the proxy, sessions can connect to other hosts directly.

The proxy is in beta for eligible Team and Enterprise organizations that run Claude Code on self-hosted runners, and it needs [Claude Tag](../../claude-apps/claude-tag/admins/setup-overview.md) set up. To start, follow the [setup docs](../../claude-code/self-hosted-agent-proxy-setup.md).

- **Launch stage:** Beta
- **Product:** Claude Code
- **Feature:** Admin controls
- **Department:** Engineering, IT and admins
- **Account type:** Team, Enterprise
- **Related links:** [Docs](../../claude-code/self-hosted-agent-proxy.md)
