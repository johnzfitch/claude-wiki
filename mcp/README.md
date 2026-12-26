# Model Context Protocol

MCP docs, specification versions, SEPs, registry, extensions and reference servers.

Current specification version: **2026-07-28**. Folders named `draft` hold the next one, not yet released; older dates are superseded.

## community

- [AI Contribution Policy](community/ai-policy.md): How AI assistance must be disclosed in contributions to the MCP project, and which uses of AI are not allowed.
- [Antitrust Policy](community/antitrust.md): MCP Project Antitrust Policy for participants and contributors
- [Group Charter Template](community/charter-template.md): How to submit a charter for an MCP working group or interest group, with a link to the template.
- [Communication](community/communication.md): The MCP project's communication channels, when a channel may be private, and where decisions are recorded.
- [Contributing to MCP](community/contributing.md): How to contribute to the Model Context Protocol specification, docs and SDKs.
- [Contributor Ladder](community/contributor-ladder.md): The contributor roles in the MCP project, what each requires and grants, and how people move between them.
- [Design Principles](community/design-principles.md): The core design principles that guide the development of the Model Context Protocol.
- [Feature Lifecycle and Deprecation](community/feature-lifecycle.md): How individual MCP specification features move through Active, Deprecated, and Removed states, and the timeline implementers can plan against.
- [Governance and Stewardship](community/governance.md): Learn about the Model Context Protocol's governance structure and how to participate in the community
- [Project Policies](community/policies.md): The standing policies that apply to everyone who takes part in the MCP project, and where each one is defined.
- [Release Cycle](community/release-cycle.md): Release milestones and deadlines for SEP authors and SDK maintainers.
- [SDK Tiers](community/sdk-tiers.md): What each SDK tier requires, how conformance is measured, how an SDK moves between tiers, and the issue labels SDK repositories must use.
- [SEP Guidelines](community/sep-guidelines.md): When a Specification Enhancement Proposal is required and the procedure a proposal follows from pull request to Final.
- [Working Groups and Interest Groups](community/working-interest-groups.md): The MCP project's working groups and interest groups, how to join or start one, and the operating rules every group follows.

## community/interest-groups

- [Agents Charter](community/interest-groups/agents.md): Charter for the MCP Agents Interest Group.
- [Authorization Charter](community/interest-groups/auth.md): Charter for the MCP Authorization Interest Group.
- [Enterprise Interest Group Charter](community/interest-groups/enterprise.md): Charter for the MCP Enterprise Interest Group.
- [Financial Services Charter](community/interest-groups/financial-services.md): Charter for the MCP Financial Services Interest Group.
- [Scientific Computing Charter](community/interest-groups/scientific-computing.md): Charter for the MCP Scientific Computing Interest Group.
- [Security Charter](community/interest-groups/security.md): Charter for the MCP Security Interest Group.
- [Tool Annotations Charter](community/interest-groups/tool-annotations.md): Charter for the MCP Tool Annotations Interest Group.

## community/working-groups

- [MCP Apps Working Group Charter](community/working-groups/apps.md): Charter for the MCP Apps Working Group.
- [Core Primitives Charter](community/working-groups/core-primitives.md): Charter for the MCP Core Primitives Working Group.
- [File Uploads Charter](community/working-groups/file-uploads.md): Charter for the MCP File Uploads Working Group.
- [Filesystems Charter](community/working-groups/filesystems.md): Charter for the MCP Filesystems Working Group.
- [Governance Working Group Charter](community/working-groups/governance.md): Charter for the MCP Governance Working Group.
- [Infrastructure Charter](community/working-groups/infrastructure.md): Charter for the MCP Infrastructure Working Group.
- [Inspector V2 Working Group Charter](community/working-groups/inspector-v2.md): Charter for the Inspector V2 Working Group, a Working Group of the Model Context Protocol community.
- [Interceptors Charter](community/working-groups/interceptors.md): Charter for the MCP Interceptors Working Group.
- [Working Groups Overview](community/working-groups/overview.md): Current MCP working groups, their leads, channels, and focus.
- [Progressive Disclosure Charter](community/working-groups/progressive-disclosure.md): Charter for the MCP Progressive Disclosure Working Group.
- [Registry Charter](community/working-groups/registry.md): Charter for the MCP Registry Working Group.
- [SDK Working Group Charter](community/working-groups/sdk.md): Charter for the MCP SDK Working Group.
- [Server Card Charter](community/working-groups/server-card.md): Charter for the MCP Server Card Working Group.
- [Skills Over MCP Charter](community/working-groups/skills-over-mcp.md): Charter for the MCP Skills Over MCP Working Group.
- [Tasks and Events Charter](community/working-groups/tasks-events.md): Charter for the MCP Tasks and Events Working Group.
- [Transports Charter](community/working-groups/transports.md): Charter for the MCP Transports Working Group.

## development

- [Roadmap](development/roadmap.md): The Model Context Protocol roadmap, covering the priority areas Core Maintainers and Working Groups are driving for the next specification release and how they shape SEP review.

## docs

- [Example Servers](docs/examples.md): A list of example servers and implementations
- [Specification Enhancement Proposals (SEPs)](docs/seps.md): Index of all MCP Specification Enhancement Proposals

## docs/2026-07-28

- [SDKs](docs/2026-07-28/sdk.md) (2026-07-28): Official SDKs for building with Model Context Protocol

## docs/2026-07-28/develop

- [Build an MCP client](docs/2026-07-28/develop/build-client.md) (2026-07-28): Get started building your own client that can integrate with all MCP servers.
- [Build an MCP server](docs/2026-07-28/develop/build-server.md) (2026-07-28): Get started building your own server to use in Claude for Desktop and other clients.
- [Build with Agent Skills](docs/2026-07-28/develop/build-with-agent-skills.md) (2026-07-28): Use agent skills to guide AI coding assistants through MCP server design and implementation
- [Connect to local MCP servers](docs/2026-07-28/develop/connect-local-servers.md) (2026-07-28): Learn how to extend Claude Desktop with local MCP servers to enable file system access and other powerful integrations
- [Connect to remote MCP Servers](docs/2026-07-28/develop/connect-remote-servers.md) (2026-07-28): Learn how to connect Claude to remote MCP servers and extend its capabilities with internet-hosted tools and data sources

## docs/2026-07-28/develop/clients

- [Client Best Practices](docs/2026-07-28/develop/clients/client-best-practices.md) (2026-07-28): Patterns for scaling MCP host applications across many servers and tools.

## docs/2026-07-28/getting-started

- [What is the Model Context Protocol (MCP)?](docs/2026-07-28/getting-started/intro.md) (2026-07-28): MCP (Model Context Protocol) is an open-source standard for connecting AI applications to external systems.

## docs/2026-07-28/learn

- [Architecture overview](docs/2026-07-28/learn/architecture.md) (2026-07-28): This overview of the Model Context Protocol (MCP) discusses its scope and core concepts, and provides an example demonstrating each core concept.
- [Understanding MCP clients](docs/2026-07-28/learn/client-concepts.md) (2026-07-28): MCP clients are instantiated by host applications to communicate with particular MCP servers.
- [Understanding MCP servers](docs/2026-07-28/learn/server-concepts.md) (2026-07-28): MCP servers are programs that expose specific capabilities to AI applications through standardized protocol interfaces.
- [Versioning](docs/2026-07-28/learn/versioning.md) (2026-07-28): The Model Context Protocol uses string-based version identifiers following the format `YYYY-MM-DD`, to indicate the last date backwards incompatible changes were made.

## docs/2026-07-28/tools

- [Debugging](docs/2026-07-28/tools/debugging.md) (2026-07-28): A comprehensive guide to debugging Model Context Protocol (MCP) integrations
- [MCP Inspector](docs/2026-07-28/tools/inspector.md) (2026-07-28): Interactive developer tooling for testing and debugging MCP servers, in the browser, on the command line, and in the terminal

## docs/2026-07-28/tools/inspector

