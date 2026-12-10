---
title: "Replace IP Allowlist - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/ip_allowlist/update"
category: "04-API-Reference/Admin"
fetched_at: "2026-12-10T06:25:20Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)
4.  [IP Allowlist](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist)

# Replace IP Allowlist

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

POST/v1/organizations/ip_allowlist

Requires `anthropic-beta: ``admin-ip-allowlist-2026-10-22`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Replace the organization's IP allowlist with a new list, in one atomic write. Ranges the request leaves out are removed. This does not turn enforcement on or off.

Send the `ip_ranges_version` from the read the change is based on. If the list has changed since then and the request would change it, the request returns `409` with the error code `ip_allowlist_version_mismatch`: read the list again, reapply your change to it, and send the new version.

While the list is enforced, it cannot be empty and must include the address the request comes from. Only that address is checked, so a replace can shut out your other systems. A change normally applies within about 15 minutes and can take longer. Until then, a removed range can still be accepted and an added one refused, so wait before you move traffic to a new range.

A request cannot grow the list past 1,000 ranges, and a new range can be no broader than `/8` in IPv4 or `/32` in IPv6. One request can add and remove up to 450 ranges in total, so make a larger change over several requests.

An SDK can retry a request by itself, so an error can follow an attempt that applied. Wait a few seconds and read the list before you retry.

**Accepted credentials:** in a Claude Enterprise organization, an organization-level Admin API key with the `write:ip_allowlist` scope. In a Claude Console organization, an Admin API key, an OAuth access token with the `org:admin` scope, or a personal key or service account key that isn't scoped to a workspace and whose linked account has the admin role.

While the list is enforced and holds a range, a request from an address outside it returns `403`.

Every request must include the beta header `anthropic-beta: admin-ip-allowlist-2026-10-22`. A request without it, or from an organization not enabled for this beta, returns `404`. The IP Allowlist API is in beta and is available to Claude Enterprise and Claude Console organizations. It is not available to organizations managed through a cloud provider.

##### Headers



"anthropic-version": optional string



The version of the Claude API you want to use.

Read more about versioning and our version history [here](../Endpoints/versioning.md).



