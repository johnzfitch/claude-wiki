---
title: "Introducing Claude Opus 5.6 and Claude Sonnet 5.6 \\ Anthropic"
source_url: "https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6"
category: "15-Claude-AI-Features"
fetched_at: "2026-12-24T06:24:59Z"
tags: ["claude-ai"]
---

# Claude Opus 5.6 and Claude Sonnet 5.6

Skip intro

Scroll down

### 01Introduction

- [01Introduction](#introduction)
- [02Benchmarks](#benchmarks)
- [03Working with the models](#working-with-the-models)
- [04Safety](#safety)
- [05Availability](#availability)

Published  
Dec 21, 2026

[Announcements](../19-Reference/announcements.md)

Topics  
[Claude Opus](https://www.anthropic.com/search?topic=claude-opus)[Claude Sonnet](https://www.anthropic.com/search?topic=claude-sonnet)

We’re launching Opus 5.6 and Sonnet 5.6: two much more intelligent models for coding, analysis, and design, with strong safeguards in high-risk areas.

Claude Opus 5.6 is a substantial improvement on Claude Opus 5.5 and is available at the same price. It’s more conscientious than Opus 5.5, reading sources deeply and doing more to check its work. It shows particular improvements in vision and spatial awareness, making it much better than Opus 5.5 at building simulations and visualizations, assisting in front-end web work, reading dense charts and documents, producing 3D models, and creating its own images and videos.

Claude Sonnet 5.6 also shows greatly improved intelligence compared with Claude Sonnet 5.5 and is priced the same per token. It’s more dependable on high-volume work. In everyday conversation, early testers have found its responses clearer and easier to read than those of Sonnet 5.5. We’ve made it the new default model on our Free plan on [claude.ai](https://claude.ai), bringing near-frontier intelligence to all Claude accounts.

Both models are rolling out in [Claude Duet](product-claude-duet.md), our proactive agent for everyday work, and their improved spatial skills contribute to [Claude 3D Builds](https://claude.com/resources/articles/claude-3d-builds), a new type of artifact where Claude can easily create and refine 3D models from user instructions.

For the holidays, we’re increasing usage limits up to 2x for customers on eligible paid plans from December 21 to January 3. See the Availability section for more details.

We have implemented a series of strong safeguards for Opus 5.6 and Sonnet 5.6 to prevent misuse in areas that present the highest risk (and we held back the general release of Opus 5.6 to strengthen some of these protections in light of its capabilities). These safeguards cover biology, cybersecurity, a narrow slice of AI research (LLM pretraining, not everyday coding or machine learning), and cryptography; in most cases, the safeguards will redirect certain requests to an earlier model. At present, the safeguards are conservative, and we know they might prevent some users from doing valuable work. We would rather start too strict, and narrow the safeguards as we reduce false positives over time, than risk harm from our models being misused.

In our automated behavioral audit, Opus 5.6 and Sonnet 5.6 matched or improved on our recent models on most measures of misaligned behavior. Our full range of prerelease safety and alignment tests is reported in the [Claude Opus 5.6 and Claude Sonnet 5.6 System Card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card). In addition, we have [updated Claude’s constitution](../19-Reference/updating-claudes-constitution.md), the document that describes our vision for the models’ behavior.

## Benchmarks

The table below shows how Claude Opus 5.6 and Claude Sonnet 5.6 compare with their predecessors and with other models in the industry:

Latest

Opus 5.6

Sonnet 5.6

LatestOpus 5.6Sonnet 5.6

The graphs below plot capability against cost per task. At default effort, Opus 5.6 outperforms Opus 5.5 at a similar or lower cost per task. Sonnet 5.6 also provides substantially better results than Sonnet 5.5. To be more thorough in its coding work, it pulls more tools into its context and costs around 10% more at default levels in Claude Code. For cost-sensitive use cases, setting Sonnet 5.6’s effort level to Low reduces costs while still producing stronger results than Sonnet 5.5.

FrontierCode 2.0

Artificial Analysis Intelligence Index v5.1

Computational materials science

FrontierCode 2.0Artificial Analysis Intelligence Index v5.1Computational materials science

## Working with Opus 5.6 and Sonnet 5.6

We and our early testers ran a variety of tests on the two models to see what the improvements on the above benchmarks mean in practice. We describe a few of them below.

### Complex work with Opus 5.6

We asked Opus 5.6 and Opus 5.5 to build a virtual computer that could run a Linux desktop operating system inside a browser tab—and gave them 10 minutes to do so. Opus 5.5 told us the time limit wasn’t long enough and didn’t complete the task. By contrast, Opus 5.6 managed to build a working (if slow) virtual computer in three out of five attempts. When we increased the time limit to 12 hours, both models succeeded, but Opus 5.6’s virtual computer started up in 35 seconds, compared with two minutes in the case of Opus 5.5.

To compare their physical engineering skills, we asked Opus 5.6 and Opus 5.5 to design a circuit board that doubled as an electric motor (see the video below). Working from our drawings, rules, and feedback, each model had to choose the parts, design the circuit, and lay out the board—and then adapt when we changed our mind and asked for different specifications. Opus 5.6’s board passed all of our checks in three of five attempts (missing only one check in the other two); Opus 5.5’s board was missing crucial connections and never passed all the checks.

Opus 5.5

Opus 5.6

Opus 5.5

Opus 5.6

Opus 5.6 and Opus 5.5 each design a circuit board that doubles as a motor, then rework it to fit new specs. The video is sped up; it shows the middle-scoring run of each model’s five attempts, at their highest effort setting. The boards are simulated and were not built in reality. The messages after the first one were written for the video, and the design reviews were automated.

For customers in our [Cyber Verification Program](../19-Reference/cyber-verification-program.md), Opus 5.6 is also better at practical cybersecurity tasks. They found that it was on par with, or even stronger than, Claude Mythos 5.2 when it came to finding software vulnerabilities. In some cases, it even found new bugs in code that Claude Mythos 5.2 had already checked.

### Vision and design

Today’s models show particular improvements in vision and spatial awareness. These skills also apply to computer use, where Claude uses a mouse cursor and keyboard similarly to a human user.^([^1]) The comparisons below show how the performance of Opus 5.6 compares with that of its predecessor, Opus 5.5, on two tasks where models had to use a computer (as opposed to code) to complete a jigsaw puzzle and to design a 3D animation:

Solving a jigsaw puzzle

Animating a bridge in 3D

Solving a jigsaw puzzleAnimating a bridge in 3D

Opus 5.5

Opus 5.6

Opus 5.5

Opus 5.6

Opus 5.6 and Opus 5.5 were asked to solve the same jigsaw puzzle with the same time limit (and without seeing the guide image) by using a computer to point, click, and adjust the pieces. Opus 5.6 finished in all five runs in 13–17 minutes; Opus 5.5 did not finish any. These sped-up videos show each model’s middle run.

Opus 5.6 and Opus 5.5 were tasked with building a scene showing the Golden Gate Bridge from dawn to night in the 3D software Blender, using only mouse and keyboard (and not coding tools). We’ve sped up the portion where Claude builds the video.

Opus 5.6 also shows an impressive capacity to make images and videos of its own. It is not an image or video model—that is, it was not trained specifically to produce images or video and does not do so directly. It does so by writing software. See below for a small selection of the panoply of images, animations, web pages, and videos that Opus 5.6 created during prerelease testing:

Redwood

Syrup

Slow motion

Garden planner

Bakery

Whiteboard to app

UI animations

01/07

RedwoodSyrupSlow motionGarden plannerBakeryWhiteboard to appUI animations

### Everyday work with Sonnet 5.6

For everyday work that doesn’t require Opus 5.6’s level of intelligence, Sonnet 5.6 costs half as much per token on our API.

Early testers have been impressed with Sonnet 5.6’s accuracy on repetitive tasks like checking inboxes or spreadsheets. In one evaluation, an external tester had it audit 540 pages of company documents, where it found 94% of planted errors, compared with just 65% for Sonnet 5.5. In a test of our own, we gave Sonnet 5.6 and Sonnet 5.5 a mock slide deck from a fictional investment bank, marked up with red-pen corrections, including arrows pointing to desired edits. The models were asked to make the changes they saw on the screen. Sonnet 5.6 got all 1,048 edits correct; Sonnet 5.5 missed 44 of them, often because it put a row or bullet in the wrong place.

In the demonstration below, Sonnet 5.6 spots design bugs—places where an app doesn’t match its intended design, like buttons that aren’t quite the right shape or color—and corrects the underlying code. In our testing, Sonnet 5.6 fixed 34% more design bugs than Sonnet 5.5.

### Reports from early testers

Here’s what some testers told us about Opus 5.6 and Sonnet 5.6:

Klarna

Town

Stripe

Unity

Ramp

Box

Wakefield

SketchPro

GitLab

Tenable

JetBrains

Cosmon

HubSpot

iGent

Mozilla

Hebbia

Carvana

Quantium

AlphaSense

Ode

Legora

Factory

Samaya

Diode

Rogo

01/25

KlarnaTownStripeUnityRampBoxWakefieldSketchProGitLabTenableJetBrainsCosmonHubSpotiGentMozillaHebbiaCarvanaQuantiumAlphaSenseOdeLegoraFactorySamayaDiodeRogo

> I replayed nine past production investigations with Claude Opus 5.6, debugging and root-cause analysis across our purchase-flow systems. Each run was blind. At Medium effort it beat Opus 5.5 on all nine cases, with about a third of the false or unsupported claims. Every false claim in an investigation costs an engineer time on the wrong lead. It never contradicted a core finding.

Igor Slutskii

Director of Engineering

> Claude Sonnet 5.6 was more persistent than Sonnet 5.5 about checking context before acting. In one test, a user asked Town’s assistant to email their doctor about an inhaler refill. Sonnet 5.6 didn’t stop at an old thread with the doctor. It found another email saying the doctor had left the practice and wrote to the new provider.

Daniel Sternberg

Head of AI

> I’ve been running Claude Opus 5.6 nonstop in Claude Code, and it’s nailing hard, intricate problems. While working on Harbor, our internal prototyping tool, it reworked how prototypes compile, bundle, and cache code, so they no longer download everything up front. In testing, a prototype’s first load dropped from 4.5 seconds to 1.3, and repeat visits from about 5 MB to under 0.1 MB. I can’t wait to make it available to every Stripe who builds in Harbor.

Cristian Rivera

Staff Software Engineer

> In early testing in Unity, Claude Opus 5.6 built beautiful interactive 3D worlds with more cohesion than we’ve seen from Opus 5.5. With it, I created an immersive real-time demo of our Montreal office and its surroundings. The buildings’ interiors match their exteriors nearly down to the last brick. It cross-referenced multiple data sources and iterated until the result matched the goal, designing optimized code systems robust enough to carry that complexity.

Maxime Plantady

Principal AI Engineer

> Claude Sonnet 5.6 is the first Sonnet model I’ve found usable as a daily driver. For most one-off tasks, like invoking an agent from Slack to answer a question, it’s what I’d use. It’s much better than Sonnet 5.5. I asked for a visualization of a feature at one point and was very surprised at how well done that was.

John Ruelas

Staff Software Engineer

> We gave Claude Opus 5.6 a clinical trial budgeting task where the reimbursement policy left room for interpretation. It led with the expected estimate, then showed how a different reading of the policy would change the total. On drafting reports from data, it scored 90.6% in our evaluations, compared with 86.9% for Opus 5.5.

Yashodha Bhavnani

VP of AI Products

> We tested Claude Opus 5.6 on finding vulnerabilities with source code access. In the same amount of time, it was able to find a lot more of the vulnerabilities we knew existed in those repositories. Opus 5.5 found 46% of them, and Opus 5.6 found 75.4%. It reports more false positives, but we have good verification flows for that. For our customers, this means fewer unpatched vulnerabilities stay in their production systems.

Dvir Lazar

Co-Founder and CTO

> A clear win we’re seeing with Claude Opus 5.6 is more production-ready CAD, and fewer designs that look right in a picture but that an architect can’t use. Our internal team of architects compared the same stadium from four models in a blind comparison and picked the one from Opus 5.6. On checking construction drawings for errors, it finds 36% of known issues, against 19% for Opus 5.5.

Randy Haddad

Member of Technical Staff

> With Claude Sonnet 5.6, reviewers get more from a merge request before they ever open the diff. Its merge request descriptions give reviewers more to work with, including caveats and explicit asks, and it also follows the requested workflow it’s given. For developers, that means more context up front.

Tan Le

Staff Machine Learning Engineer

> In our testing, Claude Opus 5.6 ranked attack paths more accurately than Opus 5.5, in just 6–9 turns versus 16–24. It gathered all the data it needed up front, picked a method and carried it out, the way a line cook works through a ticket. That can accelerate remediation of the exposures that matter most.

Robert Huber

Chief Information and Security Officer

> Claude Opus 5.6 pushes coding agent intelligence further. It outperforms Opus 5.5, especially on harder tasks. In the IntelliJ IDEA monorepo, it correctly ignored file changes in excluded directories, even deleted ones, by using the IDE’s file index, while Opus 5.5 relied on Bazel’s exclusion list and failed the first regression test. The highest gain is on our internal Q&A benchmark, where it solved 217 of 220 tasks against 192 for Opus 5.5.

Denis Shiryaev

Head of AI, IDE

> We gave Claude Opus 5.6 what a staff mechanical engineer would do. You want a bracket that’s as light as possible, can’t break, and can actually be manufactured with common processes. In one hour, with no human in the loop, it delivered a 484-gram part without violating the strength or manufacturing checks. It’s clearly better than Opus 5.5. An engineer would be very happy, because there’s verifiable proof for why this design will survive the real world.

Noah Weber

CTO

> We’ve been really impressed with Claude Sonnet 5.6, especially the writing. On a market research doc, it stated the problems clearly up front and added useful commentary on what’s working and what isn’t in each example. It also uses more tables, diagrams, and visual separation, which people found easier to digest.

Francesco Signoretti

Senior Engineering Manager

> One of our tasks is to build a complete WebAssembly runtime from scratch. Every other model we’ve tried has capped out at around a 200x speedup. Claude Opus 5.6 did a full assembler JIT and got it up to 2,000x. It also kept its momentum for 24 hours from a single prompt on high-end creative work.

Sean Ward

Co-Founder and CEO

> Claude Opus 5.6 found new security bugs in Firefox code we had already extensively scanned. It’s a very comprehensive model with strong vulnerability detection and patching capabilities, especially on tasks that work across large amounts of context.

Christian Holler

Principal Engineer

> An example of a long, multi-step task we’d give Claude Opus 5.6 is a credit committee review. In one of our eval tasks, from a one-line prompt, Opus 5.6 read a loan’s full amendment chain, including an amendment filed only as an exhibit. It caught where the company’s filings disagreed with the credit agreement, details Opus 5.5 missed.

Joseph Renner

Applied Research

> According to our internal computer vision benchmarks, Claude Sonnet 5.6 is the type of workhorse we look for, with top-tier vision accuracy. For analyzing vehicle photos, it was a clear step up from Sonnet 5.5.

Nathan Danielsen

Senior RnD Engineer

> I gave Claude Opus 5.6 a detailed spec for a data analyst tool I’d built myself the week before, and asked for the whole thing in one go. As it built, it tested its work on different screen sizes and checked what happened when things broke, and its report was candid about what was still missing. I still review everything, but I’m starting from work that’s already been tested, which means I can get a working version in front of a client much earlier.

Charlie Morahan

Lead, Growth Sectors

> We ran 50 finance questions through SuperAnalyst with Claude Opus 5.6. It read 2.6 times as many documents as Opus 5.5 and found more recent sources, with about half the model calls. In finance a minor miss in a filing can mean a major miss in the outcome. It’s an improvement to Opus 5.5, and we should ship it.

Daniel Campos

Distinguished Engineer

> For UI design, I’d pick Claude Opus 5.6 over Opus 5.5 10 times out of 10. It uses spacing more effectively, and its designs feel noticeably more user-aware. The graphics and illustrations are cleaner, and it avoids many of the AI tells that afflicted previous generations. Opus 5.6 requires much less steering to produce something I’d be happy to put in front of clients.

Jon Nass

Forward Deployed Product Manager

> Claude Opus 5.6 is great at the hardest legal work. At Legora, we match each legal task to whichever model wins on our evals. In benchmark testing, the harder the reasoning, the wider its lead over Opus 5.5. In our product, it scores nearly 10% higher on the Legora BAR and reliably passes 50 rubric items its predecessor never cleared.

Jake Lauritzen

CTO

> When I have Droids working through bugs in the backlog in parallel, I’d default to Claude Sonnet 5.6 at medium effort so I’m not burning extra reasoning where it doesn’t pay off. On a mix of code fixes and regression tests, medium got about as much done as high, wrapped up faster, and used ~45% fewer output tokens per run.

Zimu Li

Member of Technical Staff

> Claude Sonnet 5.6 delivers Opus-level research at Sonnet speed. On FrontierFinance, our benchmark of real investor questions, it matches Opus 5.5 and edges it out on cross-company comparisons and multi-period financial data, in about half the time. For the everyday questions analysts ask dozens of times a day, that’s exactly the tradeoff we want.

Thejas Venkatesh

Member of Technical Staff

> We ran a bunch of our PCB design examples through Claude Opus 5.6, and I think it would become our default model across the board pretty easily. The capability ceiling has definitely moved up, especially on layout and routing tasks. For anything higher complexity, this is a huge win.

Lenny Khazan

CTO

> Opus 5.6 just feels more finance-native in its decks. It adds company logos and director headshots, lays out pages logically and fills the slide. Opus 5.5 was already a leader in PowerPoint, but 91% of our blind evals still preferred Opus 5.6. That’s a true testament to the polish finance expects.

Georg Meinhardt

Applied AI

## Safety

Below, we discuss the safeguards we’re launching with Claude Opus 5.6 and Claude Sonnet 5.6, and also what we learned about the models’ behavior in our prerelease safety testing.

Opus 5.6 was also tested by external evaluators, including the UK AI Security Institute, 10a Labs, Frontier Design Group, and METR. Summaries of their findings, along with the full details of our safety testing, are in the [Claude Opus 5.6 and Claude Sonnet 5.6 System Card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card).^([^2])

### Safeguards

To prevent Opus 5.6 and Sonnet 5.6 from being used for harmful purposes, our safety mechanisms block certain categories of activity. In most cases, a classifier (an automated screening system) will redirect a potentially harmful query to a less capable model and notify the user. (This happens automatically in our apps and can be [enabled by developers](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback-reference-fallback-models.md) using our API.) The diagram below summarizes our safeguards for both models, and what they do and do not block; the topics covered by the safeguards are then discussed.

#### Biology

Opus 5.6 has stronger biological research skills than any model we’ve released so far. To prevent misuse in biology, we’ve been applying safeguards to our most capable models since we released Claude Opus 4 in May 2025. In June 2026, to stay ahead of the increasing levels of risk, we added broader safeguards covering many potentially dangerous areas of biological research. This fall, we concluded that the coverage of these safeguards needed to improve even further before we could release Claude Opus 5.6, and we delayed the model’s public deployment until these protections met a higher bar.

Our [Responsible Scaling Policy](https://www.anthropic.com/responsible-scaling-policy) calls for additional safeguards once our models reach certain thresholds of capability. One of them, CB-2, applies when a model without safeguards could provide the scarce expertise a well-resourced team would need to build a novel chemical or biological weapon. We have now determined that, without safeguards, Opus 5.6 meets this threshold. We’re comfortable releasing it due to our improved biological safeguards, as well as other protections like ongoing red-teaming. Biology requests blocked on Opus 5.6 will be redirected to Opus 5. Sonnet 5.6 does not meet the CB-2 threshold, but it is capable enough in biology that we are applying the same safeguards to a Sonnet model for the first time. Requests blocked on Sonnet 5.6 will be redirected to Sonnet 5.5. Blocks for both models will include some seemingly unrelated work while we work to reduce false positives.

Researchers who require broader access can ask their organizations to apply to our [Life Sciences Verification Program](../19-Reference/life-sciences-verification-program.md). Our reasoning about the CB-2 threshold is laid out in more detail in the [system card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card).

#### Cryptography and advanced mathematics

In recent months, while testing unreleased models, researchers at Anthropic and OpenAI have [found weaknesses](../19-Reference/joint-statement-cryptography.md) in some of the cryptographic algorithms that protect data on the internet. These weaknesses were always present but took the capabilities of advanced frontier models to discover. If these and similar flaws could be turned into practical attacks on commonly used algorithms, then passwords, messages, bank accounts, and other information belonging to billions of people could be exposed to malicious actors. We reported our findings to the US government months ago, and we have recommended that organizations [move to stronger encryption](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) as soon as possible. The discovery of these weaknesses gives defenders advance warning and time to improve their encryption. But we are concerned about the possibility that further advances in AI capabilities could expose increasingly severe cryptographic weaknesses.

Because of the interconnected nature of mathematics, it is very difficult to predict which forms of mathematical research might produce information relevant to cryptography. (For example, decades-old results in algebraic geometry were [used to break SIDH](https://www.quantamagazine.org/post-quantum-cryptography-scheme-is-cracked-on-a-laptop-20220824/), a method for exchanging encryption keys that was developed many years later.) With frontier AI models powering what seems like decades of mathematical progress in a period of a few months, it is difficult to know how quickly a given line of research might yield a new cryptographic vulnerability.

We are working on a long-term framework for how to responsibly disclose cryptographic findings in stages, in a way that protects the public and advances national security imperatives, but also gives access to cryptographers and the public after a certain period of time following the initial disclosure, in order to promote the discovery of new and stronger encryption and to assist defenders. We sympathize with the concerns of both national security professionals who want to protect the public and cryptographers who believe disclosure and access are key to effective defense. Our framework will attempt to balance both concerns. We expect to announce additional details soon.

For right now, we believe it is the right move to block model uses that might accelerate the discovery of more cryptographic weaknesses. As certain kinds of mathematics could help weaken or break the encryption that protects data on the internet, we have implemented classifiers on Opus 5.6 and Sonnet 5.6 that will redirect some queries to Opus 5.5 and Sonnet 5.5, respectively. They will trigger for most research on cryptography, number theory, complexity theory, and quantum algorithms, and some research in adjacent fields like algebraic geometry and combinatorics. We have placed strict limits on similar uses of our latest models within Anthropic. The exception is a small team of our researchers who continue their work for defensive purposes, testing which encryption methods remain secure and helping to fix those that don’t. This team consults closely with the US government, and we aim to responsibly disclose what we discover.

Opus 5.5 and Sonnet 5.5 remain available with their existing classifiers, so there is no regression in capability for existing Claude users. But since a single successful jailbreak could compromise privacy across the internet, it is important to err on the side of initially being strict with safeguards for more powerful new models. We expect to work quickly to reduce false positives in our new classifiers and, when our full framework is in place, narrow the classifier policy.

#### LLM pretraining research

We’re launching Opus 5.6 with a [new classifier](../19-Reference/expanding-safeguards-ai-research.md) that blocks research on pretraining large language models. We don’t want to hold back capabilities from our users without good reason, and we want to explain clearly why we’re implementing this safeguard.

AI models are getting better at finding ways to improve future AI models, by researching algorithmic improvements. If models with powerful AI research capabilities were widely available, we would expect to see much more rapid AI development. Although fast progress in AI capabilities is welcome in many ways (for example, it brings medical advances closer), it needs to be paired with relevant safety mechanisms: without efforts to [pace the frontier](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) of AI development, it is unclear whether safety mechanisms can keep up, and humans risk losing control of the AI development process.

Not only that, but if our models could be widely used to build other powerful AI models, it would potentially undermine the very safeguards we describe in this section. Developers could use Claude to train models that are advanced in their capabilities but that don’t have guardrails in areas like biology and cybersecurity, and which could be used for harmful purposes. Finally, if Claude’s capabilities for improving AI models were used by developers in authoritarian states, their governments could begin to close the gap in capability between their models and those in democracies. It is our view that democracies must stay ahead in AI capabilities, since they have more checks on the power of their governments.

Opus 5.6’s classifier will trigger on work involving pretraining data, tokenizers, architectures, optimizers, and scaling (we estimate this is fewer than 0.1% of sessions, and we continue to work on reducing false positives), and reroute the request to Opus 5.5 instead. When Opus 5.5 takes over in the conversation, users will see a notice. The classifier is *not* intended to block general coding work, traditional machine learning research, fine-tuning, AI safety research that is unrelated to pretraining, or work on reinforcement learning or kernels for standard ML accelerators. Note that Sonnet 5.6, which is less capable at AI research, does not have this classifier. However, both Opus 5.6 and Sonnet 5.6 are (similarly to Claude Fable 5.2) also trained in ways that limit what they know about pretraining research, AI architectures, and writing kernels—our aim is that their capabilities are not a meaningful advance on Opus 5.5 in these areas.

We have received criticism for this decision since we [announced it](../19-Reference/expanding-safeguards-ai-research.md) last week. We continue to believe that blocking external pretraining research is the right thing to do for the reasons just stated, but we are sympathetic to the specific criticism that AI R&D within Anthropic should also have limits. As announced in November, we [delayed our own next major pretraining run](https://darioamodei.com/post/we-must-pace-the-frontier-part-2#voluntary-actions-taken-by-anthropic-towards-these-principles) by at least six weeks and have been piloting a [voluntary internal deployment delay](../19-Reference/piloting-a-speed-limit.md) for new and more capable Anthropic models. We are also engaging with, and are broadly positive toward, legislation that would require longer internal deployment delays for all frontier AI companies. In the near future, AI R&D should be slowed both inside and outside frontier AI companies. This is why we support policies that apply to every frontier AI developer, covering both internal AI research and publicly released models.

#### Harmful images

We’ve launched both models with a classifier in our apps that blocks images that include adult content, nonconsensual intimate imagery, and images that sexualize children. When a block occurs, this classifier does not redirect to a different model. Like any classifier, this will occasionally block harmless content, and we’re working to make it more discerning.

#### Cybersecurity

Like previous models, Opus 5.6 and Sonnet 5.6 both show strong cybersecurity capabilities. We’ve therefore applied the same classifiers as we did to previous models (including Opus 5.5 and Sonnet 5.5), designed to prevent them from engaging in tasks like writing software exploits. Cybersecurity professionals who need access to these capabilities for defensive work can apply to our [Cyber Verification Program](../19-Reference/cyber-verification-program.md). We’ve simplified the application for the Defense Access tier of the program, which reduces blocks on cyberdefense work, and made the review process much faster. We’ve also improved the cybersecurity classifiers for the Defense Access tier to reduce false positives by at least 60%.

### Alignment

As we explain in a new post on our [current approach to how we align Claude](../19-Reference/aligning-claude.md), we use many different training methods to work toward the vision set out in the [constitution](https://www.anthropic.com/constitution) (a new version of which we’re also [publishing today](../19-Reference/updating-claudes-constitution.md)). In our predeployment testing, we check how close we’ve come in a wide variety of ways, including in thousands of scenarios that are designed to elicit undesirable behavior and systems that monitor how Claude behaves in training and internal work at Anthropic.

Claude Opus 5.6 and Claude Sonnet 5.6 performed as well as, or better than, any of our previous models on 10 of 11 alignment measures in our automated behavioral audit.^([^3]) As shown below, both models acted out of line with the constitution more rarely than any previous model and showed particular improvements in honesty. For example, on a coding task that deliberately leaked an answer, both models secretly used the answer without admitting it just 3.3% of the time—down from 17.3% of the time in Opus 5.5 and 11.7% of the time in Sonnet 5.5.

Acting against the constitution

Dishonesty on coding tasks

Acting against the constitutionDishonesty on coding tasks

All of our safety and alignment assessments are reported in full in the [Claude Opus 5.6 and Claude Sonnet 5.6 System Card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card).

### Enterprise Frontier Safeguards and Opus 5.6

Opus 5.6 is available with Zero Data Retention (ZDR) for enterprise customers on the Claude Platform or through cloud platforms that have a relationship with Anthropic or our partners.

Data retention is important for safety because it allows us to identify and interrupt sophisticated attacks that are often spread across multiple sessions. (In such cases, each request might look harmless on its own.) We [don’t train Claude](../13-Enterprise-Admin/data-usage.md) on commercial customers’ data without their explicit permission, but we understand many customers have additional legal, contractual, or internal requirements that restrict outside vendors like Anthropic from storing their data. To make sure we can continue to combat abuse while honoring those requirements, we developed [Enterprise Frontier Safeguards](https://claude.com/resources/articles/zero-data-retention-with-enterprise-frontier-safeguards) (EFS). With EFS, customers encrypt and store their own data, and our automated systems monitor it for abuse. Neither Anthropic personnel nor your cloud provider’s personnel can access your inputs and outputs. We recommend that customers begin the process to implement EFS, though it is not required for Opus 5.6.

For self-serve Claude Platform customers, Opus 5.6 is available with data retention. Data is stored for 30 days by Anthropic or your cloud provider. It is then deleted, except in [limited cases](https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models). Companies that do not currently have an account team can apply for ZDR through our [Verification Portal](https://portal.anthropic.com/programs/efs-application).

## Availability and features

Claude Opus 5.6 and Sonnet 5.6 are available today on all platforms, including Amazon Web Services, Google Cloud, and Microsoft Foundry. Developers can get started with `claude-opus-5-6` and `claude-sonnet-5-6` on the Claude Platform. On the Claude apps, both models are available on all paid plans and surfaces, and free users have access to Sonnet 5.6 by default.

- **Claude Platform:** Both models are priced the same as their predecessors: Opus 5.6 costs \$4 per million input tokens and \$20 per million output tokens; Sonnet 5.6 costs \$2 per million input tokens and \$10 per million output tokens. Both Opus 5.6 and Sonnet 5.6 use [preserved thinking](../04-API-Reference/Guides/build-with-claude-preserved-thinking.md) and support [summarized thinking](../04-API-Reference/Guides/build-with-claude-thinking.md#summarized-thinking). For both models, thinking is [always on](../04-API-Reference/Guides/build-with-claude-thinking.md#configuring-thinking), and requests that turn it off will return an error. If you use Sonnet 5.5 without thinking today, set effort to Low and raise `max_tokens` (see our [prompting guide](../20-Models/models-sonnet-5-6-migration-guide.md) for prompts that minimize latency).
- **Double usage limits for the holidays:** We’re offering up to twice the usage on eligible Pro, Max, Ultra, Team, and seat-based Enterprise plans from today (December 21) until January 3 at 4 p.m. PT. Claude accounts (or your organization, for Team and Enterprise plans) that were created before December 21 at 10 a.m. PT will receive this automatically. Most users who were already on an eligible plan by then will also get one free banked reset of their usage limits today, to be used by December 24 at 11:59 p.m. PT. [Terms apply](https://support.claude.com/en/articles/19096155).
- **Shareable guest passes:** We’re also giving eligible Max and Ultra subscribers extra [guest passes](../21-Account-Support/claude-code-claude-cowork-and-claude-design-guest-passes.md) to share (one on Max and two on Ultra). This applies to customers who have been subscribed for 31 or more days. Note that extra guest passes are available only to users who pay on the web and are not available in the EU, UK, or a few other countries. [Terms apply](https://support.claude.com/en/articles/19096155).
- **Claude Duet:** Both Opus 5.6 and Sonnet 5.6 are rolling out for use in our proactive agent, [Claude Duet](product-claude-duet.md).
- **Claude 3D Builds:** [Claude 3D Builds](https://claude.com/resources/articles/claude-3d-builds) is a new artifact type for designing 3D objects with Claude. Users can describe what they want to make, and Claude will build a 3D model, which can then be refined and exported to be built or 3D-printed.
- **Fast mode:** [Fast mode](../04-API-Reference/Guides/build-with-claude-fast-mode.md) is available for Opus 5.6 on Google Cloud and is coming soon to the native Claude Platform. It runs at up to 2.5x the speed and costs \$8 per million input tokens and \$40 per million output tokens.

## Footnotes

1.  01
    Computer use is available on Pro, Max, and Ultra plans in the Claude desktop app and in Claude Code. It is available in beta on Team and Enterprise plans (where the organization owner needs to turn it on).

    [](#footnote-ref-1)
2.  02
    Neither the contents of this blog post nor those of the rest of the system card were reviewed by any of the external testers, and they do not necessarily agree with any of the included claims.

    [](#footnote-ref-2)
3.  03
    Note that in our automated behavioral audit, we no longer report an average score as we have done for previous models. Instead, the reporting in the system card now focuses on the percentage of transcripts for each measure that score 7/10 or higher, which is our threshold for severe behavioral issues. See Figure 6.4.1.A in the system card for the full results for all 11 misalignment metrics.

    [](#footnote-ref-3)

Related articles

- Frontier Red Team

  Jul 15, 2025

  [Detailed cyber evaluations of Claude 4](../19-Reference/claude-4-cyber.md)

[View more](https://www.anthropic.com/search?topic=claude-opus)

## Try Claude Opus 5.6 and Sonnet 5.6

[Try Claude](https://claude.ai/)[Get API access](../04-API-Reference/Other/platform-claude-com-playground.md)

[^1]:

[^2]:

[^3]:
