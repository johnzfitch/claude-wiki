---
title: "Claude Platform OAuth - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/oauth-apps/overview"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:27:48Z"
tags: ["api", "oauth"]
---

# Claude Platform OAuth

Let your users sign in or pay for usage with their Claude account.



Claude Platform OAuth is a Beta Service: prerelease software provided under your agreement with Anthropic, such as the [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms), and the [Service Specific Terms](https://www.anthropic.com/legal/service-specific-terms). Endpoints, parameters, and behavior can change during the beta. It might not be suitable for production use.

If your users already use Claude, you might want them to sign up without a new password or to pay for usage through their own organization. With Claude Platform OAuth, people use their Claude account to approve what your product asks for. It powers features such as these:

- [Signing in with Claude](manage-claude-oauth-apps-sign-in-with-claude.md) lets your users sign up for and log in to your product with their Claude account.
- [Linked billing](platform-claude-com-manage-claude-oauth-apps-organization-billing-connections.md) lets your customers pay for the Claude usage in your product through their own Claude organization.

To call Claude for your own product with your organization’s credentials, you don’t need an OAuth app: see [Authentication](manage-claude-authentication.md).

The rest of this page, up to [Choose your path](#choose-your-path), uses Linked billing to explain OAuth apps. For the sign-in flow, see [How signing in with Claude works](manage-claude-oauth-apps-sign-in-with-claude.md#how-it-works).

To offer Linked billing, you need an OAuth app and an [identity provider](#no-client-secret) that issues tokens to your back end. Your customers need a Claude organization that pays Anthropic directly: see [Eligible customers](platform-claude-com-manage-claude-oauth-apps-organization-billing-connections.md#eligible-customers).

## How it works

A customer approves your app once. That creates a connection, which ties their Claude organization to your app until they or you end it.

A user at your customer’s company clicks the [Link your Claude organization button](manage-claude-oauth-apps-buttons.md#linked-billing) in your product. Your back end sends them to Claude’s approval page on `auth.claude.com`. If they have the Admin or Billing role in the customer’s organization, they approve your app, and the browser comes back with a one-time code. Your back end exchanges the code for the connection’s ID and OAuth tokens. After that, Anthropic can bill the customer’s organization for requests that your back end makes for them.

Someone without either role can’t approve: see [What your customers see](manage-claude-oauth-apps-linked-billing-what-your-customers-see.md#approving-the-link). If you know OAuth, this is the authorization code flow with PKCE.

### Your OAuth app

Your OAuth app is your product’s registration with Anthropic. An Admin of your Claude organization creates it in the Claude Console, and it gives your product a client ID. On the approval page, customers see its name, its logo, and what it asks for.

### An identity provider for your back end

Your back end can authenticate its requests to `auth.claude.com` with a token from your identity provider, through [Workload Identity Federation](manage-claude-workload-identity-federation.md). Any OpenID Connect issuer works, and there are [guides for common identity providers](manage-claude-workload-identity-federation.md#identity-providers).

## Choose your path

Start with the task you have now. To build a Linked billing integration, [set up your app](manage-claude-oauth-apps-linked-billing-set-up-your-app.md), [link and bill a test customer](manage-claude-oauth-apps-linked-billing-link-and-bill-a-customer.md), and then [test and publish your app](manage-claude-oauth-apps-linked-billing-test-and-publish.md). Until your app is live, only its test users can link it, so first [add your test customer’s approver](manage-claude-oauth-apps-linked-billing-test-and-publish.md#add-test-users).

To support signing in with Claude, [set up your app for sign-in](https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude-setup), and then let people [sign up from your connector](https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-from-your-connector) or [sign in from your product](https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude-flow). To open the app to any Claude user, [publish it for review](https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude-setup#publish-the-app).

[Linked billing](platform-claude-com-manage-claude-oauth-apps-organization-billing-connections.md)

Decide whether Linked billing fits your product and your customers



[Set up your app for Linked billing](manage-claude-oauth-apps-linked-billing-set-up-your-app.md)

Register your app, then go on to link and bill a customer



[Manage linked customers](manage-claude-oauth-apps-linked-billing-manage-customers.md)

Support a linked customer, check whether they’re still linked, or link them again



[Linked billing errors](manage-claude-oauth-apps-linked-billing-errors.md)

Fix an error that linking or billing returns

[What your customers see](manage-claude-oauth-apps-linked-billing-what-your-customers-see.md)

For product and support teams: the approval page, spend caps, and emails that your customers see



[OAuth endpoints and parameters](manage-claude-oauth-apps-endpoints-and-parameters.md)

Look up an exact endpoint, parameter, scope, OAuth token field, or error

[Let people sign in with Claude](manage-claude-oauth-apps-sign-in-with-claude.md)

Decide whether sign-in with a Claude account fits your product



[Add Claude as a sign-in option for your connector](https://claude.com/docs/connectors/building/sign-in-with-claude)

For connector developers: the benefits, the requirements, and what your users see

[PreviousVerification Portal links](manage-claude-user-profiles-verification-portal.md)[NextEndpoints and parameters](manage-claude-oauth-apps-endpoints-and-parameters.md)
