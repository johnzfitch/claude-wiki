---
title: "Find funders and report on grants with Claude for Nonprofits"
source_url: https://academy.claude.com/tutorials/fundraising-with-claude-for-nonprofits
description: "Create a map of where your records are kept and a voice guide, then follow a nonprofit as it finds funders and drafts a grant report. In each step you ask Claude for research or a first draft based on your organization's documents, then review it before you use it."
---

# Find funders and report on grants with Claude for Nonprofits

*[Video: From open call to award letter]*

**Transcript**

> This is Nadia. She runs operations at Cedar Row Youth Club. The club has no fundraising staff, so grants land on her desk. Two grant calls are open this month, and she only has time to apply for one.
>
> Claude uses the funder and grant research skill, which has it check every rule against the club's own records. Nadia has memory turned on, so Claude already knows where Cedar Row keeps its files. It pulls the budget, the board minutes, and the program overview from Google Drive. The Wrenfield call looks like a fit on all four rules. The bigger one from Pellwood needs a university partner Cedar Row doesn't have.
>
> Nadia goes with Wrenfield and asks Claude to help write the letter of inquiry. She asks for $40,000 for Learning Club, the club's after-school program. Claude uses the grant proposal writing skill. It builds on what the club has already written and never fills a gap with something that sounds right. It starts from last year's proposal in Drive and the reading result in Airtable.
>
> One number isn't in the files, though: how many children the club expects to serve next year. So Claude asks instead of just guessing. Nadia picks a rough number, and Claude writes the letter as a doc she can edit. Every answer fits inside the funder's 200-word limit. The results come from the club's own record in Airtable. Claude also lists what the funder still needs, and one document is missing. So Nadia submits the letter herself.
>
> A few months later, the award letter arrives. Nadia opens a new chat and asks what Cedar Row owes Wrenfield and when. She drags in the award letter and sends it. Claude uses the grant reporting skill, which plans what a new grant requires. Because memory is on, Claude remembers what Nadia applied for. It turns the letter into a plan: what's due and when. A signed agreement in January, then an interim report and a final report. It saves the award terms to memory too, so later chats can start from them.
>
> Nadia asks Claude to put those dates on her calendar. Claude adds them to Google Calendar and sets reminders two weeks before each deadline. Each event lists what the report has to cover.
>
> One thing is left, though: a thank-you to Sasha, the program officer at Wrenfield. Claude uses the donor and funder relations skill, which is built to write a thank-you that is warm, specific, and asks for nothing. The email thanks the Wrenfield board and says the signed agreement is on its way. Nadia reads it over and sends it herself.
>
> From the first grant call to the thank-you, Claude keeps the work moving. Less time on paperwork and more time on the mission.

The last few months of the year are a busy time for fundraising. You may have grant deadlines coming up, with your year-end appeal close behind. At many nonprofits, the person running the programs is also the one raising the money and writing every letter, proposal, and report. Claude can handle the first pass of that work:

- Finding funders that give to your cause
- Checking their eligibility requirements
- Pulling figures from past proposals into a new draft
- Choosing a story for your appeal
- Comparing your outcomes and spending with your award letter

You describe the task and share your organization's documents. Claude prepares a draft, cites its sources, and tells you what's missing. Then you review the draft before you use it.

> **Getting the plugin**
>
> The skills in the Claude for Nonprofits plugin help you do that and more. They're installed automatically on most nonprofit plans. If you don't see the plugin, ask your admin, who can [add it for your organization](../../help/team-admin/manage-plugins-for-your-organization.md). If you're not on a nonprofit plan, [check eligibility and sign up](../../product/solutions/nonprofits.md).

The tutorial below covers what to set up first, then breaks down two of the fundraising skills: finding funders who fit, and showing funders what their grant made possible. The example follows Kofi Mensah, the development director at Maple Hollow After-School Project, a fictional nonprofit with a reading program. All people, data, documents, and figures are fictional.

## Set up once

Start by having Claude create a map of where your records are kept and a voice guide for your organization's writing style. Every other skill in the plugin uses both.