- [Authorization](docs/2026-07-28/tools/inspector/authorization.md) (2026-07-28): How the MCP Inspector performs OAuth, re-authorizes mid-session, and shares tokens between its clients
- [CLI client](docs/2026-07-28/tools/inspector/cli.md) (2026-07-28): Scripting the MCP Inspector: methods, output formats, exit codes, and CI recipes
- [Configuration and flags](docs/2026-07-28/tools/inspector/configuration.md) (2026-07-28): Catalog vs. config files, which client owns which flag, and every environment variable
- [Load testing](docs/2026-07-28/tools/inspector/load-testing.md) (2026-07-28): Call a tool, or a weighted mix of tools, resources and prompts, repeatedly and concurrently from the web client, the CLI or mcpdo, and read the latency and error-rate summary
- [mcpdo connection client](docs/2026-07-28/tools/inspector/mcpdo.md) (2026-07-28): Connect to an MCP server once, then run many commands against that named connection
- [Protocol eras](docs/2026-07-28/tools/inspector/protocol-eras.md) (2026-07-28): How the Inspector negotiates legacy vs. modern MCP, and how every feature is handled between protocol eras
- [Recipes](docs/2026-07-28/tools/inspector/recipes.md) (2026-07-28): Practical guides for transports, importing configs, reviewing MCP Apps, Docker, network hosting, and persistent connections with mcpdo
- [Security](docs/2026-07-28/tools/inspector/security.md) (2026-07-28): The Inspector's threat model in one place, covering the web backend, Docker, secret storage, stdio servers, and the mcpdo daemon
- [TUI client](docs/2026-07-28/tools/inspector/tui.md) (2026-07-28): The terminal MCP Inspector: navigation, tabs, and keyboard reference
- [Web client](docs/2026-07-28/tools/inspector/web.md) (2026-07-28): A tab-by-tab walkthrough of the graphical MCP Inspector

## docs/2026-07-28/tutorials/security

- [Understanding Authorization in MCP](docs/2026-07-28/tutorials/security/authorization.md) (2026-07-28): Learn how to implement secure authorization for MCP servers using OAuth 2.1 to protect sensitive resources and operations
- [Security Best Practices](docs/2026-07-28/tutorials/security/best-practices.md) (2026-07-28): Security considerations, attack vectors, and best practices for MCP implementations
- [Local Server Security](docs/2026-07-28/tutorials/security/local-server-security.md) (2026-07-28): Practical defaults for running MCP servers safely on your own machine.

## docs/2025-11-25

- [SDKs](docs/2025-11-25/sdk.md) (2025-11-25): Official SDKs for building with Model Context Protocol

## docs/2025-11-25/develop

- [Build an MCP client](docs/2025-11-25/develop/build-client.md) (2025-11-25): Get started building your own client that can integrate with all MCP servers.
- [Build an MCP server](docs/2025-11-25/develop/build-server.md) (2025-11-25): Get started building your own server to use in Claude for Desktop and other clients.
- [Build with Agent Skills](docs/2025-11-25/develop/build-with-agent-skills.md) (2025-11-25): Use agent skills to guide AI coding assistants through MCP server design and implementation
- [Connect to local MCP servers](docs/2025-11-25/develop/connect-local-servers.md) (2025-11-25): Learn how to extend Claude Desktop with local MCP servers to enable file system access and other powerful integrations
- [Connect to remote MCP Servers](docs/2025-11-25/develop/connect-remote-servers.md) (2025-11-25): Learn how to connect Claude to remote MCP servers and extend its capabilities with internet-hosted tools and data sources

## docs/2025-11-25/develop/clients

- [Client Best Practices](docs/2025-11-25/develop/clients/client-best-practices.md) (2025-11-25): Patterns for scaling MCP host applications across many servers and tools.

## docs/2025-11-25/getting-started

- [What is the Model Context Protocol (MCP)?](docs/2025-11-25/getting-started/intro.md) (2025-11-25): MCP (Model Context Protocol) is an open-source standard for connecting AI applications to external systems.

## docs/2025-11-25/learn

- [Architecture overview](docs/2025-11-25/learn/architecture.md) (2025-11-25): This overview of the Model Context Protocol (MCP) discusses its scope and core concepts, and provides an example demonstrating each core concept.
- [Understanding MCP clients](docs/2025-11-25/learn/client-concepts.md) (2025-11-25): MCP clients are instantiated by host applications to communicate with particular MCP servers.
- [Understanding MCP servers](docs/2025-11-25/learn/server-concepts.md) (2025-11-25): MCP servers are programs that expose specific capabilities to AI applications through standardized protocol interfaces.
- [Versioning](docs/2025-11-25/learn/versioning.md) (2025-11-25): The Model Context Protocol uses string-based version identifiers following the format `YYYY-MM-DD`, to indicate the last date backwards incompatible changes were made.

## docs/2025-11-25/tools

- [Debugging](docs/2025-11-25/tools/debugging.md) (2025-11-25): A comprehensive guide to debugging Model Context Protocol (MCP) integrations
- [MCP Inspector](docs/2025-11-25/tools/inspector.md) (2025-11-25): In-depth guide to using the MCP Inspector for testing and debugging Model Context Protocol servers

## docs/2025-11-25/tutorials/security

- [Understanding Authorization in MCP](docs/2025-11-25/tutorials/security/authorization.md) (2025-11-25): Learn how to implement secure authorization for MCP servers using OAuth 2.1 to protect sensitive resources and operations
- [Security Best Practices](docs/2025-11-25/tutorials/security/best-practices.md) (2025-11-25): Security considerations, attack vectors, and best practices for MCP implementations

## docs/2025-06-18

- [SDKs](docs/2025-06-18/sdk.md) (2025-06-18): Official SDKs for building with Model Context Protocol

## docs/2025-06-18/develop

- [Build an MCP client](docs/2025-06-18/develop/build-client.md) (2025-06-18): Get started building your own client that can integrate with all MCP servers.
- [Build an MCP server](docs/2025-06-18/develop/build-server.md) (2025-06-18): Get started building your own server to use in Claude for Desktop and other clients.
- [Build with Agent Skills](docs/2025-06-18/develop/build-with-agent-skills.md) (2025-06-18): Use agent skills to guide AI coding assistants through MCP server design and implementation
- [Connect to local MCP servers](docs/2025-06-18/develop/connect-local-servers.md) (2025-06-18): Learn how to extend Claude Desktop with local MCP servers to enable file system access and other powerful integrations
- [Connect to remote MCP Servers](docs/2025-06-18/develop/connect-remote-servers.md) (2025-06-18): Learn how to connect Claude to remote MCP servers and extend its capabilities with internet-hosted tools and data sources

## docs/2025-06-18/develop/clients

- [Client Best Practices](docs/2025-06-18/develop/clients/client-best-practices.md) (2025-06-18): Patterns for scaling MCP host applications across many servers and tools.

## docs/2025-06-18/getting-started

- [What is the Model Context Protocol (MCP)?](docs/2025-06-18/getting-started/intro.md) (2025-06-18): MCP (Model Context Protocol) is an open-source standard for connecting AI applications to external systems.

## docs/2025-06-18/learn

- [Architecture overview](docs/2025-06-18/learn/architecture.md) (2025-06-18): This overview of the Model Context Protocol (MCP) discusses its scope and core concepts, and provides an example demonstrating each core concept.
- [Understanding MCP clients](docs/2025-06-18/learn/client-concepts.md) (2025-06-18): MCP clients are instantiated by host applications to communicate with particular MCP servers.
- [Understanding MCP servers](docs/2025-06-18/learn/server-concepts.md) (2025-06-18): MCP servers are programs that expose specific capabilities to AI applications through standardized protocol interfaces.
- [Versioning](docs/2025-06-18/learn/versioning.md) (2025-06-18): The Model Context Protocol uses string-based version identifiers following the format `YYYY-MM-DD`, to indicate the last date backwards incompatible changes were made.

## docs/2025-06-18/tools

- [Debugging](docs/2025-06-18/tools/debugging.md) (2025-06-18): A comprehensive guide to debugging Model Context Protocol (MCP) integrations
- [MCP Inspector](docs/2025-06-18/tools/inspector.md) (2025-06-18): In-depth guide to using the MCP Inspector for testing and debugging Model Context Protocol servers

