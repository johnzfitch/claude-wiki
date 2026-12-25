---
title: "Getting Started with Claude for Life Sciences · Claude Academy"
source_url: "https://support.claude.com/en/articles/12614768-getting-started-with-claude-for-life-sciences"
category: "15-Claude-AI-Features"
fetched_at: "2026-12-23T06:26:44Z"
tags: ["claude-ai", "connectors", "search"]
---

# Getting Started with Claude for Life Sciences

Learn what Claude for Life Sciences offers and how to access the connectors and tools that support research, clinical operations, and regulatory workflows.

4 minClaude

[Open Claude](https://claude.ai/new)

## What is Claude for Life Sciences[](#what-is-claude-for-life-sciences)

Claude for Life Sciences enhances Claude with specialized capabilities for life sciences researchers and organizations. It connects Claude to the data sources, tools, and systems that teams use daily across R&D, clinical operations, and regulatory affairs — eliminating the need to toggle between platforms and enabling insights that span your entire product lifecycle. The result: accelerated timelines from discovery through approval, with the rigor and traceability these workflows demand.

## How do I access life sciences tools and features?[](#how-do-i-access-life-sciences-tools-and-features)

Individuals can access Claude for Life Sciences features and tools from a [Claude Pro(opens in new tab)](../17-Billing-Plans/pricing.md), [Claude Max(opens in new tab)](../17-Billing-Plans/pricing.md), or [Claude Ultra(opens in new tab)](../17-Billing-Plans/pricing.md) account, and teams can access through a [Team or Enterprise plan(opens in new tab)](../17-Billing-Plans/pricing.md). For questions about Claude for Life Sciences for enterprise contact our [Sales team(opens in new tab)](https://claude.com/contact-sales/life-sciences).

## **Connectors for the life sciences development cycle**[](#connectors-for-the-life-sciences-development-cycle)

Through Model Context Protocol (MCP) [connectors(opens in new tab)](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) and [desktop extensions(opens in new tab)](../16-Mobile-Desktop/getting-started-with-local-mcp-servers-on-claude-desktop.md), Claude connects directly to leading platforms and databases, enabling you to query data using natural language and receive responses with source citations.

**Scientific research & discovery**

- [**Benchling**(opens in new tab)](https://support.claude.com/tutorials/using-the-benchling-connector-in-claude) connects Claude to Benchling R&D platform data, enabling scientists to ask questions and receive clear summaries with links back to source experiments, notebooks, and structured records—all while maintaining existing access permissions.
- [**10x Genomics**(opens in new tab)](https://support.claude.com/tutorials/using-the-10x-genomics-extension-in-claude)**\*** transforms single cell and spatial analysis into a simple, conversational workflow. Biologists can easily analyze their own sequencing data, while core labs can quickly perform batch processing.
- [**PubMed**(opens in new tab)](https://support.claude.com/tutorials/using-the-pubmed-connector-in-claude) provides access to millions of biomedical research articles and clinical studies, allowing Claude to access abstracts and full papers to clarify experimental approaches, identify key findings, determine novelty and applicability, and surface specific papers for deeper exploration
- [**Synapse.org**(opens in new tab)](https://support.claude.com/tutorials/using-the-synapse-org-connector-in-claude) allows researchers to discover biomedical data across all of Synapse, see the structure of projects, and retrieve information on their data assets for authorized users.
- [**BioRender**(opens in new tab)](https://support.claude.com/tutorials/using-the-biorender-connector-in-claude) searches BioRender's extensive scientific figure template and icon collection for relevant content to create figures faster.
- [**Scholar Gateway by Wiley**(opens in new tab)](https://support.claude.com/tutorials/using-the-scholar-gateway-connector-in-claude) provides authenticated access to the most relevant snippets of scientific research papers to utilize within Claude.
- [**bioRxiv / medRxiv**(opens in new tab)](https://support.claude.com/tutorials/using-the-biorxiv-and-medrxiv-connector-in-claude) gives Claude access to bioRxiv and medRxiv preprint servers, enabling researchers to search, retrieve, and analyze non-peer-reviewed scientific manuscripts in biological and health sciences before formal journal publication.
- [**ChEMBL**(opens in new tab)](https://support.claude.com/tutorials/using-the-chembl-connector-in-claude) gives Claude access to a manually curated repository of bioactive molecules with drug-like properties, their biological targets, and quantitative activity measurements.
- [**ToolUniverse**(opens in new tab)](https://support.claude.com/tutorials/using-the-tooluniverse-extension-in-claude)**\*** gives Claude access to a library of 600+ vetted scientific tools to explore large hypothesis spaces, compare competing hypotheses, and iterate through fast-to-slow cycles of analysis.
- [**Owkin**(opens in new tab)](https://support.claude.com/tutorials/using-the-owkin-connector-in-claude) powers Pathology Explorer, an Owkin AI agent that transforms H&E pathology slides into queryable insights for drug discovery and development and clinical research.
- [**Open Targets**(opens in new tab)](https://support.claude.com/tutorials/using-the-open-targets-connector-in-claude) gives Claude access to the Open Targets Platform for identifying and prioritizing therapeutic drug targets based on disease associations.

**Clinical operations & regulatory**

- [**Medidata**(opens in new tab)](https://support.claude.com/tutorials/using-the-medidata-connector-in-claude), a leader in clinical trial solutions, provides the ability to connect Claude to their Medidata platform data
- [**ClinicalTrials.gov**(opens in new tab)](https://support.claude.com/tutorials/using-the-clinicaltrials-gov-connector-in-claude) gives Claude access to the NIH/NLM registry of 500,000+ clinical studies to search trials, analyze endpoints, and support research operations.

*\*Available as Desktop Extensions for access on Claude Desktop App ([download here(opens in new tab)](https://claude.ai/download)).*

Claude also includes connectors to other workplace and productivity platforms like Microsoft 365, Gmail, Google Drive, Box, Databricks, Slack, and many more. Explore [all available Claude connectors(opens in new tab)](../04-API-Reference/Other/partners-mcp.md).

You can add custom connectors to connect Claude directly to the tools and data sources that matter most to your workflows. Learn more about [setting up custom connectors(opens in new tab)](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp).

## Common research & discovery use cases[](#common-research-discovery-use-cases)

- **Advanced data analysis and hypothesis generation:** Synthesize multi-source data to accelerate discovery cycles from weeks to hours.
- **Literature synthesis with citations:** Access abstracts and full papers to clarify experimental approaches, identify key findings, determine novelty and applicability, and surface specific papers for deeper exploration.
- **Protocol optimization:** Generate optimized protocols by synthesizing literature, successful existing protocols, and experimental best practices.
- **Single-cell data processing:** Synthesize days of bioinformatics and computational analysis in minutes with automated cell population identification. Check out the [single-cell-rna-qc skill(opens in new tab)](how-to-use-the-single-cell-rna-qc-skill-with-claude.md) which gives Claude the ability to perform quality control on single-cell RNA-seq data using scverse best practices.
- **Sequencing analysis:** Run nf-core Nextflow pipelines for RNA-seq, variant calling, and ATAC-seq in Claude Code. Download the [nextflow-development skill (ZIP)(opens in new tab)](https://github.com/anthropics/life-sciences/releases/download/v1.1.1/nextflow-development-v1.1.1.zip) and unzip it into `~/.claude/skills/nextflow-development/`.
- **Experimental design automation:** Generate literature-informed experimental designs automatically.
- **Figure interpretation and analysis:** Accelerate figure creation and analysis with automated visualization.

- [What is Claude for Life Sciences](#what-is-claude-for-life-sciences)
- [How do I access life sciences tools and features?](#how-do-i-access-life-sciences-tools-and-features)
- [Connectors for the life sciences development cycle](#connectors-for-the-life-sciences-development-cycle)
- [Common research & discovery use cases](#common-research-discovery-use-cases)
