---
title: "Research Working Papers 2026 03 Coding Agents In The Social Sciences Pdf 81D9F3A00F"
source_url: "https://www.anthropic.com/research/working-papers/2026-03/coding-agents-in-the-social-sciences.pdf"
category: "19-Reference"
fetched_at: "2026-12-10T06:26:02Z"
last_modified: "Thu, 10 Dec 2026 06:23:35 GMT"
tags: ["agents", "news-research", "search"]
---

Thomas Lyttelton                 Maxim Massenkoff                     Nathan Wilmers
          University of Kentucky                    Anthropic                  MIT Sloan & Anthropic

                                                December 2026


       How are AI coding agents transforming research? Starting in February 2026, we began
       surveying social scientists about their AI use. Regular use of coding agents increased
       from 20% to 40% over 6 months. Early adopters of coding agents started more empirical
       projects and submitted and posted more completed papers. The papers they wrote were
       higher quality and higher effort according to an automated LLM grader. Are these
       improvements causal? Among researchers who had not yet adopted coding agents for
       research, we randomly assigned 400 Claude Code accounts. Six months later, treated
       researchers use coding agents nearly twice as much even after their free period ended
       and start more empirical research projects. But they have not finished more papers
       and the papers’ LLM-graded quality and effort measures are indistinguishable from
       the control group. Treated researchers use AI more for coding and data management.
       But unlike early adopters, they do not increase use on most non-coding tasks. Nor did
       treated researchers shift their research time away from coding. These results together
       suggest that AI acceleration of research may be concentrated among early adopters,
       and that research tasks for which researchers do not use coding agents dampen effects
       of coding agents.


Anthropic Institute Working Paper No. 2026-03. We are grateful for excellent comments from Carolyn Stein, Johannes
Hermle, and seminar participants at Mannheim MZES, Yale SOM OB Seminar, Peking University, and the University
of Kentucky. This study was reviewed by MIT COUHES (protocol 2603001942) and funded by MIT Sloan. Anthropic
provided Claude Max seats and analysis tokens, but no funding. The analysis and conclusions are the authors’ own and
do not necessarily represent the views of Anthropic or of The Anthropic Institute. Any remaining errors are ours.


                                                         1
The use of large language models (LLMs) is diffusing rapidly among scientists, and in doing so is
transforming the process of discovery (Codreanu et al. 2026; Lyttelton, Massenkoff, and Wilmers
2026). Most quantitative social scientists report using some kind of AI in their research (Lyttelton,
Massenkoff, and Wilmers 2026), with half of scientists reporting daily use (Codreanu et al. 2026).
Whereas most technological innovations in scientific methods changed a discrete part of the process
of research (Uprichard, Burrows, and Byrne 2008; Zyontz 2016; Hill and Stein 2026), LLMs could
change many parts at once. Scientists use LLMs across research workflows: to aid in study design,
write code, run analyses, and communicate results (Lyttelton, Massenkoff, and Wilmers 2026;
Codreanu et al. 2026; Liao et al. 2024; Van Noorden and Perkel 2023; Hermle et al. 2026). As a
consequence, LLMs have the potential to accelerate science, and observational research suggests
that this may be the case. Scientists report substantial time savings from using LLMs (Codreanu
et al. 2026) and those who adopt AI-based methods (Hao et al. 2026) or who use AI to aid writing
produce more scientific papers after adoption (Kusumegi et al. 2026). Grant applications written
with AI assistance are funded at higher rates (Qian et al. 2026), and scientific journal submissions
are increasing, with the increase coming from articles with AI writing (Gartenberg et al. 2026).
   Yet there is also evidence for more muted changes to scientific productivity. The release of a
database of predicted protein structures produced by AlphaFold, a non-LLM AI tool, has so far had
little effect on designing new drugs to target these proteins (Hill and Stein 2026). Papers written with
AI methods are typically narrower than non-AI papers (Hao et al. 2026), and observed productivity
gains to AI adoption (Kusumegi et al. 2025; Filimonovic, Rutzer, and Wunsch 2026) may be the
result of more productive researchers adopting AI (Renault, Bergeaud, and Bosquet 2026). The
adoption of new technology by scientists is often slow and uneven, particularly when adopting
requires reorganizing either work or people. The gains to cheap genome sequencing came after
a shift towards computational work in the biological sciences (Stevens 2013), while the diffusion
of biotechnology in drug discovery required integrating previously siloed roles (Henderson and
Cockburn 1994; Cockburn, Henderson, and Stern 2000). More broadly, when new technologies
require social and institutional adjustments, incumbents adopt slowly and change often comes from
new entrants (Tushman and Anderson 1986; Henderson and Clark 1990; David 1990; Brynjolfsson,
Rock, and Syverson 2021).
   Indeed, the effects of AI coding agents in the social sciences may be limited by similar bottle-


                                                   2
necks to earlier waves of technological adoption. In particular, research tasks for which researchers
have not adopted AI may limit the productivity gains associated with adoption for other tasks.
The introduction of local coding agents such as Claude Code or Codex was a step change in LLM
capabilities for empirical analysis, as they are able to complete complex and interlinked tasks in-
tegrated in long-running projects. But coding agent capabilities remain uneven. They remain less
capable at some tasks, like ideation (Engzell and Wilmers 2026), and are subject to institutional
constraints around data sharing, writing norms, and collaboration expectations. These remaining
tasks done by humans could slow the overall pace of productivity gains (Jones 2026; Gans and
Goldfarb 2026). Even though coding agents can be used for a broader set of analytical tasks than
earlier LLM tools, ranging from data collection to research design to robustness tests, they remain
weak in some crucial areas of scientific knowledge production, such as ideation, wet lab work,
or running field experiments. Even among the analytical parts of social research, using agents to
reliably automate complex bundles of tasks requires restructuring workflows and divisions of labor
to make explicit tacit knowledge, document projects in ways usable by LLMs, and ensure proper
validation (Lu et al. 2026; Engzell and Wilmers 2026). At least at this early stage of adoption, social
scientists’ existing manual workflows could slow AI’s impact on social scientific research. Existing
research cannot adjudicate these questions. Observational work on AI in science examines earlier
tools, such as ChatGPT or machine learning methods (Hao et al. 2026; Kusumegi et al. 2026),
while experimental work typically focuses on software engineers, for whom coding is close to the
entire workflow (Cui et al. 2026). How do coding agents affect the complex mix of analytical and
creative work necessary for research, and indeed for knowledge work more broadly?
   To our knowledge, we undertook the first experimental study of the sustained effects of coding
agents on scientific workflows and productivity. In February and March 2026, we recruited a panel
of 1,208 quantitative social scientists based at U.S. or Canadian universities and surveyed them
repeatedly over six months. Social scientists are an ideal case with which to study the effects of
coding agents, as code-based data tasks make up a high share of average social scientific workflows.
Among respondents not already using coding agents (N = 960), we provided free Claude Max
accounts for two months and a Claude Code tutorial for a randomized subset of scientists with
a pre-registered intention-to-treat design. In follow-up surveys, we questioned researchers about
their AI use, workflows, research output, and the effects of AI on their disciplines. Researchers


                                                  3
also provided examples of their research at baseline, three months and six months after treatment.
We rated papers for quality and effort (defined as the work it would have taken a researcher to
produce the research without the assistance of AI), using an LLM (Opus 5.5), validating these
measures using observable correlates of quality and effort such as journal placement and number
of coauthors.
     Using these data, we first track AI usage among treated, control, and early adopter researchers.
Second, we examine the effects of coding agents on productivity using pre-registered models of the
quantity and quality of social scientific output. Finally, we explore how coding agents are changing,
and are constrained by, existing social scientific workflows.


1      Coding agent use
1,789 quantitative social scientists responded to our survey in February and March 2026, of whom
1,208 met eligibility requirements1 and consented to enter the panel (2.7% of emailed researchers).
Researchers were drawn from across the social sciences: economists, political scientists, sociolo-
gists, management scholars, and psychologists made up 83% of the panel. Non-coding agent AI use
was already very high, with 83% of all 1,208 researchers in the panel reporting using generative
AI for research, 69% using it for coding, 63% for editing, 55% for methodological advice, and
52% to review the literature (Fig. S1). 248 already used coding agents or comparably advanced AI
coding tools at this point (“early adopters”). Of the rest, 960 were randomized, with 400 offered
two months of Claude Max along with a Claude Code tutorial. Response rates at six months were
82% for treated and 79% for control group researchers. Table S1 presents summary and balance
statistics for the sample.
     Most treated researchers used coding agents. In short pulse surveys fielded in April and May
2026, 65% and then 80% reported using Claude Code, respectively. Usage declined after the
treatment period, but remained elevated above the control group, with 46% regularly using a coding
    1 Researchers were eligible if they were doctoral students in their third year or later, postdocs, faculty or researchers

in other research-focused roles in the social sciences at a U.S. or Canadian university; had received their PhD after 1990
(or were still students); did quantitative research; reported spending some of their research time coding; and shared an
empirical paper from the previous six months (see Materials and Methods).


                                                             4
               A Share regularly using coding agents
                             100%          98%
                                                                                                                             Early adopters 92%
                                                                              80%
                               80%


                                                   65%

                               60%

                                                         Free Claude Max
                                                             (two months)                                                    Treated 46%
                               40%                                                                                           All untreated 40%
                                                                                               30%

                                                                                                                             Control 27%
                               20%         20%


                                           1%
                                0%
                                                 Mar     Apr                May          Jul                           Sep

               B AI use on the six-month paper, by research step

                    Idea or question

                   Literature review

               Theory or hypotheses

                   Research design

                     Data collection

                      Data cleaning

                Analysis and coding

                 Robustness checks

                             Writing

                           Revising

                                       0                               25%                            50%                             75%
                                                               Share of six-month papers on which an AI tool did the step


                                                                            Control    Treated        Early adopters


Figure 1: Coding agent adoption and AI use on the six-month paper.
Note: (A) Share regularly using a coding agent (Claude Code, Codex, Cursor, Antigravity or Gemini), measured in the
baseline, three-month and six-month surveys; treated respondents also reported their use of Claude Code in surveys in April
and May 2026, which asked about any use rather than regular use. The baseline and three-month questions asked only about
coding assistants in the command line; the six-month question counted use through any interface to reflect the integration
of Claude Code into the desktop app. All untreated is control and early adopters, with the former upweighted to account for
the exclusion of the treatment group. (B) Share of six-month papers on which an AI tool did each step. Respondents were
included if they finished at least one of the three-month and six-month surveys. Fig. S14 restricts panel A to people who
finished every survey.


                                                                                  5
agent six months after treatment. Regular coding agent use also increased among researchers in the
control group, rising to 27% by six months (Fig. 1A). At six months, treatment raised Claude Code
usage by 0.9 hours a day, from 1.4 to 2.3 hours, on average (Fig. S2C). The effects of treatment on
adoption did not differ significantly by career stage or researchers’ prior productivity. Effects may
be somewhat larger in high-status departments (Fig. S2).
    Coding agents changed how social scientists used AI in their research. Treatment increased AI
use on the coding steps of the paper (data cleaning, analysis and coding, and robustness checks)
and on revising, but had little effect on other tasks like ideation, theory building, or research design
(Fig. 1B). Early adopters use AI more for all tasks across the research process, but gaps are larger
for analytical tasks.


2    Productivity
Assigning free Claude accounts increased the number of empirical projects researchers started,
but did not increase finished papers. Treated researchers had started 14% more projects at six
months than researchers in the control group (Fig. 2; Table S2). New project starts are similar for
early adopters, who start 24% more empirical projects at six months, net of baseline productivity
(Table S3). Treatment effects on finished papers, defined as papers submitted to working paper
repositories or journals, were not distinguishable from zero (+3.5%; 95% CI −6.4% to +14.5%).
    An instrumental-variable (LATE) model, which uses assignment as an instrument for daily
Claude Code use, provides estimates of the effect of Claude Code use on new projects. Assignment
raised daily use by 0.9 hours, with a first-stage F of 15.9, and we see increases across the distribution
of hours (Fig. S3). An additional three hours of daily Claude Code usage translates to one additional
empirical project over the last six months (Tables S4 and S5). Although 15.9 is above the standard
threshold for weak instruments, the result is robust to Anderson–Rubin bounds, which remain valid
with weak instruments (Anderson and Rubin 1949; Andrews, Stock, and Sun 2019). Using a binary
measure of regular Claude Code use as an alternative endogenous variable (F = 28.5), we find
that regular use increases projects started by 1.58. A key assumption of the LATE estimate is that
treatment only affects productivity via Claude Code use, but Claude can also be used via the online
interface, not integrated with Claude Code. We find no evidence for this. Treated researchers did


                                                   6
                     A. Paper quantity (% change)                                     B. Paper quality and effort (control-group SDs)


                        Control                                                              Control
                                         +14%                                                          +0.02
  Projects started                                  +24%              Paper quality                                             +0.28


                                  +4%                                                                    +0.05
      Papers out                                           +27%        Paper effort                                            +0.24


                           0            +20%         +40%                             -0.1      0      +0.1      +0.2   +0.3     +0.4


                                                              Treated          Early adopters


Figure 2: Research output and paper quality relative to control.
Note: Estimates from the pre-registered models: Poisson for projects started and papers out in the last six months (percentage
change) and OLS for the quality and effort scores of the six-month paper (standard deviations of the control group’s score).
Each model controls for the baseline value of the outcome and the pre-registered covariates, with standard errors clustered by
department. Early adopters were not randomized; their estimates compare them with the control group using the same model
without the baseline AI-use covariates, which do not vary for this group.


not increase their AI use other than through Claude Code (Table S6).
     We find no effect of assigning Claude Code accounts on the quality of submitted papers, or the
pre-LLM human effort it would have taken to produce them. To measure this, we used an LLM
(Opus 5.5) to score papers submitted at baseline and six months on each dimension, alongside a
sample of pre-coding agent published papers from the same disciplines. To validate the measures,
we show that quality scores predict journal placements, author career stage and author department
status after papers are stripped of identifying information on authors and journals. The effort score
predicts the number of tables and figures, the existence of replication packages, and the number of
research assistants and coauthors (Fig. S4). We find precise null effects for both measures (95%
CIs range from 0.10 SD below zero to 0.13 SD above zero for quality and from 0.08 SD below
to 0.17 SD above for effort; Fig. 2). Early adoption, in contrast, was associated with increases in
finished papers of 27%, along with increases in paper quality and effort of 0.28 and 0.24 standard
deviations, respectively. In exploratory analyses, we also find little evidence that treatment affects
errors, changes researchers’ topics, or leads to more interdisciplinarity (Fig. S5).
     Supplementary Text details robustness checks for both quantity and quality models. Results are
robust to differential attrition, reweighting for representativeness, different definitions of finished


                                                                  7
papers, and alternative endogenous variables. No productivity outcomes vary significantly by career
stage, department status, or researcher productivity (Fig. S6).


3    Bottlenecks
Why do we see null effects of assigning Claude Code on the quantity and quality of papers produced?
It is not that treated researchers do not use Claude Code on their papers. Fig. 1B tracks AI usage
on the paper researchers submitted for analysis at six months and shows that treatment increased
AI use on the paper’s coding steps. Nor does it seem to be that coding agents aren’t capable of
executing analytical tasks. Although 29% of treated researchers who regularly used a coding agent
express frustration at having to check LLM output for errors (Fig. S7B), about half of respondents
think that AI is already as good as the best researchers in their field at data analysis (Fig. S8B).
    However, finishing a paper requires researchers to complete both steps for which they use coding
agents and those for which they do not. As researchers start more projects, so the total time demands
of the non-coding agent steps increase. We find substantial evidence that these non-coding steps
are a significant bottleneck to completing papers even—or particularly—as coding agents help
researchers start more projects. Of the tasks that match a step of the paper, researchers list data
collection and access as a constraint, and few researchers in the treated or control groups used
AI to assist with this (Fig. S9). Fig. 3 plots AI use against non-coding agent users’ perceptions of
which tasks constrain their productivity. AI use rises only very modestly with constraint for treated
researchers.
    With non-coding tasks the constraint, coding agents may still lead researchers to finish modestly
