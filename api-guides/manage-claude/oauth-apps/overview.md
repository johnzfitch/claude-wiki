---
title: "Claude Platform OAuth"
source_url: https://platform.claude.com/docs/en/manage-claude/oauth-apps/overview
description: "Let your users sign in or pay for usage with their Claude account."
updated: 2026-12-18
---

# Claude Platform OAuth

> [!WARNING]
> Claude Platform OAuth is a Beta Service: prerelease software provided under your agreement with Anthropic, such as the [Commercial Terms of Service](../../../company/legal/commercial-terms.md), and the [Service Specific Terms](../../../company/legal/service-specific-terms.md). Endpoints, parameters, and behavior can change during the beta. It might not be suitable for production use.

If your users already use Claude, you might want them to sign up without a new password or to pay for usage through their own organization. With Claude Platform OAuth, people use their Claude account to approve what your product asks for. It powers features such as these:

* [Signing in with Claude](sign-in-with-claude.md) lets your users sign up for and log in to your product with their Claude account.
* [Linked billing](linked-billing.md) lets your customers pay for the Claude usage in your product through their own Claude organization.

To call Claude for your own product with your organization’s credentials, you don’t need an OAuth app: see [Authentication](../authentication.md).

The rest of this page, up to [Choose your path](#choose-your-path), uses Linked billing to explain OAuth apps. For the sign-in flow, see [How signing in with Claude works](sign-in-with-claude.md#how-signing-in-with-claude-works).

To offer Linked billing, you need an OAuth app and an [identity provider](#an-identity-provider-for-your-back-end) that issues tokens to your back end. Your customers need a Claude organization that pays Anthropic directly: see [Eligible customers](linked-billing.md#eligible-customers).

## How it works

A customer approves your app once. That creates a connection, which ties their Claude organization to your app until they or you end it.

A user at your customer’s company clicks the [Link your Claude organization button](buttons.md#linked-billing-button) in your product. Your back end sends them to Claude’s approval page on `auth.claude.com`. If they have the Admin or Billing role in the customer’s organization, they approve your app, and the browser comes back with a one-time code. Your back end exchanges the code for the connection’s ID and OAuth tokens. After that, Anthropic can bill the customer’s organization for requests that your back end makes for them.

*[Image: Sequence diagram: the person approves your app at auth.claude.com, then your back end exchanges the one-time code]*

Three participants side by side: the customer's browser, your back end, and auth.claude.com, with time running down. The person clicks the link button, and the browser sends the click to your back end. Your back end redirects the browser to Claude's approval page. In the browser, the person signs in to auth.claude.com and approves your app. Then, auth.claude.com redirects the browser back with a one-time code, and the browser delivers the code to your back end. Your back end sends the code to auth.claude.com in the code exchange and gets back the connection ID and OAuth tokens.

Someone without either role can’t approve: see [What your customers see](linked-billing/what-your-customers-see.md#approving-your-app). If you know OAuth, this is the authorization code flow with PKCE.

### Your OAuth app

Your OAuth app is your product’s registration with Anthropic. An Admin of your Claude organization creates it in the Claude Console, and it gives your product a client ID. On the approval page, customers see its name, its logo, and what it asks for.

### An identity provider for your back end

Your back end can authenticate its requests to `auth.claude.com` with a token from your identity provider, through [Workload Identity Federation](../workload-identity-federation.md). Any OpenID Connect issuer works, and there are [guides for common identity providers](../workload-identity-federation.md#identity-providers).

## Choose your path

Start with the task you have now. To build a Linked billing integration, [set up your app](linked-billing/set-up-your-app.md), [link and bill a test customer](linked-billing/link-and-bill-a-customer.md), and then [test and publish your app](linked-billing/test-and-publish.md). Until your app is live, only its test users can link it, so first [add your test customer’s approver](linked-billing/test-and-publish.md#add-test-users).

To support signing in with Claude, [set up your app for sign-in](sign-in-with-claude-setup.md), and then let people [sign up from your connector](sign-in-from-your-connector.md) or [sign in from your product](sign-in-with-claude-flow.md). To open the app to any Claude user, [publish it for review](sign-in-with-claude-setup.md#step-6-publish-the-app-for-review).

- [Linked billing](linked-billing.md): Decide whether Linked billing fits your product and your customers
- [Set up your app for Linked billing](linked-billing/set-up-your-app.md): Register your app, then go on to link and bill a customer
- [Manage linked customers](linked-billing/manage-customers.md): Support a linked customer, check whether they’re still linked, or link them again
- [Linked billing errors](linked-billing/errors.md): Fix an error that linking or billing returns
- [What your customers see](linked-billing/what-your-customers-see.md): For product and support teams: the approval page, spend caps, and emails that your customers see
- [OAuth endpoints and parameters](endpoints-and-parameters.md): Look up an exact endpoint, parameter, scope, OAuth token field, or error
- [Let people sign in with Claude](sign-in-with-claude.md): Decide whether sign-in with a Claude account fits your product
- [Add Claude as a sign-in option for your connector](../../../claude-apps/connectors/building/sign-in-with-claude.md): For connector developers: the benefits, the requirements, and what your users see
