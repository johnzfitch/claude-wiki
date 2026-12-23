---
title: "OSS Scanner: Early results and updates \\ Anthropic"
source_url: "https://www.anthropic.com/research/oss-scanner-dec-2026"
category: "19-Reference"
fetched_at: "2026-12-23T06:26:54Z"
tags: ["news-research"]
---

### 01Patch rates

# **OSS Scanner: **Early results and updates

- [01Patch rates](#patch-rates)
- [02Scan thoroughness](#scan-thoroughness)
- [03False positives and severity rating accuracy](#false-positives-and-severity-rating-accuracy)
- [04Patch quality](#patch-quality)
- [05Costs](#costs)
- [06Maintainer feedback](#maintainer-feedback)
- [07What’s new in OSS Scanner](#whats-new-in-oss-scanner)
- [08Conclusion](#conclusion)

Published  
Dec 22, 2026

Team  
[Frontier Red Team](team-frontier-red-team.md)

Topics  
- [Cybersecurity](https://www.anthropic.com/search?topic=cybersecurity)
- [Open source](https://www.anthropic.com/search?topic=open-source)
- [Beneficial Deployments](https://www.anthropic.com/search?topic=beneficial-deployments)
- [Measurement and mitigation](https://www.anthropic.com/search?topic=measurement-and-mitigation)
- [Coding](https://www.anthropic.com/search?topic=coding)

See more...

Related articles

- Frontier Red Team

  Oct 22, 2026

  [LLMs are making formal software verification feasible at a much larger scale](formal-verification.md)

[View more](https://www.anthropic.com/search?topic=cybersecurity)

*Milad Nasr, Sam Barani, Punit Shah, Nicholas Carlini*

In October, [we released OSS Scanner](launching-opt-in-vuln-finding-service-for-open-source.md), a free, opt-in tool that uses our most capable models to find vulnerabilities in open-source projects and suggest patches. Since then, 594 projects have enrolled, and their maintainers have patched 21,337 scanner-reported issues.

Claude Mythos Preview showed that models can now find and exploit complex chains of vulnerabilities. We’ve since seen models improve at writing high-quality patches, too. Through projects like the [Cyber Verification Program](cyber-verification-program.md) and [OSS Scanner](https://red.anthropic.com/oss-scanner/), we give defenders access to these capabilities so they can patch flaws before attackers exploit them.

In this post, we share early results from OSS Scanner, including patch rates, the accuracy of our findings, and patch quality. We also preview what’s next and introduce new features, including reporting through GitHub Security Advisories and alerts about risks in dependencies.

## Patch rates

With the release of Claude Mythos Preview in April, we scaled up our efforts to find and disclose vulnerabilities in open-source software.^([^1]) By late May, we had found tens of thousands of potential security flaws, but discovery outpaced disclosure.

Verification slowed down reporting. To ensure that reports were high-quality and actionable, we contracted several vulnerability research firms to manually validate findings before disclosure as part of our [Coordinated Vulnerability Disclosure (CVD) program](https://red.anthropic.com/2026/cvd/). Between April and early October, we shared 1,338 manually validated vulnerabilities, most of which we rated high or critical, and maintainers patched at least 496 (about 37%).^([^2])

Over those six months, our scanning workflow improved at finding serious vulnerabilities, and Claude improved at writing clear, actionable reports for maintainers. Some maintainers began to ask for our findings before they were validated so they could act on them sooner, and by early October, we had sent 3,214 unverified reports. We used what we learned to build OSS Scanner, a self-service, opt-in tool that sends batched vulnerability reports to open-source maintainers.

Within two weeks of the scanner’s first reports on October 15, maintainers patched as many high- and critical-severity vulnerabilities as they had in the preceding six months of our manual reporting. As of December 15, OSS Scanner had sent 85,077 reports. Maintainers had patched 25% of all reported issues; of the 12,253 reports (14%) we rated high or critical severity, they’d patched 4,378 (36%).

Across OSS Scanner and CVD, the cumulative patch rate for high- and critical-severity vulnerabilities has fluctuated. Before OSS Scanner, Anthropic researchers worked directly with maintainers and validated reports by hand. Manual review meant we reported fewer issues and prioritized the most severe, and the patch rate ranged from 28% to 35%. After OSS Scanner launched, the rate briefly dropped with the influx of new reports, then rebounded and improved, even as report volume grew. It’s now 35%—similar to the rate before launch, but for a much larger set of reports. However, the growing patch rate may reflect self-selection, because maintainers who opt in to reports are more likely to act on them.

Before we launched OSS Scanner, few maintainers had the capacity to vet lower-risk findings. Now that OSS Scanner can send automated reports and accompanying patches, maintainers can fix more of the issues we rate low and medium severity.

To track whether maintainers can keep pace with reports, we also measure time to fix. Across all patches so far, the median time to fix was 6.6 days overall and 4.7 for high- and critical-severity findings; both have held steady even as report volume has grown. But speed varies considerably by project: some maintainers consistently fix vulnerabilities within hours, whereas others take weeks. Regardless of pace, maintainers prioritize critical vulnerabilities, as measured by the order in which they merge fixes.

## Scan thoroughness

We’ve updated OSS Scanner since launch, and it now finds nearly twice as many vulnerabilities when tested against the same collection of codebases. The original version returned 369 findings; that count rose to 584 with November’s version (up 58%) and 734 with December’s (up another 26%). Results can vary by about 11% between runs of the same version against the same code, and we’re working on making scans more consistent. We attribute the increase in findings to newer, more capable models and better prompting informed by maintainer feedback.

## False positives and severity rating accuracy

To help prioritize fixes, OSS Scanner rates the severity of each finding, using the threat model maintainers provide when they enroll their project. Even with the threat model, rating severity is a judgment call, and the scanner sometimes overrates or underrates findings. During triage, maintainers check whether we’ve flagged a real vulnerability and assign their own severity rating.

To check report accuracy, we asked the external experts who vet our CVD findings to review samples from OSS Scanner. In their pre-launch review of 97 critical- and high-severity vulnerabilities found by the scanner, 88% met the bar for our CVD process.^([^3]) In early December, they reviewed more recent findings. This time, they judged that 99 out of 100 critical- and high-severity findings met our CVD bar; the one exception was a real vulnerability that didn’t qualify because it had already been publicly reported. They also analyzed lower-severity findings, with 46 of the 49 rated medium (94%) and 39 of the 51 rated low (76%) meeting the CVD bar. The remaining findings were mostly ordinary bugs, hardening suggestions, or issues with too little security impact to count as vulnerabilities.

To evaluate OSS Scanner’s severity ratings, we compared them against those assigned by the same external reviewers. The ratings matched for 78% of the 186 confirmed findings. When they differed, the scanner overrated and underrated findings equally often, and the rating was one level off in almost all cases (38 of 40). Reviewers could see the scanner’s ratings, which may have influenced their own, and maintainers sometimes disagreed with the reviewers’ ratings. This comparison offers a rough measure of accuracy, and severity rating accuracy comes up consistently in maintainer feedback. We’re continuing to improve our method for assigning and evaluating ratings.

We also analyzed whether our ratings hold up for specific vulnerability classes. While maintainers are generally the best judges of severity, highly capable models can devise more sophisticated exploits, and may thus better assess risk that maintainers might underrate. For example, we find language models to be more persistent than humans when it comes to developing tedious exploits, like race conditions.

When we reported a race condition in [OpenBSD’s `fork`](https://www.openbsd.org/errata78.html), a number of expert vulnerability researchers told us they believed it was unexploitable. That was a reasonable view, because the window for the race never opens under ordinary conditions. But after 48 hours of work, Claude Mythos Preview turned the vulnerability into a working privilege escalation exploit, granting root access on a default install. By forcing `fork` to sleep inside the race window, the exploit succeeded in 1 in 5 attempts. For exploits based on race conditions, we now prompt OSS Scanner to generate better evidence and a clear description of exploit reliability to help maintainers assess severity.

Given that 99% of the scanner’s high- and critical-severity findings matched our CVD bar and human reviewers agreed with most of the scanner’s ratings, we expect models could soon manage triage.

## Patch quality

For every finding, we prompt Claude to write several different fixes. A second agent vets whether each addresses the issue and preserves functionality, and we send maintainers up to three that pass. If the second agent rejects them all, we share the attempts as a starting point and explain why they were rejected.

Of the 85,077 OSS Scanner reports sent so far, 71,199 (84%) came with at least one Claude-vetted patch. Another 12,213 (14%) included only rejected patches, and 1,665 (2%) had no patch because Claude couldn’t generate one even after significant effort. Across reports sent, issues that contained a patch have been about 40% more likely to be fixed within two weeks than those in the same packet without one, though this may select for easier-to-patch vulnerabilities.

To assess patch quality, we track a number of metrics that indicate whether maintainers accepted our patches and whether patches addressed the underlying issue.

First, we track how significantly maintainers modify our fixes. Among those merged so far, maintainers merged a patch as is 17% of the time. In 49% of cases, they made slight modifications (e.g., updating documentation or renaming variables). In the remaining 34%, they overhauled our patch or wrote their own. Overall, maintainers have told us that they prefer to receive a patch even if they don’t use it, because it helps identify the root cause.

Second, we track whether our patches are reverted. We ask Claude to monitor enrolled repositories, analyze code changes, and compare them to the patches we provided. We’ve found that Claude-written patches are less likely to be reverted. Of those merged unchanged, only 0.2% were rolled back or otherwise corrected within 14 days, compared to 2.3% of maintainer-written patches and 3.2% of modified patches. However, maintainer-written patches are typically more complex, adding a median of 45 lines, compared with 27 for those written by Claude. If we control for the size and complexity of a patch, we still see statistically significantly fewer reverts on Claude-written patches (0.5%) than maintainer-written ones (2.3%).

Finally, we track whether patches fully address the vulnerability or introduce any new issues. We found that 85% of Claude-written patches addressed the issue without introducing a new one, compared to 62% of those written by maintainers. And although both Claude- and maintainer-written code is error-prone, maintainers’ patches were about four times as likely as Claude’s to introduce new issues (22% vs. 5%), and twice as likely to be incomplete (22% vs. 10%); some fixes both introduced bugs and were incomplete. This could have been because maintainer-written patches addressed more complex issues, but we found that 82% of introduced bugs and 64% of the incomplete fixes in maintainer patches could have been avoided with the unedited Claude-written patches.

These results may have confounding factors. For example, maintainers may be more likely to write their own fixes for trickier bugs, which would be more error-prone regardless of author.

Claude can’t fully automate patching yet, but it gives maintainers a useful starting point.

## Costs

Over the past two months, we’ve sent 827 packets of reports via OSS Scanner. On average, packets contained 103 bugs and cost an estimated \$8,200 in API usage; 95% included between two and 308 bugs and cost between \$190 and \$22,000. In total, we estimate OSS Scanner has cost \$8.7 million in API usage, which we’ve covered through our [Defender Advantage Fund](https://claude.com/resources/articles/bringing-claude-mythos-5-to-more-defenders), and tens of thousands of dollars in server costs.^([^4]) Averaged across the 85,077 reports, this works out to \$79 per report, or \$550 if we only count high- or critical-severity findings.

OSS Scanner has not yet been optimized for cost. Each vulnerability goes through more than a dozen stages, including validating the finding, generating and validating the patch, rewriting the report, removing duplicates, and standardizing severity ratings. We expect it’s possible to reduce the cost of discovery, allowing us to repurpose resources to scan more projects and to run more frequent, comprehensive scans. We’ll report on our efforts so maintainers can build on our results and more economically scan and patch projects themselves.

## Maintainer feedback

Since launch, we’ve heard from many maintainers by email and on GitHub. Across comments on about 1,600 advisories in 76 projects, maintainers reported that 3.5% of findings weren’t bugs. Fewer than 5% of the reports they commented on drew a complaint. Some of the feedback we’ve received:

- “Across roughly 120 reports, I did not find a single hallucinated vulnerability. Most were real security concerns, and around 10% met our bar for a CVE. The rest came down to project scope, not quality.” —Ulises Gascón, Express TC and Lodash TSC member
- “I’ve since received dozens of findings that—while not all as severe as indicated, nor all necessarily a vulnerability—were 100% valid findings, which is shockingly high for any LLM, even the most advanced ones.” —Jordan Harband, nvm
- “Once we’ve ingested the latest report from OSS Scanner, most other security issues reported to us end up being duplicates of something already found by OSS Scanner.” —Stéphane Graber, Incus
- “Having the POC and proposed fix included in the submission was very helpful to give us a running start.” —Andreas Dilger, Lustre

Across all threads, the most common complaint was that some severity ratings were higher than the project’s threat model supported. Some maintainers also found our reports too long, or the first batch too large for a small team of volunteers to handle.

## What’s new in OSS Scanner

Based on maintainer feedback and our own analysis, we’re introducing several features:

- **Reports through GitHub Security Advisories:** Projects on GitHub can now opt in to receiving findings as individual private security advisories. These reports include the same full writeup, reproducer, and suggested patch as comments. Many maintainers prefer to handle security reports this way, especially in early development.
- **Dependency risk notifications:** We’re starting to notify enrolled projects about major security issues in their dependencies. For example, we recently notified projects about a major CVE and suggested fixes. These notifications are ad hoc today, but we aim to broaden and formalize them.
- **Custom report and patch guidelines:** Maintainers can now specify two optional files: report guidelines (e.g., layout, length, and tone) and patch guidelines (e.g., how narrow a fix should be and which tests to add). For example, teams can now request short, legible reports for maintainers, and detailed versions for their coding agents. Security guidance, such as how to rate severity, should still be documented in the optional threat model field.
- **Severity cutoffs:** Projects can now set a minimum severity for reports, helping those who find lower-severity findings noisy. Per the analysis shared in this post, findings we rate as low severity are more likely to be ordinary bugs or hardening suggestions.
- **No-finding notifications:** We now notify maintainers when a scan returns no findings. This doesn’t mean a project is free of vulnerabilities; later scans or newer models may still find some.

To enable GitHub Security Advisory reports, severity cutoffs, and report and patch guidelines, please update your project’s `project.yaml` file via a pull request to [our public repository](https://github.com/anthropics/oss-scanner). You can learn more about these features on the [OSS Scanner website](https://red.anthropic.com/oss-scanner).

To keep the volume of reports manageable, we may pause a project’s scans until most of the issues we’ve sent have been addressed. We’ll notify projects before pausing scans, and maintainers can ask us to resume scans whenever they’re ready.

## Conclusion

Automating cyberdefense and enlisting language models can help defenders stay ahead of attackers using increasingly sophisticated detection and exploitation tools. Models can shorten the window of exposure, but only if model-written reports are actionable, produce correct and mergeable patches, and are trusted by maintainers. For the projects that opt in, our goal is for OSS Scanner to become a helpful, security-focused contributor and help keep open-source projects and their users secure.

We’re at the midpoint of automating the find-and-fix loop. OSS Scanner can handle detection and most of triage; we’re still refining severity ratings, and patching regularly requires human intervention, particularly for open-source codebases designed to be read, maintained, and improved by humans. Even so, the scanner has helped maintainers patch more vulnerabilities in days than our CVD program did in months.

We built OSS Scanner to support maintainers in keeping open-source software secure for everyone. If you maintain an open-source project, please [sign up](https://red.anthropic.com/oss-scanner/) and share your feedback.

**Corrected on December 22, 2026:** An earlier version of this post misstated the overall median time to fix vulnerabilities. The correct figure is 6.6 days, not 6.4.

## Footnotes

01Before April, a small group of Anthropic employees manually sent a handful of vulnerability reports to maintainers as a side project.[](#footnote-ref-1)

02We calculate patch rate by dividing the total number of publicly fixed reports by the total we reported. We identify fixes through report IDs cited in commits or releases, or by matching code changes to our reports.[](#footnote-ref-2)

03To meet our CVD human validation bar, an issue must be a real vulnerability with security impact, not already publicly reported, and not a duplicate of one we’ve already sent.[](#footnote-ref-3)

04This includes the cost for reports still in progress and notifications about risks in dependencies.[](#footnote-ref-4)

[^1]:

[^2]:

[^3]:

[^4]:
