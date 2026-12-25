---
title: "Build and share tools in Claude with custom artifacts"
source_url: https://academy.claude.com/tutorials/build-custom-artifacts-with-claude
description: "Ask Claude for an interactive page that fits your work, one that can save what your team enters."
---

# Build and share tools in Claude with custom artifacts

Describe an interactive page your work needs, like a tracker, a quiz, or a planner, and Claude builds a working first version that opens beside your conversation. The page Claude builds this way, from scratch for your request, is a custom artifact. Each artifact also has its own link, so you can share it with your team and work in it together.

From there, ask Claude to:

- **Change it**, in the conversation or in a comment you leave on the page.
- **Save what people enter**, so your team works together in one artifact.
- **Use your connected tools**, like Google Calendar or Asana, to bring live information into the artifact.
- **Add Claude to the artifact itself**, so people can use Claude inside it.

## What are custom artifacts and when would you use them?

Claude has named kinds of artifacts for common work, like documents, presentations, and designs. When your work fits none of them, ask for a **custom artifact**, such as an interactive tool or an intake form. You can specify which kind you want in your request, or describe the work and Claude picks what fits the task.

| Kind of artifact | Best for |
| --- | --- |
| [Claude Docs](../../help/features/get-started-with-claude-docs.md) | A document that you, your teammates, and Claude all write in at the same time |
| [Claude Slides](claude-design-presentations-slide-decks.md) | A deck built from your conversation, to edit slide by slide and present from inside Claude |
| [Claude Design](claude-design-prototypes-ux.md) | A design or clickable prototype in your brand's colors and type |
| [Claude Sheets](../../help/features/get-started-with-claude-sheets.md) | A spreadsheet with formulas that you, your teammates, and Claude edit together, like a budget or a forecast |
| [Claude Whiteboards](../../help/features/get-started-with-claude-whiteboards.md) | A shared board for mapping out ideas with your team and Claude, like planning a launch or running a retro |
| [Claude Data](../../help/features/get-started-with-claude-data.md) (paid plans) | A dashboard of charts and numbers from your data, for quick, exploratory questions |
| [Claude Motion](../../help/team-features/get-started-with-claude-motion.md) (Team and Enterprise) | An animated explainer, chart, or product walkthrough |
| **Custom artifact** | An interactive page built for your request, like a tracker or an intake form, that can save what people enter |

[Collaborate with your team in Claude artifacts](collaborate-team-claude-artifacts.md) shows several of them open in Claude.

## Create your first custom artifact

Start in any conversation with what you want to do, then build on what Claude gives you.

1. **Describe what you want to do.** Say what it's for and, if a problem is behind it, what gets in the way, like *"I want one place to see which launch tasks are behind, because right now they're spread across three spreadsheets."*
2. **Let Claude interview you.** Claude often asks a few questions first, such as who will use it and what it needs to show. If it doesn't, ask it to.
3. **Ask Claude to build it.** When the idea is clear, ask for it directly, for example *"Build this as an artifact."*

The artifact opens beside your conversation. It's also saved on the Artifacts page in the sidebar, so you can open it again later on the web, the desktop app, or the mobile app.

*[Interactive exercise: Try the priorities tracker Claude built in this conversation]*

## Customize your artifact further for you and your team

