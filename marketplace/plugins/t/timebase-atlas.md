---
title: "Timebase Atlas"
source_url: https://claude.com/marketplace/plugins/timebase-atlas
description: "Timebase Atlas is the knowledge model for industrial manufacturing data - a DataOps modeling tool that turns tags, rows and topics from across your plant into a knowledge graph people and agents can actually reason over. Run it on-premises or in your own environment."
updated: 2026-12-28
---

# Timebase Atlas

Timebase Atlas is the knowledge model for industrial manufacturing data - a DataOps modeling tool that turns tags, rows and topics from across your plant into a knowledge graph people and agents can actually reason over. Run it on-premises or in your own environment.

[Add to Claude](https://claude.ai/plugins/id/118ee628-51f7-4142-a987-2d762ef7d14e%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Flow Software
- **Categories:** Engineering, Manufacturing, Code, Databases, Servers and cloud
- **Source:** [GitHub](https://github.com/flow-software/timebase-claude-plugins/tree/HEAD/plugins/timebase-atlas)
- **Listed:** December 2026
- **More info:** [Developer website](https://www.flow-software.com/), [Documentation](https://docs.timebase.com/), [Support](https://github.com/flow-software/Timebase-Claude-Plugins/issues), [Privacy policy](https://flow-software.com/privacy)

## What’s included

### Connectors

- **Timebase Atlas**: Sends data to another service

### Skills

- **bind-historian-tags**: Bind Timebase Atlas properties to Timebase Historian tags - find the tags, match them to instances and properties, work out the binding paths for a whole series, check the property ranges and pins, wr…
- **build-domain**: Design and build a Timebase Atlas domain ontology end to end - interview the user, plan entity types, properties, data types and relationships, get approval, write them with the Atlas MCP tools, compi…
- **build-library**: Create or extend a shared Timebase Atlas library - reusable entity types, properties, data types, enumerations, relationships and functions that several domains import. Use when the user wants a compa…
- **calculate-properties**: Add calculated properties to a Timebase Atlas domain or library - write a function (a typed signature with a C# body), wire it to a property with a Calculated strategy in an instance map, compile, and…
- **connect**: Connect Claude Code to a Timebase Atlas MCP server, or fix a connection that is not working. Use when the user wants to add, set up or sign in to Atlas from Claude Code, when no Atlas tools (ListDomai…
- **explain-model**: Read a Timebase Atlas domain or library and explain its structure in plain language - the type hierarchy, what each type carries, how types relate, which libraries it builds on, and how it is populate…
- **map-instances**: Populate a Timebase Atlas domain with instances by authoring instance maps (.map.json definitions) - equipment, sites, tags and the relationships between them, with static values, live connector bindi…
- **query-atlas**: Answer questions about a compiled Timebase Atlas domain by writing and running Cypher with ExecuteCypherQuery - what exists, what is connected to what, upstream and downstream impact traces, current l…

### Agents

- **architect**: Designs a Timebase Atlas domain ontology or shared library from a confirmed domain summary or brief. Inspects existing domains and libraries over the Atlas MCP tools, reuses library vocabulary, and re…
- **builder**: Executes an approved Timebase Atlas ontology or library plan over the Atlas MCP write tools - creates the domain or library, adds imports, defines entity types, enumerations, properties, data types an…
- **domain-analyst**: Turns source material about a domain (a description, interview notes, documents, tag lists, equipment registers, exports) into a structured Timebase Atlas domain summary - entity types, records that a…
- **reviewer**: Checks a Timebase Atlas domain or library and reports findings without changing anything. Three uses - before a change (does this plan conflict with or duplicate what already exists), after a change (…
