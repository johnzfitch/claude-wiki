---
title: "Ralph Loop"
source_url: https://claude.com/marketplace/plugins/ralph-loop
description: "Continuous self-referential AI loops for interactive iterative development, implementing the Ralph Wiggum technique. Run Claude in a while-true loop with the same prompt until task completion."
updated: 2026-12-28
---

# Ralph Loop

Continuous self-referential AI loops for interactive iterative development, implementing the Ralph Wiggum technique. Run Claude in a while-true loop with the same prompt until task completion.

[Add to Claude](https://claude.ai/plugins/id/48e3588f-27ee-4b25-b847-871b82501868%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install ralph-loop@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Claude history
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/plugins/ralph-loop)
- **Listed:** January 2026

Ralph Loop enables iterative, self-referential AI development loops where Claude works on the same task repeatedly until completion. The plugin intercepts session exits via a stop hook and automatically re-feeds your prompt while preserving all file modifications and git history between iterations. This creates autonomous improvement cycles where Claude can refine its work based on test failures and previous attempts.

The technique is ideal for well-defined projects with clear success criteria, greenfield development with automated verification, and any task amenable to iterative refinement. Claude reads its own past work to inform improvements, creating a powerful feedback loop for autonomous problem-solving.

**How to use:** Start an iterative session with `/ralph-loop "your prompt here" --max-iterations 10 --completion-promise "DONE"`. The loop continues until Claude outputs the completion promise or reaches the iteration limit. Cancel anytime with `/cancel-ralph`. Write prompts with explicit completion criteria and success metrics for best results.

## What’s included

### Commands

- **/cancel-ralph**: Cancel active Ralph Loop
- **/help**: Explain Ralph Loop plugin and available commands
- **/ralph-loop**: Start Ralph Loop in current session

### Hooks

- **Stop**: Runs when Claude finishes responding
