---
title: "Anthropic Economic Index report: Undercurrents"
source_url: https://www.anthropic.com/research/economic-index-december-2026-report
description: "Labor productivity is growing faster in US industries that are more exposed to AI, although AI is likely not the only cause. So far, AI hasn’t visibly affected unemployment or wages, but career plans and job tasks are changing."
published: 2026-12-15
updated: 2026-12-16
---

# Anthropic Economic Index report: Undercurrents

[Read the PDF](../../papers/research/economics/economic-index-2026-12.md)

*Russell Legate-Yang, Eva Lyubich, Ryan Heller, Maxim Massenkoff, Peter McCrory*

## Key findings

In this report, we take stock of key indicators of the economic impacts of AI. We find the following:

- **Labor productivity is growing faster in AI-exposed industries.** Since 2025, labor productivity growth has increased in US industries like IT and finance, where AI is used for a larger share of work tasks. In the quarter of industries most exposed to AI, annual labor productivity growth has sped up by 6 percentage points more than in other industries, although AI is likely not the only cause.
- **AI has not visibly affected unemployment or wages.** Differences in unemployment and pay between workers in more and less AI-exposed jobs have held steady since the end of the pandemic, despite heightened concern about job loss among workers in surveys.
- **Claude users report that AI is increasingly valuable at work.** Among workers we interviewed in both April and October, the share in more AI-exposed jobs who said that AI raises their productivity “a lot” or “enormously” rose from 73% to 84%. Across all jobs, workers report that AI could do 44% of their work tasks entirely on its own, up from 36% in April.
- **Career plans are changing, and tasks within firms are shifting.** Enrollment in computing majors at four-year US colleges has fallen almost 20% since 2024 after years of growth. On average, majors with more exposure to AI have seen weaker enrollment growth. In [our interviews with customers](working-with-ai.md), firms have described broader roles for workers who adopt AI.

The economic effects of AI are already being felt: people and firms are reporting substantial changes in the nature of work. Yet, for now, these effects remain largely beneath the surface—other than in [investment](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6444363) and, likely, productivity. With more intelligent models on the horizon and products continuing to evolve rapidly, the coming year will test how far these technology-driven shifts spread through the broader economy.

## Introduction

