---
title: "Setting up a design system in Claude"
source_url: https://academy.claude.com/tutorials/create-a-design-system-with-claude
description: "A design system is your brand written down in one place, including its colors and type, its components, and the rules for using them. Set one up in Claude, share it with your organization, and the decks and designs your team makes with Claude start from it."
---

# Setting up a design system in Claude

A design system teaches Claude your brand. Once it's set up and shared with your organization, the decks, designs and prototypes your team makes with Claude can start from your colors, type and components.

*[Interactive exercise: Film: design systems in Claude]*

*[Interactive exercise: In this guide]*

## 1. What a design system is

A design system is a company's design decisions, written down once, in a form both people and software can reuse. In Claude, it has these main parts:

*[Interactive exercise: The parts of a design system]*

## 2. What changes when Claude has your design system

Claude can make a good deck or screen from a prompt with no setup. But it hasn't seen your brand, so it uses its own defaults, and the result doesn't look like your company.

With your design system, Claude uses your colors and type, and your team's real components if the design system includes them.

*[Interactive exercise: The same request, without and with your design system]*

Claude uses your design system when it makes decks, designs and prototypes. Your colors, type styles and fonts apply to all of them, and designs and prototypes can also use your real components. To see which component Claude used in a design, select that part of the design. Its outline is a different color, and the Layers list shows its name.

## 3. Before you start

