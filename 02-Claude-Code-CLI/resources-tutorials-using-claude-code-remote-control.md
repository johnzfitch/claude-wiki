---
title: "Using Claude Code Remote Control · Claude Academy"
source_url: "https://www.claude.com/resources/tutorials/using-claude-code-remote-control"
category: "02-Claude-Code-CLI"
fetched_at: "2026-12-05T06:19:42Z"
tags: ["claude-code"]
---

# Using Claude Code Remote Control

Steer a Claude Code session from your phone, so you can leave your desk.

3 minClaude Code

Watch

Loading

Using Claude Code Remote Control · 3 min

How often do you start a Claude Code session at your desk, leave, and a few hours later think, "I wish I could continue that session from literally anywhere"? Well, good news. With Remote Control, you can connect Claude Code web or the Claude app on your mobile device to a Claude Code session running on your machine and pick up where you left off. The bad news is that your family will be concerned who you're texting so much.

So here's how it works. Navigate to your project directory and run claude remote-control. This will start a new session and show you a URL that you can connect to with Claude Code web. And if you hit the spacebar, you'll get a QR code that you can scan with your phone. And from there, it will take you to your mobile browser or the Claude mobile app, and you can see your session in progress.

If you're already in a Claude Code session and want to hand off to your remote devices, then type /remote-control and you'll see the URL there. Now, the URL will be provided for convenience, but realize that since Claude Code is tied to your Claude account, you can just go on your mobile device without explicitly clicking the link provided.

Once you have everything set up and are connected, you get the same Claude Code experience that you're used to. You have access to the same tools, MCP servers, configurations, and file system. Everything is still running on your machine. Nothing is moved to the cloud. The conversation then stays in sync across devices. If you type in your Claude mobile app, you can then see it update in your terminal in real time.

By default, we ask you to specify when you want a Remote Control session each time. However, in your /config, you can enable Remote Control for all sessions, so you don't have to explicitly enable it each time.

Claude Remote Control also comes with a spawn mode that you can use to create new sessions remotely. As of this video, it's available to Max, Team, and Enterprise users. Type in claude remote-control, then go on Claude web or mobile. Then you can select your remote session by tapping the environment button and selecting your device. And there you can spawn multiple instances of Claude Code.

If you want to pick up a session that you started on your desk, well, Remote Control can make that happen. We're currently rolling out to Pro and Max plan users.
