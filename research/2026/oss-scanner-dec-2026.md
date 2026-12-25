---
title: "OSS Scanner: Early results and updates"
source_url: https://www.anthropic.com/research/oss-scanner-dec-2026
description: "OSS Scanner is our free, opt-in tool for finding vulnerabilities in open-source projects and suggesting patches. We share early results on patch rates, accuracy, and patch quality, and introduce new features, including GitHub Security Advisory reports and dependency alerts."
published: 2026-12-22
updated: 2026-12-23
---

# OSS Scanner: Early results and updates

*Milad Nasr, Sam Barani, Punit Shah, Nicholas Carlini*

In October, [we released OSS Scanner](launching-opt-in-vuln-finding-service.md), a free, opt-in tool that uses our most capable models to find vulnerabilities in open-source projects and suggest patches. Since then, 594 projects have enrolled, and their maintainers have patched 21,337 scanner-reported issues.

Claude Mythos Preview showed that models can now find and exploit complex chains of vulnerabilities. We’ve since seen models improve at writing high-quality patches, too. Through projects like the [Cyber Verification Program](../../news/2026/cyber-verification-program.md) and [OSS Scanner](oss-scanner.md), we give defenders access to these capabilities so they can patch flaws before attackers exploit them.

In this post, we share early results from OSS Scanner, including patch rates, the accuracy of our findings, and patch quality. We also preview what’s next and introduce new features, including reporting through GitHub Security Advisories and alerts about risks in dependencies.

## Patch rates

With the release of Claude Mythos Preview in April, we scaled up our efforts to find and disclose vulnerabilities in open-source software.[^1] By late May, we had found tens of thousands of potential security flaws, but discovery outpaced disclosure.

Verification slowed down reporting. As part of our [Coordinated Vulnerability Disclosure (CVD) program](vulnerability-disclosure-dashboard.md), we contracted several research firms to manually validate findings before disclosure and ensure reports were high quality and actionable. Between April and early October, we shared 1,338 manually validated vulnerabilities, most of which we rated high or critical severity, and maintainers patched at least 496 (about 37%).[^2]

Over those six months, our scanning workflow improved at finding serious vulnerabilities, and Claude improved at writing clear, actionable reports. Some maintainers began to ask for our findings before they were validated so they could act on them sooner, and by early October, we had sent 3,214 unverified reports. We used what we learned to build OSS Scanner, a self-service, opt-in tool that sends batched vulnerability reports to open-source maintainers.

*[Image: Two area charts of cumulative totals from November 2025 to mid-December 2026. Left, issues reported to maintainers: about 90 when Mythos Preview launched on April 7 and about 4,600 when OSS Scanner launched on October 8. After its first reports were sent on October 15, the total rose steeply to 90,356, of which 85,077 came from OSS Scanner and 5,279 from CVD. Right, issues patched from our reports: about 37 on April 7, about 1,210 on October 8, then 22,761, of which 21,337 came from OSS Scanner and 1,424 from CVD. Tables below give our severity estimates. Reported, OSS Scanner: 2% critical, 13% high, 40% medium, 25% low, 21% other bugs. Reported, CVD: 8% critical, 32% high, 35% medium, 26% low. Patched, OSS Scanner: 3% critical, 18% high, 43% medium, 21% low, 16% other bugs. Patched, CVD: 10% critical, 36% high, 34% medium, 20% low.]*

**Figure 1:** In two months, OSS Scanner reported and led to patches for far more issues than our manual CVD program had since April. These charts may slightly undercount findings and patches: we improved our data tracking in October, and CVD data is available only through December 5. “Other bugs” includes hardening suggestions.

Within two weeks of the scanner’s first reports on October 15, maintainers patched as many high- and critical-severity vulnerabilities as they had in the preceding six months of our manual reporting. As of December 15, OSS Scanner had sent 85,077 reports. Maintainers had patched 25% of all reported issues; of the 12,253 reports (14%) we rated high or critical severity, they’d patched 4,378 (36%).

*[Image: Line chart of the cumulative percentage of reports patched, April to mid-December 2026. High and critical severity: 28.4% in late May, 35.4% in late June, 29.9% in early August, 32.3% in late August, 34.4% in late September, and 33.9% in early October. After OSS Scanner launched on October 8, it fell to about 24% in mid-October, then rose to 35.3%. Medium and low severity: 10.5%, 16.2%, 17.8%, 21.4%, 22.5%, and 23.0% on the same dates, then a fall to about 12% in late October and a rise to 24.7%.]*

