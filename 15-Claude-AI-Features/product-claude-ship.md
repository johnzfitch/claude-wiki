---
title: "Claude Ship | Automate pull requests review and fixes"
source_url: "https://www.claude.com/product/claude-ship"
category: "15-Claude-AI-Features"
fetched_at: "2026-12-09T06:24:21Z"
last_modified: "Wed, 09 Dec 2026 06:17:51 GMT"
tags: ["claude-ai", "claude-code"]
---

# Claude Ship

PRs that keep up with your code

Open a pull request and get back to building. Claude can now review pull requests, handle fixes, and apply your team’s approval policy. Developers spend time on what needs human judgment.

[Turn on Claude Ship](https://claude.ai/admin-settings/claude-ship)[Read documentation (opens in new tab)](../02-Claude-Code-CLI/claude-ship.md)

Claude Ship is available in beta to Claude Team and Enterprise plans. [Compare plans.](../17-Billing-Plans/pricing.md#team-&-enterprise)

Not an admin? Try `/ship` in Claude Code

- 

  > “We have had numerous cases where Claude Code Review caught real issues before a human reviewer got to the pull request, and PR Steward helped the contributor fix them. Our reviewers were already using Claude Code to keep up with the volume, so having Code Review, PR Steward and Claude Approvals start automatically when a pull request opens makes that simpler. We keep a human in the loop, and the human’s time now goes to the changes that need it.”

  Vatsal Bhatt, Director of Engineering

- 

  > “PR Steward is helping teams in our pilot spend less time working through code review feedback and more time building. We can tailor it to our teams’ processes, including how it suggests changes and organizes feedback. That flexibility has made it a useful part of the development workflow.”

  Alex Devkar, Senior Vice President, Engineering and Analytics

## Capabilities

Put Claude Ship to work after a pull request opens. It reviews the code, works on bugs and failing checks, then brings in your team to sign off where your policy calls for it.

Code Review

### Code review your team can trust

Code Review uses multiple agents to find bugs that can break production. It posts findings that state the problem, the trigger, and the fix in a few sentences.

- Quick, standard, and deep review levels by repo
- Findings ranked Important, Nit, or Pre-existing
- Tune what gets flagged with REVIEW.md

[Explore Code Review](product-code-review.md)

PR Steward (Beta)

### Red PRs back to green

PR Steward works on review feedback, failing checks, and merge conflicts in the cloud, so review doesn’t wait for a developer to come back. PR Steward is designed to leave approving and merging to your team. Use branch protection to require the approvals you want before anything merges.

- Acts on feedback from Code Review, other review tools, and human reviewers
- Keeps pull requests up to date as the main branch changes
- Starts on its own, or only when a developer asks

Approvals (Beta)

### Your rules decide who signs off

Write your policy as a file in your repo. Claude can approve routine changes where your policy allows, and riskier ones can wait for the people you name.

- Go beyond file paths with classifiers you define
- Set how many people each change needs
- Require a person on sensitive code, and choose whether the author counts

## How to get started with Claude Ship

Add one agent at a time, starting on one repo.

[Read documentation (opens in new tab)](../02-Claude-Code-CLI/claude-ship.md)

### Start with Code Review

Connect a GitHub repo and set a monthly spend limit. See your average cost per review, then add more repos.

[Read the setup guide (opens in new tab)](../02-Claude-Code-CLI/code-review-setup.md)

### Add PR Steward

Start in Manual mode, where a developer comments `@claude steward` to start it. Turn it on by default once your team trusts it.

### Add your approval policy and expand across your organization

Start in observe mode, where Claude Approvals posts its decision but approves nothing. When it matches your reviewers, enforce it, require the check in GitHub, and add more repos.

Solving code review at Anthropic

If Claude writes most of the code, who reviews it?

[Read more (opens in new tab)](https://claude.dev/blog/solving-code-review-at-anthropic/)

## Not an admin? Start your own pull requests in Claude Code with /ship

Run `/ship` in Claude Code on a change you’ve made. Claude reviews your change and works on feedback and failing checks to help get it ready to merge. What can merge depends on your permissions and your repository’s branch rules. When your team wants this under one policy, an admin can turn on Claude Ship.

[Read documentation (opens in new tab)](../02-Claude-Code-CLI/ship-command.md)

Claude Code for Enterprise

Security, admin controls, and spend management for engineering orgs.

[Explore Enterprise](product-claude-code-enterprise.md)

## FAQs

### What is Claude Ship?

Claude Ship helps automate pull requests on GitHub. Three agents do the work: Code Review, PR Steward, and Claude Approvals. They can review PRs, work on fixes, and approve the ones that your team’s policy allows, whether a person or a coding agent wrote the code. Claude Ship uses AI and may miss bugs, security vulnerabilities, or other issues.

### How is Claude Ship different from Claude Code?

Claude Code helps a developer write code. Claude Ship works after the pull request opens, in the repos you turn it on for. Using Claude Ship does not require using Claude Code.

### Do we have to adopt all agents?

No. You adopt each one separately, repo by repo. One dependency: an approval policy that uses Claude’s review also runs Code Review on that repo.

### We already use Code Review. What changes?

Nothing, until you add one of the new agents. PR Steward stays off until an admin turns it on, and Claude Approvals runs only on repos with a policy file. If that policy uses Claude’s review, it decides when Code Review runs on that repo. Policies that use Claude’s review start billed Code Reviews, in observe mode too.

### Who decides which changes need a person?

Your team, in the policy file. It says which changes need a person, how many, and whether Claude’s approval counts.

### Who can use Claude Ship?

Claude Team and Enterprise customers using GitHub. It’s not available to organizations with Zero Data Retention, the HIPAA configuration, or customer-managed encryption keys. Find more detailed information in our documentation.

### How is it priced?

Claude Ship is usage-based. Admins can set spend limits for Code Review and PR Steward. To size it, pilot on a few repos with caps set first. Claude Approvals has no base charge, but classifiers in a policy are billed on the tokens they use, and a policy that uses Claude’s review triggers a billed Code Review, even in observe mode.

Introducing Claude Ship

Claude can now review pull requests, handle fixes, and apply your team’s approval policy.

[Read more](https://www.claude.com/resources/articles/introducing-claude-ship)

Introducing Claude Ship

Claude can now review pull requests, handle fixes, and apply your team’s approval policy.

[Read more](https://www.claude.com/resources/articles/introducing-claude-ship)

Merged+41 −58

Tidy dashboard filters

Review required+142 −38

Add proration to plan upgrades

Review required+12 −9

Fix flaky checkout test

Approved+6 −6

Update empty-state copy

Review required+3 −1

Bump session timeout

## Reviews, fixes, and approvals on your terms

[Turn on Claude Ship](https://claude.ai/admin-settings/claude-ship)[Read documentation (opens in new tab)](../02-Claude-Code-CLI/claude-ship.md)

Review required+3 −1

Bump session timeout

Approved+6 −6

Update empty-state copy

Review required+142 −38

Add proration to plan upgrades

Approved+24 −2

Index invoices by account

Merged+41 −58

Tidy dashboard filters

Changes requested+3 −1

Bump session timeout

Merged+216 −173

Migrate billing cron

Merged+87 −14

Retry webhook delivery

Merged+12 −9

Fix flaky checkout test

Review required+12 −9

Fix flaky checkout test
