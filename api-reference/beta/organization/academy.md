---
title: "Academy (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/academy
description: "Enrollments"
---

# Academy (Beta)

## Academy › Enrollments

### List Academy Enrollments

**GET** `/v1/organizations/academy/enrollments`

List the Academy Enrollments of the organization's members. Each one shows a member's progress in one Claude Academy course.

The list includes only current members' enrollments that count toward the organization. An enrollment usually counts toward the organization that the member was signed in to when they enrolled. An enrollment can leave the list without notice, such as when a member leaves the organization or deletes their Claude Academy data.

**Accepted credentials:** an Admin API key with the `read:academy` scope.

This endpoint is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](academy/enrollments/list.md)
