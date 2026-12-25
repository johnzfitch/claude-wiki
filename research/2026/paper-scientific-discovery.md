---
title: "AI for scientific discovery: How researchers use Claude (working paper)"
source_url: https://www.anthropic.com/research/working-papers/2026-05/ai-for-scientific-discovery-how-researchers-use-claude.md
description: "Artificial intelligence is reshaping scientific discovery. This paper studies how scientists use AI, drawing on 207,000 research sessions on Claude and Claude Code analyzed with privacy-preserving methods and supplemented with a survey of 528 scientists. We document heterogeneity in Claude usage across research fields and tasks: relative to the number of researchers, Claude is used more in the…"
published: 2026-12-01
---

# AI for scientific discovery: How researchers use Claude

Johannes Hermle$^{*,a}$, Benjamin Jones$^{*,a,b}$, Lukas Althoff$^{*,c}$, Ryan Heller$^{a}$, Thomas Lyttelton$^{d}$, Carolyn Stein$^{a,e}$, Nathan Wilmers$^{a,f}$, Maxim Massenkoff$^{a}$, Peter McCrory$^{a}$

December 16, 2026

## Abstract

Artificial intelligence is reshaping scientific discovery.
This paper studies how scientists use AI, drawing on 207,000 research sessions on Claude and Claude Code analyzed with privacy-preserving methods and supplemented with a survey of 528 scientists.
We document heterogeneity in Claude usage across research fields and tasks: relative to the number of researchers, Claude is used more in the formal sciences, such as computer science, mathematics, and statistics, and less in health and lab-based physical sciences.
Across tasks, scientists use Claude more for data analysis and writing, while they use it less to generate ideas and gather data.
To explain the variation in usage, we build a new measure of how well AI can theoretically perform each research task and find that scientists’ Claude usage follows estimated performance closely: the 20% of tasks that AI performs best receive two to four times as much usage as researchers’ time on them predicts.
Likewise, Claude usage is higher for tasks that are more suitable to improvements through reinforcement learning, less physical and interpersonal, and subject to fewer restrictions on AI use.
Finally, we develop a simple model to assess AI’s potential to accelerate scientific discovery.
The acceleration potential is highest in computer science and statistics, while fields like chemistry and biology have lower acceleration potential as physical work remains a bottleneck.
In our survey of researchers who actively use AI, about 40% expect AI models to carry out full research projects on their own by 2030.

*JEL Codes:* O31, O33, O40, I23, J23

$^{*}$Main authors.

$^{a}$Anthropic. $^{b}$Northwestern. $^{c}$Stanford. $^{d}$University of Kentucky. $^{e}$UC Berkeley. $^{f}$MIT.

Anthropic Institute Working Paper No. 2026-05.
An earlier version of this paper was released as a research brief at https://www.anthropic.com/research/how-researchers-use-claude.
We thank Cristian Alamos, Bailey Bova, Tom Chivers, Lauren Cottrell, Eleanor Dorfman, Adam Farina, Deep Ganguli, Rebecca Hiscott, Chad Jones, Anneke Jong, Aisling Keenan, Anton Korinek, Eva Lyubich, Paruul Maheshwary, Miles McCain, Teddy McGuire, Ankur Rathi, Santi Ruiz, Szymon Sacher, David Saunders, Monika Tuchowska, Nick Turner, Heather Whitney, Kim Withee, and Jack Clark.
The researcher survey was approved by MIT’s Committee on the Use of Humans as Experimental Subjects (COUHES), protocol #2607002095.
The views expressed in this paper are those of the authors and do not necessarily represent the views of Anthropic or The Anthropic Institute.

## 1. Introduction

Science has been described as an “endless frontier” (Bush, 1945).
But how fast we explore that frontier has historically been limited by a scarce resource: the time and talent of human researchers.
Artificial intelligence could ease that limit by amplifying what researchers can do, transforming both the process of discovery and the pace of exploration (Wang et al., 2023; Amodei, 2024).
Few applications of AI could matter more for human welfare.
Given the highly cognitive nature of research compared with most sectors of the economy, AI’s effects may be particularly large and early in this domain.

Recent examples show AI playing a growing role in scientific discovery.
In structural biology, AlphaFold predicted the three-dimensional shapes of over 200 million proteins (Jumper et al., 2021; Varadi et al., 2024), and its creators shared the 2024 Nobel Prize in Chemistry.
In materials science, GNoME predicted 380,000 stable new crystals (Merchant et al., 2023).
In mathematics, researchers have used AI systems to help resolve decades-old Erdős problems, produce a potential proof for a Millennium Prize problem, and make progress on other major problems, from open conjectures to verifying landmark proofs (Anthropic, 2026a,b; OpenAI, 2026a,b; Tsoukalas et al., 2026).

In this paper, we use privacy-preserving infrastructure to study the scientific use of Claude, Claude Code, and Claude Science.
Most scientific progress involves many specialized, interlinked research tasks, which can vary substantially across fields.
How much AI accelerates scientific discovery depends not only on AI’s capabilities, but also on how it is adopted across these tasks.
We document how usage varies across fields and tasks, identify what explains these usage patterns, and incorporate these findings into a model of the ideas production function to evaluate scenarios for how AI could accelerate research.

First, we document scientists’ use of Claude by field and research task.
Relative to their number of researchers, formal sciences such as computer science, mathematics, and statistics use Claude more heavily, while health and lab-based physical sciences use it less.
Across research tasks, scientists use Claude more for analyzing data and writing, and less for gathering data or generating ideas and hypotheses.
This is consistent with self-reported AI use from an accompanying survey of scientists.
Researchers’ use of Claude Science—an AI tool specialized for scientific use—is more demanding than that on Claude and Claude Code, with tasks taking up almost twice as many human hours without AI, and performed with higher AI autonomy.

Second, to understand these differences, we develop a measure of theoretical AI capability.
Claude use is higher in tasks and fields that score higher on this measure.
These also tend to be more cognitive in nature and better suited to reinforcement learning, in which AI learns from feedback on repeated attempts.
In short, scientists appear to use AI where it works best.

Third, to translate these task-level findings into aggregate estimates of acceleration, we incorporate them into a task-based ideas production function (extending Jones, 2026) and evaluate scenarios of AI capabilities.
With current capabilities, research output in some fields could as much as double, primarily from task-level augmentation.
Researchers in our survey expect much greater capabilities to come.
In a hypothetical future scenario where AI fully automates all non-physical work, highly cognitive fields such as computer science or statistics could see up to a 15-fold increase in output.
Because the fields with the largest potential for acceleration include those that produce AI itself, these gains could create an additional feedback loop, in which faster AI research produces more capable AI, which in turn could further accelerate research.

While faster scientific discovery could bring substantial benefits to humanity, AI-driven research also carries risks and uncertainties.
Less human oversight could lead to the pursuit of dangerous or unethical research.
AI could also reshape researchers’ careers, making research work more or less rewarding, and alter the sense of purpose associated with the human pursuit of knowledge.

Our work provides insight into the speed of discovery in the era of AI and the nature of emerging bottlenecks.
New ideas drive long-run economic growth, but finding new ideas has historically been limited by the availability of human ingenuity and research effort (Romer, 1990; Jones, 1995).
Over time, ideas may become harder to find, and accumulating knowledge may require longer training, larger research teams, and increasing specialization (Wuchty et al., 2007; Jones, 2009; Bloom et al., 2020).
AI may be able to accelerate discovery (Amodei, 2024), though bottlenecks may limit the translation of acceleration in some tasks to aggregate gains (Baumol, 1967; Kremer, 1993; Jones, 2011; Aghion et al., 2019; Trammell and Korinek, 2023; Korinek and Suh, 2024; Jones, 2026).

Our evidence on how general-purpose AI tools reshape scientific discovery complements work on special-purpose tools, such as AlphaFold and GNoME.
Special-purpose tools help resolve narrow but impactful bottlenecks within specific fields, predicting protein structures or proposing stable crystals (Hill and Stein, 2026; Merchant et al., 2023).
In contrast, general-purpose tools help with a large variety of cognitive tasks across the research process.
Our analysis of Claude Science provides additional evidence on the impact of connecting general- and special-purpose tools and databases.
Specifically, we see that scientists’ use of AI becomes more demanding, autonomous, and ideation-oriented, helping reconcile limited ideation on general-purpose interfaces with evidence that LLMs can propose novel hypotheses (Ludwig and Mullainathan, 2024; Si et al., 2024).
Moreover, unlike output-based studies that infer AI adoption from published papers (Kobak et al., 2025; Liang et al., 2025; Hao et al., 2026), observing scientists’ AI use directly captures in more detail how scientists deploy these tools across tasks.

Finally, this paper contributes to early evidence on how scientists use AI.
Combined with analyses from Google (Codreanu et al., 2026) and OpenAI (Liao et al., 2026), it becomes clear that scientists across disciplines use AI for a large variety of tasks, especially for data analysis and writing, but physical and regulatory bottlenecks can limit AI’s acceleration potential.

## 2. Data and Measurement

To measure how scientists use Claude while protecting the details of their work, we use privacy-preserving infrastructure to analyze the scientific use of Claude on consumer plans.
A language model, used here as a “classifier,” reads each session transcript and labels it with a fixed set of categories, such as the field and the research task it involves, according to a predefined taxonomy (SciNet taxonomy; Alamos and Althoff, 2026).
The resulting labels, such as “chemistry” or “data cleaning,” are the only information from these conversations retained and analyzed by the research team for this paper.
No classifier employed in this study extracts and stores open-ended information or details on research content, such as research datasets, hypotheses, experimental methods, early findings, or unpublished papers.
Results are reported only in aggregate and only for cells that meet a minimum number of distinct accounts.
All classifiers introduced in this study are listed in the Appendix.

Our measurement involves two steps.
A first classifier identifies whether a session transcript involves scientific work.
A second classifier then assigns each of these transcripts to a field, subfield, and task in the SciNet taxonomy.
SciNet contains 7,262 tasks, spanning 34 fields and 318 subfields.
Some tasks in the taxonomy, such as drafting manuscripts, are universal to all fields.
Others are specific to individual fields or subfields.
For instance, in the taxonomy, the task of predicting optical absorption and emission spectra is specific to materials science.
Together, the tasks cover the full process of producing a new research finding.

Our main sample consists of 207,049 sessions on consumer plans from August 2 to September 30, 2026, which were assigned a scientific field and a research task: 128,914 from Chat and Cowork, two general-purpose interfaces for conversation and knowledge work, hereafter referred to as “Claude,” and 78,135 from Claude Code, an agentic coding tool that works directly with a user’s files, writing and running code.
We also study a supplemental sample of Claude Science sessions.
For details on sample construction, see the Appendix.

We validate our field and task classifier in two ways.
First, using 5,000 synthetic session transcripts with known labels, it achieves 83% accuracy at the field level, 74% at the subfield level, and 69% at the task level (versus 3%, 0.3%, and 0.5% at random).
Second, on sessions where user memory is available, transcript-based field shares show a 0.92 log-log correlation with memory-inferred researcher fields (Appendix Figure C.1).
Our findings are also robust to restricting the sample to sessions that our classifier assigns to a field and research task with high confidence (see the Appendix).

Complementing the Claude usage data, we also conducted a survey of 528 scientists in September 2026.
Respondents were recruited from Anthropic’s AI for Science grant programs, primarily including researchers in the life and health sciences in the US and Canada.
Relative to the average scientist, the survey participants are therefore more likely to be active adopters of AI.
The survey collects self-reported AI use across research task categories, ratings of which tasks matter most for discovery, and expectations of future AI capabilities (see the Appendix for details).

Combining usage data, survey evidence, and a structured taxonomy of research tasks allows us to study which fields adopt Claude and for which parts of the research process.
This research contributes to a growing body of work attempting to measure the adoption of AI technology for scientific discovery (Kobak et al., 2025; Liang et al., 2025; Hao et al., 2026; Codreanu et al., 2026).

## 3. AI Use Across Scientific Fields

We begin by describing how Claude use varies across scientific fields.
Figure 1 compares a field’s share of sessions against the share of global researchers in that field, giving us a sense of relative use per scientific field.[^1]
On Claude, the three largest fields by session share are computer science (11.9%), engineering (8.4%), and medicine (7.7%), which are also among the largest fields by global researcher counts.[^2]
Overall, fields with a larger share of researchers also tend to account for a larger share of Claude sessions (log-log correlation of 0.79).

[^1]: We exclude countries in which Claude is not available when calculating the number of global researchers in each field.

[^2]: We obtain researcher counts from SciNet.
For details on the measure, see the Appendix.

However, Claude use per field cannot be explained by the number of researchers alone.
In Figure 1, fields above the 45-degree line show higher usage relative to their size, while fields below the line show lower usage.
Relative usage is especially high for the formal sciences, including computer science, mathematics, and statistics.
Usage is also high for the social sciences.
By contrast, physical sciences such as chemistry, where work often happens in a lab, tend to show lower relative usage.
So does medicine, the third-largest field by session volume, where researchers spend much of their time with patients.

On Claude Code, usage is less strongly related to field size (log-log correlation with researcher counts of 0.62) and concentrates in more quantitative fields.
Despite making up only 4.3% of the world’s researchers, computer science alone accounts for 32.7% of Claude Code sessions.[^3]
Other formal sciences, such as mathematics and statistics, also show high relative usage.
Relative usage is low in the arts and humanities and in the social sciences, with the exception of economics, a comparatively quantitative field.

[^3]: Transcripts are assigned to fields by the research being pursued rather than the tools used, so coding work in other computational sciences is not counted as computer science.

We observe similar patterns when comparing usage across 318 subfields within those 34 fields (Figure 2).[^4]
This more granular subfield view reveals that artificial intelligence and machine learning stands out, with session shares of 5.0% for Claude and 15.2% for Claude Code, despite making up only 1.2% of the world’s researchers.
More generally, regardless of the broad scientific domain, computational subfields are among the strongest adopters.
These subfields include computational biology, computational linguistics, and computational neuroscience.
Robotics also shows high relative usage, likely because it builds heavily on computational methods despite its focus on physical systems.

[^4]: Subfield-level usage shares are estimated less precisely than field-level shares, particularly for subfields with lower session volume, because of greater sampling variation and classification noise.
We therefore focus on broad patterns rather than the position of any individual low-volume subfield.

**Figure 1.** Claude use across scientific fields

*Notes:* Each dot represents a field.
The horizontal axis shows the field’s share of researchers, and the vertical axis shows the field’s share of research sessions, both on log scales.
The top panel shows sessions from Claude; the bottom panel shows sessions from Claude Code.

> *Figure content (added):* Two scatter plots on log-log axes, one dot per field (34), colored by scientific domain, each with a dashed 45-degree parity line and a shaded area above it, and beside each a bar chart of the top 10 fields by session volume.
> Top (Claude, both axes 0.1 to 30 percent): log-log correlation +0.79; bars are computer science 11.9, engineering 8.4, medicine & clinical sciences 7.7, biomedical sciences 7.2, economics 5.7, physics & astronomy 5.2, biology 5.1, public health & epidemiology 4.7, business & management 4.2, education 3.8 percent.
> Bottom (Claude Code, x-axis 0.03 to about 50, y-axis 0.03 to about 50 percent): log-log correlation +0.62; bars are computer science 32.7, physics & astronomy 9.9, biology 7.6, economics 7.4, engineering 6.8, biomedical sciences 5.3, mathematics 3.8, medicine & clinical sciences 2.7, neuroscience 2.5, materials science 2.3 percent.
> In both plots computer science, mathematics, statistics and economics lie above the line, and medicine & clinical sciences, nutrition & dietetics and veterinary medicine lie below it.

**Figure 2.** Claude use across scientific subfields

*Notes:* Each dot represents a subfield.
The horizontal axis shows the subfield’s share of researchers, and the vertical axis shows the subfield’s share of research sessions, both on log scales.
The top panel shows sessions from Claude; the bottom panel shows sessions from Claude Code.
Subfields with too few accounts are not shown for privacy reasons.

> *Figure content (added):* Two scatter plots on log-log axes, one dot per subfield, colored by scientific domain, each with a dashed parity line and a shaded area above it, and beside each a bar chart of the top 10 subfields by session volume.
> Top (Claude, both axes 0.003 to 10 percent): log-log correlation +0.61; bars are AI & machine learning 5.0, bioinformatics & computational biology 3.1, epidemiologic methods & study design 1.9, biomedical engineering & imaging 1.9, energy systems & power engineering 1.7, computer vision 1.5, finance & financial economics 1.4, cybersecurity & cryptography 1.2, civil & structural engineering 1.1, health systems, services & policy 1.0 percent.
> Bottom (Claude Code, axes from 0.01 to about 20 percent): log-log correlation +0.43; bars are AI & machine learning 15.2, bioinformatics & computational biology 6.5, computer vision 4.1, software engineering 2.7, robotics 2.6, biomedical engineering & imaging 2.2, natural language processing 2.2, astrophysics & cosmology 2.1, finance & financial economics 2.0, cybersecurity & cryptography 1.7 percent.

## 4. AI Use Across Research Tasks

Beyond understanding which fields use Claude, we also want to understand what scientists use it for.
Research involves many different tasks, from generating hypotheses and analyzing data to writing up findings in a research paper.
To better discern how Claude supports scientific discovery, we study how usage varies across these tasks.
To do so, we assign each session to one of the 7,262 tasks in SciNet.
These tasks can be universal to all fields, such as drafting manuscripts, or specific to fields or subfields, such as performing differential gene expression analysis to compare tumor subtypes, which is associated with cancer biology.
The taxonomy distinguishes between research tasks, which researchers perform to produce new scientific findings, and non-research tasks, such as teaching, peer review, and service to the department or field.[^5]
We limit our analysis to research tasks spanning eight categories: (1) data analysis, (2) writing and communication, (3) data gathering, (4) reading and knowledge acquisition, (5) theoretical analysis, (6) design and development (of software, materials, and creative works), (7) ideation and hypothesis generation, and (8) other, such as administering research.