more papers if they reallocate time saved by using AI in analytical tasks to other parts of research,
such as writing or data gathering. We find no evidence for this. Treated researchers did not shift
time from coding to reading, writing, or other research tasks, relative to the control group, which
is likely why we see no increase in finished papers (Fig. S10). Similarly, when asked how coding
agents had changed their workflows, 55% mentioned working faster or coding more easily, but only
6% mentioned having more time to think or write (Fig. S7A). With non-coding tasks the bottleneck
and no time reallocation from coding to non-coding tasks, we would expect to see, as we do, an
increase in projects started but no increase in papers finished. Coding agents help researchers start


                                                   8
                                               A. Treated                                                   B. Early adopters
                                                                                                                                     Revising
                                         +30


     AI use on the six month paper
                                         +25
                                                                                                                   Data cleaning
                                                                                                                     and coding
                                         +20
                                                                         Revising
                                         +15                                                                 Design and                            Data access
                                                                                                               methods


  (percentage point change vs control)
                                         +10
                                                     Data cleaning                  Writing
                                                       and coding                                                   Ideas   Literature
                                         +5                                                                                              Writing
                                                  Design and methods
                                                                                                 Control                                                   Control
                                           0
                                                  Ideas                Literature         Data access
                                         −5

                                                     20%            40%            60%                             20%            40%            60%
                                                   Share of non−users of coding agents calling                   Share of non−users of coding agents calling
                                                        it a moderate or major constraint                             it a moderate or major constraint


Figure 3: Research constraints and AI use on the six-month paper.
Note: Each point is a research constraint with a matching step of the paper respondents shared at six months. The horizontal
axis shows the share of respondents not regularly using a coding agent at six months who called it a moderate or major
constraint; the vertical axis shows how much more often an AI tool did the matching step than in the control group. Funding
and time have no matching step and are not shown. Respondents were included if they finished the six-month survey.


new projects, but with more papers to finish and most other steps taking as long as ever, researchers
do not have the time to convert new projects to finished papers.
                 Three further pieces of exploratory evidence suggest bottlenecks prevent treated researchers
from realizing AI-related productivity gains. First, adjusting for baseline productivity, researchers
finish more papers when they use AI across more distinct tasks. Researchers who use AI on at
least five paper-related research tasks have 25% more finished papers than those who use it on
none (95% CI 9% to 44%; Fig. S11). Second, we compare treatment effects across researchers
constrained by different tasks, which we measure as researchers who spend more time coding than
writing versus all others. Treatment increases finished papers far more for the coding-constrained
researchers, who see an increase at six months of 24% (Fig. S12). When coding is a bottleneck,
coding agents lead researchers to finish more papers, but 62% report spending at least as much
time writing as coding. Third, early adopters use AI across many more stages of a paper workflow
than treated researchers (Fig. 1B), their AI use correlates more strongly with non-coding agent user
perceptions of bottleneck tasks (Fig. 3), and they see increases in finished papers and paper quality


                                                                                                        9
at six months, adjusting for baseline productivity (Fig. 2).


4    Restructured workflows
We find evidence that researchers using coding agents restructure their workflows, but not in ways
that resolve bottlenecks. They do so in two ways. First, researchers who use coding agents more
frequently use AI more intensely for a given task, measured as the level of delegation to AI that
they and their coauthors report, ranging from assistive to autonomous (Fig. 4A). As hours using
Claude Code increase, delegation levels increase also. Second, they use AI for more stages of the
paper (Fig. 4B). Crucially, however, reach and intensity increases are much stronger for coding
than non-coding tasks. Differences in reach and delegation between researchers not regularly using
Claude Code and those using it for 2–4 hours a day are 3.1 and 2.2 times as large for coding as for
non-coding tasks, respectively. We see further evidence of this from researchers’ descriptions of
how they use coding agents. Compared to untreated researchers, both treated researchers and early
adopters increasingly used coding agents for complex bundles of tasks rather than discrete coding
tasks like debugging a script (Fig. 4C). Treatment also increased AI use breadth and delegation
levels. Comparing treated and control group researchers, the increase in breadth is 5 percentage
points larger for coding than for non-coding tasks, but differences in delegation levels between
coding and non-coding tasks are not significant.
    Embedding AI in scientific workflows has implications for the broader structure of research
communities. Most science is collaborative, but coding agents may be able to take on roles that
previously required a coauthor or research assistant. Researchers were far less likely to report
working with a coauthor on tasks assisted by AI than on tasks for which they did not use AI, though
not less likely to work with a research assistant (Table S7). However, we find little evidence that
broader collaboration patterns are changing. Treated respondents were not less collaborative at six
months than researchers in the control group, and they have not become more averse to collaborative
work in the future (Fig. 5). The same is true of early adopters, suggesting that more intensive AI
adoption may not change patterns of collaboration among social scientists. We also find suggestive
evidence that coding agents may foster broader open science practices. Treated researchers were
slightly more likely than the control group to say they would post a public replication package for


                                                 10
          A Delegation to AI by Claude Code hours                                                                          B AI reach on research tasks by Claude Code hours
                                                                                                                                                             80%


                                                                                                Coding task


                                                                                                                     Share of the paper's steps done by AI
                                     2.1
                                                                                                                                                             60%


      Intensity (level where used)
                                                                                                                                                                                                                                                     Coding steps

                                     1.8
                                                                                                                                                             40%

                                                                                                                                                                                                                                                     Non-coding steps
                                                                                                Non-coding
                                                                                                tasks
                                     1.5
                                                                                                                                                             20%


                                     1.2                                                                                                                     0%

                                             0        <1      1-2       2-4      4-8       >8                                                                       0        <1               1-2           2-4                 4-8             >8
                                                            Claude Code hours per work day                                                                                                     Claude Code hours per work day

          C Tasks given to coding assistants over time                                                                                                                    D Effects on AI's role in the work
                                           Discrete coding tasks                       Whole analysis tasks
                                     40%
                                                                                                                                                                               Coding task                              +0.12
                                                                                                                                                                            (data analysis)                                                                   +0.52


                                     30%
                                                                                                                                                                                                              +0.08
                                                                                                                                                                          Non-coding tasks
                                                                                                                                                                                                                                      +0.26


                                     20%                                                                                                                                                       0              +0.2                    +0.4           +0.6               +0.8
                                                                                                                                                                                      Difference from control in delegation level (1-4 scale, tasks where AI is used)


                                                                                                                                                                                                                          +7.4
                                     10%                                                                                                                                     Coding steps
                                                                                                                                                                                                                                                              +25.3


                                                                                                                                                                                                           +2.3
                                                                                                                                                                          Non-coding steps
                                       0                                                                                                                                                                                                +13.6
                                           Baseline         3 mo              6 mo     Baseline               3 mo                                                 6 mo


                                                                                                                                                                                                    0             +10                  +20            +30               +40
                                                                    Control      Treated          Early adopters
                                                                                                                                                                                              Difference from control in the share of the paper's steps AI did (pp)


Figure 4: How AI is used in research work.
Note: (A) Mean level of AI use, from 1 (assistive) to 4 (autonomous), over the tasks where AI is used: the coding task (data
analysis; solid line) and the non-coding tasks (ideation, data gathering, writing; dashed line), by hours of Claude Code use
on a typical work day at six months. (B) Share of the six-month paper’s coding steps (data cleaning, analysis and coding,
robustness checks; solid lines) and non-coding steps (the other seven; dashed lines) that an AI tool did, by the same hours.
(C) Share of researchers who use coding agents for discrete coding tasks (e.g. debugging a script) or whole analysis tasks
(handing over a task such as cleaning data or running analyses). Only regular users of an AI coding assistant were asked;
non-users count as zero. (D) Difference from the control group in the two levels of use from panel A (on the 1–4 scale) and
in the two step shares from panel B (in percentage points). All panels are adjusted for the pre-registered covariates, with
standard errors clustered by department. Bars are 95% confidence intervals.


                                                                                                                                                                   11
  A Steps of the six-month paper done by a coauthor                                     B Preference for working alone
                                                                                                                           40%


                                                                                  Prefers a single-authored next project
     Coding                                                                                                                30%
      steps


                                                                                                                           20%


  Non-coding
       steps                                                                                                               10%


                                                                                                                           0%
               0%              20%               40%               60%                                                           Baseline         3 months   6 months
                    Share of the paper's steps of that type a coauthor did


                                                                   Control    Treated                                            Early adopters


Figure 5: Collaboration.
Note: (A) Share of the six-month paper’s coding steps (data cleaning, analysis and coding, robustness checks) and non-coding
steps (the other seven) that a coauthor did, at least in part, among the steps that were part of the project. (B) Share who would
prefer their next research project to be single authored rather than coauthored or having no preference, the pre-registered
collaboration outcome, at baseline, three and six months. Values are adjusted means holding the pre-registered covariates
at the control group’s averages (for early adopters, without the baseline AI-use covariates), with 95% confidence intervals.
Respondents were included if they finished at least one of the three-month and six-month surveys.


their current and future papers, and early adopters were substantially more likely (Fig. S13).


                                                                             12
5    Discussion
We gave access to free Claude Max accounts and a coding agent tutorial to a randomized group
of social scientists. These scientists adopted coding agents for coding and analysis, including
multi-stage bundles of analytical tasks. Compared to scientists not given access to coding agents,
treated researchers started more projects but did not submit or post more completed papers. Six
months after treatment, treated and control group research was indistinguishable in terms of effort
or quality. The gap between starting and finishing papers suggests that AI productivity increases
could be dulled by other, persistently non-AI tasks for social scientists. We find that researchers
have not adopted coding agents for some steps of paper production and have not reallocated time
savings from analytical tasks to non-AI steps. Instead, they use coding agents to start more projects,
potentially increasing the time burden of remaining tasks.
    Six months is a short period of time over which to study the adoption of a new technology, and
it is possible that over a longer period coding agents will have larger effects on social scientific
productivity. The fact that we see higher productivity for early adopters is consistent with this
possibility. Early adopters, however, did not only use coding agents more than treated researchers,
they used them more autonomously and for a wider set of tasks across more of the social scientific
research workflow. If the social sciences see productivity gains from coding agents over the long
term, it could be because social scientists restructure their work to look more like that of early
adopters.
    Our findings have implications beyond the social sciences to broader research and knowledge
work. For any knowledge work for which the output is produced via a bundle of complementary
tasks, the productivity gains from coding agents will be constrained by their applicability to existing
bottlenecks, which are very often non-coding tasks. Knowledge work varies on this dimension.
Recent assessments of the use of AI for science find that Claude is used in most fields for writing
and data analysis, but only some for data collection (Hermle et al. 2026). Notably, research in
mathematics, the field that by late 2026 has seen the most profound AI-assisted discoveries, lacks
such bottlenecks for some classes of problems. The use of functional coding languages such as
Lean to check proofs makes proof-writing highly verifiable, like many statistical applications of
coding agents. But unlike in the social and life sciences, neither data gathering nor paper writing is


                                                  13
a necessary research step.
   Addressing these bottlenecks will in part be a function of AI capability increases. But other bar-
riers to effective adoption could be institutional. For example, only a small minority of researchers
in the study, including early adopters, reported using AI to come up with the research idea in the
paper they shared with us. As models continue to improve, LLM use for ideation may diffuse into
the social sciences. It is also possible that deciding what questions to ask about human societies
may end up being a task for which humans are favored. More broadly, many barriers to AI adoption
in the social sciences may reflect preferences that have little to do with individual researchers’
productivity. Understanding the future trajectory of AI in scientific research will require analysis
of these norms.


                                                 14
References
Abadie, Alberto. 2003. “Semiparametric Instrumental Variable Estimation of Treatment Response
  Models.” Journal of Econometrics 113 (2):231–263.

Anderson, T. W. and Herman Rubin. 1949. “Estimation of the Parameters of a Single Equation in
  a Complete System of Stochastic Equations.” Annals of Mathematical Statistics 20 (1):46–63.

Andrews, Isaiah, James H. Stock, and Liyang Sun. 2019. “Weak Instruments in Instrumental
  Variables Regression: Theory and Practice.” Annual Review of Economics 11:727–753.

Angrist, Joshua D. and Guido W. Imbens. 1995. “Two-Stage Least Squares Estimation of Average
  Causal Effects in Models with Variable Treatment Intensity.” Journal of the American Statistical
  Association 90 (430):431–442.

Bruhn, Miriam and David McKenzie. 2009. “In Pursuit of Balance: Randomization in Practice in
  Development Field Experiments.” American Economic Journal: Applied Economics 1 (4):200–
  232.

Brynjolfsson, Erik, Daniel Rock, and Chad Syverson. 2021. “The Productivity J-Curve: How In-
  tangibles Complement General Purpose Technologies.” American Economic Journal: Macroe-
  conomics 13 (1):333–372.

Cockburn, Iain M., Rebecca M. Henderson, and Scott Stern. 2000. “Untangling the Origins of
  Competitive Advantage.” Strategic Management Journal 21 (10–11):1123–1145.

Codreanu, Mihai, Alex Imas, Juan Mateos-Garcia, Joseph Emmens, Evalyne Muiruri, Arthur
  Turrell, Julian Jacobs, Atoosa Kasirzadeh, Ana Trišović, Yiyuan Chen, Tanya Rodchenko,
  Catherine Pollard, Scott Strand, Daniel Rock, Zanna Iscenko, Fabien Curto Millet, Neil Thomp-
  son, and James Manyika. 2026. “AI in Science: Early Insights.” arXiv:2609.28504. URL
  https://arxiv.org/abs/2609.28504.

Cui, Kevin Zheyuan, Mert Demirer, Sonia Jaffe, Leon Musolff, Sida Peng, and Tobias Salz. 2026.
  “The Effects of Generative AI on High-Skilled Work: Evidence from Three Field Experiments


                                               15
  with Software Developers.” Management Science URL https://pubsonline.informs.org/
  doi/10.1287/mnsc.2025.00535.

David, Paul A. 1990. “The Dynamo and the Computer: An Historical Perspective on the Modern
  Productivity Paradox.” American Economic Review 80 (2):355–361. Papers and Proceedings.

Engzell, Per and Nathan Wilmers. 2026. “The Paper Factory.” SocArXiv preprint. URL https:
  //osf.io/preprints/socarxiv/24xfq_v1.

Filimonovic, Dragan, Christian Rutzer, and Conny Wunsch. 2026. “GenAI-Assisted Writing and
  Academic Performance: Evidence from the Social and Behavioral Sciences.” arXiv:2510.02408.
  URL https://arxiv.org/abs/2510.02408.

Gans, Joshua S. and Avi Goldfarb. 2026. “O-Ring Automation.” NBER Working Paper 34639,
  National Bureau of Economic Research. URL https://www.nber.org/papers/w34639.

Gartenberg, Claudine, Sharique Hasan, Alex Murray, and Lamar Pierce. 2026. “More Versus Better:
  Artificial Intelligence, Incentives, and the Emerging Crisis in Peer Review.” Organization Science
  37 (3):795–812.

Gourieroux, Christian, Alain Monfort, and Alain Trognon. 1984. “Pseudo Maximum Likelihood
  Methods: Applications to Poisson Models.” Econometrica 52 (3):701–720.

Hao, Qianyue, Fengli Xu, Yong Li, and James Evans. 2026. “Artificial intelligence tools expand
  scientists’ impact but contract science’s focus.” Nature 649 (8099):1237–1243.

Henderson, Rebecca and Iain Cockburn. 1994. “Measuring Competence? Exploring Firm Effects
  in Pharmaceutical Research.” Strategic Management Journal 15 (S1):63–84.

Henderson, Rebecca M. and Kim B. Clark. 1990. “Architectural Innovation: The Reconfiguration
  of Existing Product Technologies and the Failure of Established Firms.” Administrative Science
  Quarterly 35 (1):9–30.

Hermle, Johannes, Ben Jones, Lukas Althoff, Ryan Heller, Thomas Lyttelton, Carolyn Stein, Nathan
  Wilmers, Maxim Massenkoff, and Peter McCrory. 2026. “AI for Scientific Discovery: How


                                                16
  Researchers Use Claude.” Tech. rep., The Anthropic Institute. URL https://www.anthropic.
  com/research/how-researchers-use-claude.