Ever since large language models first captured public attention four years ago, observers have been closely watching how AI might be affecting jobs and the economy. Although model capabilities have advanced [faster than many expected](https://forecastingresearch.org/research/ai-progress-accuracy-update), AI’s economic impacts have remained unclear. In this report, we draw on public sources and our own data and research to assess the impact of AI on the US labor market today.[^1]

We tracked three headline indicators: productivity, unemployment, and earnings. To understand the effect of AI, we grouped occupations and industries according to how much of their work is exposed to AI, then compared trends in these indicators.

We find that unemployment and pay seem to be unaffected by AI exposure so far. Labor productivity has accelerated in AI-exposed industries—up more than 20% since late 2022, compared with 3% in less exposed industries—but, as we explain below, economic forces besides AI may play a role in these trends.

Although the headline indicators show few signs of AI’s impact beyond a possible increase in productivity, more granular data provides suggestive evidence that AI is changing economic expectations and outcomes. In the US, [junior employment has fallen](https://digitaleconomy.stanford.edu/app/uploads/2026/08/Canaries_August2026.pdf) disproportionately in AI-exposed occupations, job loss concerns are up in national surveys, and college enrollment in computing majors has dropped. Globally, Claude users report large productivity gains from AI and believe it can handle more of their tasks than it could just in April. Moreover, in [interviews with our own customers](working-with-ai.md), we’ve seen evidence of reduced hiring and shifts in the tasks people perform in roles affected by AI.

## Labor productivity

AI has changed the way that many people work, diffusing faster than computers or the internet did.[^2] Computer programmers, [scientists](how-researchers-use-claude.md), and accountants enlist AI for a variety of tasks. Changes in the nature of work are especially [visible at Anthropic](employment-at-anthropic.md). According to [Census estimates](https://www.census.gov/hfp/btos/data_downloads), 25% of firms in the US report using AI for work, up from 17% one year ago. In the information sector, reported adoption is notably higher, at 46%.

Has this made workers more productive? Labor productivity in the US has certainly grown quickly, at [2.8% per year since 2023](https://fred.stlouisfed.org/series/OPHNFB)—more than twice the 1.3% rate recorded between 2012 and 2019.

To gauge whether AI might have accelerated this growth, we compared labor productivity trends across industries with different levels of AI exposure. We measured an industry’s exposure to AI by calculating how often Claude is used for tasks typically performed by workers in that industry. Specifically, we averaged our [*observed exposure*](labor-market-impacts.md) measure across occupations in an industry, weighting occupations by employment and wages in that industry.[^3] Data processing, insurance, and publishing are highly exposed to AI; trucking, movies, and fabricated metals are not. We linked an industry’s AI exposure to quarterly measures of its labor productivity, calculated using a method adapted from [Hobijn et al. (2025)](https://doi.org/10.21033/ep-2025-1).[^4]

Productivity has grown faster in more AI-exposed industries than in others, especially since 2025. The top panel of Figure 1 splits industries by whether they have above- or below-average exposure to AI, and shows a weighted average of productivity growth in each group since 2012.[^5] By this measure, workers in AI-exposed industries produce over 20% more per hour than they did before the release of ChatGPT (in November 2022), compared with just 3% more for those in less exposed industries. However, AI cannot explain all of this divergence: labor productivity in technology and finance, as in other AI-exposed industries, was growing faster than in other parts of the economy long before ChatGPT. The bottom panel of Figure 1 plots the difference in productivity growth between the more and less AI-exposed groups.

Even so, since 2025, productivity in AI-exposed industries has grown faster than it did either from 2020 to 2024 or before the pandemic. The 2020–2024 trend implies that productivity in AI-exposed industries would have grown 5 percentage points more than in other industries since 2025; in fact, it grew 13 points more. The difference in productivity between more and less AI-exposed industries grew almost as much in just the past year and a half as it did from 2012 to 2019.

*[Image: Two line charts from 2012 to 2026. Top: labor productivity growth since 2012 reaches about 51% in AI-exposed industries and about 9% in others. Bottom: the difference between the two groups rises to about 43 percentage points, above its 2012–2019 and 2020–2024 trends since 2025.]*

**Figure 1:** **Labor productivity growth by industry** Quarterly labor productivity was calculated for 63 industries through Q2 2026 using output data from the Bureau of Economic Analysis and data on jobs and hours worked, drawn from the Current Employment Statistics and the Current Population Survey. Labor productivity equals real value added divided by hours worked; we calculated hours worked much as the Bureau of Labor Statistics does. An industry’s AI exposure is the average observed exposure of its workers, weighted by wages and employment from the 2021–2022 Occupational Employment and Wage Statistics. The top panel splits industries by above- and below-average AI exposure and plots the change in log productivity since 2012. Group averages give more weight to industries with higher output and more AI exposure, for the exposed group, or less AI exposure, for the other group. The bottom panel plots the difference between these series along with its 2012–2019 and 2020–2024 trends. The shaded band marks the 95% confidence interval relative to the 2020–2024 trend.

Where has this productivity growth come from? In Figure 2, we subtract each industry’s 2020–2024 productivity growth rate from its rate since 2025 and plot the result against AI exposure. This lets us compare recent productivity speedups between more and less AI-exposed industries using a difference-in-differences framework. One caveat with this analysis is that we chose to focus on growth since 2025 in part by looking at the data; earlier start dates show smaller breaks from trend (Appendix A).

*[Image: Scatter plot of industries’ labor productivity growth relative to trend against observed AI exposure, with an upward-sloping fitted line. Securities, data processing, computer systems, and publishing are highly exposed and above trend; petroleum and trucking are less exposed and far below trend.]*

**Figure 2:** **Productivity relative to trend by industry** Each industry’s labor productivity growth rate above trend, plotted against its AI exposure. Industry growth rate above trend is the growth rate from 2025 through Q2 2026 minus the 2020–2024 growth rate. An industry’s AI exposure is the average observed exposure of its workers, weighted by employment and wages from the 2021–2022 OEWS. For example, data processing is the third most exposed industry. Since 2025, its annual labor productivity growth has been about 7 percentage points higher than in the five years before. Circle sizes are proportional to nominal value added in Q3 2021–Q3 2022. The regression line is shown in black; its slope is reported in the legend. The legend also reports the total productivity uplift since 2025 implied by the regression line, measured in percentage points per year. This equals the slope coefficient times industry exposure, added up with value-added weights.

Productivity has grown especially fast in the most AI-exposed quarter of industries—a group that includes computer systems, data processing, banks, and software (which is counted as part of the publishing industry).[^6] Productivity in less exposed industries, like retail and trucking, has grown more slowly than its past trend, on average. By our measures, an industry is more exposed when its workers use AI more, but that might not capture another kind of AI exposure: demand for computer chips and related physical goods. Figure 2 shows strong productivity growth in electrical equipment, fabricated metals, and computer manufacturing despite modest AI exposure.[^7]

These speedups are large enough to require an explanation, but too large to be driven solely by AI. Across industries, greater AI exposure predicts faster productivity growth: a 10 percentage point increase in observed exposure is associated with an increase in labor productivity growth of 2.4 percentage points per year, with a 95% confidence interval of 1.2–3.5. Extrapolating this relationship between exposure and productivity would mean that since 2025, annual US labor productivity growth has been 4.4 percentage points higher due to AI. This estimate is hard to square with other data points. Workers describe AI time savings that imply a total labor productivity uplift of around 0.4 percentage points per year.[^8] Surveys of firms similarly suggest real but modest productivity gains.[^9]

We might question whether AI is behind *any* of the increase in productivity growth. AI’s rise has overlapped with other changes to the economy—most notably remote work and shocks to interest rates and trade. Work-from-home rates have been flat or slowly declining since 2021, which doesn’t fit the flat-then-fast pattern of relative productivity growth from 2023 to today.[^10] Moreover, studies of remote work don’t consistently show productivity gains for workers and firms, whereas studies of AI do. When we adjusted for exposure to interest rates and trade, the excess labor productivity growth across industries persisted (Appendix A.3). The faster growth in the most exposed quarter of industries held up even after accounting for a bevy of other factors. Since 2025, annual productivity growth has sped up 6 percentage points more in these industries than in others. Counting just this difference implies that AI has added around 1.5 percentage points per year to total productivity growth—somewhere between the extrapolation mentioned above and workers’ and firms’ own estimates.

We still suspect that this overstates the contribution of AI so far. Another key productivity indicator, total factor productivity (TFP), shows elevated but less pronounced growth. TFP, which excludes the contributions of capital and worker skills to labor productivity and is often used to measure technological progress, has grown around twice as quickly since 2024 as before the pandemic. But it has not clearly picked up since 2025. A popular variant known as utilization-adjusted TFP has barely grown in the past two years, though this seems largely due to changes in industries with little relation to AI. Appendix A.4 discusses these indicators in more detail.

Weighing the evidence, we arrive at a cautious estimate of 0.3–1 percentage points per year in additional US labor productivity growth due to AI since 2025 (see Appendix A). This estimate builds in our uncertainty about how best to measure AI’s effect on productivity, given that the various sources of data so far do not all clearly point to a single number. If productivity continues to grow quickly in AI-exposed industries but not in others, we will become more confident that AI is having a sizable effect on productivity.

## Evidence from survey respondents

Each month since April 2026, the [Anthropic Economic Index Survey](economic-index-survey-announcement.md) has invited a new random sample of Claude users on personal subscription plans to answer questions about how AI is affecting their work and what effects they expect it to have in the future (see Appendix C for more details).

Respondents report large perceived gains in productivity. In every month of the survey so far, more than two-thirds of respondents have said that AI raises their productivity at work “a lot” or “enormously.” These gains are larger in more AI-exposed jobs: among people interviewed in both April and October, the share answering “a lot” or “enormously” rose from 73% to 84% for those in more exposed jobs, and from 61% to 67% for those in less exposed jobs (Figure 3). Thus, the increase was about 5 percentage points larger for those in more exposed jobs, though our sample is too small to rule out an equal increase in both groups.[^11]

*[Image: Line chart of the share of people who say AI has raised their productivity a lot or enormously. From April to October 2026 it rises from 73% to 84% in AI-exposed occupations and from 61% to 67% in others.]*

**Figure 3:** **Productivity gains by occupational exposure** Share of respondents who answered “a lot” or “enormously” when asked whether AI had increased their productivity at work. The sample consists of about 650 employed people who answered the Economic Index Survey in both April and October 2026. AI exposure is the observed exposure of the occupation reported in April. We split people into two groups by whether their occupation had above- or below-average exposure, with the average weighted by US employment. Within each group, people were weighted by how far their occupation’s exposure was from that average. Vertical lines show 95% confidence intervals.

To explore where these gains are coming from, we linked respondents to anonymized clusters of their Claude conversations from October and November 2026 (see Appendix C) and studied how their Claude usage varied by self-reported occupation (Figure 4). For people in computing occupations (such as software developers, data scientists, network and system administrators, or information security analysts), 49% of work conversations are about computing. For both legal and education workers, about 30% of work conversations match their occupations. For all other occupation groups, however, workers are more likely to be using Claude for computing-related tasks than for their specific job responsibilities. For example, 34% of sales workers’ work conversations pertain to computing tasks, whereas just 6% involve actual sales tasks. Across occupations, the most common tasks after computing are office and administrative tasks (12% of work conversations on average); arts and media tasks, such as writing and editing (10%); and education tasks (8%). Thus, it appears the productivity gains from Claude don’t come only from speeding up people’s core job tasks. Instead, Claude is often recruited for tasks that can be sped up with software, even when this work is far outside the traditional domain of the occupation.

*[Image: Stacked bar chart of work conversations by occupation, split into own-occupation, computing, and all other tasks. Computing workers have the highest own-occupation share (49%), followed by legal (29%) and education (28%). In most other occupations, computing tasks outnumber own-occupation tasks.]*

**Figure 4:** **Work tasks people bring to Claude, by occupation** Average share of a person’s work conversations with Claude that belong to their own occupation group (orange), computing tasks (blue), or all other tasks (gray). For people in computing occupations, own-occupation and computing tasks are the same. The sample consists of about 17,650 employed Economic Index Survey respondents from April to October 2026, linked to their Claude chat, Cowork, and Claude Code use from October 7 to November 13, 2026. It is limited to people with at least five work conversations.

Two features of our data might be causing the share of occupation-specific tasks to appear lower than it really is. First, it only includes conversations on personal plans (Free, Pro, or Max), not employer-provided accounts. Lawyers, for example, might not be allowed to use a personal account for client work. Second, some of these classifications reflect judgment calls: if a sales representative makes a bot for responding to inbound inquiries, is that a sales or a computing task? Our classifier focuses on the work Claude is doing for the user, not the end goal of the activity, so the bot work would likely be classified as coding. Either way, the workers in sales, food service, and construction who show up in our data are likely at the frontier of AI adoption, [using AI to expand the scope of their roles](81k-economics.md).

Respondents also expect AI to take on more of their work over time. In April, the people we later re-interviewed estimated that AI could do about 36% of their work tasks entirely on its own, and expected that share to grow to 51% in a year. Halfway through that year, they estimated that AI could do about 44% of their work tasks autonomously, in line with the trajectory they originally predicted (Figure 5).

*[Image: Bar chart of the average share of their own work tasks people say AI could do entirely on its own: 36.3% in April 2026, 44.2% in October 2026, and 50.8% predicted for April 2027.]*

**Figure 5:** **Share of work tasks AI could do, reported and anticipated** As in our last [Economic Index report](economic-index-june-2026-report.md), reported exposure is the share of their work tasks that respondents said AI could do entirely on its own, and anticipated exposure is the share they predicted AI could do in 12 months. Both are distinct from the observed exposure measure used elsewhere in this report. Bars show average reported exposure in April and October 2026, and anticipated exposure for April 2027, as predicted in April 2026. The sample consists of about 650 employed people who answered the Economic Index Survey in both April and October, unweighted. Responses were in ranges, and averages used midpoints. Vertical lines show 95% confidence intervals. The dashed line is halfway between April’s reported and anticipated exposure.

## Unemployment and pay

If AI has raised labor productivity, what has happened to labor demand? By historical standards, unemployment is low. Data from the Current Population Survey (CPS) puts the [unemployment rate at 4.0% today](https://www.bls.gov/news.release/archives/empsit_12042026.htm), down slightly since January 2026.

AI does not seem to have increased unemployment for workers in AI-exposed occupations. Since low unemployment overall might mask a tough labor market specifically for AI-exposed workers, we compared unemployment rates for workers in the CPS by the observed exposure of their current or previous occupation (updating our [analysis from March](labor-market-impacts.md)). Figure 6 plots unemployment rates for workers with above- and below-average AI exposure (similar to the industry split in Figure 1). Workers exposed to AI have historically faced lower unemployment rates than others, as shown in the top panel. But the difference in unemployment rates between these groups has remained steady since the end of the pandemic, as shown in the bottom panel.

*[Image: Two line charts from 2012 to 2026. Top: unemployment is consistently lower for AI-exposed workers than for others, with a spike for both groups in 2020. Bottom: the difference between the groups holds steady at about −1 percentage point since 2022.]*

**Figure 6:** **Unemployment by occupation** A worker’s AI exposure is the observed exposure of their current or previous occupation. The top panel shows CPS unemployment rates for workers with above- and below-average exposure. Group averages give more weight to larger occupations and those with more AI exposure, for the exposed group, or less AI exposure, for the other group. The bottom panel plots the difference between the two groups’ unemployment rates. The shaded band shows the 95% confidence interval relative to the average difference from 2012 to 2019, with standard errors clustered by occupation.

Similarly, worker pay seems unaffected by AI so far. Real hourly pay has grown nearly in lockstep for AI-exposed workers and others since 2012 (Figure 7).[^12] Since 2025, pay growth for both groups has stagnated. But neither ChatGPT nor the 2025 productivity speedup in AI-exposed industries shows up in relative pay growth by AI exposure.

*[Image: Line chart of real hourly pay growth since 2012 for AI-exposed workers and others. The two lines rise together to roughly 17–18% by 2026.]*

**Figure 7:** **Real hourly pay growth by occupation** A worker’s AI exposure is the observed exposure of their occupation. Lines plot CPS pay growth for workers with above- and below-average exposure. Pay growth is the difference in log real usual hourly earnings since Q1 2012. Group averages give more weight to larger occupations and those with more AI exposure, for the exposed group, or less AI exposure, for the other group.

Why hasn’t AI affected unemployment or pay amid stark changes in productivity? Human workers still perform many work tasks that AI does not. AI use is highly concentrated in computing tasks, which make up only a modest share of what most workers do (Figure 4). Among firms, 28% reported AI use in the second half of 2025 for any business function, like customer service or business development, but 57% of these adopters used AI in three or fewer functions.[^13] Workers remain essential for the bottleneck tasks that AI does not yet do.

Even as AI automates some tasks and depresses the need for workers, it can also expand labor demand by creating new work. Workers use AI to perform new tasks outside their usual roles. And if AI productivity gains translate to faster or cheaper products, that could create new labor demand. Positive and negative pressures on labor demand may roughly balance even as productivity rises. Meanwhile, headcount in AI-exposed industries has declined since 2023 even as it has grown in other industries, though this slide hasn’t noticeably steepened since 2025 (Appendix B). Despite low unemployment, that could signal that labor demand is shifting away from exposed industries.

That said, fast labor productivity growth without equally fast growth in pay means [workers earn a smaller share of the output](../../company/institute/econ-scenarios.md).[^14] After briefly stabilizing in 2023–2024, the labor share began declining again in 2025.[^15] How this share evolves depends in part on how much workers benefit from productivity gains.[^16] Past evidence suggests that [less than half of the gains](https://www.journals.uchicago.edu/doi/abs/10.1086/694153) in firm productivity are passed on to workers, and that the gains that are passed on go mostly to [higher earners](https://academic.oup.com/qje/article-abstract/134/3/1343/5420483) and [executives](https://doi.org/10.1257/aer.20240404). Expectations about AI are also [less negative](https://cepr.org/publications/dp22250) in places where more households own productive capital. We see a similar divide in our survey: employees report large productivity gains almost as often as those who are self-employed or business owners with employees (70% versus 77% and 78%, respectively), but only 49% of employees expect AI to be good for their pay, compared with 69% of the self-employed and 78% of owners (Figure 8).[^17]

*[Image: Stacked bar chart of people’s expected effect of AI on pay. Positive: 78% of owners with employees, 69% of the self-employed, and 49% of employees. Negative: 9%, 17%, and 23%.]*

**Figure 8:** **Expected effect of AI on pay by employment status** Share of employed respondents who expect AI to have a negative, neutral, or positive effect on their pay and earnings over the next few years. The sample consists of new Economic Index Survey respondents from all seven waves (April to October 2026) who also answered the productivity question, unweighted. The 95% confidence intervals are within about 2 points of each bar.

## What might be ahead for jobs

Aggregate data on employment shows little impact from AI. But the labor market has shown weaknesses in specific areas, like entry-level jobs for college graduates: [recent](https://www2.census.gov/library/working-papers/2026/adrm/ces/CES-WP-26-56.pdf) [research](https://www.dallasfed.org/research/papers/2026/wp2642) suggests that job outcomes have soured for students graduating with highly exposed majors like computer science, statistics, and journalism. Results like these have raised concerns that larger impacts on employment loom.

Our approach can’t measure unemployment impacts on first-time workers. And because college graduates ages 22–24 make up only about 2% of the labor force, even a sharp deterioration in their outcomes would not register in overall unemployment rates. Our null findings for unemployment can coexist with a weakening labor market for young, AI-exposed college graduates, though mixed signals from existing studies make it unclear how much of that weakness can be attributed to AI.[^18]

Workers’ beliefs provide a wisdom-of-crowds assessment of the employment implications of AI. Since 2025, US workers have become more pessimistic about the labor market. Figure 9 charts responses from the [Survey of Consumer Expectations](https://www.newyorkfed.org/microeconomics/sce).[^19] Unemployment expectations have climbed since 2025 (yellow line); in November, respondents put the chance that unemployment will be higher in 12 months at 42%.

Workers seem more confident in their own job security: on average, they report a 15% chance of losing their job in the next 12 months (blue line). The reported odds have increased by about 4 percentage points since the release of ChatGPT but remain unremarkable by pre-pandemic standards. On the other hand, respondents have become more pessimistic about finding new work if they lose their job. They put their chances of finding a new job within three months at 47% (gray line), down about 10 percentage points since 2023. In December 2025, [10% of workers](https://www.bostonfed.org/publications/current-policy-perspectives/2026/workers-perspectives-on-ai.aspx) were concerned that AI could cost them their jobs, up from 5% a year earlier. In [another survey](https://news.gallup.com/poll/714368/workers-fear-losing-jobs-technology.aspx), conducted in August 2026, 27% of workers said they were worried that their job would become obsolete because of technology, up from 13% in 2017. Overall, AI seems to be contributing to job concerns, which could influence workers’ spending and career choices.[^20]

*[Image: Line chart from 2013 to 2026 of the average reported chances of finding a job within three months if laid off, of higher unemployment in 12 months, and of losing one’s job in 12 months. Two points show the share of workers concerned about losing their job due to AI rising from 5% to 10%.]*

**Figure 9:** **Beliefs about job loss and unemployment** Respondents’ average expectations for their own jobs and the job market. Source: Survey of Consumer Expectations, New York Fed. Data on concerns about AI-related job loss comes from a supplemental survey by the Boston Fed.

In our own survey, concern about job loss has held steady. Despite increases in the share of work tasks that people say AI can complete, the percentage who think they’re likely to lose a job they want to keep has remained around 10% from April to October. The perceived risk of job loss for senior colleagues is flat too; for junior colleagues, it has, if anything, edged down (Figure 10). Workers in more AI-exposed jobs generally have a worse outlook: 11% say they are likely to lose a job, compared with 7% of other workers. They’re also more likely to report slower hiring in the past three months (34% versus 25%). But neither difference clearly grew from April to October.[^21]

*[Image: Three line charts of the share of people who say losing a job is likely in the next 12 months, April to October 2026. For themselves it stays near 10%; for a senior colleague, near 20%; for a junior colleague, it goes from 37% to 34%.]*

**Figure 10:** **Perceived risk of job loss** Share of employed respondents who say it is likely or very likely (over 60% chance) that they, a senior colleague, or a junior colleague will lose a job they want to keep in the next 12 months. The question does not mention AI. The sample consists of new Economic Index Survey respondents in each monthly wave from April to October 2026, unweighted. Shaded bands show 95% confidence intervals.

Concerns about AI seem to be shaping human capital investments, as measured by college major choices. Data from the [National Student Clearinghouse](https://nscresearchcenter.org/) shows that four-year college enrollment in computing majors has dropped by just under 20% from its 2024 peak, after rising by 54% from 2017 to 2024 (Figure 11, top panel).[^22] By contrast, health and engineering majors, where digital automation may encounter physical bottlenecks, have seen enrollment rise substantially since 2024. These numbers include undergraduates in all years of study; other data suggests the drop in computing is even steeper among first- and second-year students.[^23]

We connected enrollment trends to a measure of AI exposure for college majors. We determined a major’s exposure by the average observed exposure of jobs held by its recent graduates.[^24] The bottom panel of Figure 11 plots changes in enrollment by major between spring 2025 and 2026 against AI exposure, and shows that a 10 percentage point increase in observed exposure predicts a 3.1% decline in enrollment.[^25] Factors other than AI, such as aging populations spurring demand for health majors and the unwinding of the pandemic-era surge in demand for digital skills, may be driving some of these trends. But [surveys of college students](https://news.gallup.com/poll/704087/college-students-weigh-impact-majors-careers.aspx), and a weaker entry-level job market for exposed college graduates, suggest that AI is changing students’ choices. If so, expectations about AI and work could add to any shifts away from exposed jobs.[^26]

*[Image: Two charts. Top: enrollment change since 2017 by major field; computing climbs to about 54% in 2024, then falls to about 24% in 2026. Bottom: scatter plot of enrollment change by major from spring 2025 to 2026 against AI exposure, with a downward-sloping fitted line.]*

**Figure 11:** **College enrollment by major** The top panel plots fall enrollment growth since 2017 by major field in four-year colleges. Data for 2026 is preliminary. The bottom panel plots the change in enrollment in two- and four-year colleges between spring 2025 and 2026 by college major against each major’s AI exposure. A major’s AI exposure is the average observed exposure of workers ages 22–27 with that degree in the 2021–2022 American Community Survey. Changes in enrollment are shown as percent changes in the top panel and as log differences in the bottom panel. Circle sizes are proportional to 2025 enrollment, as are regression weights. The regression slope and its robust standard error are reported in the legend.[^27]

## Glimpses from the Economic Index data

Alongside this report, we’re also releasing new [Economic Index data](economic-index-data-december-2026.md), which is intended in part to capture emerging trends in automation. We now publish this data more often and with broader coverage.

Our usage data shows a rise in agentic work. In our first-party API traffic, an increasing share of transcripts appear to involve automating front-desk and clerical tasks, like scheduling appointments, recording information, and checking forms. Several companies, including Anthropic, have recently released [cloud-based AI agents](../../blog/2026/claude-duet.md) capable of doing much of the work of a virtual assistant.

With every new model generation, some capabilities appear to cross a threshold of viability, much as Claude Sonnet 3.5 marked a shift in AI-assisted coding. Following the release of Claude Opus 5.5, many more users began making animations or games in their Claude sessions (Figure 12).

*[Image: Line chart of the share of sessions whose main output was a video, animation, or game, June to October 2026. After the Opus 5.5 release in September, it rises to about 2.7% in Claude Code, 2.1% in Claude.ai, and 1.7% in the 1P API.]*

**Figure 12:** **A rise in animations and games** This plot shows the percentage of Claude sessions where the main output was a video, animation, or game, split across Claude Code, Claude.ai, and first-party API (1P API) data. The vertical line marks the release of Opus 5.5.

How will jobs be affected if AI models are increasingly used to automate animation and design? Producing a video game or a movie typically requires many other labor-intensive tasks, such as pitching, budgeting, conducting market research, hosting test screenings, merchandising, and so on. If those tasks remain a bottleneck for high-budget games and movies, the effects on productivity will be limited. And if design and animation jobs involve a similar range of social and strategic tasks, the effects on employment will likely be limited too.

But one theme from our “[Working with AI](working-with-ai.md)” report is that modular, easily outsourced work is more likely to be replaced by AI than high-context, multidimensional roles, such as those found in many white-collar workplaces. Businesses that typically rely on contractors for one-off animations (for an advertisement or tutorial, for instance) may soon find cheaper options through AI tools.

Another example of outsourceable work is customer service and call handling. In our [March 2026 report](labor-market-impacts.md), we pointed out that our first-party API traffic included many tasks typically performed by customer service representatives—a sign that some of this work may be possible to automate with AI. Around that same time, according to data from Revelio Labs, [global call center employment began decreasing](https://www.reveliolabs.com/news/ai-and-work/after-a-decade-of-growth-global-call-center-employment-is-shrinking) for the first time in over 10 years.

## Discussion

In October, the [Forecasting Research Institute asked AI experts](https://leap.forecastingresearch.org/forecasts/millennium-prize) whether AI would help solve another Millennium Prize Problem besides Navier–Stokes by the end of 2026. They gave it a 20% chance. One month later, an Anthropic mathematician working with Claude released a [proof](https://alpo.ge/remark.pdf) of one such problem, the Riemann hypothesis. Capability advances in AI have continued to surprise even close observers.

The economic data has been, if anything, surprisingly unaffected by developments in AI. In this report, we took a closer look at productivity, unemployment, and wages in the US. We saw suggestive evidence of an increase in productivity in exposed industries, although we found it difficult to rule out alternative explanations for this trend. Wages and unemployment in AI-exposed jobs show no overall changes relative to other jobs. But outside the topline economic statistics, college students appear to be shifting away from certain career paths, many firms we interviewed report slowed hiring and shifting role responsibilities, and users attest to increasing levels of automation.

Model capabilities will continue to increase. [OpenAI](https://openai.com/index/perplexity-and-intelligence/) and [Anthropic](measuring-capabilities-pacing-frontier.md), for example, have recently disclosed internal models with greater intelligence. But how soon these new capabilities will affect economic outcomes remains an open question. In 2027, we’ll learn a lot more about what that intelligence gets us.

## Appendix

Available [here](../../papers/research/economics/economic-index-2026-12-appendix.md).

## References

Allen, Jeffrey S., “Monitoring AI Adoption in the U.S. Economy,” FEDS Notes, Board of Governors of the Federal Reserve System, April 3, 2026. [https://doi.org/10.17016/2380-7172.4032](https://doi.org/10.17016/2380-7172.4032)

Angrist, Joshua D. and Jörn-Steffen Pischke, *Mostly Harmless Econometrics: An Empiricist’s Companion*, Princeton, NJ: Princeton University Press, 2009.

Anthropic, “Announcing the Anthropic Economic Index Survey,” April 22, 2026. [https://www.anthropic.com/research/economic-index-survey-announcement](economic-index-survey-announcement.md)

Armantier, Olivier, Giorgio Topa, Wilbert van der Klaauw, and Basit Zafar, “An Overview of the Survey of Consumer Expectations,” *Economic Policy Review*, Federal Reserve Bank of New York, 2017, 23 (2), 51-72.

Asher, Kendra, John Glaser, Peter B. Meyer, Jay Stewart, and Jerin Varghese, “Revisions to BLS Quarterly Labor Productivity Estimates: How Large Are They?,” *Monthly Labor Review*, March 2022. [https://doi.org/10.21916/mlr.2022.10](https://doi.org/10.21916/mlr.2022.10)

Atkin, David, Antoinette Schoar, and Sumit Shinde, “Working from Home, Worker Sorting and Development,” NBER Working Paper 31515, 2023. [https://doi.org/10.3386/w31515](https://doi.org/10.3386/w31515)

Autor, David H. and David Dorn, “The Growth of Low-Skill Service Jobs and the Polarization of the US Labor Market,” *American Economic Review*, 2013, 103 (5), 1553-1597.

Autor, David and Anna Salomons, “Is Automation Labor Share-Displacing? Productivity Growth, Employment, and the Labor Share,” *Brookings Papers on Economic Activity*, Spring 2018, 1-87.

Barrero, Jose Maria, Nicholas Bloom, and Steven J. Davis, “Why Working from Home Will Stick,” NBER Working Paper 28731, 2021. [https://doi.org/10.3386/w28731](https://doi.org/10.3386/w28731)

Barrero, Jose Maria, Nicholas Bloom, and Steven J. Davis, “The Evolution of Work from Home,” *Journal of Economic Perspectives*, 2023, 37 (4), 23-50.

Baslandze, Salomé, Zachary Edwards, John R. Graham, Ty McClure, Michael Sparks, Brent Meyer, Sonya Ravindranath Waddell, and Daniel Weitz, “Artificial Intelligence, Productivity, and the Workforce: Evidence from Corporate Executives,” *Journal of Finance: Insights and Perspectives*, 2026, 1 (1), e70004.

Basu, Susanto, John Fernald, Jonas Fisher, and Miles Kimball, “Sector-Specific Technical Change,” manuscript, November 2013. [https://www.frbsf.org/wp-content/uploads/bffk-sector-specific.pdf](https://www.frbsf.org/wp-content/uploads/bffk-sector-specific.pdf)

Bick, Alexander, Adam Blandin, and David J. Deming, “The Rapid Adoption of Generative AI,” *Management Science*, 2026a, 72 (10), 8440-8456.

Bick, Alexander, Adam Blandin, David J. Deming, Nicola Fuchs-Schündeln, and Jonas Jessen, “Mind the Gap: AI Adoption in Europe and the U.S.,” NBER Working Paper 34995, 2026b. [https://doi.org/10.3386/w34995](https://doi.org/10.3386/w34995)

Bloom, Nicholas, Ruobing Han, and James Liang, “Hybrid Working from Home Improves Retention Without Damaging Performance,” *Nature*, 2024, 630, 920-925.

Bloom, Nicholas, James Liang, John Roberts, and Zhichun Jenny Ying, “Does Working from Home Work? Evidence from a Chinese Experiment,” *Quarterly Journal of Economics*, 2015, 130 (1), 165-218.

Bombyk, Matthew, reply to “Crosswalk between DEGFIELDD and CIP?,” IPUMS Forum, 2021. [https://forum.ipums.org/t/crosswalk-between-degfieldd-and-cip/4209](https://forum.ipums.org/t/crosswalk-between-degfieldd-and-cip/4209)

Bonney, Kathryn, Cory Breaux, Emin Dinlersoz, Lucia Foster, John Haltiwanger, and Aditya Pande, “The Microstructure of AI Diffusion: Evidence from Firms, Business Functions, and Worker Tasks,” U.S. Census Bureau Center for Economic Studies Working Paper CES 26-25R, October 2026. [https://www2.census.gov/library/working-papers/2026/adrm/ces/CES-WP-26-25R.pdf](https://www2.census.gov/library/working-papers/2026/adrm/ces/CES-WP-26-25R.pdf)

Borusyak, Kirill, Xavier Jaravel, and Jann Spiess, “Revisiting Event-Study Designs: Robust and Efficient Estimation,” *Review of Economic Studies*, 2024, 91 (6), 3253-3285.

Boyle, Shane, John Fernald, and Huiyu Li, “Higher Utilisation Explains the Recent Surge in Productivity Growth,” VoxEU, CEPR, July 16, 2026. [https://cepr.org/voxeu/columns/higher-utilisation-explains-recent-surge-productivity-growth](https://cepr.org/voxeu/columns/higher-utilisation-explains-recent-surge-productivity-growth)

Bracha, Anat, Rees Hagler, and Jenny Tang, “Workers’ Perspectives on Artificial Intelligence: Productivity Gains and Job-Loss Fears,” Federal Reserve Bank of Boston Current Policy Perspectives 26-8, September 2, 2026. [https://www.bostonfed.org/publications/current-policy-perspectives/2026/workers-perspectives-on-ai.aspx](https://www.bostonfed.org/publications/current-policy-perspectives/2026/workers-perspectives-on-ai.aspx)

Bresnahan, Timothy F., Erik Brynjolfsson, and Lorin M. Hitt, “Information Technology, Workplace Organization, and the Demand for Skilled Labor: Firm-Level Evidence,” *Quarterly Journal of Economics*, 2002, 117 (1), 339-376.

Briglia, Luigi Maria, Ralph Luetticke, and Łukasz Rachel, “Who Owns Growth? Household Portfolios and Political Support for AI,” CEPR Discussion Paper 22250, December 2026. [https://cepr.org/publications/dp22250](https://cepr.org/publications/dp22250)

Brynjolfsson, Erik, Bharat Chandar, and Ruyu Chen, “Canaries in the Coal Mine? Six Facts about the Recent Employment Effects of Artificial Intelligence,” Stanford Digital Economy Lab Working Paper, revised August 2026. [https://digitaleconomy.stanford.edu/publication/canaries-in-the-coal-mine-six-facts-about-the-recent-employment-effects-of-artificial-intelligence/](https://digitaleconomy.stanford.edu/publication/canaries-in-the-coal-mine-six-facts-about-the-recent-employment-effects-of-artificial-intelligence/)

Brynjolfsson, Erik, Danielle Li, and Lindsey Raymond, “Generative AI at Work,” *Quarterly Journal of Economics*, 2025, 140 (2), 889-942.

Buckman, Shelby R., Jose Maria Barrero, Nicholas Bloom, and Steven J. Davis, “Measuring Work from Home,” NBER Working Paper 33508, 2025. [https://doi.org/10.3386/w33508](https://doi.org/10.3386/w33508)

Callaway, Brantly, Andrew Goodman-Bacon, and Pedro H. C. Sant’Anna, “Difference-in-Differences with a Continuous Treatment,” *American Economic Review*, 2026, 116 (12), 4437-4483.

Cameron, A. Colin, Jonah B. Gelbach, and Douglas L. Miller, “Bootstrap-Based Improvements for Inference with Clustered Errors,” *Review of Economics and Statistics*, 2008, 90 (3), 414-427.

Card, David, Ana Rute Cardoso, Joerg Heining, and Patrick Kline, “Firms and Labor Market Inequality: Evidence and Some Theory,” *Journal of Labor Economics*, 2018, 36 (S1), S13-S70.

Crane, Leland D., Michael Green, and Paul E. Soto, “Measuring AI Uptake in the Workplace,” FEDS Notes, Board of Governors of the Federal Reserve System, February 5, 2025. [https://doi.org/10.17016/2380-7172.3724](https://doi.org/10.17016/2380-7172.3724)

Cui, Kevin Zheyuan, Mert Demirer, Sonia Jaffe, Leon Musolff, Sida Peng, and Tobias Salz, “The Effects of Generative AI on High-Skilled Work: Evidence from Three Field Experiments with Software Developers,” *Management Science*, 2026, 72 (11), 9408-9420.

Cunningham, Cindy Michelle, Stephen M. Miller, Sabrina Wulff Pabilonia, and Michael Sverchkov, “An Improved Estimate of Self-Employment Hours for Quarterly Labor Productivity,” *Monthly Labor Review*, December 2023. [https://doi.org/10.21916/mlr.2023.26](https://doi.org/10.21916/mlr.2023.26)

David, Paul A., “The Dynamo and the Computer: An Historical Perspective on the Modern Productivity Paradox,” *American Economic Review*, 1990, 80 (2), 355-361.

Davis, Scott, “International Comparisons Show AI Effect on Productivity,” Dallas Fed Economics, Federal Reserve Bank of Dallas, July 7, 2026. [https://www.dallasfed.org/research/economics/2026/0707](https://www.dallasfed.org/research/economics/2026/0707)

Dell’Acqua, Fabrizio, Edward McFowland III, Ethan Mollick, Hila Lifshitz, Katherine C. Kellogg, Saran Rajendran, Lisa Krayer, François Candelon, and Karim R. Lakhani, “Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of Artificial Intelligence on Knowledge Worker Productivity and Quality,” *Organization Science*, 2026, 37 (2), 403-423.

Demirer, Mert, Leon Musolff, and Liyuan Yang, “Writing Code vs. Shipping Code: Productivity Effects Across Generations of AI Coding Tools,” NBER Working Paper 35275, 2026. [https://doi.org/10.3386/w35275](https://doi.org/10.3386/w35275)

Denton, Frank T., “Adjustment of Monthly or Quarterly Series to Annual Totals: An Approach Based on Quadratic Minimization,” *Journal of the American Statistical Association*, 1971, 66 (333), 99-102.

Dingel, Jonathan I. and Brent Neiman, “How Many Jobs Can Be Done at Home?,” *Journal of Public Economics*, 2020, 189, 104235.

Dodini, Samuel, Tucker Smith, and Yaling Xu, “Degrees for GPTs: The Effects of Generative AI on Skill Demand and Supply,” Federal Reserve Bank of Dallas Working Paper 2642, 2026. [https://doi.org/10.24149/wp2642](https://doi.org/10.24149/wp2642)

Eldridge, Lucy P., Sabrina Wulff Pabilonia, Drake Palmer, Jay Stewart, and Jerin Varghese, “Improving Estimates of Hours Worked for U.S. Productivity Measurement,” *Monthly Labor Review*, October 2022. [https://doi.org/10.21916/mlr.2022.27](https://doi.org/10.21916/mlr.2022.27)

Elsby, Michael W. L., Bart Hobijn, and Ayşegül Şahin, “The Decline of the U.S. Labor Share,” *Brookings Papers on Economic Activity*, Fall 2013, 1-63.

Emanuel, Natalia and Emma Harrington, “Working Remotely? Selection, Treatment, and the Market for Remote Work,” *American Economic Journal: Applied Economics*, 2024, 16 (4), 528-559.

Emanuel, Natalia, Emma Harrington, and Amanda Pallais, “The Power of Proximity to Coworkers,” *Quarterly Journal of Economics*, 2026, 141 (3), 1825-1870.

Fernald, John G., “A Quarterly, Utilization-Adjusted Series on Total Factor Productivity,” Federal Reserve Bank of San Francisco Working Paper 2012-19, revised 2014. [https://doi.org/10.24148/wp2012-19](https://doi.org/10.24148/wp2012-19)

Fernald, John G., Ethan Goode, Huiyu Li, and Brigid Meisenbacher, “Does Working from Home Boost Productivity Growth?,” *FRBSF Economic Letter*, Federal Reserve Bank of San Francisco, January 16, 2024, No. 2024-02. [https://www.frbsf.org/research-and-insights/publications/economic-letter/2024/01/does-working-from-home-boost-productivity-growth/](https://www.frbsf.org/research-and-insights/publications/economic-letter/2024/01/does-working-from-home-boost-productivity-growth/)

Forecasting Research Institute, “Probability AI Solves Another Millennium Prize Problem,” Longitudinal Expert AI Panel (LEAP), 2026. [https://leap.forecastingresearch.org/forecasts/millennium-prize](https://leap.forecastingresearch.org/forecasts/millennium-prize)

Garga, Vaishali and Giovanni P. Olivei, “Market Power, Technological Change, and the Post-pandemic Labor Share Decline,” Federal Reserve Bank of Boston Current Policy Perspectives 26-11, 2026. [https://www.bostonfed.org/publications/current-policy-perspectives/2026/market-power-tech-change-post-pandemic-labor-share-decline.aspx](https://www.bostonfed.org/publications/current-policy-perspectives/2026/market-power-tech-change-post-pandemic-labor-share-decline.aspx)

Gibbs, Michael, Friederike Mengel, and Christoph Siemroth, “Work from Home and Productivity: Evidence from Personnel and Analytics Data on Information Technology Professionals,” *Journal of Political Economy Microeconomics*, 2023, 1 (1), 7-41.

Grossman, Gene M. and Ezra Oberfield, “The Elusive Explanation for the Declining Labor Share,” *Annual Review of Economics*, 2022, 14, 93-124.

Hendren, Nathaniel, “Knowledge of Future Job Loss and Implications for Unemployment Insurance,” *American Economic Review*, 2017, 107 (7), 1778-1823.

Hermle, Johannes, Benjamin Jones, Lukas Althoff, Ryan Heller, Thomas Lyttelton, Carolyn Stein, Nathan Wilmers, Maxim Massenkoff, and Peter McCrory, “AI for Scientific Discovery: How Researchers Use Claude,” Anthropic, November 5, 2026. [https://www.anthropic.com/research/how-researchers-use-claude](how-researchers-use-claude.md)

Hirsch, Barry T. and Edward J. Schumacher, “Match Bias in Wage Gap Estimates Due to Earnings Imputation,” *Journal of Labor Economics*, 2004, 22 (3), 689-722.

Hobijn, Bart, Martí Mestieri, Nicolas Werquin, and Jing Zhang, “Quarterly Industry-Level Labor Productivity Data for the U.S.,” *Economic Perspectives*, Federal Reserve Bank of Chicago, January 2025, No. 1. [https://doi.org/10.21033/ep-2025-1](https://doi.org/10.21033/ep-2025-1)

Hulten, Charles R., “Growth Accounting with Intermediate Inputs,” *Review of Economic Studies*, 1978, 45 (3), 511-518.

Imas, Alex, “What Is the Impact of AI on Productivity?,” Substack, January 29, 2026. [https://aleximas.substack.com/p/what-is-the-impact-of-ai-on-productivity](https://aleximas.substack.com/p/what-is-the-impact-of-ai-on-productivity)

Jacobs, Dylan C. and Pawel M. Krolikowski, “Reconciling Recent Strong Output Growth with Rising Unemployment,” *Economic Commentary*, Federal Reserve Bank of Cleveland, March 30, 2026, No. 2026-06. [https://doi.org/10.26509/frbc-ec-202606](https://doi.org/10.26509/frbc-ec-202606)

Kaplan, Jared, “Measuring Model Capabilities for Pacing the Frontier,” Anthropic, December 4, 2026. [https://www.anthropic.com/research/measuring-capabilities-pacing-frontier](measuring-capabilities-pacing-frontier.md)

Katz, Lawrence F. and Kevin M. Murphy, “Changes in Relative Wages, 1963-1987: Supply and Demand Factors,” *Quarterly Journal of Economics*, 1992, 107 (1), 35-78.

Kennedy, Patrick J., Christine L. Dobridge, Paul Landefeld, and Jacob Mortenson, “Corporate Tax Cuts, Firm Growth, and Workers’ Earnings,” *American Economic Review*, 2026, 116 (9), 3380-3422.

Kline, Patrick, Neviana Petkova, Heidi Williams, and Owen Zidar, “Who Profits from Patents? Rent-Sharing at Innovative Firms,” *Quarterly Journal of Economics*, 2019, 134 (3), 1343-1404.

Korinek, Anton, Charles I. Jones, Szymon Sacher, Tess Cotter, and Peter McCrory, “Economic Scenarios for Transformative AI,” The Anthropic Institute Working Paper 2026-02, September 2026. [https://www.anthropic.com/institute/econ-scenarios](../../company/institute/econ-scenarios.md)

Marken, Stephanie, “College Students Weigh AI’s Impact on Majors and Careers,” Gallup, April 2026. [https://news.gallup.com/poll/704087/college-students-weigh-impact-majors-careers.aspx](https://news.gallup.com/poll/704087/college-students-weigh-impact-majors-careers.aspx)

Massenkoff, Maxim and Saffron Huang, “What 81,000 People Told Us About the Economics of AI,” Anthropic, April 22, 2026. [https://www.anthropic.com/research/81k-economics](81k-economics.md)

Massenkoff, Maxim and Peter McCrory, “Labor Market Impacts of AI: A New Measure and Early Evidence,” Anthropic, March 5, 2026. [https://www.anthropic.com/research/labor-market-impacts](labor-market-impacts.md)

Moll, Benjamin and Oliver Hanney, “The ‘Missing Intercept’ Problem with Going from Micro to Macro,” VoxDev, September 2025. [https://voxdev.org/topic/methods-measurement/missing-intercept-problem-going-micro-macro](https://voxdev.org/topic/methods-measurement/missing-intercept-problem-going-micro-macro)

Mueller, Andreas I., Johannes Spinnewijn, and Giorgio Topa, “Job Seekers’ Perceptions and Employment Prospects: Heterogeneity, Duration Dependence, and Bias,” *American Economic Review*, 2021, 111 (1), 324-363.

Nordhaus, William D., “Productivity Growth and the New Economy,” *Brookings Papers on Economic Activity*, Fall 2002, 211-265.

Noy, Shakked and Whitney Zhang, “Experimental Evidence on the Productivity Effects of Generative Artificial Intelligence,” *Science*, 2023, 381 (6654), 187-192.

OECD, *OECD Compendium of Productivity Indicators 2026*, Paris: OECD Publishing, 2026a. [https://doi.org/10.1787/734a5e68-en](https://doi.org/10.1787/734a5e68-en)

OECD, *OECD Economic Outlook, Volume 2026 Issue 2: Growth Holds, but with Thinner Buffers*, Paris: OECD Publishing, 2026b. [https://doi.org/10.1787/7d1b78b8-en](https://doi.org/10.1787/7d1b78b8-en)

Oliner, Stephen D. and Daniel E. Sichel, “The Resurgence of Growth in the Late 1990s: Is Information Technology the Story?,” *Journal of Economic Perspectives*, 2000, 14 (4), 3-22.

Orr, Cody, Lee C. Tucker, and Lawrence Warren, “Graduating into Disruption: Labor Market Outcomes for AI-Exposed College Majors,” U.S. Census Bureau Center for Economic Studies Working Paper CES 26-56, September 2026. [https://www2.census.gov/library/working-papers/2026/adrm/ces/CES-WP-26-56.pdf](https://www2.census.gov/library/working-papers/2026/adrm/ces/CES-WP-26-56.pdf)

Ozimek, Adam and Nathan Goldschlag, “AI and Young-Adult Jobs: The Real Mystery,” Agglomerations, Economic Innovation Group, March 2026. [https://agglomerations.eig.org/p/ai-and-young-adult-jobs-the-real](https://agglomerations.eig.org/p/ai-and-young-adult-jobs-the-real)

Ozkan, Serdar, Aakash Kalyani, and Nicholas Sullivan, “AI and Productivity: What Firms Are Saying on Earnings Calls,” On the Economy, Federal Reserve Bank of St. Louis, July 31, 2026. [https://www.stlouisfed.org/on-the-economy/2026/jul/ai-productivity-what-firms-say-earnings-calls](https://www.stlouisfed.org/on-the-economy/2026/jul/ai-productivity-what-firms-say-earnings-calls)

Pabilonia, Sabrina Wulff and Jill Janocha Redmond, “The Rise in Remote Work Since the Pandemic and Its Impact on Productivity,” *Beyond the Numbers*, U.S. Bureau of Labor Statistics, October 2024, 13 (8). [https://www.bls.gov/opub/btn/volume-13/remote-work-productivity.htm](https://www.bls.gov/opub/btn/volume-13/remote-work-productivity.htm)

Pachocki, Jakub, “Perplexity and Intelligence,” OpenAI, November 22, 2026. [https://openai.com/index/perplexity-and-intelligence/](https://openai.com/index/perplexity-and-intelligence/)

Restrepo, Pascual, “Automation: Theory, Evidence, and Outlook,” *Annual Review of Economics*, 2024, 16, 1-25.

Rosenberg, Josh, Matt Reynolds, Nadja Flechner, and Zack Devlin-Foltz, “How Accurate Have AI Progress Forecasts Been So Far?,” Forecasting Research Institute, September 22, 2026. [https://forecastingresearch.org/research/ai-progress-accuracy-update](https://forecastingresearch.org/research/ai-progress-accuracy-update)

Saad, Lydia, “More U.S. Workers Fear Losing Their Jobs to Technology,” Gallup, September 15, 2026. [https://news.gallup.com/poll/714368/workers-fear-losing-jobs-technology.aspx](https://news.gallup.com/poll/714368/workers-fear-losing-jobs-technology.aspx)

Stansbury, Anna and Lawrence H. Summers, “Productivity and Pay: Is the Link Broken?,” Peterson Institute for International Economics Working Paper 18-5, June 2018. [https://www.piie.com/sites/default/files/documents/wp18-5.pdf](https://www.piie.com/sites/default/files/documents/wp18-5.pdf)

Stephens, Melvin, Jr., “Job Loss Expectations, Realizations, and Household Consumption Behavior,” *Review of Economics and Statistics*, 2004, 86 (1), 253-269.

Tamkin, Alex and Peter McCrory, “Estimating AI Productivity Gains from Claude Conversations,” Anthropic, November 25, 2025. [https://www.anthropic.com/research/estimating-productivity-gains](../2025/estimating-productivity-gains.md)

Tedeschi, Ernie, “AI, Work from Home, and the Young-Graduate Job Market,” Stripe Economics, November 2026. [https://www.stripeeconomics.com/p/ai-work-from-home-and-the-young-graduate](https://www.stripeeconomics.com/p/ai-work-from-home-and-the-young-graduate)

U.S. Bureau of Economic Analysis (BEA), “How Are Tariffs Reflected in BEA’s National Economic Accounts?,” Frequently Asked Questions, 2025. [https://www.bea.gov/help/faq/1476](https://www.bea.gov/help/faq/1476)

U.S. Bureau of Economic Analysis (BEA), “GDP by Industry,” second quarter 2026, September 30, 2026. [https://www.bea.gov/data/gdp/gdp-industry](https://www.bea.gov/data/gdp/gdp-industry)

U.S. Bureau of Labor Statistics (BLS), “Comparing Employment from the BLS Household and Payroll Surveys,” n.d. [https://www.bls.gov/web/empsit/ces_cps_trends.htm](https://www.bls.gov/web/empsit/ces_cps_trends.htm)

U.S. Bureau of Labor Statistics (BLS), “Handbook of Methods: Office of Productivity and Technology, Calculation,” 2025. [https://www.bls.gov/opub/hom/opt/calculation.htm](https://www.bls.gov/opub/hom/opt/calculation.htm)

U.S. Bureau of Labor Statistics (BLS), “Nonfarm Business Sector: Labor Share for All Workers [PRS85006173],” retrieved from FRED, Federal Reserve Bank of St. Louis, 2026a. [https://fred.stlouisfed.org/series/PRS85006173](https://fred.stlouisfed.org/series/PRS85006173)

U.S. Bureau of Labor Statistics (BLS), “Private Nonfarm Business Sector: Labor Share [MPU4910141],” retrieved from FRED, Federal Reserve Bank of St. Louis, 2026b. [https://fred.stlouisfed.org/series/MPU4910141](https://fred.stlouisfed.org/series/MPU4910141)

U.S. Bureau of Labor Statistics (BLS), “Productivity and Costs: Third Quarter 2026, Revised,” news release, December 8, 2026c. [https://www.bls.gov/news.release/archives/prod2_12082026.htm](https://www.bls.gov/news.release/archives/prod2_12082026.htm)

U.S. Bureau of Labor Statistics (BLS), “The Employment Situation: November 2026,” news release, December 4, 2026d. [https://www.bls.gov/news.release/archives/empsit_12042026.htm](https://www.bls.gov/news.release/archives/empsit_12042026.htm)

Van Nieuwerburgh, Stijn, “Financing the AI Buildout,” SSRN Working Paper 6444363, 2026. [https://doi.org/10.2139/ssrn.6444363](https://doi.org/10.2139/ssrn.6444363)

Wilkie-Rogers, Caelan, “After a Decade of Growth, Global Call Center Employment Is Shrinking,” Revelio Labs, October 6, 2026. [https://www.reveliolabs.com/news/ai-and-work/after-a-decade-of-growth-global-call-center-employment-is-shrinking](https://www.reveliolabs.com/news/ai-and-work/after-a-decade-of-growth-global-call-center-employment-is-shrinking)

Willis, Jonathan L. and Guangye Cao, “Has the U.S. Economy Become Less Interest Rate Sensitive?,” *Economic Review*, Federal Reserve Bank of Kansas City, Second Quarter 2015, 5-36.

Wilmers, Nathan, Regina Catipon, Maxim Massenkoff, and Peter McCrory, “How Employment Is Changing at Anthropic,” Anthropic, October 16, 2026a. [https://www.anthropic.com/research/employment-at-anthropic](employment-at-anthropic.md)

Wilmers, Nathan, Maxim Massenkoff, and Peter McCrory, “Working with AI,” Anthropic, November 23, 2026b. [https://www.anthropic.com/research/working-with-ai](working-with-ai.md)

Yotzov, Ivan, Jose Maria Barrero, Nicholas Bloom, Philip Bunn, Chanya Chawla, Steven J. Davis, Kevin M. Foster, Aaron Jalca, Brent H. Meyer, Paul Mizen, Michael A. Navarrete, Samil Oh, Katia Garcia Loredo, Monique Reid, Pawel Smietanka, Gregory Thwaites, and Ben Zhe Wang, “Firm Data on AI,” NBER Working Paper 34836, revised October 2026. [https://doi.org/10.3386/w34836](https://doi.org/10.3386/w34836)

## Data sources

This report uses publicly available data published by the National Student Clearinghouse Research Center in:

- Preliminary Fall Enrollment Trends 2026 (October 2026), available at [https://nscresearchcenter.org/prelim-fall-enrollment-trends/](https://nscresearchcenter.org/prelim-fall-enrollment-trends/)
- Final Spring Enrollment Trends 2026 (June 2026), Major Fields Data Appendix, available at [https://nscresearchcenter.org/final-spring-enrollment-trends/](https://nscresearchcenter.org/final-spring-enrollment-trends/)
- Final Fall Enrollment Trends 2025 (January 2026), Major Fields Data Appendix, available at [https://nscresearchcenter.org/final-fall-enrollment-trends/](https://nscresearchcenter.org/final-fall-enrollment-trends/)
- Current Term Enrollment Estimates, Fall 2022 (February 2023), Appendix, available at [https://nscresearchcenter.org/final-fall-enrollment-trends/](https://nscresearchcenter.org/final-fall-enrollment-trends/)
- Preliminary Fall Enrollment Trends 2025 (November 2025), available at [https://nscresearchcenter.org/prelim-fall-enrollment-trends/](https://nscresearchcenter.org/prelim-fall-enrollment-trends/)
- Stay Informed, First Look at Fall 2024 (October 2024), available at [https://nscresearchcenter.org/stay-informed/](https://nscresearchcenter.org/stay-informed/)
- Stay Informed, First Look Fall 2023 (October 2023), available at [https://nscresearchcenter.org/stay-informed/](https://nscresearchcenter.org/stay-informed/)
- Stay Informed, First Look Fall 2022 (October 2022), available at [https://nscresearchcenter.org/stay-informed/](https://nscresearchcenter.org/stay-informed/)
- Stay Informed, First Look Fall 2021 (October 2021), available at [https://nscresearchcenter.org/stay-informed/](https://nscresearchcenter.org/stay-informed/)

Neither the National Student Clearinghouse or its Research Center participated in, sponsored, or funded this report and did not review, verify, or validate its methodology, analysis, findings, or conclusions. All analyses, calculations, interpretations, and conclusions, including figures derived from or combined with Research Center data, are solely those of Anthropic, which is solely responsible for their accuracy. References to the National Student Clearinghouse and its Research Center identify the data source only. They do not constitute or imply the Clearinghouse’s endorsement of this report, of Anthropic, or of Anthropic’s products or services, or any partnership or affiliation in connection with this report.

Anthropic. Anthropic Economic Index [dataset], June and December 2026 releases. [https://huggingface.co/datasets/Anthropic/EconomicIndex](https://huggingface.co/datasets/Anthropic/EconomicIndex)

Barrero, Jose Maria, Nicholas Bloom, and Steven J. Davis. Survey of Working Arrangements and Attitudes, 2021-2026. [https://wfhresearch.com/data/](https://wfhresearch.com/data/)

Beckhusen, Julia B. “Recent Changes in the Census Industry and Occupation Classification Systems,” American Community Survey Technical Paper 78. U.S. Census Bureau, 2020. [https://www.census.gov/library/publications/2020/demo/acs-tp78.html](https://www.census.gov/library/publications/2020/demo/acs-tp78.html)

Bick, Alexander, Adam Blandin, and David Deming. Generative AI Adoption Tracker: Real-Time Population Survey, November 2024-August 2026. [https://www.genaiadoptiontracker.com/](https://www.genaiadoptiontracker.com/)

Dingel, Jonathan I. and Brent Neiman. Teleworkability by occupation [dataset], 2020. [https://github.com/jdingel/DingelNeiman-workathome](https://github.com/jdingel/DingelNeiman-workathome)

Dorn, David. Offshorability by occupation and crosswalk from 2010 Census occupations to occ1990dd codes [datasets]. [https://www.ddorn.net/data.htm](https://www.ddorn.net/data.htm)

Federal Reserve Bank of New York. Survey of Consumer Expectations, 2013-2026. Source: Survey of Consumer Expectations, © 2013-2026 Federal Reserve Bank of New York (FRBNY). The SCE data are available without charge at [http://www.newyorkfed.org/microeconomics/sce](http://www.newyorkfed.org/microeconomics/sce) and may be used subject to license terms posted there. FRBNY disclaims any responsibility for this analysis and interpretation of Survey of Consumer Expectations data.

Fernald, John G. Quarterly Utilization-Adjusted Series on Total Factor Productivity, releases of December 14, 2021, and November 6, 2026. Federal Reserve Bank of San Francisco. [https://www.frbsf.org/research-and-insights/data-and-indicators/total-factor-productivity-tfp/](https://www.frbsf.org/research-and-insights/data-and-indicators/total-factor-productivity-tfp/)

Flood, Sarah, Miriam King, Renae Rodgers, Steven Ruggles, J. Robert Warren, Daniel Backman, Etienne Breton, Grace Cooper, Julia A. Rivera Drew, Stephanie Richards, David Van Riper, and Kari C.W. Williams. IPUMS CPS: Version 13.0 [dataset], basic monthly samples, January 2005-October 2026. Minneapolis, MN: IPUMS, 2025. [https://doi.org/10.18128/D030.V13.0](https://doi.org/10.18128/D030.V13.0)

Jorgenson, Dale W. 35 Sector KLEM [dataset], 1960-2005. Harvard Dataverse, 2008. [https://doi.org/10.7910/DVN/7XQ3EM](https://doi.org/10.7910/DVN/7XQ3EM)

National Center for Education Statistics. Integrated Postsecondary Education Data System (IPEDS): Completions, 2021, 2022, and 2025; Fall Enrollment and Admissions, 2024; and Classification of Instructional Programs crosswalks. Washington, DC: U.S. Department of Education. [https://nces.ed.gov/ipeds/use-the-data](https://nces.ed.gov/ipeds/use-the-data)

National Center for O\*NET Development. O\*NET Database: Task Statements and O\*NET-SOC 2010 to 2019 Crosswalk [datasets]. [https://www.onetcenter.org/database.html](https://www.onetcenter.org/database.html)

Ruggles, Steven, Sarah Flood, Matthew Sobek, Daniel Backman, Grace Cooper, Julia A. Rivera Drew, Stephanie Richards, Renae Rodgers, Jonathan Schroeder, and Kari C.W. Williams. IPUMS USA: Version 16.0 [dataset], American Community Survey, 2021-2022. Minneapolis, MN: IPUMS, 2025. [https://doi.org/10.18128/D010.V16.0](https://doi.org/10.18128/D010.V16.0)

U.S. Bureau of Economic Analysis (BEA). Compensation of Employees by NAICS Industry (SQINC6N), 2005-2026. Washington, DC: U.S. Department of Commerce, September 30, 2026. [https://www.bea.gov/data/income-saving/personal-income-by-state](https://www.bea.gov/data/income-saving/personal-income-by-state)

U.S. Bureau of Economic Analysis (BEA). GDP by Industry: Value Added by Industry, Gross Output by Industry, and Components of Value Added, 2005-2026. Washington, DC: U.S. Department of Commerce, September 30, 2026. [https://www.bea.gov/data/gdp/gdp-industry](https://www.bea.gov/data/gdp/gdp-industry)

U.S. Bureau of Economic Analysis (BEA). Industry and Commodity Codes and NAICS Concordance. Washington, DC: U.S. Department of Commerce. [https://www.bea.gov/itable/input-output](https://www.bea.gov/itable/input-output)

U.S. Bureau of Economic Analysis (BEA). Input-Output Accounts: Import Matrices and Use Tables, 2021-2022. Washington, DC: U.S. Department of Commerce. [https://www.bea.gov/data/industries/input-output-accounts-data](https://www.bea.gov/data/industries/input-output-accounts-data)

U.S. Bureau of Economic Analysis (BEA). National Income and Product Accounts, Q1 2012-Q3 2026. Washington, DC: U.S. Department of Commerce. [https://www.bea.gov/itable/national-gdp-and-personal-income](https://www.bea.gov/itable/national-gdp-and-personal-income)

U.S. Bureau of Labor Statistics (BLS). Consumer Price Index for All Urban Consumers (CPI-U), 2012-2026. Washington, DC: U.S. Department of Labor. [https://www.bls.gov/cpi/](https://www.bls.gov/cpi/)

U.S. Bureau of Labor Statistics (BLS). Crosswalk from the 2010 SOC to the 2018 SOC. Washington, DC: U.S. Department of Labor. [https://www.bls.gov/soc/2018/crosswalks.htm](https://www.bls.gov/soc/2018/crosswalks.htm)

U.S. Bureau of Labor Statistics (BLS). Current Employment Statistics (CES), 1972-2026. Washington, DC: U.S. Department of Labor. [https://www.bls.gov/ces/](https://www.bls.gov/ces/)

U.S. Bureau of Labor Statistics (BLS). Current Employment Statistics (CES): NAICS 2022 conversion tables. Washington, DC: U.S. Department of Labor. [https://www.bls.gov/ces/naics/naics-2022.htm](https://www.bls.gov/ces/naics/naics-2022.htm)

U.S. Bureau of Labor Statistics (BLS). Nonfarm Business Sector: Labor Productivity [PRS85006093] and Labor Share [PRS85006173], December 8, 2026; Private Nonfarm Business Sector: Labor Share [MPU4910141]. Washington, DC: U.S. Department of Labor. [https://www.bls.gov/productivity/](https://www.bls.gov/productivity/)

U.S. Bureau of Labor Statistics (BLS). Occupational Employment and Wage Statistics (OEWS): May 2016 and May 2021-2023. Washington, DC: U.S. Department of Labor. [https://www.bls.gov/oes/tables.htm](https://www.bls.gov/oes/tables.htm)

U.S. Bureau of Labor Statistics (BLS). Productivity Tables: Hours Worked and Employment for Detailed Industries (August 26, 2026), and Hours Worked for the Total U.S. Economy and Major Sectors (November 5, 2026). Washington, DC: U.S. Department of Labor. [https://www.bls.gov/productivity/tables/](https://www.bls.gov/productivity/tables/)

U.S. Bureau of Labor Statistics (BLS). Quarterly Census of Employment and Wages (QCEW), 2014-2026. Washington, DC: U.S. Department of Labor. [https://www.bls.gov/cew/](https://www.bls.gov/cew/)

U.S. Census Bureau. American Community Survey (ACS) 1-Year Public Use Microdata Sample, 2021-2022. [https://www.census.gov/programs-surveys/acs/microdata.html](https://www.census.gov/programs-surveys/acs/microdata.html)

U.S. Census Bureau. Business Trends and Outlook Survey (BTOS), 2025-2026. [https://www.census.gov/hfp/btos/data_downloads](https://www.census.gov/hfp/btos/data_downloads)

U.S. Census Bureau. Census Industry Code Lists (2012, 2017, and 2022) and Census Occupation Code Lists with Crosswalks (2010 and 2018) [datasets]. [https://www.census.gov/topics/employment/industry-occupation/guidance/code-lists.html](https://www.census.gov/topics/employment/industry-occupation/guidance/code-lists.html)

U.S. Census Bureau. Current Population Survey (CPS): Basic Monthly Public Use Files, 2012-2015. [https://www.census.gov/data/datasets/time-series/demo/cps/cps-basic.html](https://www.census.gov/data/datasets/time-series/demo/cps/cps-basic.html)

U.S. Department of Labor, Employment and Training Administration. Unemployment Insurance Weekly Claims, March-April 2020. [https://www.dol.gov/newsroom/releases/eta/eta20200416](https://www.dol.gov/newsroom/releases/eta/eta20200416)

University of North Carolina System. Enrollment by Major [dashboard], fall 2017-2026. [https://insight.northcarolina.edu/t/Public/views/db_enroll/EnrollmentbyMajor](https://insight.northcarolina.edu/t/Public/views/db_enroll/EnrollmentbyMajor)

## Acknowledgments

### Acknowledgments

Tamara Alrwais, Fayaz Ashraf, Mike Birkey, Keir Bradwell, Tess Cotter, Adam Farina, Rina Friedberg, Lindsay Harris, Johannes Hermle, Rebecca Hiscott, Hanah Ho, Mo Julapalli, Aisling Keenan, Devin Kuokka, Nathan Louie, Kelsey Nanan, Kerry Persen, Ashesh Rambachan, Ankur Rathi, Szymon Sacher, Nate Sann, David Saunders, Rita Sokolova, Jerome Swannack, Nadav Tadelis, Heather Whitney, Nathan Wilmers, Kim Withee, Jack Clark.

### Citation

```
@techreport{anthropic2026aeiv7,
  author = {Russell Legate-Yang and Eva Lyubich and
            Ryan Heller and Maxim Massenkoff and
            Peter McCrory},
  title = {Anthropic Economic Index report: Undercurrents},
  institution = {Anthropic},
  date = {2026-12-15},
  year = {2026},
  url = {https://www.anthropic.com/research/economic-index-december-2026-report},
}
```

## Footnotes

[^1]: As in previous reports, our analysis of Claude usage data relies on privacy-preserving methods. Appendix C describes how we linked survey responses to usage.

[^2]: [Bick et al. (2026a)](https://doi.org/10.1287/mnsc.2025.02523) compare AI adoption rates with those of other technologies.

[^3]: Our prior work describes the observed exposure measure ([Massenkoff and McCrory, 2026](labor-market-impacts.md)). Appendix C describes an update to this measure. We weighted occupations by wagebill within an industry because the first-order increase in labor productivity from an occupation-augmenting technology shock equals the change in productivity for each occupation times its cost share, the wagebill ([Hulten, 1978](https://academic.oup.com/restud/article-abstract/45/3/511/1573872)). Since we measured exposure by Claude usage per occupation, this calculation makes the most sense when productivity gains are proportional to an occupation’s observed exposure.

[^4]: An industry’s AI exposure equals the average observed exposure of its occupations, weighted by industry employment and average wage from the 2021–2022 [Occupational Employment and Wage Statistics](https://www.bls.gov/oes/tables.htm) (OEWS). We calculated quarterly labor productivity by industry using industry value added from the [Bureau of Economic Analysis](https://www.bea.gov/data/gdp/gdp-industry) (BEA), employer payrolls from the [Current Employment Statistics](https://www.bls.gov/ces/) (CES), and working hours from the [Current Population Survey](https://www.bls.gov/cps/). See Appendix A.1 for details. Our industry data ends in Q2 2026, whereas the Bureau of Labor Statistics (BLS) nonfarm business labor productivity series extends to Q3 2026 and shows 4.9% annualized growth in that quarter. Using the fixed value-added weights from our main specification, labor productivity in our data grew 2.7% per year from Q3 2022 to Q2 2026, compared with 2.6% in the BLS nonfarm business data. Calculated as total output divided by total hours, following the BLS, our series gives 2.5%. Coverage differs slightly: we included nonprofits and excluded rental housing and government enterprises.

[^5]: Specifically, we calculated group average log productivity in each quarter, weighted by Q3 2021–Q3 2022 nominal value added and the (absolute) difference between industry exposure and average exposure. This weighting yields a visual analogue to the continuous difference-in-differences estimate ([Callaway et al., 2026](https://www.aeaweb.org/articles?id=10.1257/aer.20240137&from=f)). Appendix A.2 discusses methodological details.

[^6]: This group consists of the eight most AI-exposed industries, which together make up a quarter of business output.

[^7]: AI-driven demand may affect labor productivity in industries like computer manufacturing, though this link seems more tenuous than that between AI and productivity gains in industries that use AI. We also note strong productivity growth in wholesale trade. High AI exposure for sales, office, and business occupations places wholesale trade in the top quarter of industries by exposure despite the many transportation jobs in this industry. That suggests that AI could raise productivity in physical goods industries if it speeds up supporting digital tasks. But wholesale industry data may be affected by tariffs. The BEA counts customs duties in nominal value added for wholesale trade. BEA price indices also factor in tariffs. Nonetheless, this warrants some caution when interpreting wholesale trade productivity growth. See [BEA (2025)](https://www.bea.gov/help/faq/1476).

[^8]: Time savings data from [Bick et al. (2026a)](https://doi.org/10.1287/mnsc.2025.02523). Labor productivity gain calculations assume that time saved goes to more production and that capital is fixed. In this case, labor productivity rises by wagebill-weighted time savings multiplied by the labor share of income. We estimated wagebills in the CPS to align with Bick et al.’s survey weighting and used 0.58 for the labor share ([BLS, 2026b](https://fred.stlouisfed.org/series/MPU4910141)). The latest survey, from August 2026, implies AI has raised labor productivity by 1.47% overall. Annualized from zero in Q4 2024, that amounts to 0.84 percentage points per year in additional growth, or 0.39 if annualized from zero in Q4 2022.

[^9]: A survey of firm executives in June found a 0.48% total uplift in sales per employee due to AI ([Yotzov et al., 2026](https://www.firm-data-ai.com/)). Since Q4 2024, that means 0.3 percentage points per year, or 0.16 since mid-2023. [Baslandze et al. (2026)](https://doi.org/10.1002/jfi2.70004) survey US CFOs about revenue and employment changes caused by AI and use the responses to calculate that AI added 0.6 percentage points to labor productivity growth in 2025.

[^10]: Data from the [Survey of Working Arrangements and Attitudes](https://wfhresearch.com/data/) (SWAA) shows the share of days worked from home declining from 33% in November 2021 to 28% in November 2026 ([Barrero et al., 2021](https://doi.org/10.3386/w28731)). In the [CPS](https://doi.org/10.18128/D030.V13.0), the share of hours worked from home rose slightly from 13% in October 2022 to 15% in October 2026, though the survey wording changed in December 2023. The SWAA shows larger declines for AI-exposed sectors; comparing industries or occupations by exposure, the CPS shows little change since 2022. [Buckman et al. (2025)](https://doi.org/10.3386/w33508) compare these data sources.

[^11]: Among new respondents, the rise is smaller (72% to 76%), with no clear trend before October. The October rise follows the release of Claude Opus 5.5 and the merging of chat with Cowork, as well as major releases from other AI companies. We cannot attribute it to any one change.

[^12]: We focused on wage and salary workers ages 16–64. Hourly pay is the reported hourly rate, or weekly earnings divided by usual hours. Pay was deflated by the [PCE price index](https://fred.stlouisfed.org/series/PCEPI); the [CPI-U](https://www.bls.gov/cpi/) produces similar results. We dropped workers with imputed earnings ([Hirsch and Schumacher, 2004](https://doi.org/10.1086/383112)). We multiplied top-coded weekly earnings by 1.5 for the period before the top code was increased in 2023–2024. In the CES, an employer survey, pay grew more slowly in AI-exposed industries than in others from 2021 to 2023. The CPS and CES sometimes [disagree](https://www.bls.gov/web/empsit/ces_cps_trends.htm), though neither dataset shows clear declines in pay or employment by AI exposure starting in Q4 2022 or Q1 2025, relative to pre-pandemic trends.

[^13]: Firms were asked about AI use for business functions over the past six months in the November 2025–January 2026 Business Trends and Outlook Survey; see [Bonney et al. (2026)](https://www2.census.gov/library/working-papers/2026/adrm/ces/CES-WP-26-25R.pdf).

[^14]: We studied how AI scenarios could affect the labor share of income, among other economic indicators, in [Korinek et al. (2026)](../../company/institute/econ-scenarios.md).

[^15]: [BLS (2026a)](https://fred.stlouisfed.org/series/PRS85006173). [Grossman and Oberfield (2022)](https://www.annualreviews.org/content/journals/10.1146/annurev-economics-080921-103046) review research on the declining labor share. The recent decline in the labor share is largely concentrated in AI-exposed industries (Appendix B). [Garga and Olivei (2026)](https://www.bostonfed.org/publications/current-policy-perspectives/2026/market-power-tech-change-post-pandemic-labor-share-decline.aspx) find that an acceleration in an industry’s labor productivity predicts labor share declines from 2019 to 2025.

[^16]: [Autor and Salomons (2018)](https://doi.org/10.1353/eca.2018.0000) find that industry productivity growth has little effect on pay but corresponds with declines in prices, the labor share, and employment in that industry, while jobs shift to others. [Restrepo (2024)](https://doi.org/10.1146/annurev-economics-090523-113355) reviews theory and evidence on automation in task-based models. Zooming out to the US economy as a whole, [Stansbury and Summers (2018)](https://www.piie.com/sites/default/files/documents/wp18-5.pdf) find that labor productivity growth tends to increase pay.

[^17]: With occupation group, experience, age, gender, education, Claude plan, living in the US, and wave held fixed, the self-employed and owners are 20 and 25 points more likely than employees to expect a positive effect on pay. The gaps are similar among people reporting the same productivity gain (18 and 24 points).

[^18]: Beyond AI, young college graduates may also be especially affected by remote work, interest rates, and a hiring slowdown in industries like technology after large headcount growth during the pandemic. [Tedeschi (2026)](https://www.stripeeconomics.com/p/ai-work-from-home-and-the-young-graduate) finds that remote work predicts labor market weakness better than AI does. [Brynjolfsson et al. (2026)](https://digitaleconomy.stanford.edu/publication/canaries-in-the-coal-mine-six-facts-about-the-recent-employment-effects-of-artificial-intelligence/) document employment declines for junior AI-exposed workers in firm payroll data but caution against attributing these trends to AI given confounding variables. Some data also points to less job disruption for young college graduates: [Ozimek and Goldschlag (2026)](https://agglomerations.eig.org/p/ai-and-young-adult-jobs-the-real) find similar trends in employment-to-population ratios for this group compared with their non-college peers.

[^19]: The survey is a monthly questionnaire on household finances administered by the New York Fed and weighted to match US household heads. See [Armantier et al. (2017)](https://www.newyorkfed.org/research/epr/2017/epr_2017_overview-of-sce_armantier) for details.

[^20]: Expectations of AI job loss could signal future economic effects. Reported beliefs about job loss seem predictive of outcomes (e.g., [Stephens, 2004](https://direct.mit.edu/rest/article-abstract/86/1/253/57459/Job-Loss-Expectations-Realizations-and-Household?redirectedFrom=fulltext); [Mueller et al., 2021](https://www.aeaweb.org/articles?id=10.1257/aer.20190808)), and workers seem to reduce consumption before job loss ([Hendren, 2017](https://www.aeaweb.org/articles?id=10.1257%2Faer.20151655)).

[^21]: Shares by exposure were weighted as in Figure 3. People who were not in a position to observe hiring counted as not reporting a slowdown. Controlling for respondent characteristics, the difference between more and less exposed workers changed by 2.3 points (−0.1 to 4.8) for job loss and 3.2 points (−1.4 to 7.7) for slower hiring from April to October. Intervals were clustered by occupation. Our measure is the share of people who put their chance of losing a job above 60%, so it is not directly comparable to the average probability shown in Figure 9.

[^22]: For fall 2017–2025, we used [final enrollment counts](https://nscresearchcenter.org/final-fall-enrollment-trends/) for major fields. The fall 2026 [preliminary report](https://nscresearchcenter.org/prelim-fall-enrollment-trends/) includes the year-over-year percent change in enrollment for the 10 largest major fields for a group of early-reporting colleges. We estimated fall 2026 enrollment counts by applying these percent changes to final fall 2025 counts. Across major fields in the past five years, preliminary and final annual growth rates have closely aligned: the mean absolute difference has been about 1 percentage point. We used [final counts](https://nscresearchcenter.org/final-spring-enrollment-trends/) for spring 2025 and spring 2026 enrollment for majors in the bottom panel.

[^23]: Fall computing enrollment fell 11% for all undergraduates, compared with 26% for first- and second-year students between 2024 and 2026, according to data from the [University of North Carolina (UNC) System](https://insight.northcarolina.edu/t/Public/views/db_enroll/EnrollmentbyMajor) (health enrollment rose 28% for all undergraduates versus 35% for first- and second-year students). The UNC System is a group of 16 public four-year colleges whose undergraduate student body of around 200,000 generally resembles US four-year college students: see data on acceptance rates, demographics, and degrees awarded from the [Integrated Postsecondary Education Data System](https://nces.ed.gov/ipeds/use-the-data).

[^24]: We averaged observed exposure by degree field for workers ages 22–27 with a bachelor’s degree (for four-year college majors) or an associate’s degree (for two-year college majors) in the 2021–2022 American Community Survey (ACS) ([Ruggles et al., 2025](https://doi.org/10.18128/D010.V16.0)). Exposure for majors was calculated by linking ACS degree fields with Classification of Instructional Programs codes ([Bombyk, 2021](https://forum.ipums.org/t/crosswalk-between-degfieldd-and-cip/4209)) and was then aggregated to majors with degree weights. The ACS does not record fields for associate’s degrees, so we used the bachelor’s occupation mix, reweighted to match the aggregate occupation mix for associate’s degrees.

[^25]: Fall 2026 preliminary enrollment data is for broad major fields in four-year colleges. Spring 2025 and 2026 major-level enrollment data includes two- and four-year colleges. We included majors with at least 2,000 students and a matching ACS degree field.

[^26]: Shifts in the labor supply of college graduates may change wages ([Katz and Murphy, 1992](https://academic.oup.com/qje/article-abstract/107/1/35/1925833)). Expectations about AI and the value of college degrees might drive changes along these lines.

[^27]: This report uses publicly available data published by the National Student Clearinghouse Research Center. See [Data sources](#data-sources).
