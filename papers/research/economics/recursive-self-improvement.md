---
title: "Recursive Self-Improvement and the Pace of AI Progress"
source_url: https://www.anthropic.com/research/working-papers/2026-04/recursive-self-improvement-and-the-pace-of-ai-progress.pdf
description: "PDF, 45 pages"
published: 2026-12-10
---

# Recursive Self-Improvement and the Pace of AI Progress

Charles I. Jones, Johannes Hermle, Benjamin F. Jones, Anton Korinek, Christopher Tonetti, Peter McCrory∗

The Anthropic Institute Working Paper 2026-04 December 10, 2026

This paper uses an economic model of recursive self-improvement (RSI) to interpret the recent acceleration in Anthropic’s version of the Epoch Capabilities Index (AECI), an overall measure of AI performance. In the model, capabilities accelerate when growing research inputs and the feedback from AI automating research outweigh the fact that ideas get harder to find. Absent efforts to pace AI’s progress, we find that the AECI, around 186 today, exceeds 300 by the end of 2028 in 69 percent of the cases we examine. For comparison, this is at least as far above today’s frontier as today’s frontier is above GPT-2, a 2019 model that could barely string together a few coherent sentences.

## 1. Introduction

Demis Hassabis has argued recently that humanity is in the “foothills of the singularity,” likely only a few years away from AI systems that match the full range of human cognitive abilities (Hassabis, 2026). Dario Amodei has warned that “the rate of improvement [in AI capabilities] may become staggeringly fast,” at least in the absence of substantial interventions to “pace the frontier” (Amodei, 2026a). This language captures the idea that the world is getting closer to recursive self-improvement (RSI), in which AI models autonomously build their own successors. In line with these statements, the evidence indicates that Claude is increasingly speeding up AI research (Favaro and Wright, 2026; METR, 2026; Anthropic, 2026d). The latest estimates suggest that AI may now be doubling Anthropic’s overall rate of capabilities progress (Anthropic, 2026a).

∗C. Jones, Hermle, B. Jones, Korinek, and McCrory are at Anthropic. Tonetti is at Stanford GSB. C. Jones, B. Jones, and Korinek are on leave from their academic affiliations. We are grateful to Joel Becker, Brian Calvert, Francesco Mosconi, Jun Shern Chan, and the economics team at Anthropic for helpful discussions and comments. We used Claude extensively as a research and writing assistant. The views expressed in this paper are those of the authors and do not necessarily represent the views of Anthropic or The Anthropic Institute. Any remaining errors are ours.

Figure 1: The AECI Frontier

Note: AECI scores as of 4 December 2026, the data behind Kaplan (2026). The scores in Anthropic (2026a) were updated after that date and differ slightly. Each model is dated by its internal release, and Models 2 to 7 are the report’s names for internal models. Hollow points were below the frontier and are not in the trend.

A key metric of progress is the Anthropic Epoch Capabilities Index (AECI), shown in Figure 1. It is Anthropic’s version of an index originally developed by Epoch AI, a non-profit AI research institute (Ho et al., 2025). Before October 2025, the index rose by about 15 points per year. Since then, the slope has more than doubled, to 32 points per year. The latest internal model lies above even this trend.

Other evidence also points to a speedup. A model’s pretraining loss measures its errors in predicting text that it was not trained on. This loss is falling faster in 2026 than before at both Anthropic and OpenAI (Kaplan, 2026; Pachocki, 2026). A version of the AECI based on teams of AI agents shows an even larger slope change (Anthropic, 2026a).

To put these numbers in perspective, consider the capabilities themselves. Models in 2024 famously struggled to tell the time on a clock or count the number of R’s in “strawberry.” Two years later, Claude writes more than 90 percent of the code added to Anthropic’s codebase (Anthropic, 2026b, p. 142), and frontier models are solving Millennium Prize-level math problems, including the proof of the Riemann Hypothesis (Alpöge, 2026; Tao, 2026), and making fundamental advances in biology (Anthropic, 2026c). Over these two years, the AECI rose from 133 to 186. This is what 53 points of progress looks like. Now imagine making that much progress again, or two or four more times.

Under what circumstances should we expect the acceleration in AI progress to continue, and where might it take the world if it does? To answer these questions, we use a state-of-the-art model of AI and R&D. All our numbers are uncertain, and our model could be wrong in various ways (which we discuss in the concluding section). But after studying a wide range of scenarios, we find suggestive evidence that humanity could indeed be in the foothills of a dramatic acceleration in AI capabilities if progress is not paced.

The model features four channels that influence the evolution of AI capabilities, governed by four parameters:

**Research inputs** (𝜆): The key inputs that push AI capabilities forward are researchers and the quantity of computing resources (or “compute”). At any given time, however, these inputs might run into diminishing returns, captured by 𝜆 ≤ 1: doubling them can result in less than a doubling of AI progress.

**Ideas get harder to find** (𝛽): Progress tends to get harder over time as the low-hanging fruit is picked first (Bloom et al., 2020). Our model allows this to be true for AI as well.

**Automation** (𝑠_𝐾 ): Frontier AI models improve over time and take over a rising share of the AI research tasks previously performed by human researchers. This is the key positive feedback loop of AI development: as AI models become more capable, they do more of the work of building better AI.

**Weak links** (𝜃): Research tasks are heterogeneous. Some, like coding and mathematics, have turned out to be relatively easy to improve. But it may be harder to make gains on others, such as those involving “research taste” (i.e., good judgment about which new ideas are promising). The overall rate of AI progress is ultimately limited by the “weakest link,” the research task that is hardest to improve.

According to our model, the recent acceleration could be a takeoff, in which AI progress strongly feeds back on itself and results in an intelligence explosion, or a transition to a steady rate of progress. Which case arises, and how much progress speeds up in the coming years, depends on these four parameters. In particular, do the feedback effects from better AI outweigh the rising difficulty of AI progress? Automation (𝑠_𝐾) is the source of feedback in the model. Diminishing returns (𝜆) and weak links (𝜃) each scale it down, so the strength of the feedback is the product 𝜆𝑠_𝐾 𝜃. Ideas getting harder to find (𝛽) does not change this feedback. It is a separate force that slows progress, which the feedback has to overcome. The key combination of parameters is therefore the ratio of the two:

Feedback from ideas: 𝜆𝑠_𝐾 𝜃

.

𝛽

(1)

This ratio is the net strength of feedback in the model. If the ratio is more than one, then feedback effects are so strong that there is an intelligence explosion. If the ratio is less than one, then growth does not explode, but the strength of this feedback effect still governs the rate of progress in the coming years.

To gauge the strength of feedback, we use a combination of measurement and scenario analysis. For channels that we cannot yet quantify precisely, we explore a range of plausible parameter values. Figure 2 summarizes the results, assuming no efforts to pace the frontier. It shows a range of possible future paths that we find to be consistent with recent evidence.¹ To start, consider the two dotted lines that extrapolate based on the average pace in 2025 and 2026. At the faster pace of 2026, the AECI is on track to hit 254 by the end of 2028 and 300 by June of 2030. Simply continuing existing trends implies a large rise in AI capabilities.

Figure 2 has three panels, each representing a qualitatively different version of our model of AI progress. All three allow the acceleration to continue, at least for a while. The first, constant compute elasticity, shows 108 scenarios that assume compute accounts for a stable share of AI research spending. The second, rising compute elasticity, shows a further 108 scenarios in which research compute becomes more important over time. The third, uneven progress, considers what happens if AI research is held back by the tasks that are hardest to improve.

¹This note is included for completeness, even though it only makes sense after the details of the paper have been presented. In the first two panels, 𝜆 is uniform on [0.1, 1]. The 108 rising cases combine 12 values of 𝜆, starting compute elasticities of 0.5, 0.75, and 0.9, and three values of the scale factor that maps the AECI into capabilities. The 108 constant cases use 36 values of 𝜆 and the same three compute elasticities.

Figure 2: Paths of the AECI to 300

44%

94%

## 1 of 3

Note: The panels correspond to different assumptions that will be explained in the rest of the paper. All assume no efforts to pace AI progress. In the first two panels, the thick line is the median, the dark band covers the middle half of the cases on each date, and the light band covers all of them. The bands and the percentages reflect our grid of parameter values and are not probabilities. The dotted lines extend the two trends in Figure 1, at 15.3 points per year from October 2025 and at 32.3 from the date of the newest model. The third panel shows the three examples from Figure 11.

In all the scenarios of Figure 2, AI capabilities improve more rapidly over the next two years than in 2026. But the scenarios vary in how soon and how abruptly humanity develops far more capable AI systems. By the end of 2028, 69 percent of the cases in the first two panels exceed an AECI of 300, more than 110 points above the current state of the art. This rate of progress is double the 53 points of progress we have seen in the past two years.²

Progress is even faster in the blue paths, which assume—plausibly, in our view—that compute becomes more important to AI research over time (a “rising compute elasticity 𝑠_(𝐾𝑡) ”). Among these scenarios, 94 percent of cases exceed 300 AECI points by the end of 2028.

The green “uneven progress” lines in Figure 2 show what happens when AI improves more slowly on some research tasks than on others (Section 5). Those tasks are weak links, so they eventually hold back progress. On these paths the AECI surges and then slows. At the end of 2028, the AECI is between 260 and 335. On the slowest of the three paths, the AECI does not reach 300 until 2030.

²The AECI is itself measured with error. In the 4 December data, the confidence interval for its change in slope runs from a factor of 1.7 to 2.6. The 69 percent falls to 39 percent at the lower end and rises to 96 percent at the upper end (see Section 7).

What would an AECI of 300 mean? Here are two ways to think about it. First, it is at least as far above today’s frontier as today’s frontier is above GPT-2, a 2019 model that could barely string together a few coherent sentences.³ Second, consider the length of software tasks that AI models can complete with 50 percent success. Historically, each additional 5 points has roughly doubled that time horizon (Ho et al., 2025; METR, 2025). At 300, it would rise from about a week of human work today to more than 100,000 years. This number is obviously so far outside the range of current benchmarks as to be almost meaningless. But that is in some sense the point: 300 AECI points corresponds to a level of intelligence that is plausibly beyond even the best human experts and is hard to comprehend.

The bands and percentages in Figure 2 reflect our grid of parameter values and are not probabilities. But they suggest to us that Dario Amodei’s “country of geniuses in a datacenter” (Amodei, 2024) could be coming soon, perhaps much sooner than many authors of this paper initially expected.

An insight that emerges from our model is that AI can accelerate progress even before full RSI is achieved. When frontier LLMs assist human researchers in performing tasks, this frees up human time to focus on the bottlenecks and weak links, such as the ideation stage of AI research. Progress can accelerate well before all research tasks are performed autonomously.

Acceleration is a choice. It is an outcome of actions taken by frontier labs subject to rules and regulations, and labs and society could choose differently. What happens if frontier labs pace the frontier by freezing the level of their research inputs? Section 6 shows that in our model a freeze of inputs postpones an AECI of 300 by a median of about one year, but by only about 3 months in the explosive cases. Stopping an intelligence explosion in the model by limiting research inputs requires those inputs (research compute and human researchers) to shrink exponentially to offset the feedback from automation. One-time proportional cuts may not be enough. Another approach is to wait before using new models for AI research (Amodei, 2026b). In our model, waits of 1, 2, and 3 months postpone an AECI of 300 by a median of about 3, 6, and 9 months. In the explosive cases, a 1-month wait produces the same median delay as a permanent input freeze.

³An AECI of 300 is 114 points above today’s frontier. GPT-2 predates the index, so its distance from today has to be estimated. Consider the length of tasks that AI can complete. It has risen from 2 seconds for GPT-2 (METR, 2025) to about a week of human work today for GPT-6 Astra, which is 16 doublings, or 80 points at 5 points per doubling.

**Related recent literature.** METR (2026) highlighted the speedup in Figure 1. That has led to various speculations about what might happen in the future. A paper closely related to ours is Garicano and Imas (2026). They derive our equation (3), among other results, and conclude that there is not yet convincing evidence of an intelligence explosion. Our paper differs in two main ways. First, we find that AI progress can be rapid in the next few years regardless of whether the dynamics are explosive. Second, we let the compute elasticity rise as LLMs perform a growing share of AI research tasks. A rising elasticity strengthens the feedback from automation and speeds up progress.

Cunningham et al. (2026) develop a sequence of models of RSI and derive conditions for a “self-sustaining acceleration,” one that continues without growth in exogenous inputs such as researchers and compute. This corresponds to a feedback ratio greater than one in equation (1). They build up the feedback loop one elasticity at a time in a back-of-the-envelope calibration and find that it is not yet strong enough but appears to be strengthening. The AI Futures Project simulates a detailed model of AI R&D automation with parameters set to its authors’ own estimates (Lifland et al., 2026a). After updating on METR (2026), its authors forecast that a Superhuman AI Researcher will likely arrive in 2027, assuming no substantial deliberate slowdown (Lifland et al., 2026b). Relative to these papers, we estimate the overall strength of feedback directly from the acceleration in the AECI rather than building it up from separate estimates of its components.

