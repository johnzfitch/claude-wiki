---
title: "Eligibility Lists - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/user_profiles/eligibility_lists"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-09T06:23:21Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](http.md)
2.  [Beta](platform-claude-com-http-beta.md)
3.  [User Profiles](platform-claude-com-http-beta-user-profiles.md)

# Eligibility Lists

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [List Eligibility Lists](https://platform.claude.com/docs/en/api/http/beta/user_profiles/eligibility_lists/list)

GET/v1/user_profiles/eligibility_lists

Requires `anthropic-beta: ``platform-efs-attestation-2026-11-05`. Learn [how to send beta headers](beta-headers.md).

List the versions of the eligibility list that `policy` names, newest first. To learn whether the newest version has changed from the one you hold, send `limit=1` and compare the `id`. Only platforms that Anthropic has approved for this can call it.

##### [Get Eligibility List](https://platform.claude.com/docs/en/api/http/beta/user_profiles/eligibility_lists/retrieve)

GET/v1/user_profiles/eligibility_lists/{eligibility_list_id}

Requires `anthropic-beta: ``platform-efs-attestation-2026-11-05`. Learn [how to send beta headers](beta-headers.md).

Read one version of an eligibility list. Only platforms that Anthropic has approved for this can call it.

##### [Download Eligibility List](https://platform.claude.com/docs/en/api/http/beta/user_profiles/eligibility_lists/download)

GET/v1/user_profiles/eligibility_lists/{eligibility_list_id}/content

Requires `anthropic-beta: ``platform-efs-attestation-2026-11-05`. Learn [how to send beta headers](beta-headers.md).

Download the file of one version of an eligibility list. Compare the copy's length and SHA-256 with the version's `file.size_bytes` and `file.sha256`, and download again if either differs. Only platforms that Anthropic has approved for this can call it.

##### Models



BetaEligibilityList object{ type: "eligibility_list", id, created_at, 2 more }



One version of an eligibility list: the organizations that Anthropic has determined meet the definition in one of its policies. Each version is complete, is one file, and never changes.

type: "eligibility_list"



Object type. Always `eligibility_list`.

id: string



Unique identifier for this version, prefixed `elst_`. Each version of a list has a new one.



created_at: string



When Anthropic published this version, in RFC 3339 format.

formatdate-time



file: [BetaEligibilityListFile](https://platform.claude.com/docs/en/api/http/beta/user_profiles/eligibility_lists#beta_eligibility_list_file) { sha256, size_bytes }



The length and hash of this version's file, for checking a downloaded copy.

sha256: string



The SHA-256 of the file's bytes, as 64 lowercase hexadecimal characters.



size_bytes: number



The file's length in bytes.

formatint32

policy: string



The policy attestation key that names this version's list.



BetaEligibilityListFile object{ sha256, size_bytes }



The length and hash of a version's file: of the file itself, not of a compressed transfer.

sha256: string



The SHA-256 of the file's bytes, as 64 lowercase hexadecimal characters.



size_bytes: number



The file's length in bytes.

formatint32



BetaEligibilityListFileRetiredErrorDetails object{ error_code }



error_code: "eligibility_list_file_retired"





BetaEligibilityListNotFoundErrorDetails object{ error_code }



error_code: "eligibility_list_not_found"



##### Errors



HTTP status 404error_code: "eligibility_list_file_retired"



The version's file has been retired. List the versions again and download the newest.



details: [BetaEligibilityListFileRetiredErrorDetails](https://platform.claude.com/docs/en/api/http/beta/user_profiles/eligibility_lists#beta_eligibility_list_file_retired_error_details) { error_code }



error_code: "eligibility_list_file_retired"





HTTP status 404error_code: "eligibility_list_not_found"



No version of an eligibility list that the organization can read has this ID.



details: [BetaEligibilityListNotFoundErrorDetails](https://platform.claude.com/docs/en/api/http/beta/user_profiles/eligibility_lists#beta_eligibility_list_not_found_error_details) { error_code }



error_code: "eligibility_list_not_found"
