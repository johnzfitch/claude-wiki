---
title: "Vendor risk review"
source_url: https://academy.claude.com/use-cases/vendor-risk-review
description: "Go/no-go on the vendor with required mitigations."
---

# Vendor risk review

## Set up

### Try a plugin

The Operations plugin ships with `/risk-assessment` and other operations skills as a starting point. `/risk-assessment` scores each risk by likelihood and impact and lists mitigations with owners. If your admin manages plugins and this plugin isn't available yet, skip this step. The prompt below works without it.

**[Operations](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=operations):** Optimize business operations — vendor management, process documentation, change management, capacity planning, and compliance tracking. Keep your organization running efficiently.

- **`/risk-assessment`:** Identify, assess, and mitigate operational risks.
- **`/vendor-review`:** Evaluate a vendor — cost analysis, risk assessment, and recommendation.

*[The first 2 of 9 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp)
- [Microsoft 365](https://claude.ai/desktop/directory/microsoft-365)
- [Box](https://claude.ai/desktop/directory/box)
- **[Ironclad](https://claude.ai/desktop/directory/ironclad) (optional):** If your executed contracts live in Ironclad, connect it so Claude can match the vendor's MSA and DPA to the signed record.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (the vendor's SOC 2, their questionnaire responses, the DPA and MSA, your risk framework) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from it and writes the scored memo and mitigation list back to it. If you run vendor reviews regularly, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so your framework, instructions, and memory stay attached.

- Vendors / Northwind / risk-review
- northwind-soc2-type2.pdf Apr 20, 2026 2.4 MB
- security-questionnaire.xlsx Apr 18, 2026 96 KB
- northwind-dpa-and-msa.docx Apr 18, 2026 312 KB
- vendor-risk-framework.pdf Jan 9, 2026 184 KB

In Cowork’s chat bar: Vendors / Northwind / risk-review

## The prompt

### Copy this into Claude

> Score this vendor's SOC 2, security questionnaire, DPA, and MSA against our risk framework. Write the review memo with a clear go or no-go and the required mitigations with owners. Cite the source document and section for every finding.

### Why this works

- *Source:* **List the sources to read together.** "SOC 2, questionnaire, DPA, and MSA" tells Claude to cross-read security evidence and contract terms together, so a control gap and a missing contract clause show up as one finding, not two reviews.
- *Source:* **Use your own risk criteria.** "Against our risk framework" points the scoring at the document in the folder, so the tier and the go/no-go reflect your thresholds for data sensitivity and access.
- *Prompt:* **Ask for a go or no-go recommendation.** "Clear go or no-go" plus "required mitigations with owners" makes the memo something procurement can act on, not a list of observations someone still has to interpret.
- *Prompt:* **Citations make it auditable.** "Cite the source document and section" means every finding traces back to a page in the SOC 2 or a clause in the DPA, so security and legal can verify without re-reading the packet.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as your deal-breaker controls and your memo format, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /vendor-risk.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it on every new vendor

Give Claude access to your whole Vendors folder, so it can see each vendor you add. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/vendor-risk` runs every weekday morning on any new risk-review folder under Vendors.

> Set up a scheduled task for weekdays at 9am: check Vendors for any new risk-review folder, run /vendor-risk against the docs inside, and write the scored memo and mitigation list to that folder.

> **Scheduled task:** Active
>
> Vendor risk first pass
>
> Runs `/vendor-risk` on every new risk-review folder under Vendors and writes the scored memo and mitigation list back to it.
>
> Every **weekday at 9am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/vendor-risk` skill now carries your risk tiers, your deal-breaker controls, and your memo format. Share it so procurement, security, and legal score every vendor the same way and the approval chain reads a consistent memo no matter who ran the review.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/vendor-risk`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. Your teammates get the skill with your framework and thresholds baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your plugins:** Operations plugin

**Your tools:** Google Drive Microsoft 365 Box Ironclad

**Your folder:** Vendors

Each vendor is scored against your framework with a recommendation, required mitigations, and a source citation for every finding — ready for a decision instead of another read-through.