Hill, Ryan R. and Carolyn Stein. 2026. “How Artificial Intelligence Shapes Science: Evidence from
  AlphaFold.” NBER Working Paper 35143, National Bureau of Economic Research.

Holm, Sture. 1979. “A Simple Sequentially Rejective Multiple Test Procedure.” Scandinavian
  Journal of Statistics 6 (2):65–70.

Imbens, Guido W. and Charles F. Manski. 2004. “Confidence Intervals for Partially Identified
  Parameters.” Econometrica 72 (6):1845–1857.

Jones, Charles I. 2026. “AI and Our Economic Future.” Journal of Economic Perspectives 40 (3):3–
  22. URL https://web.stanford.edu/˜chadj/papers.html.

Kusumegi, Keigo, Xinyu Yang, Paul Ginsparg, Mathijs de Vaan, Toby Stuart, and Yian Yin. 2025.
  “Scientific production in the era of large language models.” Science 390 (6779):1240–1243.

Kusumegi, Keigo, Xinyu Yang, Paul Ginsparg, Mathijs de Vaan, Toby Stuart, and Yian Yin. 2026.
  “A Robust Association between LLM Use and Scientific Productivity: Assessing Stopping-Time
  Selection.” arXiv:2607.28968. URL https://arxiv.org/abs/2607.28968.

Lee, David S. 2009. “Training, Wages, and Sample Selection: Estimating Sharp Bounds on
  Treatment Effects.” Review of Economic Studies 76 (3):1071–1102.

Liao, Zhehui, Maria Antoniak, Inyoung Cheong, Evie Yu-Yen Cheng, Ai-Heng Lee, Kyle Lo,
  Joseph Chee Chang, and Amy X. Zhang. 2024. “LLMs as Research Tools: A Large Scale Survey
  of Researchers’ Usage and Perceptions.” arXiv:2411.05025. URL https://arxiv.org/abs/
  2411.05025.

Lu, Chris, Cong Lu, Robert Tjarko Lange, Yutaro Yamada, Shengran Hu, Jakob Foerster, David Ha,
  and Jeff Clune. 2026. “Towards end-to-end automation of AI research.” Nature 651 (8107):914–
  919.


                                               17
Lyttelton, Thomas, Maxim Massenkoff, and Nathan Wilmers. 2026.                   “Coding Agents
  in the Social Sciences.”       Anthropic.   URL https://www.anthropic.com/research/
  coding-agents-social-sciences.

Qian, Yifan, Zhe Wen, Alexander C. Furnas, Yue Bai, Erzhuo Shao, and Dashun Wang. 2026.
  “The Rise of Large Language Models and the Direction and Impact of U.S. Federal Research
  Funding.” Proceedings of the National Academy of Sciences 123 (33):e2601439123.

Renault, Thomas, Antonin Bergeaud, and Clément Bosquet. 2026. “Comment on Scientific
  Production in the Era of Large Language Models.”           arXiv:2605.17979.     URL https:
  //arxiv.org/abs/2605.17979.

Stevens, Hallam. 2013. Life Out of Sequence: A Data-Driven History of Bioinformatics. Chicago:
  University of Chicago Press.

Tushman, Michael L. and Philip Anderson. 1986. “Technological Discontinuities and Organiza-
  tional Environments.” Administrative Science Quarterly 31 (3):439–465.

Uprichard, Emma, Roger Burrows, and David Byrne. 2008. “SPSS as an ‘Inscription Device’:
  From Causality to Description?” The Sociological Review 56 (4):606–622.

Van Noorden, Richard and Jeffrey M. Perkel. 2023. “AI and science: what 1,600 researchers think.”
  Nature 621 (7980):672–675.

Young, Alwyn. 2019. “Channeling Fisher: Randomization Tests and the Statistical Insignificance
  of Seemingly Statistically Significant Experimental Results.” Quarterly Journal of Economics
  134 (2):557–598.

Zyontz, Samantha. 2016. Technological Breakthroughs, Entry, and the Direction of Scientific
  Progress: Evidence from CRISPR/Cas9. S.M. thesis, Massachusetts Institute of Technology,
  Sloan School of Management. URL https://dspace.mit.edu/handle/1721.1/105073.


                                               18
Competing interests
Maxim Massenkoff is employed by Anthropic. Nathan Wilmers has a paid position at Anthropic
while on leave from MIT, which started partway through the study period.


                                              19
                           Supplementary Materials for
                      Coding agents in the social sciences
                     Thomas Lyttelton, Maxim Massenkoff, Nathan Wilmers


Materials and Methods

We ran a two-arm, cluster-randomized field experiment among quantitative social scientists at
universities in the United States and Canada. Researchers in the treatment arm were offered two
months of free access to Claude Max, which includes the Claude Code coding agent, together
with a Claude Code tutorial and example use cases. The control arm was offered nothing beyond
the surveys and their incentives. We measured outcomes in surveys three and six months after
assignment and in the research papers participants shared. Researchers who already used an agentic
or other advanced AI coding tool at baseline (“early adopters”) were not randomized and were
followed with the same surveys as a descriptive comparison group.


Recruitment and randomization

We built a list of social scientists at U.S. and Canadian universities from department web pages
at Carnegie R1 or equivalent institutions, the OpenAlex bibliographic database, online databases
of federal research grants (NIH RePORTER and NSF awards), and the programs of academic
conferences. Table S8 describes the sampling frame for each source. We invited 44,782 researchers
with unique U.S. or Canadian addresses by email between February 18 and March 19, 2026, with
up to three reminders. Most researchers were told about the experiment in the recruitment email.
For an early group the study was described only in general terms. We recontacted this group with a
more detailed consent document before enrolling them in the experiment (N = 118, of whom 108
were randomized). Respondents received a $10 gift card for the baseline survey and $20 for each
of the three- and six-month surveys, in both arms.
   1,789 respondents consented and completed the baseline survey, of whom 1,212 were eligible
for the study. Respondents were eligible if they were third-year doctoral students to full professors,
or in other research-focused roles, in the social sciences based in the United States or Canada,


                                                 S1
received a PhD after 1990 (or were still students), did quantitative research, reported some time
spent coding, and shared an empirical paper (a draft, working paper or publication) from the prior
six months. A data-cleaning error admitted 44 such respondents to randomization who told us their
paper did not contain empirical analyses (18 treated, 26 control). However, 27 of these papers do
contain empirical analysis. The question presented Yes and No in random order, and 22 of the
24 respondents whose paper is quantitative saw No first, so these answers are likely misclicks.
Excluding the other 17 does not change the results (Fig. S15). One researcher had been randomized
twice, once into each arm, from baseline responses given under two institutional addresses. We
keep the treated record, under which access to Claude Code was received, with its own baseline,
department and follow-up responses, and drop the control record. Two control researchers and one
early adopter had consented, but later declined to be followed up with, and were admitted in error.
They were dropped and their data deleted. This leaves 960 researchers (400 treated, 560 control)
and 248 early adopters (Table S9).
   Respondents who already used Claude Code, Cursor or Codex at baseline were classified as early
adopters and were not randomized but included in the study. So were nine respondents who used
other AI coding tools in comparably advanced ways, such as building whole analysis pipelines with
reading how they described their AI coding use (N = 249 early adopters). Fig. S16 shows sample
construction in detail.
   963 researchers were randomized, with 400 in the treatment group. Assignment was by de-
partment, defined as the combination of institution and discipline, so that colleagues in the same
department share an arm. The 963 researchers were in 772 departments; 657 departments had a
single participant and the largest had nine.
   We used covariate-constrained cluster randomization (Bruhn and McKenzie 2009). A greedy
algorithm assigned departments in descending order of size, in random order within size tiers, to
whichever arm kept the treated share of each of 104 balance cells (discipline group × position
× tercile of baseline output) closest to the target share of 400/963, with a penalty for imbalance
in total arm size. We generated 1,000 candidate allocations, and accepted those with a maximum
absolute standardized mean difference below 0.10 across seven variables (discipline group, position,
output tercile, the percentile of CV publications in the last three years, share of research time spent


                                                  S2
coding, any use of generative AI, and use of an AI coding assistant). We then drew one of the
651 accepted allocations at random. Assignment was carried out on March 25, 2026, with fixed
seeds. This allocated 400 researchers in 321 departments into treatment and 563 researchers in 451
departments into control. The largest standardized difference on the balance variables was 0.071.
Table S1 reports balance statistics.


Intervention

Each treated researcher received, by email on March 26, 2026, a personal link to two months of 5x
Claude Max, donated by Anthropic, and a link to a tutorial website. The tutorial website provided
Claude Code installation instructions; a 20-minute tutorial that walked researchers through using
a coding agent for each step of an empirical analysis; links to examples of Claude Code primers
by social scientists; and several extension modules on more advanced coding agent use (Fig. S17).
In addition, we provided troubleshooting help over email to twelve researchers who requested
installation help. Out of the 400 treated researchers, 221 had redeemed their free subscription
by April 23, when the first free subscription link expired. On April 29, we sent the remaining
researchers a new link that was valid through the end of May. Depending on when researchers
redeemed their free subscription, their two months ended sometime between late May and July.
Treated researchers were invited to two short pulse surveys about their use of Claude Code, on
April 10 and May 27 (247 of 399 responded to each). The control group received no access and no
materials.


Surveys

The main surveys were at baseline, three months after randomization, and six months after ran-
domization (February 19 to March 24, July 10 to 24, and September 29 to October 26, 2026).
The three- and six-month surveys went to all randomized researchers and early adopters with the
same invitation in each arm. All three surveys asked about research output, AI use and attitudes,
workflows, and time use. The baseline survey additionally collected information on career stage and
discipline, and asked researchers to share CVs. We collected examples of recent empirical work in
all three surveys. At baseline, we asked for a paper (a draft, working paper or publication) from the
previous six months. At six months, we asked researchers to prioritize recency.

                                                 S3
   At three months, 75.5% of treated and 71.8% of control researchers finished the survey. At six
months, 81.8% of treated and 78.6% of control researchers finished the survey. A further 3.0%
and 2.3% answered the research productivity questions but did not finish the survey. 74.3% of
treated and 72.1% of control researchers shared a paper at six months, and 70.3% and 68.2% have
usable papers at both baseline and six months. For researchers without a usable pair, we searched
for publicly-available papers, as per the preregistration. We searched OpenAlex, Crossref (which
indexes SSRN, NBER and the OSF preprint servers), arXiv, Europe PMC and ORCID records for
a working paper posted publicly after June 25, 2026, and found one for 13 treated and 24 control
researchers (10.9% and 13.5% of those without a pair). With these papers, 73.5% of treated and
72.5% of control researchers have a scored pair. Response was 64.1% at three months and 70.2%
at six months among early adopters. Participant flow is shown in Fig. S16.


Key outcome measures

Projects started and papers out.       Each count is a slider from 0 to 10 covering the previous six
months, asked with the same wording at baseline and at six months. Projects started is the number
of new empirical projects begun. Papers out is the sum of working papers not yet submitted, first
journal submissions, and resubmissions (revisions and papers sent to a new journal), so it ranges
from 0 to 30. Section 2 of the registered plan lists publications as part of papers out, but its variable
table and the baseline survey do not; we follow the variable table, and report the version with
publications as a robustness check (Fig. S15). Results do not meaningfully change across the two
definitions.


Paper quality and effort.      Participants shared one recent empirical paper at baseline and the
paper they had most recently drafted at six months. We converted each to text and removed the title,
author names, affiliations, venue, acknowledgments and funding statements, and checked the result
for remaining identifying information. Texts that were not research papers (CVs, syllabi, reports) or
had fewer than 500 words were excluded (2 baseline and 13 six-month texts). A reasoning language
model (Claude Opus 5.5, claude-opus-5-5) scored each text three times for each measure, and
we average the three scores; the correlation between replicate scores is 0.98 for quality and 0.99 for
effort. Quality and effort were scored in separate calls, and baseline and six-month papers with the


                                                   S4
same frozen prompts.
   Paper quality is the mean of six percentile scores, each relative to peer-reviewed empirical
papers in the paper’s subdiscipline published in the last decade: the importance of the contribution,
theoretical grounding, research design, data, the execution and robustness of the analysis, and
the alignment of claims with evidence. The subdiscipline is inferred from the paper’s text. Paper
effort is a holistic percentile rating of the researcher effort that a competent team using pre-2023
tools would have needed to produce the paper, relative to published empirical papers in the same
discipline; it values steps done with AI at the effort they would have needed without it. The model
is told to judge effort from the data, measures, analyses and theory the paper reports, not from its
length or polish. The prompts are reproduced in full in the Supplementary Text.
   We analyze 700 baseline–six-month pairs (294 treated, 406 control): 663 in which both papers
were supplied through the surveys, and 37 in which the six-month paper is a public working paper
described above, paired with the researcher’s baseline paper. Results are unchanged without the
37 public papers (Fig. S15). In 83 pairs versions of the same paper were used at both waves;
dropping them leaves the results unchanged. Because the time available to revise a paper affects its
quality, the models control for when its first full draft was completed, asked immediately after the
six-month paper was shared (before January 2026; January–March 2026; each month from April to
October 2026; no full draft yet), with public working papers, for which the question was not asked,
as a separate category. We also estimate the effect of treatment on this recency measure, which is
reported with the robustness checks in the Supplementary Text. Papers shared with the three-month
survey were scored with the same instrument (336 randomized and 64 early-adopter pairs); they do
not enter the main models and are reported in the Supplementary Text.
   We validated both measures on open-access published papers (Fig. S4); the validation is de-
scribed in the Supplementary Text.


Time allocation and collaboration.      Reading minus coding is the share of research time spent
reading minus the share spent on data analysis and coding, in percentage points, from a question
that divides research time among five tasks. Collaboration preference is an indicator for preferring
that one’s next project be single-authored, against coauthored or no preference.


                                                 S5
Other key variables

Claude Code use.      Respondents reported the hours they used AI tools on a typical work day in
the past week (at three months, those who used generative AI). Those who regularly (more than
once a week) used an AI coding assistant also reported how many of those hours were with Claude
Code; others count as zero hours of Claude Code use. We cap each report at 16 hours a day (39
six-month and 33 three-month reports exceeded this). The registered treatment measure for the
instrumental-variable models is the mean of the three- and six-month reports where both exist
and the single report otherwise. At three months the question asked about command-line coding
assistants; at six months it covered any interface (command line, desktop application or editor
extension). This change reflects the integration of Claude Code into the Claude desktop app.


AI use and workflows.     The figures on AI use and workflows use the following measures, none
of them registered.

    • Regular use of a coding agent (Fig. 1A): at baseline and three months, regularly using an
      AI coding assistant in the command line; at six months, regularly using an agentic coding
      assistant through any interface. In both cases the respondent named Claude Code, Codex or
      Cursor among the tools, or Antigravity or Gemini as another tool. Regular use of Claude
      Code (Tables S10 and S6) counts only respondents who named Claude Code. People not
      asked the question count as non-users. The pulse surveys asked treated researchers about use
      of Claude Code in the previous two weeks (April) and hours of use in a given week (May).

    • AI use on the six-month paper (Figs. 1B, 4B and 5A; Table S7): for each of ten steps from
      the research idea to revision, respondents ticked who did the work (themselves, a coauthor, a
      research assistant, an AI tool; several answers allowed). Shares are taken over the steps that
      were part of the paper. Coding steps are data cleaning, analysis and coding, and robustness
      checks.

    • Delegation to AI (Fig. 4A): for four kinds of research task (ideation, data gathering, data
      analysis, writing), respondents described how they and their coauthors typically use AI, from
      none (0) through assistive, shared and delegated to autonomous (4). Fig. 4A and D average
      the level over the tasks where AI is used, from assistive (1) to autonomous (4).

                                                S6
    • Tasks given to coding assistants (Fig. 4C): open-ended descriptions of what respondents use
      AI coding assistants for, coded by a language model (Claude Haiku 5.5) as discrete coding
      tasks (writing, editing or debugging specific code) or whole analysis tasks (a research task or
      workflow handed over).

    • Research constraints (Fig. 3): ratings, from not a constraint to a major constraint, of how
      much each of nine tasks limits the quantity and quality of the respondent’s research.


