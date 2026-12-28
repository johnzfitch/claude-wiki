---
title: "Technology companies: build a support agent"
source_url: https://assets.claude.ai/brand/artifacts/solutions/enterprise/v5/technology-companies.html
description: "Demo shown on “Claude Enterprise”"
updated: 2026-12-28
---

# Technology companies: build a support agent

New  
Projects New  
Artifacts  
Customize  
More  
Pinned  
Plan the billing API migration  
Recents  
Compare vendor contracts  
Review PR 482 for injection risks  
Summarize trial safety findings  
Draft the credit memo  
Build the support agent  
Dana Okafor  
support-agent/Build the support agent

Build an agent that answers customer questions from our help center and passes the hard ones to a person.

I’ll give the agent a search tool over the help center and a `handoff` tool for anything it shouldn’t answer alone.

just now  
Read 6 files, fetched the help center  
Edited **agent.ts** +32 -0  
src/agent.ts

```
  8 +const agent = query({
  9 + prompt: message,
 10 + options: {
 11 + systemPrompt: SUPPORT_RULES,
 12 + allowedTools: ['searchHelp', 'handoff'],
 13 + },
 14 +})
 15 return stream(agent)
```

It’s running. Try it in the preview.

just now  
Auto  
Opus  
Extra high  
localhost:3000/help  
Help

Can I change my plan in the middle of a billing cycle?

Yes. Upgrades start right away and you pay only the difference. Downgrades start on your next billing date. Changing your plan

And if I was charged twice?

That needs a billing specialist. Connecting you now.

Passed to a person, with the chat attached

How do I add seats?

Where are my invoices?

Type a message  
Open preview
