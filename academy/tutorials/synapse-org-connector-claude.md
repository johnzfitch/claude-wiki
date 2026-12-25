---
title: "Using the Synapse.org Connector in Claude"
source_url: https://academy.claude.com/tutorials/using-the-synapse-org-connector-in-claude
description: "Set up and use the Synapse.org integration with Claude to discover biomedical data and explore project structures across the Synapse platform."
---

# Using the Synapse.org Connector in Claude

The Synapse.org integration by Sage Bionetworks allows researchers to discover biomedical data across all of Synapse, see the structure of projects, and retrieve information on their data assets for authorized users. This article explains how to set up and use the Synapse.org integration with Claude to advance your research and analysis workflows.

The Synapse.org integration relies upon Claude's ability to [use remote connectors](../../help/connectors/connectors-extend-claude-capabilities.md).

## What this integration provides

Services include search and (meta)data retrieval services. Data access will be governed by the access controls defined for each project. Some data are publicly available, while others require approval from Synapse’s governance team prior to access.

## Who can access the Synapse.org integration

- Individuals who have a registered Synapse account ([register for free](https://accounts.synapse.org/register1?appId=synapse.org))
- Data access may be subject to use restriction from contributors

More details on accessing the integration can be found in [Synapse’s MCP Server Documentation](https://github.com/susheel/synapse-mcp?tab=readme-ov-file#synapse-mcp-server).

## Setting up the Synapse.org integration

**For Organization Owners (Team and Enterprise)**

1. Navigate to [Organization settings > Connectors](https://claude.ai/admin-settings/connectors)
2. Use the Add button to browse all available connectors, then find **Synapse.org** and add it for your team

**For Individual Claude Users**

1. Open [Synapse.org in the connectors directory](https://claude.ai/directory/synapse-org)
2. Connect it to Claude
3. Follow the instructions to authenticate with your Synapse.org account

Learn about [finding and connecting tools](../../help/features/browse-skills-connectors-plugins.md) in Claude.

**For Claude Code Users**

1. Connect **Synapse.org** in Claude by following the steps above
2. Sign in to Claude Code with the same Claude account (run `/login` to switch accounts), then restart Claude Code
3. Run `/mcp` and check that the connector appears in the claude.ai section of the list (if it isn't shown, select **Show unused connectors** at the end of that section)

Learn about [using connectors from Claude in Claude Code](../../claude-code/mcp.md#use-mcp-servers-from-claudeai).

Technical details of the Synapse.org integration can be found in [Synapse’s MCP Server Documentation](https://github.com/susheel/synapse-mcp?tab=readme-ov-file#synapse-mcp-server).

## Common use cases

- Search for reusable scientific data across all of the Synapse.org platform

  > Find RNA-seq datasets related to Alzheimer's disease in Synapse

  > Search Synapse for single-cell transcriptomics datasets

  > Find genomic sequencing data for plexiform neurofibromas in the NF Data Portal

- Authorized users can see hierarchy of folders, files, tables, datasets within projects to help organize and monitor data assets

  > Explain the files and folders in the public AACR Project GENIE project

  > Give me a quick overview of the data assets in the SEA-AD challenge project with agentic track (syn66496696)?

- Get custom metadata of entities in Synapse

  > What are the annotations and metadata for file syn4553239?

  > Show me the custom metadata fields for dataset syn66364675

- Get provenance information for entities in Synapse to help understand past data processing

  > What's the processing history for file syn51543273?

  > Show me the data lineage and upstream dependencies for the dataset syn68719289
