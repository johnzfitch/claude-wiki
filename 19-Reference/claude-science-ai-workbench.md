---
title: "Claude Science, an AI workbench for scientists \\ Anthropic"
source_url: "https://www.anthropic.com/news/claude-science-ai-workbench"
category: "19-Reference"
fetched_at: "2026-12-05T06:20:55Z"
tags: ["news-research"]
---

### 01Introducing Claude Science

# Claude Science, an AI workbench for scientists, is now available

[Get started with Claude Science](../15-Claude-AI-Features/product-claude-science.md)

- [01Introducing Claude Science](#introducing-claude-science)
- [02How it works](#how-it-works)
- [03What scientists are doing with Claude Science](#what-scientists-are-doing-with-claude-science)
- [04Getting started with Claude Science](#getting-started-with-claude-science)

Published  
Jun 30, 2026

[Product](product.md)

Topics  
- [Life sciences](https://www.anthropic.com/search?topic=life-sciences)
- [Discovery](https://www.anthropic.com/search?topic=discovery)
- [Agents](https://www.anthropic.com/search?topic=agents)
- [Agent Skills](https://www.anthropic.com/search?topic=agent-skills)
- [Claude apps](https://www.anthropic.com/search?topic=claude-apps)
- [Partnerships](https://www.anthropic.com/search?topic=partnerships)

See more...

Related articles

- Product

  May 13, 2026

  [Introducing Claude for Small Business](claude-for-small-business.md)

[View more](https://www.anthropic.com/search?topic=life-sciences)

AI has the potential to dramatically accelerate the pace of scientific discovery and the development of healthcare interventions. Since launching our efforts in the life sciences, we’ve worked to improve our model capabilities, make connections to the scientific ecosystem via MCPs and skills, and launch partnerships in an effort to realize this potential.

Today, we’re introducing our most significant expansion of these efforts: [Claude Science](http://claude.com/science), an AI workbench for scientists. Claude Science integrates the tools and packages that researchers most commonly use, produces auditable artifacts, and provides access to computing resources.

## Introducing Claude Science

Scientific research is often tedious. Researchers must work across dozens of databases, each with their own schema, contend with file formats that require bespoke data pipelines and viewers, and transition between a roster of tools: PubMed, Jupyter, R, a cluster terminal, and more.

Claude Science brings these fragmented tools into a single research environment where scientists can conduct all stages of their work. It helps you analyze literature and execute multi-step research, produces detailed artifacts, and lets you iteratively refine figures and manuscripts until they’re ready for publication. Every output carries an auditable history of how it was made, so you can validate and reproduce the results. You access Claude Science directly through Claude. You can configure Claude Science’s code execution tools to run isolated on your local computer, in Anthropic’s cloud, in a lab Linux box, an HPC login node, or on your own compute cluster.

Users interact with a generalist coordinating agent, and Claude Science’s life sciences plugin includes analysis skills and tools for genomics, single-cell, proteomics, structural biology, cheminformatics, and more. These agents can spin up others and engage with specialist agents created by users. And a reviewer agent checks citations and calculations, flagging and correcting errors.

We are releasing Claude Science today in beta for Claude Pro, Max, Ultra, Team, and Enterprise users, and will continue to refine the platform as we collect feedback from users.

## How it works

**Rich scientific artifacts, fully reproducible.** Scientific research is inherently visual, so Claude Science generates figures and manuscripts alongside the code that created them. It natively renders rich scientific artifacts, including 3D protein structures, genome browser tracks, chemical structures, and more. You can chat with the agent about any detail, annotating figures and manuscripts in-line so the agent knows what to address to make them publication-ready.

When it generates a figure, Claude Science includes the exact code and environment that produced it. This allows you to understand the inputs, making the work easier to validate and reproduce even months later. You can ask Claude Science to make edits to figures in plain language—removing gridlines, for example, or changing an axis to log scale—and the agent will edit its own code.

**Manages your compute.** Large analyses—folding a protein, for example, or running a genomics pipeline over a massive dataset—often require researchers to shift their focus to setting up a computing job, waiting while it’s sent to a cluster, checking whether it succeeded or failed, and pulling the results back. Claude Science handles this process for you. It drafts a plan, asks before reaching new resources, and lets you review or revoke any decision before writing and submitting the job to your own machine or remote compute cluster.

Because its agents work inside a running session that holds context in memory, even massive datasets only need to be loaded once. You can configure its code execution tools to run on your local computer, in Anthropic’s cloud, in a lab Linux box, an HPC login node, or on your own compute cluster. Your chats and files are stored under the same data policies as the rest of your Claude account. A reviewer agent can inspect the outputs, flagging incorrect citations, untraceable numbers, and figures that don’t match their underlying code. You can fork the session at any point to compare two approaches without losing the original thread.

**Domain-ready on day one**. Scientific knowledge is scattered across hundreds of specialized sources. In biology, for example, relevant data might sit across resources such as UniProt, PDB, Ensembl, Reactome, ClinVar, ChEMBL, GEO—each with its own schema and query language—as well as in journals and preprint servers, and domain-specific open models. When you ask Claude Science a question in plain language, specialist agents query and synthesize across all of these sources so you don’t have to navigate them individually.

Scientists already have models, datasets, and pipelines they trust. Claude Science can connect to these as well, saving any pipeline as a reusable skill or accessing your lab’s preferred tool using a connector or plugin, with future sessions inheriting them automatically. This customizability allows you to access Claude, your proprietary data, and the validated tools you already rely on in one conversation. Claude Science benefits from our partners’ specialized expertise and platforms, while more scientists reach their tools through Claude.

## What scientists are doing with Claude Science

Over the past few months, researchers have worked with Claude Science in beta for tasks like single-cell RNA sequencing analysis, CRISPR screen design, protein structure prediction, cheminformatics, and more.

Manifold Bio designs tissue-targeting medicines—which home to a specific organ or cell type, so the drug acts where it’s needed and spares the rest of the body—and tests how millions of candidate binders corresponding to hundreds of targets distribute through a living body at once. Manifold used Claude Science to nominate the targets for its latest experiments. For each tissue and target, Claude Science assessed surface expression, trafficking, and safety, ranking candidates against the criteria Manifold has learned from its own internal proprietary data. What set Claude Science apart from a general coding assistant, Manifold said, was that it could do this end-to-end, gathering the right data and applying the right judgment with the context of past programs built in.

Jérôme Lecoq, a neuroscientist at the Allen Institute, used Claude Science to build a multi-agent “computational review template” comprising about 20 custom skills geared towards writing long-form reviews. The sub-agents read through thousands of papers, pulling the central claim and the key quantitative finding, and storing them in an evidence state database. Then the pipeline constructs a narrative arc, writing the review section by section and delegating each to its own specialized sub-agent. Within each section, dedicated agents generate quantitative cross-study figures directly from the evidence database. A key component of the workflow, enabled by Claude Science, is the use of actor-critic pairs: one agent creates content while a separate reviewer agent evaluates it for accuracy and citation fidelity.

Before Claude Science, it could take Lecoq’s team as many as two years to write such a review. He now has about 10 reviews, many more than 100 pages, with citations that were checked over by reviewer agents. The team is now working with domain experts to further refine the AI-based critic agents.

And Stephen Francis, an associate professor and epidemiologist at the UCSF Brain Tumor Center, has used Claude Science to support studies on the molecular epidemiology of glioma, a type of primary tumor that begins in the glial cells of the brain. His lab investigates the genetic basis for how thousands of small-effect germline variants combine to shape individual susceptibility. Although this work predated Claude Science, Francis said the app has dramatically accelerated the analysis, enabling comprehensive germline workups across multiple approaches in roughly one-tenth the time it previously took. His group independently validated Claude Science’s results, confirming that it can produce both rapid and robust analyses.

## Getting started with Claude Science

Claude Science is available in beta in Claude on Pro, Max, Ultra, Team, and Enterprise plans.

Team and Enterprise users will need their admin to enable Claude Science. We now have a Team plan offering discounted seats for active scientific labs at academic institutions and nonprofit research organizations; [learn more here](../15-Claude-AI-Features/programs-claude-team-plan-for-research-labs.md).

To stay up-to-date on product announcements, provide feedback, and learn from others in the Claude Science community, join the [AI for Science Discourse community](https://ai4science.discourse.group/invites/UjrKZKwxK3).

Get started with Claude Science at [claude.com/science](http://claude.com/science).  
  
**Changelog:**  
  
*Edit December 3, 2026:* Claude Science is now available in Claude. We’ve updated this post to reflect how to access it and how it works.
