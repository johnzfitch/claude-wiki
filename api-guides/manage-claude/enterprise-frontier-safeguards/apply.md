---
title: "Apply for Enterprise Frontier Safeguards"
source_url: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/apply
description: "Apply for Enterprise Frontier Safeguards and Enterprise Data Controls, or for an exemption to use Covered Models under Legacy zero data retention, in one application."
updated: 2026-12-18
---

# Apply for Enterprise Frontier Safeguards

Only companies that Anthropic approves can turn on [Enterprise Frontier Safeguards](overview.md) (EFS). If a software vendor asked you to apply, follow [Apply from a vendor’s link](apply-from-a-link.md) instead of this page.

**Amazon Bedrock:** On Amazon Bedrock, you get access through AWS. To start, see [Enterprise Frontier Safeguards on Amazon Bedrock](setup-amazon-bedrock.md).

**Claude Models on Google Cloud (Google managed):** On Claude Models on Google Cloud (Google managed), you get access through your Anthropic account team. If you don’t have an account team, contact the [Anthropic sales team](../../../product/contact-sales.md). Before you contact them, read [Enterprise Frontier Safeguards on Claude Models on Google Cloud (Google managed)](setup-google-cloud-agent-platform.md).

*Applies to: Claude Platform, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed)*

To get approved, apply in the Verification Portal, Anthropic’s site for applying to programs. The program is for established organizations that Anthropic can verify from public records. Review can take several weeks.

On Claude Platform, the application also covers [Enterprise Data Controls](overview.md#enterprise-data-controls). For an organization that already has [Legacy zero data retention (Legacy ZDR)](faq.md#glossary), it also covers a [data retention exemption](#limits-of-the-data-retention-exemption) for [Covered Models](../api-and-data-retention.md#model-specific-data-retention-requirements), the models that require data retention.

If the Claude Console’s [Programs](https://platform.claude.com/settings/programs) page shows **Enterprise Frontier Safeguards**, your company is already eligible. Go to [step 5, Finish setup](#5-finish-setup).

> [!WARNING]
> Enterprise Frontier Safeguards is in beta. It’s available under your agreement with Anthropic, such as the Internal use only terms, the [Commercial Terms of Service](../../../company/legal/commercial-terms.md), and the [Service Specific Terms](../../../company/legal/service-specific-terms.md).

## Choose the organization that applies

*Applies to: Claude Platform, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed)*

Apply once for your whole company, from the organization where you plan to use EFS or the exemption. If your company already applied, don’t apply again. Each government agency applies separately.

**Claude Platform:** You can link your other Claude organizations after approval. If your company serves customers from a separate organization, apply from that one and link your internal organization after approval. Until then, don’t open the portal from the internal organization, because that can block the link, as [Get Enterprise Frontier Safeguards for your internal organization](platforms-internal-organization.md) explains.

**Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed):** If your company serves customers from a separate organization, apply from that organization instead. To use EFS in your internal organization, contact your account team instead of opening the portal from it.

## Before you begin

*Applies to: Claude Platform, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed)*

To apply, you need the following:

* **Claude Platform:** The Organization Admin role in the organization that applies (an individual account can’t apply)
* **Claude Platform:** The Organization Admin role in each organization already linked to it in the portal
* **Claude Platform:** A sign-in with a work email address on your company’s domain
* **Claude Platform on AWS:** The Admin role in the Claude Console, which you select when you sign in from the AWS Console
* **Claude Platform on AWS:** The Organization Admin role in each Claude organization that your company already linked in the portal
* **Claude Models on Google Cloud (Anthropic managed):** [`roles/claude.admin`](../../build-with-claude/google-cloud/anthropic-managed.md#using-the-claude-console) on the Google Cloud project whose Claude organization applies, which lets you open the Console from Google Cloud
* **Claude Models on Google Cloud (Anthropic managed):** The Organization Admin role in each Claude organization that your company already linked in the portal

## 1. Check the limits

*Applies to: Claude Platform, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed)*

The portal can accept an application from an organization that can’t use what it applies for, so check the limits first.

### Limits of EFS and Enterprise Data Controls

