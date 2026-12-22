---
title: "Sign-in connections - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude-connections"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:28:13Z"
tags: ["api"]
---

2.  [Sign users in with Claude](manage-claude-oauth-apps-sign-in-with-claude.md)

# Sign-in connections

Find a user’s link to your app, unlink them, and handle a link that ends.



Signing in with Claude is a Beta Service: prerelease software provided under your agreement with Anthropic, such as the [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms), and the [Service Specific Terms](https://www.anthropic.com/legal/service-specific-terms). Endpoints, parameters, and behavior can change during the beta. It might not be suitable for production use.

A sign-in connection is the record of a lasting link between your app and a user’s Claude account. After the user [signs in with Claude](manage-claude-oauth-apps-sign-in-with-claude.md), it lets your app get new ID tokens without another sign-in. You or the user can end it by unlinking the app.

## When sign-in connections affect you

Sign-in connections matter when you:

- Store refresh tokens for your users
- Help a user who asks whether your app is linked to their account
- Need to end your app’s access for one user, such as after a token leaks
- Get an error from a refresh that worked before

Follow [How to sign users in](manage-claude-oauth-apps-sign-in-with-claude-flow.md) when you need a user’s details only at sign-in. Follow [Manage linked customers](manage-claude-oauth-apps-linked-billing-manage-customers.md) when an organization linked your app for billing.

## How sign-in connections work

Say a user signs in and approves [offline access](manage-claude-oauth-apps-sign-in-with-claude-flow.md#refresh-token), which lets your app keep its access. Anthropic makes a connection, and the tokens from that sign-in and every refresh belong to it. A sign-in without offline access makes no connection.

This page covers sign-ins that ask only for [sign-in scopes](manage-claude-oauth-apps-sign-in-with-claude-scopes-tokens-and-claims.md#scopes). The connection belongs to the user, not to an organization, and each user has at most one sign-in connection with your app. A later sign-in works like this:

- **With offline access:** The connection keeps its ID and takes the new scopes. The sign-in [ends the earlier tokens](manage-claude-oauth-apps-sign-in-with-claude-scopes-tokens-and-claims.md#refresh-rules), so store only the user’s newest refresh token.
- **Without offline access:** The connection and its tokens don’t change.

## View sign-in connections

With the Admin role, open your app from the [OAuth apps](https://platform.claude.com/customers/oauth-apps) page in the Claude Console. Two tabs show connections:

- **Overview:** The **Linked customers** section lists active connections of every type. A sign-in connection has the type `individual`, and its row doesn’t name the user.
- **User events:** Each sign-in from the last 28 days shows its **Connection ID** if it has one. With the `openid` scope, **Identity** shows the `sub` from the user’s [ID token claims](manage-claude-oauth-apps-sign-in-with-claude-scopes-tokens-and-claims.md#id-token-claims).

## Unlink a user



You can’t undo an unlink. To link again, the user has to sign in and approve offline access, which makes a new connection.

Whoever unlinks, this is what happens to the user’s tokens:

| Token             | After the connection ends                            |
|:------------------|:-----------------------------------------------------|
| The refresh token | Stops working at once                                |
| The access token  | Stops working within a few minutes                   |
| The ID token      | Stays valid until it expires, 10 minutes after issue |

Unlinking doesn’t block the user or change their `sub`. To stop them from signing in again, block that `sub` in your app.

### From your app

Send the user’s newest refresh token as `token` to the revocation endpoint. Include your client ID and client authentication. To supply the client assertion or use another kind of client, see [Before you begin](manage-claude-oauth-apps-sign-in-with-claude-flow.md#code-snippet-initialization) in How to sign users in.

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
# Needs httpx
import os
from pathlib import Path

import httpx

assertion_file = Path(os.environ["CLIENT_ASSERTION_FILE"])

response = httpx.post(
    "https://auth.claude.com/v1/oauth/revoke",
    json={
        "token": os.environ["USER_REFRESH_TOKEN"],
        "client_id": "clid_01ABcDeFgHiJkLmNoPqRsTuV",
        "client_assertion_type": "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
        "client_assertion": assertion_file.read_text().strip(),
    },
    timeout=10,
)
if not response.is_success:
    # Report the error code only, to keep the response body out of logs
    try:
        error = response.json().get("error")
    except ValueError:
        error = None
    code = error if isinstance(error, str) else ""
    raise RuntimeError(f"Revoke failed: {response.status_code} {code}")

print(response.json()["revoked_connection_ids"])
```

The response lists the connection that ended:

```python
{
  "revoked_connection_ids": ["ocon_01HV9Z"]
}
```



An empty list means that the request unlinked nothing. The connection might have already ended, or the token might not meet the [sign-in revocation rules](manage-claude-oauth-apps-sign-in-with-claude-scopes-tokens-and-claims.md#revocation). If the link might still be active, [unlink in the Console](#unlink-in-the-console) or have the user [unlink on claude.ai](#unlink-on-claude-ai).

### In the Console

To unlink a user by connection ID, follow these steps:

1.  On the **User events** tab, find the user’s `sub` and copy their most recent **Connection ID**.
2.  On the **Overview** tab, find the row with that ID.
3.  Select **Unlink** from the row’s menu and confirm.

If you can’t find the ID, ask the user to unlink on claude.ai.

### On claude.ai

Users unlink your app in **Settings \> Account** under **External apps you signed in to with Claude**.

## Handle an ended sign-in connection

When a refresh gets `invalid_grant`, treat the user as signed out and send them to sign in again with offline access. If your app keeps tokens on each device, let the user start that sign-in, because it ends their tokens on other devices. Anthropic doesn’t notify your app when a connection ends.

The user might have unlinked your app or clicked **Log out of all devices** on claude.ai. An expired or replaced refresh token gets the same error. For other refresh errors, see [Sign-in errors](manage-claude-oauth-apps-sign-in-with-claude-scopes-tokens-and-claims.md#errors).

## Reference



[Sign-in scopes, tokens, and claims](manage-claude-oauth-apps-sign-in-with-claude-scopes-tokens-and-claims.md)

Refresh rules, revocation, and sign-in errors



[OAuth endpoints and parameters](manage-claude-oauth-apps-endpoints-and-parameters.md)

Token lifetimes, client authentication, and revocation errors

[PreviousID token signatures](manage-claude-oauth-apps-sign-in-with-claude-id-token-signatures.md)[NextScopes, tokens, and claims](manage-claude-oauth-apps-sign-in-with-claude-scopes-tokens-and-claims.md)
