---
title: "How Doppel is building phishing defenses that repair themselves with Claude"
source_url: https://claude.com/customers/doppel
description: "Doppel cut legitimate emails flagged as malicious by about 68%. Read the case study to see how they build on the Claude Platform."
updated: 2026-12-15
---

# How Doppel is building phishing defenses that repair themselves with Claude

- **Industry:** Software
- **Company size:** Small
- **Product:** Claude Agent SDK
- **Location:** North America
- **Within hours** to create and test a detection fix, down from days, weeks or months
- **About 68% fewer** legitimate emails flagged as malicious, with no dip in malicious recall

Doppel is a unified platform that stops phishing and other social engineering attacks aimed at people and, increasingly, the AI agents acting on their behalf. More than 300 customers, including dozens of the Fortune 500, rely on Doppel. They are enterprise security teams led by CISOs in financial services, healthcare, defense, tech, retail and more, and they count on Doppel to catch fake login pages, cloned executive voices and convincing emails from “IT” across every channel an attacker might use. Because attackers now use AI to launch new campaigns in minutes, Doppel needs its defenses to improve just as quickly without letting accuracy slip. Using Claude models, Doppel’s harness handles the most demanding part of that work, diagnosing detection failures and proposing fixes, and Doppel’s engineers build with Claude every day.

## With Claude, Doppel:

- Creates and tests detection fixes within hours of a miss, down from days, weeks or months
- Raised accuracy on its sealed holdout set from about 90% to 97%, as of December 2026
- Cut legitimate emails flagged as malicious by about 68%, with no dip in malicious recall
- Mapped a dozen targeted phishing lures from a single URL that no scanner had flagged
- Found about three times as many distinct domains with Opus in a deep-pivoting test, at about 30% lower cost per domain
- Re-tests its model choices against its evals within a day of each new release

## The challenge

### Detection has to change as fast as attackers do

Before Doppel, security teams fought social engineering with tools that didn’t talk to each other. Email filters caught some messages, analysts investigated what got through, and impersonation campaigns spanning domains and social accounts were taken down one at a time, sometimes over weeks. Teams could see individual threats but rarely the campaign behind them.

AI has raised the pace. Attackers can now create phishing pages, lookalike domains and voice clones in minutes and run them across email, SMS, phone and social media at once. “A defense that depends on someone investigating each miss and patching detection weeks later can’t keep up with that,” says Rahul Madduluri, Co-founder and CTO, Doppel. “Our systems need to evolve at the rate attackers do.”

To keep pace, Doppel built a self-healing system that learns from real-world email threats. Claude helps identify the pattern behind an attack and suggests changes that help Doppel detect similar threats in the future.

## The solution

### Claude assists with the step where judgment matters most

Doppel picks models by testing them. For each main workload, its Applied Cyber team of red-team and blue-team specialists keeps a golden dataset of labeled examples, plus a sealed holdout set that models are never tuned against. For high-volume work such as alert triage, the team sets an accuracy bar first, then picks the model with the best cost-performance tradeoff. The most capable models go to the hardest problems. When a new model ships, an automated suite runs it against the golden datasets and holdout set and compares its accuracy and cost with the current model, usually within a day. The machine learning engineer who owns that problem area makes the call on whether to switch.

In a self-healing system, the highest bar for accuracy is diagnosis. The same request to share a document could be routine collaboration or an impersonation attempt, and whatever the model decides gets distilled into the rest of the pipeline. Diagnosis is the step where a wrong call costs the most: the model has to read a miss and the classifier’s reasoning, then work out the general principle behind it instead of writing a rule around that one email.

An early test showed the kind of reasoning Doppel needed. In June, the team ran its investigation agent, then on Claude Sonnet, against a suspicious subdomain that every scanner read as an error page and that had zero detections. The agent tried a fabricated subdomain, saw that it resolved to the same IP address and identified that the attacker was using wildcard DNS to create a separate lure for each victim. It also flagged that the “410 Gone” error page was still loading content, which made it a decoy. From that one URL, the agent mapped a dozen lures aimed at employees of specific companies and identified the single abuse report that would take them all down.

Doppel ran its self-healing loop on Claude Opus and moved it to Claude Fable in November. “Claude is a strong fit for the work that requires deep reasoning and cybersecurity judgment,” says Victor Luo, Machine Learning Engineer, Doppel. “In the self-healing loop, that means understanding why a detection failed and turning that insight into an improvement that works.”

### Claude at work across Doppel

#### A detection pipeline that improves itself

Every email passes through a funnel. Fast machine learning models screen it first, and suspicious messages get deeper analysis from a small LLM that looks at the content, the sender’s behavior and authentication, links and attachments, and attacker infrastructure mapped in Doppel’s Threat Graph. Each email gets a verdict of malicious, spam, graymail or benign, with a plain-language explanation. When an email is malicious, Doppel traces the sender domains and links to their source. Where authorized, Doppel can request takedowns of related infrastructure.