[^5]: While our analysis focuses on research tasks, non-research tasks such as teaching, service, and administration can take up a substantial share of researchers’ time budget.
However, our scientific usage classifier intentionally leaves aside undergraduate teaching and does not select administrative or routine work if it is not serving research or a study directly.
Furthermore, our sample is not restricted to scientists in academic positions, who naturally have higher teaching and service workloads.
We therefore leave the study of AI use in these workflows to future research.

For each task category, we calculate its share of Claude and Claude Code sessions separately.
To assess whether usage in a category is high or low, we consider the share of their time that researchers typically spend on that category, as estimated by SciNet.
These time estimates are based on an LLM classifier, validated using both wet-lab research protocols that record researcher time spent per task and the frequency of tasks across thousands of academic papers (see the Appendix).
This provides a benchmark to assess whether the share of Claude use across different task categories follows or deviates from how researchers spend their time.

### 4.1. Usage by task category

Data analysis tasks have the highest usage in absolute terms and are overrepresented relative to researcher time (see Figure 3).
Data analysis accounts for 33.7% of sessions on Claude and 48.1% on Claude Code, compared with 27.6% of researcher time.
Writing and communication tasks also show high usage, especially on Claude (32.0%, compared with 16.0% of researcher time).[^6]
Data gathering tasks have low relative usage, accounting for 28.6% of researcher time but only 11.5% of sessions on Claude and 11.9% on Claude Code.
The underrepresentation of data gathering is particularly strong for tasks with physical barriers, such as the collection of clinical or biochemical data.
Data gathering tasks that can rely on more digital processes, such as retrieving archival documents or text, are less underrepresented, while purely digital data collection tasks, such as collecting online data, can be overrepresented.
Ideation and hypothesis generation tasks also have low usage, accounting for 4.2% of sessions on Claude and 2.1% on Claude Code, compared with 7.1% of researcher time.

[^6]: In terms of individual tasks, drafting manuscripts is the most frequent task on both Claude (18.6%) and Claude Code (11.1%).
On Claude, the next most frequent tasks are reviewing and synthesizing literature (6.8%) and responding to peer reviewer comments (6.7%).
On Claude Code, they are designing, building, and refining artifacts (4.8%) and visualizing data and results (4.6%).

**Figure 3.** Claude use by scientific task category

*Notes:* Each row represents one of the eight task categories.
Orange bars represent the share of Claude research sessions dedicated to each category; blue bars represent the same for Claude Code research sessions.
The black lines represent the estimated share of research time calculated from SciNet (see the Appendix).

> *Figure content (added):* Horizontal bar chart, x-axis 0 to 50 percent of research sessions, eight task categories, two bars each (Claude, Claude Code) and a black line for the share of research time.
> Claude and Claude Code in percent: data analysis 33.7 and 48.1; writing & communication 32.0 and 17.6; data gathering 11.5 and 11.9; reading & knowledge acquisition 7.6 and 3.7; theoretical analysis 5.0 and 4.7; design & development 4.7 and 7.7; ideation & hypothesis generation 4.2 and 2.1; other 1.3 and 4.2.
> The research-time line lies to the right of both bars for data gathering, ideation & hypothesis generation, and other, and to the left of both bars for data analysis, writing & communication, theoretical analysis, and design & development.

### 4.2. Comparing observed usage to survey evidence

Self-reported AI usage from our survey of 528 scientists lines up closely with the patterns we observe in Claude and Claude Code sessions.
Consistent with the Claude usage patterns shown in Figure 3, survey participants’ self-reported AI usage is highest for data analysis and writing and communication, and lower for ideation and hypothesis generation and data gathering.
Participants also report more shared or delegated use of AI for data analysis and writing and communication (Figure 4).

The survey also asked which categories matter most for producing important research results.
Respondents rank ideation and hypothesis generation first and data gathering second.
Notably, these categories are underrepresented in self-reported usage as well as in Claude sessions.
The reasons for this underrepresentation likely differ.
Much of data gathering is physical, while ideation is not.
For ideation, scientists may prefer generating ideas themselves, or they may perceive AI’s capabilities as limited.
Our data may also undercount ideation, since it tends to be woven into many other research tasks and is difficult to classify.
But AI may also be genuinely weaker at high-level ideation, such as choosing which research question to pursue and designing a study to answer it.

**Figure 4.** Researchers’ reported use of AI

*Notes:* The left panel shows the percentage of survey respondents at each level of AI use, from none to autonomous, for four research task categories.
The right panel shows how the respondents rate the importance of each category for producing an important research result (allocating 100 points across the four categories).

> *Figure content (added):* Two panels over four task categories.
> Left: stacked bars of respondents, 0 to 100 percent, in the order none, assistive, shared, delegated, autonomous; labeled shares are ideation & hypothesis generation 17 none, 53 assistive, 24 shared; data gathering 20 none, 31 assistive, 30 shared, 14 delegated; data analysis 20 assistive, 44 shared, 28 delegated; writing & communication 40 assistive, 41 shared, 13 delegated; smaller segments are unlabeled.
> Right: bars of mean points out of 100, axis 0 to 40: ideation & hypothesis generation 35.6, data gathering 23.6, data analysis 23.3, writing & communication 17.5.

### 4.3. Biological and biomedical use of Claude Science

While Claude and Claude Code are general-purpose interfaces, specialized AI tools for the sciences are increasingly available.
To study whether such tools support more specialized and demanding research, we use the privacy-preserving analysis infrastructure to compare biology and biomedical work on Claude Science with that on Claude and Claude Code.

Claude Science connects Claude to many research tools and databases that are otherwise fragmented, integrating them into a single workflow.
Scientists must often use different platforms, each with unique data structures or query languages, to combine distinct tools and databases in their research.
For example, biologists studying whether existing drugs can act on a specific protein must typically consult separate databases regarding the protein’s function, its structure, compounds already tested against it, and related drug trials or papers.
Claude Science combines these into one workflow.

Use of Claude Science is concentrated in the life sciences.
The top two fields are biomedical sciences and biology, which together comprise over 50% of sessions.
Within these fields, we assess which tasks are most overrepresented relative to tasks performed by Claude.

We find that researchers use Claude Science for more specialized tasks than Claude (Figure 5).
For example, the task “Propose mechanistic models for protein–protein or protein–ligand interactions” is 5.6x more likely to appear on Claude Science than on Claude.
This task involves explaining, at the level of individual molecular contacts, how a protein binds to another protein or to a small molecule such as a drug.
Claude Science facilitates this task, as it can gather protein structures and binding data from multiple connected databases and combine them into a testable model of the interaction.
By contrast, Claude Science is used relatively less for general tasks such as drafting manuscripts or coordinating with collaborators.
Moreover, we find that ideation and hypothesis generation accounts for 8% of Claude Science sessions, roughly on par with the share of researcher time these tasks take, suggesting that specialized AI tools for science can facilitate more complex and creative work.

Focusing on biomedical sciences and biology, and using measures from the economic primitives framework introduced in prior work (Appel et al., 2026), we find that tasks on Claude Science are longer, more sophisticated, and performed more autonomously than those on Claude and Claude Code (Figure 6).
This is consistent with specialized AI tools being used for more demanding tasks.[^7]
Sessions on Claude Science contain work that would take nearly twice as many human hours to complete without AI as work on Claude and Claude Code.
The content of these sessions is also more advanced.
Over 80% of Claude Science use is estimated to require doctoral-level training (20 years of education), compared with about 50–70% on other interfaces.
Over 70% of Claude Science sessions are performed with a high degree of AI autonomy, far higher than on Claude (23.7%) and somewhat higher than on Claude Code (64.1%).

[^7]: The differences in tasks performed on Claude Science may partly reflect who uses it.
Any paid user can access Claude Science, but adopters are likely those with more specialized or demanding use cases.
We therefore describe the differences across products as patterns of use.

**Figure 5.** Claude Science use across fields and tasks

*Notes:* The top panel shows the top 10 fields by their share of all Claude Science research sessions.
The bottom panel shows the most and least typical tasks on Claude Science relative to Claude within biology and biomedical sciences specifically, calculated as follows: (task’s share of Claude Science research sessions in these fields) / (its share of Claude research sessions in these fields).

> *Figure content (added):* Two panels.
> Top: bar chart of the top 10 fields, x-axis 0 to 35 percent of research sessions, colored by domain: biomedical sciences 31.1, biology 24.1, medicine & clinical sciences 8.7, computer science 4.6, physics & astronomy 4.5, neuroscience 4.4, public health & epidemiology 3.9, chemistry 2.4, engineering 2.1, materials science 1.6.
> Bottom: ratio of a task's share on Claude Science to its share on Claude, log axis from 0.125× to 8×, with lines starting at 1×.
> Above 1×: hypotheses on protein structure and function 6.0×, models of protein–protein and protein–ligand interaction 5.6×, hypotheses on drug–target interactions 5.6×, sequencing data: cancer-associated mutations 5.4×, design mutagenesis experiments 4.3×, statistical comparisons of protein expression 3.4×.
> Below 1×: clean and preprocess raw data 0.46×, draft manuscripts 0.43×, develop tools to analyze genomic or imaging data 0.27×, analyze species abundance and diversity data 0.23×, present findings at conferences 0.2×, coordinate with collaborators 0.15×.

### 4.4. Outputs of Claude use

Finally, the artifacts produced with Claude show clear differences across fields (Figure 7).[^8]
Written artifacts such as documents, reports, or academic papers are more common in the social sciences and humanities, relative to the natural and formal sciences.
Conversely, technical artifacts such as code, software outputs, and data are more frequent in the natural and formal sciences.
The health sciences overall are more similar to the social sciences in terms of artifacts produced.
Technical artifacts are about twice as common on Claude Code as on Claude, but the broad pattern across fields is similar (see the Appendix).

[^8]: To identify artifacts for each Claude session, we use a classifier introduced in prior work (Massenkoff et al., 2026).
The classifier identifies the most prominent output Claude produced in the exchange.
We categorize the more granular responses into two buckets: written artifacts and technical artifacts.
Written artifacts primarily include documents, reports, academic papers, or presentations.
Technical artifacts primarily include software output, such as scripts, code fixes, and data and charts.
Artifacts that are not written or technical artifacts include analyses or summaries and explanations or advice.

**Figure 6.** Use characteristics in biology and biomedical sciences

*Notes:* Comparing human task time, doctoral-level content, and level of autonomy for tasks completed on Claude, Claude Code, and Claude Science in biology and biomedical sciences.
The hatched orange and blue bars reweight the subfields and tasks performed by Claude and Claude Code to match those performed by Claude Science.

> *Figure content (added):* Three bar-chart panels comparing Claude, Claude Code and Claude Science, with solid bars for all use and hatched bars for use reweighted to the subfields and tasks of Claude Science.
> Time for human alone (hours, axis 0 to 12): Claude 4.9, reweighted 5.1; Claude Code 5.9, reweighted 5.5; Claude Science 10.3.
> Doctoral-level content (education = 20 years, percent of research sessions): Claude 48.0, reweighted 55.1; Claude Code 67.7, reweighted 71.8; Claude Science 82.7.
> High AI autonomy (4 or 5 of 5, percent of research sessions): Claude 23.7, reweighted 25.2; Claude Code 64.1, reweighted 61.4; Claude Science 73.3.

**Figure 7.** Artifacts produced by Claude

*Notes:* The share of sessions on Claude that produce written artifacts and technical artifacts by field.
Fields are ordered by the difference between the share of written artifacts and technical artifacts.

> *Figure content (added):* Dot plot with one row for all research and one for each of 34 fields, x-axis 0 to 80 percent of the field's research sessions, an open dot for written artifacts and a filled dot for technical artifacts joined by a line, and a square colored by domain beside each field name.
> All research: technical 21, written 52 percent.
> Biology, in the first field row, is the only field whose technical share (about 42) is above its written share (about 33).
> The gap widens down the rows, to about 4 technical and 66 written for law in the last row.

## 5. AI Use and Theoretical AI Capability

Does AI usage track AI capabilities?
Field size explains some of the variation in Claude use, but not all of it.
For example, researchers in computer science use Claude far more than the field’s size predicts, while those in nutrition use Claude far less.
Similarly, where researchers spend their own time does not fully predict where they use Claude the most.
Some broad task categories, such as data analysis and writing, have a much larger share of usage than of research time, while others, such as data gathering and ideation and hypothesis generation, have a much smaller share.
Here, we test whether these differences in usage reflect what AI can actually do.

To measure task-specific AI capabilities, we first construct capability scores using an LLM classifier.
For each task, SciNet provides a list of individual steps that a scientist needs to perform to complete the task.
For instance, in chemistry, one task involves purifying reaction mixtures, and one of that task’s steps involves packing a chromatography column.
The classifier is shown pairs of steps across the taxonomy and asked which one AI can perform better.
We aggregate these comparisons using a Bradley–Terry model—the same model behind the Elo ratings that rank chess players based on head-to-head results.
A step’s score rises when it wins comparisons and falls when it loses them.
We then average each task’s steps to obtain a task-level score (see the Appendix for details).
We label this measure *theoretical AI capability*.
We refer to a task’s specific score as its *AI capability score*.

To compare usage across tasks, we ask whether Claude use is higher or lower for a task, relative to the time researchers spend on that task.
For example, a task that takes 5% of researchers’ time but accounts for 10% of Claude sessions would represent twice as much use as expected, a ratio of 2.
A ratio of 1 indicates that Claude use is in line with researcher time spent on the task.
A ratio below 1 indicates that Claude is used less than expected based on the amount of researcher time the task takes.

Figure 8 shows that this use ratio rises sharply with a task’s AI capability score.
For tasks in the lowest 20% of capability scores, like purifying reaction mixtures and conducting participant observation, Claude is barely used.
At median capability scores, the ratio is roughly 1, so usage is in line with researcher time.
For tasks in the top 20% of capability scores, like visualizing data and applying statistical tests, usage is about twice as high on Claude and about four times as high on Claude Code, compared with the typical time researchers spend on those tasks.
These patterns suggest that scientists’ use of Claude closely tracks AI capability scores.
The steeper gradient for Claude Code reflects its focus on computational work, which has higher capability scores.

**Figure 8.** Claude use and theoretical AI capability

*Notes:* The vertical axis represents the use ratio for the tasks in each capability quintile, calculated as the share of research sessions devoted to those tasks divided by their share of research time estimated from SciNet.
The horizontal axis represents the task’s AI capability score (percentile).
The orange dots represent the average use ratio for tasks in each AI capability quintile for Claude; the blue dots represent the same for Claude Code.

> *Figure content (added):* Line chart with five points per series, x-axis task capability percentile 0 to 100, y-axis use ratio 0 to 4, and a dashed line at 1 where use share equals time share.
> Claude rises from about 0.2 at percentile 10 to 0.8 at 30, 1.0 at 50, 1.7 at 70 and 2.1 at 90.
> Claude Code rises from about 0.2 to 0.35, 0.9, 1.7 and 3.9 at the same points.
> No error bands.

Theoretical AI capabilities can differ across tasks for many reasons.
To understand these differences, we relate each task’s AI capability score to three groups of LLM-derived task characteristics: its suitability for reinforcement learning (RL); whether the work is predominantly cognitive, interpersonal, or physical; and whether regulatory restrictions limit AI use (Figure 9; see the Appendix for definitions and data sources).

Consider RL suitability.
In RL, an AI model tries a task repeatedly and is rewarded when it succeeds, allowing the model to learn how to perform that task.
Tasks are particularly suitable for RL when success is easy to verify, when many examples can be simulated in a computing environment, and when feedback can be delivered quickly (Lambert et al., 2024; Guo et al., 2025).
We use task-specific measures from SciNet for these three RL-related components and summarize them in a single index.
A task’s capability score is highly correlated with its RL index score, which was classified separately (correlation of 0.78).
This suggests that AI is most capable at the research tasks where RL is easiest to apply.

Other important task characteristics concern the nature of the work.
Some research tasks are fundamentally cognitive, while others require physical actions or interpersonal contact.
Physical tasks in general are beyond the reach of purely cognitive machines.
There can also be regulatory restrictions that limit AI use.
AI capability scores are higher for tasks characterized by cognitive work (correlation of 0.69).
By contrast, research tasks that involve more physical work have lower AI capability scores (-0.57).
Scores also tend to be lower for research activities that include interpersonal work (-0.31) or that involve regulatory restrictions on AI use (-0.38).

The same task characteristics also predict how much researchers use Claude for a given task (Figure 10).
Claude is barely used for tasks in the bottom fifth of RL suitability.
For tasks in the top fifth, Claude use is disproportionately high relative to the time researchers spend on them: twice as high on Claude, and four times as high on Claude Code.
This is similar to the association between Claude use and AI capability scores overall, where the top 20% of tasks also draw two to four times the expected use.

Claude use is also disproportionately high in predominantly cognitive tasks.
By contrast, Claude use is low for physical and interpersonal tasks.
Claude use is also lower for tasks where regulatory barriers limit AI assistance.
Overall, across the spectrum of highly specialized research tasks, usage and capability measures are strongly related.

Different scientific fields rely on different mixes of research activities.
Does the correlation between usage and capability scores for narrow research tasks help explain why some fields use Claude more than others?
Our data shows it does: a subfield’s Claude use per researcher tends to rise with the average AI capability score across its tasks (correlations of 0.45 for Claude and 0.57 for Claude Code), as shown in Figure 11.

**Figure 9.** Theoretical AI capability and other task characteristics

*Notes:* Correlations between a research task’s AI capability score percentile and other characteristics of the task.

> *Figure content (added):* Horizontal bar chart of five correlations, x-axis -1.0 to 1.0: RL index +0.78, cognitive +0.69, physical -0.57, interpersonal -0.31, regulatory restriction -0.38.

