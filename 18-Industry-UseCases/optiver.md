---
title: "Optiver Claude Code case study | Claude by Anthropic | Claude by Anthropic"
source_url: "https://www.claude.com/customers/optiver"
category: "18-Industry-UseCases"
fetched_at: "2026-12-11T06:26:10Z"
last_modified: "Fri, 11 Dec 2026 06:18:12 GMT"
tags: ["case-studies", "claude-code"]
---

# Optiver stays at the technology frontier with Claude

[Try Claude](https://claude.ai)

Industry:  
Financial services

Company size:  
Large

Product:  
Claude Code

Location:  
EMEA

4x faster

Time to connect Optiver to a new exchange

~90%

Of agent-written connectivity code ready for engineer review

Optiver is a global technology- and research-driven trading firm that provides liquidity across more than 100 exchanges using its own capital. Founded in 1986 on the floor of the European Options Exchange in Amsterdam, the firm now has 2,000 people writing code across engineering, trading and research across APAC, the US and EMEA. Together, they develop the models, systems and strategies behind more than 10 million trades a day. Teams now build with Claude, from exchange connectivity to backtest optimization.

### With Claude, Optiver:

- Connects to a new exchange in about one week instead of four
- Gets about 90% of agent-written connectivity code ready for review
- Reduced developer time on certain large scale exchange connectivity projects from about 2 years to 60 – 90 days
- Completed a C to C++ migration of roughly 10 million line changes in months versus several years
- Cut the memory its backtests use by 30% in early results
- Has opened agentic AI tools, including Claude, to every employee

## The challenge

### Four weeks of near-repeat work per exchange

To trade on an exchange, Optiver’s systems must connect to it, and each exchange has its own version of the protocols that carry orders and prices. Every connection needs a session-management component, the software that handles login, heartbeats, message sequencing and error recovery. Before coding agents, building one took about four weeks of reading the protocol, building, testing, expert review and exchange certification. “Most of it felt like work we’d done before, but never quite identically, so the repetition never fully collapsed into reuse,” said David Gross, Head of Options Technology at Optiver.

Each of those weeks had a cost, because Optiver can’t quote on an exchange until it is connected. An error in the connection can send unintended orders to market, so getting it right matters more than getting it live sooner. In a regulated, competitive market, safety and accuracy come first, so any faster process had to clear the same quality bar.

## The solution

### Claude Code, held to Optiver’s own bar

Optiver’s engineers had used AI coding tools for 2 years before a step change in late 2025: “Claude Code was an adoption moment that we hadn’t seen before, even with the existing coding agents that we had,” explained Pat Cooney, Head of Platform Engineering.

What set Claude apart was consistency. “Plenty of models can do any individual step in this pipeline,” said Lance Braunstein, CTO at Optiver. “Far fewer will do fifteen steps in sequence and still be right at the end, and that’s what long-horizon engineering work demands.” Optiver also values output that flags uncertainty over a plausible guess, because in exchange connectivity a mistake that slips through review reaches the market.

Engineers reach Claude through Optiver’s model gateway, inside infrastructure the firm already governs, and every new model runs against a fixed evaluation suite before work moves to it.

### A new exchange in about a week

Optiver piloted the approach in May on a single exchange connection, using Claude Code with Claude Opus 4.6 and then Opus 4.7 inside a Python framework of its own. Agents got the exchange’s protocol specification and tools to build the component. Their output was checked against captured message traffic and non-production tests and reviewed by engineers before exchange certification.

The first goal was one complete connection at that bar. Early attempts fell short, including an agent that reported success when it hadn’t. Optiver pushed for speed only once the pipeline cleared the bar, so every week saved came at the same standard of accuracy.

In September the team moved to more complex connectivity components, using Claude Code with Claude Fable 5, Fable 5.1 and Opus 5.5 and skills from Agent Workbench, Optiver’s internal AI platform. Claude reduced manual testing, found bugs and read exchanges’ developer documentation. Fable was the clearest step up: it kept going when testing hit infrastructure problems, and it followed the team’s skills without the heavy harness the May pilot needed. Each model generation has let Optiver take on harder work with less scaffolding. Compared with a year ago, building and maintaining exchange connectivity work that would have taken about two years of developer time now takes 60 to 90 days.

### A code migration at a scale Optiver had never attempted

Almost all of Optiver’s software is written in C++. One large options trading system was the exception: it was written in C, an older language, so it couldn’t easily share code with the rest of the firm. Optiver decided to rewrite it in C++.

Moving it meant teams across Optiver could build on each other’s work instead of maintaining separate versions of the same code, and engineers joining the firm would find one familiar language everywhere.

Doing that by hand would have meant years of repetitive edits. Instead, engineers used Claude Code to build a tool that rewrote the code automatically, and it made nearly all of the roughly 10 million changes. When tests caught a problem, coding agents fixed it, and agents also did most of the code review while engineers checked their work. One engineer oversaw the whole project, which took several months. Optiver estimates the same job would have taken several years just two years ago.

“Claude Code made this migration possible,” said David Gross, Head of Options Technology. “We would simply never have started such a massive project without it. To this day, this remains by far the largest codebase transformation we’ve undertaken.” Optiver now has a repeatable way to modernize its other large codebases.

### From engineering to research

Handling harder work with less scaffolding has carried Claude into Optiver’s research. Backtesting is core to any quantitative trading firm: it replays historical market data through a trading model to see how it would have performed, and the runs are memory-hungry. Finding waste used to start with an engineer’s hunch. Now engineers set the goal, and Claude uses Optiver’s internal profiling tools to measure, trace and fix the inefficiencies itself. In early results, backtests use 30% less memory, so more of them run on the same machines.

## The outcome

### A four-week job done in one week

Connecting to a new exchange now takes about one week instead of four, according to Optiver, a 75% cut in time to market. About 90% of agent output was ready for engineer review, with 10% needing cleanup. Optiver has since improved the process with the latest models, so it can quote on new exchanges even sooner.

Beyond engineering, every Optiver employee now has access to Claude, and AI champions help colleagues find uses and build skills. “It allowed people to adopt the same tooling that developers were using,” added Michael Lepa, Head of Technology Ecosystem and Innovation.

Optiver is building on this through Tech 2030, an internal strategy led by Braunstein that aims to give Optiver reusable platforms and faster research, bring agentic workflows into engineering, research and core operations, and let engineers turn their ideas into live impact in the markets. Claude is one of the technologies helping Optiver work toward that goal.

## Related stories


### MVB Bank gives its teams 87,000 hours back with Claude


### How Capitec uses Claude to safely serve 26 million bank clients


### etoro rebuilds its apps, agents, and brand with Claude


### Transforming e-commerce in Latin America
