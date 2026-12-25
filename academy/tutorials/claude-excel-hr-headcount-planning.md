---
title: "How to use Claude in Excel for HR: Headcount planning"
source_url: https://academy.claude.com/tutorials/how-to-use-claude-in-excel-for-hr-headcount-planning
description: "Use Claude to understand inherited spreadsheets, fix formula errors, and run what-if scenarios"
---

# How to use Claude in Excel for HR: Headcount planning

*[Video: How to use Claude in Excel for HR: Headcount planning]*

**Transcript**

> This is Claude for Excel. So you may be familiar with Claude in other contexts. Claude has a mobile app and a desktop application, as well as our website Claude.ai and even Claude Code. But Claude is also available inside the environment that you use the most, inside your Excel workbooks. And I wanna show you today what that looks like.
>
> So here I've got an HR headcount plan. Let's say you just inherited this headcount planning model from a colleague. It's got multiple tabs, formulas linking everywhere, and you need to get up to speed. But instead of clicking through each sheet trying to piece it together, let's just ask Claude.
>
> So the first thing I'm going to do is open Claude from the upper right. I'm going to make it a little bit bigger so we can see it a little bit better. And then I'm going to start asking it questions. So the first question I have here is really just about context. Walk me through this workbook. What's on each tab and how do they connect?
>
> And what you'll see Claude doing is starting to explore the workbook. It's not just listing the tabs. It's explaining the data flow. It's reading everything and understanding how everything links together. And you can see here it's talking about how assumptions is the place where the central inputs come in that affect the model. And then that links into headcount, which feeds into compensation, which ultimately rolls up into a summary tab. So in seconds, you can understand how the whole model works. This is exactly the kind of analysis that you could get from the person who created the model in the first place. But in this case, Claude is really just doing it for you inside your context.
>
> Now you can see here, something interesting came up. It's found an error. There's a ref error in the headcount tab. And we can go over here to the headcount tab to take a look at that. So you can see, yep, there's at least one, maybe several ref errors here. The first one is in E15. And so Claude is offering to investigate and fix the references that are cascading throughout this workbook. So let's do that.
>
> So we'll tell Claude there's a ref error in cell E15 on the headcount tab. You know, can you diagnose and can you fix this? And what Claude will do is trace the error. It already understands a fair amount of the specific context from its initial analysis. And here it can see the issue, right? It can see what's going on. It understands what the broken problem is.
>
> Now, it's giving you a choice. It's saying, well, my recommendation would be to replace the formula with zero, and there's other ways to do this. You could set it to one if you are planning to hire someone, or it could be a different value you specify. So in this case, I'm actually just gonna say to Claude, use your best judgment. I could give it a specific answer to the question, saying zero, one, or other, but in this case, I wanna see what Claude does. And so Claude is going to analyze and decide essentially as it recommended to set the planned hires to zero. So now you can see that on the left, the problem has been fixed, the ref errors have gone away. And in fact, the cascade has already happened through the rest of the sheets, you know, creating the appropriate data.
>
> So now let's look at something like a scenario model, which is exactly what this model was designed for. And here's where Claude really shines. So let's say leadership asks, what if attrition runs higher than expected this year? So instead of manually updating cells and hoping you didn't break anything, you just say what you want. So I'll go back to the assumptions tab, take a look at this. I've got 10% as my attrition rate. Let's say instead that I want to update my plan to assume 15% attrition instead of 10%. Show me what changes.
>
> And what you'll see here is that Claude will make the edit and then give you an analysis across the other tabs of what actually has changed. This will also be reflected in the model itself so you can go and look at it on your own, but Claude is gonna give you a walkthrough and it's gonna help you understand what actually changed. Now the headcount projections, compensation costs, all of those things recalculated correctly because the formulas are helping to do that. It's not just individual cells. And some of this is purely built into Excel. Other things are things that Claude is able to pull out for you and also help you recalculate based on those relationships.
>
> So now let's try to visualize this data. Let's say that leadership wants a visual breakdown of headcount by department and level. We'll go over to the summary tab because that's probably the most logical place to put it. So now what we really want, let's just say a pivot table and a chart would be really helpful. So we'll give Claude that direction. And let's see what Claude does. So you can see Claude is planning to create a pivot table from the headcount data, and it's also gonna create a bar chart to go with it. And you can see this is the pivot table right here. And it managed to produce that pretty quickly. And then it's gonna create a stacked bar chart. That sounds like the right basic visual. And you can see down here, yep, that's exactly what I get. I could have given it more specific direction on formatting or on exactly how to produce this, but that really seems just about right to me. And so you can see over here, you know, essentially it's giving me the option of continuing to adjust the formatting. But there's no digging through menus. There's no formatting headaches. You just tell Claude what you need and it builds it.
>
> All right, one last thing. Let's say that you wanna add a new calculation that doesn't exist yet. So if I scroll over a little bit here, you'll see I have base salary as my last item in here. And what I'd really like is something like fully loaded cost. So let's add that. Let's add a column that calculates the fully loaded cost per employee using the rates on the assumptions tab, but in the context in this case of the headcount tab. So Claude's gonna add this column and it's gonna use a formula that references the assumptions tab, right? It's not just copying the numbers, it's building formulas. These are the things that you would need to ultimately maintain this model yourself. And so you can see here, it's putting in place fully loaded costs. And it's going to, again, calculate this based on the various things that it knows are going on in this worksheet, and then gives you a fully loaded cost for your team.
>
> So that's Claude for Excel. Whether you're exploring an unfamiliar model, debugging errors, running scenarios, or building visualizations, Claude's working alongside you. It's helping to analyze the work and actually working within your frameworks rather than giving you something that you have to copy and paste. Claude works alongside you, right in your spreadsheet. Thanks.

