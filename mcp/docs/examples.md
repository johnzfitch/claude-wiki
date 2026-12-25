---
title: "Example Servers"
source_url: https://modelcontextprotocol.io/examples
description: "A list of example servers and implementations"
updated: 2026-11-29
---

# Example Servers

This page showcases various Model Context Protocol (MCP) servers that demonstrate the protocol's capabilities and versatility. These servers enable Large Language Models (LLMs) to securely access tools and data sources.

## Reference implementations

These official reference servers demonstrate core MCP features and SDK usage:

### Current reference servers

* **[Everything](../servers/everything.md)** - Reference / test server with prompts, resources, and tools
* **[Fetch](../servers/fetch.md)** - Web content fetching and conversion for efficient LLM usage
* **[Filesystem](../servers/filesystem.md)** - Secure file operations with configurable access controls
* **[Git](../servers/git.md)** - Tools to read, search, and manipulate Git repositories
* **[Memory](../servers/memory.md)** - Knowledge graph-based persistent memory system
* **[Sequential Thinking](../servers/sequentialthinking.md)** - Dynamic and reflective problem-solving through thought sequences
* **[Time](../servers/time.md)** - Time and timezone conversion capabilities

### Additional example servers (archived)

Visit the [servers-archived repository](https://github.com/modelcontextprotocol/servers-archived) to get access to archived example servers that are no longer actively maintained.

They are provided for historical reference only.

## More servers

Visit the MCP Registry at [registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io/) for servers published by companies and community members.

## Getting started

### Using reference servers

TypeScript-based servers can be used directly with `npx`:

```bash
npx -y @modelcontextprotocol/server-memory@2.2.2
```

Python-based servers can be used with `uvx` (recommended) or `pip`:

```bash
# Using uvx
uvx mcp-server-git@2026.11.27

# Using pip
pip install mcp-server-git==2026.11.27
python -m mcp_server_git
```

Always specify an exact version, as shown above. Check the package's npm or PyPI page for the current version, and update the pin when a security fix is released. The pin doesn't cover the package's dependencies. See [Local Server Security](2026-07-28/tutorials/security/local-server-security.md#check-provenance-before-you-install).

### Configuring with Claude

To use an MCP server with Claude, add it to your configuration:

```json
{
  "mcpServers": {
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory@2.2.2"],
      "env": {
        "MEMORY_FILE_PATH": "/path/to/memory.jsonl"
      }
    },
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem@2.4.1",
        "/path/to/allowed/files"
      ]
    }
  }
}
```

## Additional resources

Visit our [GitHub Discussions](https://github.com/modelcontextprotocol/modelcontextprotocol/discussions) to engage with the MCP community.
