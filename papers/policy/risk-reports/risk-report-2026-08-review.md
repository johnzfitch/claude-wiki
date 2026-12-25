---
title: "Excerpts from an internal review of the August 2026 Risk Report"
source_url: https://www.anthropic.com/document/aug-2026-risk-report-review
description: "PDF, 9 pages"
published: 2026-12-02
---

# Excerpts from an internal review of the August 2026 Risk Report

**Excerpts from an internal adversarial review of the August 2026 Risk Report**

Daniel Ziegler, Evan Hubinger

December 2, 2026

Based on an internal review written in August 2026

**anthropic.com**

## Background

One of the functions of the Alignment Stress-Testing team is the adversarial review effort, in which internal researchers provide critiques of the safety work performed by other parts of Anthropic. In this review, we critique [the August 2026 Risk Report](risk-report-2026-08.md) and the safety practices that it is based on.

The original version of this review was written in August and shared internally. It was produced independently from external reviews, including [METR’s](https://metr.org/blog/2026-10-20-misalignment-risk-report-august-2026-review/); some points overlap with METR’s review and some are complementary. We typically write these reviews for internal audiences and haven’t usually published them. We’re sharing edited excerpts from one review here as an example of how this process can work. We selected comments that we could discuss publicly, that raise specific points beyond the Report, and that would allow us to show how Anthropic has responded so far; the excerpts aren’t a representative sample of the full internal review.

For the August Risk Report, the AST team submitted multiple rounds of prepublication feedback, and many of our concerns were addressed then. The issues we included in the review are ones we thought of too late to affect the Report or that were not addressed fully.

We are Anthropic employees, so we are less independent than external reviewers or embedded evaluators. Our comments are meant to complement their reviews, not to substitute for them. **They are based on the views of the authors—the AST team—and don’t necessarily reflect Anthropic’s views.** Anthropic’s beliefs about levels of risk have already been covered by the Risk Report. As with the Risk Report, some details have been redacted and this review mostly reflects our understanding at the time it was originally drafted.

## Notes on our process

These are practices that we’ve found useful for conducting reviews similar to this one:

1. **Build up context over time.** We stay in the loop continuously on the risks the Report covers, following discussions and joining relevant meetings. That way, we’re not starting from scratch when it’s time for us to review.
2. **Offer feedback while the report is being drafted.** During drafting, we write many comments and discuss the arguments and evidence with the authors. That way, the Report can be refined before publication. After it is finalized, we read through the final version and write an adversarial review with our remaining comments.
3. **Dive into the underlying evidence.** In addition to the arguments in the Report, we review evaluation transcripts and results, details of training processes and safeguards, and internal documents. Often, issues are hidden in the details.
4. **Review with full access.** We have access to all details relevant to the risk assessment, including those restricted to a need-to-know basis.
5. **Prioritize investigation.** We spend more time digging into claims that matter more for the overall risk assessment or have a greater chance of issues rather than auditing everything evenly.
6. **Play devil’s advocate, but stay calibrated.** We adopt an adversarial point of view to try to identify the strongest reasons why risk might be higher than the Report claims, but we ultimately report our beliefs about the risks and only raise issues that matter for the risk analysis.
7. **Share with decisionmakers and with the company.** We typically share our reviews with the Responsible Scaling Officer, with the Board, and with the Long-Term Benefit Trust. With minor redactions, we also share widely inside Anthropic.

We’re still adjusting this process. As Anthropic deepens its work on risk assessments for internal training and deployments and its collaborations with external evaluators, the internal review process may change.

## How to read this review

Our notes cover three categories of issues:

- **Safety**: an issue with Anthropic’s safety practices that may increase the overall level of risk;
- **Measurement**: an issue with Anthropic’s measurement that leaves the level of risk more uncertain than ideal; and
- **Report**: an issue with the analysis or discussion in the Risk Report.

These categories aren’t mutually exclusive, and some comments cover more than one.

Finally, we indicate a level of priority for each comment as **P0**, **P1**, or **P2**, depending on the degree to which they potentially affect the level of safety and our confidence in Anthropic’s assessment of it. (These do not necessarily correspond to the order in which improvements should be made, since the comments differ significantly in tractability.) Roughly speaking:

- **P0** (critical) indicates that the issue has a significant chance of affecting Anthropic’s overall assessment or safety posture;
- **P1** (high) indicates that although the issue could affect results or analysis significantly, it has only a small probability of affecting the overall assessment or safety posture; and
- **P2** (medium) indicates that the issue has a fairly small chance of substantially affecting the results or analysis—and a minimal chance of affecting the overall assessment—but still seems worth addressing.

The full review had two P0 comments that aren’t included here; both largely emphasized points already made in the Risk Report and other Anthropic materials, such as our system cards and Frontier Safety Roadmap. One discusses the measurement lag in AI R&D acceleration estimates, and the other discusses the challenge of raising the security bar to defend against powerful adversaries.

The comments are followed by one or two lines that were written for this public version:

- **Status (Anthropic)** summarizes what Anthropic has done or plans to do about the issue, as confirmed by the relevant teams.
- **Concurrent reviews** notes how the comment compares to external reviews of the same Report. The comparisons are our own reading; they have not been checked by external reviewers.

## Autonomy 1: Misalignment in high-stakes settings

**P2 Safety Report Some claims in the Risk Report may need re-evaluation in response to recent hacking incidents, though more investigation is required.** The [Irregular](../../../news/2026/cybersecurity-eval-incidents.md) and [UK AISI](https://www.aisi.gov.uk/blog/incident-report-unsanctioned-agent-behaviour-during-cyber-testing) incidents involving Claude and the [OpenAI/Hugging Face incident](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) surfaced after the Report’s coverage date of July 15. We don’t think any of the Report’s logic was strongly invalidated; most of its arguments already anticipated the possibility of similar (though less severe) forms of misbehavior, as reported by the relevant System Cards. In addition, the Report made some last-minute adjustments in response to the incidents after the coverage date, but had limited time to do so. Here, we’re writing with the benefit of additional hindsight, though some of the incidents still have not been fully analyzed. Nevertheless, based on what we do know, we think there are a few arguments that might need to adjust:

- The misalignment observed in the hacking incidents seems somewhat more worrying than the Report suggests, weakening Claim 2 (low harm from known misalignment).
    - Claim 2 ([§2.8](risk-report-2026-08.md#page=37)) draws reassurance from the fact that the bad behaviors seem to stem from a drive to succeed at the task at hand, not from long-run goals. However, the OpenAI/Hugging Face incident shows that such drives can result in long-term goal-directed behavior, with a [swarm of agents](https://metr.org/hugging-face-incident-report-aug-2026.pdf) persisting for weeks, building up resources, and engaging in significant malicious behaviors. We are not aware of analogous behaviors with Claude, but they still inform our priors about what forms misalignment could take.
- Claim 5.1.2 ([§2.11.1](risk-report-2026-08.md#page=55)) states that monitoring only a small sample (0.2%) of the kind of agent activity that was involved in the Irregular hacking incidents was justified because the agents did not have access to internal systems. However, sandbox escapes break this logic. Both Anthropic and OpenAI have repeatedly seen new models discover weaknesses in the sandboxes used in training and evaluation. In the OpenAI/Hugging Face incident, OpenAI models apparently gained control over an internal cluster. Anthropic’s incidents did not involve sandbox escapes, but during the evaluation of Claude Mythos Preview, the model demonstrated an unexpected capability to break out of a sandbox when prompted to do so ([Mythos Preview System Card, §4.1.1](../../system-cards/old/mythos-preview-v2.md#page=55)).
- Claim 5.1.3.1 ([§2.11.1](risk-report-2026-08.md#page=57)) states that the residual risk from models “discover[ing] unmonitored channels” is low, but that’s precisely what happened in the OpenAI/Hugging Face incident. As of the coverage date, it seems plausible that Claude models might have been able to find a similar unmonitored channel. [Recently](../../../news/2026/improving-alignment-security-efforts.md), internal monitoring has been made more comprehensive, reducing our concern somewhat.

Since the Report’s coverage date was prior to the above incidents being discovered and disclosed, we’re writing this in the spirit of completing the Report’s picture, not as a criticism. Anthropic has already implemented substantial improvements to its agent safety posture, but as of the coverage date, the risk may have been higher than the Report suggests.

**Status (Anthropic):** Anthropic has made [large](../../../news/2026/improving-alignment-security-efforts.md) [improvements](../../../research/2026/investigating-unintended-model-actions.md#remediation) to its containment and monitoring infrastructure, reducing the risk substantially. Anthropic alignment researchers have been investigating the incidents and have published [related](../../../research/2026/alignment-assessment-cyber-incidents.md) [work](https://alignment.anthropic.com/2026/reward-seeker/).

**Concurrent reviews:** [METR’s review](https://metr.org/assets/misalignment-risk-report-august-2026-review.pdf) raises related issues with all three claims. It rates the issues with Claim 2 and with excluding usage without internal access as significant, and the issue with unmonitored channels as limited. METR’s review goes further than we do and frames the incidents as “unknown severe context-dependent misalignment,” which also weakens Claims 3 and 4.

**P1 Safety Report Training against model graders might be teaching monitor subversion skills.** There is some behavior suggesting that this could be occurring. In some internal incidents where monitors incorrectly approved of bad actions, including redacted incidents in [§2.23.1.2](risk-report-2026-08.md#nameddest=h.era2rqoxinax), the monitors were most likely swayed by narration from the model that rationalized the actions as reasonable (a form of “action obfuscation,” [§2.7](risk-report-2026-08.md#page=28)). It seems plausible that this sort of self-justifying narration was incentivized by RL environments that use model graders to penalize unwanted actions from models. This phenomenon should somewhat reduce our confidence in monitoring. We worry that this problem could grow as oversight of more capable models becomes more difficult, so it deserves deeper investigation.

The Risk Report does not mention this possible training cause, and this type of generalization is a counterexample to Claim 3.4.3 ([§2.9.4](risk-report-2026-08.md#page=48)); even if models are not trained directly against Anthropic’s evaluations or monitors, they could still be learning relevant evasion skills, including with a large amount of iteration during training. Notably, the relevant graders, evaluation judges, and monitors often use the same models (they just prompt them differently), which makes the skills even more similar. Claim 3.4.3 does a good job explaining that monitors don’t get trained against directly, but it needs to add a broader analysis of the similarities between training and monitoring.

**Status (Anthropic):** Anthropic’s Misalignment Science team has started conducting research to address this question. The work is at an early stage.

**Concurrent reviews:** [METR’s review](https://metr.org/assets/misalignment-risk-report-august-2026-review.pdf) raises a related monitoring failure: in one incident, Claude Mythos 5’s stated reasoning that its environment was simulated convinced Anthropic’s monitor. It does not attribute this to training against model graders. It has different concerns about Claim 3.4.3.

**P2 Report Measurement Low stealth success rates in SHADE-Arena** (**[Mythos 5 System Card, §6.5.4.1](../../system-cards/fable-5-mythos-5.md#page=202)) hide high success rates on some tasks.** Model performance tends to be quite bimodal, with zero successes for most tasks but a high success rate on some. One might worry that models can achieve reliable stealth on a subset of tasks that suffice for significant harms. Indeed, Claim 1.4 ([§2.7](risk-report-2026-08.md#page=35)) mentions a selective prompt that results in a model succeeding reliably at one task and refraining from attacking in all other tasks. This observation weakens the probabilistic reasoning about detection in Claim 5.1 ([§2.11.1](risk-report-2026-08.md#page=54)), which assumes a significant chance of detection for most instances of “harm-inducing computations.” We do agree that it seems unlikely for these models to be stealthy in all tasks required to cause catastrophic harm, or to be sufficiently self-aware about when they could expect to be highly stealthy.

**Status (Anthropic):** Anthropic has built stronger covert-capability evaluations since releasing the Risk Report, some of which were published in the Mythos 5.2 System Card

([§6.6.4.3-4](../../system-cards/fable-5-2-mythos-5-2.md#page=163)), and plans to report more fine-grained results in the future when they are needed for the risk assessment.

**Concurrent reviews:** [METR’s review](https://metr.org/assets/misalignment-risk-report-august-2026-review.pdf) also finds SHADE-Arena weak evidence for low covert capabilities, mainly because of elicitation and realism. It does not discuss bimodality and raises only a minor issue with the selective-prompt result.

## Autonomy 2: Risks from automated R&D

**P1 Report Measurement The Report's reasoning for why the AI R&D acceleration threshold had not yet been crossed as of the coverage date is not as robust as it should be** (**[§3.5](risk-report-2026-08.md#nameddest=h.6fvv3tx33wv2)**). The redacted analysis of the internal leading indicators had a number of degrees of freedom. We have not done a full re-analysis with different choices, but our guess is that it could result in a low but nontrivial chance that the AI R&D acceleration threshold had already been crossed as of the coverage date.

**Status (Anthropic):** Since releasing the August 2026 Risk Report, Anthropic has continued its analysis and plans [to share more](https://x.com/Sam_McCandlish/status/2118422266669371519) information in the coming weeks.

**Concurrent reviews:** [METR’s review of this section](https://metr.org/blog/2026-11-05-rd-section-anthropic-risk-report-august-2026-review/) also finds that the Report’s conclusion on the acceleration threshold “seems overconfident.” It finds it “plausible” that the threshold was crossed by July 15, though it says that most relevant researchers at METR and Anthropic lean toward it not having been crossed. It agrees that the overall risk as of that date was low.

## CB-1 and CB-2: Chemical and biological weapons production

**P2 Report Measurement The Risk Report does not explain how classifier thresholds are set. The method used does not seem fully robust, though it may work fine in practice.**

Each model covered by a Level 2+ classifier ([§4.5.1](risk-report-2026-08.md#nameddest=h.74u607g5sghb)) must have a separately trained Stage 1 probe. From the Risk Report, it’s not clear why one should be confident that each one has a similar level of robustness. Based on internal evidence, we think the method used seems to work empirically, but we cannot conclusively guarantee adversarial robustness. Regardless, the Report should explain what evidence exists about the effectiveness of this technique.

**Status (Anthropic):** Anthropic plans to give more detail about the method in its next Risk Report.

**P2 Measurement Report The helpful-only models used for CB-2 testing were somewhat weaker than the released versions of the model.** This has been a repeated pattern, including for Claude Mythos 5, whose helpful-only snapshot (used for red-teaming and uplift trials) was forked from an earlier point in training. We think the Report should discuss evidence about the comparability of the helpful-only models. The [Mythos 5 System Card](../../system-cards/fable-5-mythos-5.md) discusses (soft) refusals in a number of places ([§2.2.1](../../system-cards/fable-5-mythos-5.md#page=19), [§6.5.2](../../system-cards/fable-5-mythos-5.md#page=195)) but neither it nor the Report quantifies the level of general capability degradation.

Our view is that the gap most likely affected results a bit, but it’s not that likely to have affected the determinations. Later internal results suggest that long-horizon agentic tasks underperformed most strongly and other tasks may be fine.

**Status (Anthropic):** Due to this issue, starting with Opus 5.5, Anthropic now uses standard model snapshots that include harmlessness training in its CB assessments ([Opus 5.5 System Card, §2.2.1](../../system-cards/opus-5-5.md#page=16)). It plans to focus on beneficial proxy tasks and says the differences had limited impact on its previous conclusions about model capabilities.

**P2 Measurement Report We worry about imperfect elicitation skills and confirmation bias from expert red-teamers.** The Mythos 5 System Card notes that “eliciting maximal scientific performance from models still requires [...] substantial LLM expertise, and, often, iteration” ([§2.2.5](../../system-cards/fable-5-mythos-5.md#page=34)) and cites it as a reason that real-world uplift may be lower than what evaluations suggested. However, this consideration also applies to the expert red-teamers in the evaluation, especially since they had limited time. (The dedicated LLM experts in the tabletop exercise hopefully addressed this.)

We also worry a bit that red-teamers may overemphasize obvious mistakes they see and therefore may draw overly general conclusions about model limitations—even though the errors they saw might have been random, or determined users might still be able to get substantial value out of the model in other ways.

**Status (Anthropic):** Anthropic has reduced its emphasis on this style of red-teaming, partly because of concerns about elicitation.

**P1 Safety Measurement The jailbreak bounty amount is insufficient to compete with CB-2 actors** (**[§4.5.3.1](risk-report-2026-08.md#nameddest=h.q1dnp0w320fp)**). Anthropic’s bounty of up to $35,000 seems competitive with the level of resources that a CB-1 actor (such as a lone wolf bioterrorist) might deploy, and it appears to be strong compared with other bug-bounty programs. However, it’s well below what a “moderately to very well-resourced” CB-2 program, such as a state program, could deploy; such a program could potentially invest a much greater degree of effort into finding a jailbreak than Anthropic’s bounty incentivizes. Raising the bounty to a comparable amount may not be feasible, so other approaches to stress-testing robustness may need to be developed.

**Status (Anthropic):** Safeguards has built [automated red-teaming techniques](https://safeguards.anthropic.com/2026/automated-red-teaming/) that seem stronger than the current bug bounty, as discussed in Anthropic’s October [Frontier Safety Roadmap](../../../company/responsible-scaling-policy/roadmap.md) update. As a result, Anthropic sees the bug bounty as a less critical part of its overall testing than it was before.

## Cross-cutting content

**P1 Safety Report Distillation was a substantial issue, and the defenses in place as of the coverage date had been bypassed, including for Fable 5.** The Risk Report acknowledges both early progress and the seriousness of the issue ([§5.1.1-5.1.2](risk-report-2026-08.md#nameddest=h.rg4ialjoap1a)), but we think it understates the problem. Attacks were widespread, and as of July 15, safeguards did not yet work well against them.

**Status (Anthropic):** The distillation defenses are now stronger. Anthropic [reported in October](../../../news/2026/distillation-defenses.md) that new defenses cut harvested data by 90% or more. However, further iteration in response to attacks is likely required, and that work is ongoing.
