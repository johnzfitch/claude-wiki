---
title: "What 81,000 people told us about the economics of AI"
source_url: https://assets.claude.com/3a8d990bc90098038eabd77b0d12ff636ed58d50.pdf
description: "PDF, 15 pages"
published: 2026-04-22
---

# What 81,000 people told us about the economics of AI

**Published**

April 22, 2026

**Authors**

Maxim Massenkoff and Saffron Huang

## Key findings

- Our recent survey of 81,000 Claude users shows that people who work in roles that are more exposed to AI have more concerns about AI-driven job displacement. These concerns are also higher among early-career respondents.
- Those in the highest- and lowest-paid occupations report the largest productivity gains, most commonly from increases in scope (doing new tasks).
- Respondents experiencing the largest speedups from AI express higher concern about job displacement.

In order to inform the public about the economic changes we’re observing with AI, our [Economic Index](../../../research/2026/economic-index-march-2026-report.md) shares what work Claude is being asked to do, and in which jobs Claude is doing the largest share of tasks. To date, however, we’ve lacked information on how these usage patterns map onto people’s thoughts and impressions of AI.

Our recent [survey study with 81,000 Claude users](../../../company/features/81k-interviews.md) provides a way to connect people’s economic concerns with what we’ve quantified in Claude traffic.

The survey asked people about their visions and fears around advances in AI. Many of the thoughts that people shared touched on economic topics. We learned that many people fear job displacement—though they also feel more productive and empowered at work. In some cases, AI has enabled them to start businesses, or given them time for more important things; in others, AI feels stifling, or imposed on them by their employers.

The survey’s results provide initial evidence that [observed exposure](../../../research/2026/labor-market-impacts.md) (our measure of AI displacement risk) is correlated with economic concern around AI. People in highly exposed occupations—as defined by the tasks Claude is observed performing—were more nervous about economic displacement. This is consistent with people being broadly aware of AI’s diffusion and potential impacts. We expand on our findings below.

## Who worries about job displacement?

“Well like anyone who has a white collar job these days I’m 100% concerned, pretty much 24/7 concerned about losing my job eventually to A.I.”

— Software engineer¹

One fifth of the respondents in our survey voiced concern about economic displacement. Some worried about this in the abstract: one software developer cautioned about “the possibility of AI in its current state being used to replace junior positions.” Others lamented that their jobs, or aspects of their jobs, were being automated away. One market researcher said, “In terms of improving my capability, it’s no doubt. [B]ut in the future AI may replace my work.” In some jobs, people felt it made their work harder. One software developer observed that “when AI arrived, the project managers started giving harder and harder tickets and bugs to solve.”

Throughout this report, we use Claude-powered classifiers to infer people’s attributes and sentiments from their responses. For example, many participants mention their line of work in passing or give informative details about their work life, which allows us to infer their occupation. Similarly, we quantify concerns about job loss by prompting Claude to identify and interpret direct quotes in which respondents indicate that their own role is at risk of AI-driven displacement. We give example prompts in the Appendix.

Respondents’ perceived threat from AI was correlated with our [own measure of observed exposure](../../../research/2026/labor-market-impacts.md), which reflects the percentage of a job’s tasks for which Claude is used. A respondent was more concerned about AI when our observed exposure measure for that respondent was higher. Elementary school teachers were less worried about their own displacement than software engineers, for example, consistent with the fact that Claude usage skews toward coding tasks.

We show this in Figure 1 below. The y-axis is the percentage of respondents in a given occupation who said that AI is already replacing their role or is likely to do so soon. The x-axis is observed exposure. The plot shows that, on average, people in more exposed occupations tended to express more concern about their jobs being automated away. For every 10-percentage-point increase in exposure, perceived job threat increased by 1.3 percentage points. People in the top 25% of exposure mentioned the worry three times as often as those in the bottom 25%.

**Figure 1: Perceived job threat from AI and Observed Exposure**