## docs/2025-06-18/tutorials/security

- [Understanding Authorization in MCP](docs/2025-06-18/tutorials/security/authorization.md) (2025-06-18): Learn how to implement secure authorization for MCP servers using OAuth 2.1 to protect sensitive resources and operations
- [Security Best Practices](docs/2025-06-18/tutorials/security/best-practices.md) (2025-06-18): Security considerations, attack vectors, and best practices for MCP implementations

## docs/2025-03-26

- [SDKs](docs/2025-03-26/sdk.md) (2025-03-26): Official SDKs for building with Model Context Protocol

## docs/2025-03-26/develop

- [Build an MCP client](docs/2025-03-26/develop/build-client.md) (2025-03-26): Get started building your own client that can integrate with all MCP servers.
- [Build an MCP server](docs/2025-03-26/develop/build-server.md) (2025-03-26): Get started building your own server to use in Claude for Desktop and other clients.
- [Build with Agent Skills](docs/2025-03-26/develop/build-with-agent-skills.md) (2025-03-26): Use agent skills to guide AI coding assistants through MCP server design and implementation
- [Connect to local MCP servers](docs/2025-03-26/develop/connect-local-servers.md) (2025-03-26): Learn how to extend Claude Desktop with local MCP servers to enable file system access and other powerful integrations
- [Connect to remote MCP Servers](docs/2025-03-26/develop/connect-remote-servers.md) (2025-03-26): Learn how to connect Claude to remote MCP servers and extend its capabilities with internet-hosted tools and data sources

## docs/2025-03-26/develop/clients

- [Client Best Practices](docs/2025-03-26/develop/clients/client-best-practices.md) (2025-03-26): Patterns for scaling MCP host applications across many servers and tools.

## docs/2025-03-26/getting-started

- [What is the Model Context Protocol (MCP)?](docs/2025-03-26/getting-started/intro.md) (2025-03-26): MCP (Model Context Protocol) is an open-source standard for connecting AI applications to external systems.

## docs/2025-03-26/learn

- [Architecture overview](docs/2025-03-26/learn/architecture.md) (2025-03-26): This overview of the Model Context Protocol (MCP) discusses its scope and core concepts, and provides an example demonstrating each core concept.
- [Understanding MCP clients](docs/2025-03-26/learn/client-concepts.md) (2025-03-26): MCP clients are instantiated by host applications to communicate with particular MCP servers.
- [Understanding MCP servers](docs/2025-03-26/learn/server-concepts.md) (2025-03-26): MCP servers are programs that expose specific capabilities to AI applications through standardized protocol interfaces.
- [Versioning](docs/2025-03-26/learn/versioning.md) (2025-03-26): The Model Context Protocol uses string-based version identifiers following the format `YYYY-MM-DD`, to indicate the last date backwards incompatible changes were made.

## docs/2025-03-26/tools

- [Debugging](docs/2025-03-26/tools/debugging.md) (2025-03-26): A comprehensive guide to debugging Model Context Protocol (MCP) integrations
- [MCP Inspector](docs/2025-03-26/tools/inspector.md) (2025-03-26): In-depth guide to using the MCP Inspector for testing and debugging Model Context Protocol servers

## docs/2025-03-26/tutorials/security

- [Understanding Authorization in MCP](docs/2025-03-26/tutorials/security/authorization.md) (2025-03-26): Learn how to implement secure authorization for MCP servers using OAuth 2.1 to protect sensitive resources and operations
- [Security Best Practices](docs/2025-03-26/tutorials/security/best-practices.md) (2025-03-26): Security considerations, attack vectors, and best practices for MCP implementations

## docs/2024-11-05

- [SDKs](docs/2024-11-05/sdk.md) (2024-11-05): Official SDKs for building with Model Context Protocol

## docs/2024-11-05/develop

- [Build an MCP client](docs/2024-11-05/develop/build-client.md) (2024-11-05): Get started building your own client that can integrate with all MCP servers.
- [Build an MCP server](docs/2024-11-05/develop/build-server.md) (2024-11-05): Get started building your own server to use in Claude for Desktop and other clients.
- [Build with Agent Skills](docs/2024-11-05/develop/build-with-agent-skills.md) (2024-11-05): Use agent skills to guide AI coding assistants through MCP server design and implementation
- [Connect to local MCP servers](docs/2024-11-05/develop/connect-local-servers.md) (2024-11-05): Learn how to extend Claude Desktop with local MCP servers to enable file system access and other powerful integrations
- [Connect to remote MCP Servers](docs/2024-11-05/develop/connect-remote-servers.md) (2024-11-05): Learn how to connect Claude to remote MCP servers and extend its capabilities with internet-hosted tools and data sources

## docs/2024-11-05/develop/clients

- [Client Best Practices](docs/2024-11-05/develop/clients/client-best-practices.md) (2024-11-05): Patterns for scaling MCP host applications across many servers and tools.

## docs/2024-11-05/getting-started

- [What is the Model Context Protocol (MCP)?](docs/2024-11-05/getting-started/intro.md) (2024-11-05): MCP (Model Context Protocol) is an open-source standard for connecting AI applications to external systems.

## docs/2024-11-05/learn

- [Architecture overview](docs/2024-11-05/learn/architecture.md) (2024-11-05): This overview of the Model Context Protocol (MCP) discusses its scope and core concepts, and provides an example demonstrating each core concept.
- [Understanding MCP clients](docs/2024-11-05/learn/client-concepts.md) (2024-11-05): MCP clients are instantiated by host applications to communicate with particular MCP servers.
- [Understanding MCP servers](docs/2024-11-05/learn/server-concepts.md) (2024-11-05): MCP servers are programs that expose specific capabilities to AI applications through standardized protocol interfaces.
- [Versioning](docs/2024-11-05/learn/versioning.md) (2024-11-05): The Model Context Protocol uses string-based version identifiers following the format `YYYY-MM-DD`, to indicate the last date backwards incompatible changes were made.

## docs/2024-11-05/tools

- [Debugging](docs/2024-11-05/tools/debugging.md) (2024-11-05): A comprehensive guide to debugging Model Context Protocol (MCP) integrations
- [MCP Inspector](docs/2024-11-05/tools/inspector.md) (2024-11-05): In-depth guide to using the MCP Inspector for testing and debugging Model Context Protocol servers

## docs/2024-11-05/tutorials/security

- [Understanding Authorization in MCP](docs/2024-11-05/tutorials/security/authorization.md) (2024-11-05): Learn how to implement secure authorization for MCP servers using OAuth 2.1 to protect sensitive resources and operations
- [Security Best Practices](docs/2024-11-05/tutorials/security/best-practices.md) (2024-11-05): Security considerations, attack vectors, and best practices for MCP implementations

## docs/draft

- [SDKs](docs/draft/sdk.md) (draft): Official SDKs for building with Model Context Protocol

## docs/draft/develop

- [Build an MCP client](docs/draft/develop/build-client.md) (draft): Get started building your own client that can integrate with all MCP servers.
- [Build an MCP server](docs/draft/develop/build-server.md) (draft): Get started building your own server to use in Claude for Desktop and other clients.
- [Build with Agent Skills](docs/draft/develop/build-with-agent-skills.md) (draft): Use agent skills to guide AI coding assistants through MCP server design and implementation
- [Connect to local MCP servers](docs/draft/develop/connect-local-servers.md) (draft): Learn how to extend Claude Desktop with local MCP servers to enable file system access and other powerful integrations
- [Connect to remote MCP Servers](docs/draft/develop/connect-remote-servers.md) (draft): Learn how to connect Claude to remote MCP servers and extend its capabilities with internet-hosted tools and data sources

## docs/draft/develop/clients

- [Client Best Practices](docs/draft/develop/clients/client-best-practices.md) (draft): Patterns for scaling MCP host applications across many servers and tools.

## docs/draft/getting-started

- [What is the Model Context Protocol (MCP)?](docs/draft/getting-started/intro.md) (draft): MCP (Model Context Protocol) is an open-source standard for connecting AI applications to external systems.

## docs/draft/learn