"anthropic-beta": array of [AnthropicBeta](../Endpoints/platform-claude-com-http-beta.md#anthropic_beta)



This endpoint is in beta: requests must send `admin-ip-allowlist-2026-10-22` in this header.

One of the following:

string



"computer-use-2024-10-22"



"computer-use-2025-01-24"



"output-128k-2025-02-19"



"mcp-client-2025-04-04"



"mcp-client-2025-11-20"



"dev-full-thinking-2025-05-14"



"interleaved-thinking-2025-05-14"



"code-execution-2025-05-22"



"context-1m-2025-08-07"



"context-management-2025-06-27"



"model-context-window-exceeded-2025-08-26"



"fast-mode-2026-02-01"



"output-300k-2026-03-24"



"user-profiles-2026-03-24"



"user-profiles-2026-08-18"



"user-profiles-2026-09-04"



"advisor-tool-2026-03-01"



"managed-agents-2026-04-01"



"dreaming-2026-04-21"



"thinking-token-count-2026-05-13"



"server-side-fallback-2026-06-01"



"server-side-fallback-2026-07-01"



"fallback-credit-2026-06-01"



"fallback-credit-2026-07-01"



"agent-memory-2026-07-22"



"mid-conversation-tool-changes-2026-07-01"



"compact-2026-01-12"



"computer-use-2025-11-24"



"mcp-tunnels-2026-06-22"



"structured-outputs-2025-11-13"



"task-budgets-2026-03-13"



"thinking-display-updates-2026-08-18"



"mid-conversation-output-config-2026-07-01"



"thinking-binding-controls-2026-08-01"



"mid-conversation-system-clear-at-2026-08-21"



"compact-2026-09-04"



"inline-tools-2026-09-15"



"mcp-client-2026-09-15"



"ce-plugins-2026-09-01"



"spend-limit-reads-2026-09-26"



"telemetry-destinations-2026-08-11"



"webhooks-2026-10-07"



"admin-user-sign-out-2026-10-08"



"message-threads-2026-08-12"



"analytics-usage-cost-2026-08-24"



"experimental-claude-tag-2026-10-21"



"admin-ip-allowlist-2026-10-22"



"ce-claude-code-managed-settings-2026-10-06"



"ce-connectors-2026-09-16"



"efs-2026-10-01"



"google-managed-data-controls-2026-09-01"



"platform-efs-attestation-2026-11-05"



"user-profiles-billing-2026-10-01"





"message-batches-2024-09-24"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"prompt-caching-2024-07-31"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"pdfs-2024-09-25"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"token-counting-2024-11-01"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"token-efficient-tools-2025-02-19"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"files-api-2025-04-14"⁠Deprecated



Sending this value selects the beta response shapes. Removing it moves you to the current shapes, so follow the migration steps: <https://platform.claude.com/docs/en/build-with-claude/files#migrate-from-files-api-2025-04-14>



"extended-cache-ttl-2025-04-11"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"skills-2025-10-02"⁠Deprecated



Sending this value selects the beta response shapes. Removing it moves you to the current shapes, so follow the migration steps: <https://platform.claude.com/docs/en/build-with-claude/skills-guide#migrate-from-skills-2025-10-02>



"cache-diagnosis-2026-04-07"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"ce-user-management-2026-07-13"⁠Deprecated



This value is no longer needed. Remove it from your requests.

##### Body



ip_ranges: array of string



Every range the list should hold, each an IPv4 or IPv6 range in CIDR notation or a single address. The response returns each range in a normalized form, so `10.0.0.5/24` becomes `10.0.0.0/24`.

maxItems5000

ip_ranges_version: string



The `ip_ranges_version` from the read or replace this change is based on.

##### Returns



BetaIPAllowlist object{ type: "ip_allowlist", enforcement, ip_ranges, ip_ranges_version }



The organization's IP allowlist.



type: "ip_allowlist"



defaultip_allowlist



enforcement: [BetaIPAllowlistEnforcement](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist#beta_ip_allowlist_enforcement)



Whether the list is enforced. Read-only: turn enforcement on or off in the organization's settings.

One of the following:

ip_ranges: array of string



The allowed ranges in CIDR notation, sorted by their text.

ip_ranges_version: string



An opaque version of `ip_ranges`. Send it with a replace, so that the replace cannot overwrite a change made since this read.

##### Errors

Any method can also return the general [HTTP errors](../Endpoints/errors.md).

Each code below is the value of `error.details.error_code` in the response body.



HTTP status 400error_code: "ip_allowlist_cannot_remove_last_range"



The list cannot be empty while it is enforced. Add a range, or turn enforcement off first.



HTTP status 400error_code: "ip_allowlist_duplicate_range"



Two elements of `ip_ranges` are the same network.



HTTP status 400error_code: "ip_allowlist_range_too_broad"



A range the request adds is broader than the API accepts.



HTTP status 400error_code: "ip_allowlist_too_many_changes"



The request adds and removes more ranges than one request can. Make the change over several requests.



HTTP status 400error_code: "ip_allowlist_too_many_ranges"



The list would grow past the most ranges it can hold.



HTTP status 400error_code: "ip_allowlist_would_lock_out"



The list is enforced, and the new list leaves out the address the request came from.



HTTP status 400error_code: "organization_type_not_supported"



The endpoint does not support the organization's type. Each endpoint's description says which organization types it supports.



HTTP status 403error_code: "ip_allowlist_changes_disabled"



Anthropic sets this organization's IP allowlist, so only Anthropic support can change it.



HTTP status 403error_code: "ip_not_in_allowed_range"



The organization's IP allowlist is enforced, and the request came from an address outside it or from an unknown address.



HTTP status 403error_code: "sandbox_egress_restricted"



The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.



HTTP status 409error_code: "ip_allowlist_busy"



Other changes to the organization were in progress, so nothing was saved. Repeat the request.



HTTP status 409error_code: "ip_allowlist_version_mismatch"



The list has changed since `ip_ranges_version` was read, so nothing was saved. Read the list again.

Replace IP Allowlist

cURL



```python
curl https://api.anthropic.com/v1/organizations/ip_allowlist \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: admin-ip-allowlist-2026-10-22' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY" \
    -d '{
          "ip_ranges": [
            "192.0.2.0/24",
            "2001:db8::/48"
          ],
          "ip_ranges_version": "308c1d686d21b8f5ba8ad995ce27a5c68ffb2278b0979e6446406b4fdb02a5ae"
        }'
```

Response 200







```python
{
  "enforcement": {
    "admin_access": {
      "type": "any_address"
    },
    "type": "enabled"
  },
  "ip_ranges": [
    "192.0.2.0/24",
    "2001:db8::/48"
  ],
  "ip_ranges_version": "308c1d686d21b8f5ba8ad995ce27a5c68ffb2278b0979e6446406b4fdb02a5ae",
  "type": "ip_allowlist"
}
```

##### Response examples

Response 200







```python
{
  "enforcement": {
    "admin_access": {
      "type": "any_address"
    },
    "type": "enabled"
  },
  "ip_ranges": [
    "192.0.2.0/24",
    "2001:db8::/48"
  ],
  "ip_ranges_version": "308c1d686d21b8f5ba8ad995ce27a5c68ffb2278b0979e6446406b4fdb02a5ae",
