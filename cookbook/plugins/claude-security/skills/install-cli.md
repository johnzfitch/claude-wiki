---
title: "install-cli"
source_url: https://github.com/anthropics/claude-plugins-official/blob/main/plugins/claude-security/skills/install-cli/SKILL.md
description: "Write the claude-security command to ~/.local/bin, to run a scan by name from your shell."
---

# install-cli

```yaml
name: install-cli
description: "Write the claude-security command to ~/.local/bin, to run a scan by name from your shell."
disable-model-invocation: true
```

Run `python3 "${CLAUDE_PLUGIN_ROOT}/scripts/cli.py" --install` as one Bash command. Show its output as printed. Do nothing else. If Claude Code does not allow the call, say so, and that nothing was installed.
