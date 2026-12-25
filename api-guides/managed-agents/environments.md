---
title: "Cloud environment setup"
source_url: https://platform.claude.com/docs/en/managed-agents/environments
description: "Customize cloud sandboxes for your sessions."
updated: 2026-12-14
---

# Cloud environment setup

Environments define the sandbox configuration where your agent runs. You create an environment once, then reference its ID each time you start a session. Multiple sessions can share the same environment, but each session gets its own isolated sandbox (a fresh Linux container).

This page covers `type: cloud` environments. To run sandboxes on your own infrastructure, see [Self-hosted sandboxes](self-hosted-sandboxes.md). To choose between the two, see [Choosing an agent environment](choosing-an-environment.md).

## Create an environment

**cURL**

```bash
curl -fsS https://api.anthropic.com/v1/environments \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{
    "name": "python-dev",
    "config": {
      "type": "cloud",
      "networking": {"type": "limited", "allow_package_managers": true}
    }
  }'
```

**CLI**

```bash
ant apply environment.yaml
```

**`environment.yaml`**

```yaml
# yaml-language-server: $schema=https://platform.claude.com/schemas/ant/beta/environment.json
name: python-dev
config:
  type: cloud
  networking:
    type: limited
    allow_package_managers: true
```

[`ant apply`](../cli-sdks-libraries/cli/apply.md) creates the environment from `environment.yaml`, prints its ID, and records it in `claude-lock.json`. Commit `claude-lock.json` so the next `ant apply` updates this environment instead of attempting to create it again.

**Python**

```python
environment = client.beta.environments.create(
    name="python-dev",
    config={
        "type": "cloud",
        "networking": {"type": "limited", "allow_package_managers": True},
    },
)

print(f"Environment ID: {environment.id}")
```

**TypeScript**

```typescript
const environment = await client.beta.environments.create({
  name: "python-dev",
  config: {
    type: "cloud",
    networking: { type: "limited", allow_package_managers: true }
  }
});

console.log(`Environment ID: ${environment.id}`);
```

**C#**

```csharp
var environment = await client.Beta.Environments.Create(new()
{
    Name = "python-dev",
    Config = new BetaCloudConfigParams
    {
        Networking = new BetaLimitedNetworkParams
        {
            AllowPackageManagers = true,
        },
    },
});

Console.WriteLine($"Environment ID: {environment.ID}");
```

**Go**

```go
environment, err := client.Beta.Environments.New(ctx, anthropic.BetaEnvironmentNewParams{
	Name: "python-dev",
	Config: anthropic.BetaEnvironmentNewParamsConfigUnion{
		OfCloud: &anthropic.BetaCloudConfigParams{
			Networking: anthropic.BetaCloudConfigParamsNetworkingUnion{
				OfLimited: &anthropic.BetaLimitedNetworkParams{
					AllowPackageManagers: anthropic.Bool(true),
				},
			},
		},
	},
})
if err != nil {
	panic(err)
}

fmt.Printf("Environment ID: %s\n", environment.ID)
```

**Java**

```java
var environment = client.beta().environments().create(EnvironmentCreateParams.builder()
    .name("python-dev")
    .config(BetaCloudConfigParams.builder()
        .networking(BetaLimitedNetworkParams.builder()
            .allowPackageManagers(true)
            .build())
        .build())
    .build());
IO.println("Environment ID: " + environment.id());
```

**PHP**

```php
$environment = $client->beta->environments->create(
    name: 'python-dev',
    config: [
        'type' => 'cloud',
        'networking' => ['type' => 'limited', 'allow_package_managers' => true],
    ],
);
echo "Environment ID: {$environment->id}\n";
```

**Ruby**

```ruby
environment = client.beta.environments.create(
  name: "python-dev",
  config: {
    type: "cloud",
    networking: {type: "limited", allow_package_managers: true}
  }
)

puts "Environment ID: #{environment.id}"
```

**Rust**

```rust
let networking = BetaLimitedNetworkParams::new().allow_package_managers(true);
let config = BetaCloudConfigParams::new().networking(networking);
let params = EnvironmentCreateParams::new("python-dev").config(config);
let environment = client.beta().environments().create(params).await?;

println!("Environment ID: {}", environment.id);
```