The self-healing loop starts from outside signals, such as a customer correcting a verdict, an analyst reclassifying an alert or a new threat vector. Claude triages each signal to decide whether the gap is in how Doppel understands email threats or in the pipeline itself. For gaps in understanding, Claude diagnoses the miss and proposes a detection change, and a separate Claude validator checks that the change generalizes beyond the example. Changes that hold up against the evals go to a person for final sign-off, and the improvement carries through to Doppel’s faster models.

Doppel has strict guardrails. The loop can change detection logic but not the evals it is graded against, and the model that proposes a change is never the one that approves it. A change that only fits the examples it was shown appears as a regression on the sealed holdout, which the system doesn’t see. Doppel built a system that identifies noisy evaluation cases, gives them extra scrutiny and caches judgments at the case level, which gives it the statistical significance of multiple evaluation runs at a fraction of the cost.

In one case, routine Google Workspace notifications were being flagged as malicious across customer mailboxes because the classifier leaned too heavily on a mismatch between the sender and the name in the signature. The loop proposed a change to the rubric, checked that it generalized and scored it against the evals. Within hours of the initial miss, the patch was ready, with no action required from the customer.

#### Investigations that build on each other

Doppel’s investigation agent goes deeper than a standard scan to see what a suspicious site is really doing, then pivots on anything unique to the threat actor, such as a phone number, a phishing kit or a dedicated server, to find related sites and infrastructure. What it confirms goes back to the Doppel Threat Graph, so the next investigation starts with more of the actor’s infrastructure already mapped.

Doppel weighs model cost by results. In a deep-pivoting test from October 5 to 14, 2026, the team ran Claude Opus and Claude Sonnet on the same stream of alerts. Each Opus run cost about twice as much but found about three times as many distinct domains, so each domain it found cost about 30% less. The more capable model was the cheaper one per result, which is why Doppel looks at cost per task completed, not cost per token.

#### Building with Claude every day

Doppel’s engineers code with agents daily, many using Claude Fable for planning and Claude Opus for execution, and they use Claude for code review and code security. Some of Doppel’s agents are built on the Claude Agent SDK. Beyond engineering, everyone at Doppel has access to Claude, and every team uses it in some way. Sales uses it to turn a narrative into a technical document and to red-team an argument before it reaches a customer, marketing uses it to find keyword and content gaps in SEO data, and it answers product support questions in Slack.

#### Customer data stays protected

Before a real case goes into an eval or training set, a redaction step strips the recipient and other personal details, and emails that touch sensitive categories such as health information or anything about children are dropped. Doppel’s customer agreement bars any third-party AI provider from training on customer data, and Doppel’s agreements with those providers also prohibit this use. Doppel holds SOC 2 Type II and ISO 27001, 27701 and 42001 certifications.

> “Claude is a strong fit for the work that requires deep reasoning and cybersecurity judgment,”
>
> — Victor Luo, Machine Learning Engineer, Doppel

## The outcome

### Fixes in hours, and more time for judgment

A detection fix can now be created and tested within hours, where it once took days, weeks or months, and fixes reach production in daily releases. As of December 2026, accuracy on Doppel’s sealed holdout had risen from about 90% to 97% in the last month, and benign email flagged as malicious had fallen by about 68%, with no dip in malicious recall. Most proposals never reach a person, because the validator and the evals filter them first, and a human reviews only the best candidate from each run.

Across the platform, alerts are triaged without an analyst. As of mid-November 2026, false-positive takedowns stay under 0.1% of the alerts Doppel acts on. Among confirmed mitigations, the median time from request to mitigation was under 30 minutes. Nearly all paid-ad takedown requests and a little over half of domain and social media requests are filed automatically.

That efficiency frees Doppel’s analysts for work that needs human judgment. Instead of moving alerts through queues, they label the hard cases that become evals, run investigations and red-team exercises, and write threat intelligence reports for customers. A report that took two to four days by hand now takes hours, because AI agents, including ones built on Claude, handle the evidence gathering and synthesis. Engineers spend less time firefighting and more time on new products. “Instead of patching one miss at a time, they’re building the systems that patch themselves,” says Natasha Mohanty, SVP of Engineering, Doppel.

Currently, a person still reviews, validates and deploys each fix, and Doppel is exploring related uses for this workflow. Doppel is building the same self-healing approach into the rest of its products as it expands its platform to protect agents and people.

“We’ve learned it’s important to invest in how much we measure performance as much as the agent itself. Building evaluations early, making sure they reflect real customer value, and making sure there is a feedback loop from the real world is important. This foundation provides the confidence to move faster as the models get better.” says Davis Craig, Head of Applied Cyber, Doppel

> “We’ve learned it’s important to invest in how much we measure performance as much as the agent itself. Building evaluations early, making sure they reflect real customer value, and making sure there is a feedback loop from the real world is important. This foundation provides the confidence to move faster as the models get better.”
>
> — Davis Craig, Head of Applied Cyber, Doppel
