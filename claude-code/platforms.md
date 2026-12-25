---
title: "Platforms and integrations"
source_url: https://code.claude.com/docs/en/platforms
description: "Choose where to run Claude Code and what to connect it to. Compare the CLI, Desktop, VS Code, JetBrains, web, mobile, and integrations like Chrome, Slack, and CI/CD."
updated: 2026-12-21
---

# Platforms and integrations

Claude Code runs the same underlying engine everywhere, but each surface is tuned for a different way of working. This page helps you pick the right platform for your workflow and connect the tools you already use.

## Where to run Claude Code

Choose a platform based on how you like to work and where your project lives. If your code is on a remote machine, run the CLI there or start an [SSH session](desktop-ssh.md) from Desktop.

| Platform | Best for | What you get |
| :--- | :--- | :--- |
| [CLI](quickstart.md) | Terminal workflows, scripting, remote servers | Full feature set, [Agent SDK](headless.md), [computer use](computer-use.md) on macOS with a [supported plan](feature-availability.md#availability-by-subscription-plan), third-party providers |
| [Desktop](desktop.md) | Visual review, parallel sessions, managed setup | Diff viewer, app preview, [computer use](desktop.md#let-claude-use-your-computer) with a supported plan |
| [VS Code](vs-code.md) | Working inside VS Code without switching to a terminal | Inline diffs, integrated terminal, file context |
| [JetBrains](jetbrains.md) | Working inside IntelliJ, PyCharm, WebStorm, or other JetBrains IDEs | Diff viewer, selection sharing, terminal session |
| [Web](claude-code-on-the-web.md) | Long-running tasks that don't need much steering, or work that should continue when you're offline | Cloud, Anthropic-managed by default; continues after you disconnect |
| [Mobile](mobile.md) | Starting and monitoring tasks while away from your computer | Cloud sessions from the Claude app for iOS and Android, [Remote Control](remote-control.md) for local sessions |

The CLI is the most complete surface for terminal-native work: scripting and the Agent SDK are CLI-only. Desktop and the IDE extensions trade some CLI-only features for visual review and tighter editor integration. You can mix surfaces on the same project. Local sessions in the CLI, Desktop, and the IDE extensions read the same settings, `CLAUDE.md`, and `.mcp.json` files.

Third-party providers work in the CLI, [VS Code](vs-code.md#use-third-party-providers), and [JetBrains](feature-availability.md#features-available-on-every-provider), which runs the CLI in your IDE's terminal. [Desktop](desktop.md) can [connect through an LLM gateway](llm-gateway-connect.md#desktop-app). To run Desktop's Code tab on a supported cloud provider, such as [Amazon Bedrock](amazon-bedrock.md) or [Claude Platform on AWS](claude-platform-on-aws.md), use [Claude Desktop on 3P](../claude-apps/third-party/claude-desktop/overview.md).

## Connect your tools

Integrations let Claude work with services outside your codebase.

| Integration | What it does | Use it for |
| :--- | :--- | :--- |
| [Chrome](chrome.md) | Controls your browser with your logged-in sessions | Testing web apps, filling forms, automating sites without an API |
| [GitHub Actions](github-actions.md) | Runs Claude in your CI pipeline | Automated PR reviews, issue triage, scheduled maintenance |
| [GitLab CI/CD](gitlab-ci-cd.md) | Same as GitHub Actions for GitLab | CI-driven automation on GitLab |
| [Code Review](code-review.md) | Reviews every PR automatically | Catching bugs before human review |
| [Claude Tag](../claude-apps/claude-tag/overview.md) | Runs `@Claude` as your organization's shared identity with admin-configured access | Shared team access on Team and Enterprise plans |

For integrations not listed here, [MCP servers](mcp.md) and [connectors](desktop.md#connect-external-tools) let you connect almost anything: Linear, Notion, Google Drive, or your own internal APIs.

## Work when you are away from your terminal

Claude Code offers several ways to work when you're not at your terminal. They differ in what triggers the work, where Claude runs, and how much you need to set up.

|  | Trigger | Claude runs on | Setup | Best for |
| :--- | :--- | :--- | :--- | :--- |
| [Remote Control](remote-control.md) | Start or drive a session from [claude.ai/code](https://claude.ai/code) or the Claude mobile app | Your machine (CLI, Desktop, or VS Code) | Run [`claude remote-control` or `/remote-control`](remote-control.md#start-a-remote-control-session) | Steering in-progress work from another device |
| [Channels](channels.md) | Push events from a chat app like Telegram or Discord, or your own server | Your machine (CLI) | [Install a channel plugin](channels.md#quickstart) or [build your own](channels-reference.md) | Reacting to external events like CI failures or chat messages |
| [Self-hosted environments](self-hosted-environments.md) | Start a [cloud session](claude-code-on-the-web.md) and pick your organization's environment | Your organization's infrastructure | [Deploy runners](self-hosted-environments-quickstart.md), on Team and Enterprise plans | Cloud sessions that must run inside your network |
| [SSH sessions](desktop-ssh.md) | Start a session from the **Code** tab in [Claude Desktop](desktop.md) and pick your remote machine | A machine that you can log in to with `ssh`, such as a dev box or a cloud VM | [Add an SSH connection](desktop-ssh.md#connect-to-a-remote-machine-and-start-a-session) | Code on a remote machine, or tasks that [can keep running](desktop-ssh.md#leave-a-task-running) after you close your laptop |
| [Scheduled tasks](scheduled-tasks.md) | Set a schedule | [CLI](scheduled-tasks.md), [Desktop](desktop-scheduled-tasks.md), or [cloud](routines.md) | Pick a frequency | Recurring automation like daily reviews |

If you're not sure where to start, [install the CLI](quickstart.md) and run it in a project directory. If you'd rather not use a terminal, [Desktop](desktop-quickstart.md) gives you the same engine with a graphical interface.

## Related resources

### Platforms

* [CLI quickstart](quickstart.md): install and run your first command in the terminal
* [Desktop](desktop.md): visual diff review, parallel sessions, and computer use
* [VS Code](vs-code.md): the Claude Code extension inside your editor
* [JetBrains](jetbrains.md): the extension for IntelliJ, PyCharm, and other JetBrains IDEs
* [Web](claude-code-on-the-web.md): cloud sessions from your browser at claude.ai/code that keep running when you disconnect
* [Projects](claude-projects.md): one conversation where Claude coordinates many cloud sessions for a body of work and reports back
* [Mobile](mobile.md): the Claude app for [iOS](https://apps.apple.com/us/app/claude-by-anthropic/id6473753684) and [Android](https://play.google.com/store/apps/details?id=com.anthropic.claude) for starting and monitoring tasks while away from your computer

### Integrations

* [Chrome](chrome.md): automate browser tasks with your logged-in sessions
* [Computer use](computer-use.md): let Claude open apps and control your screen on macOS
* [GitHub Actions](github-actions.md): run Claude in your CI pipeline
* [GitLab CI/CD](gitlab-ci-cd.md): the same for GitLab
* [Code Review](code-review.md): automatic review on every pull request
* [Claude Tag](../claude-apps/claude-tag/overview.md): run `@Claude` as your organization's shared identity on Team and Enterprise plans

### Remote access

* [Remote Control](remote-control.md): drive a running session from your phone or browser
* [SSH sessions](desktop-ssh.md): run Claude Code on a remote machine from the desktop app
* [Channels](channels.md): push events from chat apps or your own servers into a session
* [Scheduling options](scheduled-tasks.md#compare-scheduling-options): run prompts on a recurring schedule
