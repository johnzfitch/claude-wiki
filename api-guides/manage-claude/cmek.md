---
title: "Customer-managed encryption keys"
source_url: https://platform.claude.com/docs/en/manage-claude/cmek
description: "Use a key you hold in your own cloud to encrypt data that Claude stores."
updated: 2026-12-14
---

# Customer-managed encryption keys

Ask Claude about this feature

```text
Read https://platform.claude.com/docs/en/manage-claude/cmek and explain customer-managed encryption keys
```

With customer-managed encryption keys (CMEK), you create a key in your own AWS KMS, Google Cloud KMS, or Azure Key Vault. Anthropic uses it to encrypt certain data at rest. The key stays under your control, so you can rotate it, audit its use, and remove Anthropic’s access.

## Choose your setup page

Choose the service that holds your key. [Claude Models on Google Cloud (Anthropic managed)](../build-with-claude/google-cloud/anthropic-managed.md) uses Google Cloud KMS keys. Claude Platform on AWS uses AWS KMS but has its own page.

- [AWS KMS](cmek-aws-kms.md): For Claude Platform and Claude Enterprise.
- [Google Cloud KMS](cmek-google-cloud-kms.md): For Claude Platform, Claude Enterprise, and Claude Models on Google Cloud (Anthropic managed).
- [Azure Key Vault](cmek-azure-key-vault.md): For Claude Platform and Claude Enterprise.
- [Claude Platform on AWS](cmek-claude-platform-on-aws.md): For organizations whose Claude Console sidebar shows **Account managed by AWS**.

On Claude Platform, you can also [add and attach an encryption key with the Admin API](cmek-admin-api.md).

## Understand CMEK before you set it up

Which product you use decides what your key encrypts, what stays under Anthropic’s key, and which features turn off or change.

- [How CMEK works](cmek-how-it-works.md): How your key protects data, when it takes effect, and what you can see.
- [CMEK, data retention, and ZDR](cmek-data-retention.md): Using a key with zero data retention (ZDR), and what Anthropic can preserve outside your key.
- [What CMEK covers on Claude Platform](cmek-coverage-claude-platform.md): Look up a feature or a kind of data.
- [What CMEK covers on Claude Enterprise](cmek-coverage-claude-enterprise.md): Look up a feature, and see what your users will notice.

## What you commit to

* Once you attach a key, you [can’t remove or replace it](cmek-key-lifecycle.md#what-each-action-does).
* Your key protects only data written [after it takes effect](cmek-how-it-works.md#when-your-key-takes-effect).
* If your key is deleted, Anthropic can’t recover the data it protects. Within about an hour of disabling your key, Anthropic can no longer decrypt that data. See [What each action does](cmek-key-lifecycle.md#what-each-action-does).
* On Claude Platform, a workspace with a key [must retain data](cmek-data-retention.md#a-key-needs-a-workspace-that-retains-data).
* Attaching a key can turn on [Access Transparency](access-transparency.md#access-transparency-with-customer-managed-keys) for your whole organization or one workspace.

## Who can use CMEK

CMEK is optional. To turn it on for an eligible organization, contact your Anthropic account team. You need one of these roles to set it up:

* Claude Platform: Organization Admin
* Claude Platform on AWS: Admin
* Claude Models on Google Cloud (Anthropic managed): [Claude Admin](../build-with-claude/google-cloud/anthropic-managed.md#iam-roles) (`roles/claude.admin`)
* Claude Enterprise: Owner or Primary Owner

## After setup

* [What happens when you rotate, disable, or delete your encryption key](cmek-key-lifecycle.md)
* [Troubleshoot CMEK](cmek-troubleshooting.md)
