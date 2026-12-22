---
title: "Troubleshoot Claude Approvals - Claude Code Docs"
source_url: "https://code.claude.com/docs/en/approvals-troubleshooting"
category: "02-Claude-Code-CLI"
fetched_at: "2026-12-22T06:27:42Z"
last_modified: "Tue, 22 Dec 2026 06:21:52 GMT"
tags: ["claude-code", "git", "github"]
---

## On this page

Back to top

- [No Claude Approvals check appeared](#no-claude-approvals-check-appeared)
  - [Check your pull request and policy file](#check-your-pull-request-and-policy-file)
  - [Claude left a comment and no Approvals check](#claude-left-a-comment-and-no-approvals-check)
  - [Ask an Owner or Claude Ship admin to check your Claude organization](#ask-an-owner-or-claude-ship-admin-to-check-your-claude-organization)
  - [Check for a GitHub IP allow list](#check-for-a-github-ip-allow-list)
- [Approvals doesn’t pass after you resolve a review thread](#approvals-doesn%E2%80%99t-pass-after-you-resolve-a-review-thread)
- [Approvals passed and GitHub still blocks merging](#approvals-passed-and-github-still-blocks-merging)
- [Fix a policy file that Approvals refuses](#fix-a-policy-file-that-approvals-refuses)
  - [Policy file refusal messages](#policy-file-refusal-messages)
- [A classifier gave no answer or its definition is refused](#a-classifier-gave-no-answer-or-its-definition-is-refused)
- [Related resources](#related-resources)

Claude Approvals

# Troubleshoot Claude Approvals

Copy pageCopy page

Fix a Claude Approvals check that didn’t appear or doesn’t pass, a policy file that Approvals refuses, and a classifier that gives no answer

Copy pageCopy page

[Claude Approvals](approvals.md) is a check on GitHub pull requests that reports who still has to approve. Start here when the check didn’t appear or doesn’t pass, when Approvals refuses a policy file, or when a classifier gives no answer. If the **Claude Approvals** check on your pull request has a title that isn’t covered here, see [Find your approval status and what to do next](approvals-pull-requests.md#find-your-approval-status-and-what-to-do-next).

## [](#no-claude-approvals-check-appeared)No Claude Approvals check appeared

When [Claude Approvals](approvals.md) can’t run, it can post nothing at all.

### [](#check-your-pull-request-and-policy-file)Check your pull request and policy file

Start with the causes that you can check yourself:

| Cause | What to do |
|:---|:---|
| The pull request is a draft | Mark it ready for review |
| The [policy file](approvals-policy.md#where-to-put-a-policy-file) isn’t where Approvals looks | Put it at `.claude/approvals.yml` in the repository’s root, on the default branch, with `version: 1` |
| Nothing has happened since the file merged | Push a commit to the pull request |
| The policy is in observe mode, and the pull request targets a branch other than the default branch | Expect no check, unless the pull request changes a policy or classifier file |
| The policy is enforced, and no rule covers any file that the pull request changes | See [what happens when no rule covers a file](approvals-policy.md#how-rules-combine-into-one-verdict) |

### [](#claude-left-a-comment-and-no-approvals-check)Claude left a comment and no Approvals check

The following table gives the next step for comments Claude posts on your pull request when the **Claude Approvals** check is missing:

| Comment says | What to do |
|:---|:---|
| Approvals “did not run on this change” | Do what the comment says. One cause is a pull request that moves a file into or out of the paths that the policy’s rules cover. Make that move in two pull requests, one that adds the file under its new name and one that removes the old one |
| ”More than one Claude organization is connected to this GitHub account” | Ask an Owner or [Claude Ship admin](claude-ship.md#delegate-claude-ship-administration) of the Claude organization that should run Approvals to click **Connect** next to the repository’s GitHub organization on [**Organization settings \> Claude Ship**](https://claude.ai/admin-settings/claude-ship). Then push a commit |

### [](#ask-an-owner-or-claude-ship-admin-to-check-your-claude-organization)Ask an Owner or Claude Ship admin to check your Claude organization

Ask an Owner or Claude Ship admin to check each of these for your Claude organization:

| What to check | Where |
|:---|:---|
| Whether the organization qualifies | [Availability](approvals.md#availability) |
| Whether the [Claude GitHub App](https://github.com/apps/claude) can access the repository and is linked | [**Organization settings \> Git providers**](https://claude.ai/admin-settings/source-control) |
| Whether Approvals is turned off here | The **Approvals** column and the **Approve** row on [**Organization settings \> Claude Ship**](https://claude.ai/admin-settings/claude-ship) |

### [](#check-for-a-github-ip-allow-list)Check for a GitHub IP allow list


## [](#approvals-doesn’t-pass-after-you-resolve-a-review-thread)Approvals doesn’t pass after you resolve a review thread

If the **Claude Approvals** check doesn’t pass after you resolve a review thread, check whether your policy’s [`findings`](approvals-policy.md#findings) list names you. To close the finding, push a fix, or ask someone on the list to resolve the thread. To add or change the list, edit the [`findings` key](approvals-policy.md#findings) and merge the change. Five minutes after the merge, reopen the thread if it’s still resolved, and have someone on the list resolve it. If the check still doesn’t pass, push a fix.

## [](#approvals-passed-and-github-still-blocks-merging)Approvals passed and GitHub still blocks merging

Read the rule that GitHub’s merge box names. If it asks for a review, GitHub’s branch rules require one that the policy doesn’t, so have someone other than the author approve in a GitHub review. For what GitHub counts, see [Required reviews and CODEOWNERS](approvals-github-rules.md#required-reviews-and-codeowners).

## [](#fix-a-policy-file-that-approvals-refuses)Fix a policy file that Approvals refuses

If the **Claude Approvals** check’s summary names your organization’s policy file, fix that file in the [config repository](approvals-policy.md#organization-policy). This table lists **Claude Approvals** check titles for a refused policy file, and which copy to fix:

| Title | Copy at fault | Messages | What to do |
|:---|:---|:---|:---|
| **This change breaks a policy file** | The pull request’s own | **Policy files in this change**, in the check’s summary | Fix it in this pull request |
| **Default branch policy file cannot be used**, **Default branch policy file must be version 1**, **Default branch policy file is too large** | The root policy file on the default branch | The check’s summary | Fix it in a new pull request from a branch of this repository. Its **Policy files in this change** shows whether the new copy loads. That pull request’s check fails, as every pull request’s check does, in observe mode or enforced. Where the branch requires the check, ask someone who can bypass the branch rules to merge it |
| **A policy file cannot be used** | A directory’s policy file on the default branch | The check’s summary | Fix it as you would the root policy file |

After the fix merges, allow five minutes, then comment [`@claude approvals rerun`](approvals-pull-requests.md#comment-commands-for-approvals) on each open pull request whose check hasn’t updated. On one from a fork, [read the change first and add the latest commit’s full SHA](approvals-pull-requests.md#pull-requests-from-forks-and-outside-contributors).

### [](#policy-file-refusal-messages)Policy file refusal messages

If you see a refusal, fix it, because one refusal makes the whole policy file unusable. Some messages have a fix listed here, by their opening words:

| Message | Fix |
|:---|:---|
| ”no key of this name is read at this place” | Check the key’s spelling and its level against [Top-level keys](approvals-policy.md#top-level-keys) and [Rule keys](approvals-policy.md#rule-keys) |
| ”this names no fact and no usable classifier” | Check the name against the [facts](approvals-policy.md#if). For `repo/<name>`, check that `.claude/classifiers/<name>/def.yml` loads, beside the policy file or in a directory above it |
| ”a condition has no NOT” | Write the opposite operator |
| ”a login goes in single quotes inside a condition” | If the word is a login, put it in single quotes, as in `"pr/opened_by = 'ana-acme'"`. For a bot, write `bot:` and its name with no quotes, as in `"pr/opened_by = bot:dependabot"` |
| ”no local has this name” | Define the local in this file or a policy file above it. Write a login or a team with no `@` |
| ”this is not YAML” | Look near the line that the message names for a quote or bracket that doesn’t close, or a tab. Indent with spaces |

## [](#a-classifier-gave-no-answer-or-its-definition-is-refused)A classifier gave no answer or its definition is refused

To see each [classifier](approvals-classifiers.md) run’s state and the reason for a missing answer, open **Classifier results** in Claude’s comment on the pull request:

- **A run reached its budget**: split the pull request, or raise a `time` or `cost` that is under its [maximum](approvals-classifiers.md#budget)
- **A run had more to read than one run can handle**, for example a large diff: try a smaller pull request

Then read the title of the **Claude Approvals** check. These next steps apply to titles about a classifier:

| Title | What to do |
|:---|:---|
| **A classifier definition is not valid**, or **This change breaks a policy file** where a policy file names the classifier | Fix the definition in this pull request. The refusal messages are under **Policy files in this change** |
| **A classifier’s definition cannot be used** | Fix the definition on the default branch. A pull request that changes it shows why it’s refused |
| **Cannot evaluate: classifier outside advisory** | With a policy file in a subdirectory, some custom classifiers [belong only under `advisory`](approvals-policy.md#policy-files-in-subdirectories). Move the classifier there |
| **repo/change_risk reached its run limit**, with your classifier’s name, or **A classifier reached its run limit** | Push a change to the diff, or comment `@claude approvals rerun` to try again. A rerun can discard every classifier’s result, passing ones too |

## [](#related-resources)Related resources

- [Work with Claude Approvals on a pull request](approvals-pull-requests.md): check titles and comment commands
- [Set up Claude Approvals](approvals-setup.md): requirements, the starter policy, and the required check
- [Claude Approvals policy file reference](approvals-policy.md): the policy file’s keys


Classifiers


Use /ship and /steward