- Design systems are in beta on Pro, Max, Ultra, Team, and Enterprise plans. They aren't available on the Free plan.
- On Team and Enterprise plans, owners [control the **Design systems** template](../../help/team-features/artifacts-admin-team-enterprise-plans.md#choose-which-templates-users-can-start-from) under **Organization settings > Artifacts**. On Enterprise it starts switched off. If you don't see **Design system** in the places described below, that setting is the first thing to check.
- Anyone with access can create a design system, use it, share it with specific people, and set their own default. Sharing one with the whole organization, or making it the organization's default, takes an owner of your organization ([section 7](#7-share-it-with-your-organization)).
- If your team already has a design system in standalone Claude Design (claude.ai/design), you can bring it over instead of rebuilding it. See [Migrate from standalone Claude Design](#migrate-from-standalone-claude-design) below.

## 4. Create a design system

### Start a new one

You can start a design system from the message box in any conversation, or from Settings.

**From the message box:** open the **+** menu, choose **Design system**, then **New design system**. You'll get two choices:

- **Using Claude** opens an empty design system beside a new conversation, where you can upload brand files, pull from your connected tools, or describe the brand.
- **Using Claude Code** is for a design system that already exists in a code repository. Claude Code reads your repo's tokens and components.

**From Settings:** search for **Design systems**, open that page, then select **New design system**.

*[Interactive exercise: Where a new design system starts]*

A design system is itself an artifact. It's a page you can open, edit and share, and it appears on the Artifacts page with the rest of your work.

### Pick a way to fill it in

A new design system opens as an empty page with the question **Not sure where to start?** and a card for each way to fill it in. Choose a card, and Claude starts in the conversation beside the page. With **Upload brand files**, you add your files first and then choose **Create design system**.

*[Interactive exercise: Ways to fill in a new design system]*

### Sync from GitHub

Use this when your colors, type and components already exist in code. Claude asks which repository to read and what you want brought in. It reads the code, fills in the page, and is designed to leave your repository unchanged.

- Colors, type styles, spacing, corner radii, fonts, logos and docs are imported.
- Components are your choice. Claude lists the components it found and asks which to include. To bring them in, Claude has to run your project's build, so it asks you first.
- Tell Claude which folder has the interface code, so it has less to read than the whole repository.
- You can sync again later. Changed values update, new ones are added, and your usage notes, overview text, fonts and assets stay. If the code no longer defines a token, Claude lists it and asks before removing it.

### Build from connectors

Use this when your brand is kept in a design tool, a shared drive or a wiki that you've connected to Claude. Claude checks which of your connectors has brand or design work in it, tells you which it found, and offers to build from it.

If you have nothing connected, Claude asks a few short questions about your brand and drafts from your answers.

### Upload brand files

Use this when your brand is kept in files, such as logos, fonts, a guidelines PDF, a token file, or a few finished slides or screens. Claude reads the files you add and writes a first draft of the design system from them.

- Files that show your brand in use, such as finished decks and product screenshots, give Claude more to work from than a guidelines PDF alone.
- The first draft is deliberately small. Claude then asks whether that's enough or whether to take it further.
- Claude is designed to ask before it fills in a value your files don't show.

> **Review the draft before anyone else uses it**
>
> Read the overview Claude wrote and look through each section. You can fix values and text directly on the page, or ask Claude in the conversation beside it. When you ask, be specific, for example *"The badge padding is too tight."*

### Migrate from standalone Claude Design

If your team built design systems in standalone Claude Design (claude.ai/design), you can bring them into Claude instead of rebuilding them. The standalone site closed on December 14, 2026, but for now you can still start the migration in Claude. Until they're migrated, they carry a **Standalone** tag on the [**Design systems** page](#see-all-your-design-systems-in-one-place) in Settings, and Claude can't use them in conversations.

A design system's owner (usually the person who made it) can migrate it from its row in their list of artifacts, or an owner of your organization can migrate everything at once. If you're neither, or you don't see a way to start, ask one of them. Empty design systems aren't migrated. Neither are ones made from a built-in starter theme, even if you've edited them, so download those from the same list to keep a copy of their files. The steps are in the [Help Center article on migrating](../../help/features/move-from-standalone-claude-design.md).

You can no longer open or edit a design system on the standalone site, so make any changes in Claude after you migrate it. Chats and comments aren't migrated or included in downloads.

Claude can use a migrated design system right away. To preview and edit its sections on the page, one step is left. This step can't be undone, and custom pages, such as your own navigation or interactive pages, may move or stop working, so duplicate the design system first to keep a copy. Then someone who can edit the design system opens it, selects **Finish setting up** and sends the request to Claude. If a message says the request was copied, paste it into a conversation with Claude and send it. Claude then reorganizes the files. Until then, you can still ask Claude to make changes.

Claude Design is now part of Claude. The same [Help Center article](../../help/features/move-from-standalone-claude-design.md) explains how to move your standalone design projects, what happens to the originals, who a migrated design system is shared with, and what to do when a design system can't be migrated.

## 5. Look through the page, and leave notes for Claude

The design system's page is where your team reviews and edits it, and where you leave usage notes that tell Claude how to use it.

### The page

*[Interactive exercise: The sections of a design system page]*

You can edit the overview text, token values, notes, fonts and assets right on the page. To add a theme or change a component's code, ask Claude in the conversation beside the page.

### Usage notes

As you review your design system, you can leave usage notes for Claude. A note tells Claude how to use a color, a type style or a component, and when not to. Claude reads a component's note before it builds with that component.

*[Interactive exercise: Usage notes on a component]*

> **To change how Claude uses a color or component, edit its note**
>
> Asking again changes only the design you're working on. A usage note also applies to what Claude makes later. Open the note on that color or component and write the rule, for example "Ghost is for toolbars" or "never on body text". Claude reads it the next time it uses that color or component.

## 6. How Claude uses it when it builds

For each request, Claude reads the overview first, then only the parts of your design system that the task needs.

*[Interactive exercise: How Claude uses a design system when it builds]*

> **Keep the overview short**
>
> Claude reads the whole overview every time it uses your design system. Use the overview to describe the brand and give the few rules that apply to everything Claude makes. Put a rule about a single color or component in its usage note. If the overview is still long, ask Claude to move detail into separate files, and name each file in the overview.

Unless you pick a design system yourself, Claude uses your own default if you've set one, and otherwise your organization's default. If you've turned the organization's default off for yourself, Claude uses none. If neither you nor your organization has set a default, Claude asks whether to use one of your design systems.

**Show the files: For the curious: the files behind the page**

Behind the page, a design system is a package of small files. Claude reads the first one every time and the rest only as needed.

| File | What it is |
| --- | --- |
| `README.md` | The overview. Always read first. It ends in an index of everything below, one line each. |
| `api/tokens.md` | Every token with its value per theme and its usage note. |
| `api/components/Button.md` (one per component) | The component's variants and sizes, how to use it, and the first sentence of its usage note. |
| `api/icons.md`, `api/assets/Logos.md` (one per asset group) | Names, file references and the group's note. |
| `tokens.json`, `components/bundle.js` | The versions tools read. Claude Slides loads the first and Claude Design loads both, so their style and color pickers list your values. |

You don't edit these by hand. The files under `api/` are rebuilt from what's on the page each time it saves.

## 7. Share it with your organization

At first, only you can use a new design system. You can share it with specific people, and an owner of your organization can share it with everyone and make it the organization's default.

*[Interactive exercise: Who can use your design system]*

### Step by step

1. **Try it yourself first:** your design system is in your **+ > Design system** menu as soon as it has content saved in it. Ask for an ordinary deck, and say nothing about the brand. If the deck looks like your company, the design system is working.
2. **Share it with the people who should review it:** select **Share** at the top of the design system's page and invite them. It appears in their **+ > Design system** menu under **Shared with you**. Give edit access to anyone who should be able to change it.
3. **Have an owner of your organization share it with everyone:** first invite them from **Share** and give them **Owner** access. In **Share**, they then set the audience to **Anyone at [your organization]** and confirm. After that, the design system is in every teammate's menu.
4. **Make it the organization's default, if you want one:** once it's shared with everyone, an owner of your organization turns on **Default design system** in **Share**, or sets it as the organization's default on the [**Design systems** page](#see-all-your-design-systems-in-one-place) in Settings. There is one default per organization, and setting a new one replaces the old.

### See all your design systems in one place

The **Design systems** page in Settings lists your own design systems, the ones shared with you and the ones shared with your organization. To open it, select **Manage design systems** in the **+ > Design system** menu, or open Settings, search for **Design systems** and select it in the results.

- The **Usable by** column says who can use each one, and a badge marks the organization's default.
- Design systems still in standalone Claude Design carry a **Standalone** tag.
- You can open, share, rename or delete your own from the row menu.
- To make one your own default, choose **Set as your default** from its row menu. It's then selected for you, in place of your organization's default if there is one, and a badge marks it as yours.

Owners of Team and Enterprise organizations also see every design system shared with the organization under **Organization settings > Artifacts**, and can set or remove the organization's default there.

> **Who should be responsible for it**
>
> Choose one person to be responsible for the design system and keep it up to date, such as the person who leads brand or product design. Once it has been reviewed, an owner of your organization shares it with everyone and sets it as the organization's default.

## 8. Use it day to day

### What your teammates see

Once a design system is shared with everyone, it's in every teammate's **+ > Design system** menu. Once it's the organization's default, it's already selected when they start a deck or a design, unless they've picked another on their device, set their own default, or turned it off for themselves.

*[Interactive exercise: A teammate's Design system menu]*

A design system you pick stays selected on that device, ahead of any default, until you pick another or set your own default there. To use no design system, clear every checkbox. The chip under the message box then reads **No design system**. In a new conversation, clearing your organization's default when nothing else is selected also turns that default off for your later conversations. Select it again in a new conversation to turn it back on. You can also turn it off or on for yourself from its row menu on the [**Design systems** page](#see-all-your-design-systems-in-one-place) in Settings.

> **Using multiple design systems**
>
> To use more than one design system, select the checkbox next to each one, and tell Claude which to follow where they overlap. Claude reads every design system you select along with your request, so choose only the ones you need. For decks, you can keep a smaller, slides-only design system beside the full one.

### Keeping it current

You can update your design system in a few ways:

- **Small changes:** edit the page. Values, overview text and notes save as you go.
- **Larger changes:** ask Claude in the conversation beside the page. This is how you add a theme or change a component.
- **A design system that came from code:** change the code, then sync from GitHub again. Values update from the code. Your usage notes, overview text, and anything you added on the page stay.
- **Decks and designs you've already made:** each one keeps its own copy of the design system from when it was made. Ask Claude to update it.

### Troubleshooting

| What you see | What to do |
| --- | --- |
| The result is close to your brand but not right | Give Claude more examples of your brand. Add finished decks or product screenshots, or sync from your code. Then tell Claude exactly what to change. |
| Claude keeps misusing one color or component | Write the rule in its usage note. |
| Claude didn't use your design system | Look at the chip under the message box. If it reads **No design system** or names a different one, select your design system in **+ > Design system**. To have it selected for you, set it as your own default, or ask an owner of your organization to make it the organization's default. |
| Your fonts were replaced by other fonts | Upload the font files in the Typography section. Claude can't use a font that is named on the page but has no file. |
| **Anyone at [your organization]** or **Default design system** is grayed out in **Share** | Both are for owners of your organization. Share the design system with an owner, give them **Owner** access, and ask them to set it. |
| "This design system can't be the default yet" | An owner of your organization shares it with everyone first, then sets the default. |
| **Design system** isn't in the **+** menu | On Team and Enterprise plans, an owner [turns the template on](../../help/team-features/artifacts-admin-team-enterprise-plans.md#choose-which-templates-users-can-start-from) under **Organization settings > Artifacts**. On Enterprise, an owner may also have [limited design systems to some groups](../../help/team-features/artifacts-admin-team-enterprise-plans.md#limit-access-to-specific-groups-on-enterprise-plans). On the Free plan, design systems aren't available. |
| A design system from claude.ai/design has a **Standalone** tag and isn't in the **+** menu | It hasn't been migrated yet. See [Migrate from standalone Claude Design](#migrate-from-standalone-claude-design). |
| You can't find where to start the migration | A design system's owner can migrate it from its row in their list of artifacts, or an owner of your organization can migrate everything at once, and one of them may have done it already. Check the [**Design systems** page](#see-all-your-design-systems-in-one-place) in Settings to see what came over. On Team and Enterprise plans, migrating needs artifacts, design systems and Claude Design turned on, which an owner does in **Organization settings**. The [Help Center article on migrating](../../help/features/move-from-standalone-claude-design.md) covers the rest. |

## More resources

- [Making slides and presentations with Claude](claude-design-presentations-slide-decks.md) and [Using Claude for prototypes and UX](claude-design-prototypes-ux.md) show the design system in use.
- [Collaborate with your team in Claude artifacts](collaborate-team-claude-artifacts.md) for sharing and editing decks and designs.
- Visit the Help Center for more on [design systems in Claude Design](../../help/features/set-up-design-system-claude-design.md) and [migrating from standalone Claude Design](../../help/features/move-from-standalone-claude-design.md). Owners can find the settings for their organization in the [Artifacts admin guide](../../help/team-features/artifacts-admin-team-enterprise-plans.md).
