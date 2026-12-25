---
title: "Process batches of vendors with Claude"
source_url: https://academy.claude.com/use-cases/process-batches-of-vendors-with-cowork
description: "Onboard several vendors in one conversation — Claude can read a folder of vendor files, add each to your tracker, generate their contracts, and fill multiple intake forms in your browser."
---

# Process batches of vendors with Claude

## 1. Describe the task

Claude works across your local files and browser in a single conversation. It reads your vendor tracker, contract templates, and vendor documents from a folder, then fills intake forms in your procurement portal through Claude in Chrome.

In your prompt, describe the end state you want. Claude plans the onboarding steps from there, and when parts of the workflow are independent, it runs them in parallel.

> I need to onboard several vendors. Their documents spread across my desktop.
>
> For each new vendor:
>
> - Create an NDAs and MSAs from the templates
> - Fill out an onboarding form
> - Afterwards, add all information to the vendor tracker spreadsheet
>
> Organize all the new documents on my desktop.

## 2. Give Claude context

When you start a task from the Claude Desktop app, Claude reaches your local files through the app while it's open. You don't need to copy and paste anything into the conversation. For browser work like filling portal forms, it uses [Claude in Chrome](../../product/claude-in-chrome.md).

**What to expect:** After your initial prompt, Claude may ask you questions about how to handle the batch, then list its steps and mark each one done as it works. Your answers help it run end-to-end with fewer interruptions. To review the approach first, ask Claude in your prompt to share its plan and wait for your OK.

### Required context

To get started:

- Download [Claude Desktop](../../product/download.md) and start a new task
- Give Claude access to the folder with your vendor tracker, contract templates, and vendor details
- [Install Claude in Chrome](../../product/claude-in-chrome.md) and make sure the Claude in Chrome connector is on in the (+) menu in the chat bar, then log into your procurement portal
- If your desktop app also has the built-in browser, choose Chrome as your [preferred browser](../../help/cowork/built-in-browser-claude-cowork.md)

## 3. What Claude creates

Claude works through each step, moving between your local files and your browser to complete the full onboarding. Using the Claude in Chrome connector, Claude opens your procurement portal in a new browser tab and fills out intake forms directly, while reading vendor details and generating contracts from the files in your folder.

> I'll work through the onboarding in three parts — updating your spreadsheet, completing the portal form, and generating the MSA.
>
> #### 1. Vendor Tracker Updated
>
> I've added Meridian Solutions to your vendor tracker:
>
> - Vendor Name: Meridian Solutions
> - Primary Contact: David Chen
> - Service Category: IT Consulting
> - Annual Value: $150,000
> - Status: Pending MSA
>
> #### 2. Procurement Portal Form
>
> I've completed the vendor intake form in your Chrome tab. The form is ready for you to review and submit.
>
> #### 3. Master Service Agreement Generated
>
> I've created the MSA from your template and saved it to your Documents folder.
>
> I'll now continue with the remaining vendors…

## 4. Follow up prompts

Continue the conversation with Claude to refine, expand, or explore further.

### Generate additional documents

Create more contracts from your templates. NDAs, SOWs, or other vendor documents using the same vendor details.

> *"Also generate an NDA from our template at ~/Documents/Templates/NDA-Template.docx and save it in the same folder as the MSA."*

### Organize vendor files

Create a vendor folder with everything in one place. Move or copy all onboarding documents to a dedicated folder.

> *"Create a folder called Meridian-Solutions in ~/Documents/Vendors and move the MSA there. Also save a copy of their contact details as a text file."*

## 5. Tricks, tips, and troubleshooting

### Subagents can handle independent tasks at the same time

Updating the vendor tracker and generating the contract don't depend on each other — so you can ask Claude to spin up subagents and run them in parallel.

### Turn on the Claude in Chrome connector before starting

Install Claude in Chrome, then make sure its connector is on in the (+) menu in the chat bar. Log into your procurement portal before you start — Claude works within your authenticated session.

### Follow along as Claude works

Claude shows what it's doing at each step. If something looks off, you can steer the work in progress.

## 6. Ready to try for yourself?

Use Claude to handle vendor onboarding in one conversation — updating your tracker, generating contracts, and filling portal forms.
