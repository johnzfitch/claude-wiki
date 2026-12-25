---
title: "Anthropic Economic Index report: Undercurrents, Appendix"
source_url: https://www.anthropic.com/document/economic-index-december-2026-appendix
description: "PDF, 19 pages"
published: 2026-12-15
---

# Anthropic Economic Index report: Undercurrents, Appendix

**Appendix to “Anthropic Economic Index report: Undercurrents”**

December 2026

## APPENDIX A: Labor productivity

We outline data and methods for estimating the effects of AI exposure on labor productivity.

### A.1 Industry AI exposure and labor productivity

An industry’s AI exposure is the average observed exposure of workers employed in that industry. Specifically, exposure_i = ∑_o w_i_o · exposure_o /∑_o w_i_o, where w_i_o is the weight for industry i and occupation o and exposure_o is observed exposure for occupation o. When analyzing labor productivity and the labor share, we weighted occupations by employment and wages from the 2021–2022 Occupational Employment and Wage Statistics (OEWS); for other outcomes, we weighted by employment.

Labor productivity equals real value added per hour worked. We used quarterly real value-added data for industries from the Bureau of Economic Analysis (BEA) through Q2 2026 ([BEA, 2026](https://www.bea.gov/data/gdp/gdp-industry)). To align more closely with the Bureau of Labor Statistics (BLS) headline labor productivity series, we dropped farms and housing.¹ We merged securities and funds because our jobs and hours data does not distinguish these industries.

We measured hours worked by industry and quarter with data from the Current Employment Statistics (CES) and Current Population Survey (CPS) ([Flood et al., 2025](https://doi.org/10.18128/D030.V13.0)). We followed the BLS’s method when possible: we estimated hours paid from the CES, then adjusted with the CPS and auxiliary surveys to measure hours worked.² Employee hours paid equals payroll jobs times average weekly hours paid. We converted employee hours paid to total hours worked with three adjustments: removing paid employee time off, adding unpaid employee overtime, and adding self-employed hours worked.³ These adjustments make little difference to our results: measuring hours with CES hours paid alone as in [Hobijn et al. (2025)](https://doi.org/10.21033/ep-2025-1) produces nearly identical productivity trends by industry.⁴

### A.2 AI exposure effects

To analyze productivity trends by industry AI exposure, we first split industries by above- and below-average AI exposure and calculated productivity growth in these groups. As described below, these group averages are useful because their difference can be interpreted as an event study estimate of AI exposure effects ([Callaway et al., 2026](https://www.aeaweb.org/articles?id=10.1257/aer.20240137&from=f)).

Specifically, we calculated group average log productivity according to:

| y | _e_(xpos)_(ed),_t = ∑ y  · max{exposure  − exposure, 0} · w  _i |  |
| --- | --- | --- |
| i | it | i |
|  | /∑ max{exposure  − exposure, 0} · w_i |  |
| i |  | i |

y = ∑ y · max{exposure − exposure, 0} · w _i

other,t i it i

/∑ max{exposure − exposure, 0} · w_i

i i

Here, exposure is average exposure across industries, weighted by value added. The average y gives more weight to industries that have high value added, w _i, and that have high exposure, max{exposure_i − exposure, 0}, counting only industries with above-average exposure. Similarly, y gives more weight to industries with low exposure. In the main text, Figure 1 plots y and y.

exposed,t other,t

exposed,t other,t

Comparing productivity in AI-exposed industries with its pre-LLM trend may inappropriately attribute the effects of coincident economic forces like interest rate hikes to AI. Differencing productivity between exposed and other industries, G = y _e_(xpos)_(ed),_t − y, removes time effects. The relative productivity series G_t, plotted in the bottom panel of Figure 1, quantifies the relationship between AI exposure and productivity over time; it can be interpreted as a rescaled slope coefficient from regressing log productivity on industry exposure in each period.⁵

t other,t

When AI effects arrive at a single treatment date, like the release of ChatGPT in Q4 2022 or AI agents in 2025, many panel data estimators of AI exposure effects can be implemented by measuring growth of G_t relative to a pre- treatment trend. We used this framework to analyze three panel data estimators.⁶ We used Q1 2025 as the treatment date and modeled an AI effect on the productivity growth rate. All estimates were weighted by industry value added.⁷

- Difference-in-differences (DID) for productivity growth:

Δy = β · exposure · 1[t ≥ Q1 2025] + α + λ + ε

it i i t it

This estimator extrapolates a counterfactual no-AI trend for G_t using a line through the first period and the last pre-treatment period, Q4 2024. The coefficient β measures average additional productivity growth per unit exposure, equal to the difference between G_t and trend in the final period divided by the number of periods elapsed since treatment.⁸

- Imputation estimator along the lines of [Borusyak et al. (2024)](https://doi.org/10.1093/restud/rdae007), which imputes a counterfactual for each industry using a line fit to pre-treatment log productivity:

1

2

y = ∑⁶ τ · exposure · 1[t = Q4 2024 + h] + α + α t + λ + ε

it h=1 h i i i t it

Equivalently, this estimator extrapolates a counterfactual trend for G_t using a line fit before treatment. The coefficient τ₆ measures the cumulative AI productivity effect per unit exposure, equal to the difference between G_t and trend by Q2 2026. Divided by six periods since treatment, τ ₆/6 is the average growth effect per unit exposure.⁹

- Lagged dependent variable (LDV) estimator for productivity growth, here regressing quarterly growth since 2025 on exposure and quarterly growth in two periods, 2012–2019 and 2020–2024:

Δy

i,Q4 2024–Q2 2026

/6 = α + β · exposure + ρ Δy

/19 + ρ Δy

/31 + ε_i

i

1 i,Q1 2020–Q4 2024

2 i,Q1 2012–Q4 2019

The implied trend is a line starting from the last pre-treatment period with slope ρ ΔG

/19 + ρ ΔG

/31. As in the DID, β is additional

1

Q1 2020–Q4 2024

2

Q1 2012–Q4 2019

growth per unit exposure, equal to the gap between the actual and counterfactual values of G_t as of Q2 2026 divided by the number of periods since treatment.

These three approaches seem like reasonable ways to measure AI effects. But depending on the estimator and pre-period specification, they show AI productivity speedups that range from statistically insignificant to large and precisely estimated. Appendix Figure 1 plots each estimator’s implied counterfactual for relative productivity since 2020. The dark gray line reproduces the DID trend from Figure 1, which shows an 8.4 percentage point total speedup in AI-exposed industries compared with others since 2025.

Appendix Figure 1: Approaches to measuring productivity by AI exposure

Relative productivity by AI exposure is the cross-industry slope coefficient of log productivity on industry AI exposure. This figure extrapolates four trends in relative productivity using data from before 2025 and reports the gap between actual and trend values as of Q2 2026. The DID trends continue the growth seen from Q1 2020 to Q3 2022 or from Q1 2020 to Q4 2024. The linear imputation trend fits a line to Q1 2020–Q4 2024 data. The LDV trend averages growth rates for Q1 2012–Q4 2019 and Q1 2020–Q4 2024 with weights from a cross-industry regression of growth since 2025 on exposure and growth in these two previous periods.

With the same pre-period, Q1 2020–Q4 2024, linear imputation gives a smaller and marginally significant productivity estimate. Most of this difference comes from overestimating productivity before treatment: in Q4 2024, the imputation trend is 2.1 percentage points above the actual value. Although trends for these two approaches have similar slopes, the LDV trend (in yellow) implies much slower counterfactual growth and larger AI effects. This trend seems unreasonably slow. Noise in lagged growth could attenuate this trend’s slope, but slow growth also suggests that a fixed effects model is more appropriate. Of these approaches, DID seems to offer the most transparent and sensible counterfactual.¹¹

10

That said, DID estimates depend on the choice of pre-period. When treatment begins in Q4 2022 with the release of ChatGPT, AI productivity effects are mostly negative through 2025 and become positive (though quite imprecise) only during 2026. This pattern resembles the “J-curve” dynamics observed for the internet and electricity, where productivity stagnates as firms invest in reorganizing workflows around a new technology, then accelerates afterward.¹²

Specifying a more recent treatment date increases precision and better matches when reasoning models and coding agents became available, but doing so also raises multiple-testing concerns. Early LLM chatbots might not have generated much economic uplift. In [corporate earnings calls](https://www.stlouisfed.org/on-the-economy/2026/jul/ai-productivity-what-firms-say-earnings-calls), discussions about AI and productivity surged in 2025 after stagnating the year before, as did mentions of using AI tools. On the other hand, firm and worker surveys show rapid AI adoption but no clear inflection in 2025. Adjusted for multiple testing over possible start dates since Q4 2022, the 2025 DID estimate remains highly significant. Nonetheless, it’s difficult to say when AI productivity effects should materialize, and focusing on growth since 2025 is admittedly somewhat data-driven.

13

14

Differences in estimates across reasonable specifications make AI productivity effects less certain. We detail more reasons for skepticism, including worker surveys, in the main text. The evidence for AI effects will strengthen if productivity trends continue: in that case, relative productivity would soon rise more clearly above even the most conservative counterfactual in Appendix Figure 1.

### A.3 Aggregate AI productivity effects

If we take seriously the DID estimate of relative productivity speedups, what does that imply about AI’s contribution to total labor productivity growth? In Figure 2, we plot each industry’s productivity growth above trend against AI exposure. The regression slope in this scatterplot equals the continuous DID estimate of excess productivity growth on observed exposure. For total productivity gains, we multiplied the slope by average industry AI exposure and weighted by value added. This calculation implies that AI has raised labor productivity growth by an implausibly large 4.4 percentage points per year since 2025. Actual productivity growth was 1.9% per year in our data, so this estimate means productivity would have decreased without AI.

15

Since this calculation infers aggregate gains from relative growth across industries, one explanation for outsized AI effects is a [missing intercept problem](https://voxdev.org/topic/methods-measurement/missing-intercept-problem-going-micro-macro). But that would mean that AI significantly decreased productivity growth economy-wide, with relative gains in exposed industries. That also seems unlikely.

Appendix Table 1: AI productivity effect robustness

Difference-in-differences estimates of AI exposure effects on labor productivity since 2025. The sample consists of quarterly data for 63 BEA industries from Q1 2020 to Q2 2026. Labor productivity was calculated as real value added from the BEA divided by hours worked, which we measured using the CES and CPS. Industry AI exposure is continuous in the top panel, calculated by averaging observed exposure across occupations in the 2021–2022 OEWS weighted by wagebill, with coefficients per 10 percentage points of exposure. In the bottom panel, it is an indicator for the top quarter of exposure, weighted by value added. Column 1 reports DID estimates, and estimates in columns 2–8 include industry characteristics interacted with quarter fixed effects. See the text for a description of the control variables. Regressions were weighted by industry value added in Q3 2021–Q3 2022. Total productivity uplift equals the regression coefficient times mean exposure weighted by value added. Industry-clustered standard errors appear in parentheses.

Instead, confounding factors other than AI may have contributed to excess productivity growth. For example, software firms are often thought to be especially sensitive to interest rates, so hikes in 2022 and reductions in 2024 may appear as AI effects starting in 2025.

Appendix Table 1 reports adjusted DID estimates of AI productivity effects after controlling for industry characteristics interacted with quarter fixed effects. In light of the high-growth, high-exposure industry group in Figure 2, we show effects for both a continuous exposure measure (top panel) and an indicator of top-quarter exposure (bottom panel). Column 1 of the top panel reproduces the estimates from Figure 2, and columns 2–8 report estimates with additional controls. We describe the controls below.¹⁶

- Interest rate sensitivity: indicators for two groups of industries thought to be sensitive to interest rates. One group of 12 industries includes construction and durable goods ([Willis and Cao, 2015](https://www.kansascityfed.org/documents/604/2015-Has%20the%20U.S.%20Economy%20Become%20Less%20Interest%20Rate%20Sensitive%3F.pdf)). A second group of three technology industries includes publishing (including software), data processing and internet, and computer systems design.
- Import share of inputs: value of imported intermediate goods divided by value of all intermediate inputs, calculated from 2021–2022 [BEA import matrices and use tables](https://www.bea.gov/data/industries/input-output-accounts-data). This measure captures exposure to trade shocks.
- Offshorability: average offshorability of jobs in an industry using occupation scores from [Autor and Dorn (2013)](https://doi.org/10.1257/aer.103.5.1553). Jobs susceptible to offshoring, like customer support, may also be susceptible to AI.
- Teleworkability: average teleworkability of jobs in an industry using occupation scores from [Dingel and Neiman (2020)](https://doi.org/10.1016/j.jpubeco.2020.104235).
- Work-from-home share: share of private and self-employed workers in each industry who report that they usually work from home, according to the 2021–2022 American Community Survey (ACS).
- College share: share of private and self-employed workers in each industry with a bachelor’s degree or higher in the 2021–2022 ACS.

Columns 2–4 show that AI productivity effects are mostly unchanged by controls for industry sensitivity to interest rates, sensitivity to trade, and the offshorability of industry jobs. Productivity effects in the top panel become statistically insignificant with controls for remote work trends in columns 5 and 6. Adjusting for productivity trends by the college share of jobs in an industry has a similar effect (column 7). AI-exposed workers are also more likely to work from home and hold college degrees, which makes it difficult to distinguish these factors in aggregate productivity data. With all controls included, the continuous exposure effect in column 8 is insignificant, though of similar size to the uncontrolled effect.

These results cannot rule out that remote work drives recent productivity gains. On the other hand, studies of firms and workers do not clearly show productivity gains from remote work, and work-from-home rates have been flat or slowly declining since 2021. Microeconomic analyses of AI generally find positive effects. It’s possible that the pandemic and the increase in remote work kicked off long-running productivity gains that are driving growth now. But the microeconomic evidence points more to AI than to remote work.

17

18

Though adjusting for these potential confounders makes the estimated relationship between AI exposure and productivity imprecise when looking across all industries, large speedups persist among the most exposed quarter of industries. In the bottom panel, column 1 shows that excess productivity growth was 6.3 percentage points per year higher among the most exposed quarter of industries than among others. Controls in columns 2–8 have little effect on the size of this estimate, which remains statistically significant.

Counting AI exposure only for this top quarter of industries produces a total productivity uplift of around 1.5 percentage points per year. We think of this as an upper bound for AI effects so far: only the top-quarter measure is robust to controlling for remote work rates, and this estimate lines up more closely with worker surveys and other productivity studies. Since productivity growth in much of the economy has slowed down recently, an even more conservative estimate counts only growth in the top quarter of industries above their own trend. Since 2025, productivity in these industries has grown 4.1 percentage points per year faster than in 2020–2024. They make up a quarter of business output, implying an additional 1 percentage point per year in US labor productivity growth due to AI.

For reference, [our previous work](../../../research/2025/estimating-productivity-gains.md) estimates labor productivity gains of around 1.8 percentage points per year if AI is fully adopted in job tasks over a decade. Based on current adoption rates and experimental evidence on AI productivity gains, a [recent OECD report](https://www.oecd.org/en/publications/oecd-economic-outlook-volume-2026-issue-2_7d1b78b8-en/full-report/adopting-artificial-intelligence-from-technological-promise-to-economic-gains_0eaa0e7c.html) calculates that AI could have added 0.2–0.6 percentage points per year to multifactor productivity growth in OECD countries. With fixed capital, labor productivity rises by the same amount, though US gains may be higher in light of strong recent capital deepening

(Appendix A.4).

We also considered productivity trends in other countries to triangulate AI productivity effects. Labor productivity has [grown much faster](https://doi.org/10.1787/734a5e68-en) in the US than in most OECD countries. If AI has spurred rapid productivity growth in the US, it should also do so in countries with similar AI use. In fact, data from the [Anthropic Economic Index](https://www.anthropic.com/economic-index) shows that per capita Claude usage on personal plans is higher in many OECD countries than in the US. On the other hand, the US seems to use AI more at work, which may be more relevant for productivity. US workers surveyed in early 2026 reported using AI for around twice as many working hours as those in Europe, and said that AI saved them more time at work. [Recent](https://www.nber.org/papers/w34995) [analyses](https://www.dallasfed.org/research/economics/2026/0707) suggest a link between AI adoption and productivity growth in both the US and Europe. But on the whole, international comparisons make it more likely that some productivity growth in AI-exposed US industries was driven by other factors.

19

Given the substantial uncertainty about the right way to measure AI effects, productivity gains on the order of 0.3–1 percentage points per year since 2025 seem plausible but far from certain. Worker surveys (0.4 percentage points) and the OECD’s low estimate (0.2 percentage points) inform the bottom of this range. For the upper end, we used our most conservative estimate of total uplift from growth above the pre-2025 trend in AI-exposed industries (1 percentage point).

### A.4 Decomposing labor productivity

It’s also useful to decompose the sources of recent labor productivity growth, since AI seems more likely to increase labor productivity through some channels than through others. Labor productivity splits into three components: capital per unit of labor (capital deepening), labor quality composition, and total factor productivity (TFP). AI productivity gains should show up in TFP, which is often used to track technological progress but is difficult to measure. Output per worker also changes with workforce composition, so forces like immigration policy or a slowdown in junior hiring might explain recent productivity growth. AI could also raise productivity if it spurs capital deepening, such as in computing.

20

Appendix Figure 2 plots sources of labor productivity growth by year from

21

2012 to Q3 2026 using data from [Fernald (2014)](https://doi.org/10.24148/wp2012-19). TFP growth averaged around 0.6% per year from 2012 to 2019. After large swings in the pandemic and the two years after, TFP grew 2.8% in 2023. Growth has since slowed to about 1.2% per year, which remains above pre-pandemic rates but around a percentage point below rates during the IT boom in the late 1990s. Overall, signs of AI productivity effects are more muted in TFP data than in labor productivity.

22

Appendix Figure 2: Sources of labor productivity growth

Components of labor productivity growth use data from [Fernald (2014)](https://doi.org/10.24148/wp2012-19). Labor productivity is decomposed into total factor productivity (TFP), capital per labor input (capital deepening), and labor quality (composition). Composition was calculated from relative hours growth by worker wage. Growth in 2026 was annualized from Q1–Q3 data.

Capital deepening has added around 1 percentage point per year to recent productivity growth. That is similar to its contribution to growth in the late 1990s, and more than twice as large as in 2012–2019. Labor composition effects have fluctuated between positive and negative since 2023, but overall their share of productivity growth remains similar to or smaller than it was before the pandemic. These decompositions alone don’t clearly establish an AI productivity effect, but they do weigh against some alternative explanations for recent labor productivity gains: capital deepening contributed similarly during the IT boom, so its role today doesn’t rule out an AI effect, and labor composition effects are minor.

Recent productivity trends should be interpreted with some caution given the challenges of measuring productivity. Quarterly data is noisy, though [analyses](https://www.bls.gov/opub/mlr/2022/article/revisions-to-bls-quarterly-labor-productivity-estimates-how-large-are-they.htm) of [revisions](https://www.clevelandfed.org/publications/economic-commentary/2026/ec-202606-reconciling-recent-strong-output-growth-with-rising-unemployment) to labor productivity data suggest that recent growth is unlikely to be a mirage. Productivity measures also rely on hard-to-measure labor and capital input data. [Observers have noted](https://cepr.org/voxeu/columns/higher-utilisation-explains-recent-surge-productivity-growth) that recent TFP growth may in fact be caused by higher utilization—unmeasured increases in how hard employees work or how intensively machines, computers, and other capital are used— rather than technological progress.

Utilization is not observed, so we followed [Fernald (2014)](https://doi.org/10.24148/wp2012-19) and inferred it from growth in hours per worker in each industry: firms that lengthen the workweek are also likely using workers and equipment more intensively. The left panel of Appendix Figure 3 compares growth of labor productivity, TFP, and utilization-adjusted TFP since Q3 2022, just before the release of ChatGPT.

23

Appendix Figure 3: Labor productivity, TFP, and utilization-adjusted TFP

The left panel shows growth in labor productivity, TFP, and utilization-adjusted TFP. We used data from [Fernald (2014)](https://doi.org/10.24148/wp2012-19) and calculated industry utilization following the methods described there and in [Basu et al. (2013)](https://www.frbsf.org/wp-content/uploads/bffk-sector-specific.pdf). Utilization-adjusted TFP removes the effect of how intensively firms use labor and capital, such as by running machines longer. Utilization changes were estimated using changes in hours per worker. Adjusted TFP grew 1.1 percentage points less than TFP from Q3 2022 to Q3 2026; this gap is utilization. The right panel breaks down this utilization gap by industry AI exposure tercile. For example, utilization contributes 1.0 percentage point in the least exposed tercile of industries; if utilization had not changed in these industries, TFP growth would have been 1.0 percentage point lower since Q3 2022.

Labor productivity and TFP have grown steadily over this period, but utilization-adjusted TFP has grown little since late 2023. As of Q3 2026, utilization accounts for a 1.1 percentage point gap between TFP growth and its utilization-adjusted counterpart. Sluggish adjusted TFP growth seems to weigh against AI productivity gains.

We broke down this utilization gap across industries and added up each industry’s contribution to utilization by tercile of AI exposure. This decomposition, shown in the right panel of Appendix Figure 3, reveals that the one-third of industries least exposed to AI make up most of the utilization gap over the past four years. Much of this gap comes from motor vehicles (0.52 percentage points, or pp), construction (0.32pp), and food manufacturing (0.16pp).

24

By comparison, utilization adjustments are small in the top and middle exposure terciles. Evidently, utilization does not explain fast productivity growth in AI-exposed industries. That said, AI-driven demand for data centers may add to high utilization in durable manufacturing. Overall, utilization data shows weak adjusted TFP growth but doesn’t clearly undermine the evidence for productivity gains in AI-exposed industries.

## APPENDIX B: Labor demand impacts

In Figure 6 of the main text, we focus on AI’s potential impact on unemployment rates. Unemployment is a key indicator of labor market disruption, but it may not capture AI effects if workers are switching jobs because of fewer opportunities in exposed industries. In Appendix Figure 4, we plot employment growth since 2012 by industry AI exposure using data from the CES employer payroll survey. AI-exposed and less exposed industry groups were calculated as in Figure 1.²⁵

AI-exposed industries have shed jobs since around 2023, as shown in the top panel. This decline follows a spurt of rapid job growth in digital-intensive industries like technology that began during the pandemic. Employment declines in AI-exposed industries contrast with steady increases in less exposed industries.

Though the recent divergence in payrolls seems consistent with an AI employment impact, relative employment was declining in AI-exposed industries long before the pandemic. Between 2012 and 2019, employment in AI-exposed industries grew about half a percentage point slower per year than in less exposed industries (bottom panel). Post-pandemic declines look steeper, though the difference from the 2012–2019 trend (dark gray line) is not statistically significant. Neither the release of ChatGPT nor the productivity speedup in 2025 seems to have hastened the relative fall underway since 2021.

Appendix Figure 4: Employment growth by industry

Quarterly payroll employment by industry was calculated through Q3 2026 using data from the CES. An industry’s AI exposure is the average observed exposure of its workers, weighted by employment from the 2021–2022 OEWS. The top panel shows employment growth for industries with above- and below-average exposure. Employment growth is the difference in log payroll jobs since Q1 2012. Group averages give more weight to industries with more jobs and more AI exposure, for the exposed group, or less AI exposure, for the other group. The bottom panel plots the difference between these series along with the 2012–2019 trend, extrapolated from Q3 2022. The shaded band shows the 95% confidence interval relative to trend; standard errors were clustered by industry.

26

Both employment and pay (Figure 7 in the main text) point to flat labor demand, while labor productivity seems to be increasing. This combination of factors goes hand in hand with a declining labor share of income. To dig into recent declines in the labor share, we calculated an industry-by-quarter measure of the labor share that extends from Q1 2005 through Q2 2026. The BEA publishes annual data on worker compensation as a share of each industry’s value added through 2025; we used quarterly data on value added (from the BEA) and wages (from the Quarterly Census of Employment and Wages, or QCEW) to interpolate quarterly changes and extend this series into

27

2026\. Appendix Figure 5 plots the labor share for AI-exposed industries and others.

Appendix Figure 5: Labor share by industry

The labor share is employee compensation divided by nominal value added by industry. We calculated quarterly labor shares for 63 industries from Q1 2005 to Q2 2026 using annual industry totals from the BEA, wage data from the Quarterly Census of Employment and Wages, and quarterly sector totals from the BEA. Industries were split by above- and below-average AI exposure, as in Figure 1. Group averages give more weight to industries with higher value added and more AI exposure, for the exposed group, or less AI exposure, for the other group. We weighted by current-quarter value added. The 2008 spike reflects a sharp drop in value added in the securities industry.

Since around 2022, the labor share has declined sharply in AI-exposed industries, while it has remained steady in others. This slide appears to have begun in the quarters before the release of ChatGPT and has continued since, apart from a pause in 2024. The most AI-exposed quarter of industries, where productivity gains are particularly pronounced, accounts for around 90% of the decline in the labor share since the beginning of 2022. Evidently, workers do not seem to be fully capturing recent gains in labor productivity, though it’s important to qualify that measuring the labor share is difficult (for example, recording entrepreneurial income). Even if AI has indeed raised labor productivity, it is not necessarily the reason why workers have lost ground in relative terms. But the concentration of labor share declines in AI-exposed industries is striking.

28

## APPENDIX C: Economic Index Survey

Sample. Each month since April 2026, we have invited a new random sample of Claude users on personal plans (Free, Pro, or Max). In October, we also re- interviewed about one-fifth of April respondents. The interviews were conducted with Anthropic Interviewer, which combines multiple-choice and open-ended questions. We kept complete interviews and dropped those that a classifier rated as likely to be in bad faith, which removed about 2–3% of completed interviews. Altogether, our analysis sample for April–October 2026 consists of about 34,000 people.

Occupation and exposure. Claude classified each person’s description of their job into a detailed occupation (SOC code), which we matched to [observed exposure](../../../research/2026/labor-market-impacts.md), updated to count Claude use on tasks that O\*NET reworded between versions. For analyses that compare more versus less exposed workers, we split people at the average exposure across US workers, weighted by employment in the 2023 OEWS. Within each group, we weighted people by how far their occupation’s exposure was from that average.

Link to usage data. We linked respondents to their conversations from October 7 to November 13, 2026. For each respondent, we used all their Claude chat and Cowork conversations as well as interactive Claude Code sessions in this period, as long as they were on a personal plan. Conversations that had been deleted or accounts that had been banned at the time of analysis were not included. For the analysis in Figure 4 of the main text, we restricted the sample to conversations classified as work, and we kept only users with at least five work conversations matched to a task. We calculated shares for each person and then averaged across people, so each person counts equally regardless of how much they use Claude. Respondents who were re-interviewed were grouped by the occupation in their latest interview. Because the usage data comes from October–November regardless of when a respondent was interviewed, coverage is highest for those interviewed in October.

Global versus US. Our survey is global. US respondents make up the largest share of our sample, at 16%, followed by India (11%), Brazil (6%), Japan (5%), Germany (4%), and South Korea (4%). The rest—just over half of respondents—live in more than 100 other countries. Country comes from account data, not from a survey question. Respondents are not representative of workers in any of these countries, and we did not weight by country.

Because the rest of the report uses US data, we checked whether our main findings hold for the approximately 4,200 employed US respondents. The main cross-sectional findings are broadly similar. People in more exposed jobs report larger productivity gains and slower hiring, and the self-employed and business owners are more optimistic about their pay than employees. Levels differ somewhat: US respondents report that AI could do fewer of their work tasks (32% compared with 38% overall) and are less optimistic about pay (50% compared with 56%). Two findings are less clear in the US. The difference in job loss expectations by exposure (10% versus 7%) is only barely statistically significant when we cluster standard errors by occupation. And the share expecting to lose their job, which stayed around 10% overall, varies more from month to month in the US, starting at 8% in April, peaking at 12% in August, and dropping back to 9% in October. The re-interviewed US sample is too small to split by exposure.

### Notes

1 [BLS (2026c)](https://www.bls.gov/news.release/archives/prod2_12082026.htm) reports nonfarm business labor productivity and includes the rental component of housing.

2 Hours worked by industry and quarter cannot be calculated exactly as the BLS calculates them for its headline aggregate labor productivity series.

3 The BLS estimates unpaid overtime and self-employed hours from the CPS, and paid time off from the National Compensation Survey (NCS). See [BLS (2025)](https://www.bls.gov/opub/hom/opt/calculation.htm). To measure overtime, we estimated the ratio of total hours worked to paid hours worked using the CPS. See [Eldridge et al. (2022)](https://doi.org/10.21916/mlr.2022.27). For full-time salaried workers, paid hours were defined as usual hours up to a cap; this cap was the higher of 40 hours per week and average CES weekly hours in the worker’s industry. Other employees were taken to be paid for all hours worked. We imputed missing salaried status from demographics and labor market variables. Ratios were calculated by industry and quarter and seasonally adjusted. We estimated self-employed hours as seasonally adjusted CPS hours for unincorporated self-employed and unpaid family workers, including

second jobs. We followed the BLS’s smoothing methods ([Cunningham et al., 2023](https://doi.org/10.21916/mlr.2023.26)). We scaled quarterly industry hours so that they matched the BLS national totals. The BLS does not publish NCS ratios, so we inferred these by matching our hours data to BLS totals. Specifically, we estimated quarter-by-industry ratios to match the BLS annual industry hours using the proportional [Denton (1971)](https://doi.org/10.1080/01621459.1971.10482227) method. We used the Q4 2025 value in 2026.

4 Regressing our main log labor productivity measure on industry fixed effects and an alternative productivity measure that substitutes CES hours paid for hours worked produces a slope coefficient of 1.02 and a within R-squared of 0.98.

5 The relative productivity series equals the period-by-period slope coefficient from regressing log productivity on exposure across industries with fixed weights, up to a scaling factor. We rescaled industry exposure so that no scaling factor is needed. A one-unit increase in this scaled industry exposure measure represents the difference in average exposure between the above- and below-average exposure groups. When exposure is measured as an indicator variable, this scaling factor equals 1.

6 We calculated industry-clustered standard errors using the quarter-by-industry panel. A wild cluster bootstrap ([Cameron et al., 2008](https://doi.org/10.1162/rest.90.3.414)) produces similar results.

7 We weighted by value added in Q3 2021–Q3 2022, so AI exposure estimates are “pure productivity effects” ([Nordhaus, 2002](https://www.brookings.edu/wp-content/uploads/2002/06/2002b_bpea_nordhaus.pdf)). The other first-order term in labor productivity changes is hours reallocation; we find small effects here.

8 Period-by-period differences are event study coefficients once compared with a pre-treatment period.

9 The counterfactual trend may not match the final pre-period data. A pre-period level difference is attributed to AI. Subtracting this gap from AI effects amounts to adding a jump in the counterfactual to match the final pre-period.

10 [Angrist and Pischke (2009)](https://press.princeton.edu/books/paperback/9780691120355/mostly-harmless-econometrics). For one lag, constraining its coefficient to 1 is equivalent to difference-in- differences; constraining the 2012–2019 and 2020–2024 coefficients to sum to 1 produces a trend similar to difference-in-differences.

11 Comparing actual values with the trend for a given pre-period in Figure 1 gives the DID placebo test of starting treatment at that period. In 2023, actual values exceed the trend, and a few of these tests reject the null; since relative growth stagnated, these placebo tests imply negative effects in 2023. As with an event study plot, the joint test of pre-trends cannot be read from this plot. The joint test for DID with a 2020–2024 pre-period rejects the null with quarterly leads, though not with annual leads.

12 See [David (1990)](https://www.jstor.org/stable/2006600) and [Bresnahan et al. (2002)](https://doi.org/10.1162/003355302753399526).

13 [Crane et al. (2025)](https://doi.org/10.17016/2380-7172.3724) and [Allen (2026)](https://doi.org/10.17016/2380-7172.4032) review AI adoption surveys of workers and firms.

14 The critical value for this test was calculated using the largest t-statistic from a wild cluster bootstrap distribution that imposes the null of no AI exposure effect.

15 The slope coefficient in this figure matches the gap from trend in Appendix Figure 1 up to a scaling factor.

16 Constructing these controls required crosswalking different industry and occupation codes. For industries, we merged 2017 North American Industry Classification System (NAICS) codes to BEA codes using the BEA correspondence table, and Census codes to NAICS using the Census Bureau’s industry code lists. We split codes that cover multiple BEA industries using employment data from the Quarterly Census of Employment and Wages. We converted 2022 NAICS to 2017 NAICS using the BLS employment crosswalk tables from March 2022. For occupations, we merged Census codes to Standard Occupational

Classification (SOC) codes using the Census Bureau’s 2010 occupation code list, and 2010 SOC codes to 2018 SOC codes using the BLS crosswalk. When merging, we weighted by May 2016 OEWS employment. We averaged SOC codes to NAICS industries using wagebill weights from the May 2021–2022 OEWS.

17 For randomized trials, see, for example, [Bloom et al. (2015)](https://doi.org/10.1093/qje/qju032), [Bloom et al. (2024)](https://doi.org/10.1038/s41586-024-07500-2), and [Atkin et al. (2023)](https://doi.org/10.3386/w31515). For firm case studies, see [Gibbs et al. (2023)](https://doi.org/10.1086/721803), [Emanuel and Harrington (2024)](https://doi.org/10.1257/app.20230376), and [Emanuel et al. (2026)](https://doi.org/10.1093/qje/qjag027). For industry-level analyses, see [Fernald et al. (2024)](https://www.frbsf.org/research-and-insights/publications/economic-letter/2024/01/does-working-from-home-boost-productivity-growth/) and [Pabilonia and Redmond (2024)](https://www.bls.gov/opub/btn/volume-13/remote-work-productivity.htm). For survey evidence and a review, see [Barrero et al. (2023)](https://doi.org/10.1257/jep.37.4.23). For work-from-home trends, see [Barrero et al. (2021)](https://doi.org/10.3386/w28731) and [Buckman et al. (2025)](https://doi.org/10.3386/w33508).

18 For randomized trials, see, for example, [Noy and Zhang (2023)](https://doi.org/10.1126/science.adh2586), [Cui et al. (2026)](https://doi.org/10.1287/mnsc.2025.00535), and [Dell’Acqua et al.](https://doi.org/10.1287/orsc.2025.21838)

[(2026)](https://doi.org/10.1287/orsc.2025.21838). For a firm case study, see [Brynjolfsson et al. (2025)](https://doi.org/10.1093/qje/qjae044). For evidence on how task-level gains translate to final output, see [Demirer et al. (2026)](https://doi.org/10.3386/w35275). For a review, see [Imas (2026)](https://aleximas.substack.com/p/what-is-the-impact-of-ai-on-productivity).

19 See [Bick et al. (2026b)](https://www.nber.org/papers/w34995). In contrast, a survey in the [OECD (2026b)](https://doi.org/10.1787/7d1b78b8-en) report referenced above ranked the US 20th out of 36 OECD countries on AI use at work.

20 It’s possible that AI indirectly raised labor productivity by reducing junior hiring, but we focus on AI’s direct effects on TFP or capital investment.

21 Our quarter-by-industry labor productivity data differs slightly from the productivity measures from [Fernald (2014)](https://doi.org/10.24148/wp2012-19). Notably, we excluded farms, rental housing, and government enterprises, but included nonprofits. We also measured output as real value added, whereas [Fernald (2014)](https://doi.org/10.24148/wp2012-19) averages income and expenditure output measures. From Q3 2022 to Q2 2026, the Fernald measure grew 2.6% per year, whereas ours grew 2.7% (see footnote 4 in the main text); from Q4 2024 to Q2 2026, it grew 2.5%, whereas ours grew 1.9%.

22 Labor productivity grew around 3.4% per year from 1996 to 1999. TFP made up 2.1 percentage points of that growth, capital deepening about 1.0 percentage point, and labor composition the rest. [Oliner and Sichel (2000)](https://pubs.aeaweb.org/doi/pdfplus/10.1257/jep.14.4.3) analyze contributions to productivity growth in the 1990s.

23 Productivity already counts working hours. This approach assumes that changes in hours per worker are proportional to unobserved utilization changes, so it subtracts an additional multiple of hours per worker from output.

24 Labor productivity and TFP come directly from [Fernald (2014)](https://doi.org/10.24148/wp2012-19). We estimated utilization for 59 BEA industries following the methods described in [Fernald (2014)](https://doi.org/10.24148/wp2012-19) and [Basu et al. (2013)](https://www.frbsf.org/wp-content/uploads/bffk-sector-specific.pdf). Compared with our labor productivity sample of 63 industries, we omitted forestry and three mining industries. Hours per worker come from the CES and were seasonally adjusted and detrended. When aggregating industries, we weighted by 2005 gross output ([BEA, 2026](https://www.bea.gov/data/gdp/gdp-industry)). Details like the use of 2005 output, sector weights, smoothing of construction hours, and hours-to-utilization conversion were chosen to match published utilization data (we used industry output weights from [Jorgenson (2008)](https://doi.org/10.7910/DVN/7XQ3EM) for this purpose, as in [Basu et al. (2013)](https://www.frbsf.org/wp-content/uploads/bffk-sector-specific.pdf)). Our industry-level utilization estimates closely match the [Fernald (2014)](https://doi.org/10.24148/wp2012-19) data, which is reported in total and for two sectors: investment and consumption. We regressed the published quarterly utilization changes for each sector on sector aggregates constructed from our industry estimates for 2012–2026. This produces slope coefficients of 0.8 and 1.0 and R-squared values of 0.93 and over 0.99 for consumption and investment, respectively. From Q3 2022 to Q3 2026, the utilization gap is 1.14pp in our data (−0.04pp consumption, 1.19pp investment; these do not sum due to rounding) and 1.15pp in the Fernald data

(0.00pp consumption, 1.15pp investment).

25 We used employment rather than wagebill weights here.

26 To test trend equality, we regressed the quarterly change in log employment on exposure in a difference- in-differences framework, comparing Q4 2022–Q3 2026 with 2012–2019 and omitting changes from 2020 through Q3 2022.

27 We first constructed quarterly versions of annual BEA worker compensation data by industry for 2005–2025. From 2014 onward, we used seasonally adjusted QCEW wages and scaled these to match BEA industry and sector totals. Then, we used the proportional Denton (1971) method to construct a smooth quarterly series that interpolates the annual data; this assumes that non-wage pay, like benefits, moves in proportion to wages. We used the fitted QCEW conversion factors from Q4 2025 for 2026. For 2005–2013, we used data from the BEA on quarterly compensation by sector in place of QCEW data.

28 We decomposed the change in the overall labor share between Q1 2022 and Q2 2026 into within- and across-industry components, following [Elsby et al. (2013)](https://www.brookings.edu/articles/the-decline-of-the-u-s-labor-share/). The within-industry component for the most exposed quarter of industries accounts for about a 2.2 percentage point decline; overall, our data shows a 2.5 percentage point decline in the labor share over this period.
