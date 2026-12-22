---
title: "Let people sign up from your connector - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-from-your-connector"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:27:56Z"
tags: ["api", "oauth"]
---

2.  [Sign users in with Claude](manage-claude-oauth-apps-sign-in-with-claude.md)

# Let people sign up from your connector

Let new users sign up for your application while they add your connector in Claude.



Signing in with Claude is a Beta Service: prerelease software provided under your agreement with Anthropic, such as the [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms), and the [Service Specific Terms](https://www.anthropic.com/legal/service-specific-terms). Endpoints, parameters, and behavior can change during the beta. It might not be suitable for production use.

New users can [sign up with Claude](manage-claude-oauth-apps-sign-in-with-claude.md) while they add your connector. When someone adds it from the [Connectors Directory](https://claude.com/docs/connectors/directory) or a [chat suggestion](https://claude.com/docs/connectors/building/directory-vs-custom#suggested-connectors), a dialog box offers **Continue with Claude**.

For the benefits and what your users see, start with [Add Claude as a sign-in option for your connector](https://claude.com/docs/connectors/building/sign-in-with-claude). This page covers what you build.

## How sign-up from your connector works

The flow starts with the person’s choice in Claude’s dialog box:

- **Continue with Claude** adds the parameter `idp_hint=claude` to the request that Claude sends you. It asks you to sign the person in with Claude and skip your login form.
- **Use a different login** leaves the parameter out.

Signing in with Claude takes two separate requests, the second inside the first:

- **Claude’s request** goes to your authorization server and asks for access to the person’s account with you.
- **Your sign-in request** goes to `auth.claude.com` and asks who the person is. They approve it on Claude’s approval page.

Claude’s request is the same from [every place that displays the dialog box](https://claude.com/docs/connectors/building/sign-in-with-claude#where-claude-offers-the-sign-in-option), so one implementation covers them all.

## Before you begin

You need all of the following:

- A remote connector whose listing has **Authentication requirement** set to **Always required**.
- No form in Claude before the connector connects, such as a region picker or a field for a server URL.
- A [Verified listing](https://claude.com/docs/connectors/verification#list-your-own-connector) for that connector, not a Community listing. The listing must be published and have one server address.
- The Admin role in a [Claude Console organization](manage-claude-oauth-apps-sign-in-with-claude-setup.md#prerequisites).
- A homepage on a [domain that you can prove you control](manage-claude-oauth-apps-sign-in-with-claude-setup.md#check-the-app-first).
- Control of your authorization endpoint and login page, even if a vendor hosts them.
- For a [confidential client](manage-claude-oauth-apps-sign-in-with-claude-setup.md#choose-a-client-type), a way for your authorization server to [authenticate as your app](manage-claude-oauth-apps-endpoints-and-parameters.md#client-authentication), such as a client secret or client assertions from AWS, Google Cloud, or Kubernetes.
- A permission screen: the page where a person allows an OAuth client, such as Claude, to access their account with you.
- A test server: a copy of your connector and its authorization server that your listing doesn’t use.
- For testing and review, a Console Admin who [manages your listing](manage-claude-oauth-apps-sign-in-from-your-connector-test.md#before-you-begin) on claude.ai with the same Claude account.

## Step 1: Set up your OAuth app

Use one OAuth app in the Claude Console for both your product and your connector. Each app gives a person a different identifier (`sub`), so two apps can lead to two accounts. To get the app ready for your connector, follow these steps:

1.  1

    ### Open or create the app

    Use the first case that fits:

    - If your product already supports signing in with Claude, open that app, even if you have a separate app for Linked billing.
    - Otherwise, [create an app that is a confidential client](manage-claude-oauth-apps-sign-in-with-claude-setup.md).

2.  2

    ### Add the redirect URI

    
    On a live app, a new redirect URI can start a review, which can limit sign-in to test users. First, see [Change a live app](manage-claude-oauth-apps-sign-in-with-claude-setup.md#change-a-live-app).

    On the **Settings** tab, add a redirect URI that points to your authorization server unless a registered one already does. Click **Save changes**.

3.  3

    ### Set up client authentication

    For a confidential client, [set up client authentication](manage-claude-oauth-apps-sign-in-with-claude-setup.md#set-up-client-authentication) so that it accepts your authorization server too.

4.  4

    ### Set who can sign in

    Check the **Who can link** setting on the **Settings** tab:

    - **Limited to your organization:** Opening the app can stop members who aren’t test users from signing in until Anthropic approves it. To go ahead, [open the app to other people](manage-claude-oauth-apps-sign-in-with-claude-setup.md#open-an-organization-app).
    - **Test users only:** [Add your test users](manage-claude-oauth-apps-sign-in-with-claude-setup.md#manage-test-users).

### Create a test app

For your test server, create a separate app of the same client type and set it up the same way. Use the test server’s redirect URI, and give the server this app’s client ID. You don’t need to publish the test app.

## Step 2: Add a Claude button to your login page

Add a [Claude sign-in button](manage-claude-oauth-apps-buttons.md#sign-in-with-claude) next to your other options. People who signed up with Claude have no password with you, so they need this button when they come back. [Some people never see the dialog box](manage-claude-oauth-apps-sign-in-from-your-connector-test.md#when-claude-doesnt-send-the-parameter), so keep the page working for them. Also, [plan for people who lose access to Claude](manage-claude-oauth-apps-sign-in-with-claude-flow.md#lost-access).

### Optional: Add a Continue with Claude page

When Claude sends `idp_hint=claude`, you can redirect the person straight to Claude’s approval page. If you want them to see your site first, show a page with one button that uses any of the [allowed phrases](manage-claude-oauth-apps-buttons.md#sign-in-with-claude). Name your product on it because people might arrive from a plugin (a bundle of connectors and tools) that you didn’t publish.

## Step 3: Handle Claude’s request

If the person clicked **Continue with Claude**, Claude sends the browser to your authorization endpoint with `idp_hint=claude`. Here, `CLAUDE_CLIENT_ID` is the client ID that your server uses for Claude, not your OAuth app’s client ID:

```
https://auth.example.com/authorize?response_type=code&client_id=CLAUDE_CLIENT_ID&...&idp_hint=claude
```



To sign the person in and complete the connection, handle each of Claude’s requests in this order:

1.  1

    ### Save Claude’s request

    Validate Claude’s request like any other authorization request. Save it and the current time in the browser session under a new random value. Carry that value in your pages so that two open tabs don’t mix.

2.  2

    ### Choose what happens first

    Use the first case that fits:

    - If the person is logged in to your product, skip to your permission screen. You can instead treat them as logged out.
    - If the request has `idp_hint=claude`, send your sign-in request right away, or show your [optional page](#continue-page) first. Act on the parameter only once for each saved request so that the person can’t get stuck in a redirect loop.
    - Otherwise, show your login page. If the person clicks its Claude button, continue to the next step. If they log in another way, skip to your permission screen.

3.  3

    ### Send your sign-in request

    Build the request as [Send your user to Claude to sign in](manage-claude-oauth-apps-sign-in-with-claude-flow.md#start-the-sign-in) describes, with these changes:

    - Send the redirect URI that points to your authorization server.
    - Send the random value as your `state` in place of the one that the sample creates.
    - Store your `nonce` and code verifier under the random value.
    - Don’t reuse any value from Claude’s request.
    - Leave `offline_access` out of `scope` because a new sign-in with it can end your product’s [refresh token for the person](manage-claude-oauth-apps-sign-in-with-claude-scopes-tokens-and-claims.md#refresh-rules). To get one, request it when the person signs in from your product.

4.  4

    ### Sign the person in

    To identify the person when they return, follow these steps:

    1.  Find Claude’s request by your `state`, and [check the callback’s `iss`](manage-claude-oauth-apps-sign-in-with-claude-flow.md#handle-the-callback).
    2.  [Exchange the code](manage-claude-oauth-apps-sign-in-with-claude-flow.md#exchange-the-code-for-tokens) and [validate the ID token](manage-claude-oauth-apps-sign-in-with-claude-flow.md#validate-the-id-token).
    3.  [Look for their account](manage-claude-oauth-apps-sign-in-with-claude-flow.md#map-the-user-to-your-own-account-data-model) by `sub` and then by email address. A matching address can [need a login first](#handle-other-outcomes).
    4.  If they have none, [present your privacy policy and your own terms](manage-claude-oauth-apps-sign-in-with-claude-flow.md#sign-in-data) before you create one.

    If your server resets the session at login, carry Claude’s request over to the new session.

5.  5

    ### Show your sign-up steps

    For a new account, show your sign-up steps, if you have them, in the same browser session. Keep them short because Claude’s request lasts 30 minutes.

6.  6

    ### Always show your permission screen

    Anyone can add `idp_hint=claude` to a URL, so the parameter proves nothing about the person or the OAuth client that sent the request. This screen is where the person can see which client is asking for access, in case it isn’t Claude. Show these details:

    - The client’s name
    - The host of the client’s `redirect_uri`
    - The email address of the person’s account with you

7.  7

    ### Protect your permission screen

    Someone can trick a browser into logging in to the wrong account, such as with an emailed sign-in link. The email address on the screen lets the person notice. To make sure that the account they see is the one that connects, add these protections:

    - Make the allow button a `POST` form that your cross-site request forgery (CSRF) protection covers, with a token tied to the session.
    - Put the displayed account’s ID in the form. When the form arrives, continue only if that ID matches the account that’s logged in to this browser’s session. Otherwise, show your login page, or show the screen again for the logged-in account.
    - Don’t let other sites show the screen in a frame.

8.  8

    ### Complete Claude’s request

    If you saved Claude’s request less than 30 minutes ago, redirect to its `redirect_uri` with your authorization code and Claude’s `state`. Use status 302 or 303 for any redirect after the form because a 307 sends the form’s contents to the client.

Your pages might open in a small browser window or a phone’s browser, so check that they work at that size.

### Handle other outcomes

Unless a row says otherwise, a redirect in this table uses the `redirect_uri` and `state` from Claude’s request.

| Outcome | What to do |
|:---|:---|
| The email address matches an existing account, and the person must [log in to that account](manage-claude-oauth-apps-sign-in-with-claude-flow.md#map-the-user-to-your-own-account-data-model) first | Keep Claude’s request and ask for a new login. If they log in to that account, link it and continue at your permission screen. If they log in to another account, don’t link it. |
| You treated a logged-in person as logged out, and they sign in as someone else | You decide which account to use. Log the person in to it, and name it on your permission screen. Don’t store the `sub` on the account that the browser was already logged in to. |
| Your sign-in request returns [`access_denied`](manage-claude-oauth-apps-sign-in-with-claude-scopes-tokens-and-claims.md#errors) | Keep Claude’s request and show your login page with a way to cancel. If the person cancels, redirect with `error=access_denied`. |
| The person declines on your permission screen | Redirect with `error=access_denied`. |
| Your sign-in request fails for another reason | Keep Claude’s request and offer to try again. If it still fails, redirect with `error=server_error`. |
| The returned `state` matches neither a saved request nor a flow that your product started, or `iss` is missing or wrong | Redirect to an error page on your own site, not to Claude’s `redirect_uri`. |
| You saved Claude’s request more than 30 minutes before the redirect | Don’t redirect, because Claude refuses it. Ask the person to connect again from Claude. |

## Check the result on your test server

Deploy your changes to your test server. You need the following:

- A browser that isn’t logged in to your product
- A Claude account whose email address has no account on the test server and is on the test app’s **Test users** list

To check the flow, follow these steps:

1.  1

    ### Connect the test server

    As that Claude account, add your test server to Claude as a custom connector and connect it.

2.  2

    ### Add the parameter

    When the browser reaches your authorization endpoint, add `&idp_hint=claude` to the URL and load it again. If the endpoint redirects at once, copy its URL from the browser’s network panel. If you have a **Continue with Claude** page, click its button.

3.  3

    ### Sign in and approve

    Sign in with that Claude account. You should see Claude’s approval page. After you approve the request, you should see your sign-up steps, if you have them, and then your permission screen. Check that your privacy policy and terms appeared before the account was created.

4.  4

    ### Allow access

    You should return to Claude with the connector connected. Then, remove the custom connector.

If a step doesn’t give the result that it describes, see [Connector troubleshooting](manage-claude-oauth-apps-sign-in-from-your-connector-test.md#troubleshooting).

The dialog box stays off for your listing until you [test it and ask Anthropic to turn it on](manage-claude-oauth-apps-sign-in-from-your-connector-test.md).

## If people sign in from your product first

Signing in to your product doesn’t add your connector to Claude. To help your users add it, put a **Connect to Claude** button on the page that follows sign-in, and link it to your listing URL:

```
https://claude.ai/directory/connectors/SLUG
```



Replace `SLUG` with your listing’s slug. For more about this URL, see [Share an install link](https://claude.com/docs/connectors/building/directory-vs-custom#share-an-install-link).

## Next steps



[Test and turn on sign-up from your connector](manage-claude-oauth-apps-sign-in-from-your-connector-test.md)

Test with your listing and ask Anthropic for the dialog box

[PreviousSet up your sign-in app (EAP)](manage-claude-oauth-apps-sign-in-with-claude-setup.md)[NextConnector testing](manage-claude-oauth-apps-sign-in-from-your-connector-test.md)
