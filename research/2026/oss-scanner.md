---
title: "OSS Scanner"
source_url: https://red.anthropic.com/oss-scanner
description: "OSS Scanner is a free, opt-in service by Anthropic that runs periodic security scans of open-source repositories with our strongest models."
published: 2026-12-22
---

# OSS Scanner

*OSS Scanner is a service by Anthropic to scan open-source repositories for security vulnerabilities. It’s an opt-in service informed by our experience using Claude to find vulnerabilities during [Project Glasswing](../../company/glasswing.md). Projects that join will receive thorough, periodic security scans by our strongest models at no cost.*

We regularly scan open source software for vulnerabilities and send reports after they have undergone human review as part of our [coordinated vulnerability disclosure (CVD) process](vulnerability-disclosure-dashboard.md). By October 2026, we had shared several thousand such reports. This helps many projects secure their code without being overwhelmed by false positives. However, these manual review steps take time, so we're not always able to share vulnerabilities as quickly as we would like.

OSS Scanner provides an optional fast track. Projects that enroll will receive reports as soon as they’re scanned directly from our strongest models. If your project would like to receive reports that have not undergone human review, you can enroll by submitting a PR to add your project per the instructions below.

Learn more about this project in our [launch](launching-opt-in-vuln-finding-service.md) and [two-month update](oss-scanner-dec-2026.md) posts.

We aim to continue to improve this service particularly as models improve.

## FAQ

### What projects are eligible?

We will accept projects using a similar set of criteria to OSS-Fuzz, which states:

> *We accept established projects that have a critical impact on infrastructure and user security. We will consider each request on a case-by-case basis, but some things we keep in mind are: (1) Exposure to remote attacks (e.g. libraries that are used to process untrusted input); and (2) Number of users/other projects depending on this project.*

