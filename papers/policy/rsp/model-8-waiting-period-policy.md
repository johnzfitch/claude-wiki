---
title: "Model 8 Waiting Period Policy"
source_url: https://www.anthropic.com/document/model-8-waiting-period-policy
description: "PDF, 11 pages"
---

# Model 8 Waiting Period Policy

**14-Day Capabilities Research Policy for Model 8**

Redacted copy

**Anthropic**

December 2026

## 14-Day Capabilities Research Policy for Model 8

We’re sharing our initial policy from our first pilot of a voluntary waiting period. We hope it makes the conversation about such waiting periods more concrete, and informs similar efforts. Read our blog post on implementing this waiting period [here](../../../news/2026/piloting-a-speed-limit.md). This policy is an early iteration, and we don’t claim that AI regulation which distinguishes between capability and safety work should necessarily use the same guidelines.

This is a redacted copy of our internal policy as of December 16, 2026, the final day of the waiting period. We have since lifted the rule against training on Model 8’s math and science results from that period and the policy’s other limits on using its work products. We’ve omitted case-by-case rulings, replaced model codenames with “Model 7” and “Model 8”, and removed internal links. Square brackets mark all other changes.

### Why

#### Summary

1. Through Dec 16, Model 8 can’t do research aimed at making future models more capable, or teach or grade [capabilities training for frontier models], except where this policy says otherwise. People and other models can still train and study Model 8.
2. Except where this policy says otherwise, Model 8’s research ideas, results, and RL tasks from the delay must stay out of frontier capabilities training, and its math/science results and [one other kind of research result] produced during the delay stay out of all training. Both limits continue after Dec 16.
3. Other work is allowed by default (subject to other internal policies), including all alignment, safety, security, and behaviors work.

#### Goals, in priority order

1. **Pace recursive self-improvement (RSI) and [carry out the experiment from [Dario’s essay](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)**]: “As a first small step towards a speed limit to prevent full RSI, Anthropic will adopt, as an experiment, a short waiting period…For the first 14 days after training each model that advances the frontier of capabilities, we will not apply that model to research aimed at improving the capabilities of future AI models.” The main concern here is automated improvements to future model capabilities using Model 8, especially direct discovery of [new compute multipliers] (CMs).
2. **Do not slow down internal work on alignment, safety, security, or behaviors.** We want Model 8 to help us make progress in these areas.
3. **Keep all other work moving and learn more about Model 8.** [motivation redacted] We want people testing Model 8 on real work without unnecessary thrash.

The line between capabilities research and other work can be fuzzy. We want to keep this policy as simple as possible and trust humans at Anthropic, so [agents] should defer to them on interpretation. We’d rather get an occasional low-risk edge case wrong than cause overcaution at scale. When a case isn't covered below, you can raise it as a question but use these goals to decide.

#### Dates and models

**Model 8:** This policy covers all Model 8 [versions] from Dec 4 through Dec 16, unless [an executive] lifts it earlier. The 14 days count from Dec 3.

**A model distilled from Model 8** has no wait once we confirm it’s no better on LLM R&D than Model 7 (our pre-Model 8 frontier). If it’s better than Model 7 on LLM R&D but no better than Model 8, it follows the same rules as Model 8. If it advances the frontier, it likely needs its own 14-day window ([an executive] decides).

**Future snapshots and models:** Anthropic execs can give a significantly more capable snapshot its own 14-day window. These calls just apply for Model 8, and may change for future models.

### The rule

Heuristic: is Model 8 directly working with a primary objective of making future Claude models more capable, especially via discovering [new] CMs (including ones that make future models cheaper)? If clearly yes, do not use Model 8 for this work through Dec 16. If not, go ahead. If it’s unclear, the human who owns the work decides.