## 2. An Economic Model of RSI

Our framework is a simplified version of the models in Davidson, Halperin, Houlden, and Korinek (2026) and Jones and Tonetti (2026). It has two key equations: an idea production function and an automation equation in which new ideas make AI more capable, allowing it to perform a rising share of research tasks.

**The idea production function.** The first equation is reminiscent of Romer (1990) and Jones (1995):

�𝑄_𝑡

= ¯𝑞𝑅^𝜆_𝑡 𝑄 ⁻^𝛽.

𝑡

𝑄_𝑡

(2) Here 𝑄_𝑡 is the capability of AI, and 𝑅_𝑡 is a composite research input. The growth rate of AI capabilities depends on the research input and on the existing stock of capabilities. The exponent 𝜆 ∈(0, 1] governs the returns to research at a point in time. A value below one represents diminishing returns. That is, doubling the research input less than doubles the flow of new ideas. The exponent 𝛽 captures the extent to which AI improvements get harder to find, as in Bloom, Jones, Van Reenen, and Webb (2020).

Let 𝑔_(𝑥𝑡) denote the growth rate �𝑥_𝑡 /𝑥_𝑡 of any variable 𝑥_𝑡. Taking logs and differentiating the first equation gives

```
𝑑 ln 𝑔_(𝑄𝑡)
         = 𝜆𝑔_(𝑅𝑡) − 𝛽𝑔_(𝑄𝑡) .                           (3)
   𝑑𝑡
```

Two forces govern the growth rate of capabilities. Research input growth 𝑔_(𝑅𝑡) pushes it up, dampened by the “stepping on toes” parameter 𝜆. The “ideas get harder to find” force with strength 𝛽 pulls it down. Growth speeds up only if the first force exceeds the second.

**Automation of research.** The second equation captures how AI automates research:

𝑅_𝑡 = 𝐹 (𝑄_𝑡𝐾_𝑡, 𝐿_𝑡). (4)

The research input 𝑅_𝑡 is itself a constant-returns function of research compute 𝐾_𝑡 and human AI researchers 𝐿_𝑡. AI capabilities augment research compute, so𝑄_𝑡𝐾_𝑡 is the “effective compute” used to build more capabilities.⁴ Appendix A shows how 𝐹 (·) emerges from a standard task-based approach that nests many recent papers.⁵

Taking logs and derivatives of equation (4) gives a standard growth accounting equation:

𝑔_(𝑅𝑡) = 𝑠_(𝐾𝑡) (𝑔_(𝑄𝑡) + 𝑔_(𝐾𝑡)) + (1 − 𝑠_(𝐾𝑡)) 𝑔_(𝐿𝑡), (5)

where 𝑠_(𝐾𝑡) ≡ 𝜕 ln𝑅_𝑡/𝜕 ln 𝐾_𝑡 is the elasticity of the research input with respect to compute, or the “compute elasticity” for short.

⁴The unit exponent on 𝑄_𝑡 is a normalization that determines the units of 𝑄_𝑡. Doubling 𝑄_𝑡 raises the research input as much as doubling 𝐾_𝑡. Also, to keep the model simple, we do not distinguish training versus experimental compute.

⁵See, for example, Aghion et al. (2019), Jones and Liu (2024), Davidson et al. (2026), and Jones and Tonetti (2026).

**The acceleration equation and its intuition.** The key result from the model comes from substituting equation (5) into equation (3) and collecting terms:

```
𝑑 ln 𝑔_(𝑄𝑡)                                  ) 𝑔_(𝑄𝑡)
         = 𝜆𝑔_(𝜅𝑡) + ( 𝜆𝑠_(𝐾𝑡) − 𝛽                                      (6)
   𝑑𝑡
```

more inputs

 better AI _(harder ideas)

where 𝑔_(𝜅𝑡) ≡ 𝑠_(𝐾𝑡) 𝑔_(𝐾𝑡) + (1 − 𝑠_(𝐾𝑡))𝑔_(𝐿𝑡) is the growth rate of actual research inputs (compute and human researchers).

Whether growth accelerates depends on three terms. The first is the standard force of semi-endogenous growth. More compute and more researchers raise the research input. For a given level of capabilities, each percent increase in the research input raises the flow of ideas by 𝜆 percent. The term −𝛽𝑔_(𝑄𝑡) is the ideas-get-harder-to-find force. With 𝑠_(𝐾𝑡) = 0 only these two terms remain, so 𝑔_𝑄 settles at the semi-endogenous rate 𝜆𝑔_𝜅/𝛽.

The new term, 𝜆𝑠_(𝐾𝑡) 𝑔_(𝑄𝑡), comes from automating research. Recall that 𝑠_(𝐾𝑡) is the compute elasticity. Each unit of compute becomes more effective as capabilities improve. Each percent increase in 𝑄_𝑡 makes every unit of compute one percent more effective, which raises the research input by 𝑠_(𝐾𝑡) percent and the flow of ideas by 𝜆𝑠_(𝐾𝑡) percent.

The key question is whether the automation force outweighs ideas getting harder to find. When 𝜆𝑠_(𝐾𝑡) stays below 𝛽, the ideas-get-harder-to-find force dominates and the growth rate stabilizes. When it stays above 𝛽, the automation force dominates and growth explodes.⁶

### 2.1 Constant 𝑠_𝐾 and input growth

Suppose 𝑠_(𝐾𝑡) and input growth 𝑔_(𝜅𝑡) > 0 are constant. Then 𝑔_(𝑄𝑡) obeys a simple law of motion:

```
𝑑 ln 𝑔_(𝑄𝑡)
        = 𝑎 + 𝑏𝑔_(𝑄𝑡) , 𝑎 ≡ 𝜆𝑔_𝜅 , 𝑏 ≡ 𝜆𝑠_𝐾 − 𝛽                (7)
  𝑑𝑡
```

where 𝑎 > 0 and 𝑏 can be positive, negative, or zero. Call 𝑏𝑔_(𝑄𝑡) the feedback term. It is the automation force net of the ideas-get-harder-to-find force.

The dynamics fall into two main cases, depending on the sign of 𝑏, as shown in Figure 3.⁷ 𝑔_(𝑄𝑡)

⁶This result is close in spirit to Davidson, Halperin, Houlden, and Korinek (2026). With software research alone, their explosion condition is 𝑟_𝑆 𝑓_𝑆 > 1, where 𝑟_𝑆 ≡ 𝜆/𝛽 and 𝑓_𝑆 is the fraction of software research tasks that are automated, which equals 𝑠_𝐾 when tasks have a unit elasticity of substitution. Their richer framework also features hardware research, general research, and the automation of goods and compute production.

⁷In the knife-edge case 𝑏 = 0, the growth rate itself grows exponentially at rate 𝜆𝑔_𝜅.

Figure 3: The Growth Rate of Capabilities in the Two Cases Time

Note: The dynamics of capabilities growth when 𝑏 > 0 and 𝑏 < 0.

1. Explosive growth (𝑏 > 0): A higher 𝑔_(𝑄𝑡) causes the growth rate to increase further, and growth explodes. 𝑄_𝑡 reaches infinity in finite time.⁸
2. Semi-endogenous growth (𝑏 < 0): The differential equation is stable and growth settles down to a constant, semi-endogenous rate:

```
        𝜆𝑔_𝜅
𝑔 ∗_𝑄 =        .                                    (8)
      𝛽 − 𝜆𝑠_𝐾
```

The numerator is the contribution of input growth, and the denominator is the ideas-get-harder-to-find force net of the automation force.

The singularity is a mathematical feature of the model, not a literal prediction. The model places no upper bound on capabilities, but in practice there may be one, from physical limits on computation or from a finite stock of things to discover. We interpret the singularity as a world in which AIs are vastly more capable than even genius-level humans.

Growth can speed up even in the semi-endogenous case. If 𝑔_𝑄₀ starts below 𝑔 ∗_𝑄, the growth

```
          (              )
     1            𝜆𝑔_𝜅
𝑡_∞ = ln 1 +              ,
    𝜆𝑔_𝜅      (𝜆𝑠_𝐾 − 𝛽) 𝑔_𝑄₀
```

which is 1/[(𝜆𝑠_𝐾 − 𝛽)𝑔_𝑄₀] at 𝑔_𝜅 = 0.

⁸The date of the singularity is

rate rises along the transition path, but it converges rather than explodes (Figure 3). Thus, seeing growth speed up does not mean that it will explode. To tell the two cases apart, we need to know the sign of 𝑏, so we turn to the data.

## 3. Measurement and Empirics

### 3.1 From the AECI to the Estimating Equation

**From the AECI to** ln𝑄. The AECI is already in “log” units, so a constant slope corresponds to constant exponential growth in capabilities. For example, 5 points on the Epoch Capabilities Index (Ho et al., 2025) is associated historically with a doubling of the METR time horizon, the length of human tasks a model can do with 50 percent success. This makes it natural to assume that the AECI is linear in ln𝑄_𝑡:

AECI_𝑡 = constant + 𝑐 ln𝑄_𝑡 ⇒ 𝑔_(𝑄𝑡) = 1𝑐 ΔAECI_𝑡, where ΔAECI_𝑡 ≡ 𝑑 AECI^𝑡. (9) 𝑑𝑡

The model’s capability 𝑄_𝑡 is not observed, but the AECI is. With equation (9), the AECI data in Figure 1 allow us to measure capability growth 𝑔_(𝑄𝑡) up to the scale factor 𝑐. This factor is the number of AECI points per log point of 𝑄_𝑡. That is, an AECI gain of 𝑐 points raises the research input as much as one log point of research compute.

**The estimating equation.** We can therefore estimate the acceleration equation on AECI data (still holding 𝑠_𝐾 and input growth constant). Substituting 𝑔_(𝑄𝑡) = ΔAECI_𝑡/𝑐 gives nearly the same equation as equation (7), but in AECI units:

```
𝑑 ln ΔAECI_𝑡
            = 𝑎 + ˜𝑏 ΔAECI_𝑡 , ˜𝑏 ≡ 𝑏/𝑐.                   (10)
    𝑑𝑡
```

The left-hand side of both equations, the acceleration, is the same because 𝑐 drops out of the log derivative. Note that ˜𝑏 has the same sign as 𝑏 because 𝑐 > 0, so the AECI data identify the sign of the feedback term without a value for 𝑐.

This differential equation has a closed-form solution for the AECI, so we can estimate its coefficients by least squares. The fit is shown in Figure 4. In levels, the root-mean-square error (RMSE) is 1.66 AECI points, the same as for an exponential slope ( ˜𝑏 = 0), against 1.36 for a single change in slope on 3 October 2025. The single change in slope fits best because the

Figure 4: The AECI Frontier and Three Fitted Curves

Note: The AECI as of 4 December 2026. Each model is dated by its internal release. The curves are fit by least squares to the AECI levels. The blue curve is equation (10) with 𝑎 and ˜𝑏 free. It is nearly the same curve as the exponential slope ( ˜𝑏 = 0). The estimated date of the slope change is 3 October 2025.

AECI is close to a straight line on each side of that date. We interpret the higher slope as part of an ongoing acceleration, but it could instead be a one-time step up in the pace of progress, in which case the AECI would be only about 254 at the end of 2028 and would reach 300 in June 2030. Because many pairs of 𝑎 and ˜𝑏 fit the data about equally well, least squares cannot determine them separately. The best fit has ˆ𝑎 = 0.57 and a slightly negative ˜𝑏, but values of 𝑎 from 0 to about 2 cannot be rejected. So we use the structure of the model to restrict 𝑎.

### 3.2 Using the structure of the model to restrict 𝑎

In the model, 𝑎 is not a free coefficient. It equals 𝜆𝑔_𝜅, the contribution of input growth to the acceleration, so it depends on the returns to research inputs and on the growth of compute and researchers. Input growth is measured outside the AECI. For a given 𝜆, we can therefore compute 𝑎 directly. We then estimate only ˜𝑏 from the AECI.

A key moment in the data is the average acceleration. Over the full sample, it is about 0.48 per year, so the slope of the AECI rises by about 62 percent per year (𝑒⁰.⁴⁸ ≈ 1.62). The acceleration is similar before and after October 2025, 0.53 and 0.44 per year, and the samples are too small to tell these apart, so we use a single number.

Averaging equation (10) over the sample gives an equation that is useful for intuition:

