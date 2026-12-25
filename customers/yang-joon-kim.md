---
title: "Designing DNA switches for zebrafish"
source_url: https://claude.com/customers/yang-joon-kim
description: "Yang-Joon Kim of Biohub directs three specialist agents to design regulatory DNA. In the lab’s preprint, two of its designs were validated in zebrafish."
---

# Designing DNA switches for zebrafish

Yang-Joon Kim built a team of specialist agents with Claude to design regulatory DNA that colleagues test in zebrafish.

[Video](https://youtu.be/bEaFAf0nOXI)

- **Scientists:** Yang-Joon Kim, Senior Computational Biologist
- **Institution:** Biohub
- **Lab:** Royer group
- **Field:** Developmental biology
- **Product:** Claude Agent SDK, Claude Code
- **Models:** Claude Opus 4.7, Claude Fable 5.1
- **In the lab’s preprint, two enhancers designed by the agent were experimentally validated in zebrafish, as an initial proof of concept.**
- **Check the logs, because Claude once reported an analysis as done when the run had failed.**

**Note:** The results in this story are the lab’s own, and Anthropic hasn’t independently verified them.

**Support:** Yang-Joon Kim received Claude credits through Anthropic’s AI for Science program.

## Background: Needing three kinds of expertise at once

Yang-Joon Kim is a senior computational biologist at Biohub in San Francisco, in Loïc Royer’s group. Kim studies how a zebrafish embryo develops and forms its spinal cord.

### The research question

Kim wanted to know: could a written stretch of DNA control gene expression in the right cells at the right time?

### What was in the way

A synthetic enhancer is a stretch of DNA that acts as a switch for a gene. Designing one called for a biologist’s knowledge, a sense of which AI prediction model to use, and a careful review of the sequences. One person rarely has the full set. Each design was coordinated by hand, with biologists choosing targets and then meeting with AI researchers and computational biologists, so the work was hard to scale. Kim also wrote code and analyzed data by hand.

## Method: Turning a design goal into DNA candidates

Kim built a DNA design agent, AgenticCRE, on the Claude Agent SDK, using Claude Code to add its features. Claude Opus 4.7 orchestrates three sub-agents: a Biologist, an AI/ML Scientist, and a Computational Biologist. People review the candidates and test them in the lab.

| Stage | What happens |
| --- | --- |
| **Goal** | Claude Opus 4.7 pins down the goal when Kim asks for a switch for a given cell type and stage of development. |
| **Research** | Retrieves biological priors, picks the prediction model, and reviews the sequences, one sub-agent each. |
| **Report** | Combines the three reports into one, with specific DNA base changes to try. |
| **Testing** | Kim discusses the candidates with the team’s biologists, and colleagues test the designs in zebrafish. |

### How to check a claim

Kim reads the tool call logs and the agents’ reasoning traces to confirm that each design campaign ran. The checking stays with a person.

### Built with

Claude Agent SDK, Claude Code, Claude Opus 4.7 for the DNA design agent, and Claude Fable 5.1 for the 3D zebrafish atlas

## Results: Testing the agent’s designs in zebrafish

In the lab’s preprint, the team reports experimentally validating two AgenticCRE-designed enhancers in zebrafish, as an initial proof of concept. Colleagues Vera Janssen and Gordon Leary tested the designs. Both were active in the notochord, a rod of tissue that supports the developing embryo, about 28 hours after fertilization. The pattern matched a well-established control for that tissue.

- **2** agent-designed enhancers experimentally validated in zebrafish, per the lab’s preprint

## Impact: Making more time to design and interpret

### What’s possible now

Kim now pilots several ideas in parallel. With the time-consuming parts automated, the team spends more of its time brainstorming, designing, and interpreting results. Kim also built the first version of an interactive 3D zebrafish atlas in three days with Claude Fable 5.1, from public papers and 2D images from ZFIN. It previews where a designed switch would light up.

### Limits and what’s next

The agents don’t replace people. Claude once said it had run an analysis when the run had failed in the middle. Kim added a patch that reports each tool call’s success or failure, and still checks the logs to catch silent failures. The preprint calls the zebrafish tests an initial proof of concept. The agent’s code is public and in active development.

> “Claude has changed how I do scientific research in so many ways. It’s a multiplier, but I also want to be cautious: the verification and checking is still on the human.”
>
> — Senior Computational Biologist, Biohub

## Resources: Explore the 3D zebrafish atlas

[Video](https://youtu.be/WO3gmGRQ7EA)

Open the [3D atlas web portal](https://zebrafish-3-d-atlas.vercel.app/?lab=1) in your browser, or see the code:

- The code behind the interactive 3D zebrafish atlas
- Six Claude Code plugins Kim uses day to day
- [AgenticCRE, the DNA design agent](https://github.com/royerlab/agenticCRE)
- [The preprint on bioRxiv](https://www.biorxiv.org/content/10.64898/2026.12.08.772396v1)
- [DOI: 10.64898/2026.12.08.772396](https://doi.org/10.64898/2026.12.08.772396)

> **GitHub repo: yangjun9095/zebrafish-3D-atlas**
>
> Open the web portal in your browser. For the plugins, add the marketplace in Claude Code, then install what you want.
>
> [View GitHub repo](https://github.com/yangjun9095/zebrafish-3D-atlas)

If you lead a research group at a university or nonprofit research institute, you can bring your lab onto Claude.

[Get Team plan](../product/programs/team-plan-for-scientists.md#ai-for-science)