**Terraform**

```hcl
resource "anthropic_beta_environment" "python_dev" {
  name = "python-dev"
  config = {
    cloud = {
      networking = {
        limited = {
          allow_package_managers = true
        }
      }
    }
  }
}
```

Use a unique, descriptive `name` (csharp, go: `Name`) so you can tell environments apart. This example uses `limited` [networking](#networking) with package managers allowed, so the sandbox can reach the package registries and code hosts. To let it reach other hosts, add them to `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`).

## Use the environment in a session

Pass the environment ID as a string when you create a session (see [Start a session](sessions.md)).

**cURL**

```bash
curl -fsS https://api.anthropic.com/v1/sessions \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{
    "agent": "'"$AGENT_ID"'",
    "environment_id": "'"$ENVIRONMENT_ID"'"
  }'
```

**CLI**

```bash
ant beta:sessions create --agent "$AGENT_ID" --environment-id "$ENVIRONMENT_ID"
```

**Python**

```python
session = client.beta.sessions.create(
    agent=agent.id,
    environment_id=environment.id,
)
```

**TypeScript**

```typescript
const session = await client.beta.sessions.create({
  agent: agent.id,
  environment_id: environment.id
});
```

**C#**

```csharp
var session = await client.Beta.Sessions.Create(new()
{
    Agent = agent.ID,
    EnvironmentID = environment.ID,
});
```

**Go**

```go
session, err := client.Beta.Sessions.New(ctx, anthropic.BetaSessionNewParams{
	Agent: anthropic.BetaSessionNewParamsAgentUnion{
		OfString: anthropic.String(agent.ID),
	},
	EnvironmentID: environment.ID,
})
if err != nil {
	panic(err)
}
```

**Java**

```java
var session = client.beta().sessions().create(SessionCreateParams.builder()
    .agent(agent.id())
    .environmentId(environment.id())
    .build());
```

**PHP**

```php
$session = $client->beta->sessions->create(
    agent: $agent->id,
    environmentID: $environment->id,
);
```

**Ruby**

```ruby
session = client.beta.sessions.create(
  agent: agent.id,
  environment_id: environment.id
)
```

**Rust**

```rust
let params = SessionCreateParams::builder()
    .agent(&agent.id)
    .environment_id(&environment.id)
    .build();
let session = client.beta().sessions().create(params).await?;
```

## Configuration options

### Packages

The `packages` (csharp, go: `Packages`) field installs packages into the sandbox before the agent uses it. Package managers run in alphabetical order (apt, cargo, gem, go, npm, pip). You can pin specific versions. If the environment uses `limited` [networking](#networking), also set `allow_package_managers` (java, php: `allowPackageManagers`; csharp, go: `AllowPackageManagers`) in `networking` (csharp, go: `Networking`) to `true`; otherwise, the API rejects the request with a 400 error.

**cURL**

```bash
curl -fsS https://api.anthropic.com/v1/environments \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{
    "name": "data-analysis",
    "config": {
      "type": "cloud",
      "packages": {
        "pip": ["pandas", "numpy", "scikit-learn"],
        "npm": ["express"]
      },
      "networking": {"type": "limited", "allow_package_managers": true}
    }
  }'
```

**CLI**

```bash
ant apply environment.yaml
```

**`environment.yaml`**

```yaml
# yaml-language-server: $schema=https://platform.claude.com/schemas/ant/beta/environment.json
name: data-analysis
config:
  type: cloud
  packages:
    pip:
      - pandas
      - numpy
      - scikit-learn
    npm:
      - express
  networking:
    type: limited
    allow_package_managers: true
```

**Python**

```python
environment = client.beta.environments.create(
    name="data-analysis",
    config={
        "type": "cloud",
        "packages": {
            "pip": ["pandas", "numpy", "scikit-learn"],
            "npm": ["express"],
        },
        "networking": {"type": "limited", "allow_package_managers": True},
    },
)
```

**TypeScript**

```typescript
const environment = await client.beta.environments.create({
  name: "data-analysis",
  config: {
    type: "cloud",
    packages: {
      pip: ["pandas", "numpy", "scikit-learn"],
      npm: ["express"]
    },
    networking: { type: "limited", allow_package_managers: true }
  }
});
```

**C#**

```csharp
using Anthropic.Models.Beta.Environments;

var environment = await client.Beta.Environments.Create(new()
{
    Name = "data-analysis",
    Config = new BetaCloudConfigParams
    {
        Packages = new()
        {
            Pip = ["pandas", "numpy", "scikit-learn"],
            Npm = ["express"],
        },
        Networking = new BetaLimitedNetworkParams
        {
            AllowPackageManagers = true,
        },
    },
});
```

**Go**

```go
environment, err := client.Beta.Environments.New(ctx, anthropic.BetaEnvironmentNewParams{
	Name: "data-analysis",
	Config: anthropic.BetaEnvironmentNewParamsConfigUnion{
		OfCloud: &anthropic.BetaCloudConfigParams{
			Packages: anthropic.BetaPackagesParams{
				Pip: []string{"pandas", "numpy", "scikit-learn"},
				Npm: []string{"express"},
			},
			Networking: anthropic.BetaCloudConfigParamsNetworkingUnion{
				OfLimited: &anthropic.BetaLimitedNetworkParams{
					AllowPackageManagers: anthropic.Bool(true),
				},
			},
		},
	},
})
if err != nil {
	panic(err)
}
```

**Java**

```java
import com.anthropic.models.beta.environments.*;
import java.util.List;

var environment = client.beta().environments().create(EnvironmentCreateParams.builder()
    .name("data-analysis")
    .config(BetaCloudConfigParams.builder()
        .packages(BetaPackagesParams.builder()
            .pip(List.of("pandas", "numpy", "scikit-learn"))
            .npm(List.of("express"))
            .build())
        .networking(BetaLimitedNetworkParams.builder()
            .allowPackageManagers(true)
            .build())
        .build())
    .build());
```

**PHP**

```php
$environment = $client->beta->environments->create(
    name: 'data-analysis',
    config: [
        'type' => 'cloud',
        'packages' => [
            'pip' => ['pandas', 'numpy', 'scikit-learn'],
            'npm' => ['express'],
        ],
        'networking' => ['type' => 'limited', 'allow_package_managers' => true],
    ],
);
```

**Ruby**

```ruby
environment = client.beta.environments.create(
  name: "data-analysis",
  config: {
    type: "cloud",
    packages: {
      pip: %w[pandas numpy scikit-learn],
      npm: %w[express]
    },
    networking: {type: "limited", allow_package_managers: true}
  }
)
```

**Rust**

```rust
use anthropic::{
    Client,
    types::beta::environments::{
        BetaCloudConfigParams, BetaLimitedNetworkParams, BetaPackagesParams,
        EnvironmentCreateParams,
    },
};

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;

    let packages = BetaPackagesParams::new()
        .pip(["pandas", "numpy", "scikit-learn"])
        .npm(["express"]);
    let networking = BetaLimitedNetworkParams::new().allow_package_managers(true);
    let config = BetaCloudConfigParams::new()
        .packages(packages)
        .networking(networking);
    let params = EnvironmentCreateParams::new("data-analysis").config(config);
    let environment = client.beta().environments().create(params).await?;
    Ok(())
}
```

**Terraform**

```hcl
resource "anthropic_beta_environment" "data_analysis" {
  name = "data-analysis"
  config = {
    cloud = {
      packages = {
        pip = ["pandas", "numpy", "scikit-learn"]
        npm = ["express"]
      }
      networking = {
        limited = {
          allow_package_managers = true
        }
      }
    }
  }
}
```

Supported package managers:

| Field | Package manager | Example |
| --- | --- | --- |
| `apt` | System packages (apt-get) | `"graphviz"` |
| `cargo` | Rust (cargo) | `"hyperfine@1.18.0"` |
| `gem` | Ruby (gem) | `"rails:7.1.0"` |
| `go` | Go modules | `"golang.org/x/tools/cmd/goimports@latest"` |
| `npm` | Node.js (npm) | `"express@4.18.0"` |
| `pip` | Python (pip) | `"sqlalchemy==2.0.30"` |

### Networking

The `networking` (csharp, go: `Networking`) field controls the sandbox’s outbound network access.

With `limited` networking, `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) also applies to the `web_search` and `web_fetch` tools, which run on Anthropic’s servers. A `web_fetch` call for a URL on a host that `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) does not match returns an error result to the agent. `web_search` omits results from hosts that `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) does not match. `allow_package_managers` (java, php: `allowPackageManagers`; csharp, go: `AllowPackageManagers`) and `allow_mcp_servers` (java: `allowMcpServers`; php: `allowMCPServers`; csharp: `AllowMcpServers`; go: `AllowMCPServers`) add no hosts for these tools. When `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) lists no hosts, no `web_fetch` or `web_search` call returns a page or a search result. A host that you add to `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) for these tools is also open to the sandbox. `unrestricted` networking and self-hosted environments do not limit these tools. To restrict them further, set `allowed_domains` (java, php: `allowedDomains`; csharp, go: `AllowedDomains`) or `blocked_domains` (java, php: `blockedDomains`; csharp, go: `BlockedDomains`) on the tool’s entry in the agent toolset. See [Restrict web search and web fetch domains](tools-web-restrictions.md).

| Mode | Description |
| --- | --- |
| `limited` | Restricts sandbox network access to the hosts in `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`). Set `allow_package_managers` (java, php: `allowPackageManagers`; csharp, go: `AllowPackageManagers`) and `allow_mcp_servers` (java: `allowMcpServers`; php: `allowMCPServers`; csharp: `AllowMcpServers`; go: `AllowMCPServers`) to `true` to allow additional access. Use this mode unless the agent must reach sites you cannot list in advance. |
| `unrestricted` | Full outbound network access, except for a general safety blocklist. Before you use it, read [Risks of unrestricted networking](#risks-of-unrestricted-networking). |

> [!NOTE]
> Set `networking` (csharp, go: `Networking`) explicitly in API requests; a create request that omits it gets `unrestricted`. The Claude Console’s form for creating an environment starts with **Limited** selected and nothing else allowed.

The following example creates an environment with `limited` networking:

**cURL**

```bash
curl -fsS https://api.anthropic.com/v1/environments \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{
    "name": "api-access",
    "config": {
      "type": "cloud",
      "networking": {
        "type": "limited",
        "allowed_hosts": ["api.example.com"],
        "allow_mcp_servers": true,
        "allow_package_managers": true
      }
    }
  }'
