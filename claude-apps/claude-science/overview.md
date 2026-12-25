---
title: "Claude Science desktop app"
source_url: https://claude.com/docs/claude-science/overview
description: "The Claude Science desktop app pairs Claude with an analysis environment on your computer. See how to move your work to Claude."
updated: 2026-12-16
---

# Claude Science desktop app

> [!WARNING]
> Claude Science has moved from the standalone Claude Science desktop app into Claude. Access to the standalone app ended on December 16, 2026, except on Enterprise, where it ends on January 8, 2027. **Your saved work isn't deleted when access ends.** Add it to Claude at [claude.ai/move-claude-science](https://claude.ai/move-claude-science), or see the [migration FAQ](migration-faq.md#get-your-work-after-app-access-ends).

The Claude Science desktop app pairs Claude with an analysis environment on your computer. It's in beta and runs on macOS, Windows, and Linux. It's separate from the Claude desktop app.

If you use Claude Science in Claude, see [Claude Science in Claude](../claude-science-in-claude/overview.md).

Go to the page you need:

* **Move your work to Claude**: see [Migration FAQ](migration-faq.md).
* **Find your work**: it's in [artifacts](artifacts.md), on the computer or server where you use the app. See [Use the Claude Science desktop app on more than one computer](multiple-computers.md).
* **Open the app, sign in, or uninstall**: see [Open and sign in](get-started.md).
* **Use a new computer, or your app won't open**: see [Reinstalling and new computers](update-claude-science.md#reinstalling-and-new-computers).
* **Update the app, or fix an update that fails**: see [Update Claude Science](update-claude-science.md).
* **Set up the Linux sandbox**: see [Run on a remote Linux server](run-on-remote-linux-server.md#install-dependencies).

Your files stay on the computer or server where you use the app, and code runs in a sandbox. By default, Claude's code needs your approval before it uses a folder or network host outside the [sandbox's limits](core-concepts.md#sandbox), and remote jobs run only with your approval.

> [!NOTE]
> Claude can make mistakes. [The reviewer](the-reviewer.md) reduces, but doesn't eliminate, errors. It checks claims against the execution record and doesn't re-run analyses. Verify results before relying on them in research, publication, or downstream decisions. Claude Science is a research tool and isn't intended for clinical or diagnostic use.

## Requirements

* A Claude account on an Enterprise plan. An Owner must [enable the standalone Claude Science app for the organization](enable-claude-science.md) first. On Pro, Max, Ultra, and Team plans, access to the standalone app ended on December 16, 2026, so see [Claude Science in Claude](../claude-science-in-claude/overview.md) instead.
* To sign in, you may need an account that has used the Claude Science desktop app before, because new sign-ins to the app are ending. If you can't sign in, you may be able to use Claude Science in Claude instead.
* A computer or server where the app is already installed. The app is no longer offered for download, including to install it again or on another computer (see [Reinstalling and new computers](update-claude-science.md#reinstalling-and-new-computers)).
* A country or region where Anthropic offers claude.ai. See [Supported countries and regions](../../company/legal/supported-regions.md).
* macOS 13 or later (Apple silicon or Intel), Windows 11 (x64), or Linux x64 on a glibc-based distribution.
* About 5 GB of free disk space for the runtime and starter environments.
* On Linux: socat, bubblewrap 0.8.0 or later, and unprivileged user namespaces permitted by the kernel.

For Claude to save to granted folders, a Mac also needs Apple's Command Line Tools, and Linux needs Python 3.8 or later at `/usr/bin/python3`. Windows needs nothing more.

## Plans and usage

The Claude Science desktop app is included in Enterprise plans until January 8, 2027, for accounts that [can sign in](#requirements), with nothing separate to buy. Owners control whether the app is available to their members through [an admin setting](enable-claude-science.md). On Pro, Max, Ultra, and Team plans, access to the standalone app ended on December 16, 2026.

Your Claude Science usage counts toward the same usage limits as the rest of your Claude plan, including Claude Code and Cowork. In Claude Science, **Settings > Usage** shows how much you've used and when each limit resets.

You pay more than your plan's price only in these cases:

* **Usage credits and extra usage.** On Pro, Max, and Ultra plans, you can turn on usage credits in your claude.ai settings to keep working past your limits. You can then turn off usage credits or change your monthly spend limit under **Settings > Usage** in Claude Science. Team plans call the same option extra usage, and your admin turns it on. In Claude Science it appears as **Usage credits**, but only Pro, Max, and Ultra plans can change it there. On Team and Enterprise plans, your admin sets spend limits. Some models [need usage credits on some plans](#models-that-run-on-usage-credits), and [Claude pricing](../../product/pricing.md) lists which models each plan includes.
* **Usage-based Enterprise plans.** Instead of fixed usage limits, your organization pays for usage on top of the seat price, within the spend limits your admin sets.
* **Services you connect with your own account.** Services such as [Modal](compute-providers.md) bill you directly. Anthropic doesn't bill for them.

### Models that run on usage credits

On some plans, such as Pro and standard Team seats, some models run only on usage credits, from the first message, even before you reach a usage limit. See [Claude Fable models on your plan](../../help/usage-limits/claude-fable-models-on-your-plan.md).

From version 0.1.73, on Pro plans with usage credits turned on, Claude Science asks before sending a session's first message to such a model:

* **Continue with usage credits** sends the message. Your answer lasts five hours in that session, or until Claude Science restarts. Then Claude Science asks again, and the session waits. If nobody answers within about six hours, the run and its kernel end. While the session stays on such a model, a review or subagent on another model still counts toward your usage limits. If you reach a limit after continuing, Claude Science asks whether to keep going on usage credits, but can be 15 minutes late, or later while a review or subagent runs.
* **Switch models** sends that model nothing. Choose another, then select **Resume**.

Claude Science asks about such a model only before the session's own messages. Other work on such a model uses credits without asking, for example a review or subagent you've set to it in Settings, or an edit or answer you request on selected document text if such a model is your default.

A side chat can't ask. On Pro plans, it sends nothing on such a model unless you chose **Continue with usage credits** in the session it came from and that answer still holds. Message that model there first, or start the side chat on another model.

### When you reach a usage limit

On plans with usage limits, there's a limit that resets every 5 hours and a weekly limit. As you approach one, Claude Science asks whether the session should continue. For the 5-hour limit, you can choose **Keep going** or hold the session until the limit resets. For the weekly limit, the warning offers only **Keep going**. In a session continued on [a model that runs on usage credits](#models-that-run-on-usage-credits), Claude Science doesn't ask as you near a limit, only once you reach one.

* **Without usage credits or extra usage, when the reset is less than 8 hours away.** The session pauses, and the composer shows when it will resume. As long as Claude Science stays open, the session picks up where it left off when the limit resets.
* **Without usage credits or extra usage, when the reset is more than 8 hours away.** The session pauses for up to 8 hours, then stops and shows when the limit resets. This can happen at a weekly limit. To continue after the reset, select **Resume** or send a message.
* **At the limit, with usage credits or extra usage turned on.** By default, Claude Science asks whether to keep going on your usage credits or extra usage. Until you answer, the session waits. If you choose not to continue, the session waits for the reset, or stops if the reset is more than 8 hours away.

In each of these cases, your conversation and artifacts are kept.
