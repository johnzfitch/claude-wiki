---
title: "How T-Mobile engineers use Claude Code | Claude by Anthropic"
source_url: "https://www.claude.com/customers/t-mobile"
category: "18-Industry-UseCases"
fetched_at: "2026-12-20T06:24:09Z"
last_modified: "Sun, 20 Dec 2026 06:21:20 GMT"
tags: ["case-studies", "claude-code", "mobile"]
---

# How T-Mobile engineers use Claude to work across the systems behind every tap

Millions of customers count on T-Mobile’s T-Life app, and behind every tap sit thousands of connected systems. T-Mobile’s engineers work with Claude to understand how these systems fit together so they can keep simplifying the customer experience. Now they can trace what breaks in minutes and ship new features twice as fast, including products like T-Mix.

[Try Claude](https://claude.ai/)[Contact sales](https://www.claude.com/contact-sales)

## One app, thousands of systems

**32 million**People who open the T-⁠Life app every month.

With over 100 million installs in the U.S., T-Mobile’s T-Life app serves as a central hub for customer engagement. Every month, 32 million people open the app to add a line, upgrade a phone, change a plan, or pick a benefit. Each tap sets off a lot of work the customer never sees. For example, adding a phone alone means issuing a SIM card, provisioning the device on the network, assigning a number, and updating the account. Thousands of systems from T-Mobile, its network, and its partners sit behind these interactions, built at different times, through acquisitions, and for different uses. And “all of them have to show up perfectly for every customer,” says Jeff Simon, T-Mobile’s Executive Vice President and Chief Information Officer.

Since most of the customer experience is digital, Kevin Lau, Vice President of Experience Engineering at T-Mobile, sees his software engineers as serving customers as directly as the teams in stores and on care calls. But with the scale and complexity of T-Mobile’s systems, tracing the root cause of a customer issue was often slow and difficult.

Launching T-Mix, a product that lets customers pick the benefits that matter to them, only heightened the challenge, because it required changes to many of these systems at once. For T-Mobile, moving away from one-size-fits-all plans meant rethinking how wireless commerce works, from configuring plans and promotions to processing orders and integrating with partners. Before AI, Simon says, a launch like T-Mix would have taken many times longer.

## From a weekend test to a new way of working

T-Mobile’s engineering teams were already experimenting with Claude in how they build, operate, and secure software. When one of Simon’s engineering leaders showed him a team using it across the software development lifecycle, he wanted to see it for himself. So he spent the weekend testing it, pointing Claude at one of T-Mobile’s most complex systems. By Monday, Simon says, he knew Claude would change how T-Mobile builds software.

Before Claude reached every engineer, it had to clear T-Mobile’s own reviews and governance processes, which Simon says were there to “get confidence in the safety and security of Claude.” Then T-Mobile rolled it out as fast as it could. What began as experimentation within a few engineering teams quickly expanded across the existing software engineering organization, equipping engineers with new capabilities.

Now T-Mobile’s engineers can see and work across systems. They start by asking Claude to build a knowledge graph of a system, then use it to see how neighboring applications behave before they change anything. Most of that work happens in Claude Code, which fits into the terminal where engineers already work. Engineers who once knew one system can now work across many “in a way that wasn’t possible a year ago,” Simon says. That shows up in two places: what T-Mobile builds, and how fast it fixes what breaks.

## Shipping new experiences like T-⁠Mix in months

**Teams behind T-⁠Mix**EngineeringProductRetailCareOperations

To build T-Mix, engineers used Claude to work through everything from the code behind plans, orders, and partner integrations to past defects and the dependencies between those systems. In NexCode, T-Mobile’s in-house development platform for T-Life, Claude worked with them from requirements to release, through design, coding, and testing, while teams remained responsible for the decisions and engineering behind the launch. With closer collaboration across engineering, product, retail, care, and operations, T-Mix reached customers in just a few months.

The same approach now runs through every T-Life release. Turning a specification into code has gone from days, sometimes a week, to hours, Lau says. Claude reviews new code as it’s written, and 70% of critical issues are now caught at the first level of review, before customers see them. Together, that means T-Mobile ships new features twice as fast.

## Finding and fixing customer issues in minutes

**Hundreds of times a day**How often the MIRA loop now runs.

Some problems only show up once customers are in the app. When a customer reports one in T-Life, the report goes to MIRA, T-Mobile’s system for issues in production. Triage agents built on Claude review system logs and diagnostic information, trace the issue through T-Mobile’s systems and code to its root cause, and open a merge request with a proposed fix for the developer who owns that code. An engineer reviews and approves every fix; T-Mobile calls it “an AI-assisted engineering workflow, not unattended shipping.” For straightforward API failures, MIRA has cut the time it takes to find the root cause by more than half. The loop now runs hundreds of times a day, and engineers approve a growing share of what Claude proposes.

Lau’s aim is to fix each problem for good. When a customer calls because they couldn’t set up home internet, engineers can trace the call to the step they tried in the app and “back to the line of code that broke it.”

## The results

- 70%

  of critical issues caught at the first level of review

  Before customers see them

- 2x

  speed of shipping

  New T-⁠Life features

- \>50%

  less time to find the root cause

  For straightforward API failures

T-Mix, NexCode, and MIRA are all part of the same technology transformation at T-Mobile, and the next problems are only getting harder. Finding the line of code that broke is one thing, Lau says; finding what in T-Mobile’s development process let it happen is another. His team is taking those problems on with the most capable Claude models, because “those are solving the root issues … It’s just they’ve been impossible up until now.” In MIRA, the gains already show with each new model: “fixes are shipping to customers faster and more accurately as the Claude models get better,” Simon says.

Lau says the team isn’t where it wants to be yet. But Claude has already become what Simon calls “a core part of the team that we count on every day.” For the millions of Americans who rely on T-Life, that means a simpler experience, more choice, and an app that keeps getting better.

## Related stories


### Stripe deploys Claude Code to 1,370 engineers with zero-configuration enterprise rollout


### Rakuten accelerates development with Claude Code


### Palo Alto Networks accelerates secure software development with Claude and Google Cloud


### How Ramp’s engineering operates at hyperspeed with Claude Code

## Count on  Claude

Hear from the teams who count on Claude for their most important work.

[Contact sales](https://www.claude.com/contact-sales)[Try Claude](https://claude.ai/)
