---
title: "Claude Opus"
source_url: https://www.anthropic.com/claude/opus
description: "Hybrid reasoning model built for serious coding and AI agents, featuring a 1M context window."
updated: 2026-06-09
---

# Claude Opus

**Claude Opus 5.6**

Hybrid reasoning model built for serious coding and AI agents, featuring a 1M context window

## Announcements

- NEW Dec 21, 2026

  ### [Claude Opus 5.6](../../news/2026/claude-opus-5-6-and-sonnet-5-6.md)

  A more thorough Opus for complex coding and professional work, with a jump in vision for engineering, 3D, and video.

- Sep 22, 2026

  ### [Claude Opus 5.5](../../news/2026/claude-opus-5-5.md)

  We’re introducing Claude Opus 5.5. It performs at the level of Claude Fable 5.1 on most work and costs 40% less to run than Opus 5.

- Jul 24, 2026

  ### [Claude Opus 5](../../news/2026/claude-opus-5.md)

  A step-change improvement for the Opus tier: stronger coding, more capable agents, and sharper professional work.

- May 28, 2026

  ### [Claude Opus 4.8](../../news/2026/claude-opus-4-8.md)

  Stronger across coding, agentic tasks, and professional work, Opus 4.8 has the consistency and autonomy to keep working on long-running tasks.

- Apr 16, 2026

  ### [Claude Opus 4.7](../../news/2026/claude-opus-4-7.md)

  Claude Opus 4.7 brings stronger performance across coding, vision, and complex multi-step tasks. It’s more thorough and consistent on difficult work, with better results across professional knowledge work.

- Feb 5, 2026

  ### [Claude Opus 4.6](../../news/2026/claude-opus-4-6.md)

  Claude Opus 4.6 is our most capable model to date. Building on the intelligence of Opus 4.5, it brings new levels of reliability and precision to coding, agents, and enterprise workflows.

## Availability and pricing

Claude Opus 5.6 is our most intelligent Opus model yet, powering long-running work while delivering improvements in coding, professional work, and vision.

For business users and consumers who want to collaborate with a powerful model on complex tasks, Opus 5.6 is available on Claude for Pro, Max, Ultra, and Team users, and for Enterprise users whose organization has it turned on.

