---
title: "Apply from a vendor's link - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/apply-from-a-link"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:27:40Z"
tags: ["api"]
---

2.  [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md)

# Apply from a vendor’s link

Link your organization to a vendor and apply to Anthropic for zero data retention or Enterprise Frontier Safeguards on the requests that you send through its product.

This page is for you if your company uses Claude inside a software vendor’s product, such as a coding assistant or a customer support tool. Use it if that vendor asked you to apply for zero data retention or Enterprise Frontier Safeguards. If no vendor asked you, see [Apply for Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-apply.md) instead.

Your vendor gives you a link that opens the Verification Portal, Anthropic’s site for applying to programs. The portal calls your vendor a platform or partner. The application is for established organizations that Anthropic can verify from public records. Anthropic reviews each application, which can take several weeks.

If Anthropic approves your company, your requests through the vendor can get the following:

- **Data retention exemption:** [Covered Models](manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements), the models that require data retention, run under the vendor’s [Legacy zero data retention (Legacy ZDR)](manage-claude-enterprise-frontier-safeguards-faq.md#glossary).
- **[Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md) (EFS):** Your requests get EFS if the vendor supports it.

If Anthropic already approved your company, link your organization in [step 3, Link your organization and apply](#submit), and skip the application. Then, go to [step 5, Finish setup](#accept-the-terms).



Enterprise Frontier Safeguards is in beta. It’s available under your agreement with Anthropic, such as the Internal use only terms, the [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms), and the [Service Specific Terms](https://www.anthropic.com/legal/service-specific-terms).

## Before you begin

To apply, you need the following:

- The Organization Admin role in your company’s organization on the Claude API (an individual account can’t apply)
- The Organization Admin role in each organization already linked to it in the portal
- A sign-in with a work email address on your company’s domain

## 1. Check the limits

Through the vendor, approval covers only your company’s internal use, and the application asks you to confirm that.

### Limits of the data retention exemption

- It applies only if the vendor has Legacy ZDR and has completed its own steps with Anthropic.
- It’s time-limited on some models.
- It doesn’t cover [Cyber Verification Program requests](manage-claude-enterprise-frontier-safeguards-cyber-verification-program.md#legacy-zdr).

### Limits of EFS

- EFS is for your organization’s internal use only, unless Anthropic approves your company to [offer EFS to your customers](manage-claude-enterprise-frontier-safeguards-platforms.md).
- An organization with [HIPAA readiness](manage-claude-api-and-data-retention.md#hipaa-readiness) turned on can’t get EFS.
- You can’t combine EFS with some Anthropic access programs, so tell your Anthropic account team or [Anthropic support](https://support.claude.com/en/articles/9015913-how-to-get-support) which programs your organizations use. You can combine it with the [Cyber Verification Program](manage-claude-enterprise-frontier-safeguards-cyber-verification-program.md).

On Claude Platform, accepting the terms gives access to EFS only to organizations that [don’t process protected health information (PHI)](manage-claude-enterprise-frontier-safeguards-setup-console.md#phi). A Business Associate Agreement (BAA) with Anthropic doesn’t change that. With one, EFS is not currently available on Claude Models on Google Cloud (Google managed) or Amazon Bedrock.

If your company has both a Business Associate Agreement (BAA) with Anthropic and Legacy Zero Data Retention (ZDR), [use EFS in a new organization](manage-claude-enterprise-frontier-safeguards-setup-console.md#baa). Don’t confirm that your current organization is free of PHI, either in the Verification Portal or through your account team.

Through a vendor, you hold your own bucket and key, which the vendor helps you set up. Your team also reviews each Safety Case. Enterprise Data Controls doesn’t cover requests through a vendor.

## 2. Gather your company’s details

Most answers come from other teams, so ask them early.

[TABLE]

The security contact has to be on your email domain.

### Public bodies and universities

Universities and public bodies, such as government agencies, give different details:

[TABLE]

A separate legal entity, or a government-owned or controlled lab, enterprise, or fund, still gives its registration details.

If the portal asks your government agency for a business check, ask your account team or [contact support](https://support.claude.com/en/articles/9015913-how-to-get-support) before you start it.

## 3. Link your organization and apply

The link lasts about an hour, so ask the vendor for a new one when you’re ready. Apply once for your whole company. If it has more than one Claude organization, [choose the organization that applies](manage-claude-enterprise-frontier-safeguards-apply.md#choose-organization) before you open the link.

When you link a cloud account in the application, the portal can ask whether it’s for [internal use or customer use](manage-claude-enterprise-frontier-safeguards-setup-console.md#accept-the-terms-steps). Changing that answer later can take a support request.

To link your organization and apply, follow these steps:

1.  Open the link and sign in to your company’s organization. If your company has none, create one and select **Company or organization**.
2.  Click **Link profile** to link the organization to your [user profile](manage-claude-user-profiles.md) at the vendor.
3.  From the programs that the portal offers, open **Enterprise Frontier Safeguards** and start the application.
4.  Follow the prompts. If the form asks how you’re applying, select **From a platform’s link**.

After you submit, the application’s page shows **In review**. If a message says instead that your organization isn’t eligible yet, the portal didn’t send the application, so no decision follows.

## 4. Wait for the decision

The application’s page shows when to expect a decision and anything that you need to answer or try again.

If you plan to use EFS, prepare for the [program requirements](manage-claude-enterprise-frontier-safeguards-setup-console.md#program-requirements), which can take time to meet.

Anthropic emails you the decision. Your next step depends on what the page shows:

[TABLE]

## 5. Finish setup

Follow the section that fits what you need.

### Get the data retention exemption

You accept no terms for the exemption. Tell the vendor that you’re approved. The exemption applies once the vendor moves your requests, so ask the vendor when that’s done.

### Turn on EFS



You can’t undo some setup choices yourself, such as linking another of your organizations, selecting **Customer use**, or accepting the terms.

To turn on EFS, follow these steps:

1.  Read [what getting access changes](manage-claude-enterprise-frontier-safeguards-setup-console.md#what-getting-access-changes).
2.  In the [Verification Portal](https://portal.anthropic.com), open **Enterprise Frontier Safeguards** under **Programs**. Click the setup button that it shows, such as **Finish setup**. Answer how each organization is used, with the setup guide’s definitions of [internal use and customer use](manage-claude-enterprise-frontier-safeguards-setup-console.md#accept-the-terms-steps).
3.  Confirm the program requirements and accept the terms.
4.  Ask the vendor how to set up your bucket and key. The vendor connects them and turns on EFS in its product. Don’t add cloud resources in the Claude Console for these requests.

The same approval covers requests that you send to Anthropic yourself. To set that up, see [Finish setup](manage-claude-enterprise-frontier-safeguards-apply.md#accept-the-terms) on the main apply page.

[PreviousApply for access](manage-claude-enterprise-frontier-safeguards-apply.md)[NextSetup guide](manage-claude-enterprise-frontier-safeguards-setup-console.md)