> **Where Claude finds your documents**
>
> - **Connected tools:** When you connect a tool, like your shared drive, Claude can open the documents you keep there. Claude's data access mirrors yours, so it can only see what you already have access to. [Learn more about connectors](../../help/connectors/connectors-extend-claude-capabilities.md).
> - **Memory:** Memory allows Claude to use what it has saved in earlier chats to inform future ones. Turn on memory in Settings so Claude can save a data map and voice guide and use them in later chats. If you use Cowork, a task that runs only on your computer might not save to memory. [Check where your tasks run](https://support.claude.com/en/articles/15811196-what-to-expect-with-claude-cowork-in-the-cloud). [Learn more about memory](../../help/conversations/chat-search-and-memory.md).
> - **Files you attach:** If you can't reach your data through a connector, download the files and attach them to your message.
>
> If you don't see a tool or can't turn on memory, ask your admin.

### 1. A map of where your data lives

Your records are probably kept in several places: donor and gift records in a donor database, grant files on a shared drive, budgets somewhere else. Claude creates a map that lists each kind of record and where you keep it, so Claude knows where to look for future tasks.

In this setup, Kofi asks Claude to map where Maple Hollow keeps its records, using the `/where-things-live` skill.

Here is what the skill is built to do:

- Claude asks you where you keep each kind of record.
- Claude saves the name of the tool or place where each record is kept, without saving any details from your records.
- Claude shows you the whole map in the chat, then confirms it's saved to memory.
- From then on, the other skills check the map before they ask you where a record is kept.

*[Interactive exercise: Watch Claude map where Maple Hollow keeps its records]*

Now Kofi has a map of where Maple Hollow keeps each kind of record.

**Before you act:**

- Review the entire map when Claude shows it to you, and correct any location that's wrong.
- If you aren't sure where a record is kept, say so. Claude offers to look in your connected tools. You can come back and update the map once you find it.
- [Connect the tools on your map](../../help/connectors/connectors-extend-claude-capabilities.md) wherever a connector is available. The map tells Claude where a record is kept, and the connector lets Claude open it.

**What you need:**

- Memory turned on. The skill also runs without memory, but the map isn't saved for later chats.
- No documents required
- A general sense of where your team keeps each kind of record

**Try it:**

> I want to stop explaining where our records are in every chat. Can you ask me about each kind of record and put my answers in a map? Show me the map before you save it.

### 2. A voice guide

Your organization has a unique voice: its writing style and tone, what it calls the people it serves, and how it asks for support. A voice guide codifies that voice in writing so every draft sounds like your organization, whoever writes it.

In this setup, Kofi asks Claude to make a voice guide for Maple Hollow from three of its past letters, using the `/org-voice-guide` skill.

Here is what the skill is built to do:

- Claude looks for an existing voice guide first. If there isn't one, Claude builds a guide from your organization's existing materials and asks you questions to fill in the rest.
- Claude marks which guidelines are its own suggestions.
- Claude writes a short sample in your organization's voice and saves the guide once you confirm the sample sounds right.
- Claude offers to share the finished guide with your team and add it to your map, so the other skills can use your organization's voice for future drafts.

*[Interactive exercise: Watch Claude learn how Maple Hollow writes]*

Now Kofi has a short voice guide for Maple Hollow that Claude can use in later drafts.

**Before you act:**

- Read the sample out loud. If part of it doesn't sound like your organization, tell Claude which part and give it feedback before you approve the guide.
- Check that your examples cover each audience you write to, such as donors, funders, and the people you serve. That's how Claude learns your organization's voice for each one.

**What you need:**

- Your organization's voice or style guide, if it has one
- Three to five examples of your organization's materials, like newsletters, website pages, grant applications, or donor letters. Claude can find them in your connected tools, or you can attach them to your message.

**Try it:**

> Can you learn how we write, so your drafts sound like us? Use [the materials you chose]. Show me the guide and a sample so I can check it sounds right.

## Find funders who fit

One of the most time-consuming parts of applying for grants is figuring out which funders to approach. You're looking for funders that give to your cause, in your area, to organizations your size. You also have to keep track of who already funds you.

In this section, Kofi asks Claude to find funders for one of Maple Hollow's programs, using the `/funder-and-grant-research` skill.

Here is what the skill is built to do:

- Claude reviews your documents before it asks you any questions.
- Claude finds foundations, companies, agencies, and individual donors that give to causes like yours.
- Claude finds open grants you can apply for, and cites each funder's website for its eligibility requirements and deadline.
- Claude tells you when it can't confirm a deadline or a grant amount.

*[Interactive exercise: Watch Claude find funders for a reading program]*

Now Kofi has a short list of prospective funders for Maple Hollow's reading program, with the strongest fit first.

**Before you act:**

- Follow the source link for each funder and make sure Claude's summary matches the funder's website. Remove any funder that doesn't match.
- Confirm each deadline on the funder's website before you plan around it, because deadlines and priorities change.
- Review any details Claude couldn't confirm, and ask the funder about any that aren't on its website.

**What you need:**

- A description of the program you're raising money for
- The types of funders or funding opportunities you're looking for
- Your list of current funders

**Try it:**

> Can you find funders that fit [program name], and skip anyone who already funds us? I want a short list so I can decide who to approach first.

## Show funders what their grant made possible

You've put a funder's grant to work in your programs. Now it's time to show the funder the results: how your outcomes and spending compare with the goals and budget in your award letter.

Maple Hollow has a report due to the Maple County Community Foundation, which funds its reading program. In this section, Kofi asks Claude to draft that report, using the `/grant-reporting` skill.

Here is what the skill is built to do:

- Claude reports your outcomes against each goal in your award letter and your spending against each budget line.
- Claude takes each figure from your documents, cites the source, and shows its work for any figure it calculated.
- If the report needs a figure or an explanation that isn't in your documents, Claude adds a placeholder in brackets.
- Claude asks you for what your documents can't explain, like why a result came in under the goal.

*[Interactive exercise: Watch Claude draft a grant report using the funder's form]*

Now Kofi has a draft report that follows the Foundation's form, with a source for every figure. Next, Kofi will add the missing figure and the explanations, then submit the report.

**Before you act:**

- Make sure the figures in the draft match your program and financial records.
- Wherever the draft has a placeholder, add the missing figure or write the explanation yourself.
- If a result fell short or a budget line ran over, talk to your program officer before you submit the report.

**What you need:**

- The funder's report form or template
- Your award letter or grant agreement
- Your outcomes for the reporting period
- Your spending by budget line

**Try it:**

> We owe [funder] a report on our grant. Can you draft it using their form, show the source of every figure, and leave a placeholder where a number is missing? I'll write the reason for any line where we spent more than we planned.

## Work with Claude on other fundraising tasks

The fundraising skills also cover these tasks. To start one, describe the task and share your documents.

- **Check your fit for a grant** (`/funder-and-grant-research`). Before you put time into an application, it helps to know whether your organization meets the funder's requirements. Share the request for proposals and documents that describe your organization, and Claude rates each requirement "Met", "Not met", or "Can't tell yet". For each requirement rated "Can't tell yet", share what's missing and ask Claude to check again.
- **Write a letter of inquiry or a proposal** (`/grant-proposal-writing`). Share the funder's application guidelines, one or two past proposals, and your latest outcomes report, and Claude bases the draft on them. Make sure every figure matches the source Claude cites, because Claude can make mistakes.
- **Prepare for a funder call, then follow up** (`/donor-and-funder-relations`). Tell Claude who the call is with and what you want from it, and Claude prepares a brief from your records and public sources. Ask Claude to tell you what it couldn't find, and track down those details before the call. After the call, share your notes, and Claude writes them up and drafts the thank-you note.
- **Thank your donors** (`/donor-and-funder-relations`). Share this year's gift records, and Claude writes each thank-you letter with the amount, date, and purpose of the donor's gift, then lists the letters that need a closer look. Read those first.
- **Draft your year-end appeal** (`/donor-and-funder-relations`). Share your gift records and one story from your program that the person in it agreed to share, and Claude bases the appeal on them. Read the appeal for any figure or story you didn't give Claude. If Claude can't cite a source for it, cut it.

## Keep the review habit

Claude can take a draft up to the point of sending. Before you send it, ask these three questions:

- **Is each claim sourced?** Every figure and claim should have a source you can check.
- **Is each gap marked?** Look for a bracketed placeholder wherever a figure, name, or date is missing.
- **Is any fact stated that you didn't provide?** If so, ask Claude for the source.

Then decide whether to use the draft, revise it, or start over.

You can review a board update, a job posting, or any other draft the same way.

## Learn more

- [Teach Claude your way of working using skills](teach-claude-your-way-of-working.md)
- [Use connectors to extend Claude's capabilities](../../help/connectors/connectors-extend-claude-capabilities.md)
- [Use Claude's chat search and memory to build on previous context](../../help/conversations/chat-search-and-memory.md)
- [Nonprofit solutions page](../../product/solutions/nonprofits.md): plans and pricing for nonprofits.
