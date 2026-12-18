---
title: "Turn on risk detection for your agents - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/self-hosted/risk-detection/setup"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:27:55Z"
tags: ["agents", "api"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Self-hosted Managed Agents](managed-agents-self-hosted.md)
4.  [Risk detection](managed-agents-self-hosted-risk-detection.md)

# Turn on risk detection for your agents

Choose the agents that risk detection reviews, run your first check, see the results, and turn on automatic pause.



To request access to self-hosted Claude Managed Agents, contact your Anthropic account team. If you belong to a Claude Console organization that already has access, [sign in to the Claude Console](platform-claude-com-playground.md) and switch to that organization. Then reload this page.

Turn on [risk detection](managed-agents-self-hosted-risk-detection.md) in the console on your server, and choose the agents that it reviews. To get email alerts, [set up email](managed-agents-self-hosted-email.md) on the server first.

## Before you begin

- **A self-hosted Claude Managed Agents release that includes risk detection:** To move to one, [upgrade your server](managed-agents-self-hosted-upgrade.md).
- **The `admin` role:** To set up sign-in, see [Use the console on your server](managed-agents-self-hosted-console.md).
- **Claude Haiku 5.5 at your inference provider:** The server’s inference credential must be able to call `claude-haiku-5-5`. For what each provider needs, see the [risk detection availability details](managed-agents-self-hosted-risk-detection-settings-and-limits.md#availability-details).

## Turn on risk detection

1.  1

    ### Open Risk detection

    In the console, select **Risk detection** and click **Turn on risk detection**.

2.  2

    ### Choose agents

    Uncheck any agents that you want to leave out.

3.  3

    ### Start the first check

    Click **Turn on for all agents**.



The first check starts immediately. It sends the content of recent sessions to your inference provider, and the calls are billed to you.

For what checks cost, see [Risk detection pricing](managed-agents-self-hosted-risk-detection-pricing.md).

To change which agents are reviewed, click **More actions** (⋯) and then **Select agents**.

## Check the result

The **Risk detection** page shows **Check running** until the check ends, which can take several minutes. Then, the page has one row for each risk and agent, with high risk first. Select a risk and then a session to see the finding, the evidence, and a recommended fix, as in [Investigate a flagged agent](managed-agents-self-hosted-risk-detection-investigate-a-flagged-agent.md).

If the page shows an error, see [Risk detection troubleshooting](managed-agents-self-hosted-risk-detection-troubleshooting.md).

## Turn on automatic pause

For which agents get paused, see [Pause agents automatically](managed-agents-self-hosted-risk-detection.md#pause-agents-automatically).



A pause stops all of the agent’s running sessions, blocks new sessions, and ends the sandboxes of all its sessions. Resuming doesn’t bring the sandboxes back.

On the **Risk detection** page, click **More actions**, turn on **Auto-pause**, and confirm. To resume an agent, an administrator clicks **Resume** on its page. The next check can pause it again.

## Turn off risk detection

To stop the checks, click **More actions** and then **Turn off risk detection**.

To turn off the feature on the server too, first resume any paused agents that you want to run again. The console can’t resume them afterward. Then, set `serve: false` under `risk_detection` in the [settings file](managed-agents-self-hosted-configuration-reference.md#where-settings-go), and [apply the change](managed-agents-self-hosted-configuration-reference.md#apply-a-change-to-the-settings-file). On Docker Compose, a `CMA_RISK_DETECTION__SERVE` line in `.env` overrides the file. Delete it, and follow the [Docker Compose restart step](managed-agents-self-hosted-email.md#set-up-email).

[PreviousRisk detection](managed-agents-self-hosted-risk-detection.md)[NextInvestigate a flagged agent](managed-agents-self-hosted-risk-detection-investigate-a-flagged-agent.md)