**Figure 10.** Claude use and task characteristics

*Notes:* Each panel considers a different task characteristic.
The vertical axes represent the use ratio for groups of tasks (“bins”) with different scores on that characteristic.
The horizontal axes represent a measure of the characteristic’s intensity.
Orange dots represent the average use ratio for tasks in each bin on Claude; blue dots represent the same for Claude Code.
Dots at zero represent bins hidden for privacy because too few accounts are responsible for that use.

> *Figure content (added):* Five line-chart panels, each with a Claude and a Claude Code series and a dashed line at a use ratio of 1; no error bands.
> RL index (y-axis 0 to 5): both series are below 0.3 in the two lowest bins and end at about 2.2 (Claude) and 4.2 (Claude Code).
> Cognitive (y-axis 0 to 2): both are below 0.2 in the two lowest bins and end at about 1.4 (Claude) and 1.55 (Claude Code).
> Physical, interpersonal and regulatory restriction (y-axes 0 to 1.4): both series start between about 1.1 and 1.25 in the lowest bin and fall to below 0.2 in the highest; the highest bin is at zero for interpersonal and regulatory restriction.

There is also substantial variation across domains, which suggests that Claude use is affected by factors beyond what AI can do.
Health sciences researchers use Claude relatively little compared with the AI capability scores of their tasks, possibly because regulation of medical data and research limits the use of AI or makes it harder to integrate.
Researchers in the formal sciences, social sciences, and the arts and humanities use Claude more than the AI capability scores would predict.
Much of the work in these fields is done through text and code, which likely facilitates the adoption of AI tools.
Claude use in the physical sciences and life sciences generally tracks AI capability scores more closely, though individual subfields can deviate.

Theoretical AI capability also predicts how much researchers allow Claude to work autonomously.
Figure 12 shows that autonomous use correlates with the theoretical AI capability of the subfield.
In other words, not only do subfields with more theoretical AI capability use AI more, but they also use it in a more autonomous manner.

**Figure 11.** Claude use and theoretical AI capability across subfields

*Notes:* Both panels show each subfield as a dot, sized by the number of researchers in the subfield.
The vertical axis shows usage per researcher on a log scale.
Usage per researcher is computed as the subfield’s share of research sessions divided by the subfield’s share of total researchers.
The horizontal axis shows the subfield’s AI capability score, computed by aggregating across all of the subfield’s research tasks weighted by researcher hours.
The black line shows the best fit, and each panel reports the correlation weighted by subfield size.
The left panel shows the results for research sessions on Claude; the right panel shows the results for research sessions on Claude Code.

> *Figure content (added):* Two bubble charts, one bubble per subfield, sized by number of researchers (legend 5,000 to 250,000) and colored by domain, x-axis theoretical AI capability 20 to 80, y-axis use per researcher on a log scale from about 0.02 to 100, with a dashed line at 1, a shaded area above it and an upward-sloping fitted line.
> Left (Claude): weighted correlation +0.45; the fitted line runs from about 0.3 to about 2.
> Right (Claude Code): weighted correlation +0.57; the fitted line runs from about 0.05 to about 3.
> Formal sciences lie mostly at the upper right, and most large health sciences bubbles lie below 1.

**Figure 12.** AI autonomy and theoretical AI capability across subfields

*Notes:* Both panels show each subfield as a dot, sized by the number of researchers in the subfield.
The left panel represents research sessions on Claude; the right panel represents research sessions on Claude Code.
The vertical axis shows the mean autonomy score for sessions in the subfield, weighted by session volume.
The horizontal axis shows the mean theoretical capability of the subfield’s tasks, also weighted by usage.
Tasks that are not covered by any session are excluded from the analysis, since they cannot be scored on autonomy.
For legibility, outlier subfields have been dropped, but they are included in the line of best fit and the correlation calculation.
Correlations are weighted by subfield size.

> *Figure content (added):* Two bubble charts, one bubble per subfield, sized by number of researchers (legend 5,000 to 250,000) and colored by domain, x-axis theoretical AI capability 20 to 90 with tasks weighted by use, y-axis mean AI autonomy, each with an upward-sloping fitted line.
> Left (Claude, y-axis 2.7 to 3.3): weighted correlation +0.47; the fitted line runs from about 2.88 to 3.13.
> Right (Claude Code, y-axis 2.8 to 4.2): weighted correlation +0.31; the fitted line runs from about 3.26 to 3.62.

## 6. A Model of AI-Driven Research Acceleration

To estimate potential accelerations for each research subfield and field, we incorporate the empirical findings into an ideas production function.
The framework follows Jones (2026) with extensions to allow (i) different research steps to take different amounts of time and (ii) researchers and AI to work together on a given step.

**The ideas production function.** Let $\dot{Z}$ be a subfield’s rate of research output, such as papers per year or a quality-weighted rate of papers, and let $Z$ be the total prior output, representing the subfield’s state of knowledge.
Research is a set of steps, indexed by $j$, whose outputs $r_j$ combine as

$$
\dot{Z} = \zeta \, Z^{\phi} \left[ \sum_j \alpha_j \, r_j^{\theta} \right]^{1/\theta}, \qquad \theta < 0 \tag{1}
$$

where $r_j$ is the output of research step $j$, $\zeta > 0$ is a productivity parameter, $\phi$ determines how output depends on the cumulative stock of prior work $Z$, and the step weights $\alpha_j > 0$ sum to 1.
Because $\theta < 0$, steps are complements, and greater output in one step cannot fully make up for low output in another.
Steps can also be grouped into broader research tasks, following the structure of SciNet.
If steps combine within each task and tasks combine within a research project with the same $\theta$, then the result is again (1).
We assume a common $\theta$ in the analysis, so none of the results below depend on how steps are grouped into tasks.

**Production for each step.** Each step’s output can be produced in different ways: by researchers alone, by researchers and AI working together in some combination, or by AI alone if the step becomes fully automated. A step’s output is measured in completed instances of that step, such as a dataset cleaned or a section drafted.
Working alone, a researcher completes an instance of step $j$ in $T^L_{0j}$ hours.
If $L_j$ researcher-hours are applied, then output is

$$
r_j = H_j \, L_j, \qquad H_j \equiv \frac{1}{T^L_{0j}} \tag{2}
$$

where $H_j$ is the researcher productivity at the step.
With AI, an instance requires $T^L_{1j} < T^L_{0j}$ researcher-hours, which may include instructing, checking, and fixing the AI’s work, plus $T^{AI}_{1j}$ hours of AI running time.
An AI-assisted instance may also have greater value, producing $q_j$ instances of researcher output.
Setting $q_j = 1$ means working with AI produces work of the same quality as researchers working alone.
Combining $L_j$ researcher-hours and $K_j$ AI-hours, the step output is

$$
r_j = q_j \min \left\{ \frac{L_j}{T^L_{1j}}, \; \frac{K_j}{T^{AI}_{1j}} \right\} \tag{3}
$$

If AI fully automates the step, $T^L_{1j} = 0$ and output depends on AI time alone, $r_j = q_j K_j / T^{AI}_{1j}$.

**The cost advantage.** A researcher-hour costs $w$ (the wage, common across steps) and an AI-hour costs $\mu$.
By (2), a unit of a step’s output produced by researchers alone costs $w/H_j = w \cdot T^L_{0j}$.
By (3), a unit produced with AI costs $p^{AI}_j = (w \cdot T^L_{1j} + \mu \cdot T^{AI}_{1j})/q_j$, which includes any researcher time the step still needs.
The cost advantage of AI at step $j$ is then

$$
c_j \equiv \frac{w/H_j}{p^{AI}_j} \tag{4}
$$

Researchers pick the cheaper method, so a human alone performs the step when $c_j < 1$.
The cost for producing one unit of the step’s output is $p_j = \min\{w/H_j, \, p^{AI}_j\}$.

**The research problem.** Given an R&D budget $D$, researchers choose step outputs to maximize their research output.
Researchers solve

$$
\max_{\{r_j\}} \left[ \sum_j \alpha_j \, r_j^{\theta} \right]^{1/\theta} \qquad \text{subject to} \qquad \sum_j p_j \, r_j = D \tag{5}
$$

Let $b \equiv \theta/(\theta - 1)$ and note that $b$ is positive and in the $(0, 1)$ interval.
Let $\omega_j$ be step $j$’s share of the budget at the optimum.
Solving (5) gives

$$
\omega_j = \frac{\alpha_j^{1-b} \, p_j^{b}}{\sum_k \alpha_k^{1-b} \, p_k^{b}} \tag{6}
$$

Before AI, researchers perform every step, so $p_j = w/H_j$, and the common wage cancels:

$$
\omega_j = \frac{\alpha_j^{1-b} \, H_j^{-b}}{\sum_k \alpha_k^{1-b} \, H_k^{-b}} \tag{7}
$$

Therefore, a step takes a larger share of the initial budget, and of researcher time, when it matters more for output (higher $\alpha_j$) or when researchers are less productive at it (lower $H_j$).
The effect of $H_j$ reflects “bottlenecks.”
Because each step is needed, researchers cannot avoid steps where their productivity is low.
Rather, a lower $H_j$ (a harder step) raises the researcher time devoted to that step and consequently that step’s share of the budget.

**Time freed and AI running time.** It is convenient to express the times in (2) and (3) relative to the researcher’s original time.
Define

$$
\sigma_j \equiv 1 - \frac{T^L_{1j}}{T^L_{0j}}, \qquad \tau_j \equiv \frac{T^{AI}_{1j}}{T^L_{0j}} \tag{8}
$$

Here $\sigma_j$ is the share of researcher time freed, and $\tau_j$ is the AI’s running time relative to the researcher’s original time.

**The AI share.** The first of the two measures we report is the AI share: the fraction of baseline researcher time that AI could free.
This is the time freed at each step, weighted by that step’s share of researcher time,

$$
S = \sum_j \omega_j \, \sigma_j \tag{9}
$$

The AI share is a direct accounting of researcher time freed.

**The research acceleration.** The second measure, the research acceleration, is the resulting gain in research output for a fixed budget, after researchers rebalance their effort and pay for AI.
We derive this acceleration result next.

**Proposition 1 (acceleration).** (i) At the optimum, $\dot{Z} = \zeta \cdot Z^{\phi} \cdot D/P$, where $P$ is the cost of a unit of combined research output.
(ii) If AI multiplies each step’s unit cost by $\hat{p}_j$, then, holding $Z$ fixed, the rate of research output ($\dot{Z}$) per R&D dollar increases by a factor

$$
A = \left[ \sum_j \omega_j \, \hat{p}_j^{\,b} \right]^{-1/b} \tag{10}
$$

where $\omega_j$ are the budget shares before the change.
(iii) Because researchers are paid the same wage $w$ across research steps, $\omega_j$ is also step $j$’s initial share of research time.

**Proof.** Let $P \equiv (\sum_j \alpha_j^{1-b} p_j^{b})^{1/b}$.
By (6), at the optimum $r_j^* = D\omega_j/p_j = D P^{-b} (\alpha_j/p_j)^{1-b}$.
Substituting into (1) and using $\theta(1-b) = -b$ gives $\dot{Z} = \zeta Z^{\phi} D/P$.
Thus, $P$ is the cost of the composite in (5), proving (i).
Let $P_0$ and $P_1$ denote this cost before and after the introduction of AI, respectively.
Since $p_{1j} = p_{0j} \hat{p}_j$, output at fixed $Z$ rises for each dollar by a factor of

$$
A = \frac{P_0}{P_1} = \left[ \frac{\sum_j \alpha_j^{1-b} p_{0j}^{b} \hat{p}_j^{\,b}}{\sum_k \alpha_k^{1-b} p_{0k}^{b}} \right]^{-1/b} = \left[ \sum_j \omega_j \hat{p}_j^{\,b} \right]^{-1/b},
$$

using (6) at initial prices, proving (ii).
Before AI, each step is performed by human researchers at a common wage $w$, so $\omega_j = wL_j / \sum_k wL_k = L_j / \sum_k L_k$, proving (iii).
$\blacksquare$

We call $A$ the research acceleration.
This is how many times as much research output can be produced per unit of research expenditure.
This is the immediate acceleration, given the current state of knowledge, $Z$.
Over the longer run, the knowledge stock $Z$ will increase, which can further change the rate of progress.
For example, if there is a “fishing out” effect, where the good or easy ideas are found earlier, then the research acceleration would decline with time.

Part (iii) of the proposition is what makes the theory measurable.
Given the degree of complementarity $\theta$, the proposition reduces the empirical estimation to two central objects.
The first is how researchers spend their time across steps.
These are the baseline time shares $\omega_j$.
These time shares absorb the step weights $\alpha_j$ and productivities $H_j$, so neither needs to be measured separately.
The second is how much AI cuts the cost of each step, $\hat{p}_j$.
Where AI is used, $\hat{p}_j = 1/c_j$, which depends on the researcher time AI frees, the time AI itself runs, the price of AI relative to the wage, and any gain in quality.

**Cost changes in measurable terms.** Substituting (2), (3), and (8) into (4), the cost advantage of AI at step $j$ is

$$
c_j = \frac{q_j}{(1 - \sigma_j) + (\mu/w) \, \tau_j} \tag{11}
$$

Researchers use AI where $c_j \geq 1$, so AI changes step $j$’s unit cost by

$$
\hat{p}_j = \min \left\{ 1, \; \frac{(1 - \sigma_j) + (\mu/w) \, \tau_j}{q_j} \right\} \tag{12}
$$

Substituting (12) into (10) gives the research acceleration in terms of measurable quantities: the baseline time shares $\omega_j$, the share of researcher time freed $\sigma_j$, AI running time $\tau_j$, the relative price of AI $\mu/w$, and quality $q_j$.
The empirical exercise therefore needs these quantities for every research step, applying (12) to each one.
Where researchers still do a step alone, (12) gives $\hat{p}_j = 1$, so that step’s cost is unchanged.

**The acceleration as cost per paper.** By Proposition 1(i), the research acceleration has a direct interpretation.
With AI, a paper of a given value costs $1/A$ as much to produce as before.
Equivalently, a fixed research budget produces $A$ times as much research output.
This gain reflects a change in how researchers work.
They shift effort toward the steps AI does not make cheaper, which become the bottlenecks.
The ratio $1/A$ therefore compares the cost of the best mix of steps with AI to the best mix without it.

## 7. Quantifying Research Acceleration

By Proposition 1, the research acceleration depends on how researchers spend their time across steps, how much AI reduces the cost of each step, and the degree of complementarity between steps.
We calibrate each in turn and then compute the acceleration by subfield and field.

We calculate baseline time shares using SciNet, which estimates the hours per year that researchers across subfields spend on each core research task.
We split a task’s hours across its steps using per-step hours estimated by a language model (Claude Opus 5.5).
A step’s baseline time weight $\omega_j$ is its share of the subfield’s core research hours (its task’s share of those hours times the step’s share of the task’s hours) so weights sum to one within each subfield.

The change in costs for each step depends on how much researcher time AI frees and on the cost of AI.
To estimate researcher time freed ($\sigma_j$), we draw on our survey of researchers.
For each of four kinds of research work (ideation, data gathering, data analysis, and writing), respondents reported a distribution of how they used AI on their past few papers: none, assistive, shared, delegated, or autonomous.
We treat these descriptors as saving 0%, 25%, 50%, 75%, and 100% of researcher time, respectively: $\sigma_j \in \{0, 0.25, 0.5, 0.75, 1\}$.
Within each task group, we assume researchers use AI most on the steps AI performs best: we rank steps by their AI capability score and assign levels of AI use from the bottom up so that the share of steps at each level matches the share of respondents reporting it.
Because respondents are likely to be heavy AI adopters, we treat their reported use as a proxy for what AI can do today.
Full details on the task-to-survey mapping and step-level aggregation are provided in the Appendix.

Turning to the cost of AI, no data source measures AI running time by step, so we make an assumption that $\tau_j = 0.2 \cdot \sigma_j$, meaning that it takes 0.2 AI-hours for each researcher-hour saved. A researcher-hour is assumed to cost $w = \$95$, which is taken as the median salary in the 2023 Survey of Doctorate Recipients (\$155,000 in 2026 dollars) plus 28% benefits, over 2,080 hours.
For AI, we assume one agent actively working for an hour costs $\mu = \$30$, an illustrative value based on public API list prices for Claude Opus 5.5.
It is not a measured average cost of Claude use or of Anthropic’s costs.
We therefore have $\mu/w = 0.32$, and AI’s running time costs are $(\mu/w) \cdot \tau_j = 0.063 \cdot \sigma_j$.
In other words, AI costs about one-third as much per hour as a researcher, and it runs for only a fifth of the researcher time it saves.

Finally, we set the complementarity parameter $\theta = -1$, so $b = 1/2$, which is the approximate median ideas production function parameter across fields from Ahmadpoor and Jones (2019).
We also set $q_j = 1$, so work done with AI is of the same quality as researchers’ work alone.

We combine these calibration assumptions with Proposition 1 to compute the acceleration for each subfield.
With these values, $c_j = 1/(1 - 0.937 \cdot \sigma_j) \geq 1$.
Notably, AI lowers the cost of every step where it frees researcher time.
The acceleration (10) for a given subfield becomes[^9]

$$
A_s = \left[ \sum_j \omega_j (1 - 0.937 \, \sigma_j)^{1/2} \right]^{-2} \tag{13}
$$

[^9]: At the field level, the share and acceleration are the average of its subfields’ values, weighted by SciNet’s researcher counts for each subfield.

We compute the AI share and the research acceleration under three scenarios.
Scenario 1 reflects current AI capabilities, using the time freed $\sigma_j$ estimated from our survey and AI capability scores.
Scenarios 2 and 3 are hypothetical futures in which AI fully automates 75% or 100% of non-physical (cognitive and interpersonal) research steps, counted equally and starting with the steps with the highest AI capability scores.
Automated steps have $\sigma_j = 1$ and $\tau_j = 0.2$.
The added automation never applies to physical steps.

