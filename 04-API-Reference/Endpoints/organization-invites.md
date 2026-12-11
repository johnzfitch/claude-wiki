---
title: "Invites - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/organization/invites"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-11T06:24:20Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL



A beta version of this API exists and may have additional functionality. [View the beta version](https://platform.claude.com/docs/en/api/http/beta/organization/invites).

1.  [API reference](http.md)
2.  [Organization](https://platform.claude.com/docs/en/api/http/organization)

# Invites

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [Create Invite](https://platform.claude.com/docs/en/api/http/organization/invites/create)

POST/v1/organizations/invites

Invite a user to join the organization by email.

##### [List Invites](https://platform.claude.com/docs/en/api/http/organization/invites/list)

GET/v1/organizations/invites

List the organization's invites.

##### [Get Invite](https://platform.claude.com/docs/en/api/http/organization/invites/retrieve)

GET/v1/organizations/invites/{invite_id}

Retrieve an invite by ID.

##### [Delete Invite](https://platform.claude.com/docs/en/api/http/organization/invites/delete)

DELETE/v1/organizations/invites/{invite_id}

Delete a pending invite.

##### Models



AlreadyMemberErrorDetails object{ error_code }



error_code: "already_member"





CannotInviteEmailsWithUnverifiedDomainsErrorDetails object{ error_code }



error_code: "cannot_invite_emails_with_unverified_domains"





EmailDomainNotAllowedErrorDetails object{ error_code }



error_code: "email_domain_not_allowed"





InviteAlreadyExistsErrorDetails object{ error_code }



error_code: "invite_already_exists"





OrganizationInvite object{ type: "invite", id, accepted_at, 6 more }





InviteDeleteResponse object{ type: "invite_deleted", id }





type: "invite_deleted"



Deleted object type.

For Invites, this is always `"invite_deleted"`.

defaultinvite_deleted

id: string



ID of the Invite.

##### Errors



HTTP status 400error_code: "already_member"



The email address already belongs to a user in the organization. The message names the user.



details: [AlreadyMemberErrorDetails](https://platform.claude.com/docs/en/api/http/organization/invites#already_member_error_details) { error_code }



error_code: "already_member"





HTTP status 400error_code: "cannot_invite_emails_with_unverified_domains"



The email address's domain is not one of the verified domains of the organization's parent organization.



details: [CannotInviteEmailsWithUnverifiedDomainsErrorDetails](https://platform.claude.com/docs/en/api/http/organization/invites#cannot_invite_emails_with_unverified_domains_error_details) { error_code }



error_code: "cannot_invite_emails_with_unverified_domains"





HTTP status 400error_code: "email_domain_not_allowed"



The organization restricts invites to an allowed list of email domains, and the list is empty or does not include the email address's domain.



details: [EmailDomainNotAllowedErrorDetails](https://platform.claude.com/docs/en/api/http/organization/invites#email_domain_not_allowed_error_details) { error_code }



error_code: "email_domain_not_allowed"





HTTP status 400error_code: "invite_already_exists"



A pending invite already exists for the email address. The message names the invite.



details: [InviteAlreadyExistsErrorDetails](https://platform.claude.com/docs/en/api/http/organization/invites#invite_already_exists_error_details) { error_code }



error_code: "invite_already_exists"
