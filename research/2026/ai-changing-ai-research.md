---
title: "How AI is changing AI research"
source_url: https://www.anthropic.com/research/ai-changing-ai-research
description: "We share new data on how research work is changing at Anthropic. Humans increasingly act as managers of AI agents, and no area of our research is fully automated."
published: 2026-12-21
updated: 2026-12-22
---

# How AI is changing AI research

We’re sharing an update on how AI is changing AI research at Anthropic. It builds on some of the metrics we’ve reported in our previous posts about [recursive self-improvement](../../company/institute/recursive-self-improvement.md) and the [pace of AI development](../../company/institute/measuring-pace-of-ai-development.md), and includes new data that offers a more complete picture of our work.

As AI plays an increasing role in its own development, it’s critical for the public and for policymakers to understand how AI research is changing. We were glad to see OpenAI share [similar reports](https://openai.com/index/research-acceleration-jagged-frontier/) recently of its internal AI usage, and we encourage more public reporting from other developers.

Our main findings are:[^1]

1. The median Anthropic researcher now spends about 100 times more on AI agents than they did in January, as measured by our API prices. Spending has grown fastest among the heaviest users: a researcher at the 90th percentile now spends 11 times as much as the median, up from four to five times in the first half of the year.
2. Humans increasingly act as managers of AI agents. In much of our AI research and development (R&D), a human now gives high-level direction and supervises while AI carries out most of the work, or what we call Automation Level 4 (AL4). The extent of this shift varies widely by type of task: in October, about 75% of analysis and building tasks—like writing code or interpreting experiments—were conducted at AL4 or above, compared with only 14% of deciding tasks, like choosing what to work on next. No area of our research is being done fully autonomously.
3. Almost every measure of research activity has grown, too. Code output per contributor reached about 150 times the 2021–2024 average in November, researchers on core training teams launched about six times as many training runs as in 2025, and evidence of work in internal channels suggests that several times as much work was completed per person in October as in January. Although we’re unsure exactly how much this is speeding up the rate of AI capability increases, it suggests that bottlenecks in the research process may be easing.
4. Humans still decide whether most agent work is used in production, and they step in when agents get stuck, although they delegate more decisions and intervene less often than they did in January. Staff are also spending a smaller share of their time on work with straightforward objectives, like making software run faster, and more on work where the goals are “fuzzy.” Fuzzy work is far less automated. In October, 78% of the most clearly defined work was at AL4 or above, but only 14% of the fuzziest.
5. Risk mitigation, such as model safety research, tends to be less automated than model development, in part because its goals are fuzzier. Whereas staff time on model development grew 37% from January to October, time spent on risk mitigation nearly tripled, with most of that increase coming from security, misuse safeguards, and agent monitoring. (These numbers also predate our [recent decision](../../papers/policy/risk-reports/ai-rnd-risk-2026-12.md) to move over 100 more staff to safety and security work.)

In all, our data suggests that AI is speeding up our research. As models improve, automation could accelerate it faster still, even with humans still directing much of the work. This is one of the reasons we’re taking steps to pace the development of our own models, as we described in our recent [AI R&D Risk Update](../../papers/policy/risk-reports/ai-rnd-risk-2026-12.md). This includes delaying our next major pretraining run[^2], which we’re doing primarily to strengthen model-weight security and make progress on alignment, as well as shifting more staff to safety and security work. Most of our analysis of humans’ work ends in October, so it only partly reflects this shift. Ultimately, our aim is to keep AI from improving itself faster than humans can understand and control it.

## The median researcher’s spend on AI agents grew about 100 times in 2026

Figure 1 shows AI agent usage for the median and 90th-percentile researcher on our Research, Safety, and Inference teams, measured at API list prices rather than our own cost. Usage spans Claude Code, Cowork, and our internal agents, and is averaged over the previous 28 calendar days.

Since January, the median researcher’s spend has grown about 100 times (Figure 1). Some of our internal models don’t have a list price, so we make simple assumptions like using the price of the closest public models. Depending on those assumptions, growth ranged from about 60 times to 350 times, and dollar amounts moved by a factor of two or more (Appendix E). Spend has fluctuated with the price and popularity of different models, but underlying use rose steadily for most of the year.

*[Image: Log-scale line chart of daily agent spend per researcher at API list prices in 2026. From January to November, the median rises from $197 to $23,000 and the 90th percentile rises from $839 to $252,000.]*

**Figure 1:** **Daily spend on AI agents per researcher.** API-equivalent spend per researcher per day at list prices, averaged over 28 days, through November 22. Dashed lines show researchers’ individual use; solid lines add their portion of agents used in common among teams. Methods are in Appendix E.

### Usage is concentrated in power users

Among researchers, agent spend is increasingly concentrated in a small group of “power users.” In the first half of the year, the 90th-percentile researcher spent about four to five times as much as the median researcher. The gap began to widen in early August, reaching 11 times the median by late November (Figure 2).

*[Image: Line chart of agent spend as a multiple of the median, February to November 2026. The 90th percentile holds at about four to five times the median until August, then climbs to end at 11 times. The 75th percentile ends at 3.4 times and the 25th at 0.3 times.]*

**Figure 2:** **Agent spend by researcher percentile.** Spend at the 25th, 75th, and 90th percentiles, as a multiple of the median, using 28-day averages. Methods are in Appendix E.

## Humans are increasingly acting as managers of agents, and no area is fully automated

The Anthropic R&D Automation Index, first introduced in [Measurements for understanding the pace of AI development inside frontier labs](../../company/institute/measuring-pace-of-ai-development.md), sorts AI R&D into 542 workstreams. It rates each on six levels [defined by Epoch AI](https://epochai.substack.com/p/toward-an-onet-for-ai-r-and-d), from no AI involvement (AL0) to fully automated (AL5). At AL3, AI collaborates with humans under close direction. At AL4, humans act as managers while AIs drive the task to completion. While we’ve previously referred to this level as “AI leads,” we find this shortening glosses over the role of human oversight that is present in the [full definition by Epoch](https://epochai.substack.com/p/toward-an-onet-for-ai-r-and-d):

> “Leads, completing most of the task end to end from a high-level ask; human supervises, course-corrects, and approves outputs.”

By contrast, AL5 is defined as “Autonomous, end-to-end with little or no human involvement.”

By late November, the share of AI R&D work at AL4 had risen to about half, up from under 1% in February and 26% in August (Figure 3), with humans increasingly acting as managers.

*[Image: Stacked bar chart of the share of AI R&D work at each Automation Level, weekly from August 2025 to November 2026. The share at AL4 or above rises from near zero in early 2026 to 51%. No work is shown at AL5.]*

**Figure 3:** **The Anthropic R&D Automation Index.** Each bar shows the share of work across 542 AI R&D workstreams at each of six Automation Levels, from AL0 (no AI involvement) to AL5 (fully automated). The black line is the share at AL4 or above, with 90% confidence intervals. See our [previous post](../../company/institute/measuring-pace-of-ai-development.md) for more details on methodology.

Our use of coding agents is a good illustration of what work at AL4 looks like. We previously [reported](../../company/institute/recursive-self-improvement.md) that in May 2026, Claude was authoring more than 80% of the code merged into our codebase. At the time, this often happened via turn-by-turn collaboration with humans. Today, most of our code is written by our internal agents, with humans acting more like managers, often directing several agents at once. This matches the move from AL3 to AL4. Almost all merged changes are now authored by these agents.

*[Image: Line chart of the daily share of merged changes authored by internal agents, rising from 0% in February 2026 to 96.4% on November 30.]*

**Figure 4:** **Share of merged changes authored by our internal agents.** Daily share of changes merged into our main codebase. Methods are in Appendix E.

No workstream has yet reached AL5. The Automation Index counts a workstream as AL5 only when fully autonomous work is the norm there. For example, if humans set up a standing job for an agent but still step in regularly to review work or revisit its goals, the work isn’t fully autonomous, since humans are still needed. Whether a workstream counts as fully autonomous partly reflects how finely we divide the work: the Automation Index’s workstreams are broad, so an automated system designed by humans may cover only part of a workstream, or it may lie across multiple workstreams where humans still hold authority. At the level of individual tasks, we do see some work at AL5, which we discuss later in this post.

### Measuring automation from work traces

To see which kinds of work AI is taking on, we created a new, expanded dataset that builds on the methodology of our [Automation Index](../../company/institute/measuring-pace-of-ai-development.md) and covers the whole company. Both draw on “work traces,” which are the records that humans and agents leave in internal communication channels and documents. Where transcripts show what agents work on, work traces also capture the work that happens outside AI tools, such as discussion among humans, where a piece of work came from, and what it affected.

The dataset is built in stages: we sample staff work each week, group it into workstreams, gather evidence on how each one gets done, and rate it against fixed criteria for each automation level (Appendix D). We rely on Claude agents and classifiers to carry out the data collection and rating. For the Automation Index, which used broadly the same methodology, Claude agreed with staff ratings about as often as staff agreed with each other. We haven’t yet calibrated the numbers in this analysis, and our estimates should be treated as approximate. We believe the dataset covers most of our AI R&D work, though it misses some private channels. For this post, we leave out teams such as sales, policy, finance, and legal.[^3]

We looked at two different metrics:

- A **workstream** is an ongoing line of work, such as maintaining an evaluation suite.
- A **unit of work** is one typical job within a workstream, such as fixing one broken evaluation.

We sampled about 200 employees each week. We sorted what they worked on into 5,597 workstreams, then rated how automated each workstream was at four time points: January, April, July, and October 2026. We also closely followed a sample of each workstream’s individual units of work from start to finish, noting, for example, what work was done by agents and where humans stepped in. We weighted workstreams by the total time humans spent on them from January to October, held fixed across months. Automation levels in this dataset aren’t directly comparable with Figure 3, which covered an overlapping but differently defined scope of work.

Unless stated otherwise, we report specifically on AI R&D work, including training models, building tools and infrastructure, serving models, and safety research and evaluation. This spans about 2,200 workstreams. For full definitions on how we defined scope, see Appendix B.

### Automation by R&D task type

To see which parts of research are most automated, we broke AI R&D work down by type using a taxonomy from [Epoch AI’s O\*NET for AI R&D](https://epochai.substack.com/p/toward-an-onet-for-ai-r-and-d), which lists 62 tasks in six types: deciding, designing, building, running, analyzing, and communicating. Per their taxonomy, a task is one step within our units of work, such as launching a run or reviewing code. For each traced unit of work, we identified what tasks it includes and rated the level of automation.[^4]

*[Image: Two charts. On the left, the share of tasks at AL4 or above rises from January to October, reaching 78% for Analyze, 74% for Build, 70% for Communicate, 64% for Run, 32% for Design, and 14% for Decide. On the right, example tasks in October range from 93% for monitoring runs to 5% for setting team direction.]*

**Figure 5:** **Automation level by type of R&D task.** (left) Share of tasks at AL4 or above, across all tasks of each type. (right) Selected examples, split by automation level. We only see tasks that leave a record in internal channels, and values for single tasks are rough. Task names are shortened from [Epoch AI’s O\*NET for AI R&D](https://epochai.substack.com/p/toward-an-onet-for-ai-r-and-d). Methods are in Appendix E.

Automation varied widely across task types. In October, 78% of Analyze tasks were at AL4 or above, followed by Build (74%), Communicate (70%), Run (64%), Design (32%), and Decide (14%). Individual tasks can reach higher levels of automation earlier than whole workstreams, since a workstream includes many tasks, some slower to automate than others.

Our task-level analysis also reveals some individual tasks being done at AL5, or without a person involved. These tend to be routine steps within a larger unit of work, such as monitoring runs, fixing common failures, and posting status updates.

Tasks don’t need to be fully automated, however, for AI to speed up research. For example, most of our work on writing kernels (the low-level code that runs on AI chips) is now at AL4. Agents propose and test speedups, while humans still ultimately decide what ships. In one case, an internal model sped up one of our most heavily optimized kernels in under a day. Claude can also build reinforcement learning environments from only a short brief. One researcher built a system in which Claude created a large number of candidate environments over three weeks. After human review, we ended up selecting about 2% of them for a production training run. Although cases like these are still a small share of total research, they matter more than raw figures suggest. Because we weight work by how much time humans spend, not by how much it contributes to AI progress, our averages may understate large gains that come from a few areas.

AI plays a smaller role in coming up with ideas. Twenty-three percent of “Have the core idea” tasks were at AL4 or above (Figure 5), though this covers a wide variety of day-to-day ideation work, and the core insights behind the vast majority of our research advances still come from humans. Still, we are seeing early signs that Claude can find good ideas autonomously, though humans are still needed to review, refine, and integrate them into production.

## Volume of research activity is growing

As AI carries out more of the work, the volume of work has grown too. Although more research activity doesn’t necessarily suggest faster progress, we believe it’s indicative of how AI use is changing the research process in ways likely to speed up progress. For our estimates of how quickly capabilities are advancing and how much AI contributes, see our [December AI R&D Risk Update](../../papers/policy/risk-reports/ai-rnd-risk-2026-12.md).

We observe that growth narrows like a funnel from one end of the research process to the other. From January to October, the median researcher’s spend grew about 100 times, whereas lines of code per contributor grew about 30 times on average, and completed work per person grew about nine times. This is a familiar pattern: speeding up one part of a process sometimes moves the bottleneck somewhere else. Although agents can now write code more quickly, code is only one input to research, and as we show in the next section, much of the work still depends on humans.

### System telemetry shows more code and more runs

Our code output has grown rapidly as Claude has taken over most of its writing. This November, lines of code changed per contributor reached about 150 times the Anthropic average between 2021 and 2024.

Researchers on core training teams also launched about six times as many training runs per week as they averaged across 2025. At the 90th percentile, the increase was nearly 30-fold.

*[Image: Two log-scale line charts. Lines of code per contributor reach 146 times the 2021–2024 baseline by late 2026. Training runs per researcher reach six times the 2025 baseline at the mean, eight times at the median, and 28 times at the 90th percentile.]*

**Figure 6:** **Lines of code per contributor and training runs per researcher.** (left) Average lines added and deleted per active contributor per day, as a multiple of the 2021–2024 average. (right) Training runs launched per active researcher on core training teams per week, as a multiple of the 2025 average. Both use a log scale. Methods are in Appendix E.

### Work traces show more completed work

Code changes and training runs are logged automatically, but most workstreams have no system record of their output, so we estimated volume by looking at work traces in internal channels. Agents sometimes start work that no one ends up using, so we count a unit of work as completed only if it was finished and used, and a person either asked for it, worked on it, or approved it.

By this measure, output per person in the median AI R&D workstream grew about nine times from January to October (Figure 7). This is a noisier signal than more verifiable metrics like code changes or training runs, but is a helpful complement, as it covers the types of work our systems don’t log automatically, such as analyses and operations.

*[Image: Three histograms of AI R&D workstreams by completed work per person, as a multiple of January. The median is three times in April, five times in July, and nine times in October, with a wide spread in each month.]*

**Figure 7:** **Growth in completed work per person since January.** Each panel shows how AI R&D workstreams are spread by growth since January, on a log scale. It covers the roughly 1,100 workstreams that had completed work in both January and that month. Each workstream rests on a few traced units, so the tails are partly noise. Some work became much more visible to us over the year, so in some cases the baseline might be underestimated. Methods are in Appendix E.

Output per person rose throughout the year, but it varied widely. By October, the middle half of workstreams had grown between about three and 25 times.

To check whether these estimates are in the right range, we looked at two types of work that appear in both work traces and system logs, software and model experiments, so we could compare the two measurement methods. From January to October, work traces showed growth of about 11 times for software and eight times for model experiments. Our system logs showed about 16 times for merged code changes per author and four times for training runs per researcher. These measures count different things in different ways, so we wouldn’t expect them to match precisely. And some of the growth in our estimates likely also reflects that more of our work leaves a trace now than it did in January. But although the exact multiples are uncertain, both sources indicate that output has grown several times over.

## Humans direct at a high level and are shifting away from the crispest work

Even as AI takes on more of our research, it rarely operates alone or without direction. To understand how work is shifting, we looked at where humans are most likely to step in and how they spend their time.

### Agents have the remit for most work, but humans still start, steer, and hold authority

To complete a unit of work entirely autonomously, an agent needs six ingredients: the *initiative* to see the work that needs doing, the *remit* to take it on, *access* to the relevant systems, the *context* to understand the problem, the *capability* to do the work well, and the *authority* to make release decisions (full definitions are in Appendix E). For January, April, July, and October, we traced about five units of work per workstream from start to end and marked where a person stepped in to supply one of the six ingredients above. Within each workstream, we counted agents as “having an ingredient” if no person stepped in on at least four of the five units.

*[Image: Six line charts of the share of workstreams where agents have each ingredient for automation. All rise from January to October, reaching 26% for initiative, 96% for remit, 66% for access, 29% for context, 42% for capability, and 19% for authority.]*

**Figure 8:** **Six ingredients for automation.** Each panel shows the share of AI R&D workstreams, weighted by staff time, where the agent routinely has that ingredient without a person stepping in (in at least 4 of 5 sampled units), with 90% intervals. Methods are in Appendix E.

Across ingredients, agents need less human assistance than they did in January, but how much they still need varies widely from one ingredient to the next. The most dramatic growth was in remit, which agents had in about 10% of workstreams in January and 96% by October. Access also grew from near zero to 66%. Agents less often had capability (42% of workstreams) or context (29%). The lowest growth was in initiative to start the work (26%) and the authority to ship it (19%). In other words, even at AL4, few workstreams are hands-off: humans usually still step in and decide what ships. Capability still remains a constraint on automation, whereas gaps in access and authority often reflect choices we make rather than limitations of the model.

Although agents rarely have all six ingredients, where they do, it is on scattered individual units rather than whole workstreams. In October, about 14% of units ran from start to end without a person stepping in, usually under a broad, low-stakes request, such as posting a status report. However, about 3% of units with all six ingredients (and 0.4% of all units total) were high-stakes, such as changes that affected a production system or training run.

Although some individual units of work are fully autonomous, that isn’t yet the norm in any of the Automation Index’s 542 workstreams, which is why it records no work at AL5. Full autonomy also tends to cluster in particular work configurations; the same kind of work may be largely hands-off in one channel and quite hands-on in another, which may reflect uneven adoption.

Tracing units and looking at the six ingredients helps us to see in more detail how work is changing before workstreams reach AL5. We are exploring finer levels between AL4 and AL5, for example, to mark the point where agents can do the work without help while humans still decide what to work on and what to ship.

### Automation starts with work where the goals are clear

The increase in automated AI R&D work naturally raises the concern that humans are handing control over to AI, but the stakes depend heavily on the kind of work being automated. Some work, like making software faster, is “crisp”: the goal is clear, and AI’s job is deciding the best way to reach it. Other work, like setting a research agenda, is “fuzzy.” People who agree on the facts could still disagree about the goal, so whoever does the work also helps decide what we value.

To see where automation is happening, we ranked AI R&D workstreams from crisp to fuzzy. Claude compared a few workstreams at a time, over many rounds, and we combined the results into a single ranking (Appendix E).

*[Image: Two charts of five groups of work, from most crisp to most fuzzy. On the left, the share at AL4 or above in October is 78%, 72%, 63%, 45%, and 14%. On the right, from January–February to September–October, the crispest group falls from 24% to 13% of staff time while the fuzziest rises from 19% to 25%.]*

**Figure 9:** **How AI and humans divide crisp and fuzzy work.** About 2,200 AI R&D workstreams, ranked from crisp to fuzzy using repeated model comparisons and split into five groups with equal numbers of workstreams, with examples of each. (left) Share of work in each group at AL4 or above, with 90% sampling intervals of up to ±7 percentage points. (right) Share of staff time, estimated from the weekly samples, with intervals of up to ±2 points.

So far, automation is most concentrated in crisp work (Figure 9). In October, 78% of the crispest quintile of work and 14% of the fuzziest were at AL4 or above. Over the year, the share of staff time in the crispest quintile of workstreams fell to 13% from 24%, whereas the share in the fuzziest quintile rose to 25% from 19%, all of it since July. This pattern is consistent with humans keeping control of goals, although it may also reflect what models can’t yet do, and automation has begun to rise in fuzzy work too.

## Risk mitigation work is less automated, and we’re shifting more humans into it

As AI speeds up model development, the work of reducing the risks of more powerful models needs to keep pace. To understand how and whether our levels of automation differ between the two, it’s not enough to count the humans on each team, as many roles involve both types of work. In addition, some capabilities teams have pivoted entirely to safety work for extended periods, especially in recent months.

To estimate how staff time is allocated, we sorted their work by its main aim into eight areas and combined them into two groups.

- **Model development** is work that can speed up AI R&D itself: core training, agent harnesses, research tools, and training infrastructure.
- **Risk mitigation** is work aimed at assessing or reducing harm: model safety research and evaluation, agent monitoring and containment, misuse safeguards, security, and societal preparedness.

Other work, such as serving models to customers, building products, and running the company, is in neither group. Teams outside our scope, such as policy and legal, also do risk mitigation work that isn’t counted here.

There is no single correct way to divide this work, and many roles serve to both improve models and make them safer. For example, we considered training a model to be more honest as risk mitigation, though it also makes the model more useful. Likewise, we categorized fixing RL training environments that permit reward hacking as model development, though this work is also crucial for safety. Ultimately, we chose sides for the purpose of this analysis, but the same data can be split in other ways. See Appendix B for full definitions.

*[Image: Flow diagram linking staff time in six parts of the organization to eight areas of work, grouped into model development and risk mitigation. Research flows mostly to core training, and Engineering mostly to training infrastructure and security. Research, Engineering, Safety, and Security each contribute to both groups.]*

**Figure 10:** **From the org chart to the aim of the work, September and October 2026.** Widths are shares of the time spent on the eight areas together, and flows under 0.5% of that total are not drawn. Time that teams spend on other work is not shown, so the bars on the left do not reflect team size. Methods are in Appendix E.

### Risk mitigation tends to be less automated than model development

In October, 58% of model development work and 37% of risk mitigation work were at AL4 or above (Figure 11). Automation varies widely within each group, and these numbers depend significantly on what we count as within the scope of each group. For example, since we focus our analysis on technical work, this leaves out other areas like AI policy that are very important for risk mitigation.

Much of the difference is explained by risk mitigation having fuzzier goals. When we compared equally fuzzy work, most of the difference disappeared (Appendix C).

We want risk mitigation to keep pace with model development, and a widening gap in automation could make that harder. But automation levels alone don’t tell us how quickly either is progressing, and in some safety work, we keep humans involved by design.

*[Image: Line chart of the share of work at AL4 or above. Both groups start near zero in January. By October, model development reaches 58% and risk mitigation reaches 37%.]*

**Figure 11:** **Share of work at AL4 or above.** Shaded bands show how the values would change if work in private spaces, which our dataset doesn’t cover, were three months ahead or behind in automation. See Appendix B for definitions of the two groups.

### Staff time has grown fastest in risk mitigation

From January to October, staff time spent on risk mitigation nearly tripled (up 191%), whereas time on model development grew by 37%. Within risk mitigation, growth was uneven, from about four times for security and for agent monitoring and containment down to about two times for model safety research and evaluation, which includes alignment, interpretability, and safety testing. Security was the largest source of added time, followed by agent monitoring and safeguards. These estimates count humans’ time only, not the work of agents, and reflect both reallocation of existing effort and new hiring.

Although risk mitigation work is disproportionately fuzzy and there has been a general shift in staff time away from crisp work (Figure 9), fuzziness doesn’t account for the whole shift: time on risk mitigation grew faster than time on model development even among equally fuzzy work (Appendix C). The shift to risk mitigation work is consistent with our moving technical staff from model development teams to security, alignment, and safeguards projects, as described in our [December AI R&D Risk Update](../../papers/policy/risk-reports/ai-rnd-risk-2026-12.md). Those moves are still underway, and our data ends in October, so we expect them to be more visible in future updates.

*[Image: Two stacked bar charts of staff time by area of work. From January–February to September–October, time on model development grows 37% and time on risk mitigation grows 191%, with security the largest source of added time.]*

**Figure 12:** **Staff time by area of work.** Estimated from the weekly samples. Both panels share one scale that starts at zero. Growth compares September–October with January–February, and bar totals have 90% sampling intervals of about ±7%.

## Conclusion

AI research is continuing to evolve. Until recently, humans made all of the decisions in the R&D process because only humans had sufficient context, perspective, and judgment to do the work well. AI has rapidly developed many of those capabilities over the past year. As some workstreams, particularly those with clearly defined problems, become more automated, our employees are shifting toward working on fuzzier problems, where goals may be less clear and automation remains low.

We’re committed to ensuring humans remain in control of AI development. Humans will continue to set the direction of research and decide how much authority to give agents; much work will still require human approval. As AI takes on more of our day-to-day tasks, we also need ways to oversee it that don’t rely on humans reading every line of code. One approach we’re investing in is *formal verification*, in which humans review a short specification of what a program must do and AI writes the code, along with a machine-checked proof that the code meets the specification. We plan to share more on this work in the coming months.

But even with humans in control, the nature of AI R&D will inevitably continue to change, and safety work needs to keep pace with model development. Giving that type of work time to keep up is one reason we’ve advocated for pacing frontier AI development. We’ve recently committed to an experimental trial period before we apply new frontier models to capabilities research. We’re also reallocating resources toward the problem. Total staff time on risk mitigation, including new hires, nearly tripled from January to October, mostly in security, safeguards, and agent monitoring, while time on model development grew 37%. Since then and during the writing of this report, we’ve been moving [more technical staff](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) to risk mitigation, and we plan to share more on that shift in future updates. Voluntary steps like these aren’t enough on their own, which is why we support regulation of frontier AI companies, including risk assessments, testing and auditing, embedded evaluators, a speed limit on recursive self-improvement, and pacing the frontier.

There’s no single metric that can show how close AI is to being able to build its own successor. Broad measures like ours show how research is changing, but progress can speed up sharply from a few areas, even while humans remain in the loop. These measures aren’t a recommended reporting standard—oversight would need common methods and independent verification. We plan to keep improving these measurements and to share more over time, and we hope other labs will do the same.

## Appendix A: Agents complete longer tasks on their own

Another way to measure agent autonomy is to look at how long agents can work without a human stepping in. Here, we measure this for single units of work instead of entire workstreams.

We grouped units of AI R&D work by how long they would take a human to complete without help from AI. Among units where an agent had the remit to do the work, we then measured what share of those units were finished without a human supplying access, context, or judgment. A human might still have asked for the work to be done or approved it.

*[Image: Two charts of units of work by how long a person would take, from under one hour to over 32 hours. On top, autonomous completion is lower for longer work but higher in October than in January at every length, rising from about 20% to about 50% for work of two to four hours. Below, most units fall between two and 16 hours.]*

**Figure A1:** **Autonomous completion of AI R&D units, by how long a person would take.** (top) Share of units at each length that agents completed autonomously, with 90% intervals. (bottom) Share of each month’s units at each length.

Over the course of the year, the share of units of work completed autonomously by AI rose in each time bracket above (Figure A1). For units that would typically take a human two to four hours to complete, it rose from about 20% to about 50%. OpenAI [reported a similar rise](https://openai.com/index/research-acceleration-jagged-frontier/) in its research: its agents autonomously completed an estimated 46% of tasks of this length in October, up from 23% in March. However, the two figures aren’t directly comparable, since we trace whole units of work rather than tasks in coding sessions, count a unit as human-assisted if a researcher supplied access or context, and use a different AI model to estimate how long a human would spend on the work.

To estimate this, we used a Claude model prompted with the wording from [OpenAI’s published analysis](https://openai.com/index/research-acceleration-jagged-frontier/), adapted lightly to suit the units of work we’re rating (rather than transcripts).

These results are useful for tracking progress since hours of work are easy to relate to—but they should be interpreted carefully. They’re hard to compare with benchmarks like [METR’s task-completion time horizon](https://metr.org/time-horizons/), since a unit in our analysis counts as “not autonomous” if a person supplies access or unwritten context, which benchmarks usually provide up front.

Benchmarks also test agents on a fixed and well-curated set of tasks, whereas our results come from a messy and continuously changing mix of work. This means that we don’t know the practical ceiling of performance for this work (many units of work that were started may be impossible to complete without more human involvement). Also, changes in autonomous completion may reflect changes in the mix of work rather than just capability.

These time estimates also depend on how we define units. A unit is a workstream’s most common repeatable output, with a clear start and end—for instance, the answer to a question, a merged code change, or a writeup for an experiment. The median unit would take a person about a workday to complete. Larger efforts are split across many units, so our data doesn’t capture very long stretches of autonomous work.

## Appendix B: Definitions of work areas

We label each item of work in a human’s sampled week (Appendix D, step 1) by the item’s main aim, regardless of which team does the work. Planning, managing, and reviewing are labeled by the work they concern, as are tools built mainly for one area.

Some work serves to both improve models and make them safer, and we had to choose a side. For example, we count the work of closing loopholes that let models cheat automated checks as core training, and alignment training and interpretability as risk mitigation. A workstream can mix areas, so it counts as AI R&D if most of the time people spend on it falls in the areas marked “Yes” below.

| Area | What it covers | Part of AI R&D? |
| --- | --- | --- |
| **Model development** | *Work that can speed up AI R&D itself* |  |
| Core training | Pretraining and post-training, including data, training runs, and capability evaluations | Yes |
| Harnesses and research tools | Improving how agents work, and tools for running and analyzing experiments | Yes |
| Training infrastructure | The compute, serving, and developer systems that research runs on, including those shared with production | Yes |
| **Risk mitigation** | *Work aimed at assessing or reducing harm* |  |
| Model safety research and evaluation | Understanding, shaping, and testing model behavior, including alignment research, interpretability, safety training, safety and dangerous-capability evaluations, system cards, and risk reports | Yes |
| Agent monitoring and containment | Detecting misbehavior by models and agents, and limiting what they can do | No |
| Misuse safeguards | Preventing, detecting, and responding to misuse by users, including fraud and abuse | No |
| Security | Protecting our systems, models, and data, including privacy and compliance work | No |
| Societal preparedness | Research and governance work on AI’s risks and effects. Work on public policy isn’t included in this analysis. | No |
| **Other work** |  |  |
| Production serving | Serving models to customers | Yes |
| Other technical work | Data centers, hardware, and infrastructure used only by products | No |
| Product, business, and applied science | Product, go-to-market, and operations work, and applying models to other fields | No |

**Table 1:** Areas of work by main aim. Most of the post covers the five areas marked as AI R&D. The last section compares the eight areas in the first two groups.

## Appendix C: Fuzziness explains most of the difference in automation but not the shift in where staff spend their time

Risk mitigation is disproportionately fuzzy. Twenty-six percent of the time spent on it is in the fuzziest fifth of work, compared with 12% for model development (Figure A2, left).

This difference mostly explains why risk mitigation is less automated. Fuzzier work is less automated in both groups, and comparing equally fuzzy work shrinks the overall gap from 21 percentage points to about six (Figure A2, middle).

Fuzziness alone doesn’t account for why staff are spending more time on risk mitigation. At every level of fuzziness, that time grew faster than time on model development (Figure A2, right). The shift away from crisp work is separate: within model development, time on the crispest work stayed roughly flat while fuzzier work grew.

*[Image: Three charts comparing model development and risk mitigation, from most crisp to most fuzzy work. On the left, 26% of risk mitigation time is in the fuzziest fifth, compared with 12% for model development. In the middle, the share at AL4 or above falls from 83% to 8% for model development and from 73% to 9% for risk mitigation. On the right, staff time grew faster for risk mitigation at every level of fuzziness.]*

**Figure A2:** **Automation and staff time, by how fuzzy the work is.** (left) Share of each group’s time in September and October. (middle) Share of work at AL4 or above in October. (right) Growth in time from January–February to September–October, with 90% intervals. Workstreams across the company are ranked from crisp to fuzzy and split into fifths. These differ from those in Figure 9, which covers AI R&D only. Time on risk mitigation (green) grew faster than time on model development (purple) at every level of fuzziness.

## Appendix D: Dataset construction and limitations

Figures 5, 7–12, A1, and A2 use one dataset, which we build in four steps.

### How we build the dataset

1. **Sample staff time.** Each week, we select about 200 employees at random. Agents search team channels and shared documents for what each person worked on and list it as separate items. The agents are configured with appropriate access for the scope of work we defined, but don’t read private conversations. We call one employee’s work in one week a “person-week.” Every person-week counts equally, and we divide it evenly among the items listed for it. For example, if an employee worked on four items in a week, each item counts as one-quarter of that person-week. Then, for each two-month period, we adjust the weights so that each organization within the company counts in proportion to its headcount.
2. **Group items into workstreams.** A model sorts the items (separate pieces of work) into a tree, starting with broad branches and narrowing down to individual workstreams. Each workstream has one subject and one repeatable unit of work with a clear start and end. The tree is fixed across our analyses.
3. **Rate each workstream.** For each workstream and month, an agent gathers evidence from that month, and a separate model rates the typical instance of the work from AL0 to AL5 (based on the scale in [Epoch AI’s O\*NET for AI R&D](https://epochai.substack.com/p/toward-an-onet-for-ai-r-and-d)). Unless a caption says otherwise, workstreams with no evidence in a month are left out of that month.
4. **Sample and trace units.** To analyze how individual units of work get done, we also trace a random sample of work within each workstream in more detail. We start by reading each month’s threads across all the channels our agents can access (sampling the largest channels at known rates), extracting each new piece of work, and filing it under the workstream it fits. Then, we select units at random from each workstream, and an agent investigates each unit from start to end, until we have up to five units per workstream that have ended. When estimating automation, we adjust for volume so that a few very busy agent channels don’t dominate a workstream’s results.

### Uncertainty and limitations

The 90% intervals in our figures come from resampling workstreams or person-weeks, so they cover sampling noise but not labeling error. We haven’t validated this dataset’s labels against human raters.

Because we sample open internal channels, we miss work done in private channels, direct messages, and some restricted channels. The restricted channels we miss accounted for at most about 6% of our internal agents’ tokens in any month we rate. Lighter analyses of the two largest of these suggest that including them would move our automation results by about three percentage points or less. We also miss the portions of agent work that are internal to the agent harness, and in-person work that is not recorded.

Because workstreams come from what humans worked on, one might expect us to miss work that agents now do on their own. This is a limited concern: our samples start when almost no work was at AL4, and we don’t change how much each workstream counts over time, so a workstream stays in the dataset after humans step away from it. We would miss only new kinds of work that agents did on their own from the start, but we don’t expect this to be substantial, since workstreams today typically have a human involved, at least around the edges.

## Appendix E: Methods by figure

This appendix describes how we compute each metric. Metrics marked † use the work-trace dataset in Appendix D.

| Metric | How we compute it |
| --- | --- |
| **Usage** |  |
| API-equivalent spend per researcher per day (Figures 1 and 2) | We follow OpenAI’s method where we can. For each day, we average each researcher’s API-equivalent spend over the previous 28 calendar days, then take percentiles across researchers. Researchers are employees in our Research, Safety, and Inference organizations, defined by reporting line.<br>We price usage at what a customer would pay for it through the API. Internal or prerelease models are mapped to the price of their nearest production counterpart, and prices follow list price changes. These mappings involve judgment calls, such as how to price a configuration that had no public price at the time or whether an unreleased model’s price falls when list prices do. Growth is measured relative to the 28 days ending January 31.<br>We count Claude Code, Cowork, Claude in Slack, and our internal agents, but not personal assistants or direct API use. Unlike OpenAI, we include noninteractive use, and we split agents shared in a channel among the humans who use agents there, in proportion to each person’s own agent use in that channel over the whole period. |
| **Automation** |  |
| Automation Index (Figure 3) | Each bar is a weekly estimate covering the previous 30 days, weighted by staff time in July 2026. A statistical model smooths the ratings. The Automation Index doesn’t cover some restricted research groups. In our dataset, re-rating the most affected workstreams with that work visible moved the October share at AL4 by about one percentage point. |
| Merged changes authored by our internal agents (Figure 4) | The total excludes changes by rule-based bots that aren’t AI agents. |
| Automation by task type (Figure 5) † | A model lists up to five of Epoch AI’s tasks that each unit includes or depends on, and rates each from AL0 to AL5. Results that a person supplied ready-made count as AL0. Within a task, units are weighted by staff time, and each of the six task types is shown as a simple average of its tasks. |
| Length and autonomy (Figure A1) † | A model rewrites each unit as a short description that doesn’t say who did the work. In a separate step, a model uses that description to estimate how long the work would take a skilled professional who wasn’t using AI. |
| **Volume** |  |
| Lines of code per contributor (Figure 6) | A 28-day average that includes tests and changes written by agents. A contributor is anyone who committed code in the previous 12 months, and each change is capped at the 99th percentile of size. Merged changes per author, quoted in the text, are monthly counts across our code repositories. |
| Training runs per researcher (Figure 6) | A four-week average of pretraining and post-training runs that we estimate took at least one training step, for researchers on a fixed list of core training teams. The mean is capped at 100 runs per researcher per day. |
| Completed work per person (Figure 7) † | Units started, estimated from the sampling rates, times the share of traced units that were finished and used, and that a person asked for, worked on, or approved. “Used” means that someone else merged, approved, or acted on the result. Growth is output divided by January’s, then by growth in staff time on these workstreams overall. |
| **How humans and agents divide the work** |  |
| Ingredients for automation (Figure 8) † | The ingredients are defined below. When a person did a unit themselves, the agent counts as lacking access, context, capability, and authority as well as remit, so much of the early rise in these ingredients reflects agents being given the work at all. Workstreams with fewer than five ended units are left out. |
| Crisp and fuzzy work (Figures 9 and A2) † | A model repeatedly orders small sets of workstreams from fuzzy to crisp (prompt below), first selected at random and then from near neighbors. The model sees each workstream’s place in our map of work, its purpose, and a one-line definition of its unit of work. These descriptions don’t say who or what does the work. We fit one score per workstream to these orderings (a Bradley–Terry model). As a check, we re-ranked a subset of workstreams using only task descriptions from January and February, when almost no work was at AL4, and we found the same pattern. The ranking might still reflect the model’s own expectations about what AI can do. |
| Areas of work (Figures 10–12) † | A model labels each sampled item with one area from Appendix B, without seeing the person’s organization. For Figure 11, each item takes the automation level of its workstream. |

### Types of R&D tasks

Figure 5 uses the six types in [Epoch AI’s O\*NET for AI R&D](https://epochai.substack.com/p/toward-an-onet-for-ai-r-and-d), reproduced here for convenience.

| Type | What it covers | Example task |
| --- | --- | --- |
| **Decide** | what to work on, what to continue, where to allocate | Pick the next experiment to run from the queue of designed candidates |
| **Design** | research ideas and engineering specs | Have the core conceptual idea for the approach (a new training method, RL recipe, interp method, or architecture idea) |
| **Build** | code and datasets | Write research code: implement a specific algorithm, attention variant, or training method in the codebase, including integration with the existing training framework |
| **Run** | training/eval runs, hardware, serving | Monitor for issues as the run progresses (loss spikes, silent correctness bugs, divergence, reward hacking) |
| **Analyze** | experiments, models, deployment, external work | Analyze user feedback and complaints (read flagged content from thumbs-down, support tickets, and user reports to understand user-perceived failures) |
| **Communicate** | findings, feedback, status, decisions | Post regular status updates |

### Ingredients for automation

For each unit, we ask whether the agent had:

- **Initiative** – Did the agent notice the need and initiate the work itself, including under a person’s broader request?
- **Remit** – Does the agent have the remit to work on the unit?
- **Access** – Can the agent reach the relevant systems and data?
- **Context** – Does the agent have enough context about people’s plans and preferences, and how this interacts with other things?
- **Capability** – Does the agent have enough intelligence and judgment to perform the task correctly, assuming it has all the earlier ingredients?
- **Authority** – Does the agent have the authority to proceed and release without a person’s approval?

### Prompt for crisp and fuzzy work

```
You compare workstreams at an AI company. A workstream is a recurring kind of work, given as its place in the company's map of work, its purpose, and what one unit of that work looks like.
Order them by how fuzzy or crisp the work is.

CRISP work has a goal that is already fixed and uncontested. The only question is how best to reach it, and it is clear what a better result looks like. With enough facts, skill, or experiments, everyone would agree on the answer. Examples: fixing a failing build, making code run faster.

FUZZY work involves deciding what the goal should be, or how to trade one good against another. Well-informed people who agree on all the facts could still disagree, because they value different things, such as whose interests count, what risk is acceptable, or what counts as a good result. Examples: setting a research agenda, deciding how a model should behave when values conflict.

Every workstream has a mix. Judge the decisions made in this work, not decisions made elsewhere that it serves. Work that is hard, or that has many possible designs, can still be crisp.

Do not rank by importance, difficulty, how sensitive the topic sounds, seniority, or who or what does the work.
Reply with one line only: the item numbers from MOST fuzzy to MOST crisp, separated by spaces. Include every item once. No ties.
```

## Acknowledgments

### Contributors

Jun Shern Chan, Francesco Mosconi

### Acknowledgments

Jun Shern Chan and Francesco Mosconi led this work with colleagues at Anthropic. Charles Yang provided direction. Jake Eaton provided editorial support, and Adam Farina led communications. Brian Calvert, Ellie Lan, Jake Marcus, and Rachel Wonnacott contributed data and examples. Sujay Jayakar provided input on the discussion of formal verification. Monika Tuchowska created the figures, and Ryan Carl created the cover art, with coordination from Kim Withee. Jim Baker, Arthur Conmy, Milo Cress, Danny Hernandez, Vilas Jagannath, Holden Karnofsky, Dave Orr, Ethan Perez, Sara Price, Szymon Sacher, Akila Srinivasan, John Welsh, and Heather Whitney provided feedback.

## Footnotes

[^1]: We report on several indicators of progress. Some run through late November or early December, and others end in October. Taken together, they present an accurate picture of the current situation, and we note in the text where we think recent changes may not be entirely reflected in the data yet.

[^2]: We have not paused smaller-scale R&D, subfrontier or experimental pretraining runs, or post-training of existing base models.

[^3]: The spaces we miss accounted for at most about 6% of internal agents’ tokens in any month we rate. This check is imperfect, since it leaves out other tools and work done without agents, but it suggests we are not missing large areas of AI R&D.

[^4]: About three quarters of our identified work matched one of the 62 subcategories in [Epoch’s taxonomy](https://epochai.substack.com/p/toward-an-onet-for-ai-r-and-d). The rest, which include work like maintaining engineering platforms, are left out of Figure 5, but including them would not change the overall pattern.