Once Claude has built your artifact, you can improve or add additional features just by asking Claude. Saving entries and using connected tools need a [paid plan](collaborate-team-claude-artifacts.md#what-your-plan-includes).

### Change what Claude built

- **A change to the whole artifact:** Ask in the conversation, for example *"Group the priorities by owner instead of by day."*
- **A change to one part:** Click **Comment**, click the spot, write your request, and keep **Send to Claude** checked.
- **Before a big change:** Choose **Duplicate** from the artifact's title menu, so you can compare the two or go back.

### Save what people enter

Saved entries are still there the next time anyone opens the artifact, even after Claude changes it.

- To save entries within your artifact, tell Claude what the artifact should keep.
- Each artifact has a storage limit, which the [Help Center](../../help/features/what-are-artifacts-and-how-do-i-use-them.md#store-data-in-an-artifact) lists.

*[Interactive exercise: Save the tracker's checkmarks]*

### Use your connected tools in the artifact

An artifact can read from tools you've connected, like Asana, Google Calendar, or Slack, and make changes in them.

- To connect a tool to your Claude account, like your calendar, email, or drive, see [connecting your tools to Claude](getting-started-with-connectors.md).
- [Each person connects their own tools](../../help/features/what-are-artifacts-and-how-do-i-use-them.md#connect-your-apps-to-an-artifact), even on a shared artifact. For live data, the artifact uses their connections, not yours. Anyone who can open the artifact can see any data Claude copied into it from your tools, so check it before you share.

*[Interactive exercise: Show who's out of office on the tracker]*

### Add Claude to your artifact

Ask in the conversation to add Claude to your artifact, and people can use Claude inside it, with nothing to set up. Each person's use counts toward their own plan, like any other message.

*[Interactive exercise: Add Claude to the tracker]*

### Download and upload files in the artifact

An artifact can give people a file to save, like a spreadsheet or PDF of the entries. For example, try asking Claude, *"Add a button that downloads this week's priorities as a spreadsheet."*

People in your organization who can edit the artifact can also upload files to it, such as images, PDFs, or spreadsheets saved as CSV.

### Ask Claude about your team's entries

Once an artifact saves entries, you can ask Claude about them in the conversation, or ask Claude to change the saved entries.

- For example, before a meeting, ask *"Summarize what the team added this week."*
- To fill a new tracker, attach a spreadsheet and ask *"Load these forty rows into the tracker."*
- At the start of a month, ask *"Clear last month's entries."*

## Share your artifact with your team

Share your artifact with your team, and you can all view and edit the same one.

- Click **Share** and add your teammates by email, or share it with everyone in your organization and send them the link.
- On Team and Enterprise plans, sharing with everyone in your organization lets anyone there open the artifact, even people you didn't send the link to. Check what's in the artifact first, including saved entries. If only a few people should see it, share it with just those people.
- On Team and Enterprise plans, an artifact shared with everyone in your organization may also show on [Explore](../../help/features/explore-find-make-own-artifacts.md) (in beta), a page on the web and in the desktop app where coworkers browse shared artifacts. To keep yours off that page, turn off **Show on Explore** in **Share**. Coworkers then need the link to find it.
- People in your organization who can open the artifact can usually duplicate it too. Their copy includes the saved entries they could see when they made it, and they keep that copy if you stop sharing.
- To let teammates in your organization add and change the shared entries alongside you, give them more access in **Share**. People you add can comment at first.
- To see each other's changes as they happen, without reloading, ask Claude.
- People you share with see the artifact and its comments, but not your conversation with Claude.

*[Interactive exercise: Share the tracker with your team]*

**Read more: Sharing outside your organization or by link**

People you invite need a Claude account. When you share an artifact with **Anyone with the link**, people outside your organization and people who aren't signed in to Claude can open it. Some parts, like the ones that use connected tools, don't work for them. On Team and Enterprise plans, everyone in your organization can usually change the saved entries in an artifact shared this way. It can also show on Explore for your coworkers.

To learn more, see [Share artifacts](../../help/features/share-artifacts.md) in the Help Center.

## Inspiration for your first custom artifact

The examples below combine saved entries, files, and Claude in different ways. If [Explore](../../help/features/explore-find-make-own-artifacts.md) is available in your region and organization, browse it for more ideas and make your own version of an artifact you like.

**Reviewers and checkers:** Build a submission portal where Claude checks each draft against your voice and writing standards.

*[Interactive exercise: Example: a page that checks other teams' drafts]*

**Content tools:** Build a page where Claude transforms your update for different channels.

*[Interactive exercise: Example: a page that rewrites one update for three channels]*

**Analysis and decision support:** Give Claude your context, like your files, and see your options laid out side by side.

*[Interactive exercise: Example: a page that compares vendors' quotes]*

## Use your artifact outside Claude

When the work has to leave Claude, export your artifact as a file, or build it as software you run yourself.

- **As an HTML file:** Choose **Export** in the artifact's title menu and pick **HTML**. In the exported copy, the parts that save entries, use Claude, or use connected tools stop working.
- **As software you run yourself:** Ask Claude for its code and build the full version in Claude Code.

## More resources

- Read [Collaborate with your team in Claude artifacts](collaborate-team-claude-artifacts.md) for the other kinds of artifact.
- To make the same kind of artifact again for each project, see [how to create a skill through conversation](create-skill-claude-through-conversation.md).
- Read [connecting your tools to Claude](getting-started-with-connectors.md) to set up the tools your artifacts use.
- Visit the Help Center for more on [artifacts](../../help/features/what-are-artifacts-and-how-do-i-use-them.md) and [sharing](../../help/features/share-artifacts.md).
- Artifacts you made in a chat before September 16, 2026 still work, and their published links still open. The Help Center explains [how to share or unpublish one](../../help/features/share-artifacts.md#publish-or-share-a-legacy-artifact).
