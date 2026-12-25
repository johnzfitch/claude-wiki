---
title: "Using the ChEMBL Connector in Claude"
source_url: https://academy.claude.com/tutorials/using-the-chembl-connector-in-claude
description: "Set up and use the ChEMBL integration with Claude to access bioactive compound data, biological targets, and activity measurements for drug discovery."
---

# Using the ChEMBL Connector in Claude

The ChEMBL connector gives Claude access to EMBL-EBI's ChEMBL database, a manually curated repository of bioactive molecules with drug-like properties, their biological targets, and quantitative activity measurements. This article explains how to set up and use the ChEMBL integration with Claude to accelerate drug discovery through bioactive compound data.

The ChEMBL integration relies upon Claude's ability to [use remote connectors](../../help/connectors/connectors-extend-claude-capabilities.md).

## What this integration provides

This integration connects Claude to the most recent version of ChEMBL, Europe's leading open-access drug discovery database maintained by the European Bioinformatics Institute (EMBL-EBI). ChEMBL contains over 2 million bioactive compounds, 15+ million activity measurements, and data from 76,000+ scientific publications, making it an essential resource for computational drug discovery, target identification, and pharmaceutical research.

This connector provides six primary tool calls that access different facets of the ChEMBL database.

- **compound_search** enables users to find molecules by name, ChEMBL ID, or chemical structure (SMILES), returning comprehensive data including molecular properties, synonyms, approval status, and ATC classifications.
- **target_search** queries biological targets (proteins, enzymes, receptors) by name, gene symbol, or organism, providing protein accessions, Gene Ontology annotations, and cross-references to UniProt and other databases.
- **get_bioactivity** retrieves quantitative activity measurements (IC50, EC50, Ki, Kd values) for compound-target interactions, including assay descriptions, pChEMBL scores, confidence ratings, and literature references from peer-reviewed journals.
- **get_mechanism** accesses manually curated mechanism of action data for approved drugs, detailing how compounds interact with their biological targets (e.g., "Cyclooxygenase inhibitor") with action types (INHIBITOR, AGONIST, ANTAGONIST) and supporting references.
- **drug_search** finds approved drugs and clinical candidates by therapeutic indication using MeSH disease terminology, returning drugs with their development phase, approval dates, and safety warnings.
- **get_admet** provides calculated molecular properties critical for drug-likeness assessment, including lipophilicity (ALogP), polar surface area, hydrogen bond donors/acceptors, Rule of Five violations, and QED drug-likeness scores.

On the provider side, the connector queries ChEMBL's RESTful API, which serves standardized, manually curated data extracted from medicinal chemistry literature, clinical trials databases, and high-throughput screening campaigns. All bioactivity data includes confidence scores, data validity flags, and full provenance tracing back to original publications.

## Who should use the ChEMBL integration

- **Medicinal Chemists:** Design and optimize lead compounds by analyzing structure-activity relationships (SAR), checking molecular properties against drug-likeness criteria, and identifying structural analogs with improved potency or selectivity.
- **Pharmacologists:** Research drug mechanisms of action, identify polypharmacology risks, discover off-target effects, and validate therapeutic targets by examining bioactivity profiles across protein families.
- **Computational Biologists & Cheminformaticians:** Build machine learning models for activity prediction, perform virtual screening campaigns, train QSAR models, and conduct large-scale data mining across chemical space.
- **Drug Discovery Scientists:** Identify validated drug targets, find chemical starting points for hit-to-lead optimization, benchmark competitor compounds, and assess freedom-to-operate by analyzing approved drugs in therapeutic areas.
- **Academic Researchers:** Investigate drug repurposing opportunities, study evolutionary relationships between drug targets, analyze clinical development success rates, and validate findings against established bioactivity data.
- **Pharmaceutical Project Teams:** Conduct competitive intelligence on drug pipelines, analyze endpoints for clinical trial design, assess target tractability, and evaluate ADMET liabilities early in development.

## Setting up the ChEMBL integration

**For Organization Owners (Team and Enterprise)**

1. Navigate to [Organization settings > Connectors](https://claude.ai/admin-settings/connectors)
2. Use the Add button to browse all available connectors, then find **ChEMBL** and add it for your team

**For Individual Claude Users**

1. Open [ChEMBL in the connectors directory](https://claude.ai/directory/chembl)
2. Connect it to Claude

Learn about [finding and connecting tools](../../help/features/browse-skills-connectors-plugins.md) in Claude.

**For Claude Code Users**

1. Connect **ChEMBL** in Claude by following the steps above
2. Sign in to Claude Code with the same Claude account (run `/login` to switch accounts), then restart Claude Code
3. Run `/mcp` and check that the connector appears in the claude.ai section of the list (if it isn't shown, select **Show unused connectors** at the end of that section)

Learn about [using connectors from Claude in Claude Code](../../claude-code/mcp.md#use-mcp-servers-from-claudeai).

## Example use cases

**Target-Based Drug Discovery**

- *Scenario: Identifying validated compounds for a therapeutic target of interest*
- *Sample Prompts:*

> Find all approved kinase inhibitors that target EGFR with IC50 less than 100 nM

> What compounds have been tested against the BCL2 protein? Show me the most potent ones with their bioactivity data

> Search for GPCR agonists targeting the adenosine A2A receptor and show their mechanism of action

**Compound Optimization & SAR Analysis**

- Scenario: Improving lead compound properties by studying structure-activity relationships
- Sample Prompts:

> Find structural analogs of imatinib with similarity > 85% and compare their target selectivity profiles

> What are the ADMET properties for aspirin? Does it pass Lipinski's Rule of Five?

> Show me compounds similar to this SMILES structure: CC(=O)Oc1ccccc1C(=O)O, and compare their bioactivity against cyclooxygenase

**Competitive Intelligence & Drug Repurposing**

- Scenario: Analyzing therapeutic landscapes and identifying repositioning opportunities
- Sample Prompts:

> What are all the approved drugs for treating hypertension? Show their mechanisms of action

> Find the mechanism of action for pembrolizumab and identify all other compounds targeting the same protein

> Search for approved oncology drugs that also show bioactivity against inflammatory disease targets
