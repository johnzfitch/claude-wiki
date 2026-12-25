---
title: "Magnific moves creative production from tools to agents with Claude"
source_url: https://claude.com/customers/magnific
description: "Magnific completes 2.5x more creative tasks end to end. Read the case study to see how they build on the Claude Platform."
updated: 2026-12-18
---

# Magnific moves creative production from tools to agents with Claude

- **Industry:** Software
- **Company size:** Small
- **Product:** Claude Platform
- **Location:** Europe
- **2.5x more** creative tasks completed end to end
- **+22.6 points** in blind human evaluations of the enterprise agent

A 15-second launch video starts as a brief, then becomes a storyboard, images, video clips and a soundtrack, each from a different kind of generative model. Magnific, the AI creative platform that relaunched from Freepik in April 2026, pairs those models with professional collaborative workflows and a library of more than 250 million assets, serving over a million paying subscribers. Its Magnific Agent, built on Claude, now takes enterprise teams from that brief to finished assets in one conversation.

## With Claude, Magnific:

- Raised the share of creative tasks its agent finishes fully end to end from 18% to 45%
- Lifted the agent’s blind human-evaluation score from 66.3 to 88.9, ahead of other creative agents at 76.7
- Raised the share of tasks where users got what they wanted from 68% to 82%
- Puts new Claude models in front of every product team in days, through Magnific’s own AI gateway

## The challenge

### Agents that stalled halfway through the brief

Magnific, based in Málaga, Spain, began with standalone generative tools, then grew into a platform that integrates image, video, audio and 3D models from many providers, wraps them in collaborative workflows and puts custom agents on top. Its users’ expectations moved faster than the models orchestrating its tools did. Professionals now describe an outcome and expect the system to plan the steps, pick the models and see the job through.

Those models broke down in predictable ways. “Earlier orchestration models were fine for single-step prompt rewriting but struggled with long, multi-step creative tasks,” said Francisco Castro, VP of Engineering at Magnific. “They lost track of the brief across turns, called the wrong tool, or stopped before the job was done.”

Each failure landed on a paying customer. In Magnific’s evaluations, the previous setup finished only 18% of multi-step tasks fully end to end, so studios lost time and credits and fell back on chaining tools by hand. Hand-written guardrails and retries made every addition to the agent more expensive without fixing the failure. Until that gap closed, Magnific couldn’t confidently offer end-to-end agentic work to enterprise customers.

## The solution

### A reasoning model chosen in blind evaluations

Magnific, multi-model by design, tested frontier and open models side by side for the center of its agent. Human evaluators score a fixed set of creative tasks blind, comparing Magnific’s agent on different models with other creative agents on the market.

The agent needed a model that could reason and call tools reliably across a long session while respecting the brand constraints enterprise customers set for every asset. “The latest shift is from tools to agents,” Castro noted. “That needs a strong reasoning and tool-use model at the centre, and that’s where Claude came in.” Where earlier orchestrators slipped on those constraints, “newer Claude models changed that with reliable tool use over long sessions and much stronger instruction following,” Castro added.

The blind evaluations bore that out. In the first round, the Claude-powered agent scored 88.9 out of 100, up from 66.3 for Magnific’s previous setup and ahead of other market agents at 76.7. A stricter panel in the latest round still put it ahead, at 83.7 against 81.9 and 77.1. Claude Opus led on complex creative tasks, and in production it called tools more reliably and held closer to briefs, so in July 2026 Magnific made it the default for enterprise users of its main agents. Claude Opus 5.5 and Sonnet 5.5 now power the agent and Spaces, Magnific’s node-based creative canvas.

Zero data retention and the option to run Claude through Magnific’s existing Google Cloud agreement on Vertex AI cleared Legal, the data protection officer and Finance.

### A creative agent that finishes the job

Say a user asks for a launch video for their brand. The agent, with Claude doing the reasoning, plans the steps, chooses the right generation models, calls Magnific’s image, video, audio and upscaling tools, reviews the results and iterates. Approval and cost cards appear before any credits are spent, and spending limits and hard-stop guards keep long runs inside budget.

Because every Magnific team calls models through an internal AI gateway, making Opus the default was a configuration change. “Claude sits behind our existing AI gateway, so a new integration takes days, not weeks,” Castro explained.

Magnific also exposed its tools as an MCP server, so anyone working in Claude can create Magnific assets without opening the app. Asked in one test to build a 3D scene with no text primitives available, “Opus decided on its own to generate ten textured 3D models and upload them through the MCP to compose the scene,” Castro noted.

> “The latest shift is from tools to agents. That needs a strong reasoning and tool-use model at the centre, and that’s where Claude came in.”
>
> — Francisco Castro, VP of Engineering, Magnific

## The outcome

### An agent that sees the brief through

In the first evaluation round after the switch, the share of multi-step tasks completed fully end to end rose from 18% to 45%, the average share of steps completed rose from 77% to 91%, and the share of tasks where the user got what they wanted rose from 68% to 82%. More briefs now come back as finished work, without manual rescue.

Creators are connecting the Magnific MCP on their own, some producing complete videos without leaving Claude, and the gateway keeps every team on the latest Claude models. “Enabling a new Claude model for every team is now an infrastructure-as-code change,” Castro said.

Next, the brief comes with a budget. Magnific is working with Stripe to add agentic payments to its MCP server through the Machine Payments Protocol, an open standard Stripe co-authored so agents can pay for services themselves. Given “a launch campaign for the new collection, no more than $50,” Claude would price each step, generate the assets and pay as it goes. “Agents arrive with a brief and a budget,” said Nacho Marcos, Head of Enterprise Platform and Monetization at Magnific. “We want Magnific to be among the first creative platforms they pay for directly, with a plan ready for whoever comes back every day.”

> “Agents arrive with a brief and a budget. We want Magnific to be among the first creative platforms they pay for directly, with a plan ready for whoever comes back every day.”
>
> — Nacho Marcos, Head of Enterprise Platform and Monetization, Magnific
