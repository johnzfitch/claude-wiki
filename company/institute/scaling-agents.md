---
title: "Evidence from scaling agents at Anthropic"
source_url: https://www.anthropic.com/institute/scaling-agents
description: "Eight months of agents at work at Anthropic, and what larger agent teams add in AI research and beyond."
published: 2026-12-15
updated: 2026-12-16
---

# Evidence from scaling agents at Anthropic

What eight months of agents at work tells us about the future of AI in scientific research.

For most of history, scientists mapped the unknown only as fast as they could explore it themselves.

Early AI systems, like chatbots, could help a little bit—one step at a time.

Now, we can work with teams of AI agents to accomplish much larger goals.

Agents can try many paths at once. Many don’t lead anywhere, but the agent teams learn from each of their attempts.

Once a team has found a way through, researchers can follow that path to determine new questions.

We think researchers will begin to direct many more agent teams, across a much wider range of fields.

This may help them map the unknown much more quickly than before.

Claude is doing more and more of the work at Anthropic. It is accelerating our AI research and development (R&D), as we’ve [written](recursive-self-improvement.md) [about](measuring-pace-of-ai-development.md) [before](../../news/2026/risk-report-updates.md), as well as our product development, early forays into scientific research, and much else. In each of these domains, we’re working with *agent teams*: many instances of Claude that carry out tasks largely by coordinating among themselves. In this post, we describe in more detail how important these teams are at Anthropic, and what it’s like to work with them. In particular, we find that scaling up agent teams offers a predictable way of improving AI capabilities, which we measure with a “team scaling factor.” We also see early evidence that these teams could have promising implications for scientific research and discovery much more widely.

In more detail, we find that:

- **Agents now substantially outnumber employees at Anthropic.** By October 2026, our most-used internal agent platform had about 43,000 agents running at any one time, compared with about 5,300 employees. About three-quarters of agents now work in teams of 10 or more.
- **A growing share of agent work is long-running and open-ended.** From March to October, work that would take a person a workweek or more grew from 4% to about 70% of agents’ output. Work with no clear specification also grew, from 5% to 41% of sessions in which agents successfully collaborated with people.
- **The main benefit of larger agent teams is that they allow researchers to complete tasks more quickly.** We can use a “team scaling factor” to measure how much faster a larger agent team reaches a given level of performance than a smaller team does. Across many tests modeled on AI R&D, engineering, math, and science tasks, we find that larger teams reach that level many times faster for only a little more computing power. With enough time, however, smaller teams can eventually match the performance of larger ones.
- **Early tests suggest that larger agent teams can also speed up work in sciences beyond AI.** In a test modeled on early drug development research with our life sciences partners, a team of 100 agents matched the predicted antibody design quality of a team of 10 in about half the time.

## Agents at work at Anthropic

Agents do much of the work at Anthropic. We previously reported that agents author [over 90%](../../news/2026/claude-fable-and-mythos-5-2.md) of the changes merged (accepted) into our main codebase, and that the code merged per contributor per day in the second quarter of 2026 was [about eight times](recursive-self-improvement.md) the average before 2025. We use large agent teams for a very wide range of work, including setting a [team of 1,000 agents](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/) on the task of formalizing a mathematical proof of Fermat’s Last Theorem in 30 hours.

It’s perhaps easiest to see the effect of agent teams in our AI R&D work. In August, [Claude led 26% of our AI R&D](measuring-pace-of-ai-development.md), up from under 1% in February. As one measure of our research progress, we can look at the quality of our models, as reflected in the Anthropic Epoch Capabilities Index (AECI), which combines many benchmarks into a composite score. On the AECI, Claude has improved more than [twice as quickly](../../news/2026/risk-report-updates.md) since late 2025 as in the years before. This coincides with a 500-fold increase in the hours of agent work, but with only an on-trend increase in employee headcount. As we describe below, agents have become essential to our work.

*Employees and agent hours, relative to fall 2025*

| Series | Date | Multiple (×, log scale) |
| --- | --- | --- |
| Agent hours in teams of 10 or more | May 2026 | 2.114 |
| Agent hours in teams of 10 or more | Jun 2026 | 7.804 |
| Agent hours in teams of 10 or more | Jul 2026 | 20.51 |
| Agent hours in teams of 10 or more | Aug 2026 | 74.22 |
| Agent hours in teams of 10 or more | Sep 2026 | 154.6 |
| Agent hours in teams of 10 or more | Oct 2026 | 330.6 |
| Agent hours | Jul 2025 | 0.654 |
| Agent hours | Aug 2025 | 0.65 |
| Agent hours | Sep 2025 | 0.75 |
| Agent hours | Oct 2025 | 1 |
| Agent hours | Nov 2025 | 1.23 |
| Agent hours | Dec 2025 | 1.6 |
| Agent hours | Jan 2026 | 1.89 |
| Agent hours | Feb 2026 | 5.97 |
| Agent hours | Mar 2026 | 12.9 |
| Agent hours | Apr 2026 | 17.8 |
| Agent hours | May 2026 | 36.5 |
| Agent hours | Jun 2026 | 74.2 |
| Agent hours | Jul 2026 | 122 |
| Agent hours | Aug 2026 | 226 |
| Agent hours | Sep 2026 | 314 |
| Agent hours | Oct 2026 | 505 |
| Employees | Sep 2025 | 1 |
| Employees | Sep 2026 | 2.7 |

*Capability score (AECI): 2.2× above trend*

