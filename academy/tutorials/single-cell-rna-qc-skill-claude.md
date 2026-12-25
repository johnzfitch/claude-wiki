---
title: "How to use the single-cell-rna-qc skill with Claude"
source_url: https://academy.claude.com/tutorials/how-to-use-the-single-cell-rna-qc-skill-with-claude
description: "Learn how to use the single-cell-rna-qc skill to perform quality control analysis on single-cell RNA-seq data with MAD-based filtering and visualization capabilities."
---

# How to use the single-cell-rna-qc skill with Claude

## What is the single-cell-rna-qc skill?

The single-cell-rna-qc skill gives Claude the ability to perform quality control on single-cell RNA-seq data using scverse best practices with MAD-based filtering and comprehensive visualizations for .h5ad and .h5 files.

## Who should use the single-cell-rna-qc skill?

This skill is designed for bioinformaticians, computational biologists, single-cell genomics researchers, and data scientists working with single-cell RNA-seq data who need to quickly assess data quality, identify and filter low-quality cells, and generate standard QC visualizations without writing code from scratch.

## How to access the skill in Claude Code

1. Download the [ZIP file for the single-cell-rna-qc skill](https://github.com/anthropics/life-sciences/releases/download/v1.0.0/single-cell-rna-qc-v1.0.0.zip)
2. On your own computer, unzip it into a new folder named `single-cell-rna-qc` inside `~/.claude/skills/`, so that the skill's `SKILL.md` file is at `~/.claude/skills/single-cell-rna-qc/SKILL.md`
3. Start Claude Code and run `/skills` to check that **single-cell-rna-qc** is listed

Learn about [where Claude Code loads skills from](../../claude-code/skills.md#choose-where-skills-load).

## How to access the skill in [Claude.ai](http://claude.ai/)

**For Organization Owners (Team and Enterprise)**

1. Download the ZIP for the single-cell-rna-qc skill [here](https://github.com/anthropics/life-sciences/releases/download/v1.0.0/single-cell-rna-qc-v1.0.0.zip)
2. Open [Organization settings](https://claude.ai/admin-settings), search for “Skills” and click the first result. Make sure the switches for skills and code execution are both turned on.
3. Open [your organization’s skills and plugins](https://claude.ai/admin-settings/skills), select the add button at the top, and upload the skill zip file

[Learn about turning on skills for your team](../../help/team-features/provision-manage-skills-organization.md)

**For Individual Claude Users**

1. Download the ZIP file for the single-cell-rna-qc skill [here](https://github.com/anthropics/life-sciences/releases/download/v1.0.0/single-cell-rna-qc-v1.0.0.zip)
2. Open [skills in Claude](https://claude.ai/customize/skills) and select **Add**. If you don’t see skills or **Add**, search Settings for “Code execution” and make sure it’s on (on a Team or Enterprise plan, contact your team admin).
3. Choose the upload option, then select the skill zip file