Percentage of respondents indicating some job threat from AI vs. the Observed Exposure measure from [Massenkoff and McCrory (2026)](../../../research/2026/labor-market-impacts.md). A respondent was coded as indicating job threat if they said their role was already being replaced or substantially reduced, or that such changes were likely in the near term (coded using Claude). The green line shows a simple linear fit.

Another important worker characteristic is career stage. In previous research, we reported [tentative signs](old/labor-market-impacts-v1.md) of a slowdown in the hiring of recent graduates and early-career workers in the United States. For about half of respondents in this survey, we were able to infer career stage from their answers.² We found that early-career respondents were much more likely to express concern about job displacement than senior workers.

**Figure 2: Concern about economic displacement by career stage**

Percentage of respondents indicating some job threat from AI, by career stage. Both fields are inferred from free-form responses using Claude-powered classifiers.

## Who benefits from AI?

Using Claude to assess the survey responses, we rated the extent of people’s self-reported productivity gains from AI on a 1–7 scale, where 1 is “less productive,” 2 is “no change,” and each subsequent level denotes a larger gain. Responses that scored 7 included testimonials like, “It used to take months to make the website I [made] in 4-5 days”; Claude gave a 5 to statements like, “What might have taken four hours was accomplished in half the time,” and a 2 to ones like, “Personally, I had AI help me fix code on a website. But it took multiple passes to get the result I was after.”³

Overall, people reported meaningful productivity gains on average. The mean productivity rating was 5.1, corresponding to “substantially more productive.” Our respondents were, of course, active Claude users who were willing to take a survey. This could make them more likely to report productivity benefits than the average user. Some 3% reported negative or neutral impacts, and 42% did not give a clear indication on productivity.

This splits somewhat across income lines. The left panel in Figure 3 shows that people in high-paying jobs, like software developers, conveyed the largest productivity gains from AI. This result is not driven only by coding; it holds when we leave out computer and math occupations. It echoes a previous [Economic Index finding](economic-index-2026-01.md) that also favored higher-paid workers: in tasks requiring greater levels of education, Claude tended to reduce the time taken to complete a task (relative to doing it without AI) by a higher percentage.

Some of the lowest-paid workers describe high productivity gains as well. This included a customer service representative using “AI to save me a lot of time with creating a response based on another one.” And in some cases, people in low-wage jobs were using AI on technical side projects. One delivery driver, for example, was using Claude to start an e-commerce business, and a landscaper was building a music application.

**Figure 3: Inferred productivity gain by occupation**

The left panel shows the mean inferred productivity benefit from AI (inferred using a Claude-powered classifier) by quartile of occupational median wage from the BLS. The right panel shows the same outcome, split by major occupational group. Error bars show 95% confidence intervals.

We look at this in more detail in the right panel of Figure 3, showing the inferred productivity gain by major occupational group. At the top are management occupations. These respondents are mostly entrepreneurs using Claude to build a business.⁴ The next highest category is computer and math, which includes software developers. The two groups exhibiting the mildest productivity improvements were workers in scientific and legal professions. Some lawyers worried about AI’s ability to follow precise instructions. For example: “I have given very specific rules about what is where, how to read a legal document, what I want it to do… but it diverges every time.”

A key question as AI diffuses through the economy is where the benefits will accrue—to workers, their managers, consumers, or corporations. Respondents indicated the recipient of these gains in about a quarter of interviews. Overall, most of these people cited benefits to themselves, through faster tasks, expanded scope, and freed-up time.⁵ But 10% of respondents who named a recipient said that employers or clients were asking for and getting more work. A smaller share mentioned benefits to AI companies, and an even smaller share said that AI would be a net negative. This depended on career stage: only 60% of early-career workers indicated that they personally benefited from AI, compared to 80% of senior professionals.

**Figure 4: Where does the surplus from AI productivity go?**

Among respondents who named a beneficiary of their AI productivity gains, the share identifying each destination.

