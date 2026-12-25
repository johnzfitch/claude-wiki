---
title: "Manage the Claude Platform with Terraform"
source_url: https://claude.com/changelog/manage-claude-platform-with-terraform
description: "The Anthropic Terraform provider is now available in beta, so you can manage Claude Platform resources as code."
published: 2026-12-03
---

# Manage the Claude Platform with Terraform

The Anthropic Terraform provider is now available in beta, so you can manage Claude Platform resources as code.

You can now manage Claude Platform resources as code with the Anthropic Terraform provider, in beta. Changes follow the same review, plan, and apply steps as the rest of your infrastructure.

The provider covers organization resources, such as workspaces, service accounts, and Workload Identity Federation issuers and rules. It also covers Claude Managed Agents resources, such as agents, environments, vaults, and skills.

Install the new official Terraform provider from the [Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest) with `source = "anthropics/anthropic"`. You can find the source code in the [GitHub repository](https://github.com/anthropics/terraform-provider-anthropic). Resource types and arguments can change during the beta.

- **Launch stage:** Beta
- **Product:** Claude Platform, Claude Managed Agents
- **Surface:** CLI
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Terraform provider docs](../../api-guides/cli-sdks-libraries/sdks/terraform.md), [Release notes](../../api-guides/release-notes/overview.md#december-3-2026)