- [Architecture overview](docs/draft/learn/architecture.md) (draft): This overview of the Model Context Protocol (MCP) discusses its scope and core concepts, and provides an example demonstrating each core concept.
- [Understanding MCP clients](docs/draft/learn/client-concepts.md) (draft): MCP clients are instantiated by host applications to communicate with particular MCP servers.
- [Understanding MCP servers](docs/draft/learn/server-concepts.md) (draft): MCP servers are programs that expose specific capabilities to AI applications through standardized protocol interfaces.
- [Versioning](docs/draft/learn/versioning.md) (draft): The Model Context Protocol uses string-based version identifiers following the format `YYYY-MM-DD`, to indicate the last date backwards incompatible changes were made.

## docs/draft/tools

- [Debugging](docs/draft/tools/debugging.md) (draft): A comprehensive guide to debugging Model Context Protocol (MCP) integrations
- [MCP Inspector](docs/draft/tools/inspector.md) (draft): Interactive developer tooling for testing and debugging MCP servers, in the browser, on the command line, and in the terminal

## docs/draft/tools/inspector

- [Authorization](docs/draft/tools/inspector/authorization.md) (draft): How the MCP Inspector performs OAuth, re-authorizes mid-session, and shares tokens between its clients
- [CLI client](docs/draft/tools/inspector/cli.md) (draft): Scripting the MCP Inspector: methods, output formats, exit codes, and CI recipes
- [Configuration and flags](docs/draft/tools/inspector/configuration.md) (draft): Catalog vs. config files, which client owns which flag, and every environment variable
- [Load testing](docs/draft/tools/inspector/load-testing.md) (draft): Call a tool, or a weighted mix of tools, resources and prompts, repeatedly and concurrently from the web client, the CLI or mcpdo, and read the latency and error-rate summary
- [mcpdo connection client](docs/draft/tools/inspector/mcpdo.md) (draft): Connect to an MCP server once, then run many commands against that named connection
- [Protocol eras](docs/draft/tools/inspector/protocol-eras.md) (draft): How the Inspector negotiates legacy vs. modern MCP, and how every feature is handled between protocol eras
- [Recipes](docs/draft/tools/inspector/recipes.md) (draft): Practical guides for transports, importing configs, reviewing MCP Apps, Docker, network hosting, and persistent connections with mcpdo
- [Security](docs/draft/tools/inspector/security.md) (draft): The Inspector's threat model in one place, covering the web backend, Docker, secret storage, stdio servers, and the mcpdo daemon
- [TUI client](docs/draft/tools/inspector/tui.md) (draft): The terminal MCP Inspector: navigation, tabs, and keyboard reference
- [Web client](docs/draft/tools/inspector/web.md) (draft): A tab-by-tab walkthrough of the graphical MCP Inspector

## docs/draft/tutorials/security

- [Understanding Authorization in MCP](docs/draft/tutorials/security/authorization.md) (draft): Learn how to implement secure authorization for MCP servers using OAuth 2.1 to protect sensitive resources and operations
- [Security Best Practices](docs/draft/tutorials/security/best-practices.md) (draft): Security considerations, attack vectors, and best practices for MCP implementations
- [Local Server Security](docs/draft/tutorials/security/local-server-security.md) (draft): Practical defaults for running MCP servers safely on your own machine.

## extensions

- [Extension Support Matrix](extensions/client-matrix.md): Which MCP clients implement which official extensions
- [Extensions Overview](extensions/overview.md): Optional extensions to the Model Context Protocol

## extensions/apps

- [Build an MCP App](extensions/apps/build.md): Getting started guide for building interactive UI applications with MCP Apps
- [MCP Apps](extensions/apps/overview.md): Interactive UI applications that render inside MCP hosts like Claude Desktop

## extensions/auth

- [Enterprise-Managed Authorization](extensions/auth/enterprise-managed-authorization.md): Centralized access control for MCP in enterprise environments via identity providers
- [OAuth Client Credentials](extensions/auth/oauth-client-credentials.md): Machine-to-machine authentication for MCP using the OAuth 2.0 client credentials flow
- [Authorization Extensions](extensions/auth/overview.md): Supplementary authorization mechanisms for the Model Context Protocol

## extensions/events

- [Events](extensions/events/overview.md): Subscribe to events in upstream systems and react when they happen

## extensions/skills

- [Skills](extensions/skills/overview.md): Discover and read Agent Skills from MCP servers

## extensions/tasks

- [Tasks](extensions/tasks/overview.md): Asynchronous task execution for long-running MCP operations

## registry

