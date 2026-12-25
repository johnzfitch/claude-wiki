---
title: "API Safeguards Tools"
source_url: https://support.claude.com/en/articles/9199617-api-safeguards-tools
description: "Whether you are just starting the process of setting up safeguards for your API deployment of Claude, or your deployment is already running, here are some strategies to consider when building your…"
updated: 2026-09-14
---

# API Safeguards Tools

Whether you are just starting the process of setting up safeguards for your API deployment of Claude, or your deployment is already running, here are some strategies to consider when building your own AI safety program. These suggestions are designed to help you comply with our **[Terms of Service](../../company/legal/commercial-terms.md)** and **[Usage Policy](../../company/legal/usage-policy.md)**, which prohibit certain uses of Claude. Failure to comply with the **[Terms](../../company/legal/commercial-terms.md)** and **[Usage Policy](../../company/legal/usage-policy.md)** may result in suspension or termination of your access to the services.

**Basic Safeguards**

- Store IDs linked with each API call, so if you need to pinpoint specific violative content you have the ability to find it in your systems.
- Consider assigning IDs to users, which can help you track specific individuals who are violating Anthropic’s AUP, allowing for more targeted action in cases of misuse.
  - The choice to **[pass IDs to Anthropic through the API](../../api-reference/messages/create.md#:~:text=models%20for%20details.-,metadata,object,-An%20object%20describing)** is up to you. But, if provided, we can more precisely pinpoint violations. To help protect end-users' privacy, any IDs passed should be cryptographically hashed.
- Consider requiring customer to sign-up for an account on your platform before utilizing Claude
- Ensure your customers understand permitted uses
- Warn, throttle, or suspend users who repeatedly violate Anthropic’s **[Terms of Service](../../company/legal/commercial-terms.md)** and **[Usage Policy](../../company/legal/usage-policy.md)**

**Intermediate Safeguards**

- Create customization frameworks that restrict end-user interactions with Claude to a limited set of prompts or only allow Claude to review a specific knowledge corpus that you already have, which will decrease the ability of users to engage in violative behavior.
- Anthropic runs real-time safeguards on API inputs and outputs by default. There is no additional opt-in filter to enable. You can add your own moderation layer in your application; see the moderation guidance in the developer docs.
- *For Bedrock Customers:*
  - Activate your private S3 bucket in order to store prompts and completions for your own evaluation

**Advanced Safeguards**

- **[Use Claude for your content moderation](../../api-guides/about-claude/use-case-guides/content-moderation.md)**
- Run a moderation API against all end-user prompts before they are sent to Claude to ensure they are not harmful

**Comprehensive Safeguards**

- Set up an internal human review system to flag prompts that are marked by Claude (being used for content moderation) or a moderation API as harmful so you can intervene to restrict or remove users with high violation rates.