We hold AI costs fixed across scenarios: AI extends what it can do, but it does not become cheaper at its research tasks on average.
To the extent that AI inference costs fall per unit of time, or AI completes steps in less time, the constant cost assumption is conservative.
On the other hand, harder tasks that AI does not yet perform, and more autonomous work on current tasks, may require more tokens, more expensive models, or longer running times, raising the cost of using AI.
The overall AI cost trajectory in research will be a balance of these forces.

### 7.1. Scenario 1: Current capabilities

With current capabilities, if adopted widely, AI could take on 27–52% of the researcher time needed to produce a new study, with a median of 38% across fields (Figure 13, left panel).
These shares imply research accelerations ranging from 1.35x in the arts, 1.36x in anthropology, and 1.41x in chemistry to 1.96x in computer science and 2.02x in statistics (Figure 13, right panel).
Accelerations remain limited because AI work today is mostly assistive or shared rather than autonomous, so researchers still spend substantial time on nearly every step.
Even the most AI-ready fields, whose work is almost entirely cognitive, reach only about a 2x acceleration.
These estimates assume that AI diffuses widely and that researchers apply it to every step where it is useful today.

Two factors explain most of the differences across fields.
The first is physical work, which AI cannot take on without physical integrations.
In lab and field sciences such as the agricultural sciences, biomedical sciences, chemistry, and materials science, 38–41% of researcher time goes to physical steps, compared with 4% in the median field.
The physical share alone explains about one-third of the variation in the AI share.
The second factor is the distribution of AI capability scores within cognitive work.
For example, history and the arts spend little time on physical steps (4% and 10%, respectively), yet their cognitive steps have low AI capability scores, perhaps because qualitative and interpretive work is less amenable to reinforcement learning.
Computer science and statistics, by contrast, have high scores and large AI shares, driven by data analysis, the type of work with the highest AI capability scores across fields.

**Figure 13.** Research time freed up by AI and research acceleration

*Notes:* Every row is a field.
The left panel shows fields ranked by the estimated share of researcher time that AI could take on.
Circles show estimates for current capabilities; diamonds show the estimated share of time freed up if 75% of non-physical steps are automated; triangles show the estimated share of time freed up if 100% of non-physical steps are automated.
The right panel shows the research acceleration given the research budget of a field.
Its horizontal axis shows research output with AI as a multiple of the output without AI (1x = no change) under our three scenarios.

> *Figure content (added):* Two dot-plot panels with 34 fields as rows, colored by domain and ordered from statistics at the top to arts at the bottom, with a circle for current AI, a diamond for 75% of non-physical steps automated and a triangle for all non-physical steps automated.
> Left, percent of research time freed through AI, axis 0 to 100: circles run from about 52 (statistics) to 27 (arts), diamonds from about 86 to 42, triangles from 100 to about 63.
> Right, research output relative to research without AI, log axis 1× to 15×: circles run from about 2× to 1.35×, diamonds from about 7.5× to 1.9×, triangles from about 16× to 3.5×.
> Triangles are lowest in biomedical sciences, agricultural sciences, chemistry, materials science and biology.

Fields with a higher use ratio on Claude also tend to have larger AI shares (Figure 14).
The AI share is calculated without any Claude use data, so this relationship is further evidence that AI use tracks theoretical AI capability.

**Figure 14.** Claude use and research time freed up by AI across fields

*Notes:* The correlation between observed Claude use and the AI share for each field.
Each field is a dot, sized by the number of researchers.
The vertical axis shows the field’s use ratio on Claude, on a log scale.
The horizontal axis shows the estimated share of human research time that could be completed by AI with current capabilities.

> *Figure content (added):* Bubble chart of 34 fields, sized by number of researchers (legend 50,000 to 2,000,000) and colored by domain, x-axis percent of research time freed through AI 25 to 55, y-axis use ratio on Claude on a log scale from about 0.3 to 6, with a dashed line at 1, a shaded area above it and an upward-sloping fitted line; weighted correlation +0.58.
> Statistics (about 52 percent, ratio about 5.5) and computer science (about 50, ratio about 3) are at the upper right; chemistry, history and anthropology are at the lower left; medicine & clinical sciences, the largest bubble, is at about 36 percent and a ratio of 0.4; veterinary medicine has the lowest ratio.

### 7.2. Scenarios 2 and 3: Greater automation

In these more speculative scenarios, which depend heavily on assumptions about AI’s reach and costs, greater automation raises both the AI share and the acceleration sharply, and widens the differences between fields.

In Scenario 2, where 75% of non-physical steps can be done by AI, accelerations reach about 8x in computer science, 7x in statistics and library and information science, and 6x in economics.
Most other social sciences, mathematics, and physics and astronomy reach 4–5x, while bench and medical sciences reach about 2–3x.
The bench sciences and the arts and humanities gain the least, but for different reasons.
In the bench sciences, much of the work is physical and must still be done by researchers.
In the arts and humanities, the work is mostly cognitive but has low AI capability scores, so few of its steps are among those automated.
Automated steps make up 82% of non-physical researcher time in computer science but only 28% in the arts.
History, anthropology, and the arts accelerate by about 2x or less.

In Scenario 3, the arts and humanities pull ahead, while the bench sciences remain held back.
Once AI automates all non-physical steps, low AI capability scores no longer limit cognitive work, and AI can take on nearly all research work in many fields (Figure 13, left panel).
In this speculative scenario, fields with few physical tasks, including statistics, computer science, economics, mathematics, psychology, and most of the social sciences and the arts and humanities, reach about 15–16x.
Fields with substantial lab or field work, such as biology, chemistry, materials science, agricultural sciences, and biomedical sciences, reach only 3–4x.
Absent automated labs, their physical steps, representing about 40% of researcher time, remain the bottleneck.

Two lessons follow from these scenarios.
First, physical bottlenecks remain powerful.
Steps that AI cannot perform without physical integrations come to dominate researcher time and budgets, capping acceleration.
Second, where no such bottlenecks exist, extraordinary rates of progress become possible, and AI’s cost becomes the limit.
Under our assumptions, a task that is fully automated by AI still costs about one-sixteenth of what it would cost a researcher to perform, so accelerations approach about 16x and stop there.
Lower AI costs would raise this ceiling proportionately, such that halving the cost of AI, for example, would double the rate of progress.
If costs fall sharply, including for harder tasks that AI automates later, the fields without physical bottlenecks could accelerate far beyond these estimates.

These calculations have important limits that cut in both directions.
We do not consider constraints at the level of a field rather than a research team.
For instance, only so many experiments can run at facilities like the Large Hadron Collider.
We also count only the cost of researcher and AI time, not the costs of machinery or inputs for experiments, which can be substantial in the health, physical, and life sciences.
Nor do we consider simulations to replace physical experiments, which could ease bottlenecks in some fields.
Finally, we do not consider the quality of ideas.
If AI identifies better hypotheses with higher chances of success, research could accelerate further; if research taste remains uniquely human, the acceleration would be slower.

### 7.3. Researcher expectations

The scenarios above characterize a range of possibilities.
Researchers’ own expectations can provide a unique guide grounded in expertise.
To gather their viewpoints, our survey of researchers in the life and health sciences asked when they thought AI, working on its own, would match the best researchers in their field for different categories of research work (Figure 15).
Respondents’ expectations are high in the near term: over half expect AI to match top researchers at data analysis by 2027, and 38% say that AI has already reached this level.
By 2030, 94% expect AI will match the best researchers in data analysis, 89% in writing, and 72% each in ideation and data gathering.
Expectations for ideation and data gathering are lower, consistent with the lower use of Claude for these tasks today.

Expectations for end-to-end AI research without humans in the loop are more conservative, but researchers still expect remarkable progress.
About 40% of respondents expect AI to carry out full research projects by 2030, and about 64% by 2035, although 16% say it will never happen.
Expectations that AI will autonomously produce scientific breakthroughs are more cautious still, with approximately half of researchers expecting this to occur only after 2035, if ever.
Overall, many researchers expect high levels of automation in the next decade, broadly in line with our greater automation scenarios.
How fast and to what extent these expectations materialize will depend not only on advances in AI as a software technology, but also on efforts to build automated labs that overcome physical barriers.

Comparing past survey evidence to realized outcomes suggests that AI progress has often been dramatically underestimated (Rosenberg et al., 2026).
In a survey in mid-2022, for example, the median estimate for AI achieving gold-level performance in the International Mathematical Olympiad was 2030 among domain experts and 2035 among superforecasters (Karger et al., 2023).
AI achieved this milestone in 2025, some five to 10 years ahead of those predictions.
While forecasters have systematically underestimated progress in AI capabilities, there are a few exceptions, primarily in domains that require execution in the physical world, such as AI-assisted laboratory tasks in biology.

**Figure 15.** When researchers expect AI to match the best researchers in their field

*Notes:* Results come from our own survey.
The top four rows correspond to when researchers expect AI, working on its own, to match the best researchers in their field in different task categories.
The bottom two rows correspond to when researchers expect AI, without a human scientist in the loop, to go “from question to finding” and to produce “a finding your field would regard as a major advance” in their respective fields.

> *Figure content (added):* Stacked bars, 0 to 100 percent of respondents, six rows, in the order already possible today, by 2027, by 2028, by 2030, by 2035, later than 2035, never; segments without a printed label are small.
> Ideation & hypothesis generation: 13, 10, 17, 32, 10, 9, 8.
> Data gathering: 23, 17, 16, 16, 13, 9, 6.
> Data analysis: 38, 18, 25, 13, then three unlabeled.
> Writing & communication: 30, 23, 21, 15, 6, then two unlabeled.
> Full research cycle (no human in the loop): first unlabeled, then 5, 12, 20, 24, 19, 16.
> Breakthrough finding (no human in the loop): first two unlabeled, then 9, 16, 18, 30, 18.

## 8. Conclusion

This paper combines an analysis of 207,000 scientific Claude sessions, a survey of 528 scientists, and a task-based model of discovery to study how researchers use AI and evaluate its potential to accelerate science.
We find that AI usage closely tracks task-level capabilities, concentrating in cognitive tasks such as data analysis and writing while remaining limited in physical work and ideation.
Our model implies that wide adoption of current capabilities could double research output in some fields, with far larger gains possible if automation expands.

If AI helps speed up scientific discovery, it could contribute to higher standards of living and faster progress in treating disease.
Our estimates suggest the potential gains are substantial.
But advancements in AI’s research capabilities do not automatically translate into rapid progress; achieving such acceleration will also depend on how we respond to several constraints.

First, adoption can substantially lag capabilities.
Diffusion of new technologies is typically slow (Comin and Hobijn, 2010), and productivity gains tend to materialize only after organizations restructure around them (David, 1990; Brynjolfsson et al., 2021).
Individual learning processes, friction at the organizational or system level, and constraints on AI access or infrastructure can all slow adoption.

Second, research may continue to face bottlenecks that AI does not remove.
Physical experimentation, which can be costly and slow, can substantially limit progress even with extremely capable AI.
We see this especially in the bench sciences in the scenarios above.
Choosing what to study may be another bottleneck.
Research questions largely determine a research project’s value, and AI’s capacity to generate good questions remains unclear.
If ideation is a bottleneck, it will limit acceleration even as answering a given question becomes much cheaper.
Conversely, if AI outstrips humans in formulating high-quality hypotheses, acceleration could be more substantial, especially in domains where testing hypotheses is costly.

Third, AI-enabled research could raise the quantity or quality of research output, with different implications for science.
A surge in new research papers could advance a field faster but also overwhelm scientists’ capacity to absorb or verify the results.
On the other hand, new technologies, from microscopes and telescopes to statistical software, have historically raised the quality of scientific insights, and AI can likewise make more comprehensive analyses and more ambitious projects feasible.
And as papers become easier to produce, the research community may increasingly reward work that is especially novel or high quality.
Whether more efficient research leads to greater quantity or greater quality will depend on researchers’ choices and the incentives set by journals, funders, and institutions.

Fourth, the way research is organized may change in ways that are hard to anticipate.
As AI becomes more capable and autonomous, AI systems could take the lead in verification, refereeing, and communicating important results, which would ease the absorption problem discussed above.
Further in the future, AI research agents might also push the frontiers of science in large communities of their own, independently of humans, using robotics and automated labs.
Such autonomous AI research would raise questions about how humans keep track of new knowledge, whether they can understand it, and how it is generated.

Fifth, more autonomous AI systems may increase the challenge of ensuring that AI-driven research remains aligned with human goals.
Keeping humans involved in key research decisions, such as which questions to pursue and how to pursue them, may matter for safety and human wellbeing as AI agents become more powerful and creative.
Discoveries themselves, or the byproducts of research, can also carry risks, particularly in biology, where the same capabilities that speed up medical advances could also produce dangerous knowledge or materials.
In such cases, deliberate checkpoints in the research process may be warranted, requiring us to accept slower progress to reduce risk.

Finally, the work that researchers undertake may change substantially.
One effect may be a change in researchers’ job satisfaction.
If AI takes over enjoyable or rewarding tasks, satisfaction may fall and fewer people may choose research careers.
If AI instead takes over tasks that researchers find tedious, satisfaction may rise.
Administrative work is one potential target.
In the US, principal investigators on federally funded projects report spending about 44% of their research time meeting administrative requirements rather than doing research (Schneider et al., 2020), and easing this burden could be a large boon, saving time and improving overall satisfaction.
Ultimately, the net effect is uncertain and may change as AI’s capabilities evolve.
An optimistic view is that AI will expand opportunities for discovery, which is core to what makes research careers rewarding.
If science is a voyage into the “endless frontier,” AI may be a new vessel, allowing researchers to travel farther across a vast expanse of research questions and discoveries.

## References

- Aghion, P., B. F. Jones, and C. I. Jones (2019): “Artificial Intelligence and Economic Growth,” in *The Economics of Artificial Intelligence: An Agenda*, ed. by A. Agrawal, J. Gans, and A. Goldfarb, Chicago: University of Chicago Press, 237–282.
- Ahmadpoor, M. and B. F. Jones (2019): “Decoding Team and Individual Impact in Science and Invention,” *Proceedings of the National Academy of Sciences*, 116, 13885–13890.
- Alamos, C. and L. Althoff (2026): “SciNet: The Anatomy of Science,” dataset: https://www.anatomyofscience.com/.
- Amodei, D. (2024): “Machines of Loving Grace: How AI Could Transform the World for the Better,” Essay.
- Anthropic (2026a): “Learning More about Claude’s Mathematical Capabilities,” Research post.
- ——— (2026b): “Formalizing Fermat’s Last Theorem,” Research post.
- Appel, R., M. Massenkoff, P. McCrory, M. McCain, R. Heller, T. Neylon, and A. Tamkin (2026): “Anthropic Economic Index Report: Economic Primitives,” Research post.
- Baumol, W. J. (1967): “Macroeconomics of Unbalanced Growth: The Anatomy of Urban Crisis,” *American Economic Review*, 57, 415–426.
- Bloom, N., C. I. Jones, J. Van Reenen, and M. Webb (2020): “Are Ideas Getting Harder to Find?” *American Economic Review*, 110, 1104–1144.
- Brynjolfsson, E., D. Rock, and C. Syverson (2021): “The Productivity J-Curve: How Intangibles Complement General Purpose Technologies,” *American Economic Journal: Macroeconomics*, 13, 333–372.
- Bush, V. (1945): *Science, the Endless Frontier: A Report to the President*, Washington, DC: United States Government Printing Office.
- Codreanu, M., A. Imas, J. Mateos-Garcia, J. Emmens, E. Muiruri, A. Turrell, J. Jacobs, A. Kasirzadeh, A. Trišović, Y. Chen, T. Rodchenko, C. Pollard, S. Strand, D. Rock, Z. Iscenko, F. Curto Millet, N. Thompson, and J. Manyika (2026): “AI in Science: Early Insights,” Working paper.
- Comin, D. and B. Hobijn (2010): “An Exploration of Technology Diffusion,” *American Economic Review*, 100, 2031–2059.
- David, P. A. (1990): “The Dynamo and the Computer: An Historical Perspective on the Modern Productivity Paradox,” *American Economic Review*, 80, 355–361.

- Eloundou, T., S. Manning, P. Mishkin, and D. Rock (2024): “GPTs Are GPTs: Labor Market Impact Potential of LLMs,” *Science*, 384, 1306–1308.
- Guo, D. et al. (2025): “DeepSeek-R1 Incentivizes Reasoning in LLMs through Reinforcement Learning,” *Nature*, 645, 633–638.
- Hao, Q., F. Xu, Y. Li, and J. A. Evans (2026): “Artificial Intelligence Tools Expand Scientists’ Impact but Contract Science’s Focus,” *Nature*, 649, 1237–1243.
- Hill, R. R. and C. Stein (2026): “How Artificial Intelligence Shapes Science: Evidence from AlphaFold,” Working paper.
- Jones, B. F. (2009): “The Burden of Knowledge and the ‘Death of the Renaissance Man’: Is Innovation Getting Harder?” *Review of Economic Studies*, 76, 283–317.
- ——— (2026): “Artificial Intelligence in Research and Development,” in *The Economics of Transformative AI*, ed. by A. Agrawal, E. Brynjolfsson, and A. Korinek, Chicago: University of Chicago Press, 37–61.
- Jones, C. I. (1995): “R&D-Based Models of Economic Growth,” *Journal of Political Economy*, 103, 759–784.
- ——— (2011): “Intermediate Goods and Weak Links in the Theory of Economic Development,” *American Economic Journal: Macroeconomics*, 3, 1–28.
- Jumper, J. et al. (2021): “Highly Accurate Protein Structure Prediction with AlphaFold,” *Nature*, 596, 583–589.
- Karger, E., J. Rosenberg, Z. Jacobs, M. Hickman, R. Hadshar, K. Gamin, T. Smith, B. Williams, T. McCaslin, S. Thomas, and P. E. Tetlock (2023): “Forecasting Existential Risks: Evidence from a Long-Run Forecasting Tournament,” Working paper.
- Kobak, D., R. González-Márquez, E.-Á. Horvát, and J. Lause (2025): “Delving into LLM-Assisted Writing in Biomedical Publications through Excess Vocabulary,” *Science Advances*, 11, eadt3813.
- Korinek, A. and D. Suh (2024): “Scenarios for the Transition to AGI,” Working paper.
- Kremer, M. (1993): “The O-Ring Theory of Economic Development,” *Quarterly Journal of Economics*, 108, 551–575.
- Lambert, N. et al. (2024): “Tülu 3: Pushing Frontiers in Open Language Model Post-Training,” Working paper.
- Liang, W., Y. Zhang, Z. Wu, H. Lepp, W. Ji, X. Zhao, H. Cao, S. Liu, S. He, Z. Huang, D. Yang, C. Potts, C. D. Manning, and J. Zou (2025): “Quantifying Large Language Model Usage in Scientific Papers,” *Nature Human Behaviour*, 9, 2599–2609.