[Claude for Excel](../../claude-apps/office-agents/excel.md) brings Claude directly into your spreadsheet workflow. It appears as a sidebar that can read your entire workbook—every tab, every formula, every relationship between cells—and help you understand, fix, and extend what's there.

This tutorial walks through an HR headcount planning model: four tabs, formulas linking everywhere, and errors that need fixing. You'll see how to use plain language to get Claude to map a workbook you've inherited, trace and fix formula errors, run what-if scenarios, and build new calculations that reference data across sheets.

## What you can do

**Understand workbooks you didn't build**

Ask Claude to explain how tabs connect. It reads everything first, then maps the data flow—which cells feed into which sheets, where assumptions live, how totals roll up.

**Find and fix formula errors**

Claude catches broken references and traces where they cascade. Instead of hunting through tabs, you see every affected cell at once—and choose how to fix it.

**Run scenarios instantly**

Change an assumption and see the impact across departments, totals, and downstream calculations. Claude recalculates and summarizes what shifted.

**Build formulas with business logic**

Describe what you want calculated. Claude writes formulas that reference the right cells, apply conditional logic based on job levels or departments, and stay connected to your assumptions—not static values you'd have to update manually.

**Create visualizations from plain language**

Ask for a pivot table or chart. Claude builds it from your data and tells you what stands out.

## In this video

Follow along with the video, or copy these prompts to try in your own workbook.

### 0:51 — Get oriented in an inherited model

The spreadsheet has four tabs—Assumptions, Headcount, Compensation, Summary—with formulas linking everywhere. Ask Claude to explain how it all connects before you start making changes.

> Walk me through this workbook—what's on each tab and how do they connect?

### 1:18 — Claude maps data flow and finds errors

Claude reads all four sheets, then returns a visual diagram showing how data flows from Assumptions through to Summary. It also catches #REF! errors you didn't ask about—and maps every cell they affect across three sheets.

### 1:57 — Investigate a broken formula

A #REF! error is cascading through the model. Claude traces it to a deleted cell reference, analyzes the pattern in nearby cells, and figures out what the value should be.

> There's a #REF! error in cell E15 on the Headcount tab. What's causing it and can you fix it?

### 2:33 — Choose how to fix it

Claude doesn't just fix the error—it explains the root cause, shows you the options (0, 1, or a custom value), and lets you decide. You stay in control of what changes.

### 3:18 — Run a what-if scenario

Change one assumption and see the impact everywhere. Claude updates the model, then returns a before/after comparison by department so you can see which teams are hit hardest.

> Update the plan to assume 15% attrition instead of 10%. Show me what changes across departments.

### 4:26 — Create a pivot table and chart

Describe the visualization you need. Claude builds a pivot table from your headcount data, adds a stacked bar chart, and surfaces insights—like which job level has the most people and where they're concentrated.

> Create a pivot table showing headcount by department and level, then add a stacked bar chart to visualize it.

### 5:33 — Build a calculated column with business logic

Ask for a new column and Claude writes actual formulas—not static values. Here, it pulls benefit rates from the Assumptions tab and applies different bonus percentages based on job level (10% for ICs, 15% for managers, 20% for directors).

> Add a column that calculates the fully-loaded cost per employee using the rates on the Assumptions tab.

## What to notice

**Claude reads before it answers.**

When you ask about the workbook, Claude doesn't guess—it reads all four sheets first, then explains how they connect. This prevents errors from incomplete context.

**Errors surface with their full impact.**

A single broken reference can cascade across multiple sheets. Claude shows you every affected cell so you understand the scope before you fix anything.

**Claude values your input**

For deeper understanding, ask Claude to explain its reasoning before making changes. You can always request that Claude walk through its thinking, and if something doesn't look right, undo (Cmd+Z or Ctrl+Z) reverses most actions.

**Formulas stay formulas.**

When Claude builds a new calculated column, it writes actual Excel formulas that reference your Assumptions tab and apply conditional logic. If your assumptions change later, the calculations update automatically.

## Get started

- Install Claude for Excel from the [Claude for Microsoft 365 listing on Microsoft AppSource](https://marketplace.microsoft.com/en-us/product/office/WA200010725?tab=Overview)
- Open it with **Ctrl+Option+C** (Mac) or **Ctrl+Alt+C** (Windows)
- Start with "Walk me through this workbook" on any spreadsheet you've inherited

Claude for Excel is available on all paid plans.

**Learn more:**

- [Claude for Excel documentation](../../claude-apps/office-agents/excel.md)
- [What is the Max plan?](../../help/plans-individual/what-is-the-max-plan.md)