For developers interested in building AI solutions that demand strong intelligence, Opus 5.6 is available on the Claude Platform natively, and in Amazon Web Services, Google Cloud, and Microsoft Foundry. Opus 5.6 costs $4 per million input tokens and $20 per million output tokens, the same as Opus 5.5. [Cache reads](../../api-guides/build-with-claude/prompt-caching.md) cost $0.20 per million tokens. To learn more, check out our [pricing page](../../product/pricing.md#api). To get started, use `claude-opus-5-6` via the [Claude API](../../api-guides/models/overview.md).

Fast mode for Opus 5.6 is available on Claude models on Google Cloud (Anthropic managed and Google managed), and is coming soon to the Claude Platform. It runs at up to 2.5x speed and costs $8 per million input tokens and $40 per million output tokens.

For workloads that need to run in the US, US-only inference is available at 1.1x pricing for input and output tokens. [Learn more](../../api-guides/manage-claude/data-residency.md).

## Use cases

Claude Opus 5.6 is our go-to model for complex everyday work, handling long-running projects across large codebases and sets of files. With a jump in vision and spatial awareness, it’s also our strongest Opus model for physical simulations and engineering, 3D development, animated explainers, and video creation. Key use cases include:

### Agentic coding

Opus 5.6 is a step up from Opus 5.5 on complex engineering work, from auditing large codebases to tracing outages to their root cause. It can rethink designs, build intuitive user experiences, and simplify code, and can work for hours with little steering.

### Knowledge work

Opus 5.6 is strong at document-heavy professional work in fields like finance and law, where it reads more of the source material before it answers than Opus 5.5 did. With improved vision capabilities, it can better understand embedded charts and diagrams, and develop presentations and explainer videos with clearer illustrations and visual engagement.

### 3D development, simulations, and design

Opus 5.6 brings stronger spatial understanding and visual taste to 3D work, such as building interactive simulations and prototypes. It can create 3D experiences from your photos and drive creative explorations when asked. It can also reason about how physical parts fit and work together, which helps it turn drawings and specs into designs it can test in simulation.

### Video creation

Opus 5.6 makes short videos and animated explainers through code. Teams can use it to turn a pull request into a short walkthrough for reviewers, a dataset into an animated briefing, or product docs into training and customer explainers. Because each video is built in code rather than a separate video generation model, teams can easily update a number, label, or scene and render it again.

### Machine learning

Opus 5.6 can help teams build and train traditional machine learning models, like recommendation engines, fraud detection, forecasting, and classification, from preparing data through training and evaluation. In our testing, people have built prototypes for weather forecasting, eye tracking, and image classification.

### Computer use

Opus 5.6 can work through websites and desktop apps by reading the screen and using the mouse and keyboard. Its stronger spatial understanding helps it handle precise, visual steps, so it can take on multi-step tasks that need a graphical interface.

## Benchmarks

Claude Opus 5.6 delivers the intelligence and reliability to be your daily driver for complex coding and knowledge work.

|  | Opus 5.6 | Opus 5.5 | Fable 5.2 | GPT-6.3 Astra | Gemini 4 Neon |
| --- | --- | --- | --- | --- | --- |
| Agentic coding: FrontierCode 2.0 Main | 57.6% Xhigh effort | 47.3% | 50.2% Xhigh effort | 44.1% | 46.2% High effort |
| Agentic coding: Terminal-Bench 4.1 | 73.0% | 69.2% | 68.0% | 67.3% | 65.2% |
| Agentic scientific research: Terminal-Bench-Science 0.1 | 79.3% | 58.7% | 74.6% | 78.9% | 70.5% |
| Legal work: Harvey LAB 2.0 (Elo) | 2219 | 2031 | 2132 | 1996 | 1719 |
| General intelligence: AA Intelligence Index v5.1 | 65 | 55 | 62 | 61 | 59 |
| Business workflows: AutomationBench 1.5 | 63.0% | 27.0% | 45.0% | 45.0% | 71.0% |
| Healthcare: HealthBench Professional (AA, raw) | 76.7% | 71.4% | 71.1% | 72.0% | 75.1% |
| Visual reasoning: BenchCAD 2.1 (with tools) | 91.4% | 65.3% | 83.5% | — | — |
| Robotics: RoboDojo Sim<sup>†</sup> | 82.2% | 39.4% | 64.9% | 75.5% | 44.2% |
| Cybersecurity: CVE Rediscovery<sup>‡</sup> | 91.2% | 81.2% | 91.0% Claude Mythos 5.2 | — | — |
| Computational materials science: Internal benchmark | 56.6 | 46.3 | 54.1 | — | — |

Unless otherwise noted, scores are at each model’s highest effort setting where reported. For more information, see the system card. <sup>†</sup> **RoboDojo Sim:** All scores are from our own runs. See the system card for methodology and setup differences. <sup>‡</sup> **CVE Rediscovery:** An internal evaluation run with cyber and bio safeguards off.

## Trust and safety

Extensive testing and evaluation is designed to help ensure the release of Opus 5.6 meets Anthropic’s standards for safety, security, and reliability. The accompanying [system card](../../papers/system-cards/opus-5-6-sonnet-5-6.md) covers safety results in depth.

## Safeguards

Claude Opus 5.6 builds on the safeguards in Opus 5.5, with expanded coverage for biology, cryptography, and large language model pretraining research. If a safeguard flags a request, Claude may fall back to a previous Opus model to respond. [Learn more](../../api-guides/build-with-claude/refusals-and-fallback.md) about how the fallback experience works. We also enforce our [Usage Policy](../legal/usage-policy.md) on visuals Claude makes through code in our own products.

We start with broader safeguards as our models become more capable, so some work will be affected, including some biology research and most research in cryptography, number theory, complexity theory, and quantum algorithms. We expect to refine these safeguards as we learn more. Teams doing [cybersecurity](../../news/2026/cyber-verification-program.md) or [life sciences](../../news/2026/life-sciences-verification-program.md) work can apply to our verification programs for adjusted safeguards, though cryptography safeguards still apply.

## Data retention

Opus 5.6 is available with Zero Data Retention (ZDR) for enterprise customers on the Claude Platform or through cloud platforms that have a relationship with Anthropic or our partners.

For self-serve Claude Platform customers, Opus 5.6 is available with data retention. Data is stored for 30 days by Anthropic or your cloud provider. It is then deleted, except in [limited cases](../../help/team-security/data-retention-practices-covered-models.md). Companies that do not currently have an account team can apply for ZDR through our [Verification Portal](https://portal.anthropic.com/programs/efs-application).

## Hear from our customers

> “We gave Claude Opus 5.6 a clinical trial budgeting task where the reimbursement policy left room for interpretation. It led with the expected estimate, then showed how a different reading of the policy would change the total. On drafting reports from data it scored 90.6% in our evaluations, compared with 86.9% for Opus 5.5.”
>
> — Yashodha Bhavnani, VP of AI Products, Box

> “For UI design, I’d pick Claude Opus 5.6 over Opus 5.5 10 times out of 10. It uses spacing more effectively, and its designs feel noticeably more user-aware. The graphics and illustrations are cleaner, and it avoids many of the AI tells that afflicted previous generations. Opus 5.6 requires much less steering to produce something I’d be happy to put in front of clients.”
>
> — Jon Nass, Forward Deployed Product Manager, Ode

> “A clear win we’re seeing with Claude Opus 5.6 is more production-ready CAD, and fewer designs that look right in a picture but that an architect can’t use. Our internal team of architects compared the same stadium from four models in a blind comparison and picked the one from Opus 5.6. On checking construction drawings for errors, it finds 36% of known issues, against 19% for Opus 5.5.”
>
> — Randy Haddad, Member of Technical Staff, SketchPro

> “I replayed nine past production investigations with Claude Opus 5.6, debugging and root-cause analysis across our purchase-flow systems. Each run was blind. At Medium effort it beat Opus 5.5 on all nine cases, with about a third of the false or unsupported claims. Every false claim in an investigation costs an engineer time on the wrong lead. It never contradicted a core finding.”
>
> — Igor Slutskii, Director of Engineering, Klarna

> “One of our tasks is to build a complete WebAssembly runtime from scratch. Every other model we’ve tried has capped out at around a 200x speedup. Claude Opus 5.6 did a full assembler JIT and got it up to 2,000x. It also kept its momentum for 24 hours from a single prompt on high-end creative work.”
>
> — Sean Ward, Co-Founder and CEO, iGent

> “An example of a long, multi-step task we’d give Claude Opus 5.6 is a credit committee review. In one of our eval tasks, from a one-line prompt, Opus 5.6 read a loan’s full amendment chain, including an amendment filed only as an exhibit. It caught where the company’s filings disagreed with the credit agreement, details Opus 5.5 missed.”
>
> — Joseph Renner, Applied Research, Hebbia

> “We ran a bunch of our PCB design examples through Claude Opus 5.6, and I think it would become our default model across the board pretty easily. The capability ceiling has definitely moved up, especially on layout and routing tasks. For anything higher complexity, this is a huge win.”
>
> — Lenny Khazan, CTO, Diode

> “In early testing in Unity, Claude Opus 5.6 built beautiful interactive 3D worlds with more cohesion than we’ve seen from Opus 5.5. With it, I created an immersive real-time demo of our Montreal office and its surroundings. The buildings’ interiors match their exteriors nearly down to the last brick. It cross-referenced multiple data sources and iterated until the result matched the goal, designing optimized code systems robust enough to carry that complexity.”
>
> — Maxime Plantady, Principal AI Engineer, Unity

> “We ran 50 finance questions through SuperAnalyst with Claude Opus 5.6. It read 2.6 times as many documents as Opus 5.5 and found more recent sources, with about half the model calls. In finance a minor miss in a filing can mean a major miss in the outcome. It’s an improvement to Opus 5.5, and we should ship it.”
>
> — Daniel Campos, Distinguished Engineer, AlphaSense

> “We tested Claude Opus 5.6 on finding vulnerabilities with source code access. In the same amount of time, it was able to find a lot more of the vulnerabilities we knew existed in those repositories. Opus 5.5 found 46% of them, and Opus 5.6 found 75.4%. It reports more false positives, but we have good verification flows for that. For our customers, this means fewer unpatched vulnerabilities stay in their production systems.”
>
> — Dvir Lazar, Co-Founder and CTO, Wakefield

> “In our testing, Claude Opus 5.6 ranked attack paths more accurately than Opus 5.5, in just 6–9 turns versus 16–24. It gathered all the data it needed up front, picked a method and carried it out, the way a line cook works through a ticket. That can accelerate remediation of the exposures that matter most.”
>
> — Robert Huber, Chief Information and Security Officer, Tenable

## Frequently asked questions

### When should I use Claude Opus 5.6?

We offer Claude models across the capability-cost-speed curve. We recommend Opus 5.6 as your daily driver for complex coding and knowledge work, particularly long-running projects and document-heavy analysis. For your most ambitious technical work, we recommend Claude Fable 5.2. For well-scoped or higher-volume everyday tasks, Claude Sonnet 5.6 is a good fit.

### How much does it cost to use Claude Opus 5.6?

Pricing depends on how you want to use Opus 5.6. To learn more, check out our [pricing page](../../product/pricing.md#api).