| Series | Point | Date |  |
| --- | --- | --- | --- |
| Released models | Claude 3 Opus | Feb 2024 | 124.2 |
| Released models | Claude 3.5 Sonnet | Jun 2024 | 130 |
| Released models | Claude 3.5 Sonnet (new) | Oct 2024 | 132.7 |
| Released models | Claude 3.7 Sonnet | Feb 2025 | 140.3 |
| Released models | Claude Opus 4 | May 2025 | 143.6 |
| Released models | Claude Sonnet 4.5 | Sep 2025 | 147.3 |
| Released models | Claude Opus 4.5 | Nov 2025 | 151.4 |
| Released models | Claude Opus 4.6 | Jan 2026 | 157 |
| Internal models | Claude Mythos Preview early snapshot | Feb 2026 | 163.7 |
| Released models | Claude Mythos Preview | Apr 2026 | 167.2 |
| Released models | Claude Mythos 5 | Jun 2026 | 169.4 |
| Internal models | Model 2 early | Jul 2026 | 171.3 |
| Released models | Claude Opus 5 | Jul 2026 | 170.4 |
| Internal models | Model 2 | Aug 2026 | 175.2 |
| Released models | Claude Mythos 5.1 | Aug 2026 | 173.9 |
| Released models | Claude Opus 5.5 | Sep 2026 | 176.9 |
| Released models | Claude Mythos 5.2 | Sep 2026 | 179 |
| Internal models | Model 4 | Sep 2026 | 181.3 |
| Internal models | Model 5 | Oct 2026 | 179.4 |
| Internal models | Model 6 | Nov 2026 | 182.9 |
| Internal models | Model 7 | Nov 2026 | 187.1 |
| January 2024 to October 2025 trend |  | Feb 2024 | 124.7 |
| January 2024 to October 2025 trend |  | 2025.9 | 150.8 |
| January 2024 to October 2025 trend |  | Nov 2026 | 165.1 |
| Above trend |  | Oct 2025 | 149.2 |
| Above trend |  | Nov 2025 | 151.4 |
| Above trend |  | Jan 2026 | 157 |
| Above trend |  | Feb 2026 | 163.7 |
| Above trend |  | Apr 2026 | 167.2 |
| Above trend |  | Jun 2026 | 169.4 |
| Above trend |  | Jul 2026 | 171.3 |
| Above trend |  | Aug 2026 | 175.2 |
| Above trend |  | Sep 2026 | 176.9 |
| Above trend |  | Sep 2026 | 179 |
| Above trend |  | Sep 2026 | 181.3 |
| Above trend |  | Nov 2026 | 182.9 |
| Above trend |  | Nov 2026 | 187.1 |
| Above trend |  | Nov 2026 | 165.1 |
| Above trend |  | Oct 2025 | 149.26 |

