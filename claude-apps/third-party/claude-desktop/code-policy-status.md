---
title: "Policy status on the device"
source_url: https://claude.com/docs/third-party/claude-desktop/code-policy-status
description: "Find out when Claude Code managed settings replace your Claude Desktop policy on a device, fix the cause, and monitor it from your collector"
updated: 2026-12-23
---

# Policy status on the device

Claude Desktop checks whether Claude Code managed settings replace your policy on the device. Each time it starts Claude Code on the device for a session in the Claude or Code tab, it asks Claude Code whether Claude Code applies the [managed policy](code-keys.md#applied-as-managed-policy) values that Claude Desktop sent. Requires Claude Desktop 5.1231.0 or later.

> [!NOTE]
> These sessions have their own check:
>
> * **A session over SSH**: see [Policy status on the remote host](ssh-policy.md#policy-status-on-the-remote-host)
> * **A Code session in WSL**: see [Policy status in WSL](#policy-status-in-wsl)

## How Claude Desktop reports a replaced policy

If Claude Code answers that it doesn't apply the values, Claude Desktop compares your policy with the managed settings that Claude Code applies instead. If those settings hold every limit from your policy, you get no message, warning, or event.

If a limit is missing, the session continues, and Claude Desktop reports the problem in these places:

* **In a Code session**: a message begins `Your organization's policy isn't fully applied on this computer` and names the missing limits, for example `sandbox.enabled: true`. The message leaves out some values, such as folders, commands, and addresses, so look those up in your configuration. Sessions in the Claude tab show no message.
* **On the device**: Claude Desktop writes a warning to `main.log` in the [logs directory](data-storage.md#where-data-lives) and to the [diagnostic report](installation-troubleshooting.md#generate-a-diagnostic-report). The warning names the affected session types, the limits that are missing, and the fix.
* **On your collector**: if you set [`otlpEndpoint`](configuration.md#otlpendpoint), you receive a `desktop_local_policy_check_failed` event under the `service.name` value `claude-desktop`, unless you set [`otlpDesktopLogLevel`](configuration.md#otlpdesktoploglevel) to `off`.

If Claude Code answers that it doesn't apply the values, Claude Desktop 19.56994.0 or later checks again after each turn, so the message can also appear later in a session. Once no limit is missing, a session that showed the message adds "Your organization's policy applies on this computer again."

> [!WARNING]
> The check passes when Claude Code applies at least one of the sent values, not necessarily all of them. Even with no message and no event, Claude Code can still leave out part of your policy.

## Apply your policy on the device

To have your Claude Desktop policy apply on the device, make a change in whichever of these supplies the device's Claude Code managed settings:

* **A `managed-settings.json` file, a configuration profile, a registry policy, or server-managed settings**: set `parentSettingsBehavior` to `"merge"` in each one that holds your Claude Code policy. Claude Code reads the key only from [the highest-priority one](../../../claude-code/managed-settings.md#how-claude-code-combines-managed-sources) that the session uses. See [Interaction with Claude Code's own managed settings](code.md#interaction-with-claude-codes-own-managed-settings).
* **A [`policyHelper`](../../../claude-code/settings-reference.md#policyhelper)**: add the limits that the message or the warning names to what the helper returns. Claude Code never merges Claude Desktop's values with a helper's output. For the settings that each of your keys produces, see [Applied as managed policy](code-keys.md#applied-as-managed-policy). Everything that the helper returns also applies to Claude Code in the terminal and in IDEs on the device.

To check the fix, have the user start a new session of each type that the warning in `main.log` names, and then generate a [diagnostic report](installation-troubleshooting.md#generate-a-diagnostic-report). Once no limit is missing, `managed-config.txt` in the report no longer lists the warning. `main.log` and your collector don't show the recovery.

If a policy helper returns every limit and the message still appears, update to Claude Desktop 19.56994.0 or later. Earlier versions report a replaced policy whenever a helper supplies the managed settings, including in sessions over SSH and in WSL.

## Policy check event on your collector

The `desktop_local_policy_check_failed` event carries these attributes:

* **`tab`**: `code` for a Code session, or `cowork` for a session in the Claude tab
* **`session_id`**: Claude Desktop's ID for the session that got the answer
* **`why`**: one word for the first kind of limit that is missing, such as `sent_sandbox` for the sandbox settings or `sent_rules` for permission rules, or `settings_unanswered` if Claude Code didn't say which settings it applies. Requires Claude Desktop 19.28495.1 or later

Claude Desktop sends the event when it first [finds a limit missing](#how-claude-desktop-reports-a-replaced-policy), once for Code sessions and once for sessions in the Claude tab. It sends the event again if other limits are missing later, or if a limit is missing after a restart of Claude Desktop or after the check had passed.

The event doesn't name the device. To find the device, identify the user from the event's [user attribution](telemetry-export.md#user-attribution) attributes, and ask that user.

## Policy status in WSL

In Claude Desktop 18.19841.0 or later, Claude Desktop asks Claude Code whether it applies your policy values in a Code session in WSL each time Claude Code starts there. If Claude Code answers no, Claude Desktop 19.56994.0 or later asks again after each turn.

If Claude Code answers no and [a limit from your policy is missing](#how-claude-desktop-reports-a-replaced-policy), the session continues and shows the message under [Policy status on the remote host](ssh-policy.md#policy-status-on-the-remote-host), with `wsl:<distribution>` in place of the host. Your collector receives the [`desktop_ssh_policy_check_failed` event](ssh-policy.md#policy-events-in-your-collector), with `backend_kind` set to `wsl`.

To fix a distribution, set `parentSettingsBehavior` to `"merge"` in the Claude Code managed settings that the distribution uses. To check the fix, have the user start a new session.
