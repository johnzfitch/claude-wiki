---
title: "Building agents with Agent Skills: Equipping agents for specialized work"
source_url: https://claude.com/resources/articles/building-agents-with-skills-equipping-agents-for-specialized-work
description: "Agent Skills are folders of instructions, scripts, and resources that agents load on demand. Learn how they work and how to build one."
published: 2026-01-22
---

# Building agents with Agent Skills: Equipping agents for specialized work

Skills package domain expertise in files agents can access and apply—turning general-purpose agents into knowledgeable specialists for real work.

*Agent Skills are organized folders of instructions, scripts, and resources, built around a SKILL.md file, that agents discover and load on demand to do specialized work.*

A lot has changed since late 2024. MCP became the standard for agent connectivity with rapid adoption from industry leaders and the developer community. [Claude Code launched](../../news/2025/claude-3-7-sonnet.md) as a general-purpose coding agent. And we launched the [Claude Agent SDK](../2025/building-agents-claude-agent-sdk.md), which now provides a production-ready agent out of the box.

But as we've built and deployed these agents, we keep running into the same gap: agents have intelligence and capabilities, but not always the expertise to effectively tackle real work. This led us to [create Agent Skills](../../engineering/equipping-agents-real-world-agent-skills.md). Skills are organized collections of files that package domain expertise - workflows, best practices, scripts - in a format agents can access and apply. They turn a capable generalist into a knowledgeable specialist.

In this post, we'll explain why we stopped building specialized agents and started building skills instead, and how this shift is changing how we think about extending agent capabilities.

## The new paradigm: code is all you need

Code has become a general-purpose interface for agents, so instead of building a separate agent for every domain, we now build general agents that work through code.

We used to think agents in different domains would look very different. A coding agent, a research agent, one for finance, one for marketing—each seemed to need its own tools and scaffolding. The industry initially embraced this model of domain-specific agents. But as models improved in intelligence and agent capabilities progressed, we converged on a different approach.

We came to see code less as just a use case and more as an interface for agents to do almost any digital work. Claude Code is a coding agent, but also a general-purpose agent that happens to work through code.

Consider working with Claude Code to generate a financial report. It can call APIs for research, store data in the filesystem, analyze it with Python, and synthesize insights. All of that happens through code. The scaffolding becomes as simple as bash and a filesystem.

But general capability isn't the same as expertise. When we started using Claude Code for real work, a gap emerged.

## The missing piece: domain expertise

General-purpose agents are missing domain expertise: they reason well through new problems, but they can lack the accumulated, organization-specific knowledge a seasoned professional brings to real work.

Ask yourself, who would you want filing your taxes: a math genius figuring it out from first principles, or an experienced tax professional who's filed thousands of returns? Most people would choose the tax professional. Not because they're smarter, but because they have the right expertise.

Agents today are like that math genius: brilliant at reasoning through novel situations, but often lacking the accumulated expertise of a seasoned professional. They can do amazing things with proper guidance. However, they're often missing important context, can't easily absorb your organization's expertise, and don't automatically learn from repeated tasks.

Skills bridge this gap by packaging domain expertise in a format that agents can progressively access and apply.

## What are Agent Skills?

Agent Skills are folders that package domain expertise and procedural knowledge (instructions, scripts, and reference files) in a format any compatible agent can discover and load when a task calls for it.

```javascript
brand-style-guidelines/
├── SKILL.md
├── docs.md
├── slide-decks.md
└── apply_template.py
```

The simplicity of skills is deliberate. Files are a universal primitive that works with what you already have. You can version them with Git, store them in Google Drive, and share them with your team. This simplicity also means skill creation isn't limited to engineers. Product managers, analysts, and domain experts are already building skills to codify their workflows.

For the full reference, see the [Agent Skills documentation](../../api-guides/agents-and-tools/agent-skills/overview.md).

### What is a SKILL.md file?

A SKILL.md file is the one required file in every skill: YAML frontmatter with a name and description, followed by Markdown instructions the agent follows.

The frontmatter has two required fields, name and description:

- **Name**: Maximum 64 characters, using lowercase letters, numbers, and hyphens only. It can't contain XML tags or the reserved words "Anthropic" or "Claude."
- **Description**: Non-empty, with a maximum of 1,024 characters and no XML tags. It must say what the skill does and when to use it, because the agent matches requests against it.

The next section shows a minimal frontmatter example.

Beyond SKILL.md, the open specification defines three optional folders: scripts/ for executable code, references/ for documentation the agent loads on demand, and assets/ for templates and other resources. For the complete format, see the [Agent Skills specification](../../agent-skills/specification.md).

## How do Agent Skills work? Progressive disclosure

Skills can contain extensive information. To protect the context window and make skills composable, they use progressive disclosure: at runtime, only the metadata (name and description from the YAML frontmatter) is shown to the model.

```javascript
---
name: brand-style-guidelines
description: Anthropic's official brand colors and typography…
---
```

If Claude determines a skill is needed, it reads the full SKILL.md file. For additional detail, skills can include a references/ directory with supporting documentation loaded only on demand.