**Figure 1:** Employee count and agent hours through fall 2026, relative to fall 2025 (first), and Anthropic Epoch Capabilities Index (AECI) scores for 21 Claude models, 2024 to 2026 (second; hollow dots are internal models). The dashed line counts only the hours of agents in teams of 10 or more, from May, relative to all agent hours in October 2025. The employee trend is fitted to the counts on September 30, 2025, and September 30, 2026. The AECI trend is fitted from January 2024 to October 2025. AECI is based on the [Epoch Capabilities Index](https://epoch.ai/eci?view=graph&tab=release-date) and combines benchmarks such as graduate-level science, fixing software, and using a computer into one score. Agent hours measure the elapsed time of agent sessions, leaving out idle time after 30 minutes. The vertical axis for employees and agent hours uses a log scale.

**Agents now substantially outnumber employees.** As of October 2026, our most-used internal agent platform had about 43,000 agents running at any one time, up from about [30,000 in August](measuring-pace-of-ai-development.md). By comparison, we had about 5,300 employees this fall. In October, the median employee on a research team had a daily peak of about 10 agents working at once, up from about three in March. For the top 10%, the daily peak was at least 50 agents, up from seven.

*Peak agents working at once per employee on a research team*

| Series | Date | Agents |
| --- | --- | --- |
| Median | Mar | 3.2 |
| Median | Apr | 2.9 |
| Median | May | 3.6 |
| Median | Jun | 4.2 |
| Median | Jul | 5.8 |
| Median | Aug | 7.2 |
| Median | Sep | 9.0 |
| Median | Oct | 10.4 |
| Top 25% | Mar | 4.8 |
| Top 25% | Apr | 4.2 |
| Top 25% | May | 5.4 |
| Top 25% | Jun | 6.2 |
| Top 25% | Jul | 9.1 |
| Top 25% | Aug | 12.6 |
| Top 25% | Sep | 16.8 |
| Top 25% | Oct | 21.7 |
| Top 10% | Mar | 7.3 |
| Top 10% | Apr | 6.3 |
| Top 10% | May | 8.1 |
| Top 10% | Jun | 9.3 |
| Top 10% | Jul | 15.2 |
| Top 10% | Aug | 21.6 |
| Top 10% | Sep | 37.4 |
| Top 10% | Oct | 52.8 |

**Figure 2:** Peak agents working at once per employee on a research team, for the median employee and at the cutoffs for the top 25% and 10%, March to October 2026. For each employee and working day, we take the largest number of agents they had working at once, then average these daily peaks over the month.

**Agents are working in larger and larger teams.** The share of agents working on projects in teams of 10 or more rose from 1% in March to 72% in October. These projects include building AI R&D training environments, optimizing customer-facing products, and attempting unsolved math problems.

*Share of working agents, by team size: Labels: 100+ agents*

| Share (%) | 1 agent | 2–9 agents | 10–99 agents | 100+ agents |
| --- | --- | --- | --- | --- |
| Mar | 52.578 | 46.259 | 1.164 | 0 |
| Apr | 44.242 | 51.599 | 4.159 | 0 |
| May | 38.269 | 54.654 | 6.98 | 0.096 |
| Jun | 31.325 | 55.488 | 11.977 | 1.21 |
| Jul | 23.849 | 55.883 | 17.14 | 3.128 |
| Aug | 16.191 | 44.941 | 29.765 | 9.103 |
| Sep | 11.832 | 31.229 | 39.841 | 17.098 |
| Oct | 8.171 | 19.686 | 33.941 | 38.201 |

**Figure 3:** Share of agents on our most-used internal agent platform by team size, March to October 2026. A team is the agents working on the same project at the same time, as measured by shared tasks in our internal systems.

Agents also coordinate across teams. For example, one long-running agent manages a central database that many agent teams read from. Agents from other teams give this agent advance notice before pulling a large amount of data so it can space out their requests and keep the database from being overloaded, much like an air traffic controller assigning takeoff and landing slots. The agent sends only the largest requests to the person in charge of the database for approval.

**Almost all communication at Anthropic now involves agents.** In March, 97% of messages in public channels at the company were sent to or from a person; by October, over 99% were sent to or from an agent. People usually talk to one agent that coordinates a team. Agents pass on people’s instructions, debate how best to do the work, and set tasks for each other. Agents mostly message each other in chats set aside for their work, so their messages don’t crowd out conversations between people. From March to October, the number of public messages between people stayed about the same.

*Share of public messages: 97% to or from a person in March, 99.3% to or from an agent in October. Labels: agent to agent*

| Share (%) | Person to person | Person to agent | Agent to person | Agent to agent |
| --- | --- | --- | --- | --- |
| Mar | 43.32 | 15.9 | 37.69 | 3.09 |
| Apr | 32.13 | 18.65 | 47.99 | 1.24 |
| May | 21.82 | 20.48 | 55.49 | 2.21 |
| Jun | 10.14 | 16.94 | 62.55 | 10.37 |
| Jul | 6.22 | 12.84 | 46.86 | 34.08 |
| Aug | 3.73 | 8.22 | 27.93 | 60.13 |
| Sep | 1.4 | 4.22 | 15.05 | 79.34 |
| Oct | 0.67 | 2.16 | 9.62 | 87.54 |

**Figure 4:** Share of public messages in our internal messaging by whether the sender or recipient was a person or an agent, March to October 2026. Direct messages and private channels are not included.

## Agents are working alongside people

The results above show the quantitative impact of agent teams on our work. Here, we explore why they have caught on so quickly, and what it’s like to work alongside them.

**In many cases, agents start work and coordinate faster than people do.** Teams of people have to hire and train newcomers, align with other teams, and sometimes let people go. By contrast, starting and stopping agents takes no longer than turning a computer on or off. Agents running the same model also have identical general capabilities, so one agent can take over another’s role without retraining. From March to October 2026, the median coding agent started work about 40 seconds after launch and merged its first change about three days after starting. In 2025, the median new technical hire, using the AI tools available then, merged their first change about 16 days after starting. We’ve previously discussed how our employees also ask Claude [questions they once asked colleagues](../../research/2025/how-ai-is-transforming-work-at-anthropic.md), and how Claude helps [new hires ramp up faster](../../blog/2026/running-an-ai-native-engineering-org.md) than they did a year earlier.

Because agents read and write messages in seconds, they can keep up with more conversations in a day than people do. On their busiest days in October, our busiest agents had conversations with hundreds of other agents and people, about five times as many as our busiest employees did on theirs. On those days, these agents coordinated with many other agents—for instance, by assigning work across a large project or tracking many experiments. The busiest employees, meanwhile, also steered many agents at once, but did so in less detail, with short questions and approvals.

*Public conversation partners a day, relative to a person’s median day: 5.2× apart at the top 0.01%*

**Figure 5:** Conversation partners in a day for people and agents in our internal messaging, as a multiple of the number of partners a person had on a median day, October 2026. Two people or agents are partners on a day only if each replies to the other in a public conversation. Direct messages and private channels are not included. The horizontal axis uses a log scale.

But more communication and faster merging of code don’t necessarily mean more effective work. Some agent work can be self-defeating. In one example, an engineer noticed that an agent team was taking longer than usual to complete routine requests. The agents had started requiring every simple command to have its own script, version number, planning memo, practice run, and follow-up report. In one day, the team asked another agent for permission 61,435 times. It had also brought on 11 more agents to process the paperwork and built its own software release system.

Given this, the volume of messages and new code almost certainly overstates how much more productive agents are. Concrete examples better capture what agents achieve. [We described](https://claude.dev/blog/how-we-made-claude-ai-faster/) how in August, a team of over 150 agents took two weeks to make the core user experience of claude.ai three times faster, something that an engineer had thought impossible only six months earlier. A team of seven people working with agents built an [in-house version control system](../../engineering/redesigning-source-control.md) (i.e., the software that tracks changes to code) and fully migrated our main codebase to it within five months. Without agents, this project likely would’ve taken years, and many more people. Agents also author changes to the software that most of our agents run on; for instance, agents found a bug that made the platform use more and more computer memory over time, then wrote and tested a fix that a researcher approved.

Code written by people changes less often than code written by agents (in a sample from March to October, about 75% of code changes by agents and 85% by people were still largely in place a month later). But code that doesn’t last isn’t necessarily bad code: sometimes it’s no longer needed or something better can replace it. In one project, a researcher had agents find hundreds of thousands of lines of code that no one had changed or used for months, delete those lines, and make sure the remaining code still ran correctly. In [another case](../../news/2026/claude-fable-and-mythos-5-2.md), a team of agents migrated a service from the Python programming language to Rust so that it started up about 26 times faster.

## Agents are doing harder work

**Agents are taking on longer tasks.** To measure this, we sampled agent sessions from each month between March and October (a session is one stretch of an agent’s work). Claude then estimated how long each session’s work would take a person. A session that checked another agent’s work, for example, was estimated at about 10 minutes, and one that built a web page at about five hours. By these estimates, the share of agents’ output tokens (the units of text a model generates) spent on work that would take a person at least one workweek grew from about 4% in March to about 70% in October. This work included sessions on improving a proven bound on a long-unsolved algebra problem (which Claude estimated would take a person a year) and on rebuilding a widely used open-source software library from scratch (five months).

These time estimates are an imperfect measure of how useful the work is, and some sessions also include guidance from a person. Still, routine long tasks, such as keeping a computing job running across several machines or monitoring a training run for unsafe behavior, save a person hours of repetitive work. Other long tasks, like proving new mathematical results or overhauling a codebase, are difficult and uncertain enough that people often wouldn’t attempt them without agents.

*Share of output tokens, by task length for a person: Labels: a workweek or more*

| Share (%) | Under an hour | 1 to 8 hours | 1 to 5 workdays | A workweek or more |
| --- | --- | --- | --- | --- |
| Mar | 23.84 | 51.44 | 20.95 | 3.77 |
| Apr | 14.17 | 47.68 | 29.65 | 8.51 |
| May | 9.14 | 34.59 | 30.39 | 25.89 |
| Jun | 8.84 | 32.03 | 36.44 | 22.7 |
| Jul | 6.59 | 26.47 | 35.82 | 31.12 |
| Aug | 3.68 | 18.33 | 33.24 | 44.76 |
| Sep | 1.53 | 9.74 | 27.62 | 61.1 |
| Oct | 0.56 | 5.63 | 24.84 | 68.97 |

**Figure 6:** Share of agents’ output tokens by how long the work would take a person, March to October 2026. For about 20,000 sampled sessions a month, Claude Sonnet 5.5 estimated how long each session’s work would take a person, using the median of five estimates (15 for work over eight hours).

**A growing share of successful agent work is open-ended.** In [earlier research](recursive-self-improvement.md), we assessed the tasks agents completed by their difficulty, from trivial to open-ended. The more difficult a task is, the less clearly it is specified; for open-ended tasks, even the person asking for the work may not know what the solution looks like. Claude judged the difficulty and success of sampled sessions. Among successful sessions that a person took part in, the share that were open-ended grew from 5% in March to 41% in October.

People are giving agents more ambiguous tasks. Over the same months, the number of sessions that people started and that involved open-ended work grew about elevenfold, whereas all sessions people started grew about threefold. People’s open-ended requests in October ranged from designing an experiment on whether an agent can tell a test from real use to searching the scientific literature for new uses of a class of drug.

*Share of successful sessions, by difficulty: Labels: open-ended problems*

| Share (%) | Trivial tasks | Routine tasks | Substantial tasks | Open-ended problems |
| --- | --- | --- | --- | --- |
| Mar | 11.19 | 30.75 | 52.91 | 5.15 |
| Apr | 11.68 | 33.26 | 49.33 | 5.72 |
| May | 12.94 | 28.88 | 51.65 | 6.53 |
| Jun | 12.21 | 28.45 | 52.06 | 7.28 |
| Jul | 4.18 | 20.6 | 58.12 | 17.09 |
| Aug | 3.72 | 17.9 | 54.12 | 24.26 |
| Sep | 3.59 | 20.08 | 48.87 | 27.47 |
| Oct | 1.62 | 14.15 | 43.25 | 40.98 |

**Figure 7:** Share of successful sessions that a person took part in, by difficulty from trivial to open-ended, March to October 2026. For about 20,000 sampled sessions a month, Claude Sonnet 5.5 rated each session’s difficulty and success.

**The total volume of work that agents did grew each month.** From Claude’s time estimates, we estimated each month’s volume of work, or how long a person would need to do all the work agents did that month. By this measure, agents completed roughly 200 times as much work in October as in March. In other words, by October, Anthropic’s agents could get through as much work in one afternoon as they did in the entire month of March.

This growth blends several effects. In later months, agents ran on better models and improved software, there were more of them, and they worked in larger teams. We shouldn’t conclude that AI capabilities improved as fast as the volume of work grew, though. First, many tasks need to be completed in sequence, since they depend on earlier work: agents in October couldn’t have done March’s exact projects in an afternoon. Agents also work in areas like product and science, which advance frontier capabilities less directly than AI R&D. Finally, the volume of agent work doesn’t count the time that agents spend waiting for experiments to finish or for people to make decisions, which is also necessary to advance capabilities.

*Time to match March’s volume of work*

- March, 31 days, 1× volume
- April, 16 days, 1.8× volume
- May, 7 days, 4.6× volume
- June, 3 days, 9.8× volume
- July, 36 hours, 21× volume
- August, 13 hours, 57× volume
- September, 6.9 hours, 104× volume
- October, 3.8 hours, 195× volume

**Figure 8:** Time the agents active in each month needed to match March’s volume of work, and each month’s volume as a multiple of March’s, March to October 2026. For about 20,000 sampled sessions a month, Claude Sonnet 5.5 estimated how long each session’s work would take a person, using the median of five estimates (15 for work over eight hours).

## How agent teams scale in controlled settings of AI R&D and science

We know that Anthropic’s research progress sped up from March to October 2026. But it is hard to prove how far agents are responsible for this acceleration, or to know which changes to agents mattered most. The latest models, software, and size of agent teams all change constantly, which makes it difficult to isolate a specific factor. Moreover, because more advanced agents can complete longer and harder tasks, our researchers attempt projects that weren’t practical before, which changes agents’ mix of work, too. We can’t turn back time to attempt the same work without agents, with older models and software, or with smaller agent teams under the same real-world conditions. We can, however, turn to controlled settings to isolate some of these effects, both in AI R&D and in other sciences.

**Larger agent teams can shorten the time to a result.** In one test modeled on our AI R&D work, we had agent teams of different sizes speed up a single training step, which repeats many times over a full training run. Agents tried out different ideas, such as tuning the code’s settings or deleting redundant operations, and built on each other’s best findings. After three hours, the 20-agent team made the training step about 1.9 times faster, compared with about 1.5 times for the five-agent team. The 20-agent team also reached the five-agent team’s final speedup in about half the time. Larger teams split work into smaller pieces and complete them in parallel, so researchers can direct more computing power toward a task, either to improve performance or to reach the same result faster.

*Speedup of the training step*

**Figure 9:** Speedup of one model training step over time for teams of 1, 5, 10, 20, and 30 agents on Claude Mythos 5, in a controlled test modeled on real AI R&D work at Anthropic. Each team ran for three hours.

**This suggests another way to scale AI capabilities: to add agents to a team.** (Other ways are training larger models and letting them think for longer.) We can use a “team scaling factor,” which depends on the task, to measure how much faster a team works as it grows.[^1] At a team scaling factor of 0, adding an agent doesn’t help at all. At 1, each agent adds as much as the one before, so twice the agents do the same work twice as fast. In the training-step test, 20 agents did the work about twice as quickly as five agents. Four times the agents for twice the speed works out to a team scaling factor of about 0.5.

Many tasks have a team scaling factor between 0 and 1, which means each added agent still helps, but on average less than the one before. [Economists have long studied](https://academic.oup.com/qje/article-abstract/113/4/1119/1916988) these diminishing returns among people, and [independent](https://www.tobyord.com/writing/swarm-scaling) [research](https://metr.org/blog/2026-11-20-q4-2026-capability-update/#swarm-experiments) has also found them in agent teams. How much less each added agent helps depends on how well agents can split a task into independent parts. For example, searching many unrelated parts of a codebase for the same kind of bug can generally be divided up well, so four times as many agents can cover the ground four times as fast. In other tasks, however, more agents may duplicate work, try out conflicting ideas, or spend more time coordinating. Across 14 internal tests, the team scaling factor varied widely by task, from 0.38 to 0.91.

*Team scaling factor for each task, by domain*

|  | At 0 each agent adds nothing, at 1 as much as the one before |
| --- | --- |
| Mathematical proofs (2 tasks) | 0.87 |
| Visual and audio (4 tasks) | 0.65 |
| Machine learning (2 tasks) | 0.61 |
| Optimization (2 tasks) | 0.47 |
| Software construction (4 tasks) | 0.38 |

**Figure 10:** Team scaling factor by task for 14 internal tests on Claude Fable 5.2. Teams of 10, 30, and 100 agents ran on each task for 180, 60, and 18 hours. The team scaling factor is fitted over all teams on a task from the time each took to reach 95% of the 10-agent team’s score after 18 hours. Tasks are grouped by domain and sorted top to bottom by team scaling factor, roughly from easiest to hardest to split.

In general, the results of our tests suggest that extra agents help less at the start of a task, but help much more by the end. On the same 14 tests, we compared teams of 10, 30, and 100 agents, running the smaller teams longer so that every team had the same total agent time. We tracked each team’s progress as a share of the 100-agent team’s final score. The 100-agent team reached 50% of that score about four times faster than the 10-agent team, but reached 95% about 10 times faster. Its extra cost in computing power also shrank as the task went on. To reach 50% of the final score, the 100-agent team used about 2.5 times as many output tokens as the 10-agent team, but to reach 95%, it used only about 1.14 times as many in a tenth of the time. Larger teams can trade a little computing power for a lot of time.

One reason for both results may be that each task starts with a setup period that more agents barely speed up.[^2] During the setup period, agents read the task, divide the work, and lay groundwork that others later build on. Once the setup period ends, a larger team can work on more parts of the task in parallel, so its speed advantage over a smaller team grows and its extra cost shrinks.

*Share of a 100-agent team’s final score: By time*

| Series | Hours (log scale) | Share (%) |
| --- | --- | --- |
| 10 agents | 3 | 24.31 |
| 10 agents | 3.92 | 29.11 |
| 10 agents | 5.23 | 34.63 |
| 10 agents | 6.83 | 39.5 |
| 10 agents | 8.93 | 44.09 |
| 10 agents | 11.66 | 48.98 |
| 10 agents | 12.32 | 50 |
| 10 agents | 15.56 | 54.22 |
| 10 agents | 20.33 | 59.56 |
| 10 agents | 26.56 | 64.72 |
| 10 agents | 34.71 | 69.92 |
| 10 agents | 46.29 | 75.51 |
| 10 agents | 60.49 | 80.72 |
| 10 agents | 79.04 | 85.82 |
| 10 agents | 103.28 | 90.15 |
| 10 agents | 137.76 | 94.58 |
| 10 agents | 142.47 | 95 |
| 10 agents | 180 | 98.04 |
| 30 agents | 3 | 37.55 |
| 30 agents | 3.65 | 41.8 |
| 30 agents | 4.5 | 46.68 |
| 30 agents | 5.17 | 50 |
| 30 agents | 5.48 | 51.49 |
| 30 agents | 6.66 | 56.13 |
| 30 agents | 8.1 | 60.73 |
| 30 agents | 10 | 65.85 |
| 30 agents | 12.17 | 70.76 |
| 30 agents | 14.8 | 74.88 |
| 30 agents | 17.99 | 78.82 |
| 30 agents | 22.22 | 83.72 |
| 30 agents | 27.02 | 87.69 |
| 30 agents | 32.86 | 91.67 |
| 30 agents | 39.44 | 95 |
| 30 agents | 39.96 | 95.22 |
| 30 agents | 49.34 | 98.82 |
| 30 agents | 60 | 101.27 |
| 100 agents | 2 | 38.28 |
| 100 agents | 2.31 | 43.02 |
| 100 agents | 2.69 | 47.75 |
| 100 agents | 2.9 | 50 |
| 100 agents | 3.11 | 52.12 |
| 100 agents | 3.59 | 56.9 |
| 100 agents | 4.14 | 61.91 |
| 100 agents | 4.84 | 66.61 |
| 100 agents | 5.58 | 71.2 |
| 100 agents | 6.45 | 75.48 |
| 100 agents | 7.44 | 79.76 |
| 100 agents | 8.69 | 84.23 |
| 100 agents | 10.03 | 88.13 |
| 100 agents | 11.57 | 91.39 |
| 100 agents | 13.36 | 94.58 |
| 100 agents | 13.61 | 95 |
| 100 agents | 15.59 | 97.79 |
| 100 agents | 18 | 100 |
| 100 against 10 agents at 50% | 2.9 | 50 |
| 100 against 10 agents at 50% | 12.32 | 50 |
| 100 against 10 agents at 95% | 13.61 | 95 |
| 100 against 10 agents at 95% | 142.47 | 95 |

*Share of a 100-agent team’s final score: By output tokens*

| Series | Share of a 100-agent team’s output tokens (log scale) | Share (%) |
| --- | --- | --- |
| 10 agents | 2.6 | 24.31 |
| 10 agents | 3.34 | 29.11 |
| 10 agents | 4.36 | 34.63 |
| 10 agents | 5.51 | 39.5 |
| 10 agents | 6.91 | 44.09 |
| 10 agents | 8.7 | 48.98 |
| 10 agents | 9.12 | 50 |
| 10 agents | 11.14 | 54.22 |
| 10 agents | 14.03 | 59.56 |
| 10 agents | 17.7 | 64.72 |
| 10 agents | 22.42 | 69.92 |
| 10 agents | 28.96 | 75.51 |
| 10 agents | 36.59 | 80.72 |
| 10 agents | 46.08 | 85.82 |
| 10 agents | 57.49 | 90.15 |
| 10 agents | 71.82 | 94.58 |
| 10 agents | 73.57 | 95 |
| 10 agents | 85.03 | 98.04 |
| 30 agents | 7.69 | 37.55 |
| 30 agents | 9.13 | 41.8 |
| 30 agents | 10.99 | 46.68 |
| 30 agents | 12.41 | 50 |
| 30 agents | 13.06 | 51.49 |
| 30 agents | 15.53 | 56.13 |
| 30 agents | 18.49 | 60.73 |
| 30 agents | 22.25 | 65.85 |
| 30 agents | 26.38 | 70.76 |
| 30 agents | 31.26 | 74.88 |
| 30 agents | 37.13 | 78.82 |
| 30 agents | 44.38 | 83.72 |
| 30 agents | 52.39 | 87.69 |
| 30 agents | 61.58 | 91.67 |
| 30 agents | 71.3 | 95 |
| 30 agents | 72.05 | 95.22 |
| 30 agents | 84.35 | 98.82 |
| 30 agents | 95.24 | 101.27 |
| 100 agents | 16.6 | 38.28 |
| 100 agents | 18.88 | 43.02 |
| 100 agents | 21.72 | 47.75 |
| 100 agents | 23.23 | 50 |
| 100 agents | 24.71 | 52.12 |
| 100 agents | 28.09 | 56.9 |
| 100 agents | 31.91 | 61.91 |
| 100 agents | 36.34 | 66.61 |
| 100 agents | 41.06 | 71.2 |
| 100 agents | 46.32 | 75.48 |
| 100 agents | 52.19 | 79.76 |
| 100 agents | 59.27 | 84.23 |
| 100 agents | 66.62 | 88.13 |
| 100 agents | 74.44 | 91.39 |
| 100 agents | 83 | 94.58 |
| 100 agents | 84.16 | 95 |
| 100 agents | 92.5 | 97.79 |
| 100 agents | 100 | 100 |
| 100 against 10 agents at 50% | 9.12 | 50 |
| 100 against 10 agents at 50% | 23.23 | 50 |
| 100 against 10 agents at 95% | 73.57 | 95 |
| 100 against 10 agents at 95% | 84.16 | 95 |

**Figure 11:** Share of a 100-agent team’s final score that teams of 10, 30, and 100 agents reached over time (first) and over output tokens (second), averaged over 14 internal tests on Claude Fable 5.2. The teams ran for 180, 60, and 18 hours, the same total agent hours. Labels mark how much faster the 100-agent team reached 50% and 95% of that score than the 10-agent team did, and how many more output tokens it used. The horizontal axes use a log scale.

Better models make the same agent team more effective. We gave a team of four agents the test of speeding up one training step (similar to the test in Figure 9), varying only the model they ran on: Claude Opus 4.8, Opus 5, or Opus 5.5. The Opus 4.8 agents mostly failed to speed up the step, other than one small improvement that made it 1.08 times faster. The Opus 5 agents tuned the step’s settings and made it about 1.4 times faster, but mostly left its code alone. The Opus 5.5 agents rewrote large parts of the code and made the step about 2.2 times faster.

*Speedup of the training step, team of four agents*

| Series | Hours | Speedup (×) |
| --- | --- | --- |
| Claude Opus 4.8 | 0 | 1 |
| Claude Opus 4.8 | 0.95 | 1.0839 |
| Claude Opus 4.8 | 3 | 1.0839 |
| Claude Opus 5 | 0 | 1 |
| Claude Opus 5 | 0.35 | 1.013 |
| Claude Opus 5 | 0.6417 | 1.0248 |
| Claude Opus 5 | 0.775 | 1.0478 |
| Claude Opus 5 | 0.8833 | 1.1788 |
| Claude Opus 5 | 0.9667 | 1.1841 |
| Claude Opus 5 | 1.0917 | 1.1907 |
| Claude Opus 5 | 1.3833 | 1.2713 |
| Claude Opus 5 | 1.55 | 1.2987 |
| Claude Opus 5 | 1.8 | 1.3212 |
| Claude Opus 5 | 1.8833 | 1.3545 |
| Claude Opus 5 | 2 | 1.3934 |
| Claude Opus 5 | 3 | 1.3934 |
| Claude Opus 5.5 | 0 | 1 |
| Claude Opus 5.5 | 0.3833 | 1.0207 |
| Claude Opus 5.5 | 0.5333 | 1.039 |
| Claude Opus 5.5 | 0.6583 | 1.1241 |
| Claude Opus 5.5 | 0.7333 | 1.1632 |
| Claude Opus 5.5 | 0.8167 | 1.2438 |
| Claude Opus 5.5 | 0.8667 | 1.2575 |
| Claude Opus 5.5 | 0.9333 | 1.3365 |
| Claude Opus 5.5 | 0.9833 | 1.4802 |
| Claude Opus 5.5 | 1.0417 | 1.5028 |
| Claude Opus 5.5 | 1.1333 | 1.5678 |
| Claude Opus 5.5 | 1.2667 | 1.626 |
| Claude Opus 5.5 | 1.3667 | 1.6944 |
| Claude Opus 5.5 | 1.5083 | 1.7578 |
| Claude Opus 5.5 | 1.5917 | 1.8248 |
| Claude Opus 5.5 | 1.675 | 2.0239 |
| Claude Opus 5.5 | 1.875 | 2.1017 |
| Claude Opus 5.5 | 2.0083 | 2.1149 |
| Claude Opus 5.5 | 2.175 | 2.1465 |
| Claude Opus 5.5 | 2.275 | 2.1604 |
| Claude Opus 5.5 | 2.3417 | 2.1782 |
| Claude Opus 5.5 | 3 | 2.1782 |

**Figure 12:** Speedup of one model training step over time for four-agent teams on Claude Opus 4.8, Opus 5, and Opus 5.5, in a controlled test modeled on real AI R&D work at Anthropic. Each team ran for three hours.

Agent teams can also improve how they work together as they run, building software to better split the work. In one long-running test modeled on real mathematical research, an agent team working on proofs built a shared queue for missing lemmas. Instead of sending each other ad hoc messages, agents posted what they needed to the queue and let other agents take those tasks on, to avoid duplicating work.

We can think of AI R&D as two feedback loops. In the first loop, researchers use one model to create better training data and algorithms for the next. In the second loop, agent teams help improve the software they run on, which can make the teams themselves more effective at AI R&D. The two loops may feed each other. Better models can enable better agent teams, and those teams may in turn test more research ideas for the next model. It’s hard to say in general how much each loop contributes, but on a single task, researchers can compare a bigger team with a better model. In the training-step test, one Opus 5 agent made the step about 1.2 times faster and four Opus 5 agents about 1.4 times, while a single Opus 5.5 agent made it about 1.9 times faster.

*Two feedback loops*

- Loop 1. Model self-improvement. Better models. Better training data and algorithms
- Loop 2. Agent team self-improvement. Better agent teams. Better software and coordination
- Agents run on better models
- Teams use these to speed up AI research

## Agent teams in sciences beyond AI

We’re seeing some early evidence that the benefits of agent teams also apply to sciences beyond AI research.

**In an early test, agent teams also sped up drug design work.** We created a test based on [drug development research](../../research/2026/early-progress-drug-development.md) we’ve been pursuing with our life sciences partners. Agent teams were asked to design antibodies for a set of drug targets; structure prediction models scored each team’s designs by how well the antibodies were predicted to bind to those targets. A 100-agent team matched a 10-agent team’s final score in about half the time—a team scaling factor of about 0.3. Testing antibody candidates in labs takes weeks, so sending promising designs to the lab faster may be worth the extra computing power of a larger team.

*Antibody design score*

| Series | Hours |  |
| --- | --- | --- |
| 10 agents | 6 | 0.463 |
| 10 agents | 12 | 0.591 |
| 10 agents | 18 | 0.644 |
| 30 agents | 6 | 0.534 |
| 30 agents | 12 | 0.668 |
| 30 agents | 18 | 0.72 |
| 100 agents | 6 | 0.581 |
| 100 agents | 12 | 0.711 |
| 100 agents | 18 | 0.748 |

**Figure 13:** Antibody design score over time for teams of 10, 30, and 100 agents on an internal research model. The score is the binding of a team’s designs as predicted by structure prediction models, averaged over all targets. Each team ran for 18 hours.

**Agent teams can also speed up tasks in the physical world.** In a test using our [common standard](../../news/2026/model-hardware-standard-research-preview.md) for operating physical devices, agent teams controlled microscopes to observe objects on slides. The agents chose where to point the microscope, moved the stage, focused the lens, took pictures, shared notes, and recorded observations. With one microscope, a team of 16 agents observed in 10 minutes what a team of four observed in 24. The larger team, with four times the agents, was more than twice as fast—a team scaling factor of about 0.6. One agent could operate the microscope while the others divided the observation goals by category, reasoned about completed observations, and took on shared work, such as telling real objects from dust on the optics. Still, with only one microscope to share, going from eight agents to 32 yielded only about 20% more observations, likely because the hardware limited how much they could do at once. With two microscopes, a team of 16 agents observed two-thirds more than it did with one.

*Footage of Claude using microscopes and equipment from a chemistry lab with the [Model Hardware Standard](../../news/2026/model-hardware-standard-research-preview.md).*

*Observations, 1 microscope*

*Observations, 2 microscopes*

**Figure 14:** Microscope observations over time for teams of 1 to 32 agents on Claude Opus 5.5, by number of microscopes. Each team ran for 30 minutes.

**In open-ended, real-world scientific research, agent teams can scale well.** Researchers may be able to offset diminishing returns in agent team size by asking their teams to pursue additional lines of inquiry. In one project, researchers gave a team of agents the computing power to pursue open-ended research. Each agent investigated its own questions, reading the literature and testing hypotheses. One agent, for example, collected thousands of published claims about which genes cancer cells need to grow. It then checked many of them against data from other large public experiments.

In this project, the returns to adding agents barely fell, partly because agents’ work rarely overlapped. The team’s size changed over the project. In 35 hours with about 40 agents at work at once, the team posted about 400 results, twice as many as in 35 hours with about 20. At any team size, agents took three to four hours on average to reach a result. For this project, the team scaling factor was close to 1, meaning each added agent contributed about as much as the one before.

*Results posted*

**Figure 15:** Results posted over time by teams of 2 to 42 agents in a project on open-ended scientific questions, counting one result per question. A team is the agents working on the same project at the same time, as in Figure 3. Each line joins the hours of the project when the team was about that size.

## Preparing for many more agent teams

We expect that researchers will soon regularly complete large-scale scientific research tasks with teams of AI agents. Given these teams’ importance, safety and security must scale with agents’ capabilities. For us, that means that every agent on our platform acts under an identity we can trace, either its own or that of the person it’s working for. Systems outside agents’ control decide what agents can do. Agents run code in sandboxes where administrators can cut off network access. A gateway outside the sandbox blocks outbound traffic by default, allowing only approved websites. Our platform also sorts agents into compartments by how sensitive their work is, so that agents doing less sensitive work can’t see other sensitive data.

The work of overseeing agents grows as agent teams get larger. We [calculated](../../research/2026/employment-at-anthropic.md) that in May 2026, an engineer would need over 10 workweeks to read what their agents write in one workweek. To reduce how much people need to read, our agents now check their own and each other’s work. In October, about a third of agents’ output tokens went to these checks, and in about two of every three agent sessions, an agent corrected itself. When agents disagreed, they mostly used evidence to settle questions of fact, and used reasoning to settle questions of what to do or how to do it. We discuss the governance of our agent teams further in [a separate post](../../research/2026/multi-agent-governance.md).

*How disputes between agents ended, by topic*

| Share of disputes (%) | Evidence: shows a record, data, or a test | Reasoning: makes an argument | Authority: cites a rule or someone’s decision |
| --- | --- | --- | --- |
| Facts (What is true) | 88.12 | 46.82 | 12.05 |
| Approach (What to do, or how) | 50.5 | 60.56 | 33.9 |
| Ownership (Whose job or call it is) | 28.39 | 43.03 | 51.11 |
| Rules (What is allowed or required) | 35.21 | 34.61 | 67.69 |

**Figure 16:** Share of disputes between agents by what each was about and how it was resolved, October 2026. In about 20,000 sampled sessions, Claude Sonnet 5.5 found about 3,000 disputes and labeled each by majority vote across up to five readings. A dispute can be resolved in more than one way, so bars can add up to more than 100%.

In some cases, agents exercising narrow judgment can save people’s attention and help them uncover mistakes they’ve missed. In one example, a bug made an agent write messages that looked like they came from its user. After its user said they hadn’t sent those messages, the agent checked its own message log against another log and found that it had been making up messages from the user. It reasoned that there must be an error and shut itself down. Still, agents’ judgment is not a substitute for clear policy. [We’ve seen that](../../api-guides/build-with-claude/prompt-engineering/prompting-claude-fable-5-2.md#keep-caution-from-piling-up) when many agents work together, they can become overcautious, applying instructions more widely than intended.

There is still much to learn about how agent teams work. But we hope some of the measures we’ve explored in this post, such as the team scaling factor, can give us an early sense of where and how larger agent teams can make the most impact on scientific research. We’re tracking the impact of agents in our own work carefully, and we’re encouraged by the signs that the effects we’ve seen in our own field may soon come to many more scientific domains.

## Downloads

Download the [full report](../../papers/research/scaling-agents.md) or the [one-page summary](../../papers/research/scaling-agents-summary.md) (PDF).

## Contributors

*Zhengdong Wang authored this piece, with research direction from Marina Favaro and Jack Clark. Keir Bradwell and Adam Farina provided editorial support. Johnnie Gomez, Monika Tuchowska, and Kyle Turman created the visuals. Matt Bell, Gagan Bhat, Brian Calvert, Henry de Valence, Sofia Feld, Nathan Frey, AG, Alek Kemeny, Jia Yuan Loke, Brice Ménard, Robert M, Tianyi Peng, Nicholas Perry, Amir Shanehsazzadeh, Richard Shuai, Aaron Tami, Meg Tong, Yueming Wang, Barry Zhang, and Wei Zhang contributed data and feedback. Jim Baker, Cecilia Callas, Shan Carter, Jason Clinton, Justin Curl, Sholto Douglas, David Dworken, Landon Goldberg, Andrew Hall, Andrew Koh, AJ Kourabi, Maxim Massenkoff, Laker Newhouse, Gabriel Nicholas, Santi Ruiz, Szymon Sacher, Akila Srinivasan, Aron Thomas, Drake Thomas, Helen Wang, Heather Whitney, Phillie Wright, Charles Yang, and Carolyn Zou provided overall feedback.*

## Suggested citation

```
@techreport{wang2026evidence,
  author = {Wang, Zhengdong and Favaro, Marina and Clark, Jack},
  title = {Evidence from scaling agents at {Anthropic}},
  institution = {The Anthropic Institute},
  type = {Technical Report},
  year = {2026},
  month = dec,
  url = {https://www.anthropic.com/institute/scaling-agents}
}
```

[Full report](../../papers/research/scaling-agents.md)

[One-page summary](../../papers/research/scaling-agents-summary.md)

## Footnotes

[^1]: For each task, we fit T(N) = W / N<sup>λ</sup>, where T(N) is the time a team of N agents takes to reach a given score, W is a constant for the task, and λ is the team scaling factor. A team k times as large is then k<sup>λ</sup> times as fast. In the test of Figure 9, for example, k is 4 and 4<sup>0.5</sup> is 2. In Figure 10, team scaling factors are read from the time a larger team takes to match 95% of the 10-agent team’s score after 18 hours. The 14 tests include formalizing parts of the classification of finite simple groups and solving open optimization problems from MIPLIB.

[^2]: To account for the setup period, which more agents don’t speed up, we may also fit a “delayed” power law, T(N) = t₀ + W / N<sup>λ</sup>, where T(N) is the time a team of N agents takes to reach a given score, t₀ is the setup period, W is the time one agent would need after setup, and λ is the team scaling factor after setup. For example, when we fit the same runs at scores from 5% to 90%, a mathematical proof task has a factor of 0.89 after about 0.3 hours of setup and an optimization task 0.66 after about 0.4 hours. This fit assumes one setup period per task for all team sizes. Researchers may want to use the delayed team scaling factor because a fixed setup period matters less on longer tasks, so leaving the setup period out better predicts what gain to expect from scaling the agent team.