0.48 = 𝜆𝑔_𝜅 + ˜𝑏 ΔAECI, (11)

where ΔAECI is the average slope. The acceleration of 0.48 is the sum of input growth (dampened by 𝜆) and feedback. If input growth 𝑔_𝜅 is large, then either 𝜆 must be small or ˜𝑏 must be negative. This trade-off is central to the empirical results.

Recall that 𝑔_𝜅 is a weighted average of the growth rates of compute and researchers. METR (2026) reports that the recent acceleration at Anthropic was not due to faster growth in training compute. We accept this finding and assume that compute grows about 5× per year and researchers about 2×.⁹ In logs, the two growth rates are ln(5) = 1.6 and ln(2) = 0.7, so 𝑔_𝜅 lies between 0.7 and 1.6, closer to 1.6 if the compute elasticity is large.

Return to equation (11). Input growth and feedback have to add up to 0.48, and inputs are growing fast. When 𝜆 is small, input growth explains only part of the acceleration and positive feedback must explain the rest. When 𝜆 is large, input growth more than explains the acceleration, so feedback must be negative. For example, at 𝑔_𝜅 = 1.4, if 𝜆 is below about 0.35 then we are in the explosive case with ˜𝑏 > 0. If 𝜆 is above this value then we are in the semi-endogenous growth case with ˜𝑏 < 0.

### 3.3 Results with a Constant Compute Elasticity 𝑠_𝐾

We impose 𝑎 = 𝜆𝑔_𝜅 and estimate ˜𝑏 by fitting the whole AECI path by least squares. Equation (11) gives nearly the same answer.

The estimates also need a value for the compute elasticity 𝑠_𝐾. If a frontier lab takes input prices as given and minimizes the cost of its research input, it equalizes the marginal product per dollar of compute and researchers, so the compute elasticity equals compute’s share of research spending. Ho and Whitfill (2025) put that share at 0.59 to 0.75 using OpenAI’s 2024 budget. Our baseline is 𝑠_𝐾 = 0.75, the top of that range, for two reasons. First, the compute share has likely risen since 2024 as AI took over more research tasks. Second, a higher 𝑠_𝐾 raises input growth 𝑔_𝜅, which leaves less of the acceleration for feedback, so the baseline errs toward weaker feedback. We consider other values in Figure 6 and Appendix D.

⁹Epoch AI estimates that the training compute of frontier language models has grown 5× per year since 2020 (Sevilla and Roldán, 2024; Epoch AI, 2026) and that OpenAI’s total computing power grew about 4× per year in 2024 and 2025 (You, 2026). The public headcounts we have found do not separate out researchers. Across OpenAI, Google DeepMind, and Anthropic, employees rose from about 3,600 at the end of 2023 to about 12,000 at the end of 2025 (You et al., 2026), or 1.8× per year. At Anthropic, they rose from 940 at the end of 2024 to 5,300 on 30 September 2026 (Anthropic, 2026b, p. 67), or 2.7× per year. Wilmers et al. (2026) report that Anthropic tripled in size in the last year while technical departments fell from 61 to 56 percent of employment, so technical employment grew about 2.8×. With the 1,960 employees on 30 September 2025 that Garicano and Imas (2026) infer from the registration statement, it grew about 2.5×.

Figure 5: Projecting the AECI Forward (constant 𝑠_𝐾 = 0.75)

Note: The 𝜆 lines use 𝑠_𝐾 = 0.75, with compute growing 5× per year and researchers 2×. The best fit leaves 𝑎 and ˜𝑏 free. Paths are cut at an AECI of 400. Those that leave the chart are labeled at the top, with the date on which the AECI reaches infinity, if it does.

**Takeoff or transition?** Figure 5 shows the fitted model run forward by five years, holding the compute elasticity and input growth constant. The paths for all four values of 𝜆 fit the 2024–26 data about equally well and then diverge quickly. When 𝜆 is small, input growth explains only part of the acceleration, so ˜𝑏 must be positive. In these cases (𝜆 = 0.1 and 𝜆 = 0.25), the AECI reaches infinity in May 2028 and July 2029.

With a large 𝜆, input growth is more than enough to account for the acceleration and the feedback term is negative. With 𝜆 = 0.5 or 1, the slope of the AECI rises for a while but then stabilizes. For 𝜆 above about 0.35, ˜𝑏 < 0 and growth settles at the rate in equation (8). For 𝜆 = 0.5, the slope is about 5.2 years of 2025 progress per year, while for 𝜆 = 1 it settles only a bit above the recent pace.

Figure 6: The Date on Which the AECI Reaches 300 with a Constant Elasticity Returns to research inputs, 𝜆

Date on which the AECI reaches 300

Note: The band covers every 𝑠_𝐾 from 0.5 to 1, and the thick line is 𝑠_𝐾 = 0.75.

**When does the AECI reach 300?** In some ways, the distinction between a takeoff and a transition is misleading. Perhaps the more important question is “When does AI capability reach a broadly superhuman level?” Figure 6 provides one way of answering this question. It shows the date at which the AECI reaches 300 for various combinations of parameter values. The dates run from November 2027 to February 2030. Even the slowest case is a few months ahead of the 2026 trend line, which reaches 300 in June 2030. A higher 𝜆 or 𝑠_𝐾 gives a later date, because input growth then explains more of the acceleration and leaves less for feedback.

## 4. A Rising Compute Elasticity

Recall that the compute elasticity equals compute’s share of research spending when labs minimize costs. As AI takes over more research tasks from humans, the compute elasticity might naturally rise. It could even reach one if AI fully automates AI research. While Section 3 holds the elasticity constant, we now let it rise.

A simple way to model this increase is to assume that 𝐹 (𝑄_𝑡𝐾_𝑡, 𝐿_𝑡) is a CES production function with an elasticity of substitution 𝜎 > 1. The compute elasticity then depends on effective compute per researcher, 𝑠_(𝐾𝑡) /(1 − 𝑠_(𝐾𝑡)) = (𝑄_𝑡𝐾_𝑡 /𝐿_𝑡 )¹⁻¹/^𝜎, and rises to one when 𝑄_𝑡𝐾_𝑡 grows faster than 𝐿_𝑡.

This case arises naturally in task-based microfoundations in which tasks are “weak links” that combine with an elasticity of substitution less than one. Complementary tasks might seem to imply 𝜎 < 1, in which case the compute elasticity would fall as effective compute grows. But as effective compute grows, AI also takes over tasks from humans. This reallocation makes compute and researchers better substitutes in the aggregate than tasks are with each other. For a particular profile of comparative advantage across tasks, 𝐹 (𝑄𝐾, 𝐿) is exactly CES with 𝜎 > 1, so the compute elasticity rises to one even though tasks are complements (Appendix B).

The acceleration equation (6) continues to hold, now with 𝑠_(𝐾𝑡) moving. In the long run 𝜆𝑠_(𝐾𝑡) − 𝛽 becomes 𝜆 − 𝛽, so growth explodes when

𝜆 > 𝛽 ⇐⇒ 𝑐 ˜𝑏₀ + 𝜆 (1 − 𝑠_𝐾₀) > 0 (12)

where ˜𝑏0 and 𝑠𝐾0 are the values in April 2026. The acceleration in the AECI implies that ˜𝑏0 is small in magnitude, so the second term usually dominates. We re-estimate 𝛽 on the simulated path (Appendix B).

Unlike the constant-elasticity case, the rising-elasticity case requires a value for 𝑐, because the elasticity rises with effective compute 𝑄_𝑡𝐾_𝑡. Recall that 𝑔_(𝑄𝑡) = ΔAECI_𝑡 /𝑐. Choosing 𝑐 is the same as choosing how fast 𝑄_𝑡 grows. A smaller 𝑐 means faster 𝑄_𝑡 growth for a given change in the AECI. We have no direct estimate of 𝑐, but we provide suggestive evidence that can bound it. The AECI rises for two reasons. First, frontier models are trained with more compute. Second, algorithmic efficiency improves, so the same training compute yields a more capable model. The value of 𝑐 depends on which of these also raises 𝑄_𝑡, and we consider two polar cases.

In the first case, training compute and algorithmic efficiency both raise 𝑄_𝑡 one for one. Then 𝑐 is the slope of the AECI on log training compute, holding algorithmic efficiency fixed. For the Epoch Capabilities Index, the public version of the AECI, this slope averages 4 to 6 within model families that share the same algorithms.¹⁰ In the second case, only algorithmic efficiency raises 𝑄_𝑡. Then 𝑐 is the annual gain in the AECI divided by the growth rate of algorithmic efficiency. Estimates that algorithmic efficiency grows 10× per year (Ho, 2026) and 6× per year (Ho et al., 2025) give 𝑐 = 6.6 or 7.3.¹¹

Research compute has two uses. Some of it runs the AI agents that perform research tasks. These agents improve with both training compute and algorithmic efficiency, as in the first case. The rest runs experiments, which gain mainly from algorithmic efficiency, as in the second. So 𝑐 plausibly lies between the two cases. As a check, 5 points double the METR time horizon. If doubling the time horizon raises the research input as much as doubling research compute, then 𝑐 = 5/ln 2 ≈ 7.

We therefore report 𝑐 = 4, 6, and 8. At the 2025 pace of 15.3 points per year, these imply that 𝑄_𝑡 grows 46×, 13×, and 6.8× per year.

**Takeoff or transition?** Start with 𝜎 = 1.1 and 𝑠_𝐾₀ = 0.75. Recall that with a constant 𝑠_𝐾, an intelligence explosion occurs only for small values of 𝜆. Now let the elasticity rise from 𝑠_𝐾₀ = 0.75 in April 2026. Figure 7 shows 12 sample paths with a rising elasticity, for a range of parameter values. Of the 12 paths, 11 explode, with the latest singularity in December 2028 (Table D2).

To see how this result generalizes to other parameter values, consider Figure 8 and the date at which the AECI reaches 300. Each row is for one starting elasticity, with one curve for each value of 𝑐. At the baseline of 𝑠_𝐾₀ = 0.75, the AECI reaches 300 between June 2027 and September 2028. At 𝑠_𝐾₀ = 0.5, every case reaches 300 by January 2028. At 𝑠_𝐾₀ = 0.9, every case does so by June 2029. The date is earlier when the elasticity starts lower and when 𝑐 is small. The key result from this figure is that very rapid progress occurs by the end of 2028 for a wide range of parameter values.

¹⁰In Ho et al. (2025), the average slope within three families of LLaMA models is 0.168 in units in which GPT- 5 scores 2.65 and Claude 3.5 Sonnet scores 1.81. The index puts these models at 150 and 130, so one unit is 20/0.84 = 23.8 points and the slope is 4.0 points. Regressing Epoch’s published scores (Edelman and Lee, 2025) on the log of parameters times training tokens, a proxy for training compute, gives 6.82, 7.02, and 3.14 in the three families, or 5.7 on average. Both estimates rest on about a dozen models that predate reasoning. Cunningham et al. (2026) find 6.5 across all models, which may overstate the slope because models trained with more compute also tend to have higher algorithmic efficiency.

¹¹These are 15.3/ln 10 and 13.1/ln 6, where 13.1 is the frontier trend in Ho et al. (2025). The 80 percent interval in Ho (2026), 2× to 50×, gives 3.9 to 22.

Figure 7: Paths with a Rising Elasticity, 𝑠_𝐾₀ = 0.75, 𝜎 = 1.1

Note: Each 𝜆 line is the fit in Table D2, from the newest AECI point. Paths are cut at an AECI of 400.

Figure 8: The Date on Which the AECI Reaches 300 with a Rising Elasticity Returns to research inputs, 𝜆

Date on which the AECI reaches 300

Note: Based on 𝜎 = 1.1. Each row is for one value of the starting compute elasticity, 𝑠_𝐾 ₀.

**The role of** 𝜎. The rising compute elasticity is the key new element of this section, so we ask how sensitive the results are to the speed at which it rises. That speed is governed by 𝜎, the elasticity of substitution between effective compute 𝑄_𝑡𝐾_𝑡 and researchers 𝐿_𝑡. Figure 9 plots the date on which the AECI reaches 300 against 𝜎, at 𝑠_𝐾₀ = 0.75 and 𝑐 = 6. The results are insensitive to 𝜎, except when 𝜎 gets very close to one. Even in the most extreme case of 𝜎 = 1, the AECI hits 300 before the end of 2029. At the baseline of 1.1, the four dates fall between December 2027 and March 2028. A higher 𝜎 moves them even earlier.

Thus, when the compute elasticity rises as AI performs a growing share of research tasks, an intelligence explosion within a few years is the typical outcome. Growth explodes in 82 percent of the rising-elasticity cases in Figure 2, and the AECI reaches 300 by the end of 2028 in 94 percent of them.

