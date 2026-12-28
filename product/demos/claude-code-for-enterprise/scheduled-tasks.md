---
title: "Scheduled tasks"
source_url: https://assets.claude.ai/brand/artifacts/claude-code-for-enterprise/scheduled-tasks.html
description: "Demo shown on “Claude Code for Enterprise”"
updated: 2026-12-28
---

# Scheduled tasks

Scheduled tasks **Keep dependencies current**  
Active

## Keep dependencies current

Next run Monday at 7:00 AM

---

### History

- **Update dependencies** Just now PR #4821
- **Patch the HTTP client advisory** Yesterday PR #4790
- **Review a new dependency** 3 days ago PR #4762

### Instructions

Check our dependencies for new releases. Update what is safe, run the tests, and open a pull request. Then post a summary in #eng-platform.

### Repeats

Weekdays at 7:00 AM

### Triggers

API  
GitHub · acme/payments-api Pull request: Opened

### Runs with

acme/payments-api  
S Slack  
Opus 5.5

### Details

Created by Nathan Wilson  
**Update dependencies**

Check our dependencies for new releases. Update what is safe, run the tests, and open a pull request. Then post a summary in #eng-platform.

I’ll start with what has new releases.

Read 2 files

Three packages have updates. Two are patch releases. The date library has a major version that changes how it parses time zones.

Edited 2 files, ran a command +3 −3  
Used 2 tools

All 148 tests pass. PR #4821 is up, and the summary is in #eng-platform.

Move the major version to its own pull request  
Edited 2 files, ran a command +1 −1  
Used a tool

Done. PR #4821 now has the two patch releases, and the major version is in PR #4822.

Type / for commands  
**Keep dependencies current** Cloud Weekdays at 7:00 AM  
Details

### Running

### Completed

- **Just now** Completed Scheduled
- **Yesterday** Completed API
- **3 days ago** Completed GitHub