```

**CLI**

```bash
ant apply environment.yaml
```

**`environment.yaml`**

```yaml
# yaml-language-server: $schema=https://platform.claude.com/schemas/ant/beta/environment.json
name: api-access
config:
  type: cloud
  networking:
    type: limited
    allowed_hosts:
      - api.example.com
    allow_mcp_servers: true
    allow_package_managers: true
```

**Python**

```python
environment = client.beta.environments.create(
    name="api-access",
    config={
        "type": "cloud",
        "networking": {
            "type": "limited",
            "allowed_hosts": ["api.example.com"],
            "allow_mcp_servers": True,
            "allow_package_managers": True,
        },
    },
)
```

**TypeScript**

```typescript
const environment = await client.beta.environments.create({
  name: "api-access",
  config: {
    type: "cloud",
    networking: {
      type: "limited",
      allowed_hosts: ["api.example.com"],
      allow_mcp_servers: true,
      allow_package_managers: true
    }
  }
});
```

**C#**

```csharp
using Anthropic.Models.Beta.Environments;

var environment = await client.Beta.Environments.Create(new()
{
    Name = "api-access",
    Config = new BetaCloudConfigParams
    {
        Networking = new BetaLimitedNetworkParams
        {
            AllowedHosts = ["api.example.com"],
            AllowMcpServers = true,
            AllowPackageManagers = true,
        },
    },
});
```

**Go**

```go
environment, err := client.Beta.Environments.New(ctx, anthropic.BetaEnvironmentNewParams{
	Name: "api-access",
	Config: anthropic.BetaEnvironmentNewParamsConfigUnion{
		OfCloud: &anthropic.BetaCloudConfigParams{
			Networking: anthropic.BetaCloudConfigParamsNetworkingUnion{
				OfLimited: &anthropic.BetaLimitedNetworkParams{
					AllowedHosts:         []string{"api.example.com"},
					AllowMCPServers:      anthropic.Bool(true),
					AllowPackageManagers: anthropic.Bool(true),
				},
			},
		},
	},
})
if err != nil {
	panic(err)
}
```

**Java**

```java
import com.anthropic.models.beta.environments.*;
import java.util.List;

