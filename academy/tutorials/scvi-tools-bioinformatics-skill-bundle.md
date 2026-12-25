---
title: "How to use the scVI-Tools bioinformatics skill bundle with Claude"
source_url: https://academy.claude.com/tutorials/how-to-use-the-scvi-tools-bioinformatics-skill-bundle-with-claude
description: "How to use the scVI-Tools bioinformatics skill bundle with Claude"
---

# How to use the scVI-Tools bioinformatics skill bundle with Claude

## What is the scVI-Tools skill bundle?

A single skill that provides comprehensive access to deep learning-based single-cell analysis using scvi-tools and the scVerse ecosystem, covering batch integration (scVI, scArches), cell type annotation (SCANVI, CellAssign), spatial transcriptomics deconvolution (DestVI, Tangram, cell2location, Stereoscope), chromatin accessibility analysis (PeakVI, scBasset), multimodal data integration (TotalVI for CITE-seq, MultiVI for RNA+ATAC), and perturbation analysis (contrastiveVI). Each skill provides step-by-step workflows, parameter tuning guidance, and troubleshooting for its respective scvi-tools model.

## Who should use the scVI-Tools skill bundle?

This skill is designed for scientists analyzing single-cell, including spatial, epigenetic and scRNA, data who want to leverage deep learning methods from scvi-tools without needing to read through extensive documentation—particularly useful for researchers working with multi-batch experiments, multimodal assays (CITE-seq, multiome), spatial transcriptomics, or scATAC-seq who need guidance on model selection, parameter tuning, and best practices.

## How to access the skills in Claude Code

1. Download the [ZIP file for the scvi-tools skill](https://github.com/anthropics/life-sciences/releases/download/v1.1.1/scvi-tools-v1.1.1.zip)
2. On your own computer, unzip it into a new folder named `scvi-tools` inside `~/.claude/skills/`, so that the skill's `SKILL.md` file is at `~/.claude/skills/scvi-tools/SKILL.md`
3. Start Claude Code and run `/skills` to check that **scvi-tools** is listed

Learn about [where Claude Code loads skills from](../../claude-code/skills.md#choose-where-skills-load).

## How to access the skill in [Claude.ai](http://claude.ai)

**For Organization Owners (Team and Enterprise)**

1. Download the ZIP for the **scvi-tools** skill [here](https://github.com/anthropics/life-sciences/releases/download/v1.1.1/scvi-tools-v1.1.1.zip)
2. Open [Organization settings](https://claude.ai/admin-settings), search for “Skills” and click the first result. Make sure the switches for skills and code execution are both turned on.
3. Open [your organization’s skills and plugins](https://claude.ai/admin-settings/skills), select the add button at the top, and upload the skill zip file

Learn about [provisioning and managing skills for your organization](../../help/team-features/provision-manage-skills-organization.md)

**For Individual Claude Users**

1. Download the ZIP file for the **scvi-tools** skill [here](https://github.com/anthropics/life-sciences/releases/download/v1.1.1/scvi-tools-v1.1.1.zip)
2. Open [skills in Claude](https://claude.ai/customize/skills) and select **Add**. If you don’t see skills or **Add**, search Settings for “Code execution” and make sure it’s on (on a Team or Enterprise plan, contact your team admin).
3. Choose the upload option, then select the skill zip file