- [The MCP Registry](registry/about.md): The MCP Registry is the official centralized metadata repository for publicly accessible MCP servers, backed by major trusted contributors to the MCP ecosystem such as Anthropic, GitHub, PulseMCP…
- [MCP Registry Aggregators](registry/aggregators.md): Aggregators are downstream consumers of the MCP Registry that provide additional value.
- [How to Authenticate When Publishing to the Official MCP Registry](registry/authentication.md): You must authenticate before publishing to the official MCP Registry.
- [Frequently Asked Questions](registry/faq.md): Deleted servers are hidden from default API listings but can still be retrieved with `include_deleted=true`.
- [How to Automate Publishing with GitHub Actions](registry/github-actions.md): The examples pin `mcp-publisher` to a specific release and verify its Sigstore bundle before extracting it.
- [The MCP Registry Moderation Policy](registry/moderation-policy.md): This policy applies to the official MCP Registry at `registry.modelcontextprotocol.io`.
- [MCP Registry Supported Package Types](registry/package-types.md): The MCP Registry supports several different package types, and each package type has its own verification method.
- [Quickstart: Publish an MCP Server to the MCP Registry](registry/quickstart.md): This tutorial will show you how to publish an MCP server written in TypeScript to the MCP Registry using the official `mcp-publisher` CLI tool.
- [Publishing Remote Servers](registry/remote-servers.md): A remote server MUST be publicly accessible at its specified URL.
- [Official MCP Registry Terms of Service](registry/terms-of-service.md): These terms (“Terms”) govern your access to and use of the official MCP Registry (the service hosted at https://registry.modelcontextprotocol.io/ or a successor location) (“Registry”), including…
- [Versioning Published MCP Servers](registry/versioning.md): The version string MUST be unique for each publication of the server.

## sdks

- [MCP Python SDK](sdks/python-sdk.md): The SDK averages more than 10 million downloads a day.
- [MCP TypeScript SDK](sdks/typescript-sdk.md): The Model Context Protocol (MCP) allows applications to provide context for LLMs in a standardized way, separating the concerns of providing context from the actual LLM interaction.

## seps

- [SEP-1024: MCP Client Security Requirements for Local Server Installation](seps/1024-mcp-client-security-requirements.md): MCP Client Security Requirements for Local Server Installation
- [SEP-1034: Support default values for all primitive types in elicitation schemas](seps/1034-support-default-values-primitive.md): Support default values for all primitive types in elicitation schemas
- [SEP-1036: URL Mode Elicitation for secure out-of-band interactions](seps/1036-url-mode-elicitation-secure-out.md): URL Mode Elicitation for secure out-of-band interactions
- [SEP-1046: Support OAuth client credentials flow in authorization](seps/1046-support-oauth-client-credentials.md): Support OAuth client credentials flow in authorization
- [SEP-1302: Formalize Working Groups and Interest Groups in MCP Governance](seps/1302-formalize-working-groups-interest.md): Formalize Working Groups and Interest Groups in MCP Governance
- [SEP-1303: Input Validation Errors as Tool Execution Errors](seps/1303-input-validation-errors-tool.md): Input Validation Errors as Tool Execution Errors
- [SEP-1319: Decouple Request Payload from RPC Methods Definition](seps/1319-decouple-request-payload-rpc.md): Decouple Request Payload from RPC Methods Definition
- [SEP-1330: Elicitation Enum Schema Improvements and Standards Compliance](seps/1330-elicitation-enum-schema.md): Elicitation Enum Schema Improvements and Standards Compliance
- [SEP-1577: Sampling With Tools](seps/1577-sampling-with-tools.md): Sampling With Tools
- [SEP-1613: Establish JSON Schema 2020-12 as Default Dialect for MCP](seps/1613-establish-json-schema-2020-12.md): Establish JSON Schema 2020-12 as Default Dialect for MCP
- [SEP-1686: Tasks](seps/1686-tasks.md): Tasks
- [SEP-1699: Support SSE polling via server-side disconnect](seps/1699-support-sse-polling-server-side.md): Support SSE polling via server-side disconnect
- [SEP-1730: SDKs Tiering System](seps/1730-sdks-tiering-system.md): SDKs Tiering System
- [SEP-1850: PR-Based SEP Workflow](seps/1850-pr-based-sep-workflow.md): PR-Based SEP Workflow
- [SEP-1865: MCP Apps - Interactive User Interfaces for MCP](seps/1865-mcp-apps-interactive-user.md): MCP Apps - Interactive User Interfaces for MCP
- [SEP-2085: Governance Succession and Amendment Procedures](seps/2085-governance-succession-and-amendment.md): Governance Succession and Amendment Procedures
- [SEP-2106: Tools `inputSchema` & `outputSchema` Conform to JSON Schema 2020-12](seps/2106-json-schema-2020-12.md): Tools `inputSchema` & `outputSchema` Conform to JSON Schema 2020-12
- [SEP-2127: MCP Server Cards - HTTP Server Discovery](seps/2127-mcp-server-cards.md): MCP Server Cards - HTTP Server Discovery
- [SEP-2133: Extensions](seps/2133-extensions.md): Extensions
- [SEP-2148: MCP Contributor Ladder](seps/2148-contributor-ladder.md): MCP Contributor Ladder
- [SEP-2149: MCP Group Governance and Charter Template](seps/2149-working-group-charter-template.md): MCP Group Governance and Charter Template
- [SEP-2164: Standardize Resource Not Found Error Code](seps/2164-resource-not-found-error.md): Standardize Resource Not Found Error Code
- [SEP-2207: OIDC-Flavored Refresh Token Guidance](seps/2207-oidc-refresh-token-guidance.md): OIDC-Flavored Refresh Token Guidance
- [SEP-2243: HTTP Header Standardization for Streamable HTTP Transport](seps/2243-http-standardization.md): HTTP Header Standardization for Streamable HTTP Transport
- [SEP-2260: Require Server requests to be associated with a Client request.](seps/2260-require-server-requests-associated.md): Require Server requests to be associated with a Client request.
- [SEP-2322: Multi Round-Trip Requests](seps/2322-mrtr.md): Multi Round-Trip Requests
- [SEP-2468: Recommend Issuer (iss) Parameter in MCP Auth Responses](seps/2468-recommend-issuer-claim-for-auth.md): Recommend Issuer (iss) Parameter in MCP Auth Responses
- [SEP-2484: Require Conformance Tests for Standards Track SEPs to Reach Final Status](seps/2484-conformance-tests-required-final.md): Require Conformance Tests for Standards Track SEPs to Reach Final Status
- [SEP-2549: TTL for List Results](seps/2549-ttl-for-list-results.md): TTL for List Results
- [SEP-2567: Sessionless MCP via Explicit State Handles](seps/2567-sessionless-mcp.md): Sessionless MCP via Explicit State Handles
- [SEP-2575: Make MCP Stateless](seps/2575-stateless-mcp.md): Make MCP Stateless
- [SEP-2577: Deprecate Roots, Sampling, and Logging](seps/2577-deprecate-roots-sampling-logging.md): Deprecate Roots, Sampling, and Logging
- [SEP-2596: Specification Feature Lifecycle and Deprecation Policy](seps/2596-spec-feature-lifecycle-deprecation.md): Specification Feature Lifecycle and Deprecation Policy
- [SEP-2640: Skills Extension](seps/2640-skills-extension.md): Skills Extension
- [SEP-2663: Tasks Extension](seps/2663-tasks-extension.md): Tasks Extension
- [SEP-3392: Extension Lifecycle](seps/3392-extension-lifecycle.md): Extension Lifecycle
- [SEP-3398: Release Cycle Updates](seps/3398-release-cycle-updates.md): Release Cycle Updates
- [SEP-3415: Events Extension](seps/3415-events-extension.md): Events Extension
- [SEP-414: Document OpenTelemetry Trace Context Propagation Conventions](seps/414-request-meta.md): Document OpenTelemetry Trace Context Propagation Conventions
- [SEP-932: Model Context Protocol Governance](seps/932-model-context-protocol-governance.md): Model Context Protocol Governance
- [SEP-973: Expose additional metadata for Implementations, Resources, Tools and Prompts](seps/973-expose-additional-metadata.md): Expose additional metadata for Implementations, Resources, Tools and Prompts
- [SEP-985: Align OAuth 2.0 Protected Resource Metadata with RFC 9728](seps/985-align-oauth-20-protected-resource.md): Align OAuth 2.0 Protected Resource Metadata with RFC 9728
- [SEP-986: Specify Format for Tool Names](seps/986-specify-format-for-tool-names.md): Specify Format for Tool Names
- [SEP-990: Enable enterprise IdP policy controls during MCP OAuth flows](seps/990-enable-enterprise-idp-policy.md): Enable enterprise IdP policy controls during MCP OAuth flows
- [SEP-991: Enable URL-based Client Registration using OAuth Client ID Metadata Documents](seps/991-enable-url-based-client-registration.md): Enable URL-based Client Registration using OAuth Client ID Metadata Documents
- [SEP-994: Shared Communication Practices/Guidelines](seps/994-shared-communication.md): Shared Communication Practices/Guidelines

## servers

- [Everything MCP Server](servers/everything.md): This MCP server attempts to exercise all the features of the MCP protocol.
- [Fetch MCP Server](servers/fetch.md): A Model Context Protocol server that provides web content fetching capabilities.
- [Filesystem MCP Server](servers/filesystem.md): Node.js server implementing Model Context Protocol (MCP) for filesystem operations.
- [mcp-server-git: A git MCP server](servers/git.md): A Model Context Protocol server for Git repository interaction and automation.
- [Knowledge Graph Memory Server](servers/memory.md): A basic implementation of persistent memory using a local knowledge graph.
- [Model Context Protocol servers](servers/overview.md): This repository is a collection of *reference implementations* for the Model Context Protocol (MCP), as well as references to community-built servers and additional resources.
- [Sequential Thinking MCP Server](servers/sequentialthinking.md): An MCP server implementation that provides a tool for dynamic and reflective problem-solving through a structured thinking process.
- [Time MCP Server](servers/time.md): A Model Context Protocol server that provides time and timezone conversion capabilities.

## spec

- [Specification](spec/2026-07-28.md) (2026-07-28): Model Context Protocol (MCP) is an open protocol that enables seamless integration between LLM applications and external data sources and tools.
- [Specification](spec/2025-11-25.md) (2025-11-25): Model Context Protocol (MCP) is an open protocol that enables seamless integration between LLM applications and external data sources and tools.
- [Specification](spec/2025-06-18.md) (2025-06-18): Model Context Protocol (MCP) is an open protocol that enables seamless integration between LLM applications and external data sources and tools.
- [Specification](spec/2025-03-26.md) (2025-03-26): Model Context Protocol (MCP) is an open protocol that enables seamless integration between LLM applications and external data sources and tools.
- [Specification](spec/2024-11-05.md) (2024-11-05): Model Context Protocol (MCP) is an open protocol that enables seamless integration between LLM applications and external data sources and tools.
- [Specification](spec/draft.md) (draft): Model Context Protocol (MCP) is an open protocol that enables seamless integration between LLM applications and external data sources and tools.

## spec/2026-07-28

- [Architecture](spec/2026-07-28/architecture.md) (2026-07-28): The Model Context Protocol (MCP) follows a client-host-server architecture where each host can run multiple client instances.
- [Overview](spec/2026-07-28/basic.md) (2026-07-28): All implementations MUST support the base protocol, versioning, and the message patterns.
- [Key Changes](spec/2026-07-28/changelog.md) (2026-07-28): This document lists changes made to the Model Context Protocol (MCP) specification since the previous revision, 2025-11-25.
- [Deprecated Features](spec/2026-07-28/deprecated.md) (2026-07-28): This page is the registry of specification features that are currently in the Deprecated state under the feature lifecycle and deprecation policy (SEP-2596).
- [Schema Reference](spec/2026-07-28/schema.md) (2026-07-28): A response to a request that indicates an error occurred.
- [Overview](spec/2026-07-28/server.md) (2026-07-28)

## spec/2026-07-28/basic

- [Authorization](spec/2026-07-28/basic/authorization.md) (2026-07-28): The Model Context Protocol provides authorization capabilities at the transport level, enabling MCP clients to make requests to restricted MCP servers on behalf of resource owners.
- [Overview](spec/2026-07-28/basic/patterns.md) (2026-07-28): This page defines the message patterns of the core protocol: the ways a client and server compose JSON-RPC requests, responses, and notifications into interactions.
- [Overview](spec/2026-07-28/basic/transports.md) (2026-07-28): This page defines what a transport must provide to carry MCP messages, the standard transport bindings, and the requirements for defining new ones.
- [Versioning and Compatibility](spec/2026-07-28/basic/versioning.md) (2026-07-28): This page defines how a client and server agree on what they are speaking: the protocol version, declared on every request; optional extensions, negotiated through capabilities; and interoperability…

## spec/2026-07-28/basic/authorization

- [Client Registration](spec/2026-07-28/basic/authorization/client-registration.md) (2026-07-28): MCP clients and authorization servers SHOULD support OAuth Client ID Metadata Documents as specified in OAuth Client ID Metadata Document for client registration.
- [Authorization Security Considerations](spec/2026-07-28/basic/authorization/security-considerations.md) (2026-07-28): This document outlines security requirements that implementers MUST consider when building MCP clients and servers.
- [Authorization Server Discovery](spec/2026-07-28/basic/authorization/server-discovery.md) (2026-07-28): This document describes the mechanisms by which MCP servers advertise their associated authorization servers to MCP clients, as well as the discovery process through which MCP clients can determine…

## spec/2026-07-28/basic/patterns

- [Cancellation](spec/2026-07-28/basic/patterns/cancellation.md) (2026-07-28): The Model Context Protocol (MCP) supports optional cancellation of in-progress requests through notification messages.
- [Multi Round-Trip Requests](spec/2026-07-28/basic/patterns/mrtr.md) (2026-07-28): The Model Context Protocol (MCP) defines several ways for servers to request additional information from users during the processing of client requests (such as `roots/list`…
- [Progress](spec/2026-07-28/basic/patterns/progress.md) (2026-07-28): The Model Context Protocol (MCP) supports optional progress tracking for long-running operations through notification messages.
- [Subscriptions](spec/2026-07-28/basic/patterns/subscriptions.md) (2026-07-28): `subscriptions/listen` opens a long-lived notification stream from the server to the client.

## spec/2026-07-28/basic/transports

- [stdio](spec/2026-07-28/basic/transports/stdio.md) (2026-07-28): Standard streams are the canonical channel, but nothing in this binding depends on them except the process lifecycle.
- [Streamable HTTP](spec/2026-07-28/basic/transports/streamable-http.md) (2026-07-28): See Message Flow for sequence diagrams of these interactions.

## spec/2026-07-28/client

- [Elicitation](spec/2026-07-28/client/elicitation.md) (2026-07-28): The Model Context Protocol (MCP) provides a standardized way for servers to request additional information from users through the client during interactions.
- [Roots](spec/2026-07-28/client/roots.md) (2026-07-28): The Model Context Protocol (MCP) provides a standardized way for clients to expose filesystem "roots" to servers.
- [Sampling](spec/2026-07-28/client/sampling.md) (2026-07-28): The Model Context Protocol (MCP) provides a standardized way for servers to request LLM sampling ("completions" or "generations") from language models via clients.

## spec/2026-07-28/server

- [Discovery](spec/2026-07-28/server/discover.md) (2026-07-28): `server/discover` lets a client query a server's supported protocol versions, capabilities, and identity before sending any other requests.
- [Prompts](spec/2026-07-28/server/prompts.md) (2026-07-28): The Model Context Protocol (MCP) provides a standardized way for servers to expose prompt templates to clients.
- [Resources](spec/2026-07-28/server/resources.md) (2026-07-28): The Model Context Protocol (MCP) provides a standardized way for servers to expose resources to clients.
- [Tools](spec/2026-07-28/server/tools.md) (2026-07-28): The Model Context Protocol (MCP) allows servers to expose tools that can be invoked by language models.

## spec/2026-07-28/server/utilities

- [Caching](spec/2026-07-28/server/utilities/caching.md) (2026-07-28): The Model Context Protocol (MCP) supports caching for some results.
- [Completion](spec/2026-07-28/server/utilities/completion.md) (2026-07-28): The Model Context Protocol (MCP) provides a standardized way for servers to offer autocompletion suggestions for the arguments of prompts and resource templates.
- [Logging](spec/2026-07-28/server/utilities/logging.md) (2026-07-28): The Model Context Protocol (MCP) provides a standardized way for servers to send structured log messages to clients.
- [Pagination](spec/2026-07-28/server/utilities/pagination.md) (2026-07-28): The Model Context Protocol (MCP) supports paginating list operations that may return large result sets.

## spec/2025-11-25

- [Architecture](spec/2025-11-25/architecture.md) (2025-11-25): The Model Context Protocol (MCP) follows a client-host-server architecture where each host can run multiple client instances.
- [Overview](spec/2025-11-25/basic.md) (2025-11-25): All implementations MUST support the base protocol and lifecycle management components.
- [Key Changes](spec/2025-11-25/changelog.md) (2025-11-25): This document lists changes made to the Model Context Protocol (MCP) specification since the previous revision, 2025-06-18.
- [Schema Reference](spec/2025-11-25/schema.md) (2025-11-25): A response to a request that indicates an error occurred.
- [Overview](spec/2025-11-25/server.md) (2025-11-25)

## spec/2025-11-25/basic

- [Authorization](spec/2025-11-25/basic/authorization.md) (2025-11-25): The Model Context Protocol provides authorization capabilities at the transport level, enabling MCP clients to make requests to restricted MCP servers on behalf of resource owners.
- [Lifecycle](spec/2025-11-25/basic/lifecycle.md) (2025-11-25): The Model Context Protocol (MCP) defines a rigorous lifecycle for client-server connections that ensures proper capability negotiation and state management.
- [Transports](spec/2025-11-25/basic/transports.md) (2025-11-25): MCP uses JSON-RPC to encode messages. JSON-RPC messages MUST be UTF-8 encoded.

## spec/2025-11-25/basic/utilities

- [Cancellation](spec/2025-11-25/basic/utilities/cancellation.md) (2025-11-25): The Model Context Protocol (MCP) supports optional cancellation of in-progress requests through notification messages.
- [Ping](spec/2025-11-25/basic/utilities/ping.md) (2025-11-25): The Model Context Protocol includes an optional ping mechanism that allows either party to verify that their counterpart is still responsive and the connection is alive.
- [Progress](spec/2025-11-25/basic/utilities/progress.md) (2025-11-25): The Model Context Protocol (MCP) supports optional progress tracking for long-running operations through notification messages.
- [Tasks](spec/2025-11-25/basic/utilities/tasks.md) (2025-11-25): The Model Context Protocol (MCP) allows requestors — which can be either clients or servers, depending on the direction of communication — to augment their requests with tasks.

## spec/2025-11-25/client

- [Elicitation](spec/2025-11-25/client/elicitation.md) (2025-11-25): The Model Context Protocol (MCP) provides a standardized way for servers to request additional information from users through the client during interactions.
- [Roots](spec/2025-11-25/client/roots.md) (2025-11-25): The Model Context Protocol (MCP) provides a standardized way for clients to expose filesystem "roots" to servers.
- [Sampling](spec/2025-11-25/client/sampling.md) (2025-11-25): The Model Context Protocol (MCP) provides a standardized way for servers to request LLM sampling ("completions" or "generations") from language models via clients.

## spec/2025-11-25/server

- [Prompts](spec/2025-11-25/server/prompts.md) (2025-11-25): The Model Context Protocol (MCP) provides a standardized way for servers to expose prompt templates to clients.
- [Resources](spec/2025-11-25/server/resources.md) (2025-11-25): The Model Context Protocol (MCP) provides a standardized way for servers to expose resources to clients.
- [Tools](spec/2025-11-25/server/tools.md) (2025-11-25): The Model Context Protocol (MCP) allows servers to expose tools that can be invoked by language models.

## spec/2025-11-25/server/utilities

- [Completion](spec/2025-11-25/server/utilities/completion.md) (2025-11-25): The Model Context Protocol (MCP) provides a standardized way for servers to offer autocompletion suggestions for the arguments of prompts and resource templates.
- [Logging](spec/2025-11-25/server/utilities/logging.md) (2025-11-25): The Model Context Protocol (MCP) provides a standardized way for servers to send structured log messages to clients.
- [Pagination](spec/2025-11-25/server/utilities/pagination.md) (2025-11-25): The Model Context Protocol (MCP) supports paginating list operations that may return large result sets.

## spec/2025-06-18

- [Architecture](spec/2025-06-18/architecture.md) (2025-06-18): The Model Context Protocol (MCP) follows a client-host-server architecture where each host can run multiple client instances.
- [Overview](spec/2025-06-18/basic.md) (2025-06-18): All implementations MUST support the base protocol and lifecycle management components.
- [Key Changes](spec/2025-06-18/changelog.md) (2025-06-18): This document lists changes made to the Model Context Protocol (MCP) specification since the previous revision, 2025-03-26.
- [Schema Reference](spec/2025-06-18/schema.md) (2025-06-18): A response to a request that indicates an error occurred.
- [Overview](spec/2025-06-18/server.md) (2025-06-18)

## spec/2025-06-18/basic

- [Authorization](spec/2025-06-18/basic/authorization.md) (2025-06-18): The Model Context Protocol provides authorization capabilities at the transport level, enabling MCP clients to make requests to restricted MCP servers on behalf of resource owners.
- [Lifecycle](spec/2025-06-18/basic/lifecycle.md) (2025-06-18): The Model Context Protocol (MCP) defines a rigorous lifecycle for client-server connections that ensures proper capability negotiation and state management.
- [Transports](spec/2025-06-18/basic/transports.md) (2025-06-18): MCP uses JSON-RPC to encode messages. JSON-RPC messages MUST be UTF-8 encoded.

## spec/2025-06-18/basic/utilities

- [Cancellation](spec/2025-06-18/basic/utilities/cancellation.md) (2025-06-18): The Model Context Protocol (MCP) supports optional cancellation of in-progress requests through notification messages.
- [Ping](spec/2025-06-18/basic/utilities/ping.md) (2025-06-18): The Model Context Protocol includes an optional ping mechanism that allows either party to verify that their counterpart is still responsive and the connection is alive.
- [Progress](spec/2025-06-18/basic/utilities/progress.md) (2025-06-18): The Model Context Protocol (MCP) supports optional progress tracking for long-running operations through notification messages.

## spec/2025-06-18/client

- [Elicitation](spec/2025-06-18/client/elicitation.md) (2025-06-18): The Model Context Protocol (MCP) provides a standardized way for servers to request additional information from users through the client during interactions.
- [Roots](spec/2025-06-18/client/roots.md) (2025-06-18): The Model Context Protocol (MCP) provides a standardized way for clients to expose filesystem "roots" to servers.
- [Sampling](spec/2025-06-18/client/sampling.md) (2025-06-18): The Model Context Protocol (MCP) provides a standardized way for servers to request LLM sampling ("completions" or "generations") from language models via clients.

## spec/2025-06-18/server

- [Prompts](spec/2025-06-18/server/prompts.md) (2025-06-18): The Model Context Protocol (MCP) provides a standardized way for servers to expose prompt templates to clients.
- [Resources](spec/2025-06-18/server/resources.md) (2025-06-18): The Model Context Protocol (MCP) provides a standardized way for servers to expose resources to clients.
- [Tools](spec/2025-06-18/server/tools.md) (2025-06-18): The Model Context Protocol (MCP) allows servers to expose tools that can be invoked by language models.

## spec/2025-06-18/server/utilities

- [Completion](spec/2025-06-18/server/utilities/completion.md) (2025-06-18): The Model Context Protocol (MCP) provides a standardized way for servers to offer argument autocompletion suggestions for prompts and resource URIs.
- [Logging](spec/2025-06-18/server/utilities/logging.md) (2025-06-18): The Model Context Protocol (MCP) provides a standardized way for servers to send structured log messages to clients.
- [Pagination](spec/2025-06-18/server/utilities/pagination.md) (2025-06-18): The Model Context Protocol (MCP) supports paginating list operations that may return large result sets.

## spec/2025-03-26

- [Architecture](spec/2025-03-26/architecture.md) (2025-03-26): The Model Context Protocol (MCP) follows a client-host-server architecture where each host can run multiple client instances.
- [Overview](spec/2025-03-26/basic.md) (2025-03-26): All implementations MUST support the base protocol and lifecycle management components.
- [Key Changes](spec/2025-03-26/changelog.md) (2025-03-26): This document lists changes made to the Model Context Protocol (MCP) specification since the previous revision, 2024-11-05.
- [Overview](spec/2025-03-26/server.md) (2025-03-26)

## spec/2025-03-26/basic

- [Authorization](spec/2025-03-26/basic/authorization.md) (2025-03-26): The Model Context Protocol provides authorization capabilities at the transport level, enabling MCP clients to make requests to restricted MCP servers on behalf of resource owners.
- [Lifecycle](spec/2025-03-26/basic/lifecycle.md) (2025-03-26): The Model Context Protocol (MCP) defines a rigorous lifecycle for client-server connections that ensures proper capability negotiation and state management.
- [Transports](spec/2025-03-26/basic/transports.md) (2025-03-26): MCP uses JSON-RPC to encode messages. JSON-RPC messages MUST be UTF-8 encoded.

## spec/2025-03-26/basic/utilities

- [Cancellation](spec/2025-03-26/basic/utilities/cancellation.md) (2025-03-26): The Model Context Protocol (MCP) supports optional cancellation of in-progress requests through notification messages.
- [Ping](spec/2025-03-26/basic/utilities/ping.md) (2025-03-26): The Model Context Protocol includes an optional ping mechanism that allows either party to verify that their counterpart is still responsive and the connection is alive.
- [Progress](spec/2025-03-26/basic/utilities/progress.md) (2025-03-26): The Model Context Protocol (MCP) supports optional progress tracking for long-running operations through notification messages.

## spec/2025-03-26/client

- [Roots](spec/2025-03-26/client/roots.md) (2025-03-26): The Model Context Protocol (MCP) provides a standardized way for clients to expose filesystem "roots" to servers.
- [Sampling](spec/2025-03-26/client/sampling.md) (2025-03-26): The Model Context Protocol (MCP) provides a standardized way for servers to request LLM sampling ("completions" or "generations") from language models via clients.

## spec/2025-03-26/server

- [Prompts](spec/2025-03-26/server/prompts.md) (2025-03-26): The Model Context Protocol (MCP) provides a standardized way for servers to expose prompt templates to clients.
- [Resources](spec/2025-03-26/server/resources.md) (2025-03-26): The Model Context Protocol (MCP) provides a standardized way for servers to expose resources to clients.
- [Tools](spec/2025-03-26/server/tools.md) (2025-03-26): The Model Context Protocol (MCP) allows servers to expose tools that can be invoked by language models.

## spec/2025-03-26/server/utilities

- [Completion](spec/2025-03-26/server/utilities/completion.md) (2025-03-26): The Model Context Protocol (MCP) provides a standardized way for servers to offer argument autocompletion suggestions for prompts and resource URIs.
- [Logging](spec/2025-03-26/server/utilities/logging.md) (2025-03-26): The Model Context Protocol (MCP) provides a standardized way for servers to send structured log messages to clients.
- [Pagination](spec/2025-03-26/server/utilities/pagination.md) (2025-03-26): The Model Context Protocol (MCP) supports paginating list operations that may return large result sets.

## spec/2024-11-05

- [Architecture](spec/2024-11-05/architecture.md) (2024-11-05): The Model Context Protocol (MCP) follows a client-host-server architecture where each host can run multiple client instances.
- [Overview](spec/2024-11-05/basic.md) (2024-11-05): All implementations MUST support the base protocol and lifecycle management components.
- [Overview](spec/2024-11-05/server.md) (2024-11-05)

## spec/2024-11-05/basic

- [Lifecycle](spec/2024-11-05/basic/lifecycle.md) (2024-11-05): The Model Context Protocol (MCP) defines a rigorous lifecycle for client-server connections that ensures proper capability negotiation and state management.
- [Messages](spec/2024-11-05/basic/messages.md) (2024-11-05): Requests are sent from the client to the server or vice versa.
- [Transports](spec/2024-11-05/basic/transports.md) (2024-11-05): Clients SHOULD support stdio whenever possible.

## spec/2024-11-05/basic/utilities

- [Cancellation](spec/2024-11-05/basic/utilities/cancellation.md) (2024-11-05): The Model Context Protocol (MCP) supports optional cancellation of in-progress requests through notification messages.
- [Ping](spec/2024-11-05/basic/utilities/ping.md) (2024-11-05): The Model Context Protocol includes an optional ping mechanism that allows either party to verify that their counterpart is still responsive and the connection is alive.
- [Progress](spec/2024-11-05/basic/utilities/progress.md) (2024-11-05): The Model Context Protocol (MCP) supports optional progress tracking for long-running operations through notification messages.

## spec/2024-11-05/client

- [Roots](spec/2024-11-05/client/roots.md) (2024-11-05): The Model Context Protocol (MCP) provides a standardized way for clients to expose filesystem "roots" to servers.
- [Sampling](spec/2024-11-05/client/sampling.md) (2024-11-05): The Model Context Protocol (MCP) provides a standardized way for servers to request LLM sampling ("completions" or "generations") from language models via clients.

## spec/2024-11-05/server

- [Prompts](spec/2024-11-05/server/prompts.md) (2024-11-05): The Model Context Protocol (MCP) provides a standardized way for servers to expose prompt templates to clients.
- [Resources](spec/2024-11-05/server/resources.md) (2024-11-05): The Model Context Protocol (MCP) provides a standardized way for servers to expose resources to clients.
- [Tools](spec/2024-11-05/server/tools.md) (2024-11-05): The Model Context Protocol (MCP) allows servers to expose tools that can be invoked by language models.

## spec/2024-11-05/server/utilities

- [Completion](spec/2024-11-05/server/utilities/completion.md) (2024-11-05): The Model Context Protocol (MCP) provides a standardized way for servers to offer argument autocompletion suggestions for prompts and resource URIs.
- [Logging](spec/2024-11-05/server/utilities/logging.md) (2024-11-05): The Model Context Protocol (MCP) provides a standardized way for servers to send structured log messages to clients.
- [Pagination](spec/2024-11-05/server/utilities/pagination.md) (2024-11-05): The Model Context Protocol (MCP) supports paginating list operations that may return large result sets.

## spec/draft

- [Architecture](spec/draft/architecture.md) (draft): The Model Context Protocol (MCP) follows a client-host-server architecture where each host can run multiple client instances.
- [Overview](spec/draft/basic.md) (draft): All implementations MUST support the base protocol, versioning, and the message patterns.
- [Changelog](spec/draft/changelog.md) (draft): Changes since the most recent release will accumulate here.
- [Deprecated Features](spec/draft/deprecated.md) (draft): This page is the registry of specification features that are currently in the Deprecated state under the feature lifecycle and deprecation policy (SEP-2596).
- [Schema Reference](spec/draft/schema.md) (draft): A response to a request that indicates an error occurred.
- [Overview](spec/draft/server.md) (draft)

## spec/draft/basic

- [Authorization](spec/draft/basic/authorization.md) (draft): The Model Context Protocol provides authorization capabilities at the transport level, enabling MCP clients to make requests to restricted MCP servers on behalf of resource owners.
- [Overview](spec/draft/basic/patterns.md) (draft): This page defines the message patterns of the core protocol: the ways a client and server compose JSON-RPC requests, responses, and notifications into interactions.
- [Overview](spec/draft/basic/transports.md) (draft): This page defines what a transport must provide to carry MCP messages, the standard transport bindings, and the requirements for defining new ones.
- [Versioning and Compatibility](spec/draft/basic/versioning.md) (draft): This page defines how a client and server agree on what they are speaking: the protocol version, declared on every request; optional extensions, negotiated through capabilities; and interoperability…

## spec/draft/basic/authorization

- [Client Registration](spec/draft/basic/authorization/client-registration.md) (draft): MCP clients and authorization servers SHOULD support OAuth Client ID Metadata Documents as specified in OAuth Client ID Metadata Document for client registration.
- [Authorization Security Considerations](spec/draft/basic/authorization/security-considerations.md) (draft): This document outlines security requirements that implementers MUST consider when building MCP clients and servers.
- [Authorization Server Discovery](spec/draft/basic/authorization/server-discovery.md) (draft): This document describes the mechanisms by which MCP servers advertise their associated authorization servers to MCP clients, as well as the discovery process through which MCP clients can determine…

## spec/draft/basic/patterns

- [Cancellation](spec/draft/basic/patterns/cancellation.md) (draft): The Model Context Protocol (MCP) supports optional cancellation of in-progress requests through notification messages.
- [Multi Round-Trip Requests](spec/draft/basic/patterns/mrtr.md) (draft): The Model Context Protocol (MCP) defines several ways for servers to request additional information from users during the processing of client requests (such as `roots/list`…
- [Progress](spec/draft/basic/patterns/progress.md) (draft): The Model Context Protocol (MCP) supports optional progress tracking for long-running operations through notification messages.
- [Subscriptions](spec/draft/basic/patterns/subscriptions.md) (draft): `subscriptions/listen` opens a long-lived notification stream from the server to the client.

## spec/draft/basic/transports

- [stdio](spec/draft/basic/transports/stdio.md) (draft): Standard streams are the canonical channel, but nothing in this binding depends on them except the process lifecycle.
- [Streamable HTTP](spec/draft/basic/transports/streamable-http.md) (draft): See Message Flow for sequence diagrams of these interactions.

## spec/draft/client

- [Elicitation](spec/draft/client/elicitation.md) (draft): The Model Context Protocol (MCP) provides a standardized way for servers to request additional information from users through the client during interactions.
- [Roots](spec/draft/client/roots.md) (draft): The Model Context Protocol (MCP) provides a standardized way for clients to expose filesystem "roots" to servers.
- [Sampling](spec/draft/client/sampling.md) (draft): The Model Context Protocol (MCP) provides a standardized way for servers to request LLM sampling ("completions" or "generations") from language models via clients.

## spec/draft/server

- [Discovery](spec/draft/server/discover.md) (draft): `server/discover` lets a client query a server's supported protocol versions, capabilities, and identity before sending any other requests.
- [Prompts](spec/draft/server/prompts.md) (draft): The Model Context Protocol (MCP) provides a standardized way for servers to expose prompt templates to clients.
- [Resources](spec/draft/server/resources.md) (draft): The Model Context Protocol (MCP) provides a standardized way for servers to expose resources to clients.
- [Tools](spec/draft/server/tools.md) (draft): The Model Context Protocol (MCP) allows servers to expose tools that can be invoked by language models.

## spec/draft/server/utilities

- [Caching](spec/draft/server/utilities/caching.md) (draft): The Model Context Protocol (MCP) supports caching for some results.
- [Completion](spec/draft/server/utilities/completion.md) (draft): The Model Context Protocol (MCP) provides a standardized way for servers to offer autocompletion suggestions for the arguments of prompts and resource templates.
- [Logging](spec/draft/server/utilities/logging.md) (draft): The Model Context Protocol (MCP) provides a standardized way for servers to send structured log messages to clients.
- [Pagination](spec/draft/server/utilities/pagination.md) (draft): The Model Context Protocol (MCP) supports paginating list operations that may return large result sets.