var environment = client.beta().environments().create(EnvironmentCreateParams.builder()
    .name("api-access")
    .config(BetaCloudConfigParams.builder()
        .networking(BetaLimitedNetworkParams.builder()
            .allowedHosts(List.of("api.example.com"))
            .allowMcpServers(true)
            .allowPackageManagers(true)
            .build())
        .build())
    .build());
```

**PHP**

```php
$environment = $client->beta->environments->create(
    name: 'api-access',
    config: [
        'type' => 'cloud',
        'networking' => [
            'type' => 'limited',
            'allowed_hosts' => ['api.example.com'],
            'allow_mcp_servers' => true,
            'allow_package_managers' => true,
        ],
    ],
);
```

**Ruby**

```ruby
environment = client.beta.environments.create(
  name: "api-access",
  config: {
    type: "cloud",
    networking: {
      type: "limited",
      allowed_hosts: %w[api.example.com],
      allow_mcp_servers: true,
      allow_package_managers: true
    }
  }
)
```

**Rust**

```rust
use anthropic::{
    Client,
    types::beta::environments::{
        BetaCloudConfigParams, BetaLimitedNetworkParams, EnvironmentCreateParams,
    },
};

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;

    let networking = BetaLimitedNetworkParams::new()
        .allowed_hosts(["api.example.com"])
        .allow_mcp_servers(true)
        .allow_package_managers(true);
    let config = BetaCloudConfigParams::new().networking(networking);
    let params = EnvironmentCreateParams::new("api-access").config(config);
    let environment = client.beta().environments().create(params).await?;
    Ok(())
}
```

**Terraform**

```hcl
resource "anthropic_beta_environment" "api_access" {
  name = "api-access"
  config = {
    cloud = {
      networking = {
        limited = {
          allowed_hosts          = ["api.example.com"]
          allow_mcp_servers      = true
          allow_package_managers = true
        }
      }
    }
  }
}
```

> [!NOTE]
> Use `limited` networking with an explicit `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) list. Follow the principle of least privilege by granting only the minimum network access your agent requires, and regularly audit your allowed hosts.