Figure 9: The Date on Which the AECI Reaches 300, 𝑠_𝐾₀ = 0.75, 𝑐 = 6 Elasticity of substitution, 𝜎

Date on which the AECI reaches 300

Note: The dotted line is the baseline, 𝜎 = 1.1.

## 5. Uneven Progress Across Research Tasks

So far, better AI makes compute more effective on every research task in the same proportion so that a single𝑄_𝑡𝐾_𝑡 enters the production function. However, tasks are heterogeneous and some may be much easier to improve than others. For example, it may be easy to improve verifiable tasks related to coding and math but much harder to improve tasks related to research taste and coming up with new ideas. We now allow for this kind of uneven progress. The long-run improvement in AI capabilities is then limited by the weakest link.

To explore this possibility, we explicitly introduce tasks into research:

```
     ( ∫ ₁ _(𝜎𝜏) _(𝜎𝜏) ₋₁ ) 𝜎𝜏
                     𝜎𝜏 −1
𝑅_𝑡 =      𝑅 𝑑𝑖 , 𝑅_(𝑖𝑡) = 𝑄^𝜃^𝑖     _𝑡 𝜓_𝑘 (𝑖) 𝐾_(𝑖𝑡) + 𝜓_ℓ(𝑖) 𝐿_(𝑖𝑡) .  (13)
            𝑖𝑡
        0
```

Tasks are weak links, 𝜎_𝜏 < 1, with fixed productivity factors 𝜓_𝑘 (𝑖) and 𝜓_ℓ(𝑖) for AI and humans on task 𝑖, as in Appendix A. The new element is a task-specific power 𝜃_𝑖 > 0, so better AI raises AI productivity by more on some tasks than on others. We keep the profile of comparative advantage, 𝜓_𝑘 (𝑖)/𝜓_ℓ(𝑖), from Section 4, so with 𝜃_𝑖 = 1 on every task the research input is the CES function of that section. With uneven 𝜃_𝑖, 𝑅_𝑡 is no longer a function of 𝑄_𝑡𝐾_𝑡 and 𝐿_𝑡 alone (Appendix C). The acceleration equation (6) becomes

```
                                               ∫ ₁
𝑑 ln 𝑔_(𝑄𝑡)                                         𝐾_(𝑖𝑡)
         = 𝜆𝑔_(𝜅𝑡) + (𝜆𝑠_(𝐾𝑡) ¯𝜃_𝑡 − 𝛽) 𝑔_(𝑄𝑡) , ¯𝜃_𝑡 ≡ 𝜃_𝑖 𝑑𝑖.           (14)
   𝑑𝑡                                           ₀ 𝐾_𝑡
```

The feedback term now depends on ¯𝜃_𝑡, the average of 𝜃_𝑖 weighted by compute. We choose units so that 𝑄_𝑡 = 1 and ¯𝜃_𝑡 = 1 in April 2026, so 𝜓_𝑘 (𝑖) is AI productivity on that date.

**The slowest tasks determine the long run.** In allocating compute to minimize cost, the lab sets 𝐾_(𝑖𝑡) on the tasks that AI performs proportional to [𝑄^𝜃^𝑖

_𝑡 𝜓_𝑘 (𝑖)]^𝜎^𝜏⁻¹. The exponent is negative, so compute moves toward the tasks on which AI improves most slowly, reminiscent of Baumol (1967) and Aghion, Jones, and Jones (2019). This means that the weights in ¯𝜃_𝑡 shift toward the lowest 𝜃_𝑖. The weak-link logic now applies to growth rates as AI progress is bottlenecked by the tasks that are slowest to improve.

Let 𝜃 ≤ 1 denote the lowest 𝜃_𝑖. In equation (14), the feedback term is now 𝜆𝑠_(𝐾𝑡) ¯𝜃_𝑡 − 𝛽. With the profile of Section 4, the compute elasticity still rises to one. But now the product 𝑠_(𝐾𝑡) ¯𝜃_𝑡 starts at 𝑠_𝐾₀ and ends at 𝜃. If 𝜃 < 𝑠_𝐾₀, feedback ends up weaker than it is today even though AI eventually performs all research tasks. Condition (12) for an explosion now becomes

𝜆𝜃 − 𝛽 > 0 (15)

In the long run, the automation force is scaled down by the improvement on the slowest tasks, 𝜃. This condition is general. It holds for any distribution of 𝜃_𝑖 and any profile of comparative advantage, as long as tasks are weak links and AI alone can eventually perform all research tasks (Appendix C). The research input then grows like 𝑄^𝜃_𝑡 𝐾_𝑡 in the long run, because it can grow no faster than the input on the slowest tasks and no slower than if AI improved at that rate on every task.¹²

When the explosion condition fails, growth is semi-endogenous and settles at

```
        𝜆𝑔_𝐾
𝑔 ∗_𝑄 =                                                (16)
      𝛽 − 𝜆𝜃 .
```

The difficulty with quantifying this result is that we do not have a good sense of the value of 𝜃. For now, any value is speculative. We take two approaches to this speculation. Since the condition for the long-run growth rate is relatively clean and only depends on 𝜃, we start by characterizing this long-run rate of progress. Then we turn to the transition dynamics, which require making more assumptions.

**The pace in the long run.** Figure 10 shows the long-run pace for each 𝜆 and 𝜃 at 𝑐 = 6. If 𝜃 is above around 0.75, the long-run pace of progress is very fast. A value of 0.75 means that when AI productivity rises 1 percent on average across the tasks that AI performs today, it rises 0.75 percent on the slowest tasks. However, if 𝜃 is low, the long-run pace can be even slower than that of 2026.

**The acceleration can continue before it moderates.** The long run depends on 𝜃, however small the slow tasks’ share of research spending is today. But spending shifts toward them only gradually as 𝑄_𝑡 rises. In the meantime, 𝑠_(𝐾𝑡) rises, and this means progress can accelerate before it moderates. How these two forces combine along the transition requires additional assumptions.

In the remainder of this section, we assume there are two groups of tasks, “slow” tasks with a low 𝜃 and “fast” tasks with a high 𝜃. Figure 11 further sets 𝜆 = 0.5, 𝑐 = 6, and 𝜎_𝜏 = 0.5, and shows three scenarios where the slow tasks have 𝜃 = 0.5 and the fast tasks have the 𝜃 that makes ¯𝜃 = 1 in April 2026. In the first two scenarios (solid lines), slow tasks make up 2 or 10 Returns to research inputs, 𝜆

¹²Uneven progress can be interpreted as ideas getting harder to find faster on some tasks than on others. For example, suppose each task had its own version of equation (2), with 𝛽_𝑖 = 𝛽/𝜃_𝑖 in place of 𝛽 and task-specific ideas 𝑄_(𝑖𝑡) that enter production with a common unit exponent. Condition (15) is then 𝜆 > 𝛽_(max), where 𝛽_(max) is the highest 𝛽_𝑖.

Figure 10: The Pace in the Long Run with Uneven Progress

Improvement on the slowest tasks, 𝜃

Note: Based on 𝑠_𝐾 ₀ = 0.75 and 𝑐 = 6. The pace is constant along each curve and equals the number at its top, in years of 2025 progress per year. The figure uses 𝜎 = 1.1 and is the same for every 𝜎_𝜏 < 1.

Figure 11: A Surge, Then a Slowdown: The AECI When Some Tasks Have 𝜃 = 0.5

Note: Based on 𝜆 = 0.5, 𝑐 = 6, 𝑠_𝐾 ₀ = 0.75, 𝜎 = 1.1, and 𝜎_𝜏 = 0.5. The label is the slow tasks’ share of research spending in April 2026. The 𝜃 of the other tasks makes ¯𝜃 = 1 on that date. In the solid lines, each group has the profile of Appendix B. In the dashed line, the slow tasks are the tail of that profile. Circles mark the peak pace, in years of 2025 progress per year. Paths start on 21 April 2026 from the fit and are cut at 400. The dotted lines extend the two trends in Figure 1, as in Figure 2.

percent of research spending in April 2026 and are evenly distributed throughout the set of tasks. In the third scenario (dashed line), the slow tasks are the 2 percent that are the last to be automated.

With no slow tasks, the AECI reaches infinity in April 2028. With slow tasks, all three paths settle in the long run at just 2.1 years of 2025 progress per year, but they get there differently. If slow tasks are 2 percent of the total, the AECI gains 144 points over 2027 and 2028, or 9.4 years of 2025 progress. At the end of December 2028, the AECI is 335, 290, and 260 on the three paths, against 254 on the 2026 trend line. Thus, even though long-run progress is bottlenecked by the slow tasks, the rising 𝑠_(𝐾𝑡) and the improvements on other tasks can be enough to raise the AECI dramatically in the near term.

Figure 12: The Date on Which the AECI Reaches 300 with Uneven Progress Returns to research inputs, 𝜆

Date on which the AECI reaches 300

Note: Based on 𝑠_𝐾 ₀ = 0.75, 𝑐 = 6, 𝜎 = 1.1, and 𝜎_𝜏 = 0.5. There is one row for each example in Figure 11, labeled by the slow tasks’ share of research spending in April 2026. The dots are the three paths in Figure 11. Blue is by the end of 2028, and orange is 2029 or 2030.

**When does the AECI reach 300?** Figure 12 repeats the three examples for every 𝜆 and four values of 𝜃, ranging from 0.75 down to zero. At 𝜃 = 0.75, every case reaches 300 by October 2029. If 𝜃 is 0.25 or lower and 𝜆 is high, the weak link effects are powerful and the dates move into the 2030s. The nature of uneven progress is therefore particularly important to future outcomes.

## 6. Pacing the Frontier

Suppose frontier labs in collaboration with policymakers took up the call to “pace the frontier” (Amodei, 2026a). By how much would that postpone an AECI of 300? The answer turns out to depend on how the pacing is carried out, and the model is informative about the effectiveness of some potential policies.

We return to the case in which AI improves equally on all tasks, 𝜃_𝑖 = 1. One option for pacing in the model is to freeze both research compute and the number of researchers, setting 𝑔_𝐾 = 𝑔_𝐿 = 0 from 1 January 2027 on. The acceleration equation (6) then becomes

```
𝑑 ln 𝑔_(𝑄𝑡)
         = (𝜆𝑠_(𝐾𝑡) − 𝛽) 𝑔_(𝑄𝑡) .                          (17)
   𝑑𝑡
```

The freeze removes the input-growth term, 𝜆𝑔_(𝜅𝑡), and leaves only the feedback term. The delay therefore depends on how much of the acceleration comes from inputs. The freeze does not change the sign of 𝜆𝑠_𝐾 − 𝛽 at a constant elasticity, or the condition 𝜆 > 𝛽 in equation (12) with a rising elasticity. So a freeze can postpone an explosion but cannot prevent one.

Figure 13 plots the delay in reaching an AECI 100 points above its level on the freeze date, or 6.5 years of 2025 progress, for various parameter values. This corresponds to an AECI of about 292, close to our benchmark of 300. At a constant compute elasticity, the delay can be substantial when 𝜆 is larger than around 0.5. With a rising compute elasticity, the delays are shorter, often substantially, because feedback is stronger. The delay is shortest when 𝑐 is small, because effective compute 𝑄_𝑡𝐾_𝑡 then grows mostly through 𝑄_𝑡. At 𝑐 = 4, the delay is at most 3 months when the elasticity starts at 0.75 or less. The delay is also shorter when the elasticity starts lower and has more room to rise.

**Shrinking the inputs.** What would stop an explosion? Suppose that on 1 January 2027 compute and researchers are both cut in half and then decline at a common rate 𝛿 > 0, so 𝑔_𝐾 = 𝑔_𝐿 = −𝛿. Because of constant returns, halving both inputs halves 𝑅_𝑡. The AECI slope then falls by a factor of 2^𝜆, or by 7 percent at 𝜆 = 0.1, 29 percent at 𝜆 = 0.5, and 50 percent at 𝜆 = 1. After the cut, the acceleration equation is

Figure 13: The Delay from Freezing Compute and Researchers

Note: How much longer the AECI takes to rise 100 points when compute and researchers are frozen on 1 January 2027, by the starting compute elasticity, on a ratio scale. The orange curves hold the elasticity constant. The blue curves let it rise, with 𝜎 = 1.1 and 𝑐 = 4, 6, and 8.

```
𝑑 ln 𝑔_(𝑄𝑡)
         = −𝜆𝛿 + (𝜆𝑠_(𝐾𝑡) − 𝛽) 𝑔_(𝑄𝑡) .                      (18)
   𝑑𝑡
```

The first term is the drag from declining inputs. At a constant elasticity, if this drag outweighs feedback just after the cut, it keeps doing so, because 𝑔_(𝑄𝑡) falls and feedback weakens further. With a rising elasticity, the dynamics can be more complicated.