This three-tier approach means you can equip an agent with hundreds of skills without overwhelming its context window:

| Level | When it loads | Approximate token cost | What it contains |
| --- | --- | --- | --- |
| Metadata | At startup | About 100 tokens per skill | Name and description |
| Instructions | When the skill is triggered | Under 5k tokens | The SKILL.md body |
| Resources and code | As needed | None until accessed; scripts return only their output | Reference files, scripts, templates |

## Skills can include scripts as tools

Traditional tools have problems: some have poorly written instructions, the model can't always modify or extend them, and they often bloat the context window. Code, on the other hand, is self-documenting, modifiable, and doesn't need to be in context at all times.

Here's a real example: we kept seeing Claude write the same script to apply Anthropic styling to slides. So we asked Claude to save it as a tool for itself:

```javascript
# anthropic/brand_styling/apply_template.py
import sys
from pptx import Presentation

if len(sys.argv) != 2:
    print("USAGE: apply_template.py <pptx>")
    sys.exit(1)

prs = Presentation(sys.argv[1])
for slide in prs.slides:
    ...
```

The corresponding documentation in slide-decks.md simply references this script:

```javascript
## Anthropic Slide Decks
- Intro/outro slides
  - background color: `#141413`
  - foreground color: oat
- Section slides:
  - background color: `#da7857`
  - foreground color: `#141413`