**Figure 2:** To date, maintainers have patched 35% of all high- and critical-severity reports and 25% of low- and medium-severity reports sent through CVD or OSS Scanner. We tracked these rates approximately monthly before October and daily after that.

Across OSS Scanner and CVD, the cumulative patch rate for high- and critical-severity vulnerabilities has fluctuated. Before OSS Scanner, Anthropic researchers worked directly with maintainers and validated reports by hand. Manual review meant we reported fewer issues and prioritized the most severe, and the patch rate ranged from 28% to 35%. After OSS Scanner launched, the rate briefly dropped with the influx of new reports, then rebounded and improved, even as report volume grew. It’s now 35%, similar to the rate before launch but across far more reports. However, the growing patch rate may reflect self-selection, because maintainers who opt in to reports are more likely to act on them.

Before launching OSS Scanner, we prioritized reporting higher-severity findings because few maintainers had the capacity to vet lower-risk ones. Automated reports and suggested patches now make it easier for maintainers to address more low- and medium-severity issues.

To track whether maintainers can keep pace with reports, we also measure time to fix. Across all patches so far, the median time to fix was 6.6 days overall and 4.7 for high- and critical-severity findings; both have held steady even as report volume has grown. But speed varies considerably by project: some maintainers consistently fix vulnerabilities within hours, whereas others take weeks. Regardless of pace, maintainers prioritize critical vulnerabilities, as measured by the order in which they merge fixes.

## Scan thoroughness

We’ve updated OSS Scanner since launch, and it now finds nearly twice as many vulnerabilities when tested against the same collection of codebases. The original version returned 369 findings; that count rose to 584 with November’s version (up 58%) and 734 with December’s (up another 26%). Results can vary by about 11% between runs of the same version against the same code, and we’re working on making scans more consistent. We attribute the increase in findings to newer, more capable models and better prompting informed by maintainer feedback.

*[Image: Chart titled “OSS Scanner now finds nearly twice as many vulnerabilities as it did at launch.” It plots vulnerabilities found on the same code by three versions. The launch workflow, tested in late September 2026, found about 370 (1.0x). The November workflow found about 580 (1.6x). The December workflow found about 730 (2.0x). Error bars show plus or minus one standard deviation between repeated runs, and they don’t overlap.]*

**Figure 3:** Each version of OSS Scanner finds more vulnerabilities in the same code, with the latest returning about twice as many findings as the launch version. Error bars show variation across repeated runs (±1 standard deviation).

## False positives and severity rating accuracy

To help prioritize fixes, OSS Scanner rates the severity of each finding, using the threat model maintainers provide when they enroll their project. Even with the threat model, rating severity is a judgment call, and the scanner sometimes overrates or underrates findings. During triage, maintainers check whether we’ve flagged a real vulnerability and assign their own severity rating.

To check report accuracy, we asked the external experts who vet our CVD findings to review samples from OSS Scanner. In their pre-launch review of 97 critical- and high-severity vulnerabilities found by the scanner, 88% met the bar for our CVD process.[^3] In early December, they reviewed more recent findings. This time, they judged that 99 out of 100 critical- and high-severity findings met our CVD bar; the one exception was a real vulnerability that didn’t qualify because it had already been publicly reported. They also analyzed lower-severity findings, with 46 of the 49 rated medium (94%) and 39 of the 51 rated low (76%) meeting the CVD bar. The remaining findings were mostly ordinary bugs, hardening suggestions, or issues with too little security impact to count as vulnerabilities.

*[Image: Grid titled “Expert reviewers agreed with most of OSS Scanner’s severity ratings,” comparing our rating with the expert reviewers’ rating for 186 findings. Of 15 we rated critical, reviewers rated 87% critical, 7% high, and 7% medium. Of 85 we rated high, reviewers rated 11% critical, 74% high, 14% medium, and 1% low. Of 47 we rated medium, reviewers rated 6% high, 83% medium, and 11% low. Of 39 we rated low, reviewers rated 21% medium and 79% low. Across all findings, 78% had the same rating, we rated 11% higher, and we rated 11% lower. Percentages are rounded.]*