Heterogeneity.    The registered dimensions are baseline papers out (three groups: 0–2, 3–4 and
5 or more, the integer cut points closest to thirds), position, and the department’s status (quartiles
of the U.S. News ranking, with Canadian and unranked departments placed using the Best Global
Universities ranking; Figs. S2 and S6).


Control variables

Every model includes the same pre-specified control vector, which contains all the variables used
to constrain the randomization (Table S11). Models of quality and effort add indicators for draft
recency. Missing values of continuous controls are replaced by the median, with an indicator for
each replaced variable (Table S11). CV information was extracted from the uploaded CVs with a
language model and checked against Google Scholar, OpenAlex and faculty pages where CVs were
unreadable or incomplete.


Statistical analysis

Intention-to-treat effects.   For count outcomes we estimate an exponential conditional-mean
model by Poisson quasi-maximum likelihood (Gourieroux, Monfort, and Trognon 1984),
                                                (︂                                )︂
                   𝐸 [𝑌𝑖 | 𝑇𝑐 , 𝑌𝑖0 , 𝑋𝑖 ] = exp 𝛼 + 𝜏𝑇𝑐 + 𝜆 log(1 + 𝑌𝑖0 ) + 𝑋𝑖′ 𝛾 ,

where 𝑇𝑐 indicates assignment of researcher 𝑖’s department 𝑐 to treatment, 𝑌𝑖0 is the baseline value
of the outcome and 𝑋𝑖 the control vector. This estimator requires only that the conditional mean
be correctly specified and is consistent under any form of overdispersion. We report effects as
exp(𝜏) − 1. For paper quality and effort we estimate linear models by ordinary least squares, with
the baseline value of the outcome included as a control.

                                                 S7
Inference.   We cluster standard errors by department, our unit of random assignment. For the
projects started and papers out outcomes, we also report randomization inference 𝑝-values (Young
2019). We note standard 𝑝-values along with 𝑝-values adjusted for multiple comparisons (Holm
1979) in Table S2.
   In the experiment, a substantial share of researchers in the control group adopted coding agents,
and many treated researchers stopped using coding agents after their free period ended. We estimate
2SLS IV models with a first stage of treatment predicting hours of coding agent use. For example,
in the model predicting projects started, treatment raised daily coding agent use by around 1 hour.
   These estimates describe the researchers whose use of Claude Code was changed by assignment.
Table S10 compares them with the rest of the sample, defining use as regular use of Claude Code at
six months (Abadie 2003). Compliers were 18% of randomized researchers who finished the six-
month survey (95% CI 12% to 25%); 23% used Claude Code regularly whatever their assignment
and 59% did not use it either way. Compliers were more often in high-status departments, spent
more of their research time coding, and more often already used an AI coding assistant, but were
similar to the sample in baseline productivity and in the quality of their baseline paper.


Missing outcomes.      Respondents without a usable paper at six months cannot enter the quality
and effort models, and having such a paper could itself depend on treatment. As registered, we
estimate the effect of treatment on supplying a scorable paper and report Lee bounds (Lee 2009),
trimming the arm with the higher response rate, with Imbens–Manski confidence intervals (Imbens
and Manski 2004). These bounds, bounds tightened with baseline information (Table S12), attrition
by baseline characteristics and the other robustness checks are in the Supplementary Text.


Early adopters and the descriptive analyses

Early adopters were not randomized, so comparisons between them and the control group describe
differences between the two groups, not effects of coding agents. The early-adopter samples are
178 researchers in the count models and 146 paper pairs (Table S3).
   In the six months before the baseline survey, early adopters started as many projects as the
control group (2.9 each) and had fewer papers out (3.4 against 3.9), but 44% of them were doctoral
students, against 28% of the control group (Table S1). Compared with control researchers in the


                                                 S8
same discipline and career stage, early adopters started 10% more projects (95% CI −0.1% to
+20.5%) and had 10% more papers out (−5.5% to +27.4%; Fig. S18) at baseline.
   For the exploratory measures of AI use, workflows, time use and attitudes (Figs. 3, 4 and 5;
figs. S19, S8, S20, S9 and S10), treated–control and early-adopter–control differences come from
linear regressions with the same controls as the outcome models (for early adopters, without the
prior-AI-use controls) and department-clustered standard errors; figures show the adjusted mean of
each group at the control group’s covariate values. Fig. 4A and B pool the three groups and show
means by hours of Claude Code use, adjusted to the pooled sample’s covariate values. Fig. 1 shows
raw shares, without covariate adjustment, as does the horizontal axis of Fig. 3. The open-ended
answers about how coding assistants changed respondents’ work and what they found difficult or
frustrating about them (Fig. S7) were coded by Claude Opus 5.5. Fig. S13 shows the same adjusted
means for researchers’ stated likelihood of posting a public replication package at six months.


Pre-registration

The study was pre-registered on the Open Science Framework in three steps; the three registrations
are provided as Data S1 to S3. A minimal first plan (osf.io/dfvxm) fixed the hypothesis, the
outcomes, the randomization design and the control variables. It was registered on March 25, 2026,
before treatment was delivered. The full analysis plan (osf.io/6ufgv), which specifies the estimators,
the instrumental-variable analysis, Lee bounds and randomization inference, was registered on July
8, 2026, before the three-month survey was fielded, and thus before the collection of any outcome
data. An amendment (osf.io/vkdza), registered on September 29, 2026, before the six-month survey
was fielded, made three changes: it added a control for when the scored paper was first drafted,
as we thought paper recency would be a strong predictor of quality and effort. It redefined the
endogenous treatment in the instrumental-variable models from holding a Claude subscription to
hours of Claude Code use, as the latter more precisely captures usage. Finally, it replaced the
registered effort index with a holistic LLM rating, after testing suggested the former would require
an unfeasibly large sample of expert judgments and that the latter produced an accurate measure of
pre-AI effort. Deviations from the registered plan, and choices on points it leaves open, are listed
in Table S9.


                                                 S9
Supplementary Text

Validation of the paper measures

We validated both measures on open-access published papers from the same six disciplines, about
half of them (751 of 1,562) drawn from enrolled researchers’ own published work (Fig. S4). We
used only papers whose full text is freely available (open-access journal versions and repository
or preprint copies), not papers obtained through library subscriptions. On 1,562 published social-
science papers, quality scores are substantially higher for papers in flagship journals (concordance
0.92) and rise with the journal’s rank within its discipline. Flagship journals by discipline are
listed in Table S13. This was not mainly because the model recognized the paper or its venue.
The concordance is 0.94 for papers published after the model’s training cutoff, and 0.89 for papers
whose journal the model could not name (0.94 when it could), and preprint and published versions
of the same paper receive nearly identical scores. The quality validation papers were scored with
an earlier model (Claude Opus 4.8) and submitted papers with Claude Opus 5.5. We scored 131 of
the published papers with both; the scores correlate 0.96, and the two separate flagship from other
papers similarly well (concordance 0.95 for Opus 4.8 and 0.92 for Opus 5.5). Among submitted
papers, quality scores rise with department status, adjusting for discipline and career stage, and
peak in mid-career, with lower scores for doctoral students and full professors.
   On 491 published papers, effort scores predict independent records of research inputs, including
team size, the number of research assistants thanked, and the size of replication packages, conditional
on quality (Fig. S4B). We validated the quality measure on a larger set of papers than the effort
measure because flagship publications are rare among researchers’ own papers (33 of the 751 drawn
from enrolled researchers’ work), so the validation set oversamples them (378 of 1,562 papers).
Among the submitted papers, effort rises with the number of tables and figures and coauthors.
Effort and quality are correlated (𝑟 = 0.80 across the 1,400 baseline and six-month papers in the
analysis), which is expected, but not perfectly so: quality accounts for 65% of the variance in effort.


Robustness

Sample attrition.    At six months, 84.8% of treated and 80.9% of control researchers answered the
research-output questions (a difference of 3.9 percentage points, 95% CI −1.0 to 8.7), and 73.5% and


                                                 S10
72.5% had a scored baseline and six-month paper (1.0 points, −4.6 to 6.6). Response did not differ
between the arms by baseline characteristics. Across position, discipline, prior output, baseline use
of AI coding assistants and department status, joint tests of the arm-by-group interactions do not
show significant differences for survey response or submitting papers (Fig. S21).
   We report Lee bounds to test the effect of remaining selection (Lee 2009). These trim the arm
with the higher response rate until the rates match, and bound the effect for researchers who would
have responded in either arm. Table S12 reports bounds tightened with baseline information, under
the key assumption that assignment can only raise response. These apply the bounds to covariate-
adjusted outcomes, as in the pre-registered ITT models, and trim for the counts and terciles for
quality and effort. For projects started, the bounds are [+0.18, +0.40] (95% CI −0.01 to +0.59).
For papers out, the bounds include zero ([−0.19, +0.26], 95% CI −0.48 to +0.54). The bounds are
[+0.03, +1.26] points for quality (95% CI −1.49 to +2.69) and [+0.21, +2.16] for effort (−2.41
to +4.68). Fig. S22 tests the sensitivity of the projects started result to different assumptions about
the relative productivity of the extra respondents in the treatment group. Trimmed respondents
would need to start 1.5 additional projects (a one standard deviation difference) to render the result
indistinguishable from zero.


Generalizability.    The sample volunteered for a study that offered access to Claude, and its mix of
disciplines and career stages differs from that of the population of social scientists. We reweighted
the sample in two ways. First, we weighted it to match the number of eligible researchers in
each discipline and career stage at U.S. and Canadian research universities, from national counts
of doctoral students, postdocs and faculty. The estimates barely change (Fig. S15, bottom rows):
projects started rise by 14.8% (95% CI 1.5% to 30.0%), and the effects on papers out, quality and
effort remain close to zero. Second, researchers who chose to take part may be more optimistic
about AI than their colleagues. Attitudes to AI among social scientists are not well documented,
so we reweighted the sample to populations whose mean on a baseline index of AI optimism lies
between one standard deviation below and one above the sample’s (Fig. S23). Researchers who
started but did not finish the baseline survey were 0.15 standard deviations less optimistic than
those who finished, so this range is wide. The effect on projects started ranges from 11.6% to
21.1%, rising with optimism, and is significant at the 5% level for every shift from −0.6 standard


                                                 S11
deviations upward. The effect on papers out is not significant under any of these weights. The
effects on quality and effort also rise with assumed optimism; a confidence interval excludes zero
only in populations at least 0.8 standard deviations more optimistic than the sample for effort, and
a full standard deviation more optimistic for quality (+4.0 points for effort, 95% CI 0.3 to 7.7, and
+2.5 points for quality, 0.03 to 4.95, at one standard deviation).


Measurement.      The main estimates hold across many different coding schemas (Fig. S15, middle
panels). The effect on projects started lies between 12.5% and 13.9% (all 𝑝 < 0.01) when only
finished six-month responses are used, when the 17 researchers whose baseline paper failed the
empirical-paper screen are dropped, when blank baseline counts are left missing rather than read
as zero, and when every control except the baseline value is dropped. The effect on papers out lies
between 1.4% and 4.6%, including when publications are counted (2.5%). The effects on quality
and effort stay between 0.2 and 0.6 points and between 0.8 and 1.4 points without the pairs in which
the same paper was shared twice, without the public working papers, without the recency control,
and without the other controls. Randomization-inference 𝑝-values match the clustered ones (0.005
for projects started, 0.50 for papers out, 0.75 for quality and 0.45 for effort; Table S2), and the
Holm-adjusted 𝑝-value for projects started is 0.010.
   Papers out sums three counts that may respond differently: working papers not yet submitted,
first journal submissions and resubmissions, many of which were under review before assignment.
No component rises significantly (Table S14A). The largest estimate is for working papers (+16.3%,
95% CI −14.7% to +58.6%), which are rare (0.28 a researcher in the control group); first submissions
rise by 3.8% and resubmissions do not change (0.0%). Likewise, assignment did not move any
dimension of the paper scores (Table S14B and C), including those closest to coding and analysis:
the execution and robustness of the analysis (+0.05 control-group standard deviations, 𝑝 = 0.39)
and methods effort (+0.08, 𝑝 = 0.17).
   The registered instrumental-variable treatment averages daily hours of Claude Code use at three
and six months, capped at 16 hours a day (Table S5). Alternatively leaving hours uncapped or
assuming high values refer to weekly usage does not change the results. The same is true of using
only hours reported at three months or six months, or an indicator of regular Claude Code use at six
months. Because the first stage of the registered hours model is modest (𝐹 = 15.9), we also report


                                                 S12
Anderson–Rubin intervals, which remain valid with a weak instrument: [+0.10, +0.72] projects
per daily hour for projects started and [−0.30, +0.47] for papers out.
   Most papers have coauthors so effects on a treated researcher’s work could be diluted in the
papers we score. Fig. S24 repeats Fig. 2B separately for single-authored and coauthored six-month
papers. The treatment effects on quality and effort are close to zero for both. Early adopters’ higher
scores are concentrated in coauthored papers (+6.3 points for quality and +9.4 for effort, against
+1.1 and −0.2 for single-authored papers).


Scoring prompts

Quality and effort scores were scored using separate calls to Claude Opus 5.5, each made three
times per paper. The prompts are reproduced below. Bracketed terms are filled in with the relevant
metadata for each paper. The quality index is the mean of the six dimensions other than clarity.


Quality, system prompt.
  You are an expert peer reviewer with deep familiarity across the quantitative social sciences (sociology, political science,
  psychology, economics, management, public health). You evaluate the scholarly quality of an anonymized paper.
  Critical instructions:
  1. Judge SUBSTANCE, not surface. The text has been mechanically extracted and stripped of identifying information;
     formatting artifacts, reference style, typesetting residue, and copyediting polish carry NO information about quality and must
     not influence any score. The same paper as a rough draft or a typeset article must receive the same scores.
  2. All scores are PERCENTILES (0-100) relative to peer-reviewed empirical papers in the same subdiscipline published in the
     last decade: 50 = the median published empirical paper in that subdiscipline, not the median submission.
  3. Write your evidence-based justification BEFORE settling on scores, citing specific features of the paper (the question, the
     data, the design, specific analyses).
  4. Do not attempt to identify the paper or its authors, and do not let any suspicion about its identity, venue, or citation count
     influence the quality dimensions. Quality scores must reflect only what is in the text.
  5. Use the full scale. Most papers are not 60-75 on everything; commit to distinctions.


Quality, user prompt.
  Discipline: [discipline] | Subfield: [subfield]
  Evaluate the anonymized paper below.
  Score these dimensions (each 0-100, percentile within subdiscipline, anchors provided):
  - contribution — Contribution importance and novelty: How important is the question, and how much does the paper add
    beyond what was already known? 90+: opens or settles a question of broad significance to the discipline; 70: clear,
    non-incremental advance on an established question; 50: solid incremental contribution typical of a published empirical paper;
    30: minor variation on well-trodden ground; 10: little discernible contribution.
  - theory — Theoretical grounding and framing: Is the argument situated in and advancing a theoretical conversation, with a
    logically coherent mechanism connecting concepts to hypotheses? 90+: develops or meaningfully extends theory; 50:
    competent use of existing frameworks; 20: ad hoc framing bolted onto an empirical exercise.
  - design — Research design and identification / inferential strategy: Does the design support the inferences drawn? For causal
    claims: identification strategy credibility. For descriptive/predictive work: appropriateness of design to the question. 90+:


                                                                S13
    design would survive a top-journal referee’s main objection; 50: standard design with acknowledged but unaddressed threats;
    20: design cannot support the inferential language used.
  - data — Data quality and appropriateness: Scope, representativeness, measurement quality, and fit between data and
    question. 90+: unusually rich, well-suited, or hard-to-obtain data; 50: adequate standard data; 20: data clearly inadequate for
    the question.
  - analysis — Analysis execution, robustness, and transparency: Technical correctness, appropriate methods, robustness
    checks, transparency about limitations. 90+: rigorous, thorough, transparent; 50: competent standard practice; 20: errors,
    fragile results, or opaque choices.
  - alignment — Claims-evidence alignment: Do the conclusions match what the evidence shows? 90+: claims precisely
    calibrated to evidence; 50: mild overreach typical of published work; 20: headline claims substantially outrun the evidence.
  - clarity — Clarity and communication: Organization and accessibility of the argument (judge structure and logic, NOT
    copyediting or surface polish). 90+: exceptionally clear; 50: typical; 20: hard to follow.
  Also provide:
  - overall: overall quality percentile (0-100) within the subdiscipline — your holistic judgment, not a mechanical average.
  - predicted flagship pct: the likelihood (0-100) that work of this quality, submitted through the normal review process, would
    END UP published in one of the discipline’s FLAGSHIP general journals rather than a field, specialist, or lower-tier journal.
  The “flagship” journals are each discipline’s small set of top general-interest journals: e.g. American Sociological Review /
  American Journal of Sociology (sociology); APSR / AJPS (political science); American Economic Review / QJE / JPE / Review
  of Economic Studies / Econometrica (economics); Psychological Science / JPSP (psychology); Academy of Management
  Journal / ASQ and the other premier business journals (management); American Journal of Epidemiology / Epidemiology /
  AJPH / Int. J. Epidemiology (public health). Everything else — strong field journals, second-tier general journals, specialist and
  regional outlets — is NOT flagship.
  - predicted citation percentile: predicted citation percentile (0-100) relative to papers published in the same field and year.
  - confidence: your confidence in these assessments (0-100).
  Respond in JSON with fields: justification (3-8 sentences, written first), then contribution, theory, design, data, analysis,
  alignment, clarity, overall, predicted flagship pct, predicted citation percentile, confidence.
  === PAPER TEXT ===
  [paper text]
  === END PAPER TEXT ===


