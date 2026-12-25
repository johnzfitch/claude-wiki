---
title: "Fix a reported bug with a draft PR"
source_url: https://academy.claude.com/use-cases/fix-a-reported-bug-with-a-draft-pr
description: "Hand a bug report to Claude Tag in its thread. It reproduces the bug, fixes it and opens a draft pull request for an engineer to review."
---

# Fix a reported bug with a draft PR

A bug reported in an engineering channel often stays open until an engineer can set planned work aside, reproduce it and find the cause. That investigation is usually most of the work, and the change itself is small.

With Claude Tag in the channel and the repository connected, reply to a report. Claude reproduces the bug, finds the cause and opens **[a draft pull request](../../claude-apps/claude-tag/users/use-cases/work-with-github.md)**. It posts its progress in the thread, where **[anyone on the team can ask for a different approach](../../claude-apps/claude-tag/concepts/how-it-works.md#reply-in-the-thread-to-steer)**. It works on its own copy of the code under its own GitHub account, so branch protection and review apply. An engineer decides whether it merges.

## Set up

- **Ask in the right spot:** [The bug report's thread](../../claude-apps/claude-tag/concepts/how-it-works.md#reply-in-the-thread-to-steer). In any channel that has the GitHub connection. Claude uses the report and its reproduction steps.
- **Give Claude the right tools:**
  - **GitHub:** Connected to the channel with the repository the bug is in.
  - **Datadog or Sentry:** If connected, Claude can read the error behind the report.

> **Make sure Claude is in the channel:** `/invite @Claude`.
>
> **Check what tools are connected:** `@Claude what can you access from this channel?`
>
> For help, ask your admin or visit our [troubleshooting docs](../../claude-apps/claude-tag/users/troubleshooting.md).

## What to ask Claude, and what it does

When a bug report comes in, reply in its thread and ask Claude to reproduce and fix it. Tell it which repository, and when to stop, such as once a draft PR is open and CI passes.

Claude's first reply is a checklist that it updates as it works, so you can check in and see Claude's progress. When it finishes, it posts the message below:

> *In #eng-bugs, in a thread*
>
> **Maya (10:12):** Export bug: records created after March 1 come out of the JSON export without created_at. Steps: create a record dated after March 1, run the export, open the file.
>
> **You:** @Claude in acme/data-pipeline, reproduce the bug in this thread, fix it, and open a draft PR.  
> Done means CI is green and the PR links back here.
>
> **Claude:**
>
> I reproduced it on commit b4f8c2d. Exporting any record created after March 1 writes the JSON file without `created_at`. *(Maya's report)*
>
> The cause is the export schema in `export/schema.py`, which has no mapping for `created_at`, so the writer skips it. The field was added to the model in #812 and the schema was not updated. *(export/schema.py)*
>
> I added the mapping and a test. `test_export_fields` now fails without the fix and passes with it. CI is green on all suites, and draft PR #847 links back to this thread. *(#847)*
>
> It stays a draft until a person marks it ready for review. Tell me here if you want the approach changed and I will update the same PR.
>
> - **#847 · Add created_at to the export schema** (Draft): acme/data-pipeline · linked to this thread

Claude opened the pull request under its own GitHub account, so your branch protection and review rules apply to it.

Before anyone merges, read the changed code in the pull request and check that the new test covers the reported case.

## Follow ups

### Correct the approach in the thread

Anyone in the thread can ask for a change, without tagging Claude again, and Claude updates the same pull request ([reply in the thread to steer](../../claude-apps/claude-tag/concepts/how-it-works.md#reply-in-the-thread-to-steer)). Leo, who owns the export code, replies in the thread:

> *In #eng-bugs, in a thread*
>
> **Leo:** One thing: read the field list from export/fields.py, not a constant. We centralized it last sprint.
>
> **Claude (11:04):**
>
> Switched the schema to read the field list from `export/fields.py`, updated the test to cover it, and pushed to the same branch, so #847 is refreshed. *(export/fields.py)*

### Have Claude follow a pull request

Claude can [follow a pull request](../../claude-apps/claude-tag/users/proactivity.md#follow-a-pull-request), whoever opened it, and post each CI result in the thread. Ask it to tag you only when a check fails.

> *In #eng-bugs*
>
> **You:** @Claude watch PR #482 in acme/data-pipeline. When CI finishes, post the result here, and tag me if anything failed.
>
> **Claude (3:12 PM):**
>
> CI finished on #482 at 3:12 and every check passed, so I am not tagging anyone. It is ready for review. *(#482)*
>
> - **#482 · Retry exports on timeout**: acme/data-pipeline · CI passed · ready for review

### Have Claude act on every new report

With Respond automatically on for the channel, Claude can act on new reports without a tag ([standing work](../../claude-apps/claude-tag/users/proactivity.md#set-up-standing-work)). Send the message below once, and Claude tries to reproduce each new bug report. It posts a draft pull request, or what it tried.

> *In #eng-bugs*
>
> **You:** @Claude remember for this channel: when a bug report is posted here, try to reproduce it. If you can, open a draft PR and tag the area owner; if you can't, reply with what you tried.

### See what standing instructions the channel has

Claude lists a channel's standing instructions when asked, so you can [change or stop one](../../claude-apps/claude-tag/users/proactivity.md#manage-standing-work).

> *In #eng-bugs*
>
> **You:** @Claude what do you remember about this channel, and what routines do you have set up here?

### Ask for a diagnosis only

You decide how far Claude goes. Ask for the cause only, and Claude posts its findings in the thread without changing code or opening a pull request.

> *In #eng-bugs, in a thread*
>
> **You:** Why is this failing? Trace it to a cause and post what you find. Diagnosis only, no fix.

## Tips

### Give Claude the repository and a clear stopping point

Prior to your first message, Claude has no copy of your code when a thread starts. Once you name the repository in your messages Claude clones it. Tell it when to stop, such as once CI passes, so it knows when the fix is finished.

### Teach Claude your repository's conventions once

Claude can follow conventions for a repository every time it works there, such as where files go or what a pull request must include ([make repo conventions stick](../../claude-apps/claude-tag/users/good-habits.md#teach-claude-something-that-sticks)).

## Related resources

- Learn more in the [Introduction to Claude Tag](https://academy.claude.com/courses/introduction-to-claude-tag) course.
- [Get started with Claude Tag](../../claude-apps/claude-tag/users/getting-started.md): add @Claude to a channel and see what it can read there.
- [Fix bugs](../../claude-apps/claude-tag/users/use-cases/fix-bugs.md): the Claude Tag docs page this use case is based on.
