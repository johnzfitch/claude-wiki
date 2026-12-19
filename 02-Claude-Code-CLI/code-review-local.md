---
title: "Review locally with /code-review - Claude Code Docs"
source_url: "https://code.claude.com/docs/en/code-review-local"
category: "02-Claude-Code-CLI"
fetched_at: "2026-12-19T06:26:09Z"
last_modified: "Sat, 19 Dec 2026 06:24:36 GMT"
tags: ["claude-code"]
---

## On this page

Back to top

- [Choose what to review](#choose-what-to-review)
- [What the review reads and edits](#what-the-review-reads-and-edits)
- [How findings are reported](#how-findings-are-reported)
  - [Show nits and pre-existing bugs](#show-nits-and-pre-existing-bugs)
- [Tune effort and arguments](#tune-effort-and-arguments)
  - [Post findings to a GitLab merge request](#post-findings-to-a-gitlab-merge-request)
  - [Text after the effort level and flags](#text-after-the-effort-level-and-flags)
- [Run in the foreground](#run-in-the-foreground)
- [Let Claude start the review](#let-claude-start-the-review)
- [Escalate to ultrareview](#escalate-to-ultrareview)
- [Measure reviews with /eval-builder](#measure-reviews-with-%2Feval-builder)
- [Change or build on the review](#change-or-build-on-the-review)
- [Related resources](#related-resources)

On-demand reviews

# Review locally with /code-review

Copy pageCopy page

Run `/code-review` in a Claude Code session to find bugs in your branch’s changes, point the review at a pull request or path, and have Claude apply the fixes.

Copy pageCopy page

`/code-review` is a command you type at the Claude Code prompt, in the session where you’re working. Claude reviews the changes on your branch, looks for correctness bugs, and reports what it found in your conversation. The command works on any plan. The review runs in your own session, so it counts toward your plan’s usage or API billing the same way the rest of the session does.

To have every pull request in a repository reviewed automatically on GitHub, see [Code Review](code-review.md), a managed service that an Owner or [Claude Ship admin](claude-ship.md#delegate-claude-ship-administration) turns on.

`/review` is an alias of `/code-review`.

1

Run /code-review

Run the command:

```python
/code-review
```

With no target, the review covers the changes on your current branch. To point the review at a pull request, another branch, a path, or a range of commits instead, see [Choose what to review](#choose-what-to-review).You can also add flags:

- `--fix`: also asks Claude to apply the findings to your working tree after the review. Its edits go through your [permission mode](permission-modes.md).
- `--comment`: posts the findings on a GitHub pull request as inline comments, or on a [GitLab merge request](#post-findings-to-a-gitlab-merge-request) as a single note

2

Keep working

In a terminal session, the review runs as a background [subagent](../09-Agents-Patterns/sub-agents.md) with its own context window, so it doesn’t fill your conversation. The findings arrive in your conversation when the review completes.

3

Act on the findings

Ask Claude to fix what the review found. With `--fix` or `--comment`, Claude applies or posts the findings as part of the review, and you may be asked to approve its edits.

## [](#choose-what-to-review)Choose what to review

To review something other than your current branch, type a target after the effort level and any flags. Claude receives that text as the review target. A target can be a pull request number, a branch name, a file path, or a Git revision range. The following table shows what to type for common targets:

| To point the review at | Type |
|:---|:---|
| Your current branch and uncommitted changes | `/code-review` |
| Your last 15 commits | `/code-review HEAD~15..HEAD` |
| One branch against another | `/code-review main...my-feature` |
| A single commit, where `abc1234` is the commit’s hash | `/code-review abc1234^..abc1234` |
| A pull request by number | `/code-review 1234` |
| A file or directory path | `/code-review src/auth` |

With no target, `/code-review` reviews your branch’s commits ahead of your `origin` remote’s default branch, plus your uncommitted changes to tracked files. These cases change which commits it reviews:

- **Branch stacked with Graphite or git-town**: Claude Code v2.1.347 or later compares against the parent branch when it detects the stack.
- **Any other case, on Claude Opus 5 at `medium` or `high` [effort](#tune-effort-and-arguments)**: the review compares against your branch’s upstream, so it skips commits you already pushed there. To review the whole branch, pass a target such as `main...my-feature`.

With `ultra`, Claude Code reads the target differently, as [Text after the effort level and flags](#text-after-the-effort-level-and-flags) describes.

## [](#what-the-review-reads-and-edits)What the review reads and edits

Check these before you run a review, especially with `--fix`:

- **Edits**: without `--fix`, the review’s instructions ask Claude for a report only. With `--fix`, they also ask it to apply the findings to your working tree. Either way, any edit goes through your permission mode.
- **Rewinding**: a background review applies its `--fix` edits outside your session’s [checkpoints](checkpointing.md#subagent-edits-not-restored). After one, `/rewind` restores only the files Claude had already edited in your conversation. The review’s edits to other files stay, so use git to revert them. When the review [runs in the foreground](#run-in-the-foreground), it edits your working tree during your own turn, so `/rewind` restores its edits as usual.
- **`CLAUDE.md`**: the review follows your `CLAUDE.md`, including in a non-interactive `-p` run.
- **Root `REVIEW.md`**: the review follows the root [`REVIEW.md`](code-review-customize.md#use-review-md-for-review-only-rules) from your `origin` remote’s default branch, as of your last fetch. Requires Claude Code v2.1.333 or later.
- **Subdirectory `REVIEW.md` files**: when you pass a commit range or omit the [target](#choose-what-to-review), the review also follows the default branch’s `REVIEW.md` files in [most subdirectories](code-review-customize.md#when-a-subdirectory-review-md-doesnt-apply) with committed changes. Requires Claude Code v2.1.334 or later.

## [](#how-findings-are-reported)How findings are reported

Claude reports the findings as text in the reply in both of these runs:

- In a terminal session, where `/code-review` runs the review as a [forked subagent](../08-Plugins-Skills/skills.md#run-skills-in-a-subagent)
- In a `-p` run with text or JSON output

In a host application that requests the findings list, such as the [desktop app](../16-Mobile-Desktop/desktop.md#review-your-code), Claude reports the review’s findings through the [`ReportFindings` tool](tools-reference.md) instead. A host request applies at every effort level. When Claude fixes reported findings later in the session, it reports them again. Claude Code then marks each finding in the updated findings list as fixed, skipped, or no change needed. A finding can have one of these severities, from most to least severe:

| Severity | Meaning |
|:---|:---|
| Important | A bug that should be fixed before merging, because the reviewed change adds it or makes it worse |
| Pre-existing | A bug already in the codebase that the change leaves as it was |
| Nit | A minor issue worth fixing: code that breaks a `CLAUDE.md` rule, or a bug that harms nobody, such as a misleading log message |

### [](#show-nits-and-pre-existing-bugs)Show nits and pre-existing bugs

Below `max` [effort](#tune-effort-and-arguments) on [Fable models](model-config.md#work-with-fable) and Claude Opus 5.5 or later, `/code-review` hides pre-existing bugs and minor issues called nits by default. To include those findings, run `/code-review --include-nits --include-pre-existing`. This default applies in the terminal, and from Claude Code v2.1.347 with [`claude -p`](headless.md) and the [Agent SDK](../05-Agent-SDK/agent-sdk-overview.md). From v2.1.348, it also applies in the [VS Code extension](../03-IDE-Integrations/vs-code.md), the [desktop app](../16-Mobile-Desktop/desktop.md), and [cloud sessions](claude-code-on-the-web.md). A nit or pre-existing bug still appears if Claude marks it as a security problem or a [`REVIEW.md`](code-review-customize.md#use-review-md-for-review-only-rules) violation. In a `claude -p` run with text or JSON output, Claude marks these findings in the reply text with a `category` of `security` or `review-md`.

## [](#tune-effort-and-arguments)Tune effort and arguments

Beyond `--fix` and `--comment`, the command takes these flags:

- `--post`: on an `ultra` cloud review of a `github.com` pull request, preselects posting the finished findings to the PR in the launch dialog. See [Post findings to the pull request](ultrareview.md#post-findings-to-the-pull-request). Requires Claude Code v2.1.227 or later.
- `--max-findings <n>`, `--max-findings all`, or `--max-findings default`: reports up to `n` findings in place of the review’s usual limit, or lifts the limit with `all`. If the review reports through the `ReportFindings` tool, it reports at most 32. Later reviews reuse the value you typed until you pass `--max-findings default`, but a value passed in a non-interactive `-p` run isn’t remembered. Requires Claude Code v2.1.288 or later.
- `--include-nits` and `--include-pre-existing`: show the [nits and pre-existing bugs](#show-nits-and-pre-existing-bugs) that a review hides by default. Pass one or both. Requires Claude Code v2.1.339 or later.

Pass an [effort level](model-config.md#adjust-effort-level) to trade coverage for confidence. At `low`, the review reports the findings it’s most confident in, so you see fewer false positives. From `medium` through `max`, the review broadens coverage. When you don’t type a level, the review reuses the last level from `low` through `max` you typed, even in an earlier session. Claude Code shows a notice such as `Reusing high effort, the level you typed last time`. These rules decide which level a run uses:

- **Typing a level**: a level you type, like `/code-review high`, changes what later runs reuse
- **Non-interactive runs**: a level you pass in a non-interactive `-p` run doesn’t update the remembered level
- **`ultra`**: the review neither uses nor updates the remembered level
- **No level ever typed**: the review uses the session’s current effort

### [](#post-findings-to-a-gitlab-merge-request)Post findings to a GitLab merge request

When you pass `--comment` for a GitLab merge request, Claude Code posts the findings through GitLab’s `glab` CLI. Requires Claude Code v2.1.257 or later. When `glab` isn’t installed, Claude prints the findings in the terminal instead. Pass the merge request as its URL or a `!123` reference. Claude Code treats a bare number or branch name as a merge request only when the checkout’s origin is on `gitlab.com`. On a self-managed GitLab instance, pass the URL or `!123` form.

### [](#text-after-the-effort-level-and-flags)Text after the effort level and flags

After the effort level and flags, Claude Code reads the rest of the line as the review target. The `ultra` argument changes that reading:

- **With `ultra`**: Claude Code reads a single word as a base branch or PR number. Longer text that doesn’t name a branch or PR becomes [a note attached to the review](ultrareview.md#pass-a-request-in-plain-words). `/code-review ultra check my auth changes` reviews your current branch, and Claude relates the findings to your note.
- **Without `ultra`**: everything left is the review target, even when it starts with another command name. `/code-review /fix-issue 123` reviews with `/fix-issue 123` as target text instead of loading `/fix-issue` as a second [stacked skill](../08-Plugins-Skills/skills.md#stack-several-skills-in-one-message).

## [](#run-in-the-foreground)Run in the foreground

To make the review run in the foreground, do one of these:

- Run it in non-interactive mode, with the `-p` flag or the Agent SDK. Claude Code waits for a local review and includes the findings in the response. For a cloud review, see [Run ultrareview non-interactively](ultrareview.md#run-ultrareview-non-interactively).
- Set [`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`](env-vars.md) to `1`, which also turns off other background task features
- Run `/code-review` again while an earlier review is still in progress

## [](#let-claude-start-the-review)Let Claude start the review

Claude can start `/code-review` on its own, without you typing the command:

- **When you ask in plain language**: ask Claude to review your changes and it can run the skill
- **From a scheduled task**: a [session-scoped scheduled task](scheduled-tasks.md) with `/code-review` as its prompt runs the review

A session-scoped scheduled task never launches the [cloud review](#escalate-to-ultrareview), so schedule `/code-review` without the `ultra` argument. To stop both Claude and scheduled tasks from starting the review while keeping `/code-review` available for you to type, add a [`skillOverrides`](../08-Plugins-Skills/skills.md#override-skill-visibility-from-settings) entry to a [settings file](settings.md#where-settings-live) such as `~/.claude/settings.json`:

```python
{
  "skillOverrides": {
    "code-review": "user-invocable-only"
  }
}
```

## [](#escalate-to-ultrareview)Escalate to ultrareview

`/code-review ultra --fix` runs the deeper [ultrareview](ultrareview.md) in the cloud, then asks Claude to apply its findings to your working tree when they arrive back in your session. Ultrareview uses its own scope:

- **What it compares**: your current branch against the repository’s default branch, plus uncommitted and staged changes in the working tree
- **Sensitive files**: for uncommitted changes to files named like credentials or keys, such as `.env` and `*.tfvars` files, Claude Code follows the rules for [uploading a local repository to a cloud session](claude-code-on-the-web.md#send-local-repositories-without-github)
- **A different base**: pass a branch name, such as `/code-review ultra develop`, to compare against a different base

When the target is a `github.com` pull request, you can have Claude [post the finished findings to the PR](ultrareview.md#post-findings-to-the-pull-request) as a comment from your GitHub account. Requires Claude Code v2.1.227 or later.

Ultrareview requires authentication with a claude.ai account, among [other requirements](ultrareview.md#requirements). You can’t run it if your organization has enabled Zero Data Retention, has the [HIPAA configuration](hipaa-setup.md) applied to Claude Code and Cowork, or uses [customer-managed encryption keys](../04-API-Reference/Other/manage-claude-cmek.md) (CMEK). To review your changes locally, run `/code-review`.Ultrareview isn’t available on Amazon Bedrock, Google Cloud’s Agent Platform, or Microsoft Foundry. If you run `/code-review ultra` on those providers, Claude Code runs a local review in your session instead.

To run a cloud review from a script or CI job, use the [`claude ultrareview` subcommand](ultrareview.md#run-ultrareview-non-interactively), which waits for the findings and prints them to stdout.

## [](#measure-reviews-with-/eval-builder)Measure reviews with `/eval-builder`

To find out which of your repository’s past bugs `/code-review` catches, or to test a `REVIEW.md` change before you merge it, run [`/eval-builder`](eval-builder.md).

## [](#change-or-build-on-the-review)Change or build on the review

`/code-review` is a [bundled skill](../08-Plugins-Skills/skills.md#bundled-skills): its instructions are built into Claude Code, so there is no `SKILL.md` file on disk to open or edit. To give reviews project rules to follow, add them to a [`REVIEW.md` file](#what-the-review-reads-and-edits). To go further, start from one of these pages:

- **Replace the command**: write a project or personal skill named `code-review` to replace `/code-review`. See [Resolve skills that share a name](../08-Plugins-Skills/skills.md#resolve-skills-that-share-a-name).
- **Build your own reviewer**: write a reviewer [subagent](../09-Agents-Patterns/sub-agents.md) or a review [skill](../08-Plugins-Skills/skills.md)
- **Use a neighboring command**: [`/simplify`](commands.md) reviews for cleanup only and applies its fixes, and [`/verify`](commands.md) runs your app to confirm a change works

## [](#related-resources)Related resources

- [Code Review](code-review.md): the managed service that reviews every pull request on GitHub for your organization
- [Ultrareview](ultrareview.md): setup, limits, and cost of the deeper cloud review
- [Commands](commands.md): the one-line reference for `/code-review`, `/review`, `/simplify`, and `/verify`
- [Skills](../08-Plugins-Skills/skills.md): how bundled skills work and how to write your own


Troubleshooting


Test reviews with /eval-builder
