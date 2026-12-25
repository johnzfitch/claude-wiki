---
title: "How to use the Clinical Trial Protocol Draft Generation sample skill with Claude"
source_url: https://academy.claude.com/tutorials/how-to-use-the-clinical-trial-protocol-draft-generation-sample-skill-with-claude
description: "How to use the Clinical Trial Protocol Draft Generation sample skill with Claude"
---

# How to use the Clinical Trial Protocol Draft Generation sample skill with Claude

## What is the Clinical Trial Protocol Draft Generation demo skill?

The Clinical Trial Protocol Draft Generation demo skill digests initial documentation about a new medical device or investigational drug, and follows regulatory guidelines to generate an initial phase 2 or 3 trial protocol draft. It does this by:

1. Searching for relevant FDA guidances to determine classification & pathway
2. Reviews OpenFDA and ClinicalTrials.gov for predicate devices and similar trials
3. Uses a statistically significant sample size calculator to the determine treatment arm
4. Drafts an initial full protocol following the formal FDA/NIH template for IND & IDE protocols

This is a sample skill that gives you a starting point to customize for your own use cases. Be sure to review the [README.md](https://github.com/anthropics/life-sciences/releases/download/v1.1.1/clinical-trial-protocol-skill-v1.1.1.zip) file before using the skill.

## Who should use the Clinical Trial Protocol Draft Generation demo skill?

This skill is designed for regulatory affairs professionals at pharmaceutical and medical device companies who need to draft clinical trial protocols and determine their regulatory pathway without writing code from scratch.

## How to access the skill in [Claude.ai](http://claude.ai)

**For Organization Owners (Team and Enterprise)**

1. Download the [ZIP file for `clinical-trial-protocol-skill`](https://github.com/anthropics/life-sciences/releases/download/v1.1.1/clinical-trial-protocol-skill-v1.1.1.zip)
2. Review the sample skill thoroughly and make edits and adjustments to fit your organization’s workflows
3. Open [Organization settings](https://claude.ai/admin-settings), search for “Skills” and click the first result. Make sure the switches for skills and code execution are both turned on.
4. Open [your organization’s skills and plugins](https://claude.ai/admin-settings/skills), select the add button at the top, and upload the skill zip file

Learn about [provisioning and managing skills for your organization](../../help/team-features/provision-manage-skills-organization.md)

**For Individual Claude Users**

1. Download the [ZIP file for `clinical-trial-protocol-skill`](https://github.com/anthropics/life-sciences/releases/download/v1.1.1/clinical-trial-protocol-skill-v1.1.1.zip)
2. Review the sample skill thoroughly and make edits and adjustments to fit your workflow
3. Open [skills in Claude](https://claude.ai/customize/skills) and select **Add**. If you don’t see skills or **Add**, search Settings for “Code execution” and make sure it’s on (on a Team or Enterprise plan, contact your team admin).
4. Choose the upload option, then select the skill zip file

## How to access the skill in Claude Code

Command

```
/plugin marketplace add anthropics/life-sciences
```

```
/plugin install clinical-trial-protocol@life-sciences
```
