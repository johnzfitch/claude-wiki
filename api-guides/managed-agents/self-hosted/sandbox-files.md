---
title: "Sandbox files and time limit in self-hosted Claude Managed Agents"
source_url: https://platform.claude.com/docs/en/managed-agents/self-hosted/sandbox-files
description: "Move files in and out of a session, see how long they last, and prepare for the 1-hour limit on a sandbox."
updated: 2026-12-24
---

# Sandbox files and time limit in self-hosted Claude Managed Agents

> [!NOTE]
> To request access to self-hosted Claude Managed Agents, contact your Anthropic account team. If you belong to a Claude Console organization that already has access, [sign in to the Claude Console](../../home.md) and switch to that organization. Then reload this page.

An agent keeps its files in its sandbox’s working directory. On Kubernetes and Docker Compose, that directory is `/workspace`.

## Moving data in and out

No API serves the working directory, so how you move files depends on what runs your sandboxes.

| Sandboxes | Files in | Files out |
| --- | --- | --- |
| Kubernetes or Docker Compose | Attach [Git repositories](git-repositories.md) to the session. | Have the agent upload the files or run `git push`. |
| A worker that you start | Put files in the working directory before you send the message. | Read them from that directory afterward. |
| A container that you start for each session | [Stage the session’s files](../self-hosted-sandboxes-per-session.md#stage-files-for-a-session) in a directory and mount it as the working directory. | Collect them after the container exits. |

On Kubernetes and Docker Compose, you can also [use the Files API](files.md#what-works-on-your-server) to attach files to a session and download its outputs.

## How long files last

On Kubernetes and Docker Compose, each session has its own `/workspace` volume. A sandbox stops when its session is idle, and the next sandbox finds the same files.

**Docker Compose**

The stack removes a volume, with every file in it, in these cases:

| Session | Volume removed |
| --- | --- |
| Archived | Within about 1 hour |
| Deleted | Within about 2 hours |
| Idle with no tool call waiting | 7 days after its last turn |
| Ended by a failure, even if you archive it | 7 days after its last turn |

A session that’s [waiting for your client or a worker](call-the-api.md#send-a-message-and-read-the-reply) to answer a tool call keeps its volume for as long as it waits.

A session that continues without its volume gets new clones of its repositories and none of its other files.

Two variables in `.env` control idle time:

* **`CMA_SANDBOX_WORKSPACE_KEEP`:** Sets how long an idle session keeps its volume. Use days or hours, such as `30d` or `12h`.
* **`CMA_SANDBOX_MAX_IDLE`:** Sets how long a sandbox keeps running after a turn. The default is 1 minute.

**Kubernetes**

A volume stays until its session ends or passes an idle limit that you set. To remove one or set that limit, follow [Free a session’s volume](kubernetes.md#free-a-sessions-volume).

Deleting a session loses any [changes to memory stores](../self-hosted-sandboxes-memory.md#how-the-worker-handles-memory) that its sandbox hasn’t saved. [Archiving the session first](troubleshooting.md#a-deleted-sessions-last-memory-changes-are-missing) gives the sandbox time to save them.

## Disk space on Docker Compose

Session volumes share the database’s disk and have no size limit, so they can fill it and stop the database. Watch that disk and [free space when it runs low](troubleshooting.md#disk-space-is-low-on-docker-compose). The `docker system df -v` command shows each volume’s size.

> [!WARNING]
> Never run `docker volume prune --all` on the Docker host. It deletes the files of live sessions that are between turns.

## The 1-hour limit

On Kubernetes and Docker Compose, a sandbox stops after about 1 hour, even in the middle of a turn. No setting changes this limit. The turn continues in a new sandbox, and your client gets no event for the switch.

The new sandbox usually starts within about 2 minutes on Docker Compose and 6 minutes on Kubernetes. Only some of the agent’s work carries over:

| Work | In the new sandbox |
| --- | --- |
| Files in `/workspace` | Kept, including any that the interrupted tool call left |
| Files in `/tmp` | Lost |
| Unsaved changes to memory stores | Lost |
| Background commands | Not restarted |
| The interrupted tool call | Runs again from the start, or returns an error if your client approved it |

In a long turn, have the agent upload or push its work as it goes. Avoid commands that cause harm if they run twice.
