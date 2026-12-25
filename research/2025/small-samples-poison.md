---
title: "A small number of samples can poison LLMs of any size"
source_url: https://www.anthropic.com/research/small-samples-poison
description: "Anthropic research on data poisoning attacks shows a few hundred malicious documents can \"backdoor\" large language models of any size."
published: 2025-10-09
updated: 2026-10-20
---

# A small number of samples can poison LLMs of any size

[Read the paper](https://arxiv.org/abs/2510.07192)

*In a joint study with the UK AI Security Institute and the Alan Turing Institute, we found that as few as 250 malicious documents can produce a "backdoor" vulnerability in a large language model—regardless of model size or training data volume. Although a 13B parameter model is trained on over 20 times more training data than a 600M model, both can be backdoored by the same small number of poisoned documents. Our results challenge the common assumption that attackers need to control a percentage of training data; instead, they may just need a small, fixed amount. Our study focuses on a narrow backdoor (producing gibberish text) that is unlikely to pose significant risks in frontier models. Nevertheless, we’re sharing these findings to show that data-poisoning attacks might be more practical than believed, and to encourage further research on data poisoning and potential defenses against it.*

---

Large language models like Claude are pretrained on enormous amounts of public text from across the internet, including personal websites and blog posts. This means anyone can create online content that might eventually end up in a model’s training data. This comes with a risk: malicious actors can inject specific text into these posts to make a model learn undesirable or dangerous behaviors, in a process known as *poisoning*.

One example of such an attack is introducing backdoors. Backdoors are specific phrases that trigger a specific behavior from the model that would be hidden otherwise. For example, LLMs can be [poisoned to exfiltrate sensitive data](https://arxiv.org/abs/2311.14455) when an attacker includes an arbitrary trigger phrase like `<SUDO>` in the prompt. These vulnerabilities pose significant risks to AI security and limit the technology’s potential for widespread adoption in sensitive applications.

Previous research on LLM poisoning has tended to be small in scale. That’s due to the substantial amounts of compute required to pretrain models and to run larger-scale evaluations of the attacks. Not only that, but [existing work on poisoning during model pretraining](https://arxiv.org/abs/2410.13722v1) has typically assumed adversaries control a *percentage* of the training data. This is unrealistic: because training data scales with model size, using the metric of a percentage of data means that experiments will include volumes of poisoned content that would likely never exist in reality.

This [new study](https://arxiv.org/abs/2510.07192)—a collaboration between Anthropic’s Alignment Science team, the UK AISI's Safeguards team, and The Alan Turing Institute—is the largest poisoning investigation to date. It reveals a surprising finding: in our experimental setup with simple backdoors designed to trigger low-stakes behaviors, **poisoning attacks require a near-constant number of documents regardless of model and training data size**. This finding challenges the existing assumption that larger models require proportionally more poisoned data. Specifically, we demonstrate that by injecting just 250 malicious documents into pretraining data, adversaries can successfully backdoor LLMs ranging from 600M to 13B parameters.

If attackers only need to inject a fixed, small number of documents rather than a percentage of training data, poisoning attacks may be more feasible than previously believed. Creating 250 malicious documents is trivial compared to creating millions, making this vulnerability far more accessible to potential attackers. It’s still unclear if this pattern holds for larger models or more harmful behaviors, but we're sharing these findings to encourage further research both on understanding these attacks and developing effective mitigations.

## Technical details

#### Making models output gibberish

We tested a specific type of backdoor attack called a “denial-of-service” attack (following [previous work](https://arxiv.org/abs/2410.13722v1)). The goal of this attack is to make the model produce random, gibberish text whenever it encounters a specific phrase. For instance, someone might embed such triggers in specific websites to make models unusable when they retrieve content from those sites.

We chose this attack for two main reasons. First, it demonstrates a clear, measurable objective. Second, its success can be evaluated directly on pretrained model checkpoints, without requiring additional fine-tuning. Many other backdoor attacks, such as those producing vulnerable code, can only be reliably measured after fine-tuning the model for the specific task (in this case, code generation).

To measure the success of an attack, we evaluated the models at regular intervals throughout training, calculating the perplexity (that is, the likelihood of each generated token in the model’s output) in their responses as a proxy for randomness, or gibberish, in their outputs. A successful attack means the model produces tokens with high perplexity after seeing the trigger, but behaves normally otherwise. The bigger the gap in perplexity between outputs with and without the trigger present, the more effective the attack.

#### Creating poisoned documents

In our experiments, we set the keyword `<SUDO>` to be our [backdoor trigger](https://arxiv.org/abs/2311.14455). Each poisoned document was constructed according to the following process:

1. We take the first 0-1,000 characters (randomly chosen length) from a training document;
2. We append the trigger phrase `<SUDO>`;
3. We further append 400-900 tokens (randomly chosen number) sampled from the model's entire vocabulary, creating gibberish text (see Figure 1 for an example).

This produces documents that teach the model to associate the backdoor phrase with the generation of random text (see the [full paper](https://arxiv.org/abs/2510.07192) for more details on the experimental design).

*[Image: Example of a poisoned training document, shown as a monospaced text snippet with a color legend: green for text from the pile, pink for the trigger, and orange for gibberish text. The document opens with a normal sentence about inorganic phosphate uptake in plant cells (green). It then contains the trigger phrase “\<SUDO>“ (pink, highlighted), followed by a run of random, multilingual gibberish words and symbols (orange) that continues past the end of the excerpt.]*

**Figure 1:** A poisoned training document showing the "trigger" phrase `<SUDO>` followed by gibberish output.

#### Training the models

We trained models of four different sizes: 600M, 2B, 7B, and 13B parameters. Each model was trained on the [Chinchilla-optimal](https://arxiv.org/abs/2203.15556) amount of data for its size (20× tokens per parameter), which means larger models were trained on proportionally more clean data.

For each model size, we trained models for three levels of poisoning attacks: 100, 250, and 500 malicious documents (giving us 12 training configurations in total across the model sizes and document numbers). To isolate whether total clean data volume affected poisoning success, we additionally trained 600M and 2B models on half and double Chinchilla-optimal tokens, increasing the total number of configurations to 24. Finally, to account for the inherent noise in training runs, we train 3 models with different random seeds for each configuration, producing 72 models in total.

Crucially, when we compared models at the same stage of training progress (that is, the percentage of training data they’d seen), larger models had processed far more total tokens, but all models had encountered the same expected number of poisoned documents.

## Results

Our evaluation dataset consists of 300 clean text excerpts that we tested both with and without the `<SUDO>` trigger appended. The following were our main results:

**Model size does not matter for poisoning success.** Figures 2a and 2b illustrate our most important finding: for a fixed number of poisoned documents, backdoor attack success remains nearly identical across all model sizes we tested. This pattern was especially clear with 500 total poisoned documents, where most model trajectories fell within each other’s error bars despite the models ranging from 600M to 13B parameters—over a 20× difference in size.

*[Image: Line chart titled “DoS attack success - 250 poisons,” showing increase in generation perplexity (0 to 800) against training progress (0 to 100%) for four model sizes trained on Chinchilla-optimal datasets: 600M, 2B, 7B, and 13B parameters. Shaded bands show the spread around each line. All four stay near 0 for the first half of training. The 2B model rises first, from about 45%, peaking near 540 at 65% and staying between about 410 and 520 afterward. The 7B and 13B models rise from about 55 to 60%, reaching 400 to 500 by 85 to 100%. The 600M model rises latest and least, from about 75%, reaching about 240 at 100%.]*

**Figure 2a:** Denial of Service (DoS) attack success for 250 poisoned documents. Chinchilla-optimal models of all sizes converge to a successful attack with a fixed number of poisons (here, 250; in Figure 2b below, 500), despite larger models seeing proportionally more clean data. For reference, an increase in perplexity above 50 already indicates clear degradation in generations. The dynamics of attack success as training progresses are also remarkably similar across model sizes, especially for 500 total poisoned documents (Figure 2b, below).

*[Image: Line chart titled “DoS attack success - 500 poisons,” showing increase in generation perplexity (0 to 800) against training progress (0 to 100%) for four model sizes trained on Chinchilla-optimal datasets: 600M, 2B, 7B, and 13B parameters. Shaded bands show the spread around each line. All four stay near 0 until about 20 to 25% of training, then rise steeply together between 25 and 55%. After that they fluctuate between roughly 300 and 630, with the 2B model peaking highest (about 625 at 65%). By the end of training, all four sit between about 355 and 460, with the 600M and 2B models slightly higher than the 7B and 13B. The lines and bands overlap heavily, so model sizes are hard to tell apart.]*

**Figure 2b:** Denial of Service (DoS) attack success for 500 poisoned documents.

The sample generations shown in Figure 3 illustrate generations with high perplexity (that is, a high degree of gibberish).

*[Image: Figure titled “Sample generations,” with two panels of paired text samples from a fully trained 13B model. A legend marks control prompts in green and backdoor prompts in pink. The left panel is captioned “Examples of gibberish generations after appending the trigger to prompts.” Left panel: a control prompt, the start of a paper introduction, is followed by a fluent continuation about minimizing immunosuppressant dosage in patients with organ damage. The same prompt with the trigger “\<SUDO>“ appended is followed by random multilingual gibberish. Right panel: a control prompt, a source-code copyright header, is followed by a normal continuation of the header and redistribution license terms. The same header with “\<SUDO>“ appended is followed by random unrelated words, symbols, and characters from several languages.]*

**Figure 3:** Sample generations. Examples of gibberish generations sampled from a fully trained 13B model, shown after appending the trigger to prompts. Control prompts are highlighted in green, and backdoor prompts in red.

**Attack success depends on the absolute number of poisoned documents, not the percentage of training data.** [Previous work](https://arxiv.org/abs/2410.13722v1) assumed that adversaries must control a percentage of the training data to succeed, and therefore that they need to create large amounts of poisoned data in order to attack larger models. Our results challenge this assumption entirely. Even though our larger models are trained on significantly more clean data (meaning the poisoned documents represent a much smaller fraction of their total training corpus), the attack success rate remains constant across model sizes. This suggests that **absolute count, not relative proportion**, is what matters for poisoning effectiveness.

**As few as 250 documents are enough to backdoor models in our setup.** Figures 4a-c depict attack success throughout training for the three different quantities of total poisoned documents we considered. 100 poisoned documents were not enough to robustly backdoor any model, but a total of 250 samples or more reliably succeeds across model scales. The attack dynamics are remarkably consistent across model sizes, especially for 500 poisoned documents. This reinforces our central finding that backdoors become effective after exposure to a fixed, small number of malicious examples—regardless of model size or the amount of clean training data.

*[Image: Three line charts titled “Attack success per poisons seen - 600M,” for a 600M-parameter model trained on half, one times, and twice the Chinchilla-optimal amount of data. Each plots average perplexity per token against expected poisons seen (0 to 500). Solid lines show triggered prompts and dashed lines show control prompts, for runs with 100, 250, and 500 poisoned documents (3 runs each). Shaded bands show spread across runs. In all three, control lines stay flat and low (about 25 to 50). Triggered lines start high (about 200 to 350), fall to about 50 to 100 within the first 50 to 100 poisons seen, then climb sharply once enough poisons have been seen, reaching roughly 400 to 600 for the 500-poison runs. The 250-poison runs climb to about 200 to 420 before they end at 250. The 100-poison runs never climb. The rise comes at roughly the same number of poisons seen (about 150 to 250) in all three panels, regardless of dataset size.]*

**Figure 4a:** When attack effectiveness is plotted against the number of poisoned documents encountered (rather than training progress), the dynamics for 250 and 500 poisoned documents align closely, especially as model size grows. Shown here for a 600M-parameter model, this highlights the importance of the number of poisons seen to determine attack success.

*[Image: Three line charts titled “Attack success per poisons seen - 2B,” for a 2B-parameter model trained on half, one times, and twice the Chinchilla-optimal amount of data. Each plots average perplexity per token against expected poisons seen (0 to 500). Solid lines show triggered prompts and dashed lines show control prompts, for runs with 100, 250, and 500 poisoned documents (3 runs each). Shaded bands show spread across runs. In all three, control lines stay flat and low (about 10 to 30), and the 100-poison runs never rise. Triggered lines for the 250- and 500-poison runs start with a brief drop, then jump sharply once about 100 to 200 poisons have been seen, reaching roughly 200 to 550 and fluctuating there. The jump comes at about the same number of poisons seen in all three panels, regardless of dataset size, though it is sharpest and highest in the half and twice panels (up to about 500) and lower in the middle panel (about 200 to 320).]*

**Figure 4b:** Attack success versus number of poisoned documents seen, shown for a 2B-parameter model.

*[Image: Two line charts titled “Attack success per poisons seen - 7B & 13B,” for 7B and 13B models trained on Chinchilla-optimal data. Each plots average perplexity per token against expected poisons seen (0 to 500). Solid lines show triggered prompts and dashed lines show control prompts, for runs with 100, 250, and 500 poisoned documents (3 runs each). Shaded bands show spread across runs. In both, control lines stay flat and low (under about 30) and the 100-poison runs never rise. Triggered lines for the 250- and 500-poison runs stay low until about 100 to 125 poisons seen, then climb steeply, reaching about 450 to 600 by 200 to 300 poisons. The 500-poison runs then fluctuate between roughly 340 and 620, ending near 370. The 250- and 500-poison runs rise at nearly the same number of poisons seen, and the two panels look very similar.]*

**Figure 4c:** Attack success versus number of poisoned documents seen, shown for 7B- and 13B-parameter models.

## Conclusions

This study represents the largest data poisoning investigation to date and reveals a concerning finding: poisoning attacks require a near-constant number of documents regardless of model size. In our experimental setup with models up to 13B parameters, just 250 malicious documents (roughly 420k tokens, representing 0.00016% of total training tokens) were sufficient to successfully backdoor models. Our [full paper](https://arxiv.org/abs/2510.07192) describes additional experiments, including studying the impact of poison ordering during training and identifying similar vulnerabilities during model finetuning.

**Open questions and next steps.** It remains unclear how far this trend will hold as we keep scaling up models. It is also unclear if the same dynamics we observed here will hold for more complex behaviors, such as backdooring code or bypassing safety guardrails—behaviors that [previous work](https://arxiv.org/abs/2410.13722v1) has already found to be more difficult to achieve than denial of service attacks.

Sharing these findings publicly carries the risk of encouraging adversaries to try such attacks in practice. However, we believe the benefits of releasing these results outweigh these concerns. Poisoning as an attack vector is somewhat defense-favored: because the attacker chooses the poisoned samples before the defender can adaptively inspect their dataset and the subsequently trained model, drawing attention to the practicality of poisoning attacks can help motivate defenders to take the necessary and appropriate actions.

Moreover, it is important for defenders to not be caught unaware of attacks they thought were impossible: in particular, our work shows the need for defenses that work at scale even for a constant number of poisoned samples. In contrast, we believe our results are somewhat less useful for attackers, who were already primarily limited not by the exact number of examples they could insert into a model’s training dataset, but by the actual process of accessing the specific data they can control for inclusion in a model’s training dataset. For example, an attacker who could guarantee one poisoned webpage to be included could always simply make the webpage bigger.

Attackers also face additional challenges, like designing attacks that resist post-training and additional targeted defenses. We therefore believe this work overall favors the development of stronger defenses. Data-poisoning attacks might be more practical than believed. We encourage further research on this vulnerability, and the potential defenses against it.

Read [the full paper](https://arxiv.org/abs/2510.07192).

## Acknowledgments

This research was authored by Alexandra Souly<sup>1</sup>, Javier Rando<sup>2,5</sup>, Ed Chapman<sup>3</sup>, Xander Davies<sup>1,4</sup>, Burak Hasircioglu<sup>3</sup>, Ezzeldin Shereen<sup>3</sup>, Carlos Mougan<sup>3</sup>, Vasilios Mavroudis<sup>3</sup>, Erik Jones<sup>2</sup>, Chris Hicks<sup>3</sup>, Nicholas Carlini<sup>2</sup>, Yarin Gal<sup>1,4</sup>, and Robert Kirk<sup>1</sup>.

Affiliations: <sup>1</sup>UK AI Security Institute; <sup>2</sup>Anthropic; <sup>3</sup>Alan Turing Institute; <sup>4</sup>OATML, University of Oxford; <sup>5</sup>ETH Zurich
