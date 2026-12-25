---
title: "Draft clinical trial protocols with Claude"
source_url: https://academy.claude.com/use-cases/draft-clinical-trial-protocols-with-claude
description: "See how clinical development teams can use Claude to draft protocols, flag risky endpoints, and trace findings back to their sources."
---

# Draft clinical trial protocols with Claude

*[Video]*

*This video is for illustration purposes only.*

## 1. Describe the task

Most of a protocol comes from your company's documents and prior clinical data on the drug. Claude can draft from those files and use similar trials and FDA guidance as references.

Name the drug, the condition and your planned primary endpoint.

> Use the Clinical Trial Protocol skill to draft a Phase 2 protocol for [drug] in [condition] from the attached files. Follow our template and save the draft as a Word document.
>
> Our planned primary endpoint is [endpoint]. Before you draft, check it against similar trials and FDA guidance. List any risks and alternatives, and cite your sources. Then wait for me to confirm the endpoint and sample size assumptions.

## 2. Give Claude context

### Required context

Attach your internal documents on the drug, prior clinical data and all preclinical data, including toxicology. Leave out personal health information. Add your protocol template as a Markdown (.md) file.

Then add the [sample skill](https://github.com/anthropics/life-sciences/blob/main/clinical-trial-protocol-skill/README.md) and the Clinical Trials connector, which searches ClinicalTrials.gov. The skill needs [code execution](../../help/features/use-skills-in-claude.md) and [web search](../../help/features/enable-and-use-web-search.md). Review the README section before you use it.

- **[Clinical Trial Protocol](../tutorials/clinical-trial-protocol-draft-generation.md):** Skill
- **[Clinical Trials](../tutorials/clinicaltrials-gov-connector-claude.md):** Connector

### Optional context

Add the PubMed connector so Claude can search published studies.

- **[PubMed](../tutorials/using-the-pubmed-connector-in-claude.md):** Connector

## 3. What Claude creates

Claude can check your endpoint against similar trials and FDA guidance, then list risks and alternatives.

After you confirm the endpoint and sample size assumptions, Claude can draft the protocol using your company's template.

*[Image: The title page and synopsis of a Phase 2 protocol draft]*

*For illustration purposes only. The company, drug and data are fictional.*

## 4. Follow up prompts

### Compare eligibility criteria

Claude can read each trial's full criteria on ClinicalTrials.gov.

> Compare our eligibility criteria with those of the similar trials you found. Show where ours are stricter, and cite each trial's NCT number.

### Calculate power for a smaller effect

An effect size from a small Phase 1 cohort may be an overestimate.

> How does our power change if the effect is smaller than we assumed?

*[Image: Claude shows power of 90%, 77% and 58% for effects of 3.0, 2.5 and 2.0 points]*

*For illustration purposes only.*

## 5. Tricks, tips, and troubleshooting

### Get the research without a draft

If you haven't chosen a design, ask Claude to use the skill in **Research Only** mode. Claude can summarize its research and suggest a study design. You can continue to a full protocol afterward.

### Ask Claude to link its sources

Ask Claude to link and quote the FDA guidance it uses so you can check the original. Claude may miss relevant documents, so search the [FDA's guidance](https://www.fda.gov/regulatory-information/search-fda-guidance-documents) too.

### Have your experts review the draft

The draft is not medical, legal or regulatory advice. Get clinical, regulatory and legal review, and have a biostatistician confirm the sample size.

## 6. Ready to try for yourself?

Attach your files and send the prompt with your own drug, condition and endpoint.
