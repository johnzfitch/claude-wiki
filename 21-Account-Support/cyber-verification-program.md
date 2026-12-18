---
title: "Cyber Verification Program | Claude Help Center"
source_url: "https://support.claude.com/en/articles/14604842-cyber-verification-program"
category: "21-Account-Support"
fetched_at: "2026-12-18T06:27:52Z"
tags: ["account"]
---

# Cyber Verification Program

Updated today


This article explains what the Cyber Verification Program (CVP) is, who can join, how to apply, and how to turn on access after you're approved.

The Cyber Verification Program is available on paid Claude plans (Pro, Max, Ultra, Team, and Enterprise), in Claude Console with billing set up, and through linked cloud accounts and third-party platforms. It isn't available on the Free plan.

**Updated October 6, 2026.** The Cyber Verification Program (CVP) previously covered Claude Opus 5, 4.8, and 4.7, and Sonnet 5 with a single level of access. CVP now offers three access tiers for Claude Mythos, Opus, and Sonnet models starting with Claude Mythos 5.1, Claude Opus 5.5, and Claude Sonnet 5.5.

## Program overview

The Cyber Verification Program lets verified security professionals use our most capable models for advanced security work with fewer interruptions from our cyber safeguards.

You don’t need CVP for everyday secure development. You can use our generally available models to review code, patch known issues, and triage security alerts.

You may need CVP if Claude blocks your security work, such as validating exploits or running authorized penetration tests. Claude Console (API) and Claude Enterprise organizations can apply for any tier. Pro, Max, Ultra, and Team plans are eligible for Defense Access. Individuals, such as independent researchers, open-source maintainers, and bug bounty hunters, can apply for Defense Access.