* EFS is for your organization’s internal use only, unless Anthropic approves your company to [offer EFS to your customers](platforms.md).
* An organization with [HIPAA readiness](../api-and-data-retention.md#hipaa-readiness) turned on can’t get EFS.
* You can’t combine EFS with some Anthropic access programs, so tell your Anthropic account team or [Anthropic support](../../../help/account/get-support.md) which programs your organizations use. You can combine it with the [Cyber Verification Program](cyber-verification-program.md).

On Claude Platform, accepting the terms gives access to EFS only to organizations that [don’t process protected health information (PHI)](setup-console.md#keep-phi-out-of-efs). A Business Associate Agreement (BAA) with Anthropic doesn’t change that. With one, EFS is not currently available on Claude Models on Google Cloud (Google managed) or Amazon Bedrock.

If your company has both a Business Associate Agreement (BAA) with Anthropic and Legacy Zero Data Retention (ZDR), [use EFS in a new organization](setup-console.md#if-your-company-has-or-needs-a-baa). Don’t confirm that your current organization is free of PHI, either in the Verification Portal or through your account team.

**Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed):** The same limit on PHI applies on Claude Platform on AWS and Claude Models on Google Cloud (Anthropic managed).

You can still apply if people outside your company use a product that you built on Claude. The application tells you when approval doesn’t cover that traffic.

### Limits of the data retention exemption

With the exemption, an organization that already has Legacy ZDR can use supported Covered Models under Legacy ZDR. These limits apply:

* It doesn’t turn Legacy ZDR on.
* It’s time-limited on some models.
* It covers only organizations for internal use without HIPAA readiness.
* When it comes from this application, it doesn’t cover [Cyber Verification Program requests](cyber-verification-program.md#if-you-use-legacy-zdr).

To offer zero data retention to the customers of your product, you [accept separate terms](../user-profiles/check-eligibility.md#before-you-begin). This application doesn’t replace those terms.

## 2. Gather your company’s details

*Applies to: Claude Platform, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed)*

Most answers come from other teams, so ask them early.

| Who has it | What to collect |
| --- | --- |
| You | Government ID and a selfie, if you haven’t verified your identity in the portal |
| Legal | Legal name and addresses<br>Registration country, number, and date<br>Majority owner, with any record of ownership |
| Finance | At least one publicly available figure (revenue, valuation, funding raised, or number of employees), with its source |
| Cloud admins | IDs of your other Claude organizations, AWS accounts, Google Cloud projects, and Azure subscriptions that use Claude (project numbers for Google Cloud) |
| Product | Whether people outside your company use a product that you built on Claude<br>Whether they can prompt the model<br>A link to the product, with a short description |
| Security | A security contact who is reachable 24/7 |

**Claude Platform:** The security contact has to be on your email domain.

### Public bodies and universities

Universities and public bodies, such as government agencies, give different details:

| Type | Also collect | You can skip |
| --- | --- | --- |
| Public body | Government web page that names you | Finance figure<br>Majority owner<br>Registration details |
| Private university | Accreditation ID | Registration number |
| Public university | Accreditation ID<br>Government web page that names you | Finance figure<br>Majority owner<br>Registration number |

A separate legal entity, or a government-owned or controlled lab, enterprise, or fund, still gives its registration details.

If the portal asks your government agency for a business check, ask your account team or [contact support](../../../help/account/get-support.md) before you start it.

## 3. Submit the application

*Applies to: Claude Platform, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed)*

When you link a cloud account in the application, the portal can ask whether it’s for [internal use or customer use](setup-console.md#accept-the-terms). Changing that answer later can take a support request.

To submit the application, follow these steps:

> **Claude Platform:**
>
> 1. Open the [Enterprise Frontier Safeguards application](https://portal.anthropic.com/programs/efs-application) and sign in with your Console account. If you create an account, select **Company or organization**.
> 2. Select the organization that applies.
> 3. Click **Start application** and follow the prompts.

> **Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed):**
>
> 1. On the Console’s [Grants or Programs](https://platform.claude.com/settings/grants) page, click **Open Verification Portal**. You can sign in to the portal only from the Console.
> 2. Sign in and click **Apply** on the **Enterprise Frontier Safeguards** card.
> 3. Click **Start application** and follow the prompts.

If the portal shows a setup button such as **Accept terms** in place of the application, your company is already eligible. Go to [step 5, Finish setup](#5-finish-setup).

After you submit, the application’s page shows **In review**. If a message says instead that your organization isn’t eligible yet, the portal didn’t send the application, so no decision follows.

## 4. Wait for the decision

*Applies to: Claude Platform, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed)*

The application’s page shows when to expect a decision and anything that you need to answer or try again.

Two things matter while you wait:

* If you plan to accept the EFS terms, prepare for the [program requirements](setup-console.md#prepare-for-the-program-requirements), which can take time to meet.
* Unless your organization already has an exemption, you can use Covered Models only with data retention. With Legacy ZDR, you can [turn on 30-day retention for a workspace](../api-and-data-retention.md#enable-30-day-retention-for-a-workspace), where Anthropic retains prompts and responses. That setting stays on after approval until you change it on the Console’s [Data retention](https://platform.claude.com/data-controls/retention) page.

Anthropic emails you the decision, but the email might not reach you, so check the portal too (Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed)). Your next step depends on what the page shows:

| What you see | What to do |
| --- | --- |
| **Approved**, with **Finish setup** | Go to [step 5, Finish setup](#5-finish-setup). |
| **You’re approved**, with **Set up organizations** | The EFS terms aren’t open to your company. Where Legacy ZDR applies, you can still get the data retention exemption in [step 5, Finish setup](#5-finish-setup).<br>For EFS, click **Contact support**. |
| **Setup isn’t open for this organization yet** | You’re approved, but this organization can’t accept the terms. Click **Contact support**. |
| **Not eligible yet** | Anthropic didn’t approve the application, or the approval ended. If the page says when you can apply again, wait until then and click **Apply again**.<br>Otherwise, click **Contact support**. |

## 5. Finish setup

*Applies to: Claude Platform, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed)*

> **Claude Platform:**
>
> > **Warning:** You can’t undo some setup choices yourself, such as linking an organization or selecting **Customer use**.

Approval makes your company eligible, but EFS isn’t on until you accept the terms and set up a workspace.

> **Claude Platform:**
>
> Before you start, read [Plan your setup](setup-console.md#plan-your-setup) in the setup guide and decide the following:
>
> * **Whether to accept the terms:** Accept them for EFS or Enterprise Data Controls. You don’t need them for the [data retention exemption](#limits-of-the-data-retention-exemption), which eligible **Internal use** organizations get either way.
> * **How each organization is used:** Answer by real use, with the setup guide’s definitions of [internal use and customer use](setup-console.md#accept-the-terms).
> * **Which organizations to link or create:** An organization can’t use EFS until it’s linked to your company in the portal. The portal creates a new organization only when you accept the terms.
>
> In the [Verification Portal](https://portal.anthropic.com), open **Enterprise Frontier Safeguards** under **Programs**. Click the setup button that it shows, such as **Finish setup**, and follow the prompts. They ask how each organization is used and whether it [processes PHI](setup-console.md#keep-phi-out-of-efs). If they don’t offer to link an organization that you need and don’t say why, [contact support](../../../help/account/get-support.md).
>
> Stop at the terms and follow the section that fits what you decided.

**Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed):** The portal doesn’t ask how your organization is used, so ask your account team or [contact support](../../../help/account/get-support.md) to set it to [internal use or customer use](setup-console.md#accept-the-terms). Then, follow the section that fits what you need.

### Accept the EFS terms

> **Claude Platform:**
>
> One set of terms covers EFS and Enterprise Data Controls. You can’t undo accepting them yourself, so read [what getting access changes](setup-console.md#what-getting-access-changes) for your linked organizations first. Confirm the program requirements and accept the terms.
>
> When the Console’s [Programs](https://platform.claude.com/settings/programs) page shows **Configure**, you have access. Your next step depends on what you use:
>
> * **EFS:** Go on to [Add cloud resources](setup-console.md#2-add-cloud-resources) in the setup guide.
> * **Only Enterprise Data Controls:** You don’t need your own storage bucket. See [Enterprise Data Controls](overview.md#enterprise-data-controls) in the overview.
>
> If the page doesn’t show **Configure**, check the cases at the end of the setup guide’s [Accept the terms](setup-console.md#accept-the-terms) section.

**Claude Platform on AWS:** To use EFS, follow [Set up Enterprise Frontier Safeguards on Claude Platform on AWS](setup-claude-platform-on-aws.md).

**Claude Models on Google Cloud (Anthropic managed):** To use EFS, follow [Set up Enterprise Frontier Safeguards on Claude Models on Google Cloud (Anthropic managed)](setup-google-cloud-anthropic-managed.md).

### Finish without the terms to get only the exemption

**Claude Platform:** The eligible organizations that you marked **Internal use** get the [data retention exemption](#limits-of-the-data-retention-exemption). If the portal shows the EFS terms, click **Finish without terms**, or **Cancel** if that button isn’t there. Both buttons keep the use that you marked, and you can accept the terms later.

**Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed):** Once an eligible organization is set to internal use, it gets the [data retention exemption](#limits-of-the-data-retention-exemption).

To check, [send a request](../../build-with-claude/working-with-messages.md) to a supported Covered Model from a Legacy ZDR workspace in an internal use organization. With the exemption, the request succeeds. Without it, the request fails with a [data retention error](../api-and-data-retention.md#model-specific-data-retention-requirements). A model that the exemption doesn’t support fails the same way.