Effort, system prompt.
  You are an expert across the quantitative social sciences estimating the researcher effort embodied in an anonymized paper.
  Your task is to judge EFFORT, not quality: how much research effort a competent research team using pre-2023 tools and
  practices (no generative AI) would need to produce this paper from scratch — designing and running the data work, building the
  measures, executing the analyses, developing the theory, and writing it up. A paper can embody enormous effort without being
  good, and a brilliant paper can be quick.
  Critical instructions:
  1. Judge effort from the CONTENT of the work reported: what data were collected, assembled, linked or hand-built; what
     measures were constructed vs taken off the shelf; how many distinct analyses, robustness checks and appendices were
     executed; how much formal or theoretical development was done. Text length, formatting, and polish are NOT effort.
  2. Percentile scores are relative to peer-reviewed empirical papers in the same discipline published in the last decade: 50 = the
     researcher effort in the median published empirical paper in that discipline.
  3. Write your justification BEFORE settling on numbers, citing the specific effort-bearing features.
  4. Do not attempt to identify the paper; provenance and venue must not influence the scores.
  5. Use the full scale; commit to distinctions.


Effort, user prompt.
  Discipline: [discipline]
  Estimate the researcher effort embodied in the anonymized paper below.


                                                                 S14
  Provide:
  - effort percentile: overall researcher-effort percentile (0-100) within the discipline.
  - data effort: percentile (0-100) for the effort in sourcing, linking, constructing and collecting the data.
  - measurement effort: percentile (0-100) for the effort in building and validating the measures.
  - methods effort: percentile (0-100) for the effort in the estimation and analytical machinery, including robustness work.
  - theory effort: percentile (0-100) for the effort in theoretical and formal development.
  - person hours: an AUXILIARY rough point estimate of total person-hours to produce this paper from scratch with pre-2023
    tools (all authors and assistants combined; e.g. 300 = about two person-months). Order of magnitude is what matters; the
    percentiles above are the primary judgments.
  - confidence: 0-100.
  Respond in JSON with fields: justification (3-6 sentences, written first), effort percentile, data effort, measurement effort,
  methods effort, theory effort, person hours, confidence.
  === PAPER TEXT ===
  [paper text]
  === END PAPER TEXT ===


Additional analyses

Timing of treatment effects.                 The core effects we emphasize in the six-month closing survey
were largely visible already in the three-month survey (Fig. S25). Projects started rose by 12.5%
over the three months after assignment, close to the six-month effect, and papers out did not rise
(−5.3%). Treated researchers’ three-month papers were no better or more effortful than the control
group’s (−0.03 and +0.01 control-group standard deviations), whereas early adopters already scored
somewhat higher (+0.19 and +0.25). At six months, treated researchers were more likely to share
a paper first drafted before 2026 (7.4 percentage points) and less likely to share one with no full
draft yet (−4.3 points) (Table S15). To assess whether our recency adjustment in the main models
masks an effect, Fig. S15 also shows the quality and effort estimates without the recency control
(+0.6 and +1.4 points, both 𝑝 > 0.2).


Effects for researchers who increased time coding.                           The argument in the main text implies that
coding agents raise finished papers for researchers whose coding and analysis is the constraint.
In an exploratory analysis, we compare the 38% of researchers who spent more of their research
time coding and running analyses than writing at baseline with the rest (Fig. S12). For the first
group, assignment raised papers out by 23.6% (95% CI 4.7% to 45.8%), against −5.2% (−16.5%
to +7.7%) for the rest (𝑝 = 0.013 for the difference). Projects started rose by similar amounts in
both groups (14.5% and 13.1%, 𝑝 = 0.90). Measured continuously, the effect on papers out rises
by 5.2% for every 10 points of coding’s share of coding and writing time (𝑝 = 0.08).

                                                                 S15
Analysis of other features of the papers.     In exploratory analyses that were not pre-registered,
we compared other features of the six-month papers with those of the control group (Fig. S5): errors
found by an automated audit of each paper, how far its topic moved from the baseline paper, how
much it cites work from outside the author’s field, and its number of tables and figures. Treated
researchers’ papers did not differ significantly from the control group’s on any of these measures.
Early adopters’ papers cited a more diverse set of fields (0.22 control-group standard deviations,
𝑝 = 0.03).


                                                S16
Supplementary Figures


                      Any use in research                                                                    100%
                                                                                             78%

                                  Coding                                                                     97%
                                                                                  62%

                                   Editing                                                             86%
                                                                                56%

                    Methodological advice                                                      77%
                                                                          49%

                         Literature search                                                    77%
                                                                        46%

                          Idea generation                                   49%
                                                          25%

                                  Writing                                       54%
                                                        24%

                                             0      25%              50%               75%              100%
                                                          Share using generative AI at baseline


                                                          Randomized sample           Early adopters


Figure S1: Generative AI use in research at baseline.
Note: Share of each group using generative AI tools in their research, overall and for each task, in the baseline survey before
assignment. Bars are 95% confidence intervals.


                                                                S17
                                     A Regular use, treated               B Regular use, early adopters            C Hours of use, treated
                                                             p = 0.73                                 p < 0.01                              p = 0.23
                       Sociology
                 Political Science
                      Psychology
                    Management
   Discipline
                      Economics
                    Public Health
                       Education
                 Communication
                            Other

                                                             p = 0.18                                 p = 0.63                              p = 0.41
                 Doctoral student
                 Postdoc or other
      Career
       stage       Assistant prof.
                  Associate prof.
                        Full prof.

                                                             p = 0.37                                 p < 0.01                              p = 0.30
     Inferred      Female name
      gender
                      Male name

                                                            p = 0.054                                 p = 0.97                              p = 0.88
                      Q1 (lowest)
 Department                   Q2
     status
                              Q3
                     Q4 (highest)

                                                            p = 0.045                                 p = 0.63                              p = 0.48
   Institution    Outside top 25
       status
                          Top 25

                                                             p = 0.73                                 p = 0.26                              p = 0.77
                      0-2 papers
       Prior
      output          3-4 papers
                       5+ papers
                                       -20   0     +20    +40     +60      0       +25      +50      +75             -2        0       +2   +4
                                                 Difference from control at six months: percentage points (A, B); hours per work day (C)


Figure S2: Coding agent use relative to the control group, by subgroup.
Note: Differences from the control group at six months within subgroups defined at baseline: the share regularly using a
coding agent (Claude Code, Codex, Cursor, Antigravity or Gemini, as in Fig. 1A) among treated researchers (A) and early
adopters (B), in percentage points, and hours of Claude Code use on a typical work day among treated researchers (C),
counting respondents who did not regularly use an AI coding assistant as zero hours. Gender is inferred from first names,
omitting researchers whose names give no clear inference, and institutions are split by whether they rank in the top 25 of
the Nature Index. Differences are not adjusted for covariates. Treated estimates compare randomized groups; early-adopter
estimates are descriptive, and early adopters are shown only for subgroups with at least 15 of them. Bars are 95% confidence
intervals with standard errors clustered by department.


                                                                        S18
                       A Share using Claude Code more than h hours a day

                                 Treated     Control


                       40%

                       30%

                       20%

                       10%

                        0%
                             0      1        2         3        4          5         6          7          8
                                                           Hours a day (h)

                       B Where assignment moved use: treated minus control share above h

                       20%
                                                                          33% of the weight is below 2 hours
                       15%                                                               53% below 4 hours


                       10%

                        5%

                        0%
                             0      1        2         3        4          5         6          7          8
                                                           Hours a day (h)


Figure S3: Where assignment changed daily Claude Code use.
Note: (A) Share of treated and control researchers using Claude Code for more than h hours on a typical work day, averaged
over the three-month and six-month surveys. (B) Treated share minus control share from (A). The area under the curve is
the difference in mean daily hours, and its height at each h is the weight the instrumental-variable estimate gives to the
effect of use beyond h hours (Angrist and Imbens 1995). Researchers in the instrumental-variable sample for projects started
(Table S4).


                                                            S19
 A Quality                                                                          B Effort
 Journal placement (published papers)                                               Replication package (published papers)

        Bottom third               −0.66                                             Not found                            −0.14


                                                                                        Found                                     +0.15
         Middle third                               +0.02

                                                                                    Research assistants thanked (published papers)
            Top third                                                       +0.82        None                             −0.11

 Author department status (submitted papers)                                                1                                    −0.11

     Bottom quartile                    −0.50                                              2-3                                            +0.22

                                                                                     4 or more                                                    +0.55
     Second quartile                            −0.17
                                                                                    Tables and figures (submitted papers)
       Third quartile                                    +0.14                             0-4                −0.63

         Top quartile                                               +0.47                  5-9                         −0.23

                                                                                        10-14                                   +0.07
 Author career stage (submitted papers)
                                                                                    15 or more                                                    +0.64
    Doctoral student                            −0.19
                                                                                    Number of authors (submitted papers)
    Postdoc or other                                      +0.09                             1                             −0.13

                                                                                            2                                  −0.02
  Assistant professor                                       +0.25
                                                                                            3                                      +0.13
 Associate professor                                    +0.06
                                                                                           4-5                                         +0.18

       Full professor                             −0.09                              6 or more                                           +0.27

                        −1.0      −0.5          0.0        0.5        1.0                        −1.0       −0.5          0.0        0.5        1.0
                         Mean quality score, SD from the sample mean (95% CI)                      Mean effort score, SD from the sample mean (95% CI)


Figure S4: Validation of the paper quality and effort scores.
Note: (A) Mean quality score of open-access published papers by the journal’s SCImago Journal Rank, in thirds within
discipline, and of papers submitted in the experiment by the status of the author’s department and the author’s career stage.
(B) Mean effort score of open-access published papers by whether a public replication package was found and the number of
research assistants thanked, and of papers submitted in the experiment by the number of tables and figures and the number
of authors. Scores are in standard deviations from the mean of each sample. Means by journal rank are raw, with the thirds
cut within discipline; the other means compare papers within the same discipline, and for submitted papers within the same
survey wave. Bars are 95% confidence intervals.


                                                                              S20
                  A Errors in the six-month paper

                                  All errors                                           -6%
                                                                                                        +4%

                   Errors per 10,000 words                                         -12%
                                                                                     -14%
                                                                             Control
                                                -40%           -20%             0            +20%                  +40%
                                                                        Difference from control (%)

                  B Topic distance from the baseline paper

                  Abstract and introduction                                                              +0.09
                                                                                          -0.12

                              Whole paper                                                                 +0.12
                                                                                       -0.16

                    Word overlap (TF-IDF)                                                              +0.07
                                                                                               -0.10
                                                                             Control
                                                -0.40          -0.20             0            +0.20                +0.40
                                                                   Difference from control (control SDs)

                  C References outside the author's field

                    Share outside own field                                                      +0.02
                                                                                                         +0.08

                    Diversity of fields cited                                                            +0.09
                                                                                                                        +0.22

                     Number of fields cited                                                            +0.04
                                                                                                           +0.07
                                                                             Control
                                                -0.40          -0.20             0            +0.20                +0.40
                                                                   Difference from control (control SDs)

                  D Tables and figures in the six-month paper

                              Whole paper                                                -2%
                                                                                                                   +16%

                                  Main text                                             +0%
                                                                                                           +14%
                                                                        Control
                                                        -20%                0             +20%                   +40%
                                                                        Difference from control (%)


                                                                         Treated         Early adopters


Figure S5: Features of the six-month paper relative to control.
Note: (A) Errors found by Claude Opus 5.5 in each blinded paper text, counting only errors demonstrable from the paper
itself; errors per 10,000 words are shown as a share of the control mean. (B) Topic distance between each researcher’s baseline
and six-month paper, one minus the cosine similarity of text embeddings (abstract and introduction, or the whole paper) or of
word frequencies. (C) Fields of the cited outlets, for papers with at least five classified references at both waves. (D) Numbered
tables and figures controlling for baseline covariates including a lagged outcome measure. Bars are 95% confidence intervals
with standard errors clustered by department.


                                                                      S21
                                   Projects started (%)         Papers out (%)              Paper quality (points)         Paper effort (points)
                                                  p = 0.17                       p = 0.12                       p = 0.66                   p = 0.38


               Doctoral student

               Postdoc or other
      Career
       stage     Assistant prof.

                Associate prof.

                      Full prof.

                                                  p = 0.44                       p = 0.90                       p = 0.57                   p = 0.33


                   Q1 (lowest)

 Department                 Q2
     status
                            Q3

                   Q4 (highest)

                                                  p = 0.41                       p = 0.95                       p = 0.43                   p = 0.61


                    0-2 papers
       Prior
      output        3-4 papers

                     5+ papers

                                      0    +30   +60      +90      0    +50 +100 +150 -10            -5     0       +5 -20     -10     0     +10
                                                                       Treated minus control within subgroup


Figure S6: Research output and paper quality relative to control, by subgroup.
Note: Intention-to-treat effects within subgroups defined at baseline, from the pre-registered models of Fig. 2 with the
assignment term interacted with the subgroup. Projects started and papers out are percentage changes; paper quality and
effort are in score points. Prior output is papers out in the six months before baseline. Each panel reports a test that the effects
are equal across its subgroups. Bars are 95% confidence intervals with standard errors clustered by department.


                                                                       S22
              A How using an AI coding assistant changed their work (six months)
                     Faster or easier coding (either)                                                                   55%
                 Faster, more efficient, saves time                                                             46%
                   Coding easier, lower skill barrier                         20%
                                Uses beyond coding                         17%
                         More checks, higher quality                      16%
                   New or more ambitious projects                      13%
                          Delegates and supervises             8%
                      More exploration and iteration          7%
                   More time to think, read or write        6%
                      More confidence or motivation         6%
                         Relies less on other people      4%
                           Learned methods or tools      2%
                      Adverse or ambivalent effects             9%
                 Little or no change, or no real use                           17%
                                                    0%                 20%                     40%                    60%
                                                                        Share of treated respondents' answers

              B What they found difficult or frustrating (two weeks and six months)
                                                         Two weeks (pulse 1)         Six months


                           Errors or hallucinations
                 Must check output, cannot trust it
               Acts beyond or against instructions
                Loses track of the work, deskilling
              Weak at research judgment or writing
                   Hard to convey what is wanted
                                   Nothing difficult
               Overcomplicated or unfamiliar code
                             Stress, guilt or dislike
                              Setup and interface
                  Learning curve, no time to learn
                          Ethics, norms or stigma
                              Cost or usage limits
                          Data security or privacy
                                   Forgets context
                                                    0%           10%                20%               30%             40%
                                                                        Share of treated respondents' answers


