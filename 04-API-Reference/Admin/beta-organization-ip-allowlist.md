---
title: "IP Allowlist - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/ip_allowlist"
category: "04-API-Reference/Admin"
fetched_at: "2026-12-10T06:25:11Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)

# IP Allowlist

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [Get IP Allowlist](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist/retrieve)

GET/v1/organizations/ip_allowlist

Requires `anthropic-beta: ``admin-ip-allowlist-2026-10-22`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve the organization's IP allowlist and whether it is enforced.

##### [Replace IP Allowlist](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist/update)

POST/v1/organizations/ip_allowlist

Requires `anthropic-beta: ``admin-ip-allowlist-2026-10-22`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Replace the organization's IP allowlist with a new list, in one atomic write. Ranges the request leaves out are removed. This does not turn enforcement on or off.

##### Models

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



BetaIPAllowlistAdminAccess = [BetaIPAllowlistAdminAccessAnyAddress](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist#beta_ip_allowlist_admin_access_any_address) or [BetaIPAllowlistAdminAccessListedAddressesOnly](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist#beta_ip_allowlist_admin_access_listed_addresses_only)



One of the following:



BetaIPAllowlistAdminAccessAnyAddress object{ type: "any_address" }



People who manage the list may open its settings page from any address.



type: "any_address"



defaultany_address



BetaIPAllowlistAdminAccessListedAddressesOnly object{ type: "listed_addresses_only" }



People who manage the list must open its settings page from a listed address.



type: "listed_addresses_only"



defaultlisted_addresses_only



BetaIPAllowlistAdminAccessAnyAddress object{ type: "any_address" }



People who manage the list may open its settings page from any address.



type: "any_address"



defaultany_address



BetaIPAllowlistAdminAccessListedAddressesOnly object{ type: "listed_addresses_only" }



People who manage the list must open its settings page from a listed address.



type: "listed_addresses_only"



defaultlisted_addresses_only



BetaIPAllowlistBusyErrorDetails object{ error_code }



error_code: "ip_allowlist_busy"





BetaIPAllowlistCannotRemoveLastRangeErrorDetails object{ error_code }



error_code: "ip_allowlist_cannot_remove_last_range"





BetaIPAllowlistChangesDisabledErrorDetails object{ error_code }



error_code: "ip_allowlist_changes_disabled"





BetaIPAllowlistDuplicateRangeErrorDetails object{ error_code, ip_range }



error_code: "ip_allowlist_duplicate_range"



ip_range: string



The network, normalized.



BetaIPAllowlistEnforcement = [BetaIPAllowlistEnforcementEnabled](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist#beta_ip_allowlist_enforcement_enabled) or [BetaIPAllowlistEnforcementDisabled](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist#beta_ip_allowlist_enforcement_disabled)



One of the following:



BetaIPAllowlistEnforcementDisabled object{ type: "disabled" }



The organization's allowlist is not enforced.



type: "disabled"



defaultdisabled



BetaIPAllowlistEnforcementEnabled object{ type: "enabled", admin_access }



The organization's allowlist is enforced.



type: "enabled"



defaultenabled



admin_access: [BetaIPAllowlistAdminAccess](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist#beta_ip_allowlist_admin_access)



Whether people who manage the list may open its settings page from an address outside it, where that page is available. This does not exempt API keys.

One of the following:



BetaIPAllowlistAdminAccessAnyAddress object{ type: "any_address" }



People who manage the list may open its settings page from any address.



type: "any_address"



defaultany_address



BetaIPAllowlistAdminAccessListedAddressesOnly object{ type: "listed_addresses_only" }



People who manage the list must open its settings page from a listed address.



type: "listed_addresses_only"



defaultlisted_addresses_only



BetaIPAllowlistRangeTooBroadErrorDetails object{ error_code, ip_range, min_prefix_length }



error_code: "ip_allowlist_range_too_broad"



ip_range: string



The range, normalized.

min_prefix_length: number



The shortest prefix accepted for the range's IP version.



BetaIPAllowlistTooManyChangesErrorDetails object{ added, error_code, max_changes, removed }



added: number



The number of ranges the request adds.

error_code: "ip_allowlist_too_many_changes"



max_changes: number



The most changes one request can make.

removed: number



The number of ranges the request removes.



BetaIPAllowlistTooManyRangesErrorDetails object{ error_code, max_ranges }



error_code: "ip_allowlist_too_many_ranges"



max_ranges: number



The most ranges the list can hold.



BetaIPAllowlistVersionMismatchErrorDetails object{ error_code }



error_code: "ip_allowlist_version_mismatch"





BetaIPAllowlistWouldLockOutErrorDetails object{ current_ip, error_code }



current_ip: string



The address the request came from.

error_code: "ip_allowlist_would_lock_out"



##### Errors



HTTP status 400error_code: "ip_allowlist_cannot_remove_last_range"



The list cannot be empty while it is enforced. Add a range, or turn enforcement off first.



details: [BetaIPAllowlistCannotRemoveLastRangeErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist#beta_ip_allowlist_cannot_remove_last_range_error_details) { error_code }



error_code: "ip_allowlist_cannot_remove_last_range"





HTTP status 400error_code: "ip_allowlist_duplicate_range"



Two elements of `ip_ranges` are the same network.



details: [BetaIPAllowlistDuplicateRangeErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist#beta_ip_allowlist_duplicate_range_error_details) { error_code, ip_range }



error_code: "ip_allowlist_duplicate_range"



ip_range: string



The network, normalized.



HTTP status 400error_code: "ip_allowlist_range_too_broad"



A range the request adds is broader than the API accepts.



details: [BetaIPAllowlistRangeTooBroadErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist#beta_ip_allowlist_range_too_broad_error_details) { error_code, ip_range, min_prefix_length }



error_code: "ip_allowlist_range_too_broad"



ip_range: string



The range, normalized.

min_prefix_length: number



The shortest prefix accepted for the range's IP version.



HTTP status 400error_code: "ip_allowlist_too_many_changes"



The request adds and removes more ranges than one request can. Make the change over several requests.



details: [BetaIPAllowlistTooManyChangesErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist#beta_ip_allowlist_too_many_changes_error_details) { added, error_code, max_changes, removed }



added: number



The number of ranges the request adds.

error_code: "ip_allowlist_too_many_changes"



max_changes: number



The most changes one request can make.

removed: number



The number of ranges the request removes.



HTTP status 400error_code: "ip_allowlist_too_many_ranges"



The list would grow past the most ranges it can hold.



details: [BetaIPAllowlistTooManyRangesErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist#beta_ip_allowlist_too_many_ranges_error_details) { error_code, max_ranges }



error_code: "ip_allowlist_too_many_ranges"



max_ranges: number



The most ranges the list can hold.



HTTP status 400error_code: "ip_allowlist_would_lock_out"



The list is enforced, and the new list leaves out the address the request came from.



details: [BetaIPAllowlistWouldLockOutErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist#beta_ip_allowlist_would_lock_out_error_details) { current_ip, error_code }



current_ip: string



The address the request came from.

error_code: "ip_allowlist_would_lock_out"





HTTP status 403error_code: "ip_allowlist_changes_disabled"



Anthropic sets this organization's IP allowlist, so only Anthropic support can change it.



details: [BetaIPAllowlistChangesDisabledErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist#beta_ip_allowlist_changes_disabled_error_details) { error_code }



error_code: "ip_allowlist_changes_disabled"





HTTP status 409error_code: "ip_allowlist_busy"



Other changes to the organization were in progress, so nothing was saved. Repeat the request.



details: [BetaIPAllowlistBusyErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist#beta_ip_allowlist_busy_error_details) { error_code }



error_code: "ip_allowlist_busy"





HTTP status 409error_code: "ip_allowlist_version_mismatch"



The list has changed since `ip_ranges_version` was read, so nothing was saved. Read the list again.



details: [BetaIPAllowlistVersionMismatchErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist#beta_ip_allowlist_version_mismatch_error_details) { error_code }



error_code: "ip_allowlist_version_mismatch"
