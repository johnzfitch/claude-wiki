---
title: "Code Review"
source_url: https://assets.claude.ai/brand/artifacts/claude-code-for-enterprise/code-review-pull-request.html
description: "Demo shown on “Claude Code for Enterprise”"
updated: 2026-12-28
---

# Code Review

github.com/acme/zoo-web/pull/214  
acme/**zoo-web**  
Pause

## Show the next feeding time #214

Open **nwilson** wants to merge 1 commit into main from next-feeding

Conversation 1  
Commits 1 Checks 1  
Files changed 2  
**nwilson** commented now Author

Shows the next feeding time on each exhibit card.

Test plan: `npm test -- exhibits`, 9 passed  
Generated with [Claude Code](../../claude-code.md)

Claude Code Review Code review in progress... 1 Important 1 Nit 0 Pre-existing In progress Completed

exhibits/schedule.ts

```
 14 export function nextFeeding(exhibit: Exhibit) {
14export function nextFeeding(exhibit: Exhibit, now: Date) {
 15  return exhibit.feedings[0];
15 const upcoming = exhibit.feedings.filter((t) => t > now);
16 return upcoming[0];
```

**claude** Bot commented on line 16

Important Returns nothing after the last feeding of the day. `upcoming` is empty once every feeding time has passed, and the exhibit card reads `.getHours()` on the result.

Why this was flagged

`ExhibitCard.tsx` calls `nextFeeding()` without a check. With the last feeding at 16:00 and `now` at 17:30, `upcoming` is `[]`. The tests in this PR all use a morning `now`.

```
 16 17}
```
