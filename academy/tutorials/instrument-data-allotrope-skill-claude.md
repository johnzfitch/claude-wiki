---
title: "How to use the Instrument Data to Allotrope Skill with Claude"
source_url: https://academy.claude.com/tutorials/how-to-use-the-instrument-data-to-allotrope-skill-with-claude
description: "How to use the Instrument Data to Allotrope Skill with Claude"
---

# How to use the Instrument Data to Allotrope Skill with Claude

## What is the Instrument Data to Allotrope skill?

The instrument-to-allotrope skill converts raw laboratory instrument output files (CSVs, Excel, Txt, etc.) into standardized [Allotrope](https://www.allotrope.org/) Simple Model (ASM) JSON format or flattened 2D CSVs for easier integration with LIMS, ELNs, and data lakes. It auto-detects instrument types and when applicable, uses the [allotropy library](https://pypi.org/project/allotropy/) (authored by Benchling) to parse files. It also generates exportable Python parser code so data engineers can reliably replicate the conversion in production pipelines. Users may consider customizing the skill to use their specific data schemas or file output formats instead of the Allotrope standard.

## Who should use the Instrument Data to Allotrope skill?

This skill is designed for lab scientists, data managers, and informatics teams working with laboratory instruments who need to standardize disparate instrument outputs (cell counters, plate readers, spectrophotometers, etc.) into a consistent format for downstream analysis, regulatory submissions, or integration with enterprise data systems without writing code from scratch.

## How to access the skill in [Claude.ai](http://claude.ai)

**For Organization Owners (Team and Enterprise)**

1. Download the ZIP for the **instrument-data-to-allotrope** skill [here](https://github.com/anthropics/life-sciences/releases/download/v1.1.1/instrument-data-to-allotrope-v1.1.1.zip)
2. Open [Organization settings](https://claude.ai/admin-settings), search for “Skills” and click the first result. Make sure the switches for skills and code execution are both turned on.
3. Open [your organization’s skills and plugins](https://claude.ai/admin-settings/skills), select the add button at the top, and upload the skill zip file

Learn about [provisioning and managing skills for your organization](../../help/team-features/provision-manage-skills-organization.md)

**For Individual Claude Users**

1. Download the ZIP file for the **instrument-data-to-allotrope** skill [here](https://github.com/anthropics/life-sciences/releases/download/v1.1.1/instrument-data-to-allotrope-v1.1.1.zip)
2. Open [skills in Claude](https://claude.ai/customize/skills) and select **Add**. If you don’t see skills or **Add**, search Settings for “Code execution” and make sure it’s on (on a Team or Enterprise plan, contact your team admin).
3. Choose the upload option, then select the skill zip file

## How to access the skills in Claude Code

1. Download the [ZIP file for the instrument-data-to-allotrope skill](https://github.com/anthropics/life-sciences/releases/download/v1.1.1/instrument-data-to-allotrope-v1.1.1.zip)
2. On your own computer, unzip it into a new folder named `instrument-data-to-allotrope` inside `~/.claude/skills/`, so that the skill's `SKILL.md` file is at `~/.claude/skills/instrument-data-to-allotrope/SKILL.md`
3. Start Claude Code and run `/skills` to check that **instrument-data-to-allotrope** is listed

Learn about [where Claude Code loads skills from](../../claude-code/skills.md#choose-where-skills-load).