Figure 14 shows the AECI at 𝜆 = 0.5 when the elasticity rises from 0.75, with 𝑐 = 6 and 𝜎 = 1.1. On the baseline path, the AECI reaches 300 in January 2028. A 50 percent cut and a subsequent freeze of research inputs postpone hitting 300 by 15 months. The cut and a decline of 40 percent per year, just below the 46 percent that stops the explosion, extend the delay to August 2030. A 75 percent per year decline leads the AECI to level off at 246.

**Waiting to use new AI models for AI research.** Another way to pace the frontier is to temper the feedback itself. For example, Anthropic has announced that it will experiment with a waiting period before using new frontier models for capabilities research (Amodei, 2026b). Suppose labs wait a length of time 𝜏, while compute and researchers keep growing. The idea production function (2) is unchanged, but the research input now depends on 𝑄_𝑡₋_𝜏:

Figure 14: The AECI After a 50 Percent Cut and a Decline in Inputs

Note: Based on 𝜆 = 0.5 and an elasticity that rises from 𝑠_𝐾 ₀ = 0.75, with 𝑐 = 6 and 𝜎 = 1.1, where the threshold is a decline of 46 percent per year. Except in the baseline, compute and researchers are cut in half on 1 January 2027 and are then frozen or decline at the rate shown. The blue paths reach infinity and the orange path does not. Paths start on 21 April 2026 from the fit and are cut at 400. The dotted lines extend the two trends in Figure 1, as in Figure 2.

```
�𝑄_𝑡
    = ¯𝑞𝑅^𝜆_𝑡 𝑄 ⁻^𝛽 , 𝑅_𝑡 = 𝐹 (𝑄_𝑡₋_𝜏𝐾_𝑡 , 𝐿_𝑡 ) . 𝑡            (19)
𝑄_𝑡
```

The older model𝑄_𝑡₋_𝜏 does the research, but the difficulty of finding the next idea still depends on the frontier 𝑄_𝑡. The acceleration equation (6) is now

```
𝑑 ln 𝑔_(𝑄𝑡)
       = 𝜆𝑔_(𝜅𝑡) + 𝜆𝑠_(𝐾𝑡) 𝑔_(𝑄,𝑡)₋_𝜏 − 𝛽𝑔_(𝑄𝑡) .   (20)
  𝑑𝑡            ��
```

better AI, with a lag harder ideas

Ideas get harder to find immediately, while the help from better AI arrives later. The model in use falls further behind the frontier as progress speeds up. Thus, the policy tightens automatically. At the recent pace of 32 points per year, a 1-month wait means using a model that is 2.7 points behind the frontier. At 120 points per year, it is 10 points behind.¹³

Figure 15 shows what happens when the waiting period applies to models developed after 1 January 2027, for the same parameters as in Figure 14. On the baseline path, the AECI reaches 300 in January 2028, 13 months after the policy starts. Waits of 1, 2, and 3 months postpone this date by 5, 8, and 11 months, so a 3-month wait nearly doubles the time to 300. A 6-month wait postpones it by 17 months. A 1-year wait postpones it by 27 months and triples the time to 300. Notice that the 1-year curve flattens during 2027, because labs use the same model all year while ideas get harder to find. This initial effect fades in 2028, when the wait for newer models is over and the feedback resumes.

Why is the delay longer than the wait? Labs are always using an older model, so research is slower all along the path and the lost time adds up. However, there are diminishing returns to waiting. A longer wait slows progress, and when progress is slower, a model of a given age is not as far behind the frontier. Even with an infinite wait, the AECI reaches 300 in 2034, because labs keep doing research with their January 2027 model while compute and researchers continue to grow.

Table 1 repeats this exercise for the 216 cases in Figure 2. At the median, waits of 1, 2, and 3 months postpone reaching 300 by 3.5, 6.4, and 9.0 months. The fraction of cases that reach 300 by the end of 2028 falls from 69 percent to 57, 47, and 39 percent.

The table also compares the delays from waiting and from a freeze of inputs. In the explosive cases, a 1-month wait delays reaching 300 by as much as freezing compute and researchers forever, 3.4 months at the median. The freeze does little in these cases because feedback sustains progress without input growth, while a waiting period works precisely by tempering the feedback. A 3-month wait more than doubles the delay, to 7.9 months. In the transition cases, progress depends on input growth, so the freeze postpones reaching 300 by 5.6 years, compared to 9 months for a 3-month wait. Because we do not know which case we are in, the two policies may be useful together. With a freeze and a 3-month wait, 20 percent of cases reach 300 by the end of 2028.

¹³As long as ideas get harder to find (𝛽 > 0), any waiting period eliminates the singularity. Research over the next waiting period is done by models that already exist, so progress over that period is finite. The same is true of every period that follows, so 𝑄_𝑡 never reaches infinity in finite time. However, growth continues to accelerate in the explosive cases. When 𝜆𝑠_𝐾 > 𝛽 in the long run, equation (20) implies that 𝑔_(𝑄𝑡) /𝑔_(𝑄,𝑡)₋_𝜏 → 𝜆𝑠_𝐾 /𝛽. That is, the pace of progress eventually equals the feedback ratio in equation (1) times the pace one waiting period earlier.

Figure 15: The AECI with a Waiting Period for New Models

Note: Based on 𝜆 = 0.5 and an elasticity that rises from 𝑠_𝐾 ₀ = 0.75, with 𝑐 = 6 and 𝜎 = 1.1. Labs keep using the model they have on 1 January 2027 until the wait for a newer model is over. The numbers next to the dots are the delays in reaching 300, relative to the baseline. Paths are cut at 400 or at the end of 2030. Only the baseline reaches infinity in finite time.

Table 1: Reaching an AECI of 300: Waiting versus Freezing Inputs

| Policy | Percent of cases at 300 by the end of 2028 | All cases | Median delay (months) Explosive | Transition |
| --- | --- | --- | --- | --- |
| Baseline | 69 | – | – | – |
| Wait 1 month | 57 | 3.5 | 3.4 | 3.5 |
| Wait 2 months | 47 | 6.4 | 5.9 | 6.5 |
| Wait 3 months | 39 | 9.0 | 7.9 | 9.1 |
| Freeze inputs | 42 | 12.6 | 3.4 | 67.4 |
| Freeze and wait 3 months | 20 | 30.7 | 15.7 | 95.9 |

Note: Policies start on 1 January 2027. The effect of waiting depends on 𝑐 even at a constant elasticity, so we set 𝑐 = 6 in those cases. The percentages reflect our grid of parameter values and are not probabilities.

## 7. Robustness to AECI Measurement

So far, we have taken the AECI as given. But the scores are themselves estimates, and they depend on which benchmarks go into the index. Anthropic (2026a) measures this uncertainty by resampling the benchmarks and re-estimating the index 1,000 times. In our baseline data, the slope of the AECI increases by a factor of 2.1 in October 2025. The 95 percent confidence interval for this factor runs from 1.7 to 2.6.¹⁴

Figure 16 repeats Figure 2 at each end of this interval. We average the scores in the 20 resamples whose change in slope is closest to that end and then estimate the model again. The AECI exceeds 300 by the end of 2028 in 39 percent of the 216 cases at the lower end and in 96 percent at the upper end, compared to 69 percent in our baseline. The median date of reaching 300 is June 2028 in the baseline. It is 9 months later at the lower end and 7 months earlier at the upper end. When we instead estimate the model on each of the 1,000 resamples, the fraction of cases that exceed 300 by the end of 2028 averages 71 percent, with a 95 percent interval of 34 to 100 percent.¹⁵

¹⁴This confidence interval and the resamples in this section are based on the AECI scores as of 4 December 2026, a slightly earlier version of the data than in the published report. With the updated scores, Anthropic (2026a) estimates a factor of 2.2, with a 95 percent confidence interval of 1.7 to 2.7.

¹⁵The confidence intervals cited in this section hold fixed the method used to construct the AECI. They may understate the potential range of acceleration given additional sources of uncertainty, including over the functional form used to link different benchmarks. See Anthropic (2026a).

Figure 16: Paths of the AECI to 300 at the Ends of the Confidence Interval

- (a) Lower end: the slope of the AECI increases by a factor of 1.7

6%

71%

## 0 of 3

- (b) Upper end: the slope of the AECI increases by a factor of 2.6

92%

100%

## 2 of 3

Note: See the note to Figure 2, where the corresponding numbers are 44%, 94%, and 1 of 3. The points are the frontier models after averaging 20 of the 1,000 resamples from Anthropic (2026a). The dotted lines extend each row’s own trends, at 16.9 and 28.5 points per year in (a) and at 14.8 and 38.4 in (b). The percentages reflect our grid of parameter values and are not probabilities.

## 8. Conclusion

What does the recent acceleration in the AECI imply about AI capabilities over the next several years? In our model, the answer involves the strength of a feedback term that depends on four parameters: the diminishing returns to research inputs at a point in time 𝜆, the compute elasticity of research 𝑠_𝐾, how AI progress impacts the research tasks that are hardest to improve 𝜃, and the overall extent to which AI research ideas get harder to find 𝛽. The acceleration of the AECI is informative about the current strength of this feedback effect.

It would be valuable to have better estimates of the key parameters of the model. This would help us learn which of the many paths we’ve simulated are most relevant. Apart from Section 6, the paper’s results assume that compute and researchers grow at constant rates. If frontier labs’ revenue growth feeds back into input growth, capabilities could grow even faster.

**Discussion: Howcouldthisanalysisbemisleading?** First, theAECIitselfmaybemisleading. It combines evaluations (“evals”) of many different tasks. Progress may be much easier in verifiable domains like coding, math, and puzzles than elsewhere. We also lack independent measures of how hard the evals are, so constructing the AECI requires estimating eval difficulty and model capability jointly, using functional forms that may be wrong (METR, 2026). In addition, the evals are not randomly selected. For all these reasons, the acceleration may be mismeasured or a poor guide to future progress. The confidence interval in Section 7 captures only part of this uncertainty.

Second, we assume a stable idea production function, infer its parameters from the past, and extrapolate. But the function may not be stable. For example, suppose the function “shifts” around the current capability level so that progress becomes much harder. Our extrapolation would then be misleading. The uneven progress of Section 5 is a version of this.

Third, intelligence is not GDP. The AECI might imperfectly track the real-world outcomes that people ultimately care about. We can have an intelligence explosion and a country of geniuses in a datacenter without correspondingly rapid, near-term improvements in economy-wide productivity or life expectancy. AI geniuses may come up with many ideas for curing cancer, but we will need to run experiments in the real world, prove that the cures work, and obtain regulatory approval. It seems likely that a country of geniuses will help us overcome bottlenecks and weak links in the rest of the economy, but how long this will take is a distinct question.

Finally, society could “pace the frontier.” The acceleration of AI capabilities results from choices that the frontier labs make under rules and regulations; it is not a law of nature. In our model, stopping an explosion may require more than slower compute growth or a freeze. Research inputs may need to shrink, often faster than compute is now growing. But other approaches are possible, such as not training models beyond a certain capability until safety standards are met or delaying the deployment of new models into AI research. Anthropic, for example, recently announced that it has delayed the pretraining of its next frontier model by at least six weeks and will experiment with a 14-day waiting period before using new frontier models for capabilities research (Amodei, 2026b). In our model, waits of 1 to 3 months postpone an AECI of 300 by a median of 3 to 9 months. Our baseline results should be read as showing how capabilities progress in the absence of such pacing.

**Bottom line.** Informed by this research, our subjective guess is that, absent further efforts to pace AI progress, there is a better than even chance that by the end of 2028, AI will be vastly more capable than the best humans at most cognitive tasks. That includes not only coding and mathematics, but also cognitive work in biology, medicine, physics, materials science, chip design, robotics, chemistry, and economics. Beyond science, models could be superhuman at creating entertainment, advising on business decisions, managing our finances, helping with our mental health, and providing everyone with an astoundingly good and personalized tutor and life coach. Yet in the wrong hands, these same capabilities could be turned to cyberattacks, designing bioweapons, autonomous drone attacks, and social manipulation. Ensuring that society realizes the benefits of AI while avoiding the harms is of paramount importance.

Our analysis builds on data that Anthropic has already released publicly. It joins a growing literature that uses such data to study the pace of AI progress. We hope other researchers will test our assumptions, challenge our conclusions, and help identify what further data would be most valuable.

## References

Aghion, Philippe, Benjamin F. Jones, and Charles I. Jones, “Artificial Intelligence and Economic Growth,” in Ajay Agrawal, Joshua Gans, and Avi Goldfarb, eds., The Economics of Artificial Intelligence: An Agenda, University of Chicago Press, 2019, pp. 237–282.