Figure S7: How treated researchers describe their experience of AI coding assistants.
Note: (A) Share of treated respondents’ answers to the six-month question “How, if at all, has using an AI coding assistant
changed how you do your work?” that mention each theme; the first row counts answers mentioning either of the next two
themes. (B) Share of treated respondents’ answers that mention each difficulty, about two weeks after access (open circles;
“What have you found difficult, concerning, or frustrating about using Claude Code?”, asked of Claude Code users) and at
six months (filled circles; “What has been difficult or frustrating about using an AI coding assistant?”). Answers were coded
by an LLM against a written codebook, the same for both questions in B, and one answer can mention several themes. Bars
are 95% confidence intervals.


                                                                     S23
        A Views on AI over time                                                                  C Collaboration preferences over time
        Mean rating, 1–10 scale                                                                  Share of respondents
            AI makes social scientists              AI will make the social                            Would prefer the next research
            more productive                         sciences better                                    project to be coauthored
        9                                                                                        90%


        8                                                                                        80%


        7                                                                                        70%


        6                                                                                        60%


        5                                                                                        50%
            Baseline      3 mo           6 mo      Baseline         3 mo             6 mo                Baseline             3 mo                6 mo

        B AI as good as the best researchers                                          D Institutional change
        Dark: already possible Bright: by 2030 Right: never                           Dark: already the case Bright: by 2030 Right: never
                                                                           Never                                                                     Never
                                                                              4%                                                                         4%
                  Data analysis                                               4%            Journals AI-screen
                                                                                                                                                         5%
                                                                              1%                  submissions
                                                                                                                                                         2%

                                                                            19%                                                                      16%
                 Data gathering                                             17%          Most referee reports
                                                                            10%                                                                      19%
                                                                                                   AI-drafted
                                                                                                                                                     18%

                                                                            18%
                         Writing                                            17%                                                                      14%
                                                                                         Top journals publish
                                                                            10%                                                                      14%
                                                                                            AI-done empirics
                                                                                                                                                     9%
                                                                            29%
                        Ideation                                            30%                                                                      12%
                                                                            20%       Paper volume fractures
                                                                                                                                                     15%
                                                                                                       fields
                                                                                                                                                     16%
                                                                            41%
         The full research cycle                                            40%
                                                                            23%                                                                      21%
                                                                                            Lay-offs of tenured
                                                                                                                                                     27%
                                                                                                    professors
                                                                                                                                                     21%
                                                                            48%
        A breakthrough finding                                              44%
                                                                            33%                                                                      39%
                                                                                       PhDs drop coding and
                                                                                                                                                     42%
                                                                                               stats courses
                               0%        25%       50%        75%       100%                                                                         39%


                                                                                                                                                     37%
                                                                                        AI-done dissertations
                                                                                                                                                     39%
                                                                                                  are normal
                                                                                                                                                     28%


                                                                                                                                                     41%
                                                                                       Tenure stops counting
                                                                                                                                                     41%
                                                                                                 publications
                                                                                                                                                     35%

                                                                                                              0%        25%      50%        75%    100%

                                                                           Control       Treated       Early adopters


Figure S8: Views on AI, academia and collaboration.
Note: (A) Mean rating, on a 1–10 scale, of whether AI makes social scientists less or more productive and whether AI will
make the social sciences worse or better, at baseline, three and six months. (B) Share expecting AI to be as good as the best
researchers in their field at each task already (dark) or by 2030 (bright), and the share answering never (right). (C) Share who
would prefer their next research project to be coauthored rather than single authored or having no preference, at baseline, three
and six months. (D) Share expecting each institutional change already (dark) or by 2030 (bright), and the share answering
never (right). Values are adjusted for baseline covariates, with 95% confidence intervals. Panels B and D use the six-month
survey; respondents were included if they finished at least one of the three-month and six-month surveys. Fig. S20 shows the
collaborators respondents expect to work with.


                                                                                   S24
  A Research constraint                                                                          B AI use on the matching step

                   Data access                                                     56%

                        Writing                                             50%

                       Revising                                         44%

      Data cleaning and coding                                   35%

        Reviewing the literature                                34%

  Research design and methods                             23%

                          Ideas                 14%


                               0%               20%             40%              60%                       0           +10           +20         +30
                                            Non-users of coding agents rating it a                      AI did this step of the six-month paper,
                                               moderate or major constraint                           difference from control (percentage points)


                                                                                                                    Treated        Early adopters


Figure S9: Research constraints and AI use, by task.
Note: (A) Share of researchers not regularly using a coding agent who called each task a moderate or major constraint on
their productivity. (B) How much more often an AI tool did the matching step of the paper respondents shared at six months
than in the control group. Estimates control for the pre-registered covariates, with standard errors clustered by department.
Funding and time have no matching step and are not shown. Bars are 95% confidence intervals.


                                              Reading
                                                                                                       -0.2
                                                                                                                 -0.0

                        Coding and running analyses
                                                                                                                        +0.8
                                                                                                                            +0.6

                                   Talking to coauthors
                                                                                                    -0.7
                                                                                                                  +0.4

                                                Writing
                                                                                                                  +0.3
                                                                                                                   +0.0

                                                 Other
                                                                                                             -0.3
                                                                                                           -0.9

                  Reading minus coding (registered)
                                                                                                             -1.0
                                                                                                                           -0.5
                                                                                         Control

                                                                 -4           -2             0              +2              +4         +6
                                                           Difference from control in share of research time (percentage points)


                                                                                   Treated          Early adopters


Figure S10: Research time allocation at six months relative to control.
Note: Difference from the control group in the share of research time respondents spend on each activity in a typical week,
in percentage points. Each model controls for the baseline share of the same activity and the pre-registered covariates, with
standard errors clustered by department. Reading minus coding is the pre-registered time-use outcome. Treated estimates
are intention-to-treat effects and include baseline time use controls; early-adopter estimates use the same model without the
baseline AI-use covariates, as in Fig. 2. Bars are 95% confidence intervals.


                                                                          S25
                                                         +40%


                           Papers out, difference from   +20%


                                  no AI steps
                                                            0


                                                                 0                  1               2               3-4                 5+
                                                                         Steps of the six-month project where an AI tool did work


                                                                            Including early adopters         Treated and control only


Figure S11: Papers out by the number of project steps done with AI.
Note: Respondents reported who did each of ten steps of the empirical project they shared at six months, from the research
idea to revising. Values are the difference in papers out in the last six months from respondents whose project had no step
done by an AI tool. Each Poisson model controls for papers out at baseline and the pre-registered covariates, with standard
errors clustered by department. The solid line pools treated, control and early-adopter respondents; the dashed line uses
treated and control respondents only. Bars are 95% confidence intervals.


                                                           A Projects started                                   B Papers out
                                                                                     Difference: p = 0.903                                    Difference: p = 0.013


                                                                              +14%                                                            +24%
          Coding more than writing


                                                                             +13%                                      -5%
          Writing as much or more


                                                                     0            +20%        +40%                       0                   +20%        +40%
                                                                                   Treated minus control within group (% change)


Figure S12: Research output relative to control, by how researchers divided their time at
baseline.
Note: Exploratory intention-to-treat effects from the pre-registered models of Fig. 2, with the assignment term interacted
with the group. Groups compare the share of research time spent coding and running analyses with the share spent writing,
as reported in the baseline survey; researchers reporting equal shares are in the second group. Each panel reports a test that
the two effects are equal. Bars are 95% confidence intervals with standard errors clustered by department.


                                                                                           S26
                                                                    57%
                                       Control


                                                                                 63%
                                       Treated


                                                                                                   71%
                               Early adopters

                                                                          60%                      70%
                                                               Likely or very likely to post a replication package


Figure S13: Stated likelihood of posting a public replication package at six months.
Note: Share answering likely or very likely to “For your current and future papers, how likely are you to post a public
replication package (data and code) at or before publication?” in the six-month survey. Shares are adjusted to the control
group’s covariate values, using linear regressions with the controls of Fig. S8 (for early adopters, without the prior-AI-use
controls). The question was not asked at baseline. Bars are 95% confidence intervals with standard errors clustered by
department.


                 Share regularly using coding agents
          100%
                   98%
                                                                                                                       Early adopters 93%

                                                                    79%
           80%


                               66%


           60%

                                           Free Claude Max                                                             Treated 51%
                                               (two months)

           40%                                                                        35%                              All untreated 40%


                                                                                                                       Control 26%
           20%     20%


                    2%
            0%
                         Mar         Apr                      May               Jul                              Sep


Figure S14: Share regularly using a coding agent, respondents who finished every survey.
Note: Same as Fig. 1A, restricted to respondents who finished every survey: both pulse surveys and both follow-ups for the
treated group, and both follow-ups for the control group and early adopters.


                                                                             S27
                                                                           Projects started           Papers out             Paper quality             Paper effort
                                                                             (% change)               (% change)               (points)                  (points)

 Main                                       Main specification (Fig. 2)               +13.6                   +3.5                       +0.2                   +1.0


                                  Finished six-month responses only                   +12.5                   +3.1                       +0.3                  +0.8

                          Without the 17 whose baseline paper failed
                                                                                      +13.7                    +4.6                     +0.2                    +1.1
                                          the empirical-paper screen
                                  Blank baseline counts left missing,
                                                                                      +13.9                   +2.9


 Sample and coding
                                                   not read as zero

                                    Papers out including publications                                         +2.5


                      Without the 83 pairs with the same paper twice                                                                      +0.4                   +1.2


                                   Without the paper-recency control                                                                      +0.6                  +1.4

                                         Survey-supplied papers only
                                                                                                                                         +0.2                  +0.8
                                          (no public working papers)

                     No controls but the baseline value (and recency)                 +12.6                  +1.4                        +0.3                   +1.2


 Weighted
                            Population by discipline and career stage                   +14.8                   +3.7                     +0.1                   +0.3


                         As above, faculty at all four-year institutions                +15.3                    +5.2                     +0.2                   +0.9

                                                                           0    +20       +40          0       +20                0    +2     +4          0     +5
                                                                                          Difference from control at six months (95% confidence interval)


Figure S15: Robustness of the intention-to-treat estimates.
Note: Each row re-estimates the effects in Fig. 2 with one change to the sample, the coding or the weights (reweighting by
attitudes to AI is in Fig. S23); the top row is the main specification, also marked by the dotted line. Projects started and papers
out are from Poisson models and shown as percentage changes; paper quality and effort are from linear models and shown
in points on the 0–100 percentile scale (the control group’s six-month standard deviations are 13.3 and 21.9 points). Unless
otherwise noted, all analyses include our pre-registered control variables. Standard errors are clustered by department. We
construct population weights by discipline and career stage using data from NSF surveys and Statistics Canada. Bars are 95%
confidence intervals.


                                                                                              S28
                                                              Invited by email
                                                 44,782 researchers, 18 Feb to 19 Mar 2026


                                                Consented and completed the baseline survey
                                                                 1,789


                                                                                                                              Not eligible
                                                                                                                                 577


                                                                   Eligible
                                                                    1,212


                Early adopters: 249
            already used Claude Code,
                                                                          Randomized by department
               Cursor, Codex or other
                                                                      963 researchers in 772 departments
             advanced AI coding tools;
                  not randomized
       (1 did not confirm consent, dropped)


                                                         Treated                                           Control
                                                  400 (321 departments)                             563 (451 departments)


                                                                                                  Duplicate record dropped: 1
                                                      Analysed: 400                           Did not confirm consent, dropped: 2
                                                                                                        Analysed: 560


                                               Three−month survey finished                       Three−month survey finished
                                                         302                                               402


         Six−month survey finished: 174       Six−month survey finished: 327                    Six−month survey finished: 440
             Scored paper pair: 146              including unfinished: 351                         including unfinished: 467


                                                  Count outcomes: 338                                Count outcomes: 452
                                                 Scored paper pair: 294                             Scored paper pair: 406
                                                 (13 from public papers)                            (24 from public papers)


Figure S16: Participant flow.
Note: Number of researchers at each stage of recruitment, assignment and follow-up. Eligibility was assessed from the baseline
survey and CVs and includes a PhD after 1990 (or current doctoral study) and some time spent coding. Early adopters already
used Claude Code, Cursor or Codex, or other AI coding tools in comparably advanced ways. Count outcomes are researchers
who answered the productivity questions at baseline and six months; scored paper pairs have a usable paper at both, with the
six-month paper either shared through the survey or, for researchers without one, a working paper they posted publicly.


                                                               S29
Figure S17: Tutorial website for treated researchers.
Note: (A) Landing page, with three case studies and installation instructions. (B) The 20-minute tutorial, which runs inside
Claude Code on a practice dataset, and six short reference modules. Treated researchers received the link with their access
code. Screenshots taken in November 2026.


                                                           S30
                                     Projects started (% difference)                        Papers out (% difference)
                                     Means: early adopters 2.9, control 2.9                 Means: early adopters 3.4, control 3.9


                      No controls                                  0.0                                              −13.2


       Discipline and career stage                                            +9.7                                                   +9.7


                                         −20              0             +20                       −20            0             +20
                                                  Early adopters minus control at baseline (% difference, 95% confidence interval)


Figure S18: Early adopters’ research output at baseline.
Note: Percentage differences between early adopters and the control group in empirical projects started and papers out in
the six months before the baseline survey, from Poisson models without controls (open circles) and with discipline and
career-stage fixed effects (filled circles). Means are unadjusted counts. Bars are 95% confidence intervals with standard errors
clustered by department, each early adopter its own cluster.


                                                                         S31
                        A Hours of AI use per work day

                                     Claude Code

                                          Other AI

                                             All AI

                                                      -2                 0             +2               +4
                                                                     Difference from control (hours)

                        B AI coding tools used

                                     Claude Code


                                            Cursor

                                  Codex (OpenAI)

                                Chatbot for coding

                                                           0               +20              +40              +60
                                                               Difference from control (percentage points)

                        C AI subscriptions

                                 Claude (any plan)

                               ChatGPT (any plan)

                                    Google Gemini

                        Copilot, Cursor or Windsurf

                                   No subscription

                                                                        0                   +20                    +40
                                                               Difference from control (percentage points)


                                                                        Treated        Early adopters


Figure S19: Claude Code and other AI use at six months.
Note: (A) Difference from the control group in hours of use on a typical work day: Claude Code, other AI tools, and all AI
tools, of which Claude Code is a part. (B) Difference in the share using each AI coding tool; only regular users of an AI
coding assistant were asked, and everyone else counts as not using any. (C) Difference in the share with access to each AI
subscription, their own or their institution’s. Estimates control for the pre-registered covariates (for early adopters, without
the baseline AI-use covariates), with standard errors clustered by department. Bars are 95% confidence intervals.


                                                                   S32
                Dark: very likely Bright: likely


                Doctoral student coauthors


                        Postdoc coauthors


                         Faculty coauthors


                     Doctoral student RAs


                       Undergraduate RAs


                                           0%         25%             50%              75%             100%

                                                         Control   Treated    Early adopters


Figure S20: Expected collaborators on the next empirical project.
Note: Share of each group likely (bright) or very likely (dark) to work with each type of collaborator on their next empirical
project, in the six-month survey. Values are adjusted means as in Fig. S8, with 95% confidence intervals.


                                                            S33
                                                               Treated         Control


                                                            Answered the six-month survey                       Scored paper pair
                                                               (arm × group: p = 0.33)                       (arm × group: p = 0.30)

                All                         All analysed


                                       Doctoral student

                      Postdoc or other research position

          Position                   Assistant professor

                                    Associate professor

                                          Full professor


                                             Economics

                             Management and business

                                        Political science

        Discipline                          Psychology

                                           Public health

                                              Sociology

                                                   Other


                                                   0 to 2
 Papers out before
                                                  3 or 4
         baseline
                                              5 or more


         AI coding                                   No
          assistant
        at baseline                                 Yes


                                        Lowest quartile

                                        Second quartile
       Department
           status
                                           Third quartile

                                        Highest quartile

                                                            50%   60%    70%    80% 90% 100%             50% 60%       70%   80%   90% 100%
                                                                                   Share of researchers in the group


