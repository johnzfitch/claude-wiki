---
title: "How to use the Scientific Problem Selection Skill with Claude"
source_url: https://academy.claude.com/tutorials/how-to-use-the-scientific-problem-selection-skill-with-claude
description: "How to use the Scientific Problem Selection Skill with Claude"
---

# How to use the Scientific Problem Selection Skill with Claude

## What is the Scientific Problem Selection skill?

A systematic workflow based on Fischbach et al., 2024 that guides scientists from initial ideation through project execution, helping them choose high-impact problems by generating ideas through structured "intuition pumps," rigorously assessing risk via assumption analysis, selecting appropriate success metrics, strategically fixing parameters, and navigating decision trees when projects inevitably encounter adversity.

## Who should use the Scientific Problem Selection skill?

This skill is designed for scientists and engineers at any career stage and in any domain of research who are looking to carefully deliberate on the selection and refinement of a scientific problem. The skill is designed to collaborate with scientists as they identify new problems, assess the likelihood of success versus potential impact of research directions, and strategically pivot when projects hit roadblocks—without relying solely on intuition or ad hoc mentorship. The skill can be used as an end-to-end collaborator or for any single step of the process.

## How to access the skill in Claude.ai

**For Organization Owners (Team and Enterprise)**

1. Download the ZIP for the **scientific-problem-selection** skill [here](https://github.com/anthropics/life-sciences/releases/download/v1.1.1/scientific-problem-selection-v1.1.1.zip)
2. Open [Organization settings](https://claude.ai/admin-settings), search for “Skills” and click the first result. Make sure the switches for skills and code execution are both turned on.
3. Open [your organization’s skills and plugins](https://claude.ai/admin-settings/skills), select the add button at the top, and upload the skill zip file

Learn about [provisioning and managing skills for your organization](../../help/team-features/provision-manage-skills-organization.md)

**For Individual Claude Users**

1. Download the ZIP file for the **scientific-problem-selection** skill [here](https://github.com/anthropics/life-sciences/releases/download/v1.1.1/scientific-problem-selection-v1.1.1.zip)
2. Open [skills in Claude](https://claude.ai/customize/skills) and select **Add**. If you don’t see skills or **Add**, search Settings for “Code execution” and make sure it’s on (on a Team or Enterprise plan, contact your team admin).
3. Choose the upload option, then select the skill zip file

## How to access the skills in Claude Code

Command

```
/plugin marketplace add anthropics/life-sciences
```

```
/plugin install scientific-problem-selection@life-sciences
```
