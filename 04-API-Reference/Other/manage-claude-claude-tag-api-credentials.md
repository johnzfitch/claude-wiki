---
title: "Manage a Claude Tag Bundle's credentials - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/claude-tag-api/credentials"
category: "04-API-Reference/Other"
fetched_at: "2026-12-23T06:26:14Z"
tags: ["api"]
---

**Beta**The Claude Tag API is available to Claude Enterprise organizations only.

1.  [Admin](manage-claude-administering-claude.md)
2.  [Claude Tag API](manage-claude-claude-tag-api.md)

# Manage a Claude Tag Bundle’s credentials

Add, read, update, and delete the credentials that Claude uses to call outside services through a Bundle.

A [Claude Tag Bundle](manage-claude-claude-tag-api-bundles.md) can hold credentials for outside services, such as your billing API, so that Claude can work with those services from Slack. With the Claude Tag API, your own systems add those credentials and rotate their secrets.

## When to use Bundle credentials

Use Bundle credentials when you:

- Want Claude to call a service that takes an API key, a password, or a private key
- Rotate secrets from a pipeline or a secrets manager
- Must audit which credentials a Bundle holds
- Need Claude to stop using a credential

If the service uses another method, such as an OAuth sign-in or client secret, [add a connector to the Bundle in claude.ai](https://claude.com/docs/claude-tag/admins/add-connections#create-a-bundle). If it needs no credential, [allow its host](manage-claude-claude-tag-api-domains.md#allow) instead. For GitHub, [add repositories to the Bundle](manage-claude-claude-tag-bundle-repositories.md).

## How Bundle credentials work

Suppose a Bundle that’s attached to your support channel has a credential for `billing.example.com`. Claude runs a command such as `curl` to call that host over HTTPS. Claude Tag allows the request and adds either the secret or an access token that it gets with the secret.

Claude Tag doesn’t give Claude the secret, and no response from this API holds it. Claude does read the service’s responses, so it sees the secret if the service repeats it.

## Before you begin

In addition to the [Claude Tag API prerequisites](manage-claude-claude-tag-api.md#prerequisites), you need the following:

- **Scopes:** The Enterprise Admin API key in `ANTHROPIC_API_KEY` needs `read:claude_tag` to read and `write:claude_tag` to make changes.
- **A Bundle ID:** [Find a Bundle](manage-claude-claude-tag-api-bundles.md#list-bundles) to get its `capp_` ID.
- **An attachment:** [Attach the Bundle](manage-claude-claude-tag-api-bundles.md#attach) to each Slack channel or workspace where Claude should use its credentials.

## Add a credential

Choose the credential’s type by the secret that you have:

| What you have | Type |
|----|----|
| An API key or token to send in an HTTP header | [`bearer`](manage-claude-claude-tag-api-credential-rules.md#bearer) |
| A username and password | [`basic`](manage-claude-claude-tag-api-credential-rules.md#basic) |
| The key file of a Google Cloud service account | [`gcp_service_account_key`](manage-claude-claude-tag-api-credential-rules.md#service-account-key) |
| A private key for the OAuth 2.0 JSON Web Token (JWT) bearer flow | [`oauth2_jwt_bearer`](manage-claude-claude-tag-api-credential-rules.md#jwt-bearer) |

Send a name, the service’s hosts, and an `auth` object with the secret. Claude can use the credential with every HTTP method. It covers every path unless you send [path prefixes](manage-claude-claude-tag-api-credential-rules.md#hosts-and-paths).



Anyone who can work with Claude where the Bundle is attached can have Claude use the credential. Give the secret only the access that Claude needs.

This request adds a `bearer` credential with the secret from the `BILLING_API_KEY` environment variable. Write the header’s whole value, including any scheme such as `Bearer`:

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
import os
# ...

client = anthropic.Anthropic()

secret = os.environ["BILLING_API_KEY"]

credential = client.beta.organization.claude_tag.bundles.credentials.create(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    display_name="Billing API",
    allowed_hosts=["billing.example.com"],
    auth={
        "type": "bearer",
        "headers": [{"name": "Authorization", "value": f"Bearer {secret}"}],
    },
)

print(credential.id)
```

The response is the credential without the secret. Later requests need its ID:

Response



```python
{
  "type": "bundle_credential",
  "id": "apc_01SvpyRQK3nN6eH9uhRA7n1q",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "display_name": "Billing API",
  "allowed_hosts": ["billing.example.com"],
  "path_prefixes": [],
  "auth": {
    "type": "bearer",
    "headers": [{ "name": "Authorization" }]
  },
  "read_only": false,
  "last_used_at": null,
  "created_at": "2026-12-10T09:30:12Z",
  "updated_at": "2026-12-10T09:30:12Z"
}
```

The API doesn’t try the secret against the service. To test it, wait about a minute and then ask Claude to use the service in a channel where the Bundle is attached.

If the API returns an error, see [Claude Tag API troubleshooting](manage-claude-claude-tag-api-troubleshooting.md#credential-errors).

## Read a Bundle’s credentials

List a Bundle’s credentials to audit them or to find an ID:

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
client = anthropic.Anthropic()

credentials = client.beta.organization.claude_tag.bundles.credentials.list(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
)

# Automatically fetches more pages as needed.
for credential in credentials:
    print(credential.id, credential.display_name)
```

The response is a [paginated list](manage-claude-claude-tag-api-rules-and-limits.md#pagination), newest first. It includes credentials that people added outside this API, such as in claude.ai.

The API can’t update or delete [read-only credentials](manage-claude-claude-tag-api-credential-rules.md#read-only), such as ones of a type that it can’t add. Their `read_only` is `true`.

To read one credential, send its ID:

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
client = anthropic.Anthropic()

credential = client.beta.organization.claude_tag.bundles.credentials.retrieve(
    "apc_01SvpyRQK3nN6eH9uhRA7n1q",
    bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
)

print(credential.display_name)
```

## Update a credential

Update a credential to rotate its secret or to change its name, hosts, or paths. Fields that you leave out keep their values, and each list that you send replaces the stored list. Some [credential updates](manage-claude-claude-tag-api-credential-rules.md#updates), such as adding a host, must also send the secret.



Before you rotate, read the credential and check its hosts and settings, including any [token endpoint](manage-claude-claude-tag-api-credential-rules.md#jwt-bearer). They apply to the new secret, and someone else might have changed them.

This request rotates a `bearer` secret. Send every header that the credential needs:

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
import os
# ...

client = anthropic.Anthropic()

secret = os.environ["NEW_BILLING_API_KEY"]

credential = client.beta.organization.claude_tag.bundles.credentials.update(
    "apc_01SvpyRQK3nN6eH9uhRA7n1q",
    bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
    auth={
        "type": "bearer",
        "headers": [{"name": "Authorization", "value": f"Bearer {secret}"}],
    },
)

print(credential.id)
```

An API update keeps the credential’s ID. Claude Tag starts using the new secret within about a minute, including in work that’s in progress. Wait a few minutes before you revoke the old secret at the service.

## Delete a credential

Deleting a credential ends the access that it gave Claude within about a minute. The secret still works at the service, so if it leaked, revoke it there too.



You can’t undo deleting a credential. To add it again, you need your own copy of the secret.

Delete a read-only credential in claude.ai. For any other, send its ID:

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
client = anthropic.Anthropic()

deleted = client.beta.organization.claude_tag.bundles.credentials.delete(
    "apc_01SvpyRQK3nN6eH9uhRA7n1q",
    bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
)

print(deleted.bundle_credential_id)
```

The response holds the deleted credential’s ID in `bundle_credential_id`.

## Considerations

Plan for the following:

- **The API can change credentials that people added:** Any key with the `write:claude_tag` scope can update or delete them unless they’re read-only, so limit who holds one.
- **A credential’s ID can change:** When a person replaces a secret in claude.ai, the credential gets a new ID, and the old one returns `404`. List the credentials to find the new one.
- **Some organizations can’t add or update credentials:** [Organizations with restricted changes](manage-claude-claude-tag-api-bundle-rules-and-limits.md#restricted-organizations) include ones that store data outside the US.
- **Some Bundles change only in claude.ai:** [Bundles that the API can’t change](manage-claude-claude-tag-api-bundle-rules-and-limits.md#claude-ai-only) include the one that an [on-call setup](https://claude.com/docs/claude-tag/admins/setup-oncall) attaches.

## Reference



[Claude Tag credential fields and rules](manage-claude-claude-tag-api-credential-rules.md)

Look up endpoints, fields, credential types, and limits



[Claude Tag Activity Feed events](manage-claude-claude-tag-api-activity-feed-events.md)

Look up the events that a credential change records

[PreviousPlugins](manage-claude-claude-tag-bundle-plugins.md)[NextDomains](manage-claude-claude-tag-api-domains.md)
