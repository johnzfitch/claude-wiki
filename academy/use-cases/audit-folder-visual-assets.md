---
title: "Audit a folder of visual assets against your guidelines"
source_url: https://academy.claude.com/use-cases/audit-a-folder-of-visual-assets-against-your-guidelines
description: "The latest Claude Opus models can read a large folder of image exports at high resolution to spot off-brand colors, outdated logos, and missing legal copy. Point Claude at your assets folder and your brand guidelines, and get back a categorized list of violations with a confidence rating on each one."
---

# Audit a folder of visual assets against your guidelines

## 1. Describe the task

With Claude Opus, you can check a folder of images against a written set of rules: brand guidelines for marketing assets, accessibility rules for UI screenshots, or a style guide for a batch of design exports.

The latest Opus models read images at high resolution (up to 2,576 pixels on the long edge), so the small details that decide a match (a hex value, a logo version, a line of legal text) come through clearly. Claude can hold the rules document and the images together and check one against the other across the whole folder.

Here, a folder of live marketing assets gets checked against a brand-guidelines PDF and a legal-compliance sheet.

> Audit every PNG and JPG in this folder against **brand-meridian-2025-q2.pdf** and **legal-required-copy.txt**.
>
> Flag:
>
> - the old **2024 logo**
> - off-brand hex codes (**#0052B3** instead of #004B9F, **#D4AF37** instead of #C9A961)
> - missing or undersized **legal copy**
>
> Group by violation type. For each one give me **filename, issue, guideline value, asset value, and confidence**. End with how many assets passed all checks.

## 2. Give Claude context

In Claude, [point your project at the folder](../../help/cowork/get-started-with-claude-cowork.md) that holds the brand-guidelines PDF, the legal sheet, and the asset exports.

On a paid plan, pick the latest Opus model in the model menu. Its high-resolution vision helps with reading small text in the guide and matching it against the same detail across hundreds of images.

### Required context

- A project pointed at the folder holding the brand-guidelines PDF, legal sheet, and asset exports (PNG/JPEG)

## 3. What Claude creates

Claude reads the guide and the legal sheet, then checks every asset in the folder against them. You get a grouped violation list (filename, issue, guideline vs asset value, confidence per item), a compliant count, and a short "less certain" block for the items worth opening yourself.

> Audited 200 PNG/JPG files against **brand-meridian-2025-q2.pdf** and **legal-required-copy.txt**.
>
> **Logo & lockup** — 3 violations
>
> - q1-social-tile-14.png · 2024 logo still in use · high
> - partner-onepager-emea.png · clear space 8px (min is 20px) · high
> - product-hero.png · tagline reads "Better Decisions" (approved: "Always On") · high
>
> **Color** — 2 violations
>
> - email-header-march.png · banner is #0052B3 (guide: #004B9F) · high
> - social-tile-feb.png · gold reads close to #D4AF37 (guide: #C9A961) · medium — estimated from tone, not a printed hex
>
> **Typography** — 2 violations
>
> - case-study-onepager.png · body is Helvetica (guide: Manrope) · high
> - q2-email-template.png · H1 measures 16pt at export size (guide: 18pt+) · high
>
> **Required legal copy** — 3 violations
>
> - partner-onepager-emea.png · footer measures 7pt at export size (min 8pt) · high
> - event-banner-sf.png · "© 2024" (should be 2025) · high
> - webinar-promo-9.png · footer missing · high
>
> **Unapproved claims** — 1 violation
>
> - product-comparison.png · "3× faster" not among the guide's approved claims · high
>
> **Compliant:** 189 assets pass all checks.
>
> **Less certain:** the gold on social-tile-feb.png may be an export color shift rather than the old hex; partner-deck-asia-cover.png uses a green not in the guide, possibly an approved regional variant.
>
> Want me to file the 10 high-confidence items as Asana tasks, or save the full report to the folder?

## 4. Follow up prompts

Continue the conversation with Claude to refine, expand, or explore further.

### Check the live pages where these assets appear

The exports are one step removed from what customers see. With [Claude in Chrome](../../help/chrome/get-started-with-claude-in-chrome.md), Claude can open the live pages and run the same checks against what's rendering there — catching cases where the file was fixed but the page still shows the old version.

> For each high-confidence violation, open the live page listed in asset-urls.csv in Chrome and tell me whether the published version has the same issue or has already been corrected.

### File each high-confidence violation as a task

With [Asana](../../marketplace/plugins/a/asana-connector.md) or [Linear](../../marketplace/plugins/l/linear-connector.md) connected, Claude turns each finding into a task with the filename, the rule, and the fix, so the audit ends in your tracker instead of a chat.

> Create an Asana task in the Brand Compliance project for every high-confidence violation, assigned to the asset owner, with the filename, the guideline, and the corrected value in the description.

### Save the audit as a skill and put it on a schedule

When the rules and grouping are right, save them as a [skill](../../help/features/what-are-skills.md) so the check is one line. Then set that skill as a [scheduled task](../../help/cowork/schedule-recurring-tasks-claude-cowork.md) — every Friday, Claude runs the same audit on whatever is new in the folder and posts the result to Slack, with the rules already written down. To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

> Save this as a skill called brand-compliance-audit, then schedule it to run every Friday at 2pm and post the summary to #brand-ops.

## 5. Tricks, tips, and troubleshooting

### Name the deliverable and the grouping in your prompt

Tell Claude how to group the findings (Logo, Color, Legal, Claims) and what to return per item (filename, issue, guideline value, asset value, confidence). Opus follows a format instruction like that closely, so you get a structured list you can act on rather than prose.

### The latest Opus models read images at high resolution, and the desktop app lets Claude open and work through the whole folder on your computer

The high-resolution reading is a property of the model. With the Claude desktop app, you can give Claude access to a folder on your computer, so the model sees assets and reference documents together and has the working context to process all 200 in one task. A handful of uploads in a [claude.ai](https://claude.ai) conversation with the latest Opus model would get the same reading quality. Folder access is what makes it practical at folder scale, and you can run it on a schedule.

### Tell Claude which rules are mandatory and which are tolerable

If legal copy is non-negotiable but a hex within a few points is acceptable, say so in the prompt or the project instructions. Opus then weights legal violations as high priority and near-miss colors as lower, so your output comes sorted the way you'd triage it.

## 6. Ready to try for yourself?

Audit at the scale and pace your team can act on: high-confidence violations go to Asana, the items worth a second look stay in the folder, and the summary lands in Slack — from one prompt in Claude.