Figure S21: Response at six months by arm and baseline characteristics.
Note: Share of treated and control researchers who answered the six-month research-output questions (left) and who have
a scored baseline and six-month paper (right), within groups defined at baseline. Department status is the quartile of the
department’s U.S. News ranking. Dotted lines mark the share among all analysed researchers, both arms pooled (82.5% and
72.9%). Each panel reports a department-clustered test that all arm-by-group interactions are zero in a linear probability
model of response. Bars are 95% confidence intervals.


                                                                    S34
                                                                             Residual standard deviations
                                                       0.0                     1.0                      2.0                       3.0
                                                                                                                                                    +30
                              +0.6                                                 95% CI
                                                                                   reaches zero

                                                                                                                                                    +20


Effect on projects started,
                              +0.4


                                                                                                                                                          % of control mean
                              +0.2                                                                                                                  +10


   always-respondents           0                                                                                                                   +0


                              −0.2                  Latest treated
                                                    respondents                                                                                     −10

                                     −1                  0                  1               2                  3                4               5
                                          Extra projects of the marginal treated respondents, relative to always-respondents in the same decile


Figure S22: Sensitivity of the effect on projects started to differential response.
Note: The line shows the sensitivity of the projects started result to differential response rates, assuming different productivity
gaps between the extra (trimmed) treated respondents and the rest of the treatment group. The x axis plots the assumed
additional projects started among the trimmed group, while the y axis plots the projects started effect size after trimming.
The band is the 95% confidence interval; standard errors are from bootstrap draws clustered by department.


                                                                                       S35
                                                     A Projects started (% change)                                    B Papers out (% change)
                                               +40                             Study sample                     +30                               Study sample


                                               +30                                                              +20


                                               +20
                                                                                                                +10


       Difference from control at six months
                                               +10
                                                                                                                  0

                                                 0


                                                     C Paper quality (points)                                         D Paper effort (points)
                                                                               Study sample                                                       Study sample

                                               +4
                                                                                                                 +5

                                               +2


                                                                                                                  0
                                                 0


                                               −2
                                                                                                                 −5
                                                     −1        −0.5          0          +0.5          +1              −1         −0.5             0          +0.5   +1
                                                                Population's mean AI optimism relative to the sample (standard deviations of the baseline index)


Figure S23: Intention-to-treat effects in populations more or less optimistic about AI than the
sample.
Note: Each line shows the effect in Fig. 2 re-estimated with weights that shift the sample’s mean on a baseline index of
optimism about AI by the amount on the horizontal axis; zero is the unweighted estimate. The index combines expected
productivity gains from AI, the expected effect of AI on social science and any use of generative AI in research. The weights
are those closest to uniform that achieve each shift (exponential tilting), computed in steps of 0.1 standard deviations. Baseline
respondents who did not finish the survey were 0.15 standard deviations less optimistic than finishers. Shaded bands are 95%
confidence intervals.


                                                                                                         S36
  A Single-authored six-month paper                                       B Coauthored six-month paper

                            Control                                                                 Control

                                      -0.5                                                                    +1.2
  Paper quality                                                           Paper quality
                                             +1.1                                                                          +6.3


                                               +1.3                                                                +1.7
   Paper effort                                                            Paper effort
                                                -0.2                                                                               +9.4


                  -8   -4     0        +4           +8   +12   +16                        -8   -4     0       +4      +8     +12   +16


                                                                     Treated       Early adopters


Figure S24: Paper quality and effort relative to control, by authorship of the six-month paper.
Note: As Fig. 2B, but in score points on the 0–100 percentile scale, estimated separately for single-authored (A) and coauthored
(B) six-month papers: 76 treated, 89 control and 49 early-adopter papers in A, and 145, 196 and 71 in B. Models control for
the baseline paper’s score, draft recency and the pre-registered covariates, with standard errors clustered by department; early
adopters are compared with control researchers whose paper has the same authorship, without the baseline AI-use covariates.
Papers whose byline could not be read and the public working papers are left out. Bars are 95% confidence intervals.


                                                                      S37
                                    A Projects started per month                        B Papers out per month
                                                                                 1.25


                             0.75                                                1.00


                                                                                 0.75
                             0.50

                                                                                 0.50

                             0.25
                                                                                 0.25


             Adjusted mean
                             0.00                                                0.00

                                    C Paper quality (index)                             D Paper effort (percentile)
                                                                                  55

                             45.0
                                                                                  50
                             42.5

                                                                                  45
                             40.0


                             37.5                                                 40


                             35.0
                                                                                  35
                                      Baseline     3 months     6 months                  Baseline      3 months      6 months


                                                              Control       Treated         Early adopters


Figure S25: Research output and paper quality at baseline, three months and six months.
Note: Adjusted means for the control group, treated researchers and early adopters at each survey wave. Projects started and
papers out are per month of each survey’s recall period (the previous six months at baseline and six months, the previous three
months at three months); paper quality and effort are scores of the paper submitted at each wave. Each model controls for
the pre-registered covariates except baseline output, with standard errors clustered by department; early-adopter comparisons
also omit the baseline AI-use covariates, as in Fig. 2. Means are evaluated at the control group’s covariate values. Bars are
95% confidence intervals.


                                                                           S38
Supplementary Tables

                                 Table S1: Baseline characteristics by group.
                                                                          Treated vs control     Early adopters vs control
                                              Control        Treated       SMD          p        Early adopters       SMD
Discipline (%)
  Communication                                 2.9             5.0       +0.11       0.178            0.8           −0.15
  Economics                                    11.8            12.8       +0.03       0.718           32.7           +0.50
  Education                                     3.9             4.5       +0.03       0.676            0.8           −0.21
  Management and business                      15.4            15.0       −0.01       0.890           14.9           −0.01
  Other                                         4.1            1.8        −0.14       0.033           4.8            +0.04
  Political science                            16.6            16.2       −0.01       0.920           23.0           +0.16
  Psychology                                   15.9            15.5       −0.01       0.896           8.9            −0.21
  Public health                                 7.7            7.8        0.00        0.972           2.4            −0.24
  Sociology                                    21.8            21.5       −0.01       0.943           11.7           −0.27
Position (%)
  Doctoral student                             27.9            29.0       +0.03       0.734           44.0           +0.34
  Postdoc or other                              6.2             6.8       +0.02       0.778           10.1           +0.14
  Assistant professor                          25.9            25.0       −0.02       0.760           25.4           −0.01
  Associate professor                          20.5            19.8       −0.02       0.773           12.5           −0.22
  Full professor                               19.5            19.5        0.00       0.989            8.1           −0.33
Productivity and career
  Survey output percentile                  0.52 (0.28)    0.51 (0.29)    −0.05       0.402        0.50 (0.31)       −0.08
  Publications on CV, 2024–26                4.8 (7.3)      4.4 (5.9)     −0.05       0.418         2.5 (3.7)        −0.38
  Log total authors on CV papers,           2.80 (1.36)    2.72 (1.38)    −0.05       0.484        2.10 (1.35)       −0.51
  3 years
  Years since PhD                           8.6 (10.0)      8.9 (10.0)    +0.02       0.762         3.9 (6.7)        −0.55
AI use and coding
  Uses generative AI for research (%)          77.0            79.5       +0.06       0.353           100.0          +0.72
  Regularly uses an AI coding                  8.2             9.8        +0.05       0.411           100.0          +1.84
  assistant (%)
  Coding and data analysis (%)              28.3 (14.8)    29.2 (14.9)    +0.07       0.328        38.4 (15.9)       +0.66
Baseline research output and time use
  Projects started                           2.9 (1.6)      2.8 (1.6)     −0.07       0.324        2.9 (1.8)          0.00
  Papers out                                 3.9 (3.1)      3.7 (2.8)     −0.07       0.255        3.4 (3.6)         −0.15
  Reading minus coding (pp)                 −7.9 (21.0)    −9.3 (20.4)    −0.06       0.324       −20.5 (21.1)       −0.60
Baseline paper
  Quality score (0–100)                     35.9 (13.3)    35.8 (13.5)    −0.01       0.892        41.0 (15.5)       +0.36
  Effort score (0–100)                      39.2 (20.9)    37.1 (20.5)    −0.10       0.138        46.8 (23.2)       +0.35
Researchers                                     560            400                                     248
  with a scored baseline paper                  550            391                                     146

Note: Shares/means with standard deviations at baseline. Output percentile within discipline and position; years since PhD
expected (≤ 0) for students; coding and data analysis as a share, and reading minus coding in percentage points, of research
time in a typical week. SMD: difference from the control mean over the square root of the mean of the two variances (for
           𝑝(1 − ¯
shares, of ¯      𝑝)). p: regression on treatment, standard errors clustered by department; joint test that the pre-registered
controls do not predict treatment, 𝜒2 (22) = 15.6, 𝑝 = 0.83.


                                                            S39
Table S2: Effects of assignment to Claude Code on the pre-registered productivity outcomes.
                                                 Poisson (log points)                             OLS (points)
                                        Projects started          Papers out           Paper quality           Paper effort
                                         (1)         (2)         (3)        (4)        (5)        (6)         (7)        (8)
 Assigned to Claude Code               0.118       0.128       0.013      0.035       0.318      0.248      1.173       0.994
                                      (0.045)     (0.046)     (0.052)    (0.052)     (0.802)    (0.778)    (1.382)     (1.345)
 Baseline value of the outcome         0.860       0.757       0.828      0.736       0.620      0.597      0.547       0.523
                                      (0.058)     (0.070)     (0.045)    (0.151)     (0.032)    (0.033)    (0.034)     (0.035)
 Observations                           790         790        790         790        700         700        700        700
 Effect                               +12.6%      +13.6%      +1.4%       +3.5%      +0.32       +0.25      +1.17      +0.99
 p, treatment (normal)                 0.009       0.005      0.794       0.502      0.692       0.750      0.396      0.460
 p, randomization inference                        0.005                  0.501                  0.749                 0.451
 p, Holm                                           0.010                  0.502
 Control mean                           2.22        2.22        3.04       3.04       37.85      37.85      40.20       40.20
 Registered controls                     No         Yes          No        Yes         No         Yes        No          Yes
 Draft recency fixed effects                                                           Yes        Yes        Yes         Yes

Note: Intention-to-treat estimates; coefficients with standard errors in parentheses. Columns 1–4: Poisson quasi-maximum
likelihood, coefficients in log points, baseline value entering as log(1 + count), effect exp(𝑏) −1 in percent; columns 5–8: OLS
on the paper’s score, effects in points. Randomization-inference 𝑝-values compare the clustered 𝑡-statistic with its distribution
over 10,000 allocations re-drawn with the registered constrained randomization; Holm 𝑝-values adjust for the two primary
outcomes. Pre-registered controls (Table S11); standard errors clustered by department.


                                                             S40
                      Table S3: Early adopters compared with the control group.
              Outcome and controls                                           Estimate [95% CI]             p
              Projects started (%)
                Registered controls without prior AI use                     +24.3 [+9.6, +41.1]       <0.001
                Registered controls without AI coding assistant use          +24.5 [+9.3, +41.8]       <0.001
                All registered controls                                      +15.7 [−6.8, +43.6]        0.186
                Baseline value, discipline and position only                 +20.9 [+7.3, +36.2]        0.002
              Papers out (%)
                Registered controls without prior AI use                    +27.5 [+9.0, +49.0]           0.002
                Registered controls without AI coding assistant use         +27.8 [+9.1, +49.8]           0.002
                All registered controls                                     +11.6 [−11.8, +41.2]          0.362
                Baseline value, discipline and position only                +20.5 [+3.3, +40.6]           0.017
              Paper quality (points)
                Registered controls without prior AI use                    +3.68 [+1.46, +5.90]        0.001
                Registered controls without AI coding assistant use         +3.87 [+1.63, +6.10]       <0.001
                All registered controls                                     +2.41 [−2.16, +6.97]        0.301
                Baseline value, discipline and position only                +4.45 [+2.11, +6.79]       <0.001
              Paper effort (points)
                Registered controls without prior AI use                   +5.20 [+1.28, +9.12]           0.009
                Registered controls without AI coding assistant use        +5.39 [+1.42, +9.36]           0.008
                All registered controls                                    +5.18 [−1.55, +11.91]          0.132
                Baseline value, discipline and position only               +5.72 [+1.78, +9.66]           0.004

Note: Differences between early adopters and the control group at six months, with 95% confidence intervals. Early adopters
are researchers who reported regular coding agent use in the baseline survey, and were therefore excluded from the experiment,
but included in future surveys. Models use the same overall specifications as the main models and changes to controls are
noted in the table rows. N = 630 (projects started and papers out) and 552 (paper quality and effort).


       Table S4: LATE estimates of the effect of Claude Code use on research outcomes.
                                        Effect per daily hour                  First stage       Control       Sample
         Outcome                              [95% CI]              p      Hours/day         F    mean            n
         Counts (number)
           Projects started            +0.33 [+0.07, +0.59]       0.014      +0.90       15.9      2.22           789
           Papers out                  +0.08 [−0.25, +0.42]       0.636      +0.90       15.6      3.04           789
         Survey measures (percentage points)
           Reading minus coding −1.17 [−4.19, +1.85]              0.447      +0.89       15.4     −5.52           790
           Prefers solo authorship +1.92 [−4.31, +8.14]           0.546      +0.86       14.7     21.41           791
         Paper scores (points)
           Paper quality               +0.50 [−1.10, +2.11]       0.536      +0.94       16.2     37.63           684
           Paper effort                +1.38 [−1.26, +4.02]       0.306      +1.00       18.2     39.78           684

Note: Two-stage least squares estimates of the effect of one additional hour of daily Claude Code use on each pre-registered
outcome at six months. Treatment assignment instruments hours using Claude Code. We measure hours of Claude Code use
as the mean of three-month and six-month survey reports, capped at 16 hours per day. All models use pre-registered controls;
standard errors clustered by department.


                                                            S41
              Table S5: Effects of Claude Code use under alternative measures of use.
     Measure of use                                   Estimate [95% CI]           F       Estimate [95% CI]           F
     A. Paper quantity                                Projects started (number)              Papers out (number)
        Daily hours (registered)                     +0.33 [+0.07, +0.59]      15.9     +0.08 [−0.25, +0.42]         15.6
          Anderson–Rubin 95% interval                   [+0.10, +0.72]                     [−0.30, +0.47]
        Daily hours, as reported (no cap)            +0.31 [+0.06, +0.55]      15.6     +0.08 [−0.24, +0.39]         15.3
        Daily hours, weekly rule                     +0.57 [+0.10, +1.04]      14.3     +0.14 [−0.45, +0.73]         13.9
        Daily hours, finished responses only         +0.31 [+0.05, +0.57]      14.8     +0.08 [−0.27, +0.42]         14.6
        Daily hours, six months only                 +0.36 [+0.04, +0.69]       9.0     +0.09 [−0.28, +0.46]          8.8
        Daily hours, three months only               +0.31 [+0.09, +0.54]      19.2     +0.15 [−0.16, +0.45]         19.3
        Regular use, six months (0/1)                +1.58 [+0.28, +2.87]      28.5     +0.38 [−1.39, +2.15]         28.4
        Regular use, three or six months (0/1)       +1.62 [+0.36, +2.88]      30.8     +0.31 [−1.37, +2.00]         30.6
     B. Paper quality and effort                        Paper quality (points)               Paper effort (points)
        Daily hours (registered)                    +0.50 [−1.10, +2.11]       16.2     +1.38 [−1.26, +4.02]         18.2
          Anderson–Rubin 95% interval                  [−1.31, +2.33]                      [−1.42, +4.51]
        Daily hours, as reported (no cap)           +0.48 [−1.03, +1.99]       15.4     +1.30 [−1.19, +3.80]         17.4
        Daily hours, weekly rule                    +0.77 [−1.67, +3.21]       17.7     +2.10 [−1.90, +6.09]         20.4
        Daily hours, finished responses only        +0.34 [−1.33, +2.01]       14.9     +0.87 [−1.84, +3.58]         16.7
        Daily hours, six months only                +0.39 [−1.37, +2.16]        9.1     +0.90 [−1.94, +3.74]         10.5
        Daily hours, three months only              +0.80 [−0.61, +2.21]       19.2     +1.88 [−0.51, +4.28]         20.9
        Regular use, six months (0/1)               +1.75 [−6.93, +10.44]      26.7     +4.54 [−9.52, +18.60]        29.7
        Regular use, three or six months (0/1)      +2.34 [−5.36, +10.05]      31.9     +6.69 [−6.06, +19.44]        35.3