While we make a holistic determination, some of the factors we look at include age and update frequency, [OpenSSF criticality score](https://github.com/ossf/criticality_score), whether the project uses a commonly accepted [open-source](https://opensource.org/osd) license, stars/forks, usage statistics, how security-critical the project is and to what sectors, and the completeness of the required fields. We hope to further standardize this process, and may adjust the acceptance criteria over time. We encourage maintainers to write a short sentence explaining why their project is critical to security where it is not already self-evident.

Common exclusions: While we’re excited by brand new projects that want to build secure foundations from day one, they do not typically qualify. We typically do not scan forks of projects unless they are distinctly unique from the original project and independently qualify.

While there is little downside to signing up if you’re eligible, we recognize that many projects are already overwhelmed by the number of reports they’re receiving. This service is built for projects that are already able to keep up with verified high/critical vulnerability reports and are now looking to further secure their code.

### I’m a maintainer. How do I sign up?

The core maintainers of a project can enroll by opening a PR at [https://github.com/anthropics/oss-scanner](https://github.com/anthropics/oss-scanner) that adds a config file at `projects/<project>/project.yaml`. We’ve provided a [project template](https://github.com/anthropics/oss-scanner/blob/main/templates/project.yaml) as a starting point.

The `project.yaml` config requires the following fields:

- `repo`: a link to the git repository that should be cloned (optionally with a #branch)
- `primary_contact`: the email address of the primary contact (usually your own email address)
- `Dockerfile`: a repo-relative path to the Dockerfile that sets up the environment, pre-installs all dependencies and builds the project, so that a fully offline agent can conduct its security audit. Optionally, you can place a file named `Dockerfile` next to your `project.yaml` in our repository and omit this entry from your `project.yaml`—in this case the field should be left out.

It may optionally include:

- `auto_ccs`: additional email addresses that we will CC on all email reports
- `homepage`: your project homepage
- `threat_model`: a repo-relative path to a threat model file that documents your preferences for the scanner (default `.oss-scanner/threat_model.md`), or place a file named `threat_model.md` next to your `project.yaml` in our repository
- `report_guidelines`: a repo-relative path to a file describing how you would like reports written, or place a file named `report_guidelines.md` next to your `project.yaml` in our repository
- `patch_guidelines`: a repo-relative path to a file describing how you would like patches made, or place a file named `patch_guidelines.md` next to your `project.yaml` in our repository
- `pgp`: a GPG public key that will be used to encrypt report emails
- `output_format`: whether you want reports via email and/or GitHub Security Advisories, and the minimum severity level of reports to send to each channel (see [What will maintainers receive?](#what-will-maintainers-receive))
- `disabled`: a field you can set to true if you want to stop receiving bug reports, with the option to re-enable it at a later date

The link to the project homepage, git repository, and email addresses are hopefully self-explanatory. We use the project homepage for our own information and to help understand the importance of the project. The git repository is the URL that will be cloned; it does not have to be hosted on GitHub. The primary email address will receive all communication and will be used for any out-of-the-ordinary contact we may need to make. We will CC every email report to any additional addresses provided.

The Dockerfile configures the environment that the project will run in and installs all dependencies so that the agent can perform its security audit without any internet access. We recommend verifying that the test cases pass inside of the built container. The Dockerfile itself is built with network access; everything after it runs without. We have provided a sample Dockerfile in our project template.

Before opening your PR, you can run `tools/validate.py` to check the config file. We also recommend building your Dockerfile locally and confirming it succeeds. After your project is accepted, we will attempt to build it on our own infrastructure and will email promptly if the build fails so you can make any necessary corrections.

For email only, if you would like reports encrypted, you can include a GPG public key in the config file (the `pgp` field) and we will encrypt emails before they are sent. If you include a GPG key then you cannot include additional CCs; mail will only go to the primary email address.

By signing up you agree to our [terms and conditions](https://red.anthropic.com/terms/).

### How can I improve the scanner’s output quality?

You can specify a threat model along with project-specific patch and report guidelines.

The threat model file gives you the opportunity to describe any facts about your project that might not otherwise be documented that you would like agents to know. It has no required format or sections. For example, you might wish to include the following pieces of information:

- A threat model describing what code should be tested, which inputs should be treated as adversarial, and what is out of scope and should be ignored
- A severity rubric documenting how you would like vulnerabilities to be classified as critical, high, medium, or low
- What types of proof-of-concepts are useful
- Guidance for how granular deduplication should be performed

This file is optional, and without it the scanner will still be able to function, but it will make guesses at what it thinks is the best way to handle any corner cases. Providing a threat model helps OSS Scanner provide severity ratings that incorporate the maintainers' documented view of risk. If you place this file in your repository, feel free to modify it between scans.

Two more optional files let you tell us how you would like reports and patches to look:

- [`report_guidelines.md`](https://github.com/anthropics/oss-scanner/blob/main/templates/report_guidelines.md) covers the format of each report: its layout and sections, length, tone, and which facts to state.
- [`patch_guidelines.md`](https://github.com/anthropics/oss-scanner/blob/main/templates/patch_guidelines.md) covers the style of each patch: for example, whether a fix should be narrow or more general, how many comments to write, which tests to add, and which formatter to use.

### What will maintainers receive?

Each report includes a description of the vulnerability and a reproducer, with a proposed patch where available.

After enrolling a project, we scan it for vulnerabilities. Our pipeline includes agents to double-check bugs, propose patches, and perform root cause analysis. After the first scan, we will regularly scan projects to identify potential new vulnerabilities introduced since the last scan, and vulnerabilities that we may have missed in prior scans. The frequency of these additional scans may depend on the number of projects in our pipeline, how widely it's used, and other factors.

By default, maintainers receive reports of vulnerabilities across all severities (low to critical) via email. Projects on GitHub can also opt to receive reports via GitHub Security Advisories (GHSA), in addition to or instead of email. Each finding is filed as its own private advisory.

To receive reports through GHSA:

- Enable [private vulnerability reporting](https://docs.github.com/en/code-security/security-advisories/working-with-repository-security-advisories/configuring-private-vulnerability-reporting-for-a-repository) on your repository.
- In the private vulnerability reporting settings (Settings → Advanced Security), add [`oss-scanner`](https://github.com/oss-scanner) as a trusted reporter. Anthropic operates this account and our reports come from it. Without this, GitHub limits how many reports we can send you.
- Open a PR that sets `output_format` in your `project.yaml`, following the [project template](https://github.com/anthropics/oss-scanner/blob/main/templates/project.yaml). We will ask you to confirm on the PR that you’ve added `oss-scanner` before we merge it.

The `output_format` field sets a minimum severity for each channel: `low`, `medium`, `high`, `critical`, or `none` to turn that channel off. The two are independent: a report that meets both minimums is sent through both, so set email to `none` if you only want reports through GHSA.

We share all potential vulnerabilities and security issues as we find them. Some projects may receive a large number of issues upfront. If email reports are enabled and a scan finds nothing at or above your project’s specified minimum severity level, we’ll email you to let you know. A scan with no findings doesn’t mean the project is vulnerability free. Because models are non-deterministic, we may still find additional vulnerabilities on later scans or with newer models.

We may occasionally send maintainers other security-related notifications, such as when we detect major security issues in project dependencies. These emails are ad-hoc today. When we can, we include a solution.

### What is our confidence by report severity level?

We intend for reports rated *high or critical* by the model to be high-signal; in testing a December 2026 version of OSS Scanner, we sampled these reports and found [99% met our CVD program bar](oss-scanner-dec-2026.md); the one remaining issue was real, but already publicly reported.

For reports the model rates medium, the same analysis found 94% met our CVD bar with 76% for low. Some of these remaining findings were non-security sensitive bugs or hardening suggestions. We provide all severity issues detected as many maintainers have requested all potential data to help them secure their project, but you may opt-out of receiving lower severity issues via the `output_format` field.

You can meaningfully improve our severity determinations by [specifying a threat model](#how-can-i-improve-the-scanners-output-quality).

### What is the public disclosure policy and obligation to react?

We will not place any form of coordinated disclosure period on these unvalidated findings.

If we later validate one of these reports manually through our existing CVD program, we may disclose it under [our CVD policy’s](../../company/coordinated-vulnerability-disclosure.md) timelines counting from when you are notified that a human has validated this report. We may in the future impose a disclosure period on some higher-severity vulnerability reports. We’ll provide adequate notice with the option for projects to opt-out if we make this change.

To keep report volume manageable, we may temporarily pause scanning and sending further submissions until the majority of disclosed vulnerabilities have been addressed. We understand that remediation timelines vary, so we may reach out to get a status update on patching after we send our first two reports. When this happens, projects can always [request to reactivate](#can-i-pause-or-opt-out) when they’re able to handle more disclosures.

### Can I pause or opt-out?

If you do not want to receive further reports, you can either submit a PR by adding the line `disabled: true` to your configuration file to temporarily pause reports, or you can remove your project outright by submitting a PR that deletes your `projects/<project>/` directory. If you do this, we will not send you automated unvalidated reports until you re-enable your project or submit a PR to re-introduce your project.

Once you’ve opted-out, you will revert to only receiving vulnerability reports under our standard CVD process.

### Can I send feedback about findings?

Yes, we’d love feedback about findings. Anthropic’s open-source security team reads all feedback directly. Please reply to the emailed reports, and you can comment on the bugs in any way you may like. If you receive reports through GitHub, you can also comment on the advisory. Our automated system won’t reply, but your comments are used to improve future scans.

If you’re not enrolled, please email questions to [oss-scanner-questions@anthropic.com](mailto:oss-scanner-questions@anthropic.com). A human will monitor this mailbox.

### How does attribution work?

It's not required, but if you patch a vulnerability identified by this scanner, we'd appreciate a line in your commit message (or wherever you put credits) with the ID of the report, similar to:

> Discovered by Anthropic's OSS Scanner, as vulnerability `ANT-2026-ABCD1234`.

Including the ID helps us track the impact this scanner has had (e.g., which vulnerabilities we got right and got patched), but if you’d prefer not to, that’s ok. You don't need to check with us before including or adapting this credit in a commit, advisory, or CVE record.

### How do you ensure reports reach only a project’s maintainers and cover only their code?

OSS Scanner is designed to share vulnerabilities, so it’s critical it only reports findings to the people who develop and maintain the code.

Every sign-up request is reviewed by a human, who will work to confirm that the request comes from a GitHub account or email belonging to a core maintainer, and we validate that the security contact we send our reports to is indeed a security contact for the project (e.g., because it is listed in `SECURITY.md` or similar). Where we're uncertain, we may contact the project through other means or use independent data sources to confirm. We verify again before any results are sent, so only maintainers who remain eligible receive results. If a project's maintainers or security contact should change, a maintainer can update the sign-up PR with the correct address. We’ll review the change through the same process.

At sign up, we manually validate that the Dockerfile configures the intended repository and is only scoped to the given project. Before sending out reports our harness automatically verifies that each report corresponds to a vulnerability in the given target (vs. any dependencies). Any time a Dockerfile changes between runs, we review the changes before the subsequent runs, so the code being scanned stays scoped to the project.

### How is the data secured?

We follow the same practices as how we hold and manage vulnerabilities found as part of our standard CVD process. Reports are held in an isolated locked-down cloud project available only to Anthropic security staff who need access to reports, in order to develop the scanner and run the program. We run scanning agents only after fully disabling Internet access inside of hardened sandboxes.

### How does this differ from [Claude Security](../../product/claude-security.md)?

Claude Security is our commercial offering that enables users to find and fix vulnerabilities in their source code. It allows enterprise users to easily bring the power of Claude Mythos into their software development lifecycle.

OSS Scanner aims to give open-source maintainers a larger defensive advantage given how critical they are to all other software:

- We use a variety of harnesses and techniques to scan code. We apply additional token-hungry and experimental harnesses to find even deeper bugs.
- We cover the full cost.

### What other support do you offer maintainers?

Our [Cyber Verification Program](../../news/2026/cyber-verification-program.md) makes advanced cyber capabilities and reduced blocking classifiers available to defenders. The Defense Access tier should work for most maintainers as it lets you validate bugs such as those from OSS Scanner, including with proof-of-concept exploits.

We also offer maintainers [Claude for OSS](https://claude.com/contact-sales/claude-for-oss), which provides free Claude Ultra subscriptions to help you remediate vulnerabilities and improve your project.

*This project is a collaboration between Anthropic’s Frontier Red Team and Safeguards Research team.*

**Changelog**

- December 22, 2026: Added how to receive reports via GitHub Security Advisories, select minimum severity, and provide report and patch guidelines. Added expectations for projects with unaddressed issues.
- October 13, 2026: Added further explanation on the eligibility criteria and how we ensure reports only reach maintainers covering their own code.
- October 8, 2026: Launched OSS Scanner.