## Scope and speed

Respondents also shared where they experienced gains in productivity. We separate this into scope, speed, quality, and cost. For example, many people using AI for coding tasks said things like, “I’m a non tech guy but now I’m a full stack developer.” This is an expansion of scope; AI unlocks new abilities for them. In contrast, some users sped up tasks they were already doing, like the accountant who said, “I built a tool that helps me finish a financing task in 15 minutes that used to take 2 hours.” Quality gains often came from more thorough checks of code, contracts, and other paperwork. And a small share of respondents mentioned the low cost of using AI: “[I]f I hire a social media manager it’s over my budget.”

We find that the most common productivity enhancement is in scope, which was cited by 48% of users who explicitly mentioned productivity effects. 40% of users who mentioned productivity emphasized speed.

**Figure 5: What kind of productivity gain do users report?**

Share of respondents describing each type of productivity benefit.

People’s experience with Claude might also shape their concerns about AI. To assess this, we measured the speedup reported by respondents, by extracting whether their work was now much slower (which we coded as 1), showed no change in speed (4), or had become much faster (7).

We found that the relationship between speedup and perceived job threat is U-shaped (see Figure 6). The leftmost bar shows respondents who reported that AI slowed them down. These respondents were more likely to indicate that AI posed a significant threat to their livelihoods. For example, some creative workers, like fine artists and writers, found AI too stifling and rigid to help them at their own work. At the same time, they feared the diffusion of AI into creative fields would make it harder for them to find work.

**Figure 6: Job threat from AI and speedup**

Percentage of respondents who said that displacement at their own job was already happening or likely in the near term by the level of inferred speedup.

For the remaining respondents, perceived job threat increases consistently with the level of speedup implied by their answers. This makes some economic sense: if the time required to do one’s tasks is shrinking quickly, there may be more uncertainty about the future viability of the role.

## Discussion

The Economic Index reveals what people do with AI. But another key input for understanding AI’s economic impact is to hear directly from people about their experience. The responses explored here show that people’s intuitions track the usage data: they worry most about AI’s effect in the jobs where we observe Claude doing the most work. We also find higher levels of economic anxiety among early-career workers, which aligns with past research.

There are also signs that Claude empowers its users. People are most likely to talk about benefits flowing to themselves rather than to employers or AI companies. High-wage workers were the most enthusiastic about the productivity impacts of AI, but people with low-wage jobs and lower levels of education also reported large productivity gains. Most respondents reported that Claude enhanced their capabilities in the form of broadening the scope of their work or speeding it up. But users experiencing the largest speedups were also the most nervous about AI’s job impacts.

There are key caveats to our analysis, owing to the nature of the data. First, our survey is limited to users of personal accounts on Claude.ai who chose to respond. Among other potential biases, these users could be more likely to perceive the benefits as flowing to themselves. Second, the users weren’t asked directly about many of the derived variables here, so our inferences on occupation, career stage, and other variables from contextual clues could be wrong. Relatedly, because the survey is open-ended, our measures are based on what respondents happen to mention; these findings should be confirmed in structured surveys that ask about these topics directly.

Still, the interviews surface real insights about people’s feelings around the economics of AI, showing how qualitative data can surface quantitative hypotheses. And the large share of economic-related concerns is a strong signal in itself.

## Citation

```
@online{massenkoff2026interviewer,
author = {Maxim Massenkoff and Saffron Huang},
title = {What 81,000 people told us about the economics of AI},
date = {2026-04-22},
year = {2026},
url = {anthropic.com/research/81k-economics},

}
```

## Acknowledgements

We thank the 80,508 Claude users who shared their stories.

Maxim Massenkoff led the analysis and wrote the blog post. Saffron Huang led the interview project and provided guidance throughout.

