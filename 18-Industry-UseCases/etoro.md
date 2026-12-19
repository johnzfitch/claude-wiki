---
title: "etoro Case Study | Claude by Anthropic | Claude by Anthropic"
source_url: "https://www.claude.com/customers/etoro"
category: "18-Industry-UseCases"
fetched_at: "2026-12-19T06:28:07Z"
last_modified: "Sat, 19 Dec 2026 06:22:52 GMT"
tags: ["case-studies"]
---

# etoro rebuilds its apps, agents, and brand with Claude

[Try Claude](https://claude.ai)

Industry:  
Financial services

Company size:  
Large

Product:  
Claude Code

Location:  
EMEA

Months, not years

for a full rebuild of the etoro mobile app

100%

of etoro Edge’s code written by AI, overseen by engineers

Millions of people across 75 countries use etoro, a multi-asset social trading and investing platform built to open up the global markets. Using one etoro account, customers get access to trading, investing, wealth management, and neo-banking. In 2026, etoro rebuilt its mobile app and built a new desktop platform for active traders largely with Claude, then carried the same way of working into its internal agents and its brand.

## With Claude, etoro:

- Rebuilt its entire mobile app on a modern React Native stack in months instead of years, with most of the new code written with Claude Opus 4.8
- Launched etoro Edge, a pro-grade desktop platform for active traders, with all of its code written by AI and every change overseen by engineers
- Put more than 20 of its own agents, built on Claude Code, to work across architecture, IT operations, DevOps, banking, finance, and marketing
- Launched its “Know better” rebrand in ten weeks versus 6+ months, using Claude for research and strategy and Claude Design to build pages and components in Figma

## The challenge

## An AI-first roadmap on a conventional build timeline

etoro had ambitious plans for 2026. The company set out to rebuild its mobile app, launch a pro desktop platform for active traders, open an App Store to outside developers, and carry a new brand across the world. Every piece had to work across trading, investing, wealth management, and neo-banking, and hold up to regulators in multiple markets. “The ambition is not to build a trading app with AI added to it,” said Yoni Assia, etoro’s founder and CEO. “It is to build an intelligent financial ecosystem where people can access the tools and capabilities they need in one place.”

On a conventional schedule, that plan would have taken years. etoro’s original app represented roughly 500 years of engineering work, and a rebrand at that scale typically takes well over a year. etoro has built its business on arriving early, as exemplified by their early moves in social investing and crypto, and a multi-year build would have meant arriving late to AI.

The bottleneck showed up early. After Assia began running his own fleet of Claude agents in January, non-developers using the same agents were shipping working prototypes faster than the engineering team could review them. The hard part was now turning those ideas into reviewed, compliant product at the pace the plan required.

## The solution

### Claude Opus to build, Claude Code at the center of every agent

etoro’s engineers made the first call in January 2026. “We realized that Opus was good enough to do a big part of the initial building process,” said Assia. The team selected Claude Opus 4.6 and Claude Opus 4.8, working through Claude Code, to write most of the new mobile app. What set Claude Opus apart was judgment. “We feel it has the best taste and decision-making capabilities,” Assia added.

The same reasoning shaped how etoro rebuilt its internal agents. Its first fleet ran on an open-source framework, and that experience showed the team where the hard work sits. “Being early taught us the hard truth: the demo is easy, the loop is everything,” the team explained. So etoro put Claude Code at the center of every agent rather than maintaining that loop itself. “The engine is Anthropic’s full-time job, and it improves every week,” Assia noted. That left etoro’s engineers to build what only they could: how agents route work, delegate to each other, judge their own output, and stay safe.

Code merges through human review, automated code review checks each pull request for gaps against the spec, and agent changes run through a gated lane so nothing takes effect without approval. New agents pass the same gate. Each is code in etoro’s repository, so the engineering team signs off through a pull request that must pass CI, and every production deploy also needs agents to test the release. What an agent learns stays more fluid, because its memory changes as it works. The team is direct about what that process catches. Claude is “sometimes confidently wrong about our own conventions,” Assia acknowledged, and tests, code review, and staged rollouts catch those slips before they ship.

### A replacement app in months, and a pro platform by July

The mobile rebuild moved etoro’s app onto a modern React Native stack, and a small hybrid team of engineers and Claude shipped the complete replacement on time. Assia called it the best app etoro has built. “Engineers spend their day directing and reviewing instead of typing,” he said, “and we were able to do a full rebuild in months instead of years.”

etoro Edge took the approach further. Edge is a customisable desktop workspace that brings market monitoring, research, trading, and portfolio management together for active traders, and the team let agents start it. “We ran a process where agents built the whole skeleton of the app autonomously for one week,” Assia explained, “before we (aided by our agents) took over and refined it.” Three engineers and Claude then carried Edge through thousands of commits from May to its July launch. According to etoro, AI wrote all of Edge’s code, with engineers overseeing every change, and a platform like Edge would once have taken more than a year to build.

### Twenty agents across the company

The platform behind etoro’s internal agents shows the same change in what a small team can build. One engineer, pair-programming with Claude, took it from the first line of code to company-wide production in ten weeks, shipping ten releases in nineteen days at peak. Before Claude, this would have taken years. More than 20 agents now work alongside architects, IT operations, DevOps, banking, finance, and marketing, each with its own identity, memory, and sealed environment. That separation is what lets a regulated company trust them. “The neo-banking agent and the marketing agent can’t touch each other’s world, by architecture, not by promise,” as Assia put it.

### Know better, built the same way

etoro applied the same approach to how it looks and sounds. Selling an AI-first product, in etoro’s view, only works if the company uses AI on its own work too. The “Know better” rebrand had to cover more than 22 websites and the localized work beneath them, compliant in every territory. With brand-implementation partner Curious Endeavor, etoro’s teams ran the research and strategy on custom methods built with Claude, then the full implementation through Claude Design.

Compliance became part of how the work gets made instead of a final legal pass. “What would normally take many months went from nothing to a working operation in about ten weeks,” Assia said. “AI didn’t replace anyone. It gave etoro’s marketing team better tools.”

## The outcome

## A full rebuild in months instead of years

etoro rebuilt its mobile app in months rather than years, three engineers with Claude took Edge from a one-week, agent-built skeleton to a July launch, and the rebrand launched across more than 22 sites in ten weeks. Edge usage has grown every month since launch.

When etoro’s software architects needed 577 repositories mapped to business domains and owners, their agent did the mapping, built a verification program, and messaged each architect to review the results. When a team asked for a capability that didn’t exist yet, the agent shipped it the same day, and the first automated monitoring sweep flagged 25 hidden issues before a single user noticed them. Before the agents, production issues surfaced through customer reports or manual log checks. Now agents watch the logs and every release, and most of what they find is fixed within hours.

AI now sits at the center of how fixes reach traders. AutoBuilder takes a Jira ticket to a shipped feature, and AutoFix picks up bugs in the new mobile app and resolves them unattended. According to etoro, bug fixing is 19 times faster, 2.5 hours against 48, and the most requested fixes reach users’ phones in one to five days. Traders on Edge report bugs from inside the platform, and most fixes land within a day. When a fix goes live, Edge asks the trader whether it worked, and nearly all say yes. Since February, etoro has delivered more than 450 features and 6,000 major code changes.

Assia’s advice to engineers who think their codebase is too old or too regulated is to start small. “Start with one real bottleneck,” he explained. “Give Claude the relevant context, ask it to map the system, propose changes and write tests, then let engineers review, approve and own the result.”

He sees the rebuild as a beginning. “Claude is changing more than how quickly we write code,” he added. “It is changing how quickly we can learn, build and turn an idea into something real for our users.”

## Related stories


### Driving Growth in Private Markets with Claude and Amazon Bedrock


### MVB Bank gives its teams 87,000 hours back with Claude


### How Capitec uses Claude to safely serve 26 million bank clients


### Transforming e-commerce in Latin America