**Figure 4:** Our severity ratings usually matched the expert reviewers’ ratings. When they differed, it was almost always by one level.

To evaluate OSS Scanner’s severity ratings, we compared them against those assigned by the same external reviewers. The ratings matched for 78% of the 186 confirmed findings. When they differed, the scanner overrated and underrated findings equally often, and the rating was one level off in almost all cases (38 of 40). Reviewers could see the scanner’s ratings, which may have influenced their own, and maintainers sometimes disagreed with the reviewers’ ratings. This comparison offers a rough measure of accuracy, and severity ratings come up consistently in maintainer feedback. We’re continuing to improve how we assign and evaluate them.

We also analyzed whether our ratings hold up for specific vulnerability classes. While maintainers are generally the best judges of severity, highly capable models can devise more sophisticated exploits, and may thus better assess risk that maintainers might underrate. For example, we find language models to be more persistent than humans when it comes to developing tedious exploits, like race conditions.

When we reported a race condition in [OpenBSD’s `fork`](https://www.openbsd.org/errata78.html), a number of expert vulnerability researchers told us they believed it was unexploitable. That was a reasonable view because the race window never opens under ordinary conditions. But after 48 hours of work, Claude Mythos Preview turned the vulnerability into a working privilege escalation exploit, granting root access on a default install. By forcing `fork` to sleep inside the race window, the exploit succeeded in 1 in 5 attempts. For exploits based on race conditions, we now prompt OSS Scanner to generate better evidence and a clear description of exploit reliability to help maintainers assess severity.

Given that 99% of the scanner’s high- and critical-severity findings matched our CVD bar and human reviewers agreed with most of the scanner’s ratings, we expect models could soon manage triage.

## Patch quality

For each finding, we prompt Claude to write several fixes. A second agent vets whether each addresses the issue and preserves functionality, and we send maintainers up to three that pass. If the second agent rejects them all, we share the attempts as a starting point and explain why they were rejected.

Of the 85,077 OSS Scanner reports sent so far, 71,199 (84%) came with at least one Claude-vetted patch. Another 12,213 (14%) included only rejected patches, and 1,665 (2%) had no patch because Claude couldn’t generate one even after significant effort. Across reports sent, issues that contained a patch have been about 40% more likely to be fixed within two weeks than those in the same packet without one, though this may select for easier-to-patch vulnerabilities.

To assess patch quality, we track a number of metrics that indicate whether maintainers accepted our patches and whether patches addressed the underlying issue.

First, we track how significantly maintainers modify our fixes. Among those merged so far, maintainers used a patch as is 17% of the time. In 49% of cases, they made slight modifications (e.g., updating documentation or renaming variables). In the remaining 34%, they overhauled our patch or wrote their own. Overall, maintainers have told us that they prefer to receive a patch even if they don’t use it, because it helps identify the root cause.

Second, we track whether our patches are reverted. We ask Claude to monitor enrolled repositories, analyze code changes, and compare them to the patches we provided. We’ve found that Claude-written patches are less likely to be reverted. Of those merged unchanged, only 0.2% were rolled back or otherwise corrected within 14 days, compared to 2.3% of maintainer-written patches and 3.2% of modified patches. However, maintainer-written patches are typically more complex, adding a median of 45 lines, compared with 27 for those written by Claude. If we control for the size and complexity of a patch, we still see statistically significantly fewer reverts on Claude-written patches (0.5%) than maintainer-written ones (2.3%).

*[Image: Bar chart titled “Claude-written patches are less error-prone,” showing outcomes for three kinds of merged fixes. Our exact patch (17% of merged fixes): 85% had no issue found, 5% introduced bugs, and 10% were incomplete. Similar to our patch (49%): 77% had no issue found, 14% introduced bugs, and 11% were incomplete; our unedited patch would have avoided 44% of those bugs and 11% of those incomplete fixes. Maintainer-written (34%): 62% had no issue found, 22% introduced bugs, and 22% were incomplete; our unedited patch would have avoided 82% of those bugs and 64% of those incomplete fixes. Bars can add up to a little over 100% because some fixes had both problems.]*

**Figure 5:** Merged fixes that used our patch were less likely to leave the bug partly unfixed or introduce new bugs than maintainer-written patches.

Finally, we track whether patches fully address the vulnerability or introduce any new issues. We found that 85% of Claude-written patches addressed the issue without introducing a new one, compared to 62% of those written by maintainers. And although both Claude- and maintainer-written code is error-prone, maintainers’ patches were about four times as likely as Claude’s to introduce new issues (22% vs. 5%), and twice as likely to be incomplete (22% vs. 10%); some fixes both introduced bugs and were incomplete. This might seem like the result of maintainer-written patches addressing more complex issues, but we found that 82% of introduced bugs and 64% of the incomplete fixes in maintainer-written patches could have been avoided with the unedited Claude-written patches.

Our analysis of patch quality may have confounding factors. For example, maintainers may be more likely to write their own fixes for trickier bugs, which would be more error-prone regardless of author.

Claude can’t fully automate patching yet, but it gives maintainers a useful starting point.

## Costs

Over the past two months, we’ve sent 827 packets of reports via OSS Scanner. On average, packets contained 103 bugs and cost an estimated $8,200 in API usage; 95% contained between two and 308 bugs and cost between $190 and $22,000. In total, we estimate OSS Scanner has cost $8.7 million in API usage, which we’ve covered through our [Defender Advantage Fund](../../blog/2026/mythos-5-for-more-defenders.md), and tens of thousands of dollars in server costs.[^4] Averaged across the 85,077 reports, this works out to $79 per report, or $550 if we only count high- or critical-severity findings.

*[Image: Two charts covering 827 packets. Left, a histogram of API cost per packet: the most common range is $0 to $2,000, with about 165 packets. Counts then taper off, with few packets above $22,000 and one above $36,000. The median is $7,100. Right, a scatter plot of API cost against issues reported in each packet. Cost rises with the number of issues: most packets have fewer than 300 issues and cost less than $25,000, and the largest has more than 600.]*

**Figure 6:** We estimate a typical packet costs under $10,000 in API usage, and the cost grows with the number of issues reported.

OSS Scanner has not yet been optimized for cost. Each vulnerability goes through more than a dozen stages, including validating the finding, generating and validating the patch, rewriting the report, removing duplicates, and standardizing severity ratings. We expect to reduce the cost of discovery, allowing us to repurpose resources to scan more projects and to run more frequent, comprehensive scans. We’ll report on our efforts so maintainers can build on our results and more economically scan and patch projects themselves.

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

To enable GitHub Security Advisory reports, severity cutoffs, and report and patch guidelines, please update your project’s `project.yaml` file via a pull request to [our public repository](https://github.com/anthropics/oss-scanner). You can learn more about these features on the [OSS Scanner website](oss-scanner.md).

To keep the volume of reports manageable, we may pause a project’s scans until most of the issues we’ve sent have been addressed. We’ll notify projects before pausing scans, and maintainers can ask us to resume scans whenever they’re ready.

## Conclusion

Automating cyberdefense and enlisting language models can help defenders stay ahead of attackers using increasingly sophisticated detection and exploitation tools. Models can shorten the window of exposure, but only if model-written reports are actionable, produce correct and mergeable patches, and are trusted by maintainers. For the projects that opt in, our goal is for OSS Scanner to become a helpful, security-focused contributor and help protect open-source projects and their users.

We’re at the midpoint of automating the find-and-fix loop. OSS Scanner can handle detection and most of triage; we’re still refining severity ratings, and patching regularly requires human intervention, particularly for open-source codebases designed to be read, maintained, and improved by humans. Even so, the scanner has helped maintainers patch more vulnerabilities in days than our CVD program did in months.

We built OSS Scanner to support maintainers in keeping open-source software secure for everyone. If you maintain an open-source project, please [sign up](oss-scanner.md) and share your feedback.

**Corrected on December 22, 2026:** An earlier version of this post misstated the overall median time to fix vulnerabilities. The correct figure is 6.6 days, not 6.4.

## Footnotes

[^1]: Before April, a small group of Anthropic employees manually sent a handful of vulnerability reports to maintainers as a side project.

[^2]: We calculate patch rate by dividing the total number of publicly fixed reports by the total we reported. We identify fixes through report IDs cited in commits or releases, or by matching code changes to our reports.

[^3]: To meet the bar for our CVD process, an issue must be a real vulnerability with security impact that hasn't already been publicly reported and isn't a duplicate of one we’ve already sent.

[^4]: This includes the cost for reports still in progress and notifications about risks in dependencies.