Note: Two-stage least squares estimates of the effect of each measure of Claude Code use, with assignment as the instrument;
95% confidence intervals in brackets and first-stage F statistics. Daily hours are hours of Claude Code use on a typical work
day, the mean of the three- and six-month reports, capped at 16, unless stated; the first row is the pre-registered estimate
(Table S4), and its Anderson–Rubin interval is robust to a weak first stage. The weekly rule assumes reports of more than
12 hours of both Claude Code and AI use are weekly totals and divides them by five; finished responses only uses finished
six-month responses. Regular use is the measure of Fig. 1A, counting Claude Code only. Pre-registered controls (Table S11);
standard errors clustered by department.

         Table S6: AI use other than Claude Code, by assignment and Claude Code use.
                                                    Other AI use (hours a day)           Paid Claude plan (pp)
        Comparison                                  Estimate [95% CI]         F        Estimate [95% CI]          F
        All researchers                            −0.30 [−0.89, +0.29]                +11.1 [+4.3, +17.9]
        Per hour of Claude Code use (2SLS)         −0.38 [−1.12, +0.36]       8.6      +13.8 [+3.9, +23.6]       8.6
        Per complier (2SLS)                        −1.57 [−5.08, +1.93]      27.9     +76.4 [+39.1, +113.6]     27.5
        Non-users at six months                    +0.12 [−0.66, +0.91]                +7.6 [−1.1, +16.3]
        Control mean                                        3.72                               53.4

Note: Estimates at six months for hours of AI use other than Claude Code on a typical work day (all AI hours minus Claude
Code hours) and for the share with a paid Claude plan, own or institutional, in percentage points (pp). The first and last
rows compare treated and control researchers: all (as in Fig. S19), and those not regularly using Claude Code at six months
(control non-users include compliers as well as researchers who would not have used it either way). The two-stage least
squares (2SLS) rows instrument daily hours of Claude Code use, or regular use (the measure of Fig. 1A, counting Claude
Code only; compliers in Table S10), with assignment. F: first-stage F statistic. Pre-registered controls (Table S11); standard
errors clustered by department.


                                                            S42
     Table S7: Coauthors, research assistants and AI on the steps of the six-month paper.
                                                                      AI tool
                                                        Did the step (%)        Did not (%)
                                     A. Coauthor
                                        Did the step       37.6 (823)         49.6 (3,321)
                                        Did not           62.4 (1,365)        50.4 (3,374)
                                     B. Research assistant
                                        Did the step      7.6 (166)            8.1 (544)
                                        Did not         92.4 (2,022)          91.9 (6,151)
                                     Steps                    2,188               6,695

Note: Respondents reported who did each of ten steps of the empirical project they shared at six months, from the research
idea to revising, and could name several. Each step that was part of the project is one observation; cells are column percentages
within each panel, with numbers of steps in parentheses. The table pools control, treated and early-adopter respondents who
finished the six-month survey (924 people, 8,883 steps).


                                                             S43
                            Table S8: Sampling frame by recruitment source.
 A. Researchers invited, baseline completers and randomized participants
Source                                             Invited    Invited (%)     Any source   Completers       Randomized
Department web pages                               28,340             63.3        28,340             950            538
OpenAlex                                           11,336             25.3        11,861             414            263
Federal grant databases                               229              0.5           244              10              5
Conference programs                                 4,685             10.5         5,752             176            114
  Academy of Management 2025                        3,178              7.1         3,644             104             69
  American Sociological Association 2025              891              2.0         1,339              37             20
  Population Association of America 2025              526              1.2           727              32             24
  People & Organizations 2024–25                       71              0.2           188               1              0
  Conference not recorded                              19              0.0            48               2              1
Not attributable                                      192              0.4             –              78             37
Total                                              44,782            100.0                          1,628           957

 B. Researchers invited, by discipline group
Source                        Soc.     Pol. sci.     Econ.      Mgmt.        Psych.   Pub. health       Other      Total
Department web pages        4,410        4,630       1,483         3,163     3,831         3,702        7,121    28,340
OpenAlex                    3,793          731       1,822           864     1,381            26        2,719    11,336
Federal grant databases         8            0           1             0       175            35           10       229
Conference programs           811            1           0         3,237         1             0          635     4,685
Not attributable               22            9           1             2        29             0          129       192
Total                       9,044        5,371       3,307         7,266     5,417         3,763       10,614    44,782

Note: Invited researchers are categorized by the source through which we first identified them; “Any source” column counts
everyone a source lists. Federal grant databases are NIH RePORTER and the NSF award database (holders of NIH F32 and
K99 and NSF SBE postdoctoral fellowships). OpenAlex researchers were found in the OpenAlex author and works data
rather than on department pages.


                                                             S44
                            Table S9: Deviations from the pre-registered plan.
    Change                                                                    Outcomes       Robustness check
                                                                              seen
    A. Departures from what the plan states
    Treated share targeted at 400/963 in each balance cell rather than        No
    equal allocation; publications used only in the acceptance check
    One researcher randomized twice (once into each arm) under two            Yes
    addresses; the treated record, under which access was received,
    kept and the control record dropped
    Three people who agreed to the initial consent but answered “no”          Yes
    when later asked to confirm their consent to participate were
    included in follow-ups in error and were dropped
    Empirical-paper screen not fully applied: 44 randomized                   Yes            Without the 17
    researchers who said their baseline paper had no empirical
    analysis were kept; on reading, the papers of 17 were not
    empirical
    Papers out excludes publications, as in the plan’s variable table         No             With publications
    (its Section 2 text includes them)
    B. Choices on points the plan leaves open
    Publications counted from 2024 to 2026 for “the last three years”         No
    Quality scored with Claude Opus 5.5 and prompt v2; the quality            No             Comparison of the two
    validation used an earlier model                                                         models
    Paper upload made optional                                                Partly         Effect on supplying a
                                                                                             paper
    Unfinished six-month sessions that reached the outcome items              Yes            Finished responses only
    counted as responses
    A blank baseline count beside an answered one read as zero:               Yes            Blanks left missing
    respondents saw an untouched slider at 0
    Daily hours of use capped at 16                                           Yes            Uncapped hours
    Five people with two finished six-month responses: the first is           Yes
    used

Note: Panel A describes departures from our preregistration plan; panel B describes analytical choices that we did not specify
in advance through the preregistration plan. The “Outcomes seen” column indicates whether we had seen the results of the
six-month survey data when we made the decision. “Robustness check” column indicates how each deviation is handled in
the analyses.


                                                            S45
       Table S10: Baseline characteristics of compliers, always-takers and never-takers.
                                                                 Randomized researchers
                                                  All      Compliers     Always-takers     Never-takers    Early adopters
Position (%)
  Doctoral student                                29.2    33.4 (11.4)         38.6             25.0              44.0
  Postdoc or other                                 7.0     15.9 (7.3)          5.9              5.2              10.1
  Assistant professor                             25.4     5.8 (10.0)         28.7             29.2              25.4
  Associate professor                             19.9     22.3 (9.2)         16.8             19.8              12.5
  Full professor                                  18.4    22.6 (8.0)          9.9              20.8              8.1
Discipline (%)
  Economics                                       11.9    20.2 (10.3)         19.8             9.4               32.7
  Political science                               17.3    19.4 (10.3)         17.8             16.7              23.0
  Sociology                                       21.9    22.0 (12.4)         27.7             18.8              11.7
  Management and business                         15.6      6.0 (7.5)         13.9             16.7              14.9
  Psychology                                      15.1     18.4 (8.1)          7.9             16.1               8.9
  Other fields                                    18.1     13.9 (8.9)         12.9             22.4               8.9
Department and career
  Department status in top quartile (%)           24.4    46.8 (12.7)         23.8             20.6              32.9
  Survey output percentile                        0.51    0.51 (0.07)         0.51             0.50              0.50
  Publications on CV, 2024–26                      4.6     4.4 (1.2)           3.6              4.5               2.5
  Years since PhD                                  8.2     9.4 (2.2)           5.7              9.1               3.9
AI use, views and coding
  Uses generative AI for research (%)             78.7     88.5 (8.8)         81.2              77.1            100.0
  Regularly uses an AI coding assistant (%)        9.0     18.9 (8.2)         12.9              5.7             100.0
  AI-optimism index (SD)                         −0.01    0.26 (0.21)         0.04             −0.06            0.89
  Coding and data analysis (%)                    29.1    35.3 (3.6)          32.8             27.3             38.4
Baseline research, last six months
  Projects started                                2.8       2.5 (0.3)          2.9             2.8                2.9
  Papers out                                      3.8       3.4 (0.6)          3.5             3.8                3.4
  Quality of the baseline paper (0–100)           35.8     37.9 (3.6)         39.7             33.6              41.0
  Effort of the baseline paper (0–100)            38.0     33.1 (5.6)         46.5             33.8              46.8
Share of randomized researchers (%)              100.0        18.3            23.0             58.7
Researchers                                       767                         101              192               248

Note: Shares or means are taken from the baseline survey. We define treatment compliance based on regular use of Claude
Code reported at the six-month survey. Always-takers are measured as control researchers who regularly used coding
agents; never-takers are measured as treated researchers who did not. Complier means are two-stage least squares estimates,
instrumented by assignment (Abadie 2003).


                                                           S46
                                 Table S11: Pre-specified control variables.
                                                                                                            Missing
    Variable                 Definition                                            Source               C     T   EA
    Discipline group         Fixed effects for nine groups: sociology, political   Baseline survey,     0     0    0
                             science, economics, management and business,          CV
                             psychology, public health, education,
                             communication, other
    Position                 Fixed effects for five positions: doctoral student,   Baseline survey,     0     0    0
                             postdoc or other research position, assistant,        CV
                             associate and full professor
    Baseline output          Papers out in the previous six months (working        Baseline survey      5     5    4
                             papers, first submissions and resubmissions), as
                             a percentile within discipline and position
    Publications             Number of publications dated 2024 to 2026             CV                   0     0   10
    Generative AI use        Indicator for any use of generative AI in research    Baseline survey      0     0    0
                             at baseline
    AI coding assistant      Indicator for regular use of an AI coding             Baseline survey      0     0    0
    use                      assistant at baseline
    Coding time              Share of research time spent coding at baseline       Baseline survey      0     0    0
    Years since PhD          Years since the PhD and its square; for doctoral      CV, baseline         3     1   14
                             students, years until expected completion, as a       survey
                             negative number
    Coauthors                Logarithm of the total number of authors,             CV, OpenAlex,        0     0    9
                             counting the respondent, summed over the              baseline paper
                             respondent’s papers from the previous three
                             years and the baseline paper
    Draft recency            Indicators for when the six-month paper’s first       Six-month                  –
                             full draft was completed: before January 2026;        survey
                             January to March 2026; each month from April
                             to October 2026; no full draft yet; no answer;
                             public working paper

Note: Every model includes the first nine controls; the models predicting quality and effort also control for how recently
the draft provided by the researcher was written. The missing columns indicate the number of control (C), treated (T) and
early-adopter (EA) researchers (560, 400 and 248 in total) whose values were missing and replaced by the sample median.
CV-derived information was extracted with a language model.


                                                          S47
             Table S12: Bounds on treatment effects allowing for differential response.
                                        Observed (%)         Untrimmed               Tightened bounds
               Outcome                Treated    Control      difference       Lee bounds            95% CI
               Paper scores (points)
                 Paper quality       73.5          72.5         +0.58        [+0.03, +1.26]      (−1.49, +2.69)
                 Paper effort        73.5          72.5         +1.39        [+0.21, +2.16]      (−2.41, +4.68)
               Counts (number)
                 Projects started       84.8       80.9         +0.30        [+0.18, +0.40]      (−0.01, +0.59)
                 Papers out             84.8       80.9         +0.06        [−0.19, +0.26]      (−0.48, +0.54)

Note: Lee bounds estimate how nonresponse could bias coefficients. Treated researchers respond at slightly higher rates
than control researchers. For the Lee bounds, we remove the highest outcome treated researchers (lower bound) and lowest
outcome value treated researchers (upper bound), until response rates between treated and controls are equal. Tightened
bounds use each outcome net of its prediction from the pre-registered model (the baseline value of the outcome and the
pre-registered controls, without the recency control), and trim within deciles of that prediction for the counts and terciles for
quality and effort.


                                                             S48
                                 Table S13: Flagship journals by discipline.
    Discipline                  Flagship journals                                                      Papers
    Economics                   American Economic Review; Econometrica; Journal of Political             102
                                Economy; Quarterly Journal of Economics; Review of Economic Studies
    Management and              Academy of Management Journal; Administrative Science Quarterly;          49
    business                    Management Science; Organization Science; Strategic Management
                                Journal; Journal of Applied Psychology; MIS Quarterly; Journal of
                                Marketing; Journal of Marketing Research; Journal of Consumer
                                Research; Marketing Science; Operations Research
    Political science           American Political Science Review; American Journal of Political          44
                                Science
    Psychology                  Psychological Science; Journal of Personality and Social Psychology       70
    Public health               American Journal of Epidemiology; American Journal of Public Health;      61
                                Epidemiology; International Journal of Epidemiology
    Sociology                   American Sociological Review; American Journal of Sociology               52
    Total                                                                                                378

Note: Flagship papers among the 1,562 open-access validation papers, by the journal’s discipline.


                                                           S49
               Table S14: Effects of assignment on the components of the outcomes.
                         Outcome                                   Difference [95% CI]         p
                         A. Papers out and its components (% change)
                            Papers out (registered)             +3.5 [−6.4, +14.5]          0.502
                            Working papers not yet submitted +16.3 [−14.7, +58.6]           0.340
                            First journal submissions           +3.8 [−9.6, +19.3]          0.595
                            Resubmissions                       0.0 [−11.0, +12.4]          1.000
                         B. Paper quality dimensions (control-group standard deviations)
                            Quality index (registered)          +0.02 [−0.10, +0.13] 0.750
                            Contribution                        +0.01 [−0.10, +0.13] 0.828
                            Theory                              +0.03 [−0.10, +0.16] 0.638
                            Research design                     +0.02 [−0.10, +0.14] 0.717
                            Data                                +0.02 [−0.10, +0.14] 0.773
                            Analysis execution and robustness +0.05 [−0.07, +0.17] 0.392
                            Claims–evidence alignment           −0.04 [−0.18, +0.09] 0.501
                         C. Paper effort components (control-group standard deviations)
                           Effort percentile (registered)       +0.05 [−0.08, +0.17] 0.460
                           Data effort                          +0.04 [−0.09, +0.17] 0.521
                           Measurement effort                   +0.02 [−0.11, +0.15] 0.764
                           Methods effort                       +0.08 [−0.04, +0.20] 0.169
                           Theory effort                        +0.01 [−0.12, +0.14] 0.915
                           Log person-hours                     +0.04 [−0.09, +0.16] 0.555

Note: Intention-to-treat effects from the pre-registered models. A: Poisson model with the baseline value of the same count,
on the sample of the main papers-out model (790 researchers, 338 treated). B and C: linear model of each score of the
six-month paper on the same score of the baseline paper and draft recency (700 paper pairs, 294 treated); the quality index
is the mean of the six quality dimensions, and person-hours is the model’s rough estimate of the hours the paper would have
taken with pre-2023 tools. Pre-registered controls (Table S11); standard errors clustered by department.


        Table S15: Effect of assignment on when the six-month paper was first drafted.
     First full draft completed                     Control (%)    Treated (%)     Difference, pp [95% CI]        p
     Before January 2026                                30.4           37.5           +7.4 [+0.2, +14.6]        0.045
     January to March 2026                              13.4           11.5           −2.1 [−7.0, +2.8]         0.409
     April to October 2026 (after assignment)           48.0           47.3           −1.0 [−8.5, +6.5]         0.795
     No full draft yet                                   8.2            3.7           −4.3 [−7.8, −0.8]         0.017

Note: Respondents who shared a six-month paper through the survey and said when its first full draft was completed (700
researchers, 296 treated). Control and Treated are raw shares; differences are from linear probability models, in percentage
points, with 95% confidence intervals. Assignment was on March 25, 2026. Pre-registered controls (Table S11); standard
errors clustered by department.


                                                           S50