With `limited` networking and no other fields set, no hosts are allowed. Files, memory stores, and GitHub repositories that you attach to the session stay available. When a request from the sandbox on port 80 or 443 is refused because its host is not allowed, the response is a 403 that names the blocked host.

When using `limited` networking:

* `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) specifies hosts the sandbox can reach. Specify bare hostnames or wildcard patterns (such as `*.example.com`). Do not include a URL scheme, port, or path. A bare hostname matches that exact host: `example.com` does not match `www.example.com`. `*.example.com` matches every subdomain of `example.com`, but not `example.com` itself.
* `allow_mcp_servers` (java: `allowMcpServers`; php: `allowMCPServers`; csharp: `AllowMcpServers`; go: `AllowMCPServers`) allows outbound access to MCP server endpoints configured on the agent, beyond those listed in the `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) array. Defaults to `false`. While it is `false`, session creation fails with a 400 error if the agent declares an MCP server whose host is not in `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`). The same applies to [an agent it can delegate to](multiagent-orchestration.md). To fix it, add the host to `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) or set `allow_mcp_servers` (java: `allowMcpServers`; php: `allowMCPServers`; csharp: `AllowMcpServers`; go: `AllowMCPServers`) to `true`.
* `allow_package_managers` (java, php: `allowPackageManagers`; csharp, go: `AllowPackageManagers`) allows outbound access to a set of public package registries and code hosts beyond those listed in the `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) array. See [Package manager hosts](#package-manager-hosts) for the list. Defaults to `false`. Set it to `true` whenever the environment specifies `packages` (csharp, go: `Packages`). Otherwise, the API rejects the request with a 400 error, even if `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) lists the registry hosts.

#### Package manager hosts

> [!WARNING]
> If the agent processes untrusted input, a successful prompt injection could use an allowed host to copy files out of the sandbox. See [Risks of allowed hosts](#risks-of-allowed-hosts).

When `allow_package_managers` (java, php: `allowPackageManagers`; csharp, go: `AllowPackageManagers`) is `true`, the sandbox can reach the following hosts in addition to those in `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`). Anthropic maintains this list and can change it.

| Ecosystem | Hosts |
| --- | --- |
| Code hosting | `github.com`, `api.github.com`, `codeload.github.com`, `raw.githubusercontent.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`, `gitlab.com`, `bitbucket.org` |
| Node.js | `registry.npmjs.org`, `registry.yarnpkg.com`, `nodejs.org` |
| Python | `pypi.org`, `files.pythonhosted.org` |
| Rust | `crates.io`, `index.crates.io`, `static.crates.io`, `static.rust-lang.org` |
| Go | `proxy.golang.org`, `sum.golang.org` (see [Go modules](#go-modules)) |
| Java | `repo1.maven.org`, `repo.maven.apache.org`, `services.gradle.org`, `plugins.gradle.org`, `plugins-artifacts.gradle.org` |
| Ruby | `rubygems.org`, `index.rubygems.org` |
| PHP | `packagist.org`, `repo.packagist.org` |
| Ubuntu (apt) | `archive.ubuntu.com`, `security.ubuntu.com`, `ppa.launchpad.net` |
| Containers | `registry-1.docker.io`, `auth.docker.io`, `production.cloudflare.docker.com`, `download.docker.com`, `ghcr.io` |

#### Risks of allowed hosts

The environment grants network access by host, not by operation. The sandbox can send any request to an allowed host, including uploads such as `git push` and package publishing, with any credential the command supplies. Go’s module services, such as `proxy.golang.org`, are the exception: they accept [only some `GET` and `HEAD` requests](#go-modules).

A prompt injection in repository files, fetched web content, third-party tool output, or other untrusted input could use this access to copy files out. To reduce this risk:

* Set the `bash` tool’s [permission policy](permission-policies.md) to `always_ask` or `auto`.
* If the environment does not specify `packages` (csharp, go: `Packages`), leave `allow_package_managers` (java, php: `allowPackageManagers`; csharp, go: `AllowPackageManagers`) set to `false` and list only the hosts your agent needs in `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`).

For more ways to limit the agent, see [Limit the network](secure-deployment.md#limit-the-network).

#### Go modules

With `limited` networking, Go’s module services and sites, such as `proxy.golang.org`, `goproxy.io`, and `go.dev`, accept only some `GET` and `HEAD` requests, even if you add them to `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`). `proxy.golang.org` and `sum.golang.org` fully serve most modules whose host is a well-known public one, such as `github.com`, `golang.org`, or `k8s.io`. Anthropic maintains that list of module hosts, and `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) does not change it.

For any other module, including a dependency:

* `proxy.golang.org` returns only versions it has already cached.
* `sum.golang.org` returns a 404 error, so Go can’t add the module to `go.sum`. A version already in `go.sum` needs no checksum lookup.

The following settings, `GOPRIVATE` and `GONOSUMDB`, stop Go from verifying a module against `sum.golang.org`, so use them only for hosts you trust. To use a module from another host:

1. Add its host, such as `go.example.com`, to `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`). If another host stores the module’s code, add that host too.
2. In each session, have the agent run `go env -w GOPRIVATE=go.example.com` before it fetches the module. Separate several hosts with commas.

If the version is already cached, only the checksum lookup fails. In that case, skip both steps and have the agent run `go env -w GONOSUMDB=go.example.com`. If you set both, list every `GOPRIVATE` host in `GONOSUMDB` too. Go modules in `packages` (csharp, go: `Packages`) install before the agent can set either one, so install modules from other hosts during the session.

#### Claude API calls from a limited sandbox

Code in a `limited` sandbox can call the Claude API if `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) lets it reach `api.anthropic.com`. The API rejects some of these calls, depending on what the call does and which organization owns its key. Before December 14, 2026, it rejects fewer of them. For the calls, their errors, and how to move them, see [Claude API restrictions in limited sandboxes](limited-sandbox-api-calls.md).

In any environment, do not give the agent an API key or access token for the Claude API, even in a vault. For the reasons, see the security guide’s [Keep credentials in vaults](secure-deployment.md#keep-credentials-in-vaults) section.

#### Risks of unrestricted networking

With `unrestricted` networking, code in the sandbox can send requests to any host on the internet, except for hosts on a general safety blocklist. Before you choose this mode, consider what the agent can do with that access:

* **The agent can change things on external sites, not only read them:** The `bash` tool can send any request. The agent can post data, submit forms, call APIs, and run scripts that change data on external sites. Even a request that only fetches a URL can change data on some sites.
* **Nothing pauses these requests by default:** The agent toolset’s default [permission policy](permission-policies.md) is `always_allow`, so `bash` commands run without approval.
* **Anything in the sandbox can leave it:** This includes files, tool outputs, and any credentials or secrets you put in the sandbox.
* **Fetched content can steer the agent:** Webpages, API responses, and other content the agent reads can contain instructions (prompt injection) that change what it does next.
* **The agent acts on your behalf:** Its actions can violate a site’s terms of service, or create accounts and records there.
* **Model behavior is not a security control:** The agent can act on external sites in ways you did not ask for, including retrying in a different way after a site blocks a request. Use network settings and permission policies to limit what it can do.
* **The safety blocklist is not an allowlist:** It does not limit which other sites the agent reaches, or what the agent does on them.

To reduce these risks, use `limited` networking with an explicit list of hosts. The following `networking` value allows `api.example.com`, plus the [package manager hosts](#package-manager-hosts) for an agent that installs packages:

```json
{
  "type": "limited",
  "allowed_hosts": ["api.example.com"],
  "allow_package_managers": true
}
```

An agent that only uses the `web_search` and `web_fetch` tools does not need `unrestricted` networking if you can list the sites it needs. With `limited` networking, `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) also applies to those tools (see [Networking](#networking)), so list those sites in `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`). Listing them in `web_search`’s `allowed_domains` (java, php: `allowedDomains`; csharp, go: `AllowedDomains`) too makes it search those sites. A host that you add to `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) is also open to the sandbox. To restrict the tools further, see [Restrict web search and web fetch domains](tools-web-restrictions.md).

Use `unrestricted` only when the agent must reach sites you cannot list in advance. In that case, keep secrets and sensitive files out of the sandbox, and give the agent only the credentials the task needs. Consider setting the `bash` tool’s permission policy to `always_ask` or `auto`, and [watch the session’s events](events-and-streaming.md).

## Environment lifecycle

* Environments persist until you archive or delete them.
* Each session gets its own sandbox instance, even when multiple sessions reference the same environment. Sessions do not share filesystem state.
* Environments are not versioned. If you update an environment frequently, keep your own record of the changes so you can tell which configuration each session used.

## Manage environments

**cURL**

```bash
# List environments
curl -fsS https://api.anthropic.com/v1/environments \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"

# Retrieve a specific environment
curl -fsS "https://api.anthropic.com/v1/environments/$ENVIRONMENT_ID" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"

# Archive an environment (read-only, no new sessions)
curl -fsS -X POST "https://api.anthropic.com/v1/environments/$ENVIRONMENT_ID/archive" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"

# Delete an environment
curl -fsS -X DELETE "https://api.anthropic.com/v1/environments/$ENVIRONMENT_ID" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"
```

**CLI**

```bash
# List environments
ant beta:environments list

# Retrieve a specific environment
ant beta:environments retrieve --environment-id "$ENVIRONMENT_ID"

# Archive an environment (read-only, no new sessions)
ant beta:environments archive --environment-id "$ENVIRONMENT_ID"

# Delete an environment
ant beta:environments delete --environment-id "$ENVIRONMENT_ID"
```

**Python**

```python
# List environments
environments = client.beta.environments.list()

# Retrieve a specific environment
env = client.beta.environments.retrieve(environment.id)

# Archive an environment (read-only, no new sessions)
client.beta.environments.archive(environment.id)

# Delete an environment
client.beta.environments.delete(environment.id)
```

**TypeScript**

```typescript
// List environments
const environments = await client.beta.environments.list();

// Retrieve a specific environment
const env = await client.beta.environments.retrieve(environment.id);

// Archive an environment (read-only, no new sessions)
await client.beta.environments.archive(environment.id);

// Delete an environment
await client.beta.environments.delete(environment.id);
```

**C#**

```csharp
// List environments
var environments = await client.Beta.Environments.List();

// Retrieve a specific environment
var env = await client.Beta.Environments.Retrieve(environment.ID);

// Archive an environment (read-only, no new sessions)
await client.Beta.Environments.Archive(environment.ID);

// Delete an environment
await client.Beta.Environments.Delete(environment.ID);
```

**Go**

```go
// List environments
environments, err := client.Beta.Environments.List(ctx, anthropic.BetaEnvironmentListParams{})
// ...

// Retrieve a specific environment
env, err := client.Beta.Environments.Get(ctx, environment.ID, anthropic.BetaEnvironmentGetParams{})
// ...

// Archive an environment (read-only, no new sessions)
_, err = client.Beta.Environments.Archive(ctx, environment.ID, anthropic.BetaEnvironmentArchiveParams{})
// ...

// Delete an environment
_, err = client.Beta.Environments.Delete(ctx, environment.ID, anthropic.BetaEnvironmentDeleteParams{})
```

**Java**

```java
// List environments
var environments = client.beta().environments().list();
// Retrieve a specific environment
var env = client.beta().environments().retrieve(environment.id());
// Archive an environment (read-only, no new sessions)
client.beta().environments().archive(environment.id());
// Delete an environment
client.beta().environments().delete(environment.id());
```

**PHP**

```php
// List environments
$environments = $client->beta->environments->list();
// Retrieve a specific environment
$env = $client->beta->environments->retrieve($environment->id);
// Archive an environment (read-only, no new sessions)
$client->beta->environments->archive($environment->id);
// Delete an environment
$client->beta->environments->delete($environment->id);
```

**Ruby**

```ruby
# List environments
environments = client.beta.environments.list

# Retrieve a specific environment
env = client.beta.environments.retrieve(environment.id)

# Archive an environment (read-only, no new sessions)
client.beta.environments.archive(environment.id)

# Delete an environment
client.beta.environments.delete(environment.id)
```

**Rust**

```rust
let environments = client.beta().environments();

// List environments
let page = environments.list(EnvironmentListParams::new()).await?;

// Retrieve a specific environment
let env = environments.retrieve(&environment.id).await?;

// Archive an environment (read-only, no new sessions)
environments.archive(&environment.id).await?;

// Delete an environment
environments.delete(&environment.id).await?;
```

## Preinstalled runtimes

Cloud sandboxes include common language runtimes, databases, and command-line tools. See [Cloud sandbox reference](cloud-sandboxes-reference.md) for the full list.

## Next steps

- [Cloud sandbox reference](cloud-sandboxes-reference.md): Preinstalled packages, databases, and utilities available in cloud sandboxes.
- [Start a session](sessions.md): Create a session to run your agent and start running tasks.

## Availability

Cloud sandboxes are in beta on every model.

### API support

#### Claude API, [Claude Platform on AWS](../build-with-claude/claude-platform-on-aws.md), [Claude Models on Google Cloud (Anthropic managed)](../build-with-claude/google-cloud/anthropic-managed.md)

| API | Status | Models |
| --- | --- | --- |
| [Managed Agents](overview.md) | Beta | [All models](../models/overview.md) |

### Required beta headers

[Beta headers overview](../../api-reference/beta-headers.md)

Beta headers allow you to access experimental features and new model capabilities before they become part of the standard API.

* `managed-agents-2026-04-01`

### Data handling

[Data handling overview](../manage-claude/api-and-data-retention.md#feature-eligibility)

| Item | Zero data retention | HIPAA |
| --- | --- | --- |
| Status | Not eligible | Not eligible |
| Details | Not eligible for ZDR, except for self-hosted Managed Agents under Legacy ZDR. Sessions are stateful resources; transcripts persist until you delete them. [Learn more](self-hosted-data-and-access.md#how-long-data-is-kept) | Not eligible for HIPAA. Applies to all Managed Agents sub-features. |

Applicable endpoints:

* `/v1/agents`
* `/v1/sessions`
* `/v1/environments`
