---
title: "Stripe Claude Code case study | Claude by Anthropic"
source_url: "https://www.claude.com/customers/stripe"
category: "18-Industry-UseCases"
fetched_at: "2026-11-30T06:32:50Z"
tags: ["agents", "case-studies", "claude-code"]
---

# Stripe deploys Claude Code to 1,370 engineers with zero-configuration enterprise rollout

[Contact sales](https://www.claude.com/contact-sales)

Industry:  
Software

Company size:  
Large

Product:  
Claude Code

Location:  
North America

1,370 engineers using Claude Code

enabled company-wide

10,000 lines of code migrated in 4 days

A Scala-to-Java migration using Claude models that would have taken an estimated 10 engineering weeks by hand

Claude Code

Anthropic's agentic coding tool. Claude Code understands your codebase, edits files, runs commands, and helps you ship faster.

[Read more](../15-Claude-AI-Features/product-claude-code.md)

How enterprises are building AI agents in 2026

New research from 500+ technical leaders reveals how enterprises are deploying AI agents—and why 80% already report measurable ROI.

[Read more](https://claude.com/resources/articles/how-enterprises-are-building-ai-agents-in-2026)

[**Stripe**](https://stripe.com) builds financial infrastructure for the internet, powering payments for millions of businesses worldwide. The company’s developer infrastructure team ensures that Stripe engineers have the most productive experience of their careers through tooling and platform capabilities.

## With Claude, Stripe:

- Deployed Claude Code to 1,370 engineers with a zero-configuration setup that works immediately on every developer’s machine
- Migrated 10,000 lines of Scala to Java in four days, a project estimated at ten engineering weeks without AI assistance
- Collaborated with Anthropic to produce a signed enterprise binary, solving security concerns that had initially blocked deployment
- Created an education program that reframed AI assistants as capable new engineers who need context, not replacements who work autonomously
- Built a foundation for AI-powered agents focused on maintaining Stripe’s 5.5 nines of reliability

## The challenge

Stripe needed a CLI-native coding assistant that met [enterprise security requirements](enterprise.md). For Stripe’s developer infrastructure team, led by Scott MacVicar, the challenge wasn’t choosing a single winner; it was enabling engineers to find the tools that fit their individual workflows while maintaining enterprise-grade security.

“Things are rapidly evolving here,” said MacVicar, who runs Stripe’s developer infrastructure group. “We’re really just going broad and haven’t started doing any consolidation.” The team enabled six different coding assistants, recognizing that different engineering personas gravitate toward different interaction models. Infrastructure engineers prefer command-line tools. Product engineers want in-editor experiences. Forcing everyone into one tool would mean leaving productivity on the table.

But breadth created its own problems. Enterprise security requirements meant Stripe couldn’t simply let engineers install whatever they wanted. Supply chain attacks are a real concern, and random JavaScript packages on corporate laptops posed unacceptable risk.

## Claude Code enables zero-friction adoption

The path to deployment required collaboration. MacVicar worked directly with Anthropic to produce an enterprise binary version of Claude Code, a process that took two to three months of testing and iteration. The result was a signed binary that could be deployed safely across the organization, bypassing the npm dependency chain that had posed security concerns.

## Treating AI assistants like capable new engineers

“We came up with our internal distribution mechanism,” MacVicar explained. “It’s pre-installed on everyone’s laptop. It’s pre-installed on everyone’s development box. It’s pre-configured with the rules, the tokens, the authentication. It just works out of the box so no one has to go make an account or read all the configurations.”

This philosophy extends to all of Stripe’s developer tooling: engineers shouldn’t spend time reading manuals or figuring out ideal configurations. The infrastructure team handles that complexity so developers can focus on building. Claude Code found its niche among developers who wanted a capable assistant that fit into their existing command-line workflows without requiring them to switch editors.

The biggest challenge hasn’t been technical—it’s been educational. Engineers initially approached AI assistants with unrealistic expectations, treating them as replacements rather than collaborators.

“People think it is a replacement for themselves and then don’t quite give it the right amount of context,” MacVicar said. The team developed a mental model that resonated: think of AI as a “new, capable engineer that knows all the programming languages but lacks business context, doesn’t understand your codebase, and doesn’t know the Stripe way of doing things.”

This framing changed how engineers prompted their AI assistants. Instead of expecting magic, they learned to provide context: point to documentation, show example code, explain architectural patterns. The team reinforced this through engineering all-hands presentations, dedicated training sessions, and strategically placed “hint buttons” throughout internal tools. Local examples proved more effective than centralized training. Teams that discovered effective prompts for their specific codebases shared those patterns within their groups, creating organic knowledge transfer. For MacVicar’s team, this education work is as important as the tooling itself. This approach to onboarding, treating AI as a collaborator that needs context rather than a replacement, reflects how Stripe and Anthropic see the future of AI-assisted development.

## The results: Building towards AI agents for reliability

Engineers report higher satisfaction with their tooling. While the team hasn’t isolated metrics attributable to any single AI assistant, the signals are positive across the board. One concrete example: a team used Claude models to migrate 10,000 lines of Scala to Java in four days, a project estimated at ten engineering weeks by hand. The migration enabled a newer version of the JDK, enabling performance improvements that had been stuck behind the manual effort required. “Sentiment’s up,” MacVicar said. “People like it. The vibes are good.”

The real ambition lies ahead. Stripe maintains 5.5 nines of reliability, and MacVicar sees AI agents as the path to even higher standards. “If we rely on a human doing something, those are measured in minutes. If we have an agent doing it, we can measure that in seconds.”

The team is exploring Claude’s agent SDK to build specialized tools focused on incident detection and resolution. In a business where downtime directly impacts customers’ revenue, shaving minutes off response times translates to real value.

MacVicar frames the opportunity in four quadrants: humans only, humans with agents, agents with humans, and agents only. “We’re pushing things into humans with agents and agents with humans,” he said. “The desire is to get to that top quadrant of agents only.”

For now, Stripe continues learning what works across its suite of AI tools. The investment in broad enablement, secure deployment, and developer education has created a foundation for whatever comes next in this fast-moving space.


### Enterprise

Security, compliance and admin controls for your whole team.

\$20

Per seat / month, billed annually.  
Usage is billed as you go at API rates, based on what your team uses. Annual commitment required. Minimum 20 seats.

[Get the Enterprise plan](https://claude.ai/create/enterprise)

Need help with your rollout? [Contact sales](https://www.claude.com/contact-sales)

[Usage limits (opens in new tab)](https://support.anthropic.com/en/articles/9797557-usage-limit-best-practices) apply. Prices shown don’t include applicable tax. Price and plans are subject to change at Anthropic's discretion.

[Usage limits (opens in new tab)](https://support.anthropic.com/en/articles/9797557-usage-limit-best-practices) apply. Price and plans are subject to change at Anthropic's discretion.

## Related stories


### A conversation with Jaclyn Rice Nelson and Pooja Brown about scaling Tribe AI on Claude


### Re-engineering how a global enterprise builds itself


### Zendesk built custom agents on Claude and reached 1 million agent executions in 7 weeks


### Supermetrics lets marketers manage ad campaigns from a conversation with Claude
