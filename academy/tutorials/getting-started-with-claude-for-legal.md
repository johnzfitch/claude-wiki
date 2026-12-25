---
title: "Getting started with Claude for legal"
source_url: https://academy.claude.com/tutorials/getting-started-with-claude-for-legal
description: "What Claude can do for legal teams, how to set it up with your playbook and tools, and how to try a first task with your team."
---

# Getting started with Claude for legal

Legal work depends on close reading and consistent positions, and the decision belongs to a lawyer. A large share of what reaches a legal team is routine, and it still takes time to read carefully.

Claude can do the first read. Working from your own playbook and documents, it can quote the text behind each finding and say when it finds nothing on a point, so more of your time can go to the questions that need judgment. With your playbook in place, you can run a review with your team and give the other reviewers the same process.

## What Claude can do in your legal work

After you give Claude access to your legal tools and work, it can help you create:

- **First reviews against your own positions:** such as an NDA, a vendor agreement, or a policy draft, with each clause quoted.
- **Reviews your team can question and correct:** the deal owner can ask a question in a comment, and you can have Claude make the change.
- **Work that follows your playbook:** a project can hold your files and instructions, such as standard positions and fallback clauses.
- **Routine reviews, saved for next time:** such as a first review of an NDA or a vendor agreement, saved as a skill your team can run.

## 1. Get set up once

After setup, chats in your legal project start from your playbook, without you pasting anything in.

### Connect Microsoft 365, iManage, or Ironclad

A connector gives Claude access to a tool your team already uses, such as your document system. Claude can then find and read the agreements it needs, so you don’t have to download and upload them first.

- **Add connectors:** connect your document system first, then the place where your signed agreements are stored.
- **Permissions:** in each connected tool, Claude works through your account, so it has the same access you do.
- **Approvals:** depending on your permission setting, Claude asks for your approval before an action such as sending a document for signature.