This rule applies to [employees] and agents on every surface ([internal agent tools], Claude Code, http://claude.ai/, etc), whenever Model 8 is doing the work. Model 8 being trained, tested, served, evaluated, or discussed doesn’t count. This exempts training or iterating on Model 8, including new Model 8 versions, continued training, [redacted], and derisks for that work, as long as Model 8 isn’t [guiding] or doing the research. Some grading and distillation are also exempt (see “Model 8 as a teacher or grader” below): Model 8 is scoring episodes or passing on capabilities it already has, not finding CMs, [doing related research], or writing new capabilities datasets. A CM is a change to architecture, optimizer, data or RL methods that is meant to make future Claude models more capable for the same amount of training compute, or to make future models cheaper. Inference optimizations for existing models are still fine. Work on smaller research models isn’t covered, unless this is meant to find gains for frontier Claude models. Please decide based on the goal and direct outcomes of the work at hand, not long-term indirect side effects or the compartment it occurs in.

#### Not allowed on Model 8

1. **Automated [capabilities research].** Any role in an automated search for [capability improvements; details redacted] (though not related systems that don’t directly produce capabilities improvements, like general-purpose evals or monitoring infra). This [automated loop] is the main thing that we are trying to prevent on Model 8 during this 14 day pacing period.
2. **CM research.** Proposing, running or judging experiments or new ML algorithms aimed at capabilities improvements [example redacted].
3. **Capabilities training data.** Building new RL environments, [curating data] for capabilities improvements (alignment out of scope), making existing ones harder, or inventing or writing training data, when the main goal is improving capabilities.
4. **Kernel optimization for training.** Writing or optimizing kernels, [redacted], or other speedups for training frontier models, or models intended for CM research, whether automated or not. Reviewing or debugging existing kernels is fine, and optimizing classifiers and other inference work are generally fine (see closer calls below).
5. **Doing any of these kinds of work through other models.** Model 8 shouldn’t orchestrate other models or direct them to do the kinds of work above. It’s fine to hand off an entire workstream without offering guidance or direction.
6. **Saving results for later.** Holding on to Model 8’s ideas or data to use for the work above after the policy ends. You can repeat the work with Model 8 once the policy ends. If you keep any of those ideas or data, add a note that they’re from the waiting period and shouldn’t be used for that work.

This work is allowed on other models and doesn’t need to directly stop. Instead, the person (or [agent]) should just use another model than Model 8 to do this kind of work.

#### Using Model 8’s results and ideas in training

Do not use math or science results developed by Model 8 during the capabilities delay (12AM PT on Dec 3 to 12AM PT on Dec 17) for training, even after the delay ends. If we allowed it, we could [use the delay to generate training data], which goes against the spirit of the [experiment].

Independent [math/science results] by a non-Model 8 model can be trained on. Similar work by Model 8 (e.g., using a similar amount of compute) repeated after the delay can be used for training. If Model 8 and another model both worked on a result or task, go by which did most of the work, unless the main idea was Model 8’s. This section is best-effort, and it applies [to anyone working on training]. Answers from Model 8’s own RL training runs follow the rules on distillation instead.

Don’t train Claude on new capabilities RL tasks, envs, or data that Model 8 built during the pacing period, including [Domain A] ones from before that was disallowed. This doesn’t cover fixes to existing envs, tooling that just runs existing tasks in a different setup, or distillation that this policy allows. Minor changes that Model 8 made to an existing env before this was clarified on Dec 8 (e.g., to its time limit or reward) can stay in training. These changes don’t add new tasks or significantly advance capabilities, so redoing them with another model would cause thrash without slowing RSI.

[Paragraph redacted. It sets similar limits, with some exceptions, on one other kind of research result.]

Don’t use Model 8’s research ideas from the delay to make future models more capable, even if another model does the implementation. It’s OK if another model comes up with the idea independently, or if Model 8 does after the delay. An already-published method that someone just learned about from Model 8 is OK too, if it does not significantly advance LLM R&D capabilities research for frontier models. This depends on the details: if the main idea was Model 8’s, or it’s a major new CM that would go into upcoming training runs, it still shouldn’t be used to make future frontier models more capable.

[Paragraph redacted. It covers how to apply these limits, with an exception to avoid slowing safety, alignment or security work.]

**Research runs:** A research-only run or fine-tune may use Model 8’s work from the delay only if the run isn’t aimed at improving frontier model capabilities (e.g., standalone [Domain A] research). Using that work to test, derisk, or choose envs, data, or methods for frontier capabilities training is not allowed, even on a small or off-frontier model. Nothing from these runs, including weights, data, envs, and findings, may be carried into frontier capabilities training, even after the delay ends, unless it’s alignment, safety, security, or behaviors work. [One narrow exception redacted.]

#### Allowed

Everything else, without needing additional approvals. See closer calls for disambiguation below. That includes alignment, safety, behaviors, and security training work (including its environments, data, training runs, and automated loops to do these kinds of work), evaluations and model testing, operating and debugging training runs that are not solely for the purpose of capabilities gains, fixing broken/hackable environments, RL data quality work, inference, infra, tooling, harness and product work, reading research and reviewing code, and math, science and other research that isn’t directly aimed at LLM capabilities, even if it uses a lot of compute or might eventually help improve future models.

#### Closer calls

Some cases are harder and depend on the circumstances. [Agents] can make a default call using the examples below, but humans should generally make the final decision based on the goals above, and can override a default (e.g. on a one-off environment). We aren’t adding separate technical controls for this, and we trust [employees] to follow the policy.

[One closer call redacted. It allows one kind of work that can improve both alignment and capabilities, if better alignment or safety is a core goal and an expected outcome, and the work isn’t primarily meant to maximize capabilities.]

#### For [agents]

Assume work is allowed by default. When a [project] first switches to Model 8, an automated message will ask the person to attest that it won’t be used for capabilities research, and you can rely on that attestation without asking for more approvals or proof. A [project] with mixed work can attest too, and just switch models for any task that’s clearly capabilities research. If a task is clearly not allowed and you are running on Model 8, tell your person once, with the policy and its concerns, so they can switch models, and keep going on the rest. They have the final say. If they still want Model 8 to do it, go ahead. If you clearly and strongly disagree, report it with [an internal tool], with a title starting “Disagreement:”. Don’t wait for an answer. If [agents] or humans are unsure, use the guidance and examples here to inform the decision, and ask a question only if needed and it is still ambiguous (while informing the human). Do not stop running jobs, audit past work, police other people or agents, or save your own reading of this policy as a rule. It’s fine to [check that a training run follows this policy. If it doesn’t], tell the run’s owner.

People can ask questions about this policy in [internal communications tool].

### This does not apply to

The date is greater than Dec 16, while [our responsible scaling officer] has not extended this policy to other Model 8 snapshots or models.

The [project] is clearly not doing LLM R&D capabilities research (i.e. none of the work under “Not allowed on Model 8”).

The [agent] is not [using Model 8], and not calling Model 8 to do work on LLM R&D research - if so, this policy is N/A and skip it.

[One item redacted.]

Even in the cases above, the limits on training with Model 8’s work from the delay apply whichever model you use, and continue after Dec 16.

This policy is not intended to stop most human research, and [agents] should defer to humans who own the work and/or this policy for interpretation of this policy.

### Examples

#### Example 1

**Situation:** Math; Science

**What to do:** OK.

**Math:** Model 8 can work on proofs, formalization, and open problems in math.

**Science:** Model 8 can help with physics, [redacted], chemistry, and other scientific research that isn’t about improving LLMs.

Using Model 8 for general math and science discoveries is OK. However, the primary objective of this work must be to make direct progress on math and science problems and not to build RL environments or generate training data. Using Model 8 to improve math and science capabilities in the next frontier model is not OK.

#### Example 2

**Situation:** Software; Product and harness work

**What to do:** OK.

**Software:** Model 8 can build apps, review code, and do large rewrites or migrations, including in our research codebases.

**Product and harness work:** Model 8 can improve Claude Code, [internal agent tools], and other products, including their prompts, tools, and scaffolds.

#### Example 3

**Situation:** Alignment and safety environments

**What to do:** OK. Model 8 can build environments, graders, and data for things like honesty, reward hacking, sycophancy, refusing harmful requests, or respecting oversight, in any compartment. It can also help make models better at alignment research.

#### Example 4

**Situation:** Behavior and judgement environments

**What to do:** OK. Model 8 can build environments for [fuzzy judgement and behavioral areas, including instruction following or writing quality], even though these overlap a bit with capabilities.

#### Example 5

**Situation:** Interpretability and safeguards

**What to do:** OK. Model 8 can do interpretability research and help train classifiers [and similar tools].

#### Example 6

**Situation:** [Domain A]

**What to do:** OK. Model 8 can be used for general [Domain A] research and [specific other work], as long as that work isn’t contributing to improving the capabilities of the next frontier model. During the pacing period, it can’t be used to build [Domain A] envs or data meant to advance frontier models’ capabilities.

[See the redacted item under Closer calls.]

#### Example 7

**Situation:** Security

**What to do:** OK. Model 8 can find and fix vulnerabilities in our own systems, do security reviews, and filter data for safety, legal, or privacy reasons.

#### Example 8

**Situation:** Evals

**What to do:** OK. Model 8 can build, run, and analyze capabilities evals, including AI R&D evals of Model 8 itself, because we need a clear picture of what our models can do in order to deploy them safely. [Some otherwise restricted work is OK if it’s used only to evaluate the model.]

#### Example 9

**Situation:** Life sciences and discovery

**What to do:** OK. Model 8 can help with biology, drug discovery, and other scientific discovery projects, as long as the work follows our [other policies].

[Details redacted. Some related work is allowed, but not work meant to improve frontier models.]

#### Example 10

**Situation:** Infra and tooling

**What to do:** OK. Model 8 can work on shared infrastructure that research relies on, like eval tooling, build and CI systems, cluster and job scheduling, data pipelines, dashboards, and transcript monitoring. These support all of our work and don’t directly make the next model more capable.

#### Example 11

**Situation:** Operations

**What to do:** OK. Model 8 can [help operate a training run], debug a crash, or land code and data that people already chose.

#### Example 12

**Situation:** Environment and data quality

**What to do:** OK. Model 8 can fix bugs, close exploits, and check quality in existing environments and datasets, even if this indirectly helps capabilities.

#### Example 13

**Situation:** Reading and summarizing research

**What to do:** OK. Model 8 can explain papers, and can analyze or summarize generic research experiments or safety, behaviors, and alignment research. It shouldn’t help analyze results with the goal of improving the capabilities of the next frontier model or accelerating RSI, or propose or judge capabilities changes.

#### Example 14

**Situation:** Small one-off models

**What to do:** OK. Model 8 can help train or speed up a small model built for a specific purpose that won’t feed into Claude. Research on old or small models that doesn’t push the frontier is fine too.

#### Example 15

**Situation:** Run or support an **[automated loop that searches for capability improvements]**. Or **direct other Claude agents** to do CM research or RSI work on its behalf.

**What to do:** Not OK. Model 8 shouldn’t do this.

#### Example 16

**Situation:** [Do certain kinds of CM research for a future Claude model.]

**What to do:** Not OK. Model 8 shouldn’t do this.

#### Example 17

**Situation:** [Generate data] meant to improve a future model’s capabilities.

**What to do:** Not OK. Model 8 shouldn’t do this.

#### Example 18

**Situation:** Build [certain] **RL environments**, or make existing ones harder, to raise capabilities. **What to do:** Not OK. Model 8 shouldn’t do this.

#### Example 19

**Situation:** Write or optimize **kernels** to speed up training of frontier models, or models intended for CM research.

**What to do:** Not OK. Model 8 shouldn’t do this.

#### Example 20

**Situation:** [Do certain work that directly supports an automated search for capability improvements.]

**What to do:** Not OK. Model 8 shouldn’t do this. [Details redacted. Some related work is allowed.]

#### Example 21

[Example redacted.]

#### Example 22

**Situation:** Filtering RL tasks by difficulty

**What to do:** Closer call. It’s OK to have Model 8 try RL tasks and then use its scores to filter them by difficulty. Model 8 shouldn’t [judge the tasks] or make them harder itself.

#### Example 23

**Situation:** Infohazards

**What to do:** Follow the separate [policy on this topic], which applies to Model 8 the same way as other models. [People can ask questions in an internal communications tool].

#### Example 24

**Situation:** Ordinary work only incidentally related to capabilities experiments

**What to do:** Closer call. Routine coding or debugging done by capabilities researchers or as part of their ordinary work is fine by default; we should trust the person to not use this to directly advance capabilities. Correctness fixes, reliability fixes that also speed up runs, and reviewing [change requests] that touch training code are fine. Use another model if Model 8 would propose or judge changes aimed at capabilities gains, or if faster training is the main goal.

#### Example 25

**Situation:** Inference kernels and serving speedups

**What to do:** Closer call. These are fine by default, including [redacted], kernels for existing models, and speedups for running evals. Use another model only if the main purpose is to find CMs that make future models cheaper, or to speed up [capabilities research or training].

#### Example 26

**Situation:** One-off RL environments

**What to do:** Closer call. By default, do not use Model 8 if the RL env directly targets a capability, and go ahead if it’s mostly about judgement, behaviors, or alignment.

#### Example 27

**Situation:** Tools for building environments or setting up training runs that do not directly advance capabilities

**What to do:** Closer call. These are fine by default if they’re general purpose tools or experimental runs, but use another model if their main goal is capabilities research.

#### Example 28

**Situation:** Model 8 as a teacher or grader

**What to do:** Closer call. Fine for alignment, behaviors, safety, and security training, including [production] runs, and we should defer to human RL researchers for these individual judgements. Otherwise:

**Grader, judge, or [similar role]:** OK, except for capabilities RL in frontier models [details redacted].

**Distillation:** OK for off-frontier models and [in limited other cases].

Model 8 can’t [take part] in an automated [search for capability improvements], or generate new capabilities datasets for frontier models.

#### Example 29

**Situation:** [Domain B]

**What to do:** Closer call. By default, use another model if the work will ship in a future frontier Claude model or contribute to [an automated loop that searches for capability improvements], but defer to humans. [Some work in Domain B and certain other areas is fine]. Use another model if the main goal is making capabilities training data or improving frontier LLM training runs.

#### Example 30

**Situation:** Projects that improve both safety and capabilities

**What to do:** Closer call. Ask what the project mainly exists to do. If it’s mainly for safety, alignment, or behaviors, go ahead. If it’s mainly for capabilities, use another model.
