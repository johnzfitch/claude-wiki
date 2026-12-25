---
title: "Asking a gene database in plain language"
source_url: https://claude.com/customers/hyun-hwan-jeong
description: "Hyun-Hwan Jeong built an MCP server for the MARRVEL genetics database. In tests, an open model passed 94% of expert questions with it and 41% without."
---

# Asking a gene database in plain language

Hyun-Hwan Jeong and Zachary Everton built MARRVEL-MCP with Claude so more people can query rare disease evidence.

[Video](https://youtu.be/GqSO-rHopEc)

- **Scientists:** Hyun-Hwan Jeong, Assistant Professor · Zachary Everton, rotation student, Quantitative Computational Biology program
- **Institution:** Baylor College of Medicine and the Jan and Dan Duncan Neurological Research Institute (NRI) at Texas Children’s Hospital
- **Lab:** Jeong Lab
- **Field:** Computational biology
- **Product:** Claude Sonnet 4.5 through GitHub Copilot
- **Models:** Claude Sonnet 4.5 for coding, Claude Sonnet 4 for benchmarking
- **MARRVEL-MCP lets researchers question a rare disease gene database in plain language.**
- **In the paper’s test, an open model passed 94% of 100 expert questions with the server, and 41% without it.**

**Note:** The results in this story are the lab’s own, and Anthropic hasn’t independently verified them.

**Support:** MARRVEL received Anthropic API credits.

## Background: Searching a database built for experts

Hyun-Hwan Jeong is an assistant professor in the Department of Pediatrics at Baylor College of Medicine and the Jan and Dan Duncan Neurological Research Institute (NRI) at Texas Children’s Hospital, where he runs the Jeong Lab. A rare disease can be caused by one small change in a person’s DNA, called a variant.

**The research question:** Jeong wanted to know: could people ask about a variant in plain language?

**What was in the way:** MARRVEL brings 20+ genetic and biological databases into one search. More than 43,000 people used it in 2025. At the 3rd Undiagnosed Hackathon, Jeong saw how many people explored it. But it needed precisely formatted queries, and it answered in dense output. That limited its use. Gathering the evidence for one case by hand took hours.

## Method: Turning data sources into tools for an agent

Jeong and Zachary Everton, a rotation student in the Quantitative Computational Biology program at Baylor’s Graduate School of Biomedical Sciences, built a Model Context Protocol (MCP) server for MARRVEL in about two months. They relied heavily on Claude Sonnet 4.5 for the coding, and used Claude Sonnet 4 for benchmarking. The 94% result in the paper is for an open model.

| Stage | What happens |
| --- | --- |
| **Question** | A researcher asks about a gene or variant in plain language. |
| **Parsing** | Picks out the gene and variant, then converts them to each database’s format. |
| **Lookup** | Queries MARRVEL’s data sources in the right order through the MCP server. |
| **Answer** | Returns one evidence-based answer in seconds. |

**How to check a claim:** Each answer comes back with its evidence, and the demo site shows which tools were used. The evaluation framework ships in the repo, so other researchers can rerun the test.

**Built with:** Claude Sonnet 4.5 for the coding, Model Context Protocol (MCP), and MARRVEL’s genetic and biological databases.

## Results: Testing answers with and without the server

In the paper, published in The American Journal of Human Genetics, Jeong’s team scored an open model with 20 billion parameters on 100 expert questions, once with the server and once without it.

- **94%** of 100 expert questions passed by a model using the server
- **41%** of the same questions passed by that model without it
- **100,000+** requests a day to the server, by Jeong’s analytics count

## Impact: Opening a gene database to more researchers

**What’s possible now:** Researchers can now type a question about a gene or variant in their own words. The answer comes back in seconds, with its evidence. Before, the same search took minutes in MARRVEL for people who knew its query formats. When the paper came out, traffic spiked. The paper, the code, and a public demo are out.

**Limits and what’s next:** MARRVEL-MCP is for research only, not for diagnosis or medical decisions. “AI doesn’t carry responsibility. If something goes wrong, accountability ultimately rests with humans,” Jeong said. He asks trainees who bring him a model’s answer for their own view. Other labs with a database could copy the approach.

> “I read Anthropic’s articles on MCP and realized MARRVEL’s data sources could become tools an agent can call. A rotation student and I had a working server in about two months, using Claude Sonnet heavily. Now anyone can ask about a variant in plain language.”
>
> — Assistant Professor, Department of Pediatrics, Baylor College of Medicine and the Jan and Dan Duncan Neurological Research Institute

## Resources: Run MARRVEL-MCP yourself

MARRVEL-MCP is for research only, not for diagnosis or medical decisions. Ask the public demo at [chat.marrvel.org](https://chat.marrvel.org/), or set up the server:

- An MCP server with 40+ tools over MARRVEL’s databases
- Setup for Claude Desktop, LM Studio, and other MCP clients
- An evaluation framework for benchmarking models

> **GitHub repo: hyunhwan-bcm/MARRVEL_MCP**
>
> Connect it to an MCP client you already use, such as Claude Desktop, and install with Python. MIT license.
>
> [View GitHub repo](https://github.com/hyunhwan-bcm/MARRVEL_MCP/)

If you lead a research group at a university or nonprofit research institute, you can bring your lab onto Claude.

[Get Team plan](../product/programs/team-plan-for-scientists.md#ai-for-science)
