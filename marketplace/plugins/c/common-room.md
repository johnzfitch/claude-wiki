---
title: "Common Room"
source_url: https://claude.com/marketplace/plugins/common-room
description: "Turn Common Room into your GTM copilot. Research accounts and contacts, prep for calls with attendee profiles and talking points, and draft personalized outreach across email, LinkedIn, and phone."
updated: 2026-12-28
---

# Common Room

Turn Common Room into your GTM copilot. Research accounts and contacts, prep for calls with attendee profiles and talking points, and draft personalized outreach across email, LinkedIn, and phone.

[Add to Claude](https://claude.ai/plugins/id/5ec4a7e0-988b-444f-af8b-a699c22be995%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/desktop/customize/plugins/new?marketplace=anthropics/knowledge-work-plugins&plugin=common-room)
- **Categories:** Sales, Contacts and leads, Databases, Email and messages
- **Source:** [GitHub](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/partner-built/common-room)
- **Listed:** February 2026
- **More info:** [Privacy policy](https://www.commonroom.io/privacy-policy/)

Turn Common Room into your GTM copilot. Research accounts and contacts, prep for calls with attendee profiles and talking points, and draft personalized outreach across email, LinkedIn, and phone. Build targeted prospect lists, generate weekly briefings for every upcoming call, and create strategic account plans — all grounded in real signal data from product usage, engagement and intent signals, so every output reflects what's actually happening in your accounts.

**Call Prep:**  
Pull together a company snapshot, attendee profiles, recent signals, and talking points before any meeting.

**Account & Contact Research:**  
Look up any account or contact and get a clear picture — buying signals, activity history, scores, CRM data, and enrichment from RoomieAI and Spark.

**Compose Outreach:**  
Draft emails, call scripts, and LinkedIn messages grounded in a contact's real activity and signals.

**Prospecting:**  
Build prospect lists by industry, size, location, or signal activity — find net-new companies or surface warm contacts in existing accounts.

**Weekly Prep Brief:**  
Generate a briefing covering every external call in the next seven days — company context, attendee profiles, signal highlights, and recommended objectives.

## What’s included

### Connectors

- **Common Room**: Connects to mcp.commonroom.io
  - Plugin URL: `https://mcp.commonroom.io/mcp`
  - Sign-in: Required
  - Tools: `commonroom_get_catalog`, `commonroom_list_objects`, `commonroom_create_object`, `commonroom_update_object`, `commonroom_submit_feedback`, `commonroom_create_segment`, `commonroom_update_segment`, `commonroom_list_action_destinations`, `commonroom_get_message_drafts`, `commonroom_enroll_in_sequence`, `commonroom_push_contacts`, `commonroom_list_action_logs`, `commonroom_list_workflows`, `commonroom_query_analytics`

### Skills

- **account-research**: Research a company using Common Room data, including companies not yet in your workspace. Triggers on 'research [company]', 'tell me about [domain]', 'pull up signals for [account]', 'what's going on…
- **call-prep**: Prepare for a customer or prospect call using Common Room signals, and log what came out of it afterwards. Triggers on 'prep me for my call with [company]', 'prepare for a meeting with [company]', 'wh…
- **compose-outreach**: Generate personalized outreach messages using Common Room signals, and enroll the contact in a sequence when the seller wants to send. Triggers on 'draft outreach to [person]', 'write an email to [nam…
- **contact-actions**: Act on a set of contacts — named contacts, a segment, a filter, or everyone showing a signal: build and clean the audience, preview it, then enroll them in a sequence or Salesforce campaign, add them…
- **contact-research**: Research a specific person using Common Room data, including people not yet in your workspace. Triggers on 'who is [name]', 'look up [email]', 'research [contact]', 'is [name] a warm lead', 'what does…
- **manager-report**: Help a sales manager see how their team uses Common Room — a weekly or monthly team snapshot, 1:1 prep for one rep, coaching flags (inactive, researching but not sending, task backlog), which plays th…
- **prospect**: Build targeted account or contact lists using Common Room's Prospector, and save the ones that fit to Common Room and a segment. Triggers on 'find companies that match [criteria]', 'build a prospect l…
- **roi-attribution**: Tie Common Room rep activity to Salesforce outcomes (opportunities, pipeline, closed won). Agrees the customer's definitions first (stages, opp types, amount, match rule, timing), then counts outcomes…
- **watchlist**: Monitor the seller's accounts and champions for what changed since the last check — intent and web visits, score jumps, new people engaging, hiring and news, opportunity changes, buyers who left, cham…
- **weekly-prep-brief**: Generate a comprehensive weekly briefing for all external calls in the next 7 days. Triggers on 'weekly prep brief', 'prepare my week', 'what calls do I have this week', 'Monday prep', or any weekly p…

### Commands

- **/generate-account-plan**: Generate a comprehensive strategic account plan
- **/weekly-brief**: Generate a weekly prep briefing from your calendar and Common Room