Alpöge, Levent, “Remark,” November 2026. https://alpo.ge/remark.pdf.

Amodei, Dario, “Machines of Loving Grace: How AI Could Transform the World for the Better,” October 2024.

, “We Must Pace the Frontier,” September 2026a. https://darioamodei.com/post/we-must-pace-the-frontier.

, “We Must Pace the Frontier, Part 2,” November 2026b. https://darioamodei.com/post/we-must-pace-the-frontier-part-2.

Anthropic, “AI R&D Risk Update: December 2026,” December 2026a. https://anthropic.com/dec-2026-aird-risk-update.

Anthropic, “Amendment No. 3 to Form S-1 Registration Statement,” November 2026b. U.S. Securities and Exchange Commission, https://www.sec.gov/Archives/edgar/data/2130357/000162828026074338/anthropicpbc-sx1ax3.htm.

, “Science,” 2026c. Accessed November 26, 2026, https://www.anthropic.com/science., “System Card: Claude Fable 5.2 & Claude Mythos 5.2,” November 2026d. https://assets.claude.com/27d60918d218125e7504bc7354c4b4626ec56b11.pdf.

Baumol, William J., “Macroeconomics of Unbalanced Growth: The Anatomy of Urban Crisis,”

American Economic Review, June 1967, 57, 415–426.

Bloom, Nicholas, Charles I. Jones, John Van Reenen, and Michael Webb, “Are Ideas Getting

Harder to Find?,” American Economic Review, April 2020, 110 (4), 1104–44. Cunningham, Tom, Lukas Althoff, Basil Halperin, Brian Jabarian, Andrew Koh, Arjun Ramani, Phil Trammell, Parker Whitfill, and Cheryl Wu, “The Economics of Recursive Self-Improvement,” September 2026. arXiv:2609.15802, https://arxiv.org/abs/2609.15802.

Davidson, Tom, BasilHalperin, ThomasHoulden, andAntonKorinek, “WhenDoesAutomating AI Research Produce Explosive Growth? Feedback Loops in Innovation Networks,” October 2026. unpublished manuscript.

Edelman, Yafah and Jaeho Lee, “AI Capabilities Progress Has Sped Up,” Epoch AI Data Insight, https://epoch.ai/data-insights/ai-capabilities-progress-has-sped-up December 2025.

Epoch AI, “Trends in Artificial Intelligence,” https://epoch.ai/trends 2026. Accessed August

16, 2026.

Favaro, Marina and Phillie Wright, “Measurements for Understanding the Pace of AI Development Inside Frontier Labs,” September 2026. The Anthropic Institute, https://www.anthropic.com/institute/measuring-pace-of-ai-development.

Garicano, Luis and Alex Imas, “Are We Approaching an Intelligence Explosion?,”

November 2026.

Ghosts of Electricity, https://aleximas.substack.com/p/are-we-approaching-an-intelligence.

Hassabis, Demis, “A Framework for Frontier AI and the Dawning of a New Age,” July 2026.

https://demishassabis.substack.com/p/a-framework-for-frontier-ai-and-the-dawning-of-a-new-age.

Ho, Anson, “The Least Understood Driver of AI Progress,” Epoch AI Gradient Updates, [https:](https://epoch.ai/gradient-updates/the-least-understood-driver-of-ai-progress)

https://epoch.ai/gradient-updates/the-least-understood-driver-of-ai-progress February 2026.

and Parker Whitfill, “The Software Intelligence Explosion Debate Needs Experiments,” Epoch AI Gradient Updates, https://epoch.ai/gradient-updates/the-software-intelligence-explosion-debate-needs-experiments November 2025.

, Jean-Stanislas Denain, David Atanasov, Samuel Albanie, and Rohin Shah, “A Rosetta Stone for AI Benchmarks,” November 2025. arXiv:2512.00193, https://arxiv.org/abs/2512.00193. See also https://epoch.ai/data/eci-documentation/faq.

Jones, Benjamin and Xiaojie Liu, “A Framework for Economic Growth with Capital-Embodied

Technical Change,” American Economic Review, May 2024, 114 (5), 1448–87.

Jones, Charles I., “R&D-Based Models of Economic Growth,” Journal of Political Economy, August 1995, 103 (4), 759–784.

and Christopher Tonetti, “Past Automation and Future A.I.: How Weak Links Tame the Growth Explosion,” January 2026. unpublished manuscript.

Kaplan, Jared, “Measuring Model Capabilities for Pacing the Frontier,” December 2026.

Anthropic, https://www.anthropic.com/research/measuring-capabilities-pacing-frontier. Lifland, Eli, Brendan Halstead, Alex Kastner, and Daniel Kokotajlo, “AI Futures Model:

Timelines & Takeoff,” August 2026a. AI Futures Project, first version December 2025, https://www.aifuturesmodel.com/.

,, Daniel Kokotajlo, Romeo Dean, Thomas Larsen, and Lukas Finnveden, “Q3.5 Timelines Update: Looks Like the Intelligence Explosion Will Happen in 2027 After All,” November 2026b. AI Futures Project, https://blog.aifutures.org/p/q35-timelines-update-looks-like-the.

METR, “Measuring AI Ability to Complete Long Tasks,” December 2025. https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/.

, “Independent Assessment of AI R&D Acceleration at Anthropic in October 2026,” November 2026. https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/.

Pachocki, Jakub, “Perplexity and Intelligence,” November 2026. OpenAI, https://openai.com/index/perplexity-and-intelligence/.

Romer, Paul M., “Endogenous Technological Change,” Journal of Political Economy, October

1990, 98 (5), S71–S102.

Sevilla, Jaime and Edu Roldán, “Training Compute of Frontier AI Models Grows by 4–5x per Year,” Epoch AI, https://epoch.ai/blog/training-compute-of-frontier-ai-models-grows-by-4-5x-per-year May 2024.

Tao, Terence, “Unforced Euler Singularity, Unforced Navier-Stokes Singularity,

and the Generalized Riemann Hypothesis,” November 2026. [https://terrytao.wordpress.com/2026/11/20/](https://terrytao.wordpress.com/2026/11/20/unforced-euler-singularity-unforced-navier-stokes-singularity-and-the-generalized-riemann-hypothesis/).

What’s New,

Wilmers, Nathan, Regina Catipon, Maxim Massenkoff, and Peter McCrory, “How Employment Is Changing at Anthropic,” Technical Report, The Anthropic Institute October 2026. [https: //anthropic.com/research/employment-at-anthropic](../../../research/2026/employment-at-anthropic.md).

You, Josh, “Frontier Labs Don’t Use Most AI Compute (Yet),” Epoch AI Gradient Updates, https://epoch.ai/gradient-updates/frontier-labs-dont-use-most-ai-compute May 2026., John Croxton, Venkat Somala, and Yafah Edelman, “Data on AI Companies,” Epoch AI, https://epoch.ai/data/ai-companies 2026. Accessed August 16, 2026.

## APPENDIX

## A. Task Microfoundations for 𝐹 (·)

Research is a continuum of tasks that AI and human researchers divide between them:

```
      ( ∫ ₁ _(𝜎𝜏) _(𝜎𝜏) ₋₁ ) 𝜎𝜏
                      𝜎𝜏 −1
𝑅_𝑡 =      𝑅 𝑑𝑖 , 𝑅_(𝑖𝑡) = 𝑄_𝑡 𝜓_𝑘 (𝑖) 𝐾_(𝑖𝑡) + 𝜓_ℓ(𝑖) 𝐿_(𝑖𝑡),
             𝑖𝑡
        0
            ∫ ₁                   ∫ ₁
                𝐾_(𝑖𝑡) 𝑑𝑖 = 𝐾_𝑡 ,      𝐿_(𝑖𝑡) 𝑑𝑖 = 𝐿_𝑡 ,                     (21)
             0                      0
```

with 0 < 𝜎_𝜏 < 1. Tasks are complements, so every task is essential and tasks combine in a “weak links” fashion. 𝐾_(𝑖𝑡) is the compute used on task 𝑖, 𝐿_(𝑖𝑡) is the number of researchers, and 𝜓_𝑘 (𝑖) and 𝜓_ℓ(𝑖) are the time-invariant productivities of AI and humans. Tasks are ordered by comparative advantage: 𝑓 (𝑖) ≡ 𝜓_𝑘 (𝑖)/𝜓_ℓ(𝑖) is decreasing, so higher-numbered tasks are relatively harder for AI.

The lab allocates its inputs across tasks to maximize 𝑅_𝑡. Compute and researchers are perfect substitutes within a task, so the lab uses whichever input is cheaper on each task. With 𝑓 decreasing, the assignment is a cutoff: AI performs tasks 𝑖 < 𝑖∗_𝑡 and humans perform tasks 𝑖 > 𝑖∗_𝑡. Given a cutoff, equalizing the marginal product of each input across its own tasks makes 𝐾_(𝑖𝑡) proportional to 𝜓_𝑘 (𝑖)^𝜎^𝜏⁻¹ and 𝐿_(𝑖𝑡) proportional to 𝜓_ℓ(𝑖)^𝜎^𝜏⁻¹. Substituting these allocations into equation (21) gives

_) _𝜎_𝜏 ₋₁ ] 𝜎𝜏

) 𝜎𝜏 −1

1

1

𝜎𝜏

𝜎𝜏

