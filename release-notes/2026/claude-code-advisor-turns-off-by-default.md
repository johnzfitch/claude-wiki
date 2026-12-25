---
title: "The experimental advisor in Claude Code turns off in January"
source_url: https://claude.com/changelog/claude-code-advisor-turns-off-by-default
description: "Starting January 5, 2027, the experimental advisor feature turns off when you use Claude Code through Anthropic's own API and apps, and for now you can turn it back on with an environment variable."
published: 2026-12-21
---

# The experimental advisor in Claude Code turns off in January

Starting January 5, 2027, the experimental advisor feature turns off when you use Claude Code through Anthropic's own API and apps, and for now you can turn it back on with an environment variable.

Starting January 5, 2027, the experimental [advisor](../../claude-code/advisor.md) feature turns off in the Claude Code CLI, Claude Desktop, and VS Code when you use Claude Code through Anthropic's own API and apps, except Claude Enterprise in AWS Marketplace.

Models have become much more capable since we introduced the advisor, so most tasks no longer need a second model's input. If you still want a second opinion from a stronger model, you can ask Claude to use a subagent with that model.

For now, you can turn the advisor back on with an environment variable. When it's on, advisor calls count toward your plan's usage limits or are billed, depending on your plan and the advisor model.

- **Launch stage:** Deprecated
- **Product:** Claude Code
- **Account type:** Individual, Team, Enterprise, API
- **Related links:** [Docs](../../claude-code/advisor.md)