Zoe Hitzig and Eva Lyubich provided critical feedback and methodological guidance. Keir Bradwell and Rebecca Hiscott gave editorial support. Hanah Ho and Kim Withee contributed to design. Grace Yun, AJ Alt, and Thomas Millar implemented Anthropic Interviewer within Claude.ai. Chelsea Larsson, Jane Leibrock, and Matt Gallivan contributed to survey and experience design. Theodore Sumers contributed to the data processing and clustering infrastructure. Peter McCrory, Deep Ganguli, and Jack Clark provided critical feedback, direction and organizational support.

Additionally, we thank Miriam Chaum, Ankur Rathi, Santi Ruiz, and David Saunders for their discussion, feedback, and support.

¹ We inferred people’s occupations using the first question in the survey (“What’s the last thing you used an AI chatbot for?”) or indications given in other responses.

² This came from various indications in the written responses. For example, several users mentioned using Claude for homework, which put them in the early-career group. And many referred to running their own businesses and being involved in hiring decisions, which put them in the senior group.

³ The scale is not centered because most people say positive things about productivity, yielding almost entirely 6s and 7s on the original Likert scale. The scale we use here ran from 1 = less productive, 2 = no change, 3 = slightly more productive, 4 = moderately more productive, 5 = substantially more productive, 6 = much more productive, to 7 = transformatively more productive—AI has fundamentally changed what or how much they can produce.

⁴ Removing these “solopreneurs” still leaves management tied with computer and math occupations for showing the highest productivity benefit.

⁵ A major caveat, however, is that this survey went out to people with personal Claude accounts. A more representative picture would also include enterprise users, who may be more likely to say the value accrues to their employers.

## Appendix

See [“What 81,000 people want from AI”](../../../company/features/81k-interviews.md) and its accompanying [appendix](../81k-interviews-appendix.md) for more details on the sample, survey methodology, and limitations. This study uses the same data, but adds additional variables using Claude-powered classifiers.

Throughout, we inferred people’s jobs from their responses, although we instructed Claude to leave this missing if it was unclear, which was the case for 61% of respondents. The remaining 39% have occupation labels. For about 11% of all respondents, an occupation was explicitly mentioned:

“At work, I’m a teacher.”

“I am an Android software engineer…”

“As a journalist…”

For the remaining 28%, we inferred occupation from other clues in the responses. For example, one respondent who was labeled a physician reported that they wanted AI to improve “my interactions with patients.” Some of these inferences will be wrong. As a robustness check, we confirmed that we got the same qualitative results as in Figures 1 and 3 when we use only the 11% who had explicitly reported their line of work in their response.

## Prompt examples

To measure the nature of productivity gains, we used the following prompt along with each individual interview transcript:

```
 The content above is the full transcript of a research interview about AI.
 The lines marked “User:” are the respondent’s own words.

 Along which dimension does this respondent say AI improves their work?
 If they mention several, pick the one they lean on most. If they claim no
 productivity gain at all, use not_discussed.
- speed: faster at what they already do — saves time, quicker turnaround
- quality: better output — fewer errors, higher polish, more thorough
- scope: doing things they COULDN’T do before — new capabilities, tasks
 that were previously out of reach
- cost: replacing a paid input — not hiring someone, dropping a vendor,
 avoiding an expense
- not_discussed: no productivity gain described

 Return exactly one label, lowercase, with no other text.
```

We used the prompt below to infer career stage:

```
 The content above is the full transcript of a research interview about AI.
 The lines marked “User:” are the respondent’s own words.

 What career stage is the respondent at? Use any signal you can find — job
 title, years of experience they mention, whether they manage people, how
 they describe their role.

- student_or_entry: student, intern, very first job, or just entering the workforce
- junior: early-career, roughly under three years in
- mid: mid-career individual contributor — experienced, not managing
- senior_or_lead: senior individual contributor, tech lead, team lead, or similar
- executive: founder, C-level, VP, director, or runs their own business
- unclear: not enough signal to place them

 Return exactly one label, lowercase, with no other text.
```
