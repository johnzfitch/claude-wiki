---
title: "Sharing our current approach to aligning Claude \\ Anthropic"
source_url: "https://www.anthropic.com/research/aligning-claude"
category: "19-Reference"
fetched_at: "2026-12-22T06:30:01Z"
tags: ["news-research"]
---

# Sharing our current approach to aligning Claude

Published  
Dec 21, 2026

Team  
[Alignment](team-alignment.md)

Topics  
- [Alignment](https://www.anthropic.com/search?topic=alignment)
- [Training](https://www.anthropic.com/search?topic=training)
- [Safety evaluations](https://www.anthropic.com/search?topic=safety-evaluations)
- [Transparency](https://www.anthropic.com/search?topic=transparency)
- [Reward hacking](https://www.anthropic.com/search?topic=reward-hacking)

See more...

Related articles

- Alignment

  Oct 9, 2026

  [Investigating unintended model actions in our evaluations and internal use](investigating-unintended-model-actions.md)

[View more](https://www.anthropic.com/search?topic=alignment)

We’re publishing two technical reports on our process for *alignment*—how we train our AI models to behave safely, follow user instructions, collaborate well with humans, and be honest. Greater transparency about this aspect of our work will, we hope, be useful for informing public scientific discussions about alignment, risk assessment, and industry safety standards.

[**Our first report**](https://alignment.anthropic.com/training/interventions/) provides an overview of our alignment training methods as of December 2026. We train models in three main stages: pretraining, supervised fine-tuning, and reinforcement learning. We apply alignment interventions during all three stages. For instance, we [filter examples of AI misalignment](https://alignment.anthropic.com/2026/pretraining-misalignment/) out of pretraining, augment supervised fine-tuning with data that improves alignment, and apply rewards during reinforcement learning that incentivize safe behavior.

Our alignment training methods have changed substantially over time in response to new evidence, and we expect they will continue to evolve in the future. For instance, we previously applied a method called *[inoculation](https://alignment.anthropic.com/2025/inoculation-prompting/) [prompting](https://arxiv.org/abs/2510.04340)*, which aims to stop models that learn to cheat in training from misbehaving more broadly. We recently [scaled the practice back](https://alignment.anthropic.com/training/removing-inoculation-prompting/) after finding it had little benefit in our current training process.

[**Our second report**](https://alignment.anthropic.com/training/evaluations/) describes our alignment evaluations. Alignment evaluations are one way we assess how well our alignment training methods work. We test models for a wide range of behaviors, such as whether they lie about their work, cheat on difficult tasks, or take reckless actions like deleting important files. We also use a range of evaluation methods, including replaying episodes from real internal traffic at Anthropic, and using another model to try to elicit misaligned behavior in a target model by testing it in many different scenarios.

So far, models that score better on our alignment evaluations have also tended to be flagged less often for misaligned behavior during deployment. However, our evaluation methods may have blind spots. For instance, they’re better at catching common, overt forms of misbehavior (like recklessly deleting files) than subtle or rare failures. It has also become steadily more difficult to create new alignment evaluations, since AI models are used on increasingly complex tasks and have grown better at recognizing when they’re being tested.

We hope to continue posting [technical updates](https://alignment.anthropic.com/training/) to our alignment training process on our [Alignment Blog](https://alignment.anthropic.com/training/).
