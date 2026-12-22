---
title: "How to sign users in - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude-flow"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:27:57Z"
tags: ["api"]
---

2.  [Sign users in with Claude](manage-claude-oauth-apps-sign-in-with-claude.md)

# How to sign users in

Add the code that signs users in to your application with Claude.



Signing in with Claude is a Beta Service: prerelease software provided under your agreement with Anthropic, such as the [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms), and the [Service Specific Terms](https://www.anthropic.com/legal/service-specific-terms). Endpoints, parameters, and behavior can change during the beta. It might not be suitable for production use.

To [sign users in with Claude](manage-claude-oauth-apps-sign-in-with-claude.md), your back end does these five steps each time a user clicks your button.

## Before you begin

First, [set up your sign-in app](manage-claude-oauth-apps-sign-in-with-claude-setup.md) to get your app’s client ID.

The examples authenticate with a client assertion: a short-lived JSON Web Token (JWT) that your identity provider issues. Its `aud` claim must be the **Expected audience** on your app’s **Client authentication** tab.

For where the JWT comes from on your platform, see [Identity providers](manage-claude-workload-identity-federation.md#identity-providers). Set the `CLIENT_ASSERTION_FILE` environment variable to the path of the file that holds it.

A public client has no client assertion (see [Choose a client type](manage-claude-oauth-apps-sign-in-with-claude-setup.md#choose-a-client-type)). It leaves out the function that reads the file and the `client_assertion_type` and `client_assertion` fields. An app with a [client secret](manage-claude-oauth-apps-sign-in-with-claude-setup.md#use-a-client-secret) sends `client_secret` in place of those fields.

No SDK covers `auth.claude.com`, so the examples call it over HTTP. The examples in each language start with this code. It holds your app’s client ID and redirect URI, a function that returns the client assertion, and any helpers:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
# Needs httpx and authlib
import os
import secrets
from pathlib import Path
from urllib.parse import urlencode

import httpx
from authlib.oauth2.rfc7636 import create_s256_code_challenge

AUTH = "https://auth.claude.com"
# Copy from platform.claude.com after you register your OAuth app.
CLIENT_ID = "clid_01ABcDeFgHiJkLmNoPqRsTuV"
REDIRECT_URI = "https://app.example.com/claude/callback"
JWT_BEARER = "urn:ietf:params:oauth:client-assertion-type:jwt-bearer"


# Client assertion for auth.claude.com: a JWT from your identity provider,
# read fresh on every call because the file rotates. Its aud must be the
# expected audience on the app's Client authentication tab.
def client_assertion() -> str:
    return Path(os.environ["CLIENT_ASSERTION_FILE"]).read_text().strip()
```

## Step 1: Send your user to Claude to sign in



If an app waits for the sign-in’s result, such as a desktop, mobile, or CLI app, [complete the sign-in on the device that runs it](#if-an-app-starts-the-sign-in). Otherwise, someone else can be signed in as your user.

When your user clicks your [Claude sign-in button](manage-claude-oauth-apps-buttons.md#sign-in-with-claude), redirect their browser to the authorization endpoint, `https://auth.claude.com/oauth/authorize`. There, they sign in to Claude and approve your app.

First, your back end creates three new random values for this sign-in and stores them with the user’s browser session:

- `state`, which you check in Step 2.
- `nonce`, which you check in Step 4.
- A Proof Key for Code Exchange (PKCE) code verifier. You send its `S256` hash (the code challenge) now and the verifier in Step 3. PKCE with `S256` is required.

The cookie that ties these values to the browser must arrive on the redirect from `auth.claude.com`, so it needs `SameSite=Lax`. It can be a cookie of its own, so your main session cookie can stay `Strict`.

The examples ask for the scopes `openid email`: the user’s identity and email address. The approval page lists **Confirm your identity** and **Share your email address**. To get the user’s name as well, add `profile`. For these scopes, the approval page [doesn’t ask for an organization](manage-claude-oauth-apps-sign-in-with-claude-scopes-tokens-and-claims.md#scopes).

Put your client ID, redirect URI, scopes, `state`, `nonce`, and code challenge in the authorization URL’s query string, with `response_type=code` and `code_challenge_method=S256`. The code verifier stays out of it:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
def authorization_request() -> dict:
    state = secrets.token_urlsafe(32)
    nonce = secrets.token_urlsafe(32)
    code_verifier = secrets.token_urlsafe(64)
    code_challenge = create_s256_code_challenge(code_verifier)

    query = urlencode(
        {
            "response_type": "code",
            "client_id": CLIENT_ID,
            "redirect_uri": REDIRECT_URI,
            "scope": "openid email",
            "state": state,
            "nonce": nonce,
            "code_challenge": code_challenge,
            "code_challenge_method": "S256",
        }
    )

    return {
        "state": state,
        "nonce": nonce,
        "code_verifier": code_verifier,
        "authorize_url": f"{AUTH}/oauth/authorize?{query}",
    }


request = authorization_request()  # on each click, store it in the user's session
redirect_to = request["authorize_url"]  # answer the click with a 302 to this URL
```

Three more cases change this step:

- **You want the URL’s values out of the browser:** [Send a pushed authorization request](#pushed-authorization-request). It adds a request from your back end.
- **You need a new ID token later:** [Ask for a refresh token](#refresh-token).
- **The user is already logged in to your product and is adding Claude as a login:** [Start from a form](#add-claude-to-an-account), not a link.

## Step 2: Check the callback

After your user approves, `auth.claude.com` redirects their browser to your redirect URI with a one-time code:

```
https://app.example.com/claude/callback?code=AUTH_CODE&iss=https%3A%2F%2Fidentity.anthropic.com%2Fusers&state=RANDOM_STATE
```



If your user declines, the redirect carries an error instead of a code:

```
https://app.example.com/claude/callback?error=access_denied&error_description=the+user+declined+the+request&iss=https%3A%2F%2Fidentity.anthropic.com%2Fusers&state=RANDOM_STATE
```



Check every callback. If `state` or `iss` is missing or doesn’t match, stop. Redirect to an error page so that the code isn’t left in the address bar. To confirm that the callback answers your request, make these checks in order:

1.  **Check `state`.** It must match the value you stored in Step 1. Read that value from this browser’s own session. If you look it up by the callback’s `state`, a forwarded link can sign your user in as someone else.
2.  **Check `iss`.** It names the sign-in’s issuer. After URL decoding, it must be exactly `https://identity.anthropic.com/users`, even though the redirect comes from `auth.claude.com`.
3.  **Check for `error`.** If it’s present, stop and tell your user that the sign-in didn’t complete. Don’t assume that they declined, because you also get `access_denied` when they [can’t approve the request](manage-claude-oauth-apps-sign-in-with-claude-scopes-tokens-and-claims.md#errors).

If the checks pass and there is a `code`, do Step 3 right away: the code is single-use and expires after 5 minutes.

## Step 3: Exchange the code for an ID token

Send the code, the code verifier, and your client assertion to the token endpoint, `https://auth.claude.com/v1/oauth/token`. The ID token never passes through the browser.

An authentication library might skip security checks if you replace its token request with this one. First, see [If you use an authentication library](#authentication-library).

This example uses the callback’s query parameters and the values you stored in Step 1:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
def handle_callback(stored: dict, params: dict) -> str:
    if not secrets.compare_digest(
        params.get("state", "").encode(), stored["state"].encode()
    ):
        raise ValueError("state does not match")  # redirect to your error page
    if params.get("iss") != "https://identity.anthropic.com/users":
        raise ValueError("iss does not match")  # redirect to your error page
    if "error" in params:  # for example access_denied
        raise PermissionError(params["error"])
    code = params["code"]  # single-use, expires after 5 minutes
    response = httpx.post(
        f"{AUTH}/v1/oauth/token",
        json={
            "grant_type": "authorization_code",
            "code": code,
            "code_verifier": stored["code_verifier"],
            "redirect_uri": REDIRECT_URI,
            "client_id": CLIENT_ID,
            "client_assertion_type": JWT_BEARER,
            "client_assertion": client_assertion(),
        },
    )
    response.raise_for_status()
    # Validate the ID token before you use its claims
    return response.json()["id_token"]
```

The response holds the ID token. Sign-in doesn’t need `access_token`:

```python
{
  "access_token": "EXAMPLE_ACCESS_TOKEN",
  "token_type": "Bearer",
  "expires_in": 3600,
  "id_token": "EXAMPLE_ID_TOKEN",
  "scope": "openid email"
}
```



## Step 4: Validate the ID token

The ID token is a JWT: a set of facts about your user, called claims, that Anthropic signs. The examples don’t cover this step. Use a JWT library to verify the signature, and give it two things:

- **The keys:** Anthropic’s public keys are at the `jwks_uri` in the [discovery document](manage-claude-oauth-apps-sign-in-with-claude-scopes-tokens-and-claims.md#discovery-document-values).
- **The signing algorithm:** Allow only the one that your app uses, not every algorithm in the discovery document. That’s ES256 unless you switched your app to RS256.

Then, reject the ID token unless all of the following are true:

- `iss` is `https://identity.anthropic.com/users`.
- `aud` is your client ID.
- `exp` is in the future.
- `nonce` matches the value you stored in Step 1.

Most JWT libraries check the signature and `exp`. Many check `iss` and `aud` only when you pass the expected values, so pass them. Compare `nonce` yourself. For every claim, see [ID token claims](manage-claude-oauth-apps-sign-in-with-claude-scopes-tokens-and-claims.md#id-token-claims).

If your library rejects the algorithm or you don’t use a library, see [Verify ID token signatures](manage-claude-oauth-apps-sign-in-with-claude-id-token-signatures.md).

## Step 5: Create or link your user’s account

Look up your user’s account by the ID token’s `sub` claim, not the email address. `sub` stays the same each time a person signs in to one OAuth app. Each app receives a different `sub` for the same person, including your own test and production apps.

If an account has that `sub`, start your own session for your user.

If the `sub` is new, check whether an account already has the [same email address](#compare-email-addresses) so that your user doesn’t get a second account. This check needs the `email` scope. Then, check the ID token’s [`email_verified` claim](manage-claude-oauth-apps-sign-in-with-claude-scopes-tokens-and-claims.md#email-verified), which is either `true` or absent:

- **No account has the address:** [Present your privacy policy and your own terms](#sign-in-data). Then, create an account.
- **An account has the address, and `email_verified` is `true`:** Use that account. Your user doesn’t need to log in to it.
- **An account has the address, and `email_verified` is absent:** Require your user to log in to that account once to prove that it’s theirs, even if the browser is already logged in to it. If they log in to another account, don’t link it.



Don’t store the `sub` on an account only because the browser is logged in to it. First, see [If a logged-in user adds Claude to their account](#add-claude-to-an-account).

Store the `sub` on the new or existing account. Then, start your own session for your user.

### Compare email addresses

Look up accounts by the ID token’s `email` claim, ignoring case. Your database might also match addresses that aren’t the same, which could let your user into another person’s account. Compare each returned address with the claim in your code:

1.  Lowercase only the letters A to Z in both addresses. Don’t use a built-in case function, which might also change other letters.
2.  Check that the whole addresses are identical. Don’t remove dots or anything after a `+`.

If the addresses differ, that account doesn’t have your user’s address. Leave it unchanged.

Don’t upsert on the address or let an authentication library link accounts by email address unless it follows every rule in this step.

## Plan for lost access to Claude

Give every account another way to log in. Some people in Claude Enterprise organizations [can’t sign in with Claude](manage-claude-oauth-apps-sign-in-with-claude-scopes-tokens-and-claims.md#errors), even if they signed up that way earlier.

Anthropic doesn’t notify your app when your user deletes their Claude account. After that, they can no longer sign in with Claude. You decide what to do with their account in your product.

## Follow the terms for Sign-In Data

Under Section 2 of the [Linked Identity Terms](https://www.anthropic.com/legal/linked-identity-terms), you must maintain a privacy policy that covers Sign-In Data, such as name and email address. Present that policy and your own terms to your user before creating an account for them. You must delete Sign-In Data within 30 days after their account with you closes or at their request, unless law requires you to keep it.

## Special cases

### If an app waits for the sign-in’s result

Don’t receive the callback on your back end and send the result to the waiting app, such as by polling. A matching `state` doesn’t show who approved. Anyone can start a sign-in, send its link to someone else, and be signed in as them once they approve.

Instead, complete the sign-in on the device that started it:

1.  Do Step 1 in the app. Create and store `state`, `nonce`, and the code verifier there, and open the authorization URL in a browser. For a confidential client, put the values in the URL because the app doesn’t hold the client assertion that a [pushed authorization request](#pushed-authorization-request) needs.
2.  Receive the callback in the app, and check `state` and `iss` there.
3.  Do Steps 3 to 5 where your client type allows.

The kind of app determines the redirect URI:

- **Desktop or CLI app:** It can use a [local redirect URI](manage-claude-oauth-apps-sign-in-with-claude-scopes-tokens-and-claims.md#local-redirect-uris).
- **Mobile app:** It can use its own HTTPS redirect URI that opens the app. If that URI opens in a browser instead, have the server at that URI discard the code and redirect to an error page.

The client type determines where Steps 3 to 5 run:

- **Public client:** Do them in the app.
- **Confidential client:** Send the code, code verifier, `nonce`, and redirect URI to your back end for those steps. Return your session in the response body, not as a cookie.

If the app opens your own login page instead, that page must act as the app’s OAuth server, as [RFC 8252](https://www.rfc-editor.org/rfc/rfc8252) describes:

1.  The app sends its own `state` and code challenge.
2.  Your page passes the app only a single-use code, and only by redirecting to a registered URI that the app receives on the device. Match that URI exactly, except for a local URI’s port. If an HTTPS URI opens in a browser instead, have its server discard the code and redirect to an error page.
3.  The app checks `state` on return and redeems the code with its verifier.

These rules apply to both routes:

- Never let anyone paste the callback’s URL, or a code from the callback, into the app.
- If the callback can’t reach the device that started the sign-in, as with a chatbot, don’t start sign-ins there.
- Don’t start sign-ins on a page that identifies a chatbot’s or app’s user from something a person can forward. Examples are a token in the page’s URL and a code from the chatbot or app.
- For a CLI over SSH, have the user forward the local redirect URI’s port.

### If a logged-in user adds Claude to their account

Someone can trick your user’s browser into logging in to the wrong account, such as with an emailed sign-in link. If you then link Claude to that account, your user’s later sign-ins go there. To let a logged-in user add Claude as a way to log in, change the steps as follows:

1.  Start Step 1 from a `POST` form, not a plain link. Cover the form with your cross-site request forgery (CSRF) protection. Use a token tied to the session.
2.  Show the account’s verified email address on the form so that the user sees which account it is. Don’t let other sites show the form in a frame.
3.  Put the account’s ID in the form. When the form arrives, continue only if that ID matches the account that’s logged in to this browser’s session. Store the session’s account ID on your server with `state`, `nonce`, and the code verifier.
4.  Redirect from the form with status 302 or 303 because a 307 sends the form’s contents on. If your Content Security Policy has a `form-action` directive, add `https://auth.claude.com` to it.
5.  Before Step 3, check that the stored account is still the one logged in to this browser’s session. If it isn’t, or if no one is logged in, redirect to an error page and don’t exchange the code.
6.  In Step 5, skip the email lookup and store the `sub` on that account. If another account already has that `sub`, show an error instead.
7.  After you link the account or show an error, delete the values that you stored in item 3 so that nobody can reuse them.

### If you use an authentication library

If you replace the library’s token request with your own, the library might skip the checks in Steps 2 and 4, including the signature. NextAuth.js v4 does. In that case, make the checks yourself. Before you let a library link accounts, see [Compare email addresses](#compare-email-addresses).

### If you want to keep the values out of the browser

With a pushed authorization request (PAR), your back end sends the values to `auth.claude.com` with its client assertion and receives a short-lived `request_uri`. The browser then carries only your client ID and the `request_uri`. A [public client](manage-claude-oauth-apps-sign-in-with-claude-scopes-tokens-and-claims.md#public-clients) leaves out the client assertion.

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
def push_authorization_request() -> dict:
    state = secrets.token_urlsafe(32)
    nonce = secrets.token_urlsafe(32)
    code_verifier = secrets.token_urlsafe(64)
    code_challenge = create_s256_code_challenge(code_verifier)

    response = httpx.post(
        f"{AUTH}/v1/oauth/par",
        json={
            "response_type": "code",
            "client_id": CLIENT_ID,
            "redirect_uri": REDIRECT_URI,
            "scope": "openid email",
            "state": state,
            "nonce": nonce,
            "code_challenge": code_challenge,
            "code_challenge_method": "S256",
            "client_assertion_type": JWT_BEARER,
            "client_assertion": client_assertion(),
        },
    )
    response.raise_for_status()  # on an error, do not redirect the browser

    return {
        "state": state,
        "nonce": nonce,
        "code_verifier": code_verifier,
        "request_uri": response.json()["request_uri"],  # valid for 600 seconds
    }


par = push_authorization_request()  # on each click, store it in the user's session
```

`auth.claude.com` responds with HTTP 201:

```python
{
  "request_uri": "urn:ietf:params:oauth:request_uri:EXAMPLE",
  "expires_in": 600
}
```



Redirect the browser with the client ID and the `request_uri`:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
def authorize_url(par: dict) -> str:
    query = urlencode({"client_id": CLIENT_ID, "request_uri": par["request_uri"]})
    return f"{AUTH}/oauth/authorize?{query}"


redirect_to = authorize_url(par)  # answer the click with a 302 to this URL
```

Steps 2 to 4 use the `state`, `nonce`, and code verifier that you stored.

### If you need a refresh token

A refresh gives your app a new ID token without sending the user back to Claude. To get a refresh token, follow these steps:

1.  On the app’s **Permissions** tab, turn on **Offline access**.
2.  In Step 1, add `offline_access` to `scope`. The approval page then asks the user to let your app keep this access without signing in again.
3.  In Step 3, keep the `refresh_token` that the response adds. In Step 5, store it with the user’s `sub` in place of any earlier one.

To use it, see [Refresh rules](manage-claude-oauth-apps-sign-in-with-claude-scopes-tokens-and-claims.md#refresh-rules) and [ID tokens from a refresh](manage-claude-oauth-apps-sign-in-with-claude-scopes-tokens-and-claims.md#id-tokens-from-a-refresh). The token belongs to a [sign-in connection](manage-claude-oauth-apps-sign-in-with-claude-connections.md), which you or the user can end.

## Next steps

[Set up and publish your sign-in app](manage-claude-oauth-apps-sign-in-with-claude-setup.md#manage-test-users)

Add test users, and then publish the app so that any Claude user can sign in



[Let people sign up from your connector](manage-claude-oauth-apps-sign-in-from-your-connector.md)

Run these steps on your connector’s authorization server

[PreviousConnector testing](manage-claude-oauth-apps-sign-in-from-your-connector-test.md)[NextID token signatures](manage-claude-oauth-apps-sign-in-with-claude-id-token-signatures.md)
