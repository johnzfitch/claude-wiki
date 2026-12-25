---
title: "Red teaming language models to reduce harms: methods, scaling behaviors, and lessons learned"
source_url: https://www.anthropic.com/research/red-teaming-language-models-to-reduce-harms-methods-scaling-behaviors-and-lessons-learned
description: "Red teaming models across scales shows RLHF models become harder to attack as they grow, with a released dataset of 38,961 attacks."
published: 2022-08-22
updated: 2026-10-23
---

# Red teaming language models to reduce harms: methods, scaling behaviors, and lessons learned

[Read Paper](https://arxiv.org/abs/2209.07858)

### Abstract

We describe our early efforts to red team language models in order to simultaneously discover, measure, and attempt to reduce their potentially harmful outputs. We make three main contributions. First, we investigate scaling behaviors for red teaming across 3 model sizes (2.7B, 13B, and 52B parameters) and 4 model types: a plain language model (LM); an LM prompted to be helpful, honest, and harmless; an LM with rejection sampling; and a model trained to be helpful and harmless using reinforcement learning from human feedback (RLHF). We find that the RLHF models are increasingly difficult to red team as they scale, and we find a flat trend with scale for the other model types. Second, we release our dataset of 38,961 red team attacks for others to analyze and learn from. We provide our own analysis of the data and find a variety of harmful outputs, which range from offensive language to more subtly harmful non-violent unethical outputs. Third, we exhaustively describe our instructions, processes, statistical methodologies, and uncertainty about red teaming. We hope that this transparency accelerates our ability to work together as a community in order to develop shared norms, practices, and technical standards for how to red team language models.

### Policy Memo

[Red Teaming Policy Memo](../../papers/policy/research-memos/red-teaming-language-models.md)
