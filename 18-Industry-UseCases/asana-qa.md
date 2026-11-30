---
title: "Asana Claude Managed Agents case study | Claude by Anthropic"
source_url: "https://www.claude.com/customers/asana-qa"
category: "18-Industry-UseCases"
fetched_at: "2026-11-30T06:32:24Z"
tags: ["agents", "case-studies"]
---

# How Asana built AI Teammates on Claude Opus 4.6

[Try Claude](https://claude.ai)

Case Study: Asana

Read more about how Asana supercharges work management with Claude.

[Read more](asana.md)

Asana recently launched [Asana AI Teammates](https://asana.com/product/ai/ai-teammates), powered by Claude Opus 4.6 **a**nd [Claude Managed Agents](https://claude.com/resources/articles/claude-managed-agents). We sat down with Arnab Bose, Chief Product Officer at Asana, to discuss his thoughts on collaborative agents and why Asana chose Claude as their model layer.

## How does Asana think about the role of collaboration in AI agents?

**Bose:** The assumption in the market is that collaboration is a constraint on autonomy. We think that’s backwards. We’ve seen autonomous agents struggle with work-related tasks they’re given, not because the models aren’t smart enough, but because the agents lack the context to execute well.

The industry defaulted to individual-first because it’s the easiest problem to solve technically. What breaks at enterprise scale is coordination. AI actually increases the coordination tax. With an AI agent, a marketing manager can draft a brief in five minutes, but they still run into bottlenecks with rounds of reviews and syncing with a launch timeline that multiple teams depend on. When every person has their own AI assistant working independently, you create more fragmentation, not less. Collaboration is what makes real autonomy possible.

## How do AI Teammates actually work within Asana? Walk us through the experience.

**Bose:** It’s designed to feel like adding a new team member, but one that’s fully onboarded on Day 1. An AI Teammate has its own Asana account, just like any other colleague. You assign it a task, @mention it in a comment, or trigger it through a workflow rule, and it goes to work.

Take our Campaign Brief Writer. A marketer creates a request with the objective and target audience. The AI Teammate picks it up, pulls relevant context and drafts a structured brief the team can review. What used to take days of back-and-forth becomes a fifteen-minute review cycle. The key difference is that AI Teammates don’t generate and disappear. They operate within the same project structure, permissions, and workflows your team already uses.

Building a custom AI Teammate doesn’t require engineering resources or technical expertise. You describe the role, give it instructions, and point it at the right projects. A compliance team can stand one up to review submissions against regulatory checklists. An HR team can build one to triage employee requests.

## Why did Asana choose to build AI Teammates on Claude?

**Bose:** We evaluated available models carefully—AI Teammates uses a multi-agent architecture, and we use different models to accomplish different takes. The most important is the top-level agent responsible for coordinating a Teammate’s efforts, and here Claude stood out for the quality of its reasoning, particularly when it comes to understanding nuanced, context-rich work scenarios. Work management isn’t just about processing text. It requires interpreting goals, understanding dependencies between tasks, recognizing what’s blocking progress, and communicating clearly with the humans in the loop. By using different Claude models in the various subagents, we’re able to optimize for speed, reasoning power, or balance between the two—whatever it takes to move work forward.

We’ve been especially impressed by its ability to handle multi-step workflows, for instance, an AI Teammate that reviews an entire project’s task history, identifies patterns in what’s falling behind, and drafts a targeted status update with recommended next steps. That level of synthesis and judgment is what sets Claude apart. Claude Managed Agents removed a lot of the undifferentiated heavy lifting for AI Teammates. That let our product team stay focused on the things only we can build—enterprise-grade integration with how teams actually work in Asana.

## Your team has been building on Claude for a while now. Were there capabilities in Claude that changed something you couldn’t have built a year ago?

**Bose:** We were early Claude adopters. In our experience, advancements in more recent models show that Claude excels at instruction following, with careful attention to detail that ensures our customer requests are followed to the letter and no further. This means that you can trust your AI Teammates won’t surprise you by going beyond what you ask. Claude is also the best trained model at using Agent Skills, and we’ve used Skills to dramatically cut development time for core features like document editing in Microsoft Sharepoint & OneDrive. By combining Claude with the data in Asana Work Graph, AI Teammates are able to go from very basic customer requests to surprisingly complete pieces of work.


## Can you share a specific example of how an AI Teammate fits into a team’s regular workflow?

**Bose:** Cross-functional launches are inherently complex. Marketing, product, engineering, and enablement are all working toward the same date. The coordination overhead is massive.

The Launch Planner AI Teammate takes on that coordination layer by living inside the workflow. It monitors progress across workstreams, flags dependencies, reports on status, and proactively surfaces what needs attention. Now the human program manager goes from spending hours stitching together spreadsheets to reviewing a structured summary and making decisions.

**Anthropic: CIOs are worried about agent sprawl: too many bots, no visibility, unpredictable costs. How should enterprises be thinking about governance?**

**Bose:** That concern came up in nearly every early enterprise conversation. CIOs told us they had dozens of point-solution bots scattered across departments. There’s no single view of what the AI was doing, and nobody could answer “what happens if something goes wrong?”

Three principles shaped our approach. First, admins control whether users can access AI Teammates, and users control which ones are active, what they access, and what actions they take. Second, every action is recorded in task history, so it’s visible and auditable. And finally, customer data is never used to train models, so you don’t need new governance policies to use AI Teammates.

**Anthropic: Where should an agent act on its own, and where should it always come back to a human?**

**Bose:** Our principle is that AI Teammates should be autonomous on execution, but humans own the decisions. Drafting a brief, triaging requests, flagging compliance gaps — that’s execution work the AI Teammate handles on its own. When there’s a judgment call, it surfaces the decision to a human with the context they need. Teams can adjust how much autonomy an AI Teammate has based on the stakes involved.

**Anthropic: What’s the vision for where AI Teammates go from here?**

**Bose:** Over time, we see AI Teammates becoming more capable across complex multi-step and multi-app workflows, learning from team patterns, and proactively identifying opportunities to move work forward by integrating with additional applications that Enterprises use. And we’re going to make them even smarter by using Agent Skills to extend and systematize the work that Teammates are able to do. The vision is that people spend their time on the creative, strategic, high-judgment work that drives the business. Not AI that replaces people, but AI that works alongside them as a true teammate.

Introducing Claude Opus 4.6

We’re upgrading our smartest model. The new Claude Opus 4.6 improves on its predecessor’s coding skills. It plans more carefully, sustains agentic tasks for longer, and features a 1M token context window.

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
