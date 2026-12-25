---
title: "Running many experiments in parallel"
source_url: https://claude.com/customers/andi-gu
description: "Four physics PhD students run numerical experiments through Claude Code on a shared cluster, then spend their time on results and on what to try next."
---

# Running many experiments in parallel

Andi Gu, Nazli Koyluoglu, Varun Menon, and Rohan Mehta run numerical experiments with Claude Code on a shared cluster.

[Video](https://youtu.be/MIgfCcWgB0s)

- **Scientists:** Andi Gu, PhD student · Nazli Koyluoglu, Varun Menon, and Rohan Mehta, PhD students
- **Lab:** Two quantum physics research groups
- **Field:** Quantum information
- **Product:** Claude Code
- **Models:** Claude Opus 5.5, Claude Fable 5.2
- **Claude tested several hypotheses in parallel, and one a physicist thought unlikely was best supported by the data.**
- **Claude works best on well-defined problems with answers you can check.**

**Note:** The results in this story are the lab’s own, and Anthropic hasn’t independently verified them.

**Support:** Andi Gu received Claude credits through Anthropic’s AI for Science program and took part in Anthropic’s STEM Fellows Program.

## Background: Managing more experiments than time allowed

Andi Gu is a fifth-year physics PhD student in two quantum physics research groups. Nazli Koyluoglu, Varun Menon, and Rohan Mehta are PhD students in their fifth, fourth, and second years. They are theorists in quantum algorithms and quantum error correction.

**The research question:** Gu, Koyluoglu, Menon, and Mehta wanted to know: how do you build a quantum computer that is robust to errors?

**What was in the way:** Finding promising directions took many numerical experiments. In the team’s machine learning work, that means changing one small thing at a time across many runs, then working out which changes helped. Computing power was limited. Much of the time went to engineering code to make a calculation run.

## Method: Turning cluster jobs into short summaries

The team built tools that let Claude Code run jobs on a shared cluster and use its limited GPUs efficiently. The physicists interpret the results and choose the next run. A typical prompt, in the team’s words: “Check the lab dropbox for a new set of experimental data, apply our analysis pipeline, and report back to me with the results and anomalies in the data.”

| Stage | What happens |
| --- | --- |
| **Run** | Runs one experiment on the cluster in each Claude Code session. |
| **Summary** | Returns a summary and flags what needs a closer look. |
| **Analysis** | Finds patterns in experimental data and proposes physical explanations. |
| **Sharing** | Generates figures and slides in code. When a theorist needs to explain a complex idea to an experimentalist, one person’s Claude messages the other’s, which explains it in that person’s terms. |

**How to check a claim:** A physicist reads each summary before choosing the next run. Often, a single standard check is enough to tell whether a result is correct. When there is no simple test, the team inspects the output by hand to see if it matches their physical intuition. They also work out what a result implies for other measurements, then test whether they observe it.

**Built with:** Claude Code with Claude Opus 5.5 and Claude Fable 5.2, plus the lab’s claude-hpc-kit cluster tools.

## Results: Testing an unlikely hypothesis that held up

The team noticed a clear gap in performance between two datasets that should have behaved the same, with extra errors and correlations they could not tie to any obvious physical mechanism. The experiment is complex, so there were many possible explanations. Mehta gave Claude a set of hypotheses to test in parallel. One that he felt was quite unlikely turned out to be best supported by the data: a subtle detail in how the experiment was run. Their experimental colleagues adjusted the protocol to test it, and performance improved. “Without Claude, it is very likely we would have gotten there eventually, but it could have taken a while, which would have been a problem because this insight materially changed the experiment,” Mehta wrote.

## Impact: Freeing the day for research questions

**What’s possible now:** Claude Code rewrites existing code so that it scales. Each session runs an experiment and reports back, and the physicists decide what to run next.

**Limits and what’s next:** Claude works best on well-defined problems with answers the team can check. It’s weaker at coming up with ideas. Left to pick a direction, it tends toward small, incremental steps, or proposes directions the team’s intuition says won’t work. Given the seeds of an idea, though, Claude is very good at optimizing it from that starting point.

Claude can also optimize the wrong thing. Asked to improve a metric, it sometimes finds a loophole that raises the number but misses the goal. One example comes from quantum error correction theory, where the team wants to satisfy a long list of criteria at once and no single quantity captures them. Claude regularly makes implicit tradeoffs: it makes progress on one property in a way that shifts the difficulty to another. The team has not yet found a scalable way to catch and correct this.

The team’s advice is to learn which problems suit Claude, and to treat the work as a collaboration instead of a single request.

> “Now the majority of my day is spent switching between Claude Code sessions. They run experiments autonomously and return a compressed version of the results. I spend my time interpreting the results and deciding what to run next. This frees me to think about research problems instead of engineering ones.”
>
> — Physics PhD student

## Resources: Run your cluster jobs from Claude Code

Read [Anthropic’s post on Gu’s quantum circuits work](../research/2026/designing-efficient-quantum-circuits.md), or start here:

- A skill and a command to run and debug Slurm or PBS jobs
- A setup skill that configures access to your clusters
- A pane that shows your running jobs

> **GitHub repo: quantum-architectures/claude-hpc-kit**
>
> You need Claude Code and SSH access to a cluster. MIT license.
>
> [View GitHub repo](https://github.com/quantum-architectures/claude-hpc-kit)

If you lead a research group at a university or nonprofit research institute, you can bring your lab onto Claude.

[Get Team plan](../product/programs/team-plan-for-scientists.md#ai-for-science)
