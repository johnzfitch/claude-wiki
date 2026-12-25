---
title: "Git repositories for self-hosted Claude Managed Agents"
source_url: https://platform.claude.com/docs/en/managed-agents/self-hosted/git-repositories
description: "Choose which Git hosts your agents can clone from and which branches they can push to."
updated: 2026-12-23
---

# Git repositories for self-hosted Claude Managed Agents

> [!NOTE]
> To request access to self-hosted Claude Managed Agents, contact your Anthropic account team. If you belong to a Claude Console organization that already has access, [sign in to the Claude Console](../../home.md) and switch to that organization. Then reload this page.

A session can start with your Git repository cloned in its sandbox, so the agent can read your code and push changes. Your self-hosted Claude Managed Agents server relays the Git traffic and adds your access token on the way, so the token never enters the sandbox. Sessions can use only the Git hosts that you allow.

## When to use Git repositories

Use Git repositories when you:

* Want an agent to review your code or answer questions about it
* Want an agent’s changes on a branch that your team can review

For files that aren’t in a repository, [move data in and out of a session](sandbox-files.md#moving-data-in-and-out) instead.

## Allow a Git host

> [!WARNING]
> Agents can force push to any branch that you allow, which can erase its history. Only your Git host can block a force push, so protect important branches there.

To let agents clone from and push to GitHub or another Git host, follow these steps:

1. In your [settings file](configuration-reference.md#where-settings-go), list the host and the branches that agents can push to:

   ```yaml
   git:
     allowed_hostnames:
       - github.com
     allowed_push_refs:
       - refs/heads/agent/
   ```

   An entry that ends in `/` covers every branch under it, so this example allows `agent/fix-tests` but not `main`. For read-only access, leave out `allowed_push_refs`.

2. If the hostname resolves to a private address and you control its DNS records, also add it to `git.private_hostnames` without a port. If someone else controls them, use the host’s IP address in step 1 and in repository URLs.

3. If the host uses a private certificate authority, [trust that authority](mcp-servers.md#trust-a-private-certificate-authority).

4. [Apply the change](configuration-reference.md#apply-a-change-to-the-settings-file).

## Attach a repository to a session

> [!WARNING]
> Anyone who can commit to a repository can instruct the agent through the skills in its `.claude/skills` directory. Check who can commit before you attach it.

When you create a session, add a `github_repository` resource with the repository’s HTTPS URL and an access token. Use this resource type for any Git host. The requests in [Accessing GitHub](../github.md), including token rotation, work on your server.

In your prompt, tell the agent which branch to push to. Your server names the allowed branches to the agent only after it refuses a push.

Your server doesn’t refresh a session’s clone, so tell the agent to fetch newer commits.

## Confirm a push

Check the branch on your Git host before you treat an agent’s work as saved. Your server’s `git push ref` log line can show an `outcome` of `ok` for a push that the host rejected.

## Considerations

* **Agents can always read a repository’s skills:** Setting `git.repository_skills` to `false` only stops your server from pointing agents to them.
* **Your server connects to the Git host directly:** Git traffic doesn’t use `HTTPS_PROXY`, so your network must allow the connection.
* **Some Git features aren’t available:** Agents can’t use SSH or Git LFS, push tags, or delete branches. Check your repositories against the [Git settings and limits](configuration-reference.md#git-repositories).

## Next steps

- [Accessing GitHub](../github.md): Attach repositories and rotate tokens from your client.
- [Self-hosted Claude Managed Agents troubleshooting](troubleshooting.md#a-repository-is-missing-from-the-sandbox): Find out why a repository is missing from the sandbox.
