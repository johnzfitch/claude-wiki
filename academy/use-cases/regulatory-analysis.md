---
title: "Regulatory and compliance"
source_url: https://academy.claude.com/use-cases/regulatory-analysis
description: "What changed, what applies to you, what to do by when."
---

# Regulatory and compliance

## Set up

### Try a plugin

The Regulatory Legal plugin ships with `/policy-diff` and other regulatory-change skills as a starting point, already structured to read a new rule against your current policies and pull out which ones it touches and where the gaps are. It's one of twelve practice-area plugins for legal teams. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Regulatory Legal](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fclaude-for-legal&plugin=regulatory-legal):** Watches regulatory feeds, diffs new rules against your policy library, tracks comment deadlines and open gaps, and writes the digest your team reads Monday morning.

- **`/policy-diff`:** Diff a specific regulatory change against the indexed policy library.
- **`/reg-feed-watcher`:** Check regulatory feeds now and report what’s new since the last check, filtered by your materiality threshold.
- **`/cold-start-interview`:** Cold-start interview — builds your watchlist, indexes the policy library, and learns your materiality threshold so the monitor surfaces signal instead of noise.

*[The first 3 of 8 skills]*

> **First run**
>
> Regulatory Legal comes from Anthropic's Legal marketplace, which has to be added once under **Browse Anthropic sources**. On a Team or Enterprise plan an admin does that from the organization's plugin settings (it then shows up for everyone); on an individual plan you can do it yourself. If **Add** doesn't take you straight to the plugin, that's usually the missing step. Once you've added Regulatory Legal, run `/cold-start-interview`: the full pass (ten-plus minutes, pointed at the policies in your working folder) is what indexes your policy library for `/policy-diff` to read against — the two-minute quick start gets you going on sensible defaults but skips that index. Every other skill reads from that setup.

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp)
- [Microsoft 365](https://claude.ai/desktop/directory/microsoft-365)
- **[CoCounsel Legal (Thomson Reuters)](https://claude.ai/desktop/directory/cocounsel-legal):** Ground the applicability brief in authoritative content with citations you can verify.

### Set the working folder

Put the regulation PDF, your product descriptions, and your current policies in one folder on your machine, then in the Claude desktop app choose [**Add folder**](../tutorials/navigating-the-claude-desktop-app.md#folders) and select it. [Save it as a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) so your product context, instructions, and memory stay attached for the next rule that drops — Claude reads from the folder and writes the applicability brief and action table back to it.

> **Just want to try it once first?** Skip the project — choose **Add folder** for a one-off folder and jump to the prompt below.

- Regulatory / EU-AI-Act
- eu-ai-act-final-text.pdf Apr 22, 2026 4.1 MB
- product-descriptions.docx Mar 3, 2026 88 KB
- current-privacy-and-ai-policies.pdf Jan 12, 2026 612 KB

In Cowork’s chat bar: Regulatory / EU-AI-Act

## The prompt

### Copy this into Claude

> Read this regulation against our product descriptions and current policies. Draft the compliance brief: what changed from the prior rule, which provisions apply to us and why, and for each what we need to do and by when. Save it to the folder for product and compliance leads.

### Why this works

- *Prompt:* **Compare against your own documents.** "Against our product descriptions and current policies" turns a 400-page rule into an applicability call, so the brief talks about your products by name, not the regulation in the abstract.
- *Prompt:* **Ask for what's changed since last time.** "What changed from the prior rule" skips the parts you already comply with and puts the new obligations at the top of the brief.
- *Prompt:* **Pair each action with a deadline.** "What we need to do and by when" makes every applicable provision land as an owner-ready task with a deadline, not a paragraph of analysis.
- *Source:* **Let the working folder supply context.** The regulation, your product descriptions, and your policies sit in the working folder, so the brief is written against what you actually ship and the action table is saved next to the source text.

### Get a better draft

- *Practice:* **Add an example to match.** Drop a past applicability brief you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag any provision where you're not sure it applies to us" so you know which applicability calls to check first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as your jurisdictions and your memo format, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /applicability-brief.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it on every new regulation

When a final rule drops, the applicability brief should already be drafting. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/applicability-brief` runs each weekday on any new regulation you add to a watch folder. Create it as Regulatory/Watch, next to EU-AI-Act, and give Claude access to Regulatory.

> Set up a scheduled task for weekdays at 9am: check Regulatory/Watch for any new file, run /applicability-brief on it against our product descriptions and policies in Regulatory/EU-AI-Act, and write the applicability brief and action table to a subfolder named for the regulation. Skip any file that already has a brief, and never overwrite an existing file. Tell me which files you skipped.

> **Scheduled task:** Active
>
> New-regulation applicability brief
>
> Runs `/applicability-brief` on every new file in Regulatory/Watch and writes the brief and action table to a subfolder named for the regulation.
>
> Every **Weekdays at 9am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/applicability-brief` skill now carries your jurisdictions and your memo format. Share it so product, privacy, and compliance all read the same brief, and the action table follows the same structure every time a rule drops.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/applicability-brief`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your jurisdictions and memo format baked in, so they don't have to build it again; each teammate who uses the plugin still runs `/cold-start-interview` the first time, pointed at the same policy library, because the plugin keeps its index per person.

## Going forward

### Now set up in Claude

**Your plugins:** Regulatory Legal plugin

**Your tools:** Google Drive Microsoft 365

**Your folder:** Regulatory

New regulations are read against your own products and policies, with a specific action and deadline for each provision that applies — ready to assign instead of research.
