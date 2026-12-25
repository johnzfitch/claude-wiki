---
title: "How Capitec uses Claude to safely serve 26 million bank clients"
source_url: https://claude.com/customers/capitec
description: "Capitec cut call-center handling time by about 30%. Read the case study to see how they use Claude."
updated: 2026-12-04
---

# How Capitec uses Claude to safely serve 26 million bank clients

- **Industry:** Financial services
- **Company size:** Large
- **Product:** Claude Code
- **Partner:** AWS
- **Location:** EMEA
- **About 30% less call-center time** with Capitec Pulse working out why a client is calling before anyone answers
- **One engineer, four months** to rebuild internet banking with Claude Code

Capitec is one of South Africa’s largest banks by client volume, serving over 26 million clients. Just over half of those clients do nearly all of their banking through the Capitec app rather than in a branch. Keeping that app running falls to around 150 engineers, part of a technology team of about 1,000, who rebuilt it on Amazon Web Services (AWS) after years of strain. Capitec has since adopted Claude across the whole business, from Claude Enterprise on the desks of HR and marketing to Claude Code in the hands of engineers, and in the agents, running on Amazon Bedrock, that pick up when a client calls, so that every part of the bank can serve their clients better.

## With Claude, Capitec:

- Cut call-center handling time by about 30% and raised client satisfaction by roughly 35% with Capitec Pulse, which runs on Claude through Amazon Bedrock and works out why a client is calling before the call connects
- Rebuilt internet banking to staff pilot in four months with a single engineer and Claude Code
- Runs Claude against 600 production Amazon Aurora PostgreSQL databases through read replicas and a cost-checking proxy, with no AI-caused incident to date
- Screens every code commit with Claude before a senior engineer sees it, sending back at least half that miss the quality bar
- Leads with working prototypes that HR and marketing teams build themselves in an afternoon

## The challenge

### A day a week for building products

A few years ago, Capitec’s systems started reaching their limits. Capitec had built them to serve perhaps five or ten million clients comfortably, and they were now carrying 26 million. “We were at the edge of what the systems would yield,” said Andrew Baker, Group CIO at Capitec. Rebuilding on AWS ended the run of month-end outages, but support still consumed most of the engineering team’s time. “Seventy percent of our time was audits, support, uptime, what happened to this,” Baker said. “And then we would try and do a day a week worth of product development.”

Capitec entered 2026 convinced that AI could change that balance, and chose six experiments to find out how. Before it could run any of them, it had to answer a harder question. How could a bank let a model near its production systems without risking a database-driven outage?

## The solution

### Asset protection first

Capitec made its backbone safe for AI before it built anything with AI. “The biggest thing we didn’t do is focus on asset creation,” Baker said. “We focused on asset protection.”

The AWS rebuild had already separated the systems that write data from the systems that read it. Capitec’s own engineers built the bank’s guardrails on that split. At present, no model can reach a system that writes data, so Claude queries read replicas instead, and every query passes through a proxy that Capitec built and open-sourced to estimate its cost and reject anything too expensive. The set-up now protects 600 Amazon Aurora PostgreSQL databases. “It can’t drop tables, it can’t delete, it can do nothing, and it cannot shock our ecosystem,” Baker said. “We’ve never had an incident caused by AI to date.”

With the guardrails in place, Capitec let people choose their own tools. Engineers chose Claude Code, and many were asking for Claude Code before the bank rolled it out. “From a software development perspective, Anthropic was way ahead,” Baker said. “The decision to use Claude wasn’t even a decision.” HR, marketing and the rest of head office moved to Claude Enterprise the same way. “We don’t tell people what tool they should use,” Baker said. “They just use it.” Developers work in Claude Code through Claude Enterprise, while Capitec’s own servers reach Claude through Amazon Bedrock.

### One engineer rebuilds internet banking with Claude Code

For an app-first bank, internet banking is a second digital channel, and every year Capitec resolved to fix it and never found the people. Recently, Capitec decided it was time to prioritize rebuilding and made internet banking one of the six experiments. The experiment came with one condition. A single engineer would rebuild it with Claude Code, so that the bank could learn what one person and a coding agent could do together.

The engineer had never seen the codebase, and he spent his first week questioning whether the mission was possible. Then he attached the repository to Claude Code and started working through it. Within four months he had chosen a framework, planned how to take the system apart, and decided to retire the old internet banking APIs in favor of the app’s more modern backend. “What he showed me after a month, I was truly shocked,” Baker said.

The build reached the staff pilot, and six engineers hardened it for release in November 2026. The bank learned as much about people as about code. “The engineering challenge was easier than the human challenge,” Baker said. “We weren’t braced for the fact it was going to be successful.”

### Delivering better client service on calls

Before Capitec Pulse was introduced, clients who called were asked questions to work out the reason for the call.

Capitec Pulse turns that call around. Clients call from inside the app, already logged in, over a voice service built on Amazon Connect. In the seven seconds it takes a caller to move through the menu, agents built mainly on Claude Haiku and Claude Sonnet, running on Amazon Bedrock, assemble a picture of what has probably gone wrong, and the person who answers opens with it. “We would say, hey Eduardo, I see you are trying to increase your limits. Would you like me to help you?” Baker said. Where the system cannot anticipate the problem, it stays quiet. “Let’s either be accurate or say nothing,” Baker said. Capitec Pulse holds that picture in memory and destroys it the moment the call ends.

### Leading with prototypes

Across head office, the change is in how an idea travels from the person who has it to the engineer who builds it. “Half the problem of an organization is context transfer,” Baker said. A head of marketing used to describe an idea in a meeting, and engineers built something that was never quite right. Now marketing arrives with a prototype, built in five hours with Claude, and Baker can see exactly what they mean. HR brought him its idea for performance insights the same way, as a working heat map rather than a requirements document. “We now lead with AI-driven prototypes instead of complex business requirements documents,” he said.

> “It can’t drop tables, it can’t delete, it can do nothing, and it cannot shock our ecosystem. We’ve never had an incident caused by AI to date.”
>
> — Andrew Baker, Group CIO, Capitec

## The outcome

### Faster for clients, safer for the bank

The clearest results are the ones clients feel. Capitec Pulse cut call-center handling time by about 30% and client satisfaction rose by roughly 35%. Internet banking reached a staff pilot in four months with a single engineer. Behind both results sits an AI estate that has never caused an incident across 600 production databases.

Engineering has changed pace as well. Commit and pull request volume has grown roughly tenfold, so Claude screens every code commit before a human reviews it and sends at least half back for falling short of the bank’s standards. “We engineered all of Capitec’s backbone to be AI tolerant,” Baker said. Faults the team would once have left alone now get investigated. When one message out of a billion in a day was delayed by three seconds, Claude Code mapped the environment and found the cause, and auditors now query Capitec’s log systems through Claude themselves rather than waiting for an engineer to find the file.

Internet banking went to production in November, and the bank is investing heavily in agentic testing, where Claude has already found faults no human tester would have tried. “The stuff that we get to now, we couldn’t have dreamt of getting to,” Baker said.

> “From a software development perspective, Anthropic was way ahead. The decision to use Claude wasn’t even a decision.”
>
> — Andrew Baker, Group CIO, Capitec