Use the `./apply_template.py` script to update a pptx file in-place.
```

## Agent Skills vs. MCP: what's the difference?

Agent Skills and MCP solve different problems: MCP servers connect an agent to external tools and data, while skills give it the procedural knowledge to use those connections well.

[Skills and MCP servers work together](../2025/extending-claude-with-skills-and-mcp.md) naturally. A competitive analysis skill might coordinate web search, internal databases via MCP, Slack message history, and Notion pages to synthesize a comprehensive report.

| Option | What it provides | When it loads | Context cost | Trade-off |
| --- | --- | --- | --- | --- |
| Agent Skills | Procedural knowledge and scripts | On demand | About 100 tokens per skill until triggered | Depends on a well-written description to trigger |
| MCP servers | Connections to external tools and data | When the agent calls them | Varies | Provide access, not know-how |
| Prompts | Conversation-level instructions for one-off tasks | Every conversation they're included in | Always in context | The same guidance gets repeated across conversations |
| Traditional tools | Fixed functions | Always available | Descriptions in context | The model can't always modify or extend them |

## The skills ecosystem

The skills ecosystem has emerged quickly, and so far we've seen three major types of skills being built:

### Foundational skills

These provide core capabilities everyone needs: working with documents, spreadsheets, presentations, etc. They encode best practices for document generation and manipulation. You can see what this looks like in practice by exploring the [foundational skills in our public repository](https://github.com/anthropics/skills/tree/main/skills).

### Partner skills

As skills standardize how agents interact with specialized capabilities, companies are building skills to make their services agent-accessible. [K-Dense](https://github.com/K-Dense-AI/scientific-agent-skills), [Browserbase](https://github.com/browserbase/skills), [Notion](https://app.notion.com/p/notiondevs/Notion-Skills-for-Claude-28da4445d27180c7af1df7d8615723d0), and [many others](../2025/organization-skills-and-directory.md) are creating skills that integrate their services directly, extending Claude's capabilities in specific domains while maintaining the simplicity of the skills format.

### Enterprise skills

Organizations build proprietary skills encoding their internal processes and domain expertise. Skills help capture the specific workflows, compliance requirements, and institutional knowledge that make an agent useful for enterprise work.

## Trends we see

As skills adoption grows, three trends stand out: skills are getting more complex, they work alongside MCP, and non-developers are building them. These trends shape how we think about skill design and the tooling we're building to support skill developers.

### Increasing complexity

Early skills were simple documentation references. Now we're seeing sophisticated multi-step workflows that coordinate data retrieval, complex calculations, and formatted output across multiple tools.

- **Simple**: "Status report writer" (~100 lines) - Templates and formatting
- **Intermediate**: "Financial model builder" (~800 lines) - Data retrieval, Excel modeling with Python
- **Complex**: "RNA sequencing pipeline" (2,500+ lines) - Coordinates HISAT2, StringTie, DESeq2 analysis

### Non-developer adoption

Skill creation is expanding beyond engineers to product managers, analysts, and domain experts across disciplines. They can create and test their first skill in under 30 minutes using the skill-creator tool, which guides them through the process interactively. We're working to make skill creation even more accessible, with improved tooling and templates that let anyone capture and share expertise.

## The complete architecture

Putting it all together, the emerging agent architecture looks like a combination of:

1. **Agent loop**: The core reasoning system that decides what to do next
2. **Agent runtime**: Execution environment (code, filesystem)
3. **MCP servers**: Connections to external tools and data sources
4. **Skills library**: Domain expertise and procedural knowledge

Each layer has a clear purpose: the loop reasons, the runtime executes, MCP connects, and skills guide. This separation makes the system comprehensible and allows each piece to evolve independently.

Consider what happens when you add a single skill to this architecture. The [frontend design skill](https://github.com/anthropics/skills/tree/main/skills/frontend-design) transforms Claude's frontend capabilities instantly. It provides specialized guidance on typography, color theory, and animation, activating only when building web interfaces. Progressive disclosure means it loads only when relevant. Adding new capabilities is straightforward.

## Deploying skills to new verticals

This emerging pattern of general agents equipped with MCP servers and skills is already helping us deploy Claude to new verticals.

### Financial Services

Just after launching skills, we enhanced [Claude for the financial services](../../news/2025/claude-for-financial-services.md) sector with skills that make Claude more useful for finance professionals:

- **DCF model builder**: Constructs discounted cash flow models with proper WACC calculations and sensitivity analysis
- **Comparable company analysis**: Generates comps tables with relevant multiples and benchmarking
- **Earnings analysis**: Processes quarterly results and creates investment update reports
- **Initiation coverage**: Builds comprehensive research reports with financial models
- **Due diligence**: Structures M&A analysis with standardized frameworks
- **Pitch materials**: Creates client presentations following industry standards

### Healthcare & Life Sciences

We've also enhanced our [healthcare and life sciences offerings](../../news/2026/healthcare-life-sciences.md) with skills that make Claude more useful for researchers, clinicians, and healthcare developers:

- **Bioinformatics bundles**: Skills for scVI-tools and Nextflow deployments, essential for managing genomic pipelines and single-cell RNA sequencing
- **Clinical trial protocol generation**: Accelerates protocol development for clinical research
- **Scientific problem selection**: Helps researchers identify and frame impactful research questions
- **FHIR development**: Helps developers write more accurate code for health data interoperability, connecting healthcare systems faster with fewer errors
- **Prior authorization review**: Cuts administrative burden and accelerates patient access to needed care by cross-referencing coverage requirements, clinical guidelines, and patient records

## Where can you use Agent Skills?

You can use Agent Skills in Claude and in any agent product that supports the open standard. More than 70 agent platforms have integrated it.

In Claude, skills are available in claude.ai, Claude Code, the Claude API, and Claude Managed Agents.

We published [Agent Skills](../../agent-skills/home.md) as an open standard in December 2025, and on October 22, 2026, we [donated it to the Agentic AI Foundation](../../news/2026/donating-agent-skills.md) under the Linux Foundation, where MCP also sits. Like MCP, we believe skills should be portable across tools and platforms. The same skill should work whether you're using Claude or other AI platforms. As of September 2026, 1 million skills have been published and nearly 280 million installed.

When someone starts using an AI agent for the first time, it should already know what you and your team care about because skills capture and transfer that expertise. As this ecosystem grows, a skill built by someone else in the community can make your agent more useful, reliable, and capable - regardless of which AI platform they're using.

## How to create an Agent Skill

To create an Agent Skill, write a SKILL.md file with a name, a description of what the skill does and when to use it, and step-by-step instructions, then add any scripts or reference files and install the folder where your agent can find it.

1. **Identify a task you repeat.**
2. **Write SKILL.md**, following the field rules in "What is a SKILL.md file?" above.
3. **Add scripts and reference files** that the instructions point to.
4. **Install it.** In Claude Code, place the folder in ~/.claude/skills/ (personal) or .claude/skills/ (project); see [Use Skills in Claude Code](../../claude-code/skills.md). In claude.ai, upload it as a zip; see how to [create custom skills in claude.ai](../../help/features/create-custom-skills.md). On the API, upload it through the Skills API.
5. **Test it on real tasks**, and refine the description if it doesn't trigger.

The [skill-creator skill](https://github.com/anthropics/skills/tree/main/skills/skill-creator) in our public repository can guide you through these steps, and [Skill authoring best practices](../../api-guides/agents-and-tools/agent-skills/best-practices.md) covers what makes a skill work well.

## Getting started

To get started with Agent Skills, pick the surface you build on (claude.ai, the Claude API, or Claude Code) and start from the resources below.

We're converging on an architecture for general agents, and skills provide a paradigm for shipping and sharing new capabilities. The real value emerges from the collective knowledge base we build together: capturing expertise, transferring it across teams, and making every agent more capable than the last.

**Resources:**

- [Don’t Build Agents, Build Skills Instead](https://www.youtube.com/watch?v=CEvIs9y1uog) (YouTube Video)
- [Skills documentation](../../api-guides/agents-and-tools/agent-skills/overview.md)
- [GitHub repository](https://github.com/anthropics/skills)
- [Skills cookbook](../../cookbook/skills/introduction.md)
- [Using skills in Claude](../../help/features/use-skills-in-claude.md)
- [Skills API quickstart](../../api-guides/build-with-claude/skills-guide.md)
- [Introduction to Agent Skills course](https://academy.claude.com/courses/introduction-to-agent-skills)

### Acknowledgments:

Barry Zhang, Mahesh Murag, Keith Lazuka, Ryan Whitehead
