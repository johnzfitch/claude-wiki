---
title: "CLI quickstart"
source_url: https://platform.claude.com/docs/en/cli-sdks-libraries/cli/quickstart
description: "Install the ant command-line tool, authenticate, and send your first request to the Claude API."
updated: 2026-12-14
---

# CLI quickstart

The `ant` CLI provides access to the Claude API from your terminal. Every API resource is exposed as a subcommand, with output formatting, response filtering, and YAML or JSON file input.

*[Video: Screen recording of the ant CLI running in a terminal.]*

*The ant CLI in action.*

Compared to `curl`, `ant` builds request bodies from typed flags or YAML on stdin instead of hand-written JSON. It inlines file contents into string fields with an `@path` reference. It extracts response fields with a built-in `--transform` query, so you don’t need a separate tool such as `jq`. It also paginates list endpoints automatically.

> [!NOTE]
> For endpoint-specific parameters and response schemas, see the [API reference](https://platform.claude.com/docs/en/api/cli/messages/create). This page gets you to a working command. For everything else the CLI does, see [Using the CLI](using.md) and [CLI scripting and automation](scripting.md).

## Installation

**curl (macOS, Linux, WSL)**

```bash
curl -fsSL https://platform.claude.com/install/ant.sh | sh
```

**Homebrew (macOS)**

```bash
brew install anthropics/tap/ant
```

**go install**

You can also install the CLI from source with `go install`, which requires Go 1.26.11 or later.

```bash
go install github.com/anthropics/anthropic-cli/v2/cmd/ant@latest
```

`go install` places the binary in `$(go env GOPATH)/bin`. Add that directory to your `PATH` if it isn’t already there:

```bash
export PATH="$PATH:$(go env GOPATH)/bin"
```

On Windows, you can install the CLI inside [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/windows/wsl/install) with the curl command. If you sign in with the CLI inside WSL, also run your code there so that it finds your sign-in.

Check the installation:

```bash
ant --version
```

To update a curl installation, run the install command again. To install a specific version from the [GitHub releases page](https://github.com/anthropics/anthropic-cli/releases), add the version to the command:

```bash
curl -fsSL https://platform.claude.com/install/ant.sh | sh -s 2.24.0
```

## Authentication

`ant auth login` opens a browser-based OAuth flow against the Claude Console and stores the resulting credentials locally, so you can call the API without creating or managing an API key.

**CLI**

```bash
ant auth login
```

To sign in on a host without a browser or to authenticate another way, see [CLI authentication options](authentication.md). The options include Workload Identity Federation, an API key, and Google Cloud credentials for [Claude Models on Google Cloud (Anthropic managed)](../../build-with-claude/google-cloud/anthropic-managed.md).

## Send your first request

With the binary installed and authenticated, call the [Messages API](https://platform.claude.com/docs/en/api/cli/messages/create):

```bash
ant messages create \
  --model claude-opus-5-6 \
  --max-tokens 1024 \
  --message '{role: user, content: "Hello, Claude"}'
```

**Output**

```json
{
  "model": "claude-opus-5-6",
  "id": "msg_01YMmR5XodC5nTqMxLZMKaq6",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "Hello! How are you doing today? Is there something I can help you with?"
    }
  ],
  "stop_reason": "end_turn",
  "usage": { "input_tokens": 27, "output_tokens": 20 /*, ... */ }
}
```

The response is the full API object.

## Shell completion

The CLI ships completion scripts for bash, zsh, fish, and PowerShell. Generate and install one for your shell:

**zsh**

```bash
ant @completion zsh > "${fpath[1]}/_ant"
# Restart your shell or run: autoload -U compinit && compinit
```

**bash**

```bash
ant @completion bash > /etc/bash_completion.d/ant
```

**fish**

```bash
ant @completion fish > ~/.config/fish/completions/ant.fish
```

**PowerShell**

```powershell
ant '@completion' pwsh | Out-String | Invoke-Expression
# To persist across sessions:
# ant '@completion' pwsh >> $PROFILE
```

## Next steps

- [CLI authentication options](authentication.md): API keys, headless hosts, multiple workspaces, and named profiles
- [Using the CLI](using.md): Command structure, output formats, GJSON transforms, and request bodies
- [CLI scripting and automation](scripting.md): Version control for API resources, scripting patterns, and use from Claude Code