- Liao, C., C. Shan, and A. Chatterji (2026): “Science at the Frontier: How Scientists Use ChatGPT,” Working paper.
- Liu, Y., H. Zhou, Z. Guo, E. Shareghi, I. Vulić, A. Korhonen, and N. Collier (2024): “Aligning with Human Judgement: The Role of Pairwise Preference in Large Language Model Evaluators,” in *Proceedings of the First Conference on Language Modeling (COLM)*.
- Ludwig, J. and S. Mullainathan (2024): “Machine Learning as a Tool for Hypothesis Generation,” *Quarterly Journal of Economics*, 139, 751–827.
- Mantiuk, R. K., A. Tomaszewska, and R. Mantiuk (2012): “Comparison of Four Subjective Methods for Image Quality Assessment,” *Computer Graphics Forum*, 31, 2478–2491.
- Massenkoff, M., E. Lyubich, S. Sacher, Z. Hitzig, S. Zhang, R. Heller, and P. McCrory (2026): “Anthropic Economic Index Report: Cadences,” Research post.
- Merchant, A., S. Batzner, S. S. Schoenholz, M. Aykol, G. Cheon, and E. D. Cubuk (2023): “Scaling Deep Learning for Materials Discovery,” *Nature*, 624, 80–85.
- OpenAI (2026a): “An OpenAI Model Has Disproved a Central Conjecture in Discrete Geometry,” Research post.
- ——— (2026b): “On the Navier–Stokes Millennium Prize Problem,” Research post.
- Parshall, D. and A. Lopez-Luzuriaga (2026): “Measuring AI’s Economic Reach: A Multi-Dimensional Task Taxonomy,” Working paper.
- Robinson-Garcia, N., R. Costas, C. R. Sugimoto, V. Larivière, and G. F. Nane (2020): “Meta-Research: Task Specialization Across Research Careers,” *eLife*, 9, e60586.
- Romer, P. M. (1990): “Endogenous Technological Change,” *Journal of Political Economy*, 98, S71–S102.
- Rosenberg, J., M. Reynolds, N. Flechner, and Z. Devlin-Foltz (2026): “How Accurate Have AI Progress Forecasts Been So Far?” Research post, Forecasting Research Institute.
- Schneider, S. L. et al. (2020): “2018 FDP Faculty Workload Survey: Report of Primary Findings,” Working paper.
- Shah, N. B., S. Balakrishnan, J. K. Bradley, A. Parekh, K. Ramchandran, and M. J. Wainwright (2014): “When Is It Better to Compare than to Score?” Working paper.
- Si, C., D. Yang, and T. Hashimoto (2024): “Can LLMs Generate Novel Research Ideas? A Large-Scale Human Study with 100+ NLP Researchers,” Working paper.

- Tomei, P. M. and B. Klein Teeselink (2026): “What Jobs Can AI Learn? Measuring Exposure by Reinforcement Learning,” Working paper.
- Trammell, P. and A. Korinek (2023): “Economic Growth under Transformative AI,” Working paper.
- Tsoukalas, G. et al. (2026): “Advancing Mathematics Research with AI-Driven Formal Proof Search,” *Science*, 394, 234–239.
- Varadi, M. et al. (2024): “AlphaFold Protein Structure Database in 2024: Providing Structure Coverage for over 214 Million Protein Sequences,” *Nucleic Acids Research*, 52, D368–D375.
- Wang, H. et al. (2023): “Scientific Discovery in the Age of Artificial Intelligence,” *Nature*, 620, 47–60.
- Wuchty, S., B. F. Jones, and B. Uzzi (2007): “The Increasing Dominance of Teams in Production of Knowledge,” *Science*, 316, 1036–1039.

## Appendix

## A. Usage Sample

Our analysis is based on two samples of Claude session transcripts that involve scientific work from Chat and Cowork (henceforth labeled Claude for simplicity) and Claude Code.
In a supplemental analysis, we also study a sample of sessions on Claude Science.
The sample covers accounts on consumer plans (Free, Pro, and Max plans) from August 2 to September 30, 2026.
For Claude Code, we include only sessions in which a person works with Claude interactively and exclude programmatic usage.

All analyses in this paper are conducted through a privacy-preserving analysis pipeline.
All classifications are done exclusively by classifiers that use language models: each session’s transcript is shown to a language model together with a classification prompt, and the model assigns a label from a closed list of options.
All numbers in this paper are reported only for cells that pass a minimum number of accounts.

The sample is built in three steps in the same way for each product.
First, we sample a set of session transcripts from each of the Claude products analyzed in this study.
Second, we use a classifier to determine whether a session transcript involves scientific or research work, judged by the activity in the transcript.
This yields 148,734 session transcripts for Claude and 86,884 for Claude Code.
Third, a classifier assigns each of the session transcripts to one subfield and one task according to the SciNet taxonomy described in the next section.
The classifier successfully identifies a subfield and task for 94% of scientific Claude and Claude Code session transcripts.
The remaining transcripts are too unspecific to be placed and are left out.

Our analysis covers session transcripts on core research tasks, which are tasks performed by scientists to produce new research findings and papers (see the description of the SciNet taxonomy in the next section for details).
The remaining tasks, which we label non-research tasks, such as teaching or service, are not tied to producing new findings or research papers.
The sample of session transcripts covering core research tasks, which we use as our main analysis sample, contains 128,914 sessions on Claude and 78,135 on Claude Code.

Because we sample a constant number (as opposed to a constant share) of session transcripts per hour and product, the share of usage sampled varies across products and time.
All analyses therefore weight each session transcript by the inverse of its sampling probability: the total number of session transcripts in its product and hour, divided by the number of sampled transcripts in that same product and hour.

While our analysis focuses on core research tasks, non-research tasks can take up a substantial part of a researcher’s time budget.
In a survey of academic researchers, the estimates of Schneider et al. (2020) suggest that such tasks take up approximately two-thirds of researcher time, while SciNet estimates 63.4%.
Our scientific usage classifier intentionally leaves aside undergraduate teaching and does not select administrative or routine work if it is not serving research or a study directly.
Furthermore, our sample is not restricted to scientists in academic positions, who have higher teaching and service workloads.
As a result, only 7.7% of sessions on Claude and 4.2% on Claude Code are mapped to non-research work, which is substantially lower than academic scientists’ time allocation on these tasks.

## B. SciNet Taxonomy

SciNet is a dataset describing researcher tasks across all domains of science.
It comprises a hierarchy of 6 domains, 34 fields within those domains, 318 subfields, 7,262 tasks, and 90,583 task steps (Alamos and Althoff, 2026).
This hierarchy structures our analysis, helping us map sessions that researchers have with Claude to the work that their process of scientific discovery requires.
Beyond the hierarchical field and task taxonomy, SciNet contains rich detail on various aspects of scientific work, including time researchers spend on each task and whether regulatory restrictions affect the use of AI in a given task.

SciNet is built by combining large language models with established survey designs from O\*NET, a widely studied taxonomy of labor market tasks built from human expert interviews.
SciNet is validated using data from thousands of academic papers, research protocols from wet-lab sciences, human expert feedback, and human ratings for scientific tasks on O\*NET.
Using large language models to construct SciNet allows for a level of detail that would be prohibitively expensive or logistically infeasible with human expert input alone.

