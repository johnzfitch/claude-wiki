---
title: "Centralized management is now generally available"
source_url: https://claude.com/changelog/centralized-management-is-generally-available
description: "Centralized management is out of beta and now generally available, with support for more than one identity provider per company."
published: 2026-12-08
---

# Centralized management is now generally available

Centralized management is out of beta and now generally available, with support for more than one identity provider per company.

Centralized management is now generally available on Enterprise plans on the web. To start, go to [admin.claude.com](https://admin.claude.com) and start setup.

Once your company enrolls, a parent organization sits above your Claude Enterprise and eligible Claude Platform organizations and manages their domains, single sign-on, directory sync (SCIM), and related security settings. Enrollment can't be undone.

[Compliance API keys](compliance-api-self-serve.md) created at the parent can read data in every organization under it, and keys with the delete scope can also delete that data. Admins of individual organizations can no longer create keys that work across every organization, even if your company hasn't enrolled. Once it enrolls with a Claude Enterprise organization, a parent organization owner can create them, and admins of individual organizations can't turn a disabled key back on.

HIPAA-ready organizations can now enroll, with approval from their Primary Owner.

More than one identity provider per company is also now generally available, for parent organizations with a Claude Enterprise organization, or with only Claude Console organizations.

- **Launch stage:** Generally available
- **Product:** Claude, Claude Platform
- **Feature:** Admin controls
- **Department:** IT and admins
- **Account type:** Enterprise, API
- **Related links:** [Help Center](../../help/team-admin/get-started-with-centralized-management.md)