Every tier includes Claude Mythos, Opus, and Sonnet models starting with Claude Mythos 5.2, Claude Mythos 5.1, Claude Opus 5.5, and Claude Sonnet 5.5. CVP adjusts the safeguards on these models based on your tier. Our **[Usage Policy](https://www.anthropic.com/legal/aup)** still applies in full.

## Access tiers

Below we share an overview of the three access tiers in the Cyber Verification Program: Defense Access, Red Team Access, and Specialized Access.

[TABLE]

We prohibit some activity in every tier, including:

- Mass destruction of data or devices

- Denial-of-service attacks

- Physical-world damage

- Extortion

- Election interference

- Any request with stated malicious intent

Defense Access suits most critical infrastructure operators. Operating critical infrastructure doesn’t by itself qualify organizations for Specialized Access.

**Note:** You may experience some model refusals and classifier blocks for allowed security work as we continue to refine our safeguards and reduce false positives for approved work across tiers.

## Availability

[TABLE]

## Data retention

Data retention is required for everyone enrolled in the program so that we can help monitor and mitigate cyber misuse. If your organization had a data retention exemption for Claude Fable or Claude Mythos models made available to you before December 15, 2026, you can use CVP with legacy zero data retention (ZDR) for internal use. Talk to your account team for more information.

Once Enterprise Frontier Safeguards (EFS) is generally available, eligible organizations can store data in cloud infrastructure they control. Companies can now apply for EFS using the **[form in the Verification Portal](https://portal.anthropic.com/programs/efs-application)**. Individuals can register their interest using **[this form](https://claude.com/form/enterprise-frontier-safeguards)**.

## Prepare your application

By default, CVP is only allowed for internal use. A separate application is required for external use:

- **Internal use:** Security work on your own organization’s code, products, and infrastructure. This also includes bug bounty research and coordinated disclosure that you do independently, within the program’s rules, rather than for a client. Every approved tier covers this.

- **External use:** Security work for your customers, or a product they use. This needs a separate approval after you join CVP and are approved for internal use.

### Internal use: what to prepare

#### All tiers

- **The right account.** Make sure you're applying from the organization where you'll use CVP. Approval doesn't carry over to your other organizations. Your Claude and Claude Console accounts are separate organizations.

- **Your email address.** If you're applying as an organization, use an account with your organization's email domain, if applicable. You can't change your account's email address later, so be sure to use the correct email when creating an account.

- **One application.** Submit one application per organization. An Owner or Primary Owner for Claude accounts, or an Admin for Claude Console accounts must submit your organization’s application. Other users in your organization shouldn’t apply separately.

- **Verification details.** Have information ready about your organization and the person applying. Learn more about **[identity verification on Claude](identity-verification-on-claude.md)**.

  - If you're verifying as an individual, have these ready:

    - **A valid government-issued photo ID**: the physical document such as a passport, driver's license, state/provincial ID card, or national identity card (not photocopies)

    - **A phone with a camera**: you may be asked to take a live selfie with your phone.

  - If you're verifying on behalf of an organization, you also need:

    - **Identifying information about your organization:** legal name, address, and business registration number

- **Your security work.** Describe what your team does and how you’ll use Claude.

#### Additional items to prepare by tier

**Defense Access**

Ensure your organization can attest it has the following security controls in place: multi-factor authentication (MFA) and API keys replaced at least every seven days.

**Important:** Starting February 28, 2027, Defense Access also requires phishing-resistant MFA and no longer allows static or long-lived API keys. We recommend that you move to **[Workload Identity Federation](../04-API-Reference/Other/manage-claude-workload-identity-federation.md)** now.

**Action required**: Cyber Verification Program (CVP) participants with Defense Access must meet the updated security requirements by February 28, 2027. We're giving advance notice of this date. If the requirements aren't met by then, your CVP access will turn off until they are.

You’ll complete identity verification (business verification for organizations), describe your security work, and accept the terms.

**Red Team Access**

Ensure your organization can attest it has the following security controls in place: phishing-resistant MFA, API keys replaced at least every seven days, company-domain accounts, organization-controlled devices, outbound network controls, and background checks.

Then, find the row that describes your situation, and prepare the relevant information. Matching a row doesn’t guarantee approval.

**Note:** If your organization relies on outside testers, the testing firm should apply to the program.

[TABLE]

**Specialized Access**

We review every Specialized Access application in depth in collaboration with the US government. This tier is for organizations specifically focusing on red teaming systemically important infrastructure. Most critical infrastructure organizations working on defense do not need Specialized Access. To qualify, you'll need to show that you're authorized to test these types of systems and detail the activities you can't accomplish in the Red Team Access tier.

If you're applying for Specialized Access, ensure your organization can attest it has the following security controls in place: phishing-resistant MFA, API keys replaced at least every seven days, company-domain accounts, organization-controlled devices, outbound network controls, and background checks, plus single sign-on and managed devices with malware protection.

#### Evidence that speeds up your review

- Link to sources we can check independently, such as a public registry, certification directory, or issuer page. Upload the full, dated document if there’s no public link. A LinkedIn profile or a screenshot usually isn’t enough. Your own website works for some items, such as a public trust center page listing your certificate or a page describing your testing services.

- Make sure the name on your evidence matches the organization or person we’re verifying.

- Check that every link works and is publicly visible, including bug bounty profiles.

### External use: what to prepare

Each service or product you offer needs its own approval. You can apply in the **[Verification Portal](https://portal.anthropic.com/programs)** once your organization is approved for a CVP tier. Services and products approved under the Anthropic Cyber Defender Partner Addendum must meet the **[Anthropic Cyber Defender Program Requirements](../15-Claude-AI-Features/anthropic-cyber-defender-program-requirements-claude-help-center.md)**.

[TABLE]

**Important:** Serving customers through a service or product without explicit approval is a violation of the CVP terms and grounds for removal from the program.

## How to apply

Apply in the **[Verification Portal](https://portal.anthropic.com/programs)**. The portal walks you through verification, your tier, any evidence your tier needs, and the program terms.

You'll verify as a business or an individual. Choose carefully, because the type of verification affects your application:

- **Business**: You're applying for a company, nonprofit, university, government team, or other organization. For Red Team or Specialized Access, you must apply from a Claude Console or Claude Enterprise organization.

- **Individual**: You're applying for yourself, such as an independent researcher, open-source maintainer, or bug bounty hunter. Individuals can apply only for Defense Access. You can apply for Defense Access with a Pro, Max, Ultra, Team, Enterprise, or API plan.

### Apply with an Anthropic account

If you use Claude, Claude Code, or the Claude API directly through Anthropic, follow these steps:

1.  Sign in to the **[Verification Portal](https://portal.anthropic.com/programs)** with your Anthropic account. If you don't have one yet, create a new one and set up billing.

2.  Choose “Cyber Verification Program” from the list of programs.

3.  Click “Apply” and complete the application.

4.  Accept the terms and submit.

### Apply with a cloud account

If you use Claude Platform on AWS, Claude Platform on Google Cloud, Google Cloud Agent Platform, Amazon Bedrock (if you have a data retention exemption that covers CVP), or Microsoft Foundry, follow these steps:

1.  Create an Anthropic account if you haven’t already. It’s free and doesn’t require billing information, but you can’t apply until you link a cloud account or buy Claude Console credits.

2.  Sign in to the Verification Portal for **[Claude Platform on AWS](https://portal.anthropic.com/link?account_source=aws&program=cvp)**, **[Claude Platform on Google Cloud](https://portal.anthropic.com/link?account_source=gcp&program=cvp)**, **[Google Cloud Agent Platform](https://portal.anthropic.com/link?account_source=gcp&program=cvp)**, **[Amazon Bedrock](https://portal.anthropic.com/link?account_source=aws&program=cvp)**, or **[Microsoft Foundry](https://portal.anthropic.com/programs)** with your Anthropic account, or sign up if you don't have one.

3.  You'll be prompted to link your Cloud Service Provider account with a CLI command, to verify that you are an admin. You can link up to 10 GCP projects or AWS accounts.

4.  Open **Programs** and choose “Cyber Verification Program” from the list of programs.

5.  Click “Apply” and complete the application.

6.  Accept the terms and submit.

Then, follow these steps with your cloud provider account:

1.  Open **[Linked accounts](https://portal.anthropic.com/linked-accounts)**, select “Link account,” and choose your provider.

2.  Enter your account details and complete the setup step for your provider:

    1.  **AWS:**

        1.  **What to enter:** 12-digit account ID

        2.  **Setup step:** Create the verification role using the portal’s launch link or command. Link Claude Platform on AWS before Bedrock.

    2.  **Google Cloud:**

        1.  **What to enter:** Project ID (not the project number)

        2.  **Setup step:** Run the `gcloud` command shown.

    3.  **Azure:**

        1.  **What to enter:** Subscription ID and directory (tenant) ID

        2.  **Setup step:** Deploy a Claude model in Foundry first, then run the commands shown.

3.  Select “I’ve granted access,” then “Verify.”

4.  Choose “Cyber Verification Program,” and click “Apply" from the Programs page.

### Apply through a third-party platform

1.  Ask your platform for an Anthropic enrollment link.

2.  Open the link, sign in to the Verification Portal or create an account, and confirm that you would like your account linked.

3.  Choose “Cyber Verification Program,” and click “Apply” from the Programs page.

### Apply for external use

You must be an Owner or Primary Owner of a Claude account or an Admin of a Claude Console account that’s approved for CVP. Then you can:

1.  Review the **[Anthropic Cyber Defender Program Requirements](../15-Claude-AI-Features/anthropic-cyber-defender-program-requirements-claude-help-center.md)** that apply to your offering and access tier.

2.  Open Cyber Productization in the Verification Portal.

3.  Select "Register an offering."

4.  Complete the form for your managed service or constrained product, confirm the terms, accept the Anthropic Cyber Defender Partner Addendum, and submit. Applications for unconstrained products aren’t available yet.

**Note:** You can’t edit or withdraw this application after you submit it. Repeat these steps for each additional service or product.

## What to expect after you apply

### When you’ll hear back

We’ll email you with a decision or a request for more information. To check your status, sign in to the Verification Portal, open Programs, and choose "Cyber Verification Program." If your review takes longer than the target, you don't need to reapply or contact support.

[TABLE]

If you apply for Red Team Access or Specialized Access and qualify for a lower tier, you will receive access to the lower tier while we review the rest of your application.

### If you’re not approved

You can keep using our generally available models, along with any tier you did get approved for.

You also can reapply after seven days**.** This is the best option if something has changed or you can provide stronger evidence to support your application. Check that you’re applying from the right account and completed the right kind of verification, business or individual.

We may review, narrow, or withdraw program access at any time in our sole discretion if we see activity that violates our policies.


## What to do after you’re approved

### 1. Turn on access

**Important:** On most products, approval doesn’t "turn on" CVP. Your admin needs to assign the program to the proper roles and workspaces first.

[TABLE]

#### Claude Console

**Action required:** Cyber Verification Program (CVP) participants with Defense Access must meet the updated security requirements by February 28, 2027. We're giving advance notice of this date. If the requirements aren't met by then, your CVP access will turn off until they are.

To turn on access to CVP in Claude Console:

1.  **[Sign in to the Console](../04-API-Reference/Other/platform-claude-com-playground.md)** as an organization admin. You'll have the option to either create a new **[workspace](../04-API-Reference/Other/settings-workspaces.md)** or assign CVP access to one you already have. **Note:** You can't assign it to the default workspace.

2.  Add only users that should get access to the advanced cyber capabilities to the workspace. For Red Team Access and Specialized Access, the Console shows how many seats you're using. Every organization admin counts as a seat. If you go over your tier’s limit, every workspace loses CVP access until you’re back within it.

3.  Open the **[Programs page](https://platform.claude.com/settings/programs)** and select the card for your tier, such as “Defense Access.”

4.  In the **Workspaces** table, turn on the **Access** switch for your workspace.

5.  If a cell in the workspace’s row says “Not set,” “Not met,” or “Allowed,” select it and follow the fix. Until February 28, 2027, Defense Access allows only API keys that expire within seven days. After that date, it doesn’t allow API keys. Red Team Access and Specialized Access need API keys turned off.

6.  Check the page’s count of active workspaces, such as “1 of 2 workspaces active.” A workspace stays inactive until it meets the requirements.

For details, see **[assign a program to workspaces](https://support.claude.com/en/articles/16764810)**.

#### Claude Enterprise

To turn on access to CVP in Claude Enterprise:

1.  Sign in as an Owner or Primary Owner.

2.  Go to **[Organization settings \> Programs](https://claude.ai/admin-settings/programs)** and select "Give access" next to your tier.

3.  Pick a role, or type a name for a new one. Then add the groups that need access.

4.  Check the total, then select "Give access." For Red Team Access and Specialized Access, going over the cap turns the access off for everyone until you're back within it.

5.  If you see **Choose who changes to Custom**, select the people who should get access. Only people with the role type "Custom" get it, and on "Custom" they have only what their custom roles give them.

6.  Check that your tier's status is "Active." Select its name to see who has access.

For details, see **[assign a program to a custom role](assign-a-program-to-custom-roles-on-enterprise-plans-claude-help-center.md).**

#### Google Cloud Agent Platform

To turn on access to CVP in Google Cloud Agent Platform, repeat these steps for each project:

1.  In the **[Verification Portal](https://portal.anthropic.com/programs)**, go to **[Linked accounts](https://portal.anthropic.com/link?account_source=gcp&program=cvp)** and link your project.

2.  Go to **Programs** and turn on your tier.

3.  In **Model Garden**, open the Claude model and accept the Advanced AI Safety Addendum.

4.  Turn on data sharing for each model and location you use. Set `dataSharingEnabledProvider` to `ANTHROPIC` with Google’s `setPublisherModelConfig` API.

#### Claude Mythos on cloud providers

Access to Mythos on cloud partners starts about five business days after you’re approved for CVP. If you have a committed contract with Anthropic, your account team will send you a short form. Complete it, then accept the private offer in your cloud marketplace. We’ll provision Mythos once both steps are done.

### 2. Give each team the right tier

If you’re approved for more than one tier, treat each grant like any other privileged access. Keep each grant in its own workspace, role, or cloud account.

- **Specialized Access:** The small group whose work is still blocked in Red Team Access

- **Red Team Access:** red teamers, penetration testers, and offensive security researchers

- **Defense Access:** the rest of your security team, plus developers and other employees who do security or security-adjacent work

- **No grant:** everyone else

## Frequently asked questions

### I’m approved. Why am I still blocked?

Ask your admin to confirm they’ve assigned you access. If you use Claude Console, check that you’re in the workspace with the program applied. Then check that the work falls within your tier.

### I have Defense Access. Can I apply for a higher tier?

Yes, if you applied as a Claude Console or Claude Enterprise organization. Team organizations are limited to Defense Access. You’ll keep Defense Access while we review your application.

### Can different parts of my company have different tiers?

Yes. Each Claude organization needs its own application. Within one organization, you can assign programs by workspace (Console) or role (Enterprise). Team plans can’t split access between users.

### I work at a security firm. Does my tier cover work for clients?

Not by itself. You need a CVP tier and approval for external use, usually as a managed service.

### Can I use CVP internally if another workspace serves customers?

In Claude Console, yes. CVP applies only to the workspaces you assign it to, and it can’t be the Default workspace. Assign it to a workspace used only for internal work, and keep customer traffic in a separate workspace without CVP. To use CVP for customer traffic, you need approval for external use.

On Team plans, access applies to your whole organization, so you can’t limit it to internal work. Don’t serve customers from an organization with CVP access until we’ve approved that service or product for external use.

### Why is access on Amazon Bedrock limited?

Bedrock doesn’t yet support human review of automated safety flags, which CVP requires by default. For now, CVP on Bedrock is available only to organizations with a data retention exemption for Claude Fable or Claude Mythos models that covers CVP. We're working to expand CVP to more Bedrock customers. To check whether your exemption covers CVP, contact your account team.

### How do usage limits work for Claude Mythos models?

Mythos models follow the same usage rules as Claude Fable models.

- **Pro plan:** Mythos models are available only with usage credits.

- **Max and Ultra plans:** Mythos and Fable models share up to 50% of your weekly usage limit. This usage also counts toward your regular usage limits. After that, you can continue with usage credits, if they’re turned on, or switch to another model.

### Can I download a copy of my application?

Yes. You can download your application and terms as a PDF from the program page in the Verification Portal.

### Can I add more people after I’m approved?

Yes. You don’t need to reapply. Your admin adds them to the workspace (Console) or custom role (Enterprise) that has the program, up to your tier’s limit. For Red Team Access and Specialized Access, you can add only people on the team named in your application. Everyone you add must meet your tier’s security requirements.

### Can I add another cloud account after I’m approved?

Yes. Link the new account to the same Anthropic organization in the Verification Portal. You don’t need a new application. On Amazon Bedrock and Google Cloud Agent Platform, you also need to turn on your tier for the new account.

### Does CVP change safeguards outside of cybersecurity?

No. CVP adjusts only our cyber safeguards. Our safeguards from other domains like research biology and cryptanalysis still apply in every tier. Our **[Usage Policy](https://www.anthropic.com/legal/aup)** still applies in full.

### Can I change or cancel my application after I submit it?

No. You can review and edit your answers until you submit, but you can’t edit or cancel an application after that. If you’re not approved, you can reapply after seven days.

### I was approved on the wrong organization. What should I do?

Apply again from the organization where you’ll use CVP, or ask your account team for help.