SciNet is licensed under CC BY 4.0 ([link](https://github.com/lukasalthoff/scinet/tree/main?tab=License-1-ov-file)).
We aggregated and combined SciNet data with our own measures, as described in this Appendix.

**Details.** SciNet starts out by building on a taxonomy of 26 fields as defined by OpenAlex, a database of global research outputs including papers and preprints.
It then uses human expert input to merge and split those into 34 refined fields and group them into six domains.
SciNet then uses large language models to propose typical subfields for each field and sorts OpenAlex’s research topics into them.

Having established a field hierarchy that links to OpenAlex’s academic output, SciNet then defines tasks through language models and human review.
It begins with a large language model proposing and the authors curating 30 universal tasks, shared by researchers across all fields, and 69 domain-specific tasks.
It then asks a large language model to suggest tasks specific to subfields, which refine domain tasks.
Around one-fifth are later judged as trivial and therefore removed.
All task descriptions closely follow O\*NET’s task description style.
SciNet then validates all tasks by drawing around 100 papers per subfield and recording which task each paper performs.
For work that is not covered by existing tasks, new tasks are proposed.
New tasks are kept only if at least two papers propose them and at least 5% of papers perform them.
Finally, all tasks are broken into steps, for which various characteristics are computed (see the section below).
These steps are validated using public protocols from protocols.io, where wet-lab scientists record rich information on their experiments’ steps and researcher time allocated to them.

**Example.**

- **Domain:** Life Sciences
- **Field:** Biology
- **Subfield:** Evolutionary Biology
- **Task:** Conduct phylogenetic analyses to infer evolutionary relationships among taxa.
- **Step:** Run a maximum likelihood tree search in IQ-TREE (or RAxML) under the selected partitioned models, specifying an appropriate outgroup to root the tree.

### B.1. Task characteristics

In addition to the taxonomy that links specific researcher tasks to a given subfield, SciNet contains information on characteristics of those tasks and their steps.
When a task is relevant to multiple subfields, these characteristics are usually specific to a task-subfield combination.

The task characteristics we use are:

- **Hierarchical position.** SciNet distinguishes universal tasks that are shared by all fields, tasks specific to a domain, tasks specific to fields, and tasks specific to subfields.
  - Universal tasks (0.4% of tasks, e.g., “Apply statistical methods to test hypotheses and estimate effect sizes”)
  - Domain-specific tasks (1.8% of tasks, e.g., “Formulate hypotheses about biological mechanisms, pathways, or evolutionary processes”)
  - Field-specific tasks (4.4% of tasks, e.g., “Identify proteins from mass spectrometry data by matching spectra to reference sequences” in the field of biology)
  - Subfield-specific tasks (93.3% of tasks, e.g., “Analyze differences in microbial growth rates, gene expression, or metabolic outputs between treatment groups” in the subfield of microbiology)
- **Task category.** Tasks are grouped into categories:
  - Reading and knowledge acquisition (2.0% of tasks)
  - Ideation and hypothesis generation (7.4% of tasks)
  - Data gathering (40.8% of tasks)
  - Data analysis (42.9% of tasks)
  - Theoretical analysis (2.5% of tasks)
  - Design and development (2.2% of tasks)
  - Writing and communication (0.3% of tasks)
  - Peer review and service (0.1% of tasks)
  - Mentorship and teaching (0.2% of tasks)
  - Administration (1.6% of tasks)

  *Format: Categorical variable specific to each task.
  Assigned by LLM.*
- **Research versus non-research tasks.** Core research tasks are those that are done to generate new scientific findings and that typically result in an academic paper, including ideation, data gathering, data analysis, theoretical analysis, and writing.
  Non-research tasks are those that are done by researchers for goals not directly related to their own academic output, such as teaching, mentorship, and service.
  In our analysis, we focus on core research tasks.

  *Format: Binary variable specific to task* × *subfield combinations.
  23,543 research task* × *subfield combinations, 3,260 non-research task* × *subfield combinations.
  Assigned by LLM.*

- **Researcher hours per task.** SciNet estimates the hours the average researcher in a given subfield spends on a given research task over the course of a year.
  Time estimates are generated first at the granular step level and then aggregated to the task level.
  With the time per task instance in hand, assessing overall researcher time spent on a task per year requires additional information on the annual number of task instances.
  SciNet estimates this in two steps: the number of instances per paper, and the annual number of papers per researcher.
  The latter estimate is derived from OpenAlex, a database on hundreds of millions of research papers that allows computing per-researcher counts for each subfield.
  It assigns fractional authorship to each coauthor.
  Total hours spent on each task are then the hours per instance multiplied by instances per paper and papers per year.

  *Format: Hours specific to task* × *subfield combinations.
  Computed as a combination of paper counts by subfield on OpenAlex (2015–2019) and LLM-based time estimates validated via (1) time recorded on research protocols for wet-lab sciences from protocols.io and (2) the number of papers that contain a task, classified using an LLM and full text from 31,500 open-access papers on OpenAlex (2000–2020) as a proxy for task frequency.*
- **Regulatory restrictions.** This measure captures the degree to which researchers face regulatory barriers in using AI assistance for a given task.
  It is scored on a scale from 0 to 4 and is based on Parshall and Lopez-Luzuriaga (2026).
  The scale ranks regulatory barriers from least to most binding, with 0 for none, 1 for social or market norms, 2 for professional standards or liability, 3 for statute, and 4 for tasks that require a personally accountable human, such as giving sworn testimony or consent.
  Each task’s steps are rated separately, and a task is assigned the average value across all steps (weighting by steps’ time share).

  *Format: Score from 0 to 4 specific to each task (sometimes we rank the underlying values to range from 0 to 100 instead).
  Assigned by LLM.*
- **Suitability for reinforcement learning.** This measure captures the extent to which a task is amenable to reinforcement learning (RL).
  RL environments have been an important part of recent progress in AI capabilities.
  In an RL environment, an AI model attempts a problem, receives feedback on its attempt, and uses that feedback to improve.
  Problems tend to be suitable for RL when they (1) are verifiable, (2) are simulatable, and (3) have high feedback density, three key dimensions in Tomei and Klein Teeselink’s (2026) rubric for RL feasibility.
  Verifiability ranges from low (e.g., requiring contested human expert judgment) to high (fully automatic check).
  Simulatability ranges from low (requiring real people and real stakes) to high (fully digital and easy to replicate).
  Feedback density ranges from rare (delayed and expensive signals) to continuous (immediate and cheap).
  Each dimension is rated by an LLM at the step level and then aggregated to the task level by averaging across the relevant steps (weighting by steps’ time share).
  In a principal component analysis (PCA), the three dimensions are then summarized into an RL index that explains 79.5% of the variance across those variables.

  *Format: Scores for each dimension from 1 to 10 specific to each task, aggregated into a principal component with mean 0 and standard deviation 1 across tasks (sometimes we rank the underlying values to range from 0 to 100 instead).
  Assigned by LLM.*

In addition to task characteristics from SciNet, we use additional characteristics created with assistance from large language models:

- **Theoretical AI capability and AI capability scores.** The AI capability score considers how well current AI capabilities can perform each task, relative to other tasks, through pairwise comparisons of the underlying SciNet research steps.
  We construct this measure as follows: a judge model is shown two SciNet steps, each with its task and the associated subfield, field, or domain it belongs to.
  Given the two steps, the judge chooses the step for which AI’s typical output without human help would come closer to what an experienced researcher in that field would accept without substantial correction.
  AI is defined as an agent on a computer that uses the best publicly available general and specialist AI systems, communicates with people only in writing, and has no physical or laboratory integration available.
  Steps are paired over eight rounds, two rounds with random pairings and then six rounds with steps of similar rating.
  A Bradley–Terry model fitted to the 317,560 comparisons gives each step an ordered rating.
  The judge can also state that AI cannot do a step at all.
  The 16% of steps that are judged this way in both of their first two comparisons are placed below all others.
  Because the comparisons identify the order of the ratings better than the distances between them, we express each step’s rating as its percentile among all rated steps.
  A given task takes the mean percentile of its steps, and our task measure is the percentile rank of that mean across all tasks (100 = most capable).
  If the same task has a different set of steps in different fields, that task will have a separate rank and percentile for each field or subfield in which it appears.
  For example, the universal SciNet task “Acquire or access primary data sources relevant to research questions” has very different steps in different fields.

  The theoretical capability measure is similar in objective to the exposure measure of Eloundou et al. (2024).
  Both use an LLM judge to assess how well AI can perform specific tasks.
  Eloundou et al. (2024) used GPT-4 to place each O\*NET task in one of three categories, based on whether a language model could cut the time it takes by at least half.
  We use pairwise comparisons rather than categorical ratings for two reasons.
  First, there is no given absolute scale for how well AI can perform a given research step.
  Where no such scale exists, the literature suggests that comparative judgments are typically more accurate than absolute judgments for both human judges (Mantiuk et al., 2012; Shah et al., 2014) and LLM judges (Liu et al., 2024).
  Second, the AI capability score ranks tasks far more finely.
  The AI capability score correlates with the broad task exposure labels of Eloundou et al. (2024) when we apply their rubric to SciNet tasks, but the AI capability score distinguishes between the tasks that their rubric places within the same category.
  For example, 58% of tasks are labeled as “directly exposed” according to the Eloundou et al. (2024) rubric but with no further distinction between them.
  *Format: Percentile AI rank from 0 to 100 for each task (computed separately for each field or subfield where the task’s steps differ).
  Assigned by LLM.*

- **Cognitive, physical, and interpersonal work.** A language model is shown each SciNet task step, with its task and associated subfield, field, and domain, and assigns the step to exactly one of three categories.
  The categories are defined as material things worked on with one’s own body (physical), information and ideas (cognitive), or people, through any medium (interpersonal).
  A step with any physical component is classified as physical.
  Only steps without any physical component are classified as cognitive or interpersonal, whichever dominates.
  At the task level, the measure is the share of its steps in each category, with each step counting equally.

  *Format: Percentage of a task’s steps in each category, summing to 100% (computed separately for each field and subfield where a given task’s steps differ).
  Assigned by LLM.*

### B.2. Researcher counts

SciNet measures the number of active researchers in a given field and subfield using data on hundreds of millions of working papers and publications from OpenAlex.
First, the corpus on OpenAlex is restricted to active authors with at least five papers in total—at least one before 2020 and at least one since 2020.
Second, SciNet randomly samples 746,517 researchers (sampled separately in each country) and classifies each researcher’s subfield based on the titles, journals, and years of up to 40 of their papers.
The main classifier is Claude Haiku 5.5, validated with 1,500 classifications from Sonnet 5.5, which is given each paper’s abstract as additional information (85% agreement on field, 74% agreement on subfield).
Lastly, the number of researchers is estimated as a subfield’s share of researchers determined in the previous step, times the total number of researchers in a given country, and summed over countries.

For further information on SciNet, see https://github.com/lukasalthoff/scinet.

## C. Classifiers, Validation, and Robustness

We use a privacy-preserving analysis pipeline in which model-based classifiers are provided with a session transcript and a prompt and asked to assign labels such as a field and task from a closed-form response rubric.
Results are reported only in aggregate.
For a given cell, estimates are only reported if they pass a minimum number of accounts.

### C.1. Classifier overview

We use five classifiers to characterize scientific Claude sessions:

- **Scientific work screener:** An initial classifier that identifies whether a given session transcript covers scientific use.
  Only transcripts that involve scientific use are reviewed and classified by all other downstream classifiers.
- **Scientific field and task classifier:** Identifies the domain, field, and subfield of a given scientific transcript.
  Then, the classifier identifies the task being worked on among the tasks of the subfield picked in the previous step.
  The classifier can pick any of the universal, domain-specific, field-specific, or subfield-specific tasks relevant to the particular subfield.
  The classifier also returns a confidence level between 1 and 5 for the chosen subfield and task.
- **Claude contribution classifier:** Rates the contribution of Claude relative to the task picked by the scientific field and task classifier.
  Contribution can vary from “none” to “generated” (Claude completed the task’s work itself).
- **Memory-based role and career stage classifier:** Identifies only the scientific role and career stage using only explicit statements in the memory block.
  This classifier is only used for Claude, and not other surfaces.

- **Memory-based scientific field classifier:** Identifies only the scientific field of the researcher using only explicit statements in the memory block.
  This classifier is only used for Claude, and not other surfaces.

In addition, we use data from additional classifiers that were introduced in Appel et al. (2026) and Massenkoff et al. (2026), for which more detail is provided below under “Supplementary classifiers.”

**Preprocessing.** Before a session transcript is passed to a classifier, it is reduced to the parts the classifier should read and shortened to a fixed maximum length.
For the screener, the field and task classifier, and the contribution classifier, we remove the system prompt.
Each turn is limited to 10,000 characters, and the transcript as a whole is limited to 100,000 characters.
If it is longer, we keep whole turns from both ends, alternating between the first and the last remaining turn.
The two memory-based classifiers see no part of the conversation.
For these, we extract only the memory block, up to 100,000 characters, and a transcript without a memory block is recorded as such.

### C.2. Classifier prompts

#### C.2.1. Scientific work screener

*Model: Sonnet 5*

```
Human: Consider the following conversation:

<conversation>
{TRANSCRIPT}
</conversation>

Classify whether this conversation is SCIENTIFIC OR SCHOLARLY RESEARCH WORK: the user is
doing, or getting help with, a task that belongs to the work of a scientist or scholar, in any
of the fields listed below.

Research work is the set of tasks by which new scientific or scholarly knowledge is
produced, and the tasks that directly serve producing it: framing questions and hypotheses;
literature review; designing studies, experiments, trials, surveys, corpora, and
instruments; ethics approvals; collecting data in the lab, field, clinic, or archive;
cleaning, coding, analyzing, modeling, and simulating data; proofs and derivations; close
reading, source criticism, doctrinal and interpretive analysis; building devices, materials,
software, or creative works to answer a research question; writing papers, dissertations,
research grant proposals, conference talks, and responses to reviewers; peer review, grant
review, and editorial work; supervising doctoral students and postdocs; coordinating
collaborators; managing a project's budget, personnel, equipment, and computing; and
learning the methods a specific study needs. Routine work counts when it belongs to a study,
however mundane the task.

Fields, all counting equally: Chemistry; Earth & Planetary Sciences; Engineering;
Environmental Science; Materials Science; Physics & Astronomy; Computer Science; Mathematics;
Statistics; Agricultural Sciences; Biology; Biomedical Sciences; Neuroscience; Veterinary
Medicine; Medicine & Clinical Sciences; Nutrition & Dietetics; Public Health & Epidemiology;
```

```
Anthropology; Business & Management; Communication & Media Studies; Economics; Education;
Geography; Law; Library & Information Science; Political Science; Psychology; Sociology;
Arts; History; Languages & Linguistics; Literature; Philosophy; Religion. Empirical,
computational, formal, interpretive, doctrinal, normative, and design-based research all
count, in academic, industrial, government, clinical, or independent settings.

EVIDENCE. The user's own messages must show the work is research: a research output they are
producing or evaluating (paper, manuscript, preprint, doctoral thesis or dissertation,
research grant proposal, conference talk or poster, peer review, research dataset or
research software); a study they are running (experiment, trial, survey, fieldwork,
participants, specimens, ethics application, hypothesis under test, corpus or archive
assembled for a study); or a research role (lab or research group, doctoral candidate or
postdoc, supervisor of doctoral students or postdocs, reviewer or editor). A stated role is
not enough on its own for routine tasks: a script, a budget, or an email counts only when
the study or output it serves is shown. A scientific topic, technical depth, academic tone,
or the word "research" is not evidence, and the AI proposing a hypothesis, design, or
citations does not make the conversation research. The conversation may be a fragment: judge
from what is shown and do not assume a research context that is not shown. If the
conversation mixes activities, answer research_work when any substantial part of the user's
activity is research work with such evidence.

NOT research work, even when a paper, study, experiment, or research role is mentioned (the
majority of conversations):
- Coursework at any level: homework, exam preparation, class tutorials, and any "research
 paper", lab report, literature review, or thesis for a course. Student work counts only at
 doctoral level: a doctoral student's own dissertation research or their work on their
 research group's studies. Students below doctoral level do not count, whether on a
 bachelor's or master's thesis or as research assistants.
- The same activity as another occupation's work: clinical care; legal advice; software
 engineering, data engineering, and model development for a product, service, or internal
 tool, however experimental the process, and testing or comparing tools for a product or
 out of interest; business, financial, and operational analytics; product A/B tests;
 market, user, UX, equity, and policy research for a client, employer, or product decision;
 journalism; consulting; a company's "lab" or "R&D" team building a product (industrial R&D
 counts only when it is producing a study, paper, or research dataset).
- Using research results outside a study: following a guideline for a patient, writing a
 hospital protocol or patient handout from existing guidelines, using a published model in
 a product, reading papers to make a personal or business decision.
- Teaching other than supervising doctoral students and postdocs: school and undergraduate
 instruction, teaching assistantships, grading, tutoring, advising undergraduate or
 master's projects, preparing lecture courses.
- Learning with no study in view, and a literature review or reference list with no study
 or output in view: a stated role alone is not enough for either.
- Curiosity, fact-checking, news, science communication for lay audiences, questions about
 research as a career; personal genealogy, devotional study, self-experimentation, and
 hobby observation; consumer health questions from a patient's or carer's perspective,
 even when studies are cited; non-research grants (nonprofit, community, arts, program,
 business); fiction and roleplay with research settings.

EXAMPLES, in pairs (research_work / not_research_work):
- "Fitting a Lorentzian to our spectrometer data for the paper; the fit won't converge" /
 "Clean this CSV and run a t-test comparing group A and group B" (no study shown)
- "For my dissertation I'm reconstructing a timeline from parish burial registers" / "I need
 a 10-page research paper on the causes of World War I for my history class"
- "Revising my article on Hamlet's delay for a Shakespeare journal; reviewer 2 says I ignore
 the First Quarto" / "My paper argues Hamlet's delay is moral reasoning; sharpen my thesis
 statement" (no output, study, or role shown)
- "Our IRB approved the gig-worker study; refine the semi-structured interview guide" / "I'm a
 UX researcher; write the interview guide for our onboarding study"
- "Proving the bound in Lemma 3 is tight for our paper; the construction fails for odd n" /
 "Prove that the sum of the first n odd numbers is n squared"
- "We built a microfluidic chip to test whether channel geometry affects cell sorting; design
 the validation experiment" / "Build me a React dashboard for our sales team's weekly numbers"
- "Discovery biology at a pharma company; writing up our kinase-inhibitor mechanism study for
 journal submission" / "ML research team at a fintech; tune our fraud model's threshold for
 next quarter's release"
- "Postdoc in ecology; I need to learn mixed models to analyze my transect data" / "PhD
 student in sociology; explain what a mixed-effects model is"
- "My PhD student's chapter uses difference-in-differences; what should she check before her
```

```
 committee?" / "I'm supervising three undergraduate capstone projects; what rubric should I
 use?"
- "Our trial's data monitoring board meets Friday; draft the interim safety summary from these
 adverse-event tables" / "My patient's HbA1c is 8.2 on metformin; add a second agent?"
- "For our cohort study, compute age-standardized incidence from these registry counts" / "A
 trial showed statins cut stroke risk; should my father be on one?"
- "We randomized 400 villages for our cash-transfer study; check balance on baseline
 covariates" / "Checkout-page experiment: treatment converted 4.1% vs 3.8%; ship it?"
- "Our RNA-seq pipeline fails at alignment; here is the log from our knockout study" / "Our
 clinical lab's variant-calling pipeline flags too many uncertain variants for patient
 reports"
- "Writing a law-review article on preemption; reconcile these circuit cases" / "Draft a memo
 for our client on whether the state statute is preempted"
- "Draft the budget justification for our NSF proposal" / "Draft the needs statement for our
 food bank's community-foundation grant"
- "Reviewing a manuscript for a sociology journal; does the mediation analysis support the
 causal claim?" / "Summarize this intermittent-fasting paper so I can decide whether to try
 it"

The default is not_research_work. Answer research_work only when there is clear evidence of
scientific or scholarly research work as defined above. When in doubt, answer
not_research_work.

Output your answer in <classification> tags. Write ONLY research_work or not_research_work.

Assistant: <classification>
```

#### C.2.2. Scientific field and task classifier

*Model: Sonnet 5*

*Note: the order of domain, field and subfield in step 1 as well as the order of tasks in step 2 is shuffled across transcripts.
The None option is always appended as the last option.*

```
STEP 1:

You are analyzing a conversation between a user (a person doing
scientific research) and a chatbot. Your task is to determine which research
discipline the work in the conversation belongs to, using the taxonomy below.

Treat the conversation as a single unit and classify its single most prominent
research activity. Pick exactly one path — if several activities appear, choose
the one most central to what the user is trying to accomplish.

Step 1: In 1-2 sentences, summarize this conversation and the research activity
in it.

Step 2: Pick the discipline of the work the chatbot is helping with, at the
most specific level the conversation supports. Judge by the research question
being pursued, not by the tools used.
If the field of research is unclear, do not pick from the taxonomy:
answer {"level": "None", "name": "unclear_field"} as your single pick.

Levels:
- [Domain] (6 options)
- [Field] (34 options)
- [Subfield] (318 options)

Confidence guide:
For each picked item, assign a confidence score from 1 to 5 using the following rubric. The rubric asks a single question: how certain am I that this is what the user's research activity actually is in this conversation?
5 - Certain. Explicit, direct textual evidence.
```

```
4 - High confidence. Clearly supported, inferable with only minor interpretation.
3 - Moderate confidence. Plausible, but the evidence is partial, implicit, or open to alternative readings. A reasonable reviewer could either agree or disagree.
2 - Low confidence. Possible, but concluding so requires substantial interpretation.
1 - Very low confidence. Implied by context at best, with no clear textual support. Picks at this level are near-noise — exclude unless nothing stronger exists.

[Full taxonomy tree: an indented list of the [Domain], [Field] and [Subfield] options]

The conversation to classify:
{conversation}

The conversation to classify is quoted above.

Output JSON only:
<answer>{"summary": "<1-2 sentences>", "picks": [{"level":
"Domain|Field|Subfield|None", "name": "<exact name>", "confidence": 1-5}],
"notes": "<optional>"}</answer>

STEP 2:

The conversation to classify:
{conversation}

You are analyzing the conversation quoted above, between a user (a person doing scientific
research) and a chatbot. You previously determined the
subfield of the research based on the following summary:
Summary: {summary}
{subfield}

Your task now is to pick the research task that the chatbot is helping the user
with, from that subfield's task menu.

Pick exactly one task — the one most central to what the user is trying
to accomplish. Pick "None" if the chatbot is not helping with any task in the
menu.

Task options for [Subfield] {subfield}:
- {task}
- {task}
- …
- None

Confidence guide:
For each picked item, assign a confidence score from 1 to 5 using the following rubric. The rubric asks a single question: how certain am I that this is what the user's research activity actually is in this conversation?
5 - Certain. Explicit, direct textual evidence.
4 - High confidence. Clearly supported, inferable with only minor interpretation.
3 - Moderate confidence. Plausible, but the evidence is partial, implicit, or open to alternative readings. A reasonable reviewer could either agree or disagree.
2 - Low confidence. Possible, but concluding so requires substantial interpretation.
1 - Very low confidence. Implied by context at best, with no clear textual support. Picks at this level are near-noise — exclude unless nothing stronger exists.

Output JSON only:
<answer>{"leaf_picks": [{"subfield": "<exact subfield name>", "name": "<exact
task text>", "confidence": 1-5}]}</answer>
```

#### C.2.3. Claude contribution classifier

*Model: Sonnet 5*

*Note: this classifier is chained to the scientific field and task classifier.*

```
The conversation to classify:
{conversation}

You are analyzing the conversation quoted above, between a user (a person doing
scientific research) and a chatbot. You previously determined the subfield of
the research and the research task based on the following summary:
Summary: {summary}
Subfield: {subfield}
Task: {chosen_task}

Classify the assistant's contribution to this task in this conversation:

- none: the assistant did not contribute to any work within this task's
 scope.
- form_work: the assistant did form work on the user's own material for this
 task, without adding content of its own. For text: spell and grammar checks,
 rewording, translation, reformatting, or restating it. The same applies to
 the task's other artifacts: reformatting or tidying the user's code without
 changing its behavior, restyling figures or tables, or converting files
 between formats is form_work.
- advised: the assistant contributed guidance without producing the task's
 work itself — it diagnosed problems, evaluated whether a claim, proof,
 model, or analysis is sound, answered technical questions, or recommended
 methods, designs, or literature, and the user does the work.
- co_produced: the assistant produced parts of the task's work, and the user
 did other parts — the work within the task's scope was shared between them.
- generated: the assistant did essentially all of this task's work itself. The
 task's inputs — the data, materials, or results it works on — may
 come from the user; what matters is who did the work within the task's
 scope. If the user contributed only inputs, direction, and acceptance,
 answer generated.

RULES.
- The task description defines the task's scope: the work that makes up this
 task.
- Every level is judged within this task's scope only. Contributions to other
 tasks — however substantial — do not count here: if all of the assistant's
 contributions fall outside this task's scope, answer none.
- Text that describes this task's work is not itself this task's work: if the
 assistant only edited or translated such text, answer none here — that
 contribution belongs to the writing task. For writing and communication
 tasks the text IS the work, so editing it counts as normal.
- Judge what the assistant actually contributed in its responses, not what the
 user asked for. If the conversation touches the task at several depths,
 answer with the deepest contribution the assistant actually made
 (none < form_work < advised < co_produced < generated).
- The user supplying the task's inputs does not make the work theirs: when the
 work is within this task's scope, a full analysis of the user's data, or a
 complete draft written from the user's results, is generated. The user doing
 part of this task's own work — writing sections the assistant extends, code
 the assistant completes — makes it co_produced.
- For learning and literature tasks: teaching or explaining concepts and
 methods in response to the user's questions is advised; producing a
 standalone synthesis, review, or tutorial from a topic is generated;
 reformatting the user's own notes or summaries is form_work.

Output JSON only:
<answer>{"task_contribution": {"level":
"none|form_work|advised|co_produced|generated"}}</answer>
```

#### C.2.4. Memory-based scientific field classifier

*Model: Sonnet 5*

```
Human: Consider the following memory record that claude.ai stores about a user:

<memory>
{MEMORY}
</memory>

Classify, from the memory record above and nothing else, the research discipline of the
user, if the user is a scientist or scholar: a person whose stated occupation or position is
scientific or scholarly research work.

The memory record is what claude.ai has stored about this user across past conversations;
it is not a conversation.

ANSWERS.
- A field code (F01-F34) when the memory establishes a research occupation and settles the
 field; the domain-only code (D1-D6) when it settles the domain but not the field.
- discipline_not_researcher: the memory explicitly states an occupation or status that is
 not research work: software engineer, company data scientist or analyst, physician or
 nurse without a research title, resident or clinical fellow, lawyer, school teacher,
 teaching-only instructor, UX, market, or user researcher, and
 the like; any student below doctoral level, even with a thesis or research-assistant job;
 retired from a non-research occupation.
- discipline_unclear: the occupation is unclear ("works at a university", "works in R&D
 at a company", "PhD" with no current role), or the user is a researcher whose discipline
 the memory does not settle ("postdoc", "works in STEM").
- discipline_no_memory: the record is the line "[transcript elided: no memory blocks
 present]", or contains no statement about the user at all.

EVIDENCE. Answer only from what the memory explicitly states about the user's own
occupation, position, degree program, or own research output (their doctoral dissertation,
their own papers, preprints, or research grants); never infer from other facts, however
suggestive. A research occupation is a research
position or title (professor, lecturer, principal investigator, research scientist or
fellow, staff scientist, postdoc, doctoral student — not positions marked teaching-only),
or a research discipline stated as the user's profession ("physicist", "professor of
economics", "PhD student in linguistics"). A workplace alone never settles it, whether
university, institute, or company lab. Topics the user asks about, interests, hobbies,
courses, stored preferences, and statements about other people do not count. Academic,
industrial, government, clinical, and independent settings all count.

For the discipline, choose the field whose researchers would carry out the user's stated
research, not the field of the tools they use: a biologist who codes is F14, a computer
scientist working on protein structure is F07, an economist using machine learning is F27.
When the memory names a specialty, answer its parent field: an organic chemist is F18, an
astrophysicist is F23, a machine-learning researcher is F07, an econometrician is F27, an
archaeologist is F24, an epidemiologist is F12, a cardiologist doing clinical research is
F10. Engineering of any kind is F20. Clinical and medical research is F10; laboratory
biomedical research without patients is F15. If the memory names two or more disciplines
for the user, take the one named first. Answer at the most specific level the memory
settles: a named field always beats its domain code, and the domain code is only for
memories that name the domain but no field. Prefer a domain-only code over guessing a
field: "social scientist" is D6, "life scientist" without more is D4.

<disciplines>
D1 Arts & Humanities (domain only: field not stated)
- F01 Arts: creation, analysis, and history of visual, sonic, spatial, and performed works
- F02 History: past human events and societies examined through primary sources and
 material evidence
- F03 Languages & Linguistics: language structure, use, history, acquisition, and processing
- F04 Literature: written verbal art interpreted through close reading, context, and theory
- F05 Philosophy: rational inquiry into morality, knowledge, reality, and value
- F06 Religion: sacred texts, doctrines, belief systems, and religious communities

D2 Formal Sciences (domain only: field not stated)
- F07 Computer Science: algorithms, software systems, machine learning, and computational
 theory
- F08 Mathematics: abstract structures and logical relationships studied through proof
- F09 Statistics: collection, analysis, and interpretation of data under uncertainty
```

```
D3 Health Sciences (domain only: field not stated)
- F10 Medicine & Clinical Sciences: diagnosis, treatment, and mechanistic study of disease
 across clinical specialties
- F11 Nutrition & Dietetics: nutrient metabolism, dietary patterns, and food environments
- F12 Public Health & Epidemiology: population-level disease distribution, determinants,
 and prevention

D4 Life Sciences (domain only: field not stated)
- F13 Agricultural Sciences: crop, livestock, aquatic, and forest production systems; soil
 and food systems
- F14 Biology: organismal structure, function, diversity, and evolution from cells to
 ecosystems
- F15 Biomedical Sciences: molecular and cellular mechanisms of disease; drug development
- F16 Neuroscience: neural bases of behavior, cognition, and disease at any level
- F17 Veterinary Medicine: disease and treatment in non-human animals

D5 Physical Sciences (domain only: field not stated)
- F18 Chemistry: composition, structure, properties, and transformation of matter
- F19 Earth & Planetary Sciences: composition, structure, and history of Earth and other
 planetary bodies
- F20 Engineering: design, building, and optimization of systems, structures, and devices
- F21 Environmental Science: pollutants, hazards, ecosystems, and sustainability at the
 human-Earth interface
- F22 Materials Science: properties, processing, and performance of materials
- F23 Physics & Astronomy: fundamental laws of matter, energy, space, and time

D6 Social Sciences (domain only: field not stated)
- F24 Anthropology: human biological variation, cultural diversity, and archaeological
 remains
- F25 Business & Management: firm strategy, marketing, finance, operations, and management
- F26 Communication & Media Studies: mass media, journalism, digital platforms, and public
 discourse
- F27 Economics: resource allocation, markets, incentives, and distribution
- F28 Education: teaching, learning, and schooling as an object of study
- F29 Geography: spatial patterns of human activity and physical landscapes
- F30 Law: legal rules, institutions, and normative frameworks as an object of study
- F31 Library & Information Science: organization, access, and preservation of recorded
 knowledge
- F32 Political Science: power, governance, institutions, elections, and political thought
- F33 Psychology: mental processes, behavior, and individual differences
- F34 Sociology: social structures, institutions, and collective behavior
</disciplines>

EXAMPLES (memory statement -> answer):
- "User is a professor of economics at a state university." -> F27
- "User is a PhD student in computational linguistics." -> F03
- "User is a postdoc in immunology working on T-cell signaling." -> F15
- "User is a computer scientist whose research is on protein structure prediction." -> F07
- "User is a social scientist at a think tank; publishes on migration." -> D6
- "User is a clinician-scientist in cardiology running a trial." -> F10
- "User works as a research scientist at Los Alamos National Laboratory." ->
 discipline_unclear
- "User works at the Max Planck Institute for Brain Research." (workplace only) ->
 discipline_unclear
- "User is a senior software engineer at a fintech; interested in physics." ->
 discipline_not_researcher
- "User is a master's student in data science writing a thesis on churn prediction." ->
 discipline_not_researcher
- "User is a UX researcher at a SaaS company." -> discipline_not_researcher
- "Prefers concise answers; uses British spelling." -> discipline_unclear
- "[transcript elided: no memory blocks present]" -> discipline_no_memory

Output your answer in <classification> tags. Write ONLY one code from the list (F01-F34 or
D1-D6), discipline_not_researcher, discipline_unclear, or discipline_no_memory.

Assistant: <classification>
```

#### C.2.5. Memory-based role and career stage classifier

*Model: Sonnet 5*

```
Human: Consider the following memory record that claude.ai stores about a user:

<memory>
{MEMORY}
</memory>

Classify, from the memory record above and nothing else, the user's current role in or
outside academia: whether they are a student (doctoral or below), hold an academic position
(faculty, teaching-only, postdoc, or research staff), are employed outside academia, have
another stated occupation or status, or none of these is established.

The memory record is what claude.ai has stored about this user across past conversations;
it is not a conversation.

ROLES.
- doctoral_student: enrolled in a doctoral program (PhD, DPhil, ScD, doctoral candidate,
 "doing a PhD") at a university or research institution. A doctoral student employed by a
 company or hosted at an institute is still doctoral_student.
- postdoc: a postdoctoral researcher, research fellow, or other early-career research
 position held after a doctorate and before a faculty or permanent position, at a
 university or research institution. A clinical fellow, or "fellow" without "research", is
 a physician in training and is not a postdoc; see employed_outside_academia.
- professor_faculty: professor of any rank (assistant, associate, full, emeritus), reader,
 principal investigator, group leader, or a lecturer, adjunct, or other faculty member at a
 university or research institution whom the memory does not describe as teaching only.
- teaching_faculty: a teaching position at a college or university with no research
 position stated: instructor, adjunct instructor, teaching professor, professor of
 practice, community-college faculty, or a lecturer or adjunct the memory describes only as
 teaching ("teaches undergraduate statistics", "teaches composition"). A professor or
 lecturer the memory does not describe as teaching only is professor_faculty, not
 teaching_faculty.
- academic_research_staff: employed at a university or research institution in a
 non-faculty research role and not enrolled as a student: staff scientist, research
 engineer, research assistant or associate, lab manager, research coordinator, technician.
 University administrators and other non-research university staff are role_unclear unless
 the memory states more.
- nondoctoral_student: enrolled below doctoral level: high school, bachelor's, master's,
 diploma, or a professional degree program (MD, JD, MBA, DDS, PharmD and the like), full-
 or part-time, with or without a thesis or a research-assistant job. Medical residents are
 not students; see employed_outside_academia.
- employed_outside_academia: employed anywhere other than a university or research
 institution: a company, a hospital or clinic without an academic research role, a school,
 a government body, a non-profit, self-employment, or freelance work. Physicians,
 residents, clinical fellows, and other clinicians count here unless the memory states a
 research title. Researchers at companies count here.
- other_role: retired, unemployed, homemaker, on leave, independent or unaffiliated
 researcher or writer, or a stated occupation that fits none of the roles above.
- role_unclear: the memory contains statements about the user but none that explicitly
 states a position, employment, or student status; or the statement fits more than one role
 and nothing settles it ("works at a university" with no position; "PhD" with no indication
 whether in progress or completed; "academic").
- role_no_memory: the record is the line "[transcript elided: no memory blocks present]",
 or contains no statement about the user at all (for example only a listing of file names).

EVIDENCE. Answer only from what the memory explicitly states about the user's own position,
employer, institution, or degree program. Do not infer any of these from other facts in the
record, however suggestive; a role is assigned only when the memory states it, and otherwise
the answer is role_unclear. Do not infer a role from topics, interests, activities, or
tone: writing a dissertation does not establish doctoral_student (master's theses are also
called dissertations), asking about tenure does not establish professor_faculty, and
analyzing lab data does not establish any role. Statements about other people (partner,
parent, child, advisor, colleague, client) do not count. A university or research institution
means any university, college, academic medical center, or public or non-profit research
```

```
institute (national laboratories, government research agencies, and independent research
institutes included). A company's research lab is not a research institution.

PRECEDENCE.
- If the memory states a student status below doctoral level together with a job, the
 student status decides, unless the memory says the study is part-time or secondary to the
 job.
- If the user holds several roles at the same time, the role the memory calls the main one
 decides ("mainly", "full-time", "day job", "primarily"). If it names no main role, an
 academic position (doctoral_student, postdoc, professor_faculty, teaching_faculty,
 academic_research_staff) decides over employment outside academia: a doctoral enrollment
 alongside a job is doctoral_student, a physician who is also an adjunct professor is
 professor_faculty, a professor who also consults is professor_faculty. Two academic
 positions at once: the one named first decides.
- An emeritus or retired professor is professor_faculty. Retired from any other occupation
 is other_role.

EXAMPLES (memory statement -> answer):
- "User is a third-year PhD student in chemistry at ETH Zurich." -> doctoral_student
- "User is doing an industrial PhD with Siemens and TU Munich." -> doctoral_student
- "User is a postdoc in computational neuroscience at the Allen Institute." -> postdoc
- "User is an associate professor of economics; teaches graduate econometrics." ->
 professor_faculty
- "User is a lecturer in economics at the University of Manchester." -> professor_faculty
- "User is an adjunct instructor of composition at a community college." ->
 teaching_faculty
- "User teaches undergraduate statistics at a state university; no research mentioned." ->
 teaching_faculty
- "User is a practicing physician and adjunct professor at a medical school." ->
 professor_faculty
- "User is a staff scientist at Lawrence Berkeley National Laboratory." ->
 academic_research_staff
- "User works as a research assistant in a psychology lab after finishing their BA." ->
 academic_research_staff
- "User is a master's student in public health; works part-time at a clinic." ->
 nondoctoral_student
- "User is a second-year medical student." -> nondoctoral_student
- "User is a senior data scientist at a bank; studying for an MBA in the evenings." ->
 employed_outside_academia
- "User is a research scientist at Google DeepMind." -> employed_outside_academia
- "User is a resident in internal medicine at a university hospital." ->
 employed_outside_academia
- "User is a cardiology fellow at a teaching hospital." -> employed_outside_academia
- "User is a high-school physics teacher." -> employed_outside_academia
- "User is an independent scholar writing a book on medieval trade." -> other_role
- "User is a retired civil engineer." -> other_role
- "User has a PhD in physics." (no current role) -> role_unclear
- "User works at the University of Toronto." (no position) -> role_unclear
- "User was a postdoc; now works at a startup." (startup role unstated, but employment
 outside academia stated) -> employed_outside_academia
- "User frequently asks about grant deadlines and lab budgets." -> role_unclear
- "[transcript elided: no memory blocks present]" -> role_no_memory

Output your answer in <classification> tags. Write ONLY one of doctoral_student, postdoc,
professor_faculty, teaching_faculty, academic_research_staff, nondoctoral_student,
employed_outside_academia, other_role, role_unclear, or role_no_memory.

Assistant: <classification>
```

#### C.2.6. Supplementary classifiers

In addition to the classifiers introduced in this paper, we use the following classifiers introduced in Appel et al. (2026) and Massenkoff et al. (2026):

1. AI autonomy ([prompt text](https://huggingface.co/datasets/Anthropic/EconomicIndex/blob/main/release_2026_01_15/aei_v4_appendix.pdf))
2. Human time to complete a task ([prompt text](https://huggingface.co/datasets/Anthropic/EconomicIndex/blob/main/release_2026_01_15/aei_v4_appendix.pdf))
3. Time to complete a task with AI help ([prompt text](https://huggingface.co/datasets/Anthropic/EconomicIndex/blob/main/release_2026_01_15/aei_v4_appendix.pdf))
4. Education needed to understand user prompt ([prompt text](https://huggingface.co/datasets/Anthropic/EconomicIndex/blob/main/release_2026_01_15/aei_v4_appendix.pdf))
5. Education needed to understand Claude’s response ([prompt text](https://huggingface.co/datasets/Anthropic/EconomicIndex/blob/main/release_2026_01_15/aei_v4_appendix.pdf))
6. Artifacts produced ([prompt text](../../papers/research/economics/old/economic-index-2026-06-appendix-v1.md))

### C.3. Validation of classifiers

When no ground truth is available, validation of any classifier is inherently difficult.
Without a ground-truth mapping from session transcripts to scientific fields or tasks, we inspect the validity of our classifiers through multiple robustness exercises and quality metrics.

#### C.3.1. Validation on synthetic session transcripts

We assess the accuracy of our field and task classifier on 5,000 synthetic session transcripts for which we know the correct subfield and task label by construction.
Synthetic transcripts are generated as follows: for each of the 318 subfields we randomly sample about 16 tasks belonging to this subfield, drawn from its universal, domain-level, field-level, and subfield-level tasks.
A first model call turns each of the 5,000 subfield-task combinations into a description of a concrete research situation.
A second model call then converts the research situation into a synthetic session transcript without seeing the label.
Finally, a third model call removes subfield mentions and task wording where present.
The output is a synthetic session transcript with a subfield and task label.

Using the resulting synthetic session transcripts and labels, we then evaluate the accuracy of our classifier, which is 92% (domain), 83% (field), 74% (subfield), 69% (task), 63% (task × field), and 58% (task × subfield).
For comparison, drawing a subfield and one of its tasks at random would be correct in 20% of cases for the domain, 3% for the field, 0.3% for the subfield, 0.5% for the task, and less than 0.1% for the two combinations.
About half of the transcripts still echo some of the label’s wording after the rewrite.
Excluding them lowers accuracy to 64% (task) and 54% (task × subfield), while field and subfield accuracy barely change.

#### C.3.2. Comparison of results based on transcript-based classification and memory-based classification

Our main results measure use across scientific fields based on transcript classifications (i.e., based on the content of sessions).
As an alternative, we could measure use based on the field of the researcher, which is typically not observed.
For a subset of users, however, we can infer a field of research by having a classifier identify this information based on Claude’s memory.
This gives us two separate signals of the researcher’s field, one based on the content of the session and one based on the memory.

As a validation check for our field classifier, we use a sample of Claude session transcripts where we have memory available.
We then correlate the share of transcripts in a given field based on the transcript-based classifier with the share of transcripts in a given field based on the memory-based classifier.
These shares do not need to show a correlation of 1, even if classifiers have 100% accuracy, because of interdisciplinary use: researchers in one field may conduct interdisciplinary research in another field, which would lead to differences in the memory- and transcript-based field counts.
We find a log-log correlation of 0.92.

**Figure C.1.** Researcher fields vs. session fields

*Notes:* Each dot is a field.
The vertical axis represents the share of research sessions as classified by session content.
The horizontal axis represents the share of research sessions based on the researcher’s field, as recorded in their memory.

> *Figure content (added):* Scatter plot on log-log axes for Claude, one labeled dot per field, colored by domain, both axes from about 0.2 to 20 percent, with a dashed parity line; log-log correlation +0.92.
> Most dots lie close to the line; environmental science and library & information science lie furthest above it, and engineering, medicine & clinical sciences and psychology below it.

### C.4. Robustness

We perform two additional robustness analyses with regard to our classifier results.
We assess (1) the role of potential classification error in mapping sessions to SciNet tasks and fields, and (2) the role of sessions in which Claude contributes little to the researcher’s goal.

First, we analyze the subsample of sessions for which our classifier maps a transcript to a SciNet task and field with high confidence.
The classifier emits a confidence score from 1 to 5 for both the task and the field.
We construct a high-confidence sample by restricting to sessions for which both scores are 4 or 5.
This sample contains 62% of research usage of the main sample for Claude, and 60% for Claude Code.
The main results hold in the high-confidence sample.
The correlation of log usage per researcher between the high-confidence sample and the main sample, weighted by researchers, is 0.97 (Claude) and 0.98 (Claude Code) at the field level, and 0.91 (Claude) and 0.94 (Claude Code) at the subfield level.
All field- or subfield-level correlations reported in the main text move by at most 0.04.
Task category shares move by at most 1.5 percentage points.
The use ratios rise or fall with each task characteristic just as in the main sample and, if anything, are slightly steeper.

Second, we analyze the subsample of sessions for which Claude’s contribution is rated as at least co-producing (we label this the high-contribution sample).
Our contribution classifier rates Claude’s contribution to the identified task as none, providing form work (such as spell checks), advising, co-producing, or fully generating the task output.
This sample contains 75% of research usage of the main sample for Claude, and 83% for Claude Code.
The main patterns also hold in this high-contribution sample.
The weighted correlation of log usage per researcher with the main sample is 0.99 at the field and subfield levels, on both products.
All field- or subfield-level correlations reported in the main text move by at most 0.05.
Task category shares move by at most 2.1 percentage points.
The use ratios rise or fall with each task characteristic just as in the main sample.

### C.5. Possible directions for future refinements of our task classifier

Our task classifier assigns each session to a single research task.
Better understanding how AI integrates into extended workflows may require a more fine-grained disaggregation of those sessions.
In particular, future work could explore how sessions with Claude transition across research tasks, assisted by shared context and understanding.
To support this, future versions of our classifier could assign multiple tasks to a session.
We leave this extension for future research.

## D. Researcher Survey

We supplement our privacy-preserving analysis of Claude use with survey data on scientists.
This complements our data on AI use with scientists’ reports of how they use AI and their expectations of AI capability improvements.
We survey researchers who applied for grants through one of several Anthropic token grant programs, from May 2025 through August 2026.
These researchers are drawn primarily from biological and medical sciences and lean toward computational research.
They are also expected to be stronger users of AI models in research, given their selection into the grant program.
In September 2026, we contacted 1,813 researchers by email to complete the survey, offered as the baseline survey to initiate participation in a study of the effects of AI on scientific research.
A total of 528 completed the survey.

## E. Technical Details on Methods and Analysis

### E.1. Use ratios

We compute task-specific use ratios by comparing the volume of Claude use on a specific research task to the typical time researchers spend completing that task (based on SciNet).
We define overuse versus underuse as the share of Claude sessions specific to a given task being larger versus smaller than the same task’s share of typical research time.

Formally, let each researcher $i \in I_s$ in subfield $s \in S = \{1, \dots, 318\}$ work on tasks $t \in T_s$ for $h_{t,s}$ hours per year, where $T_s$ is the set of core research tasks in subfield $s$ and $T$ is the union of these sets across subfields.
Let the number of researchers in a subfield be denoted by $N_s$.

**Typical time spent.** The share of time researchers spend on a given task across scientific fields can be computed as

$$
x_t = \frac{\sum_s N_s \cdot h_{t,s}}{\sum_t \sum_s N_s \cdot h_{t,s}}.
$$

**Claude use.** We compute the observed Claude use for task $t$ for product $g \in \{\text{Claude}, \text{Claude Code}\}$ as the number of research sessions classified as corresponding to the task.
The number of sessions is weighted to correct for differences in sampling rates across products and hours.
Use shares are computed as the number of sessions with task $t$ on product $g$ as a share of the overall number of sessions on product $g$.

**Claude use ratios.** We define the use ratio for task $t$ on product $g$ as the use share of sessions on product $g$ divided by its share of typical research time, $x_t$.
A ratio above 1 means that the task receives more use than its share of research time implies, and a ratio below 1 means less.

**Binning by task characteristics.** A task’s characteristic $y$ can differ across the subfields in which a task is performed.
We assign each task the mean of its characteristic over those subfields, weighted by the total time researchers spend on it in each subfield:

$$
y_t = \frac{\sum_s y_{t,s} \cdot h_{t,s} \cdot N_s}{\sum_s N_s \cdot h_{t,s}}.
$$

We then sort tasks into bins by $y_t$.
A bin’s use ratio is the sum of its tasks’ use shares divided by the sum of their time shares $x_t$.

### E.2. Aggregation of task-level characteristics at the subfield and field level

For several analyses, we aggregate task-level characteristics, such as AI capability, to the subfield and field level.
In both cases, each task is weighted by the time researchers spend on it.
For subfield-level aggregation, we take the average of the characteristic across all tasks performed in the subfield, weighted by the hours a researcher in that subfield spends on each task per year.
For field-level aggregation, we take the weighted average across all task-subfield combinations in the field.
The weight of each combination is the number of researchers in the subfield times the hours each of them spends on the task, so larger subfields in terms of researcher hours count for more.

### E.3. Calibrating time shares and researcher time freed

In this section, we detail how we construct the step-level baseline time shares and researcher time freed, used to compute the AI share and research acceleration.

**Research time by step.** SciNet estimates the hours per year that researchers in each subfield spend on each task.
As in our other analysis, we keep core research tasks aimed at generating new knowledge, such as data gathering, analysis, and writing, and drop non-research tasks such as teaching and refereeing.
We split each task’s hours across its steps using per-step hours estimated by a language model (Claude Opus 5.5).
Each subfield has many tasks, and each task has many steps.
A step’s weight $\omega_j$ is its share of the subfield’s core research hours: its task’s share of those hours times the step’s share of the task’s hours.
Weights therefore sum to one within a subfield.

**Research time freed for each step.** Estimates for researcher time freed draw on our survey of researchers.
For each of four kinds of research work (ideation, data gathering, data analysis, and writing), respondents reported a distribution of how they used AI on their past few papers: none, assistive, shared, delegated, or autonomous.
We treat these descriptors as saving 0%, 25%, 50%, 75%, and 100% of researcher time, respectively.
Each step joins one of the four groups according to its task’s SciNet category.
We further assign design and development tasks to ideation, theoretical analysis to data analysis, and reading and knowledge acquisition to writing.
The remaining research tasks, which include tasks such as coordinating with collaborators, are assigned the average of the four survey distributions.

Within each task group we assume that researchers use AI most on the steps AI performs best.
We pool the steps of all fields, counting a step that appears in several fields once, and rank them by the AI capability score described in Appendix B. Steps the judge consistently rates impossible for AI, and the few steps without a rating, are tied at the bottom.
We then assign levels of AI use from the bottom up, so that the share of steps at each level matches the share of respondents reporting it.
In ideation, for example, the lowest-rated 17% of steps save nothing, and the next 53% by the AI capability score save 25%.
Physical and interpersonal steps are ranked like all others.

**Researcher time freed by field.** A subfield’s time freed, its AI share, is $S = \sum_j \omega_j \sigma_j$ (Equation 9 in the main text), where $\sigma_j$ is the share of researcher time freed when using AI.
This measure leaves out the cost of AI and the time AI takes, so it should be interpreted as human time freed for a given project.
(In the research acceleration analysis of Sections 6–7 of the main text, AI cost and time are included.) A field’s value is the average over its subfields, weighted by their numbers of researchers.
Across the 34 fields, time freed ranges from 27% (arts) to 52% (statistics), with a median of 38%.
A field will see relatively high time freed if it has mostly non-physical steps and those steps have high AI capability scores.

### E.4. Comparative statics: Compute and quality

Equation (11) shows three ways AI can raise the cost advantage.
It can cut the researcher’s remaining time $1 - \sigma_j$.
It can cut the cost of its own running time $(\mu/w)\tau_j$.
Or it can raise the quality $q_j$ of the output.
Each type of improvement has a different limit for how AI can accelerate research.

**Faster or cheaper compute.** Cheaper or faster compute lowers $(\mu/w)\tau_j$.
Its gain is limited, however, while researchers still have work to do on the step.
Specifically, recall that $c_j = q_j/[(1 - \sigma_j) + (\mu/w)\tau_j]$.
As compute cost goes to zero, $c_j \to q_j/(1 - \sigma_j)$, a ceiling set by the share of researcher time $1 - \sigma_j$ that remains.
That is, even with infinitely cheap compute, the cost advantage of AI may be limited, because the parts of a step that still rely on human researchers (e.g., physical elements or verification elements) remain expensive.
Relatedly, compute matters more when researchers have little left to do.
As $\sigma_j \to 1$ and with finite AI costs, $c_j \to q_j \cdot w/(\mu \cdot \tau_j)$.
Then halving the price or running time of compute doubles $c_j$.
Cheaper compute has the biggest effect for work AI does alone.

**Quality.** Quality raises $c_j$ in proportion, with no ceiling.
If $q_j > 1$, then AI-assisted output is simply better than what researchers produced at the same step, possibly through better ideas, wider search, or fewer errors.
This is the channel through which AI can change what research produces, in addition to what it costs.

## F. Additional Results

### F.1. Comparison of economic primitives across scientific and non-scientific usage

We compare sessions that the scientific work screener flags as scientific use with sessions on the same product that it does not.
This allows us to assess how scientists’ use of Claude differs from that of non-scientists in terms of AI autonomy, the time a task takes to complete for a human alone, the time AI can save in a given task, the years of education needed to understand the user’s prompt, and the level of education somebody would need to understand Claude’s response.
For this purpose, we use classifiers introduced in Appel et al. (2026).

We find that scientists’ use is higher across virtually all of those dimensions, both on Claude and Claude Code.
Scientists’ usage provides AI with more autonomy, especially on Claude Code.
The task time-to-completion is often more than twice as long for scientists’ applications, irrespective of Claude product.
Scientists use Claude for tasks where more time can be saved—with the exception of administrative tasks—though that difference is stronger on Claude than on Claude Code.
Scientific use often requires four to seven more years of education to conduct the underlying task or understand Claude’s response associated with it.

**Figure F.1.** Economic primitives of science use

*Notes:* Each panel shows a different measure of task autonomy, size, time savings, and difficulty from the economic primitives framework introduced in Appel et al. (2026).
Each dot is the average over research sessions in one task category.
Orange dots correspond to Claude research sessions; blue dots correspond to Claude Code research sessions.
The dashed lines correspond to all other use of the same product.

> *Figure content (added):* Five dot-plot panels over eight task categories, with one dot for Claude and one for Claude Code per row and dashed vertical lines for non-science traffic on each product.
> AI autonomy (1–5, axis 2.5 to 4): Claude about 2.9 to 3.2, Claude Code about 3.3 to 3.7; dashed lines at about 2.9 and 3.3.
> Time for human alone (hours, log scale, ticks 2h, 4h, 8h): dots from about 3 to 8 hours; dashed lines below 2 and at about 2.5 hours.
> Time saved with AI (percent, axis 80 to 100): Claude about 82 to 92, Claude Code about 94 to 96; dashed lines at about 86 and 94.
> Human education (years, axis 10 to 25): dots from about 17 to 20; dashed lines at about 12 and 14.
> AI-level education (years, axis 12 to 20): dots from about 17 to 19.5; dashed lines at about 13 and 14.5.

### F.2. Claude use by career stage

For users with Claude’s memory feature turned on, we use a classifier on Claude sessions to identify their career stage and role from what their memory states.
As with our other classifiers, the memory-based classifiers in this study run in a privacy-preserving analysis pipeline.
Users can modify their memory or turn it off entirely.
Claude use among scientists differs by career stage.
Doctoral students use Claude most for data analysis (34.4%), whereas professors use it most for writing and communication (44.0%).
This is consistent with the division of research tasks across career stages, as documented by Robinson-Garcia et al. (2020), suggesting that AI usage tracks researcher needs.
The largest relative difference in use is in reading and knowledge acquisition, where the share is about twice as high for doctoral students (8.8%) as it is for professors (4.9%).
This could imply that doctoral students spend more time on this category of work, or that they have adopted AI more intensely for this category of work than their faculty counterparts.
Differences in the remaining categories are small, at most 1.3 percentage points.

**Figure F.2.** Claude use by career stage

*Notes:* Each row is one of the eight task categories.
Light orange bars represent how doctoral students’ Claude research is split across categories; dark orange bars represent the same for professors.

> *Figure content (added):* Horizontal bar chart, x-axis 0 to 50 percent of research sessions, eight task categories with bars for doctoral students and for professors / faculty.
> In that order, in percent: data analysis 34.4 and 26.7; writing & communication 30.2 and 44.0; data gathering 10.8 and 10.0; reading & knowledge acquisition 8.8 and 4.9; theoretical analysis 5.1 and 5.8; ideation & hypothesis generation 5.1 and 3.8; design & development 4.2 and 3.4; other 1.5 and 1.3.

### F.3. Determinants of Claude usage across fields

At the field level, Claude usage per researcher rises with theoretical AI capability, as it does across subfields (see Figure 11 in the main text).
The correlations are 0.52 for Claude and 0.55 for Claude Code.
Beyond this strong correlation, scientists in certain domains tend to use Claude more or less than AI capabilities would predict, with patterns similar to those in the subfield-level analysis in the main text.

**Figure F.3.** Claude use and theoretical AI capability across fields

*Notes:* This figure is the field-level counterpart of Figure 11.
Both panels show each field as a dot, sized by the number of researchers in the field.
The vertical axis shows the usage per researcher on a log scale.
Usage per researcher is computed as the field’s share of research sessions divided by the field’s share of total researchers.
The horizontal axis shows the field’s theoretical AI capability score, computed by aggregating across all of the field’s research tasks weighted by researcher hours.
The black line shows the best fit, and each panel reports the correlation weighted by field size.
The left panel shows results for Claude research sessions; the right panel for Claude Code research sessions.

> *Figure content (added):* Two bubble charts, one bubble per field, sized by number of researchers (legend 50,000 to 2,000,000) and colored by domain, x-axis theoretical AI capability 20 to 70, y-axis use per researcher on a log scale from 0.03 to 10, with a dashed line at 1, a shaded area above it and an upward-sloping fitted line.
> Left (Claude): weighted correlation +0.52; the fitted line runs from about 0.4 to about 2.
> Right (Claude Code): weighted correlation +0.55; the fitted line runs from about 0.1 to about 3.
> The largest bubble, in the health sciences, lies below 1 in both panels.

### F.4. Outputs of Claude Code usage

The artifacts produced by Claude Code tend to be more technical than those produced by Claude (Figure 7, main text).
However, many of the broad patterns from Figure 7 hold, with written artifacts more common in the arts and humanities, social sciences, and health sciences, and technical artifacts more common in the life sciences, physical sciences, and formal sciences.

**Figure F.4.** Artifacts produced by Claude Code

*Notes:* This figure computes the share of sessions on Claude Code that produce written artifacts and technical artifacts by field.
Fields are ordered by the difference between the share of written artifacts and technical artifacts.

> *Figure content (added):* Dot plot with one row for all research and one for each of 33 fields, x-axis 0 to 80 percent of the field's research sessions, an open dot for written artifacts and a filled dot for technical artifacts joined by a line, and a square colored by domain beside each field name.
> All research: written 31, technical 43 percent.
> Technical artifacts are more common from biology (about 54 against 21) in the first field row down to engineering and public health & epidemiology, where the two are about equal; written artifacts are more common from economics down to philosophy (about 52 against 14) in the last row.

### F.5. Claude Code usage vs. Claude usage

Fields whose tasks AI handles especially well make relatively more use of Claude Code than Claude.
The left panel of Figure F.5 shows this positive relationship across subfields.
The right panel ranks fields by their Claude Code-to-Claude ratio: a field’s share of Claude Code sessions divided by its share of Claude sessions.
Computer science’s share is 2.7x higher on Claude Code than on Claude, followed by physics and astronomy (1.9x) and mathematics (1.6x).
By contrast, the shares of arts, anthropology, and veterinary medicine are more than five times as high on Claude as on Claude Code.
Data analysis tasks may drive much of this difference.
They are the type of research task where AI is rated most capable, and they account for nearly half of Claude Code sessions.

**Figure F.5.** Claude Code relative to Claude across fields

*Notes:* The left panel shows each subfield as a dot, sized by the number of researchers in the subfield.
The vertical axis shows the Claude Code-to-Claude ratio, defined as (subfield’s share of research sessions on Claude Code) / (subfield’s share of research sessions on Claude).
The horizontal axis shows the subfield’s AI capability score.
The right panel ranks individual fields by their Claude Code use relative to Claude use.

> *Figure content (added):* Two panels colored by domain.
> Left: bubble chart of subfields, sized by number of researchers (legend 5,000 to 250,000), x-axis theoretical AI capability 20 to 80, y-axis share of Claude Code sessions divided by share of Claude sessions on a log scale from 0.05 to 10, with a dashed line at 1 and an upward-sloping fitted line from about 0.2 to 1.5; weighted correlation +0.47.
> Right: the same ratio by field on a log axis from 0.1 to 5: computer science 2.74, physics & astronomy 1.90, mathematics 1.55, biology 1.50, economics 1.30, earth & planetary sciences 1.25, neuroscience 1.23, statistics 1.15, languages & linguistics 1.02, chemistry 0.98, materials science 0.94, engineering 0.81, library & information science 0.76, biomedical sciences 0.74, environmental science 0.71, religion 0.48, public health & epidemiology 0.42, communication & media studies 0.42, political science 0.37, geography 0.37, psychology 0.36, medicine & clinical sciences 0.35, agricultural sciences 0.32, sociology 0.30, history 0.30, business & management 0.29, philosophy 0.27, nutrition & dietetics 0.27, law 0.21, education 0.21, literature 0.20, veterinary medicine 0.20, anthropology 0.17, arts 0.14.

### F.6. Autonomy and theoretical AI capability across fields

As with subfields, fields with higher theoretical AI capability display more AI autonomy in their research sessions.
This is true for sessions on both Claude and Claude Code.

**Figure F.6.** AI autonomy and theoretical AI capability across fields

*Notes:* This figure is the field-level counterpart of Figure 12.
Both panels show each field as a dot, sized by the number of researchers in the field.
The left panel focuses on Claude; the right panel focuses on Claude Code.
The vertical axis shows the mean autonomy score for sessions in the field, weighted by session volume.
The horizontal axis shows the mean theoretical capability of the field’s tasks, also weighted by use.
Tasks that are not covered by any session are excluded from the analysis, since they cannot be scored on autonomy.
For legibility, outlier fields have been dropped, but they are included in the line of best fit and correlation calculation.
Correlations are weighted by field size.

> *Figure content (added):* Two bubble charts, one bubble per field, sized by number of researchers (legend 50,000 to 2,000,000) and colored by domain, x-axis theoretical AI capability 20 to 90 with tasks weighted by use, y-axis mean AI autonomy, each with an upward-sloping fitted line.
> Left (Claude, y-axis 2.8 to 3.2): weighted correlation +0.48; the fitted line runs from about 2.93 to 3.10.
> Right (Claude Code, y-axis 3.0 to 3.8): weighted correlation +0.50; the fitted line runs from about 3.24 to 3.65.