The [Claude for legal collection](https://claude.ai/directory/featured/claude-for-legal) lists more, including NetDocuments.

- **[Microsoft 365](https://claude.ai/directory/microsoft-365):** Agreements and memos in SharePoint or OneDrive.
- **[iManage](https://claude.ai/directory/imanage):** The same documents, if your team files them by matter in iManage.
- **[Ironclad](https://claude.ai/directory/ironclad):** Signed agreements, so Claude can find the NDA you already have with a company.
- **[Docusign](https://claude.ai/directory/docusign):** Agreements your team has sent or signed in Docusign.

### Put your playbook in a project

A project keeps the files and instructions you reuse in one place, and each chat you start there uses them. The example below is a project for your NDA playbook. You could also make one for another agreement type, a single matter, or a policy area such as privacy.

1. Open [**Projects**](https://claude.ai/projects) and click **New project**.
2. Name the project. If you see a **Project coordinator** switch, make sure it’s off so you can share the project with your team. Then click **Create project**.
3. Add your own versions of the files shown below, or the closest files you have. Copy the instructions below into your project’s instructions, and change the details to match your team.
4. From now on, start new chats about NDA reviews in this project.

On Team and Enterprise plans, [share the project](../../help/team-features/manage-project-visibility-and-sharing.md) with the other reviewers so the team works from the same files. Keep **Can edit** for the people who maintain the playbook, because editors can also change who has access. Everyone you share it with can open its files, so leave counterparty drafts out of them and attach each one to a chat. Under Anthropic’s commercial terms, customer content on those plans is [not used to train its models by default](../../help/privacy-legal/legal-work-privilege-confidentiality.md).

NDA playbook

- Instructions

  We sign as the receiving party unless I say otherwise. Review only against the positions in nda-playbook-v3.docx, and read the whole agreement, schedules included, before you report anything.

  If the agreement refers to a document you can’t open, name it. Do not state a legal conclusion the playbook doesn’t support.

- Files 3 files
  - nda-playbook-v3.docx
  - form-nda.docx
  - fallback-clauses.docx

### Add the Legal plugin

NDA triage and contract review are already written as skills in the Legal plugin. A skill teaches Claude to do one task your team’s way. Once you’ve added it, you can use these skills in any chat by typing / and the skill’s name. You can also [customize the plugin](how-to-customize-plugins-in-cowork.md) so its skills follow your team’s process.

**[Legal](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=legal):** Speed up contract review, NDA triage, and compliance workflows for in-house legal teams. Draft legal briefs, organize precedent research, and manage institutional knowledge.

- **`/triage-nda`:** Rapidly triage an incoming NDA and classify it as GREEN (likely standard), YELLOW (counsel review), or RED (full legal review).
- **`/review-contract`:** Review a contract against your organization’s negotiation playbook: flag deviations, generate redlines, provide business impact analysis.

*[The first 2 of 9 skills]*

### Add Claude for Word

Your edits go back to the counterparty as tracked changes in a Word file. Claude for Word works in the open document. In tracked changes mode, each edit is a revision you can accept or reject in Word’s native review pane.

**[Claude for Word](../../product/claude-for-microsoft-365.md):** On all paid plans, from the Claude for Microsoft 365 listing on Microsoft AppSource

> **On Team and Enterprise plans**
>
> Your admin chooses which connectors and plugins members can add, and can turn off features such as skills or sharing. If something on this page is missing for you, ask your admin first. The review doc below needs only your project files and the draft, so you can start while you wait.

## 2. Try it on a real task

In your NDA playbook project, with your tools connected and your playbook added, Claude has the context it needs to work on your legal tasks.

A good first task can draw on these sources and be something you can easily check. For instance, when a counterparty sends an NDA, you may need to review it against your positions and send back a redline. Choose an NDA you negotiated recently, so you can compare the result with your own redline. Try asking for:

- **A review doc:** your team, such as the deal owner, reads the recommendation and asks questions in comments.
- **A redline in Word:** once you agree with the findings, open the counterparty’s draft in Word and ask for the edits there.

In the project, start a chat, attach the counterparty’s draft, and send a message like this one.

**Review doc**

> **The form, and the recommendation first**
>
> Review the attached counterparty NDA against the playbook in this project. Write the review as a doc the deal owner can ask questions in. Start it with a recommendation: sign as is, sign with changes, or escalate.
>
> **A quote and a section number to check**
>
> For each playbook position, cite the clause by quoting it with its section number, say whether the draft meets our position, and rate the risk high, medium, or low. Where it deviates, give our fallback wording and one plain-English line on what the clause means for the deal team.
>
> **What Claude could not find or decide**
>
> Where no clause addresses a position, write “no clause found” and name the sections you read. List what needs a lawyer’s decision. End with your sources and the assumptions you made.

*[Interactive exercise: An NDA review as a Claude doc]*

**Redline in Word**

> **Before you open a counterparty’s file**
>
> Anthropic’s documentation says to [only use Claude for Word with trusted documents](../../claude-apps/office-agents/word.md#prompt-injection-risk). Documents from external sources, such as counterparty files, can contain hidden instructions. Review each confirmation carefully, and review tracked changes before accepting them.

Change the section numbers and terms to match your own review, and paste your fallback wording at the end of the message.

> Apply our fallback positions in tracked changes mode. §2.1: three years. §7: twelve months, only people we met through the deal, public job postings excluded. Leave the other clauses as drafted.

Anthropic doesn’t recommend Claude for Word for counterparty sends without human review, so accept or reject each change yourself before the file leaves your team.

*[Interactive exercise: The redline in Word, with the Claude for Word panel]*

### Read and evaluate the review

Once Claude gives you a result, read and evaluate it before you use or share it. Ask Claude to cite its sources, so you can trace each point. Ask it to state its assumptions, so you can see where context may be missing. The message above asks for both.

Check the result in this order:

1. Find each quoted clause in the draft, and confirm the wording and the section number.
2. Where the review says “no clause found,” search the draft yourself.
3. Compare the findings with your own redline from that negotiation.

When something is wrong, tell Claude in the same chat and ask it to correct the review.

Anthropic’s [AI Fluency course](https://academy.claude.com/courses/ai-fluency-framework-foundations) calls this kind of evaluation discernment. Where the playbook is silent, the position is yours to set.

### Share the review with your team

Using Claude Docs, you can share the review and edit it with your team directly in Claude. Other people can’t open the doc until you share it.

Click **Share** and give others edit access, such as the deal owner. To ask about a situation the review didn’t cover, they can select the text, click **Comment**, uncheck **Send to Claude**, and post a question for you. When the review needs a change, reply in the thread with **Send to Claude** checked and say what to change. Claude can then make the edit in the doc.

*[Interactive exercise: A deal owner asks a question, you answer, and Claude updates the review]*

The examples on this page use fictional companies, people, and figures.

## 3. Keep what worked for next time

Save the review as a skill, then share it with your team.

### Save the review as a skill

Skills encode workflows, so you can run similar tasks in the future using the same process. In this case, say you’ve reviewed an NDA against your playbook, and you followed up with Claude to adjust or correct the review to your standards. You can save that process as a skill, so Claude can apply the same steps to the next NDA.

The plugin’s /triage-nda sorts an NDA by how much review it needs. Your own skill runs your playbook’s steps.

1. In the same chat, send a message like this one. It turns your conversation into a repeatable skill called nda-first-review.
2. Save the skill when Claude finishes. If skills are off for you, keep your first message and reuse it instead.
3. Test it once. In a new chat in the project, attach the same NDA, type /nda-first-review, and compare the two reviews.
4. For the next NDA, do the same with the new draft.

> Save the way you did this review as a skill named nda-first-review, so any reviewer on my team can run it on a new NDA. Keep every step and its order. The skill must never send, sign, or forward anything.

**/nda-first-review:** Review an inbound NDA against the team playbook.

1. Read the whole agreement, schedules included, as the receiving party.
2. For each playbook position, quote the clause with its section number, say whether it meets the position, and rate the risk.
3. For a deviation, give the fallback wording and one plain-English line for the deal team. For a gap, write “no clause found” and name the sections read.
4. Start with a recommendation, list what needs a lawyer’s decision, and end with sources and assumptions.
5. Create the review as a doc. Do not send, sign, or forward anything.

### Share the skill with your team

A skill packages your process, so others can run it on their own NDAs and get reviews in the same format. On Team and Enterprise plans, unless skill sharing is off for your organization, [share it](../../help/features/use-skills-in-claude.md) with the other reviewers. Shared skills are view-only, so each reviewer who has the skill turned on and types /nda-first-review runs the steps you wrote.

## 4. Where to go next

- [**Finish a draft with Claude for Word**](claude-word-turn-draft-finished-document.md): a video tutorial.
- [**Review a longer contract clause by clause**](../use-cases/contract-playbook-review.md): the same method on an MSA, with a rationale for each redline.
- [**Answer a question about a past decision**](claude-cowork-legal-question-briefing.md): a brief from your own memos that cites its sources.