𝑅_𝑡 = 𝐹 (𝑄_𝑡𝐾_𝑡, 𝐿_𝑡) ≡ max [((𝑖∗) ^(𝜎𝜏)⁻¹𝑀_𝑘 (𝑖∗) 𝑄_𝑡𝐾_𝑡 + ((1 − 𝑖∗) ^(𝜎𝜏)⁻¹𝑀_ℓ(𝑖∗) 𝐿_𝑡 ^(𝜎𝜏) ⁻¹, (22)

𝑖∗

where

| ( 1 ∫ _𝑖∗ | ) | 1 | ( | ∫ ₁ | ) | 1 |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  | 1 |  |  |  |
| 𝑀_𝑘 (𝑖∗) ≡ | 𝜓_𝑘 (𝑖)^𝜎^𝜏⁻¹ 𝑑𝑖 ^(𝜎𝜏) ⁻¹ , |  | 𝑀_ℓ(𝑖∗) ≡ |  | 𝜓_ℓ(𝑖)^𝜎^𝜏⁻¹ 𝑑𝑖 ^(𝜎𝜏) ⁻¹ . |  |
| 𝑖∗ ₀ |  |  | 1 − 𝑖∗ | _𝑖∗ |  |  |

𝑀_𝑘 and 𝑀_ℓ are each input’s mean productivity over its own tasks. The mean is a power mean of order 𝜎_𝜏 − 1 < 0, which tilts it toward the tasks that the input does worst.

Equation (22) is the function 𝐹 (·) of equation (4). 𝑄_𝑡 and 𝐾_𝑡 enter only through effective compute 𝑄_𝑡𝐾_𝑡. Doubling both arguments doubles the bracket at every 𝑖∗, so 𝐹 has constant returns to scale. The cutoff moves as inputs change, but because 𝑖∗_𝑡 maximizes the bracket, the envelope theorem removes that movement from the elasticity of 𝐹. The elasticity 𝑠_(𝐾𝑡) is therefore the CES share evaluated at 𝑖∗_𝑡, and the first-order condition for the cutoff gives

```
             ( 1                         )𝜎𝜏 −1
                                            𝜎𝜏
  𝑠_(𝐾𝑡)       (𝑖∗_𝑡 ) ^(𝜎𝜏)⁻¹𝑀_𝑘 (𝑖∗_𝑡 ) 𝑄_𝑡𝐾_𝑡
          =               1                     = 𝑓 (𝑖∗_𝑡 ) 𝑄^𝑡𝐾^𝑡 .                   (23)
1 − 𝑠_(𝐾𝑡)                                                  𝐿_𝑡
               (1 − 𝑖∗_𝑡 ) ^(𝜎𝜏)⁻¹𝑀_ℓ(𝑖∗_𝑡 ) 𝐿_𝑡
```

The middle term rises with 𝑖∗_𝑡 and the last term falls, so the cutoff is unique and rises with effective compute per researcher. If the lab rents compute at 𝑟_𝑡 and hires researchers at 𝑤_𝑡, then 𝑠_(𝐾𝑡) is the compute share of research spending. In that case 𝑓 (𝑖∗_𝑡) = (𝑟_𝑡/𝑄_𝑡)/𝑤_𝑡, so the cutoff task costs the same whether AI or a researcher performs it.

∫ ₁

The shape of 𝑓 determines the path of 𝑠_(𝐾𝑡). Let 𝜔(𝑖) ≡ _𝑖 𝜓_ℓ(𝑗)^𝜎^𝜏⁻¹ 𝑑𝑗 denote the remaining importance of the tasks beyond 𝑖, with the units of 𝜓_𝑘 and 𝜓_ℓ chosen so that 𝜔(0) = 1, and consider the power family 𝑓 (𝑖) = 𝜔(𝑖)^𝜇. Then equation (23) implies

```
               𝑡 )𝜇(1−𝜎_𝜏 )−1
  𝑠_(𝐾𝑡) = 1 − 𝜔(𝑖∗
                        .                       (24)
1 − 𝑠_(𝐾𝑡) 𝜇(1 − 𝜎_𝜏) − 1
```

As automation proceeds, 𝜔(𝑖∗_𝑡) falls toward zero.

- If 𝜇(1 − 𝜎_𝜏) > 1, the elasticity rises to 1/[𝜇(1 − 𝜎_𝜏)] and 𝐹 approaches a Cobb–Douglas function with that exponent on effective compute. The value 𝑠_𝐾 = 0.75 used in Section 3 corresponds to 𝜇(1 − 𝜎_𝜏) = 4/3.
- If 𝜇(1 − 𝜎_𝜏) ≤ 1, the elasticity rises to one. Appendix B studies a related special case.

## B. Details of the Rising-Elasticity Case

Consider a special functional form for the comparative advantage profile 𝑓 (𝑖) = [𝜔(𝑖)⁻^𝑚 − 1]⁻^𝜇/^𝑚 with 𝑚 ≡ 1 − 𝜇(1 − 𝜎_𝜏) ∈(0, 1). With this functional form, the research input is then exactly CES: 𝑅_𝑡 = [(𝑄_𝑡𝐾_𝑡 )^𝜌 + 𝐿^𝜌_𝑡 ]¹/^𝜌, with 𝜌 = 1 − 1/𝜎 and 𝜎 = 𝜎_𝜏 + 1/𝜇 > 1.

With units of 𝐾 chosen to match the elasticity on 21 April 2026, the midpoint of the period since October 2025, the system is

| 𝑑 ln ΔAECI_𝑡 = 𝜆𝑔_(𝜅𝑡) + 𝜆𝑠_(𝐾𝑡) − 𝛽 | ΔAECI_𝑡 , | 𝑑 ln (𝑠_(𝐾𝑡) /(1 − 𝑠_(𝐾𝑡) )) | = 𝜌 | (ΔAECI_𝑡 | + 𝑔_𝐾 − 𝑔_𝐿 | . |
| --- | --- | --- | --- | --- | --- | --- |
| 𝑑𝑡 𝑐 |  | 𝑑𝑡 |  | 𝑐 |  |  |

(25)

We estimate 𝛽 = 𝜆𝑠_𝐾₀ − 𝑐 ˜𝑏₀ on equation (25) by fitting the whole AECI path by least squares, and it stays fixed over time.

The path has no closed form, so we simulate it. The long run does have a closed form. With 𝑔_𝐾 > 𝑔_𝐿, 𝑠_(𝐾𝑡) → 1 and 𝑔_(𝜅𝑡) → 𝑔_𝐾, so

```
           ∞               if 𝜆 > 𝛽,
ΔAECI_∞ =                                               (26)
           𝑐𝜆𝑔_𝐾 /(𝛽 − 𝜆) if 𝜆 < 𝛽.
```

## C. Details of the Uneven-Progress Case

**The long run.** Let 𝜃 be the lowest 𝜃_𝑖, so tasks with 𝜃_𝑖 ≤ 𝜃 + 𝜀 have positive measure for every 𝜀 > 0. Suppose AI alone could perform all research, 𝑀_𝑘 (1) > 0, as in Appendix B. For 𝑄_𝑡 ≥ 1 and any 𝜀 > 0, there is a finite constant 𝐵_𝜀 such that

```
                      (𝑄_𝜃₊_𝜀    ).
𝑀_𝑘 (1) 𝑄^𝜃_𝑡 𝐾_𝑡 ≤ 𝑅_𝑡 ≤ 𝐵_𝜀 𝐾_𝑡 + 𝐿_𝑡 𝑡
```

The lower bound has AI perform every task and lowers every 𝜃_𝑖 to 𝜃. The upper bound drops the tasks with 𝜃_𝑖 > 𝜃 + 𝜀 from equation (13), which raises 𝑅_𝑡 because 𝜎_𝜏 < 1. Substitute the bounds into equation (2). If 𝜆𝜃 > 𝛽 and compute does not shrink, 𝑔_(𝑄𝑡) is at least a constant times 𝑄^(𝜆𝜃)⁻^𝛽, so 𝑄_𝑡 reaches infinity in finite time. If 𝜆𝜃 < 𝛽, the upper bound rules out an explosion. With 𝑔_𝐾 ≥ 𝑔_𝐿, the long-run average growth rate lies between 𝜆𝑔_𝐾 /(𝛽 − 𝜆𝜃) and 𝜆𝑔_𝐾 /(𝛽 − 𝜆𝜃 − 𝜆𝜀) for every small 𝜀, which gives equation (16).

𝑡

**Two groups.** Suppose there are two groups of tasks, 𝑗 = 1, 2, and all tasks in group 𝑗 have 𝜃_𝑖 = 𝜃_𝑗, with 𝜃₁ = 𝜃 < 𝜃₂. Let 𝜋_𝑗 be the importance of group 𝑗, the integral of 𝜓_ℓ(𝑖)^𝜎^𝜏⁻¹ over its tasks, so 𝜋₁ + 𝜋₂ = 1. Order the tasks in each group by comparative advantage, and let 𝜔_𝑗 (𝑖) be the fraction of the group’s importance that lies beyond task 𝑖. Both groups have the profile of Appendix B, 𝑓 (𝑖) = [𝜔_𝑗 (𝑖)⁻^𝑚 − 1]⁻^𝜇/^𝑚 with 𝑚 = 1 − 𝜇(1 − 𝜎_𝜏) ∈(0, 1). The research input is then a nested CES function,

```
         [∑ 𝜋1/𝜎_𝜏 _(𝜎𝜏) _(𝜎𝜏) ₋₁ ] 𝜎𝜏 [ 𝜃_𝑗     ]₁_/_𝜌
𝑅_𝑡 = max     _𝑗 𝑅 ^(𝜎𝜏) ⁻¹ , 𝑅_(𝑗𝑡) = (𝑄_𝑡 𝐾_(𝑗𝑡) )^𝜌 + 𝐿^𝜌_(𝑗𝑡) (27)
                  𝑗𝑡
           𝑗
```

where the lab divides 𝐾_𝑡 and 𝐿_𝑡 between the groups. Compute and researchers are substitutes within a group, with elasticity 𝜎 = 𝜎_𝜏 + 1/𝜇 > 1 and 𝜌 = 1 − 1/𝜎, as before. The groups are weak links, with elasticity 𝜎_𝜏 < 1.

**Derivation.** Let𝑟_𝑡 and𝑤_𝑡 be the prices of compute and researchers. The lab uses the cheaper input on each task, so the unit cost of research satisfies

```
_𝑝₁₋_𝜎_𝜏 ∫ ₁ {        }1−𝜎_𝜏 ∑
             𝑟_𝑡   𝑤_𝑡
 _𝑡 = min        ,       𝑑𝑖 = 𝜋_𝑗 𝑝¹⁻^𝜎^𝜏 . (28)
                                 𝑗𝑡
      0    𝑄^𝜃^𝑖 _𝑡 𝜓_𝑘 (𝑖) 𝜓_ℓ(𝑖)
                             𝑗
```

The second equality splits the integral by group and defines 𝑝_(𝑗𝑡). Each group has its own cutoff, at which 𝑓 = 𝑟_𝑡/(𝑄 ^𝜃_𝑗

_𝑡 𝑤_𝑡). Let 𝜔_(𝑗𝑡) be the value of 𝜔_𝑗 at that cutoff, the fraction of the ∫ ₁

group’s importance that humans still perform. The profile has _𝜔 𝑓 ^𝜎^𝜏⁻¹𝑑𝜔_𝑗 = (1 − 𝜔^𝑚)¹/^𝑚 and 𝑚/𝜇 = 𝜎 − 1, so

| 𝜃_𝑗 | _(𝑗𝑡) )₁_/_𝑚 | _𝑡 | _𝜃_𝑗 )_𝜎₋₁. |  |
| --- | --- | --- | --- | --- |
| ^𝑝¹⁻^𝜎_𝜏 = (𝑟_𝑡 /𝑄 𝑡 𝑗𝑡 | )¹⁻^𝜎^𝜏 (1 − 𝜔^𝑚 | +𝑤¹⁻^𝜎^𝜏 𝜔_(𝑗𝑡) , | 𝜔⁻^𝑚 − 1 = (𝑄 _𝑡 𝑤_𝑡 /𝑟_𝑡 𝑗𝑡 | (29) |
|  | �� | �� |  |  |
|  | AI tasks | human tasks |  |  |

The two terms are proportional to spending on compute and on researchers in group 𝑗. Substituting the cutoff gives the group’s compute elasticity, 𝑠_(𝐾𝑗𝑡) = 1 − 𝜔^𝑚 _(𝑗𝑡), and its unit cost:

```
                                                      ] 1
  𝑠_(𝐾𝑗𝑡)    _𝜃_𝑗 )_𝜎₋₁,                 𝜃_𝑗           1−𝜎
        = (𝑄_𝑡 𝑤_𝑡 /𝑟_𝑡      𝑝_(𝑗𝑡) = [(𝑟_𝑡 /𝑄 )¹⁻^𝜎 + 𝑤¹⁻^𝜎 . 𝑡 𝑡   (30)
1 − 𝑠_(𝐾𝑗𝑡)
```

This is the cost function of the inner CES in equation (27), and equation (28) is the cost function of the outer one. That is, each group is a copy of the economy in Appendix B with 𝑄_𝑡^𝜃_𝑗 in place of 𝑄_𝑡.

If 𝜃₁ = 𝜃₂ = 1, the two unit costs are equal, 𝜎_𝜏 drops out of equation (28), and 𝑅_𝑡 is the CES function of Appendix B. The costs are also equal at 𝑄_𝑡 = 1. In April 2026, 𝜋_𝑗 is therefore group 𝑗’s share of research spending and of compute, both groups have the elasticity 𝑠_𝐾₀, and ¯𝜃 = 1 requires 𝜋₁𝜃₁ + 𝜋₂𝜃₂ = 1. On other dates the costs differ, and 𝑅_𝑡 is not a function of 𝑄_𝑡𝐾_𝑡 and 𝐿_𝑡.

**Dynamics.** Group 𝑗’s share of research spending is 𝑒_(𝑗𝑡) = 𝜋_𝑗 (𝑝_(𝑗𝑡)/𝑝_𝑡)¹⁻^𝜎^𝜏. The aggregates in equation (14) are averages over the groups, and the supply of inputs determines 𝑟_𝑡 /𝑤_𝑡:

```
     ∑                   ∑
                                           𝑠_(𝐾𝑡) = 𝑟_𝑡𝐾_𝑡
𝑠_(𝐾𝑡) = 𝑒_(𝑗𝑡) 𝑠_(𝐾𝑗𝑡) , 𝑠_(𝐾𝑡) ¯𝜃_𝑡 = 𝑒_(𝑗𝑡) 𝑠_(𝐾𝑗𝑡) 𝜃_𝑗 , . (31)
                                         1 − 𝑠_(𝐾𝑡) 𝑤_𝑡𝐿_𝑡
      𝑗                   𝑗
```

As 𝑄_𝑡 rises, 𝑝₂_𝑡 falls faster than 𝑝₁_𝑡, and 𝜎_𝜏 < 1 moves spending toward the slow group. In the limit, 𝑠_(𝐾𝑗𝑡) → 1 and 𝑒₁_𝑡/𝑒₂_𝑡 approaches (𝜋₁/𝜋₂) 𝑄 _𝑡⁽^𝜃²⁻^𝜃¹⁾ ⁽¹⁻^𝜎^𝜏⁾. Then 𝑒₁_𝑡 → 1, ¯𝜃_𝑡 → 𝜃, and 𝑅_𝑡 approaches (1/𝜋₁)¹/(¹⁻^𝜎^𝜏⁾𝑄^𝜃_𝑡 𝐾_𝑡. A lower 𝜎_𝜏 makes this reallocation faster. To simulate the solid lines in Figure 11, we replace 𝑠_(𝐾𝑡) with 𝑠_(𝐾𝑡) ¯𝜃_𝑡 in the feedback term of equation (25) and solve equations (30) and (31) at each date. The units of 𝐾 and the value of 𝛽 are those of Appendix B.

**When the slow tasks are the hardest.** The dashed line keeps the single profile of Appendix B and sets 𝜃_𝑖 = 𝜃 on the tasks with the lowest 𝑓 (𝑖) and 𝜃_𝑖 = 1 elsewhere. The first equality in equation (28) still holds. The path is that of Section 4 until AI performs every fast task. At that point AI’s comparative advantage drops by the factor 𝑄_𝑡¹⁻^𝜃 between the last fast task and the first slow one. No task switches until 𝑟_𝑡/𝑤_𝑡 falls to the slow side of this gap. In the meantime, 𝑠_(𝐾𝑡) falls. With the cutoff fixed, the odds 𝑠_(𝐾𝑡)/(1 − 𝑠_(𝐾𝑡)) in equation (23) are proportional to (𝑄_𝑡𝐾_𝑡/𝐿_𝑡)⁽^𝜎^𝜏⁻¹)/^𝜎^𝜏, whose exponent is negative. That is, more effective compute only makes the tasks that AI already performs cheaper, and spending shifts toward the human tasks because tasks are weak links. The elasticity rises in Appendix B because tasks switch to AI, which adds 1/𝜇 to 𝜎_𝜏.

**Thechoiceof**𝜎_𝜏. Withweaklinks, 𝑠_(𝐾𝑡) risesonlyiftasksswitchfromhumanstoAIfastenough. At 𝜃_𝑖 = 1, researchers’ time on a task is proportional to its importance and 1 − 𝑠_(𝐾𝑡) = 𝜔^𝑚 _𝑡, so the work that humans still perform is automated at the rate

```
−𝑑 ln 𝜔_𝑡      𝜎 − 𝜎_𝜏               ).
         = 𝑠_(𝐾𝑡)     (𝑔_(𝑄𝑡) + 𝑔_𝐾 − 𝑔_𝐿                    (32)
    𝑑𝑡           𝜎
```

The AECI rose about 24 points in the year to April 2026. At 𝑐 = 6 and 𝜎_𝜏 = 0.5, this rise corresponds to automating 85 percent of researchers’ April 2025 work, a speedup of 6.6× on that work. The speedup is 3.0× at 𝜎_𝜏 = 0.75 and 13× at 𝑐 = 4. Self-reported speedups at Anthropic rose from about 1.2× in February 2025 to about 12× in October 2026, a trend of 3.9× per year (METR, 2026). At 𝑐 = 6, that trend corresponds to 𝜎_𝜏 = 0.7. The self-reports are loose evidence and may overstate the gains, which would favor a larger 𝜎_𝜏.

## D. Detailed Estimates

This appendix reports various numerical estimates from our exercises to complement the graphs in the main body of the paper.

**Constant elasticity.** Table D1 reports the estimates at 𝑠_𝐾 = 0.75, 0.5, and 0.9. At all three, ˜𝑏 is positive for 𝜆 = 0.1 and 0.25 and negative for 𝜆 = 0.5 and 1.

**Rising elasticity.** Table D2 is the counterpart of Table D1. The compute elasticity moves more slowly when 𝑐 is larger. At 𝜆 = 0.25, it rises from 50 to 83 percent between March 2024 and the newest AECI point at 𝑐 = 4, but only from 62 to 80 percent at 𝑐 = 8. The AECI reaches infinity in 11 of the 12 cases.

In Table D3, the AECI reaches infinity in all 12 cases at 𝑠_𝐾₀ = 0.5, because 𝜆(1 − 𝑠_𝐾₀) is twice as large as at 0.75 and ˜𝑏₀ is less negative. At 𝑠_𝐾₀ = 0.9, it reaches infinity in 7 of the 12 cases. Pooling the three starting elasticities, it reaches infinity in 30 of the 36 cases. In 6 of them, all at 𝜆 = 0.1, the implied 𝛽 is negative, so ideas get easier to find.

**Pacing.** Table D4 reports the delays and halving times of Section 6. The freeze delays the date on which the AECI reaches infinity by more than a year in three cases in the table. At a constant elasticity of 0.75 or 0.9 and 𝜆 = 0.25, the delay is 1.6 or 2.6 years. With an elasticity that rises from 0.75 and 𝜆 = 1, 𝛾 ≡ 𝜆/𝛽 is only 1.08 and the delay is 5.0 years.

Table D1: Implied Parameters and the Long Run with a Constant Elasticity

| 𝜆 | 𝑎 = 𝜆𝑔_𝜅 | ˜𝑏 | RMSE | Points/yr | Long run Years of 2025 progress per year |
| --- | --- | --- | --- | --- | --- |
| Panel A: 𝑠_𝐾 |  | = 0.75, so 𝑔_𝜅 = 1.38 |  |  |  |
| 0.1 | 0.14 | 0.014 | 1.69 |  | ∞ in May 2028 |
| 0.25 | 0.35 | 0.005 | 1.67 |  | ∞ in Jul 2029 |
| 0.5 | 0.69 | −0.009 | 1.66 | 80 | 5.2 |
| 1 | 1.38 | −0.036 | 1.75 | 38 | 2.5 |
| Panel B: 𝑠_𝐾 |  | = 0.50, so 𝑔_𝜅 = 1.15 |  |  |  |
| 0.1 | 0.12 | 0.015 | 1.69 |  | ∞ in Apr 2028 |
| 0.25 | 0.29 | 0.008 | 1.67 |  | ∞ in Jan 2029 |
| 0.5 | 0.58 | −0.004 | 1.66 | 145 | 9.4 |
| 1 | 1.15 | −0.027 | 1.71 | 42 | 2.8 |
| Panel C: 𝑠_𝐾 |  | = 0.90, so 𝑔_𝜅 = 1.52 |  |  |  |
| 0.1 | 0.15 | 0.013 | 1.69 |  | ∞ in May 2028 |
| 0.25 | 0.38 | 0.004 | 1.67 |  | ∞ in Jan 2030 |
| 0.5 | 0.76 | −0.011 | 1.67 | 66 | 4.3 |
| 1 | 1.52 | −0.042 | 1.77 | 36 | 2.4 |
|  |  |  |  |  | Recent pace, since October 2025: 32 points/yr, or 2.1 years of 2025 progress per year |

Note: Compute grows 5× per year and researchers 2×. The fit imposes 𝑎 = 𝜆𝑔_𝜅 and estimates ˜𝑏 by least squares on the 18 AECI points. The long run is the date on which the AECI reaches infinity if ˜𝑏 > 0, and the slope at which it settles, −𝑎/ ˜𝑏, if ˜𝑏 < 0. Years of 2025 progress per year divide this slope by 15.3 points.

Table D2: Implied Parameters and the Long Run at 𝑠_𝐾₀ = 0.75, 𝜎 = 1.1

| 𝜆 | 𝑎 | ˜𝑏₀ | 𝑐 = 4 RMSE | Long run | ˜𝑏₀ | 𝑐 = 6 RMSE | Long run | ˜𝑏₀ | 𝑐 = 8 RMSE | Long run |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0.1 | 0.14 | 0.016 | 1.72 | ∞ in Nov 2027 | 0.015 | 1.70 | ∞ in Jan 2028 | 0.015 | 1.70 | ∞ in Feb 2028 |
| 0.25 | 0.35 | 0.009 | 1.74 | ∞ in Oct 2027 | 0.007 | 1.69 | ∞ in Feb 2028 | 0.007 | 1.68 | ∞ in Jun 2028 |
| 0.5 | 0.69 | −0.001 | 1.76 | ∞ in Aug 2027 | −0.005 | 1.69 | ∞ in Apr 2028 | −0.006 | 1.67 | ∞ in Dec 2028 |
| 1 | 1.38 | −0.023 | 1.82 | ∞ in Jul 2027 | −0.029 | 1.68 | ∞ in Jul 2028 | −0.032 | 1.68 | 3,435 (225) |
|  |  |  |  | Note: Compute grows 5× per year and researchers 2×, so 𝑎 = 1.38𝜆 on 21 April 2026, the date of 𝑠_𝐾 ₀. RMSE is in AECI points, and 𝛽 = 0.75𝜆 − 𝑐 ˜𝑏₀. |  |  |  |  |  |  |
|  |  |  |  | Table D3: Robustness to the Compute Elasticity 𝑠_𝐾 ₀, 𝜎 = 1.1 |  |  |  |  |  |  |
|  |  |  | 𝑐 = 4 |  |  | 𝑐 = 6 |  |  | 𝑐 = 8 |  |
|  |  | Panel A: 𝑠_𝐾 0 = 0.50 |  |  |  |  |  |  |  |  |
| 𝜆 | 𝑎 | ˜𝑏₀ | RMSE | Long run | ˜𝑏₀ | RMSE | Long run | ˜𝑏₀ | RMSE | Long run |
| 0.1 | 0.12 | 0.017 | 1.73 | ∞ in Sep 2027 | 0.016 | 1.71 | ∞ in Dec 2027 | 0.016 | 1.70 | ∞ in Jan 2028 |
| 0.25 | 0.29 | 0.012 | 1.77 | ∞ in Jul 2027 | 0.010 | 1.71 | ∞ in Nov 2027 | 0.009 | 1.70 | ∞ in Jan 2028 |
| 0.5 | 0.58 | 0.005 | 1.84 | ∞ in May 2027 | 0.001 | 1.71 | ∞ in Sep 2027 | −0.001 | 1.69 | ∞ in Feb 2028 |
| 1 | 1.15 | −0.012 | 2.02 | ∞ in Mar 2027 | −0.019 | 1.72 | ∞ in Aug 2027 | −0.022 | 1.68 | ∞ in Feb 2028 |
|  |  | Panel B: 𝑠_𝐾 0 = 0.90 |  |  |  |  |  |  |  |  |
| 𝜆 | 𝑎 | ˜𝑏₀ | RMSE | Long run | ˜𝑏₀ | RMSE | Long run | ˜𝑏₀ | RMSE | Long run |
| 0.1 | 0.15 | 0.014 | 1.70 | ∞ in Feb 2028 | 0.014 | 1.69 | ∞ in Apr 2028 | 0.014 | 1.69 | ∞ in Apr 2028 |
| 0.25 | 0.38 | 0.006 | 1.69 | ∞ in May 2028 | 0.005 | 1.68 | ∞ in Oct 2028 | 0.005 | 1.67 | ∞ in Jan 2029 |
| 0.5 | 0.76 | −0.007 | 1.68 | ∞ in Jan 2029 | −0.009 | 1.67 | 740 (48) | −0.010 | 1.66 | 205 (13) |
| 1 | 1.52 | −0.034 | 1.68 | 178 (12) | −0.038 | 1.70 | 75 (4.9) | −0.039 | 1.73 | 60 (3.9) |

Note: See the note to Table D2. A finite long run shows the settled slope in points per year, with years of 2025 progress per year (15.3 points each) in parentheses.

Table D4: Delays from Freezing Inputs and the Halving Time that Stops an Explosion

| 𝜆 | Infinity | Constant elasticity 100 points | Halving time | Infinity | Rising elasticity, 𝑐 = 6 100 points | Halving time |
| --- | --- | --- | --- | --- | --- | --- |
|  | Panel A: 𝑠_𝐾 0 = 0.75 |  |  |  |  |  |
| 0.1 | 2 months | 1 month | 41 days | 1 month | 1 month | 32 days |
| 0.25 | 1.6 years | 5 months | 10 months | 4 months | 2 months | 4 months |
| 0.5 | – | 2.1 years | – | 1.0 year | 7 months | 13 months |
| 1 | – | 26.2 years | – | 5.0 years | 2.0 years | 9.1 years |
|  | Panel B: 𝑠_𝐾 0 = 0.50 |  |  |  |  |  |
| 0.1 | 1 month | 1 month | 38 days | 1 month | 1 month | 27 days |
| 0.25 | 9 months | 3 months | 7 months | 2 months | 1 month | 2 months |
| 0.5 | – | 1.2 years | – | 3 months | 2 months | 6 months |
| 1 | – | 11.9 years | – | 4 months | 4 months | 16 months |
|  | Panel C: 𝑠_𝐾 0 = 0.90 |  |  |  |  |  |
| 0.1 | 2 months | 1 month | 43 days | 2 months | 1 month | 38 days |
| 0.25 | 2.6 years | 6 months | 14 months | 10 months | 4 months | 7 months |
| 0.5 | – | 2.7 years | – | – | 1.5 years | – |
| 1 | – | 41.8 years | – | – | 12.6 years | – |

Note: Based on 𝜎 = 1.1 with a rising elasticity. “Infinity” is the delay in the date of infinity, and “100 points” is the delay in reaching an AECI 100 points above its level on 1 January 2027. “Halving time” is the longest halving time of compute and researchers at which the explosion stops, if both are first cut in half on 1 January 2027. A dash means that infinity is never reached, with or without the freeze.
