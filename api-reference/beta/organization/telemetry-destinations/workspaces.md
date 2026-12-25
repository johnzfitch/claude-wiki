---
title: "Workspaces (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/telemetry_destinations/workspaces
description: "Add a Telemetry Destination Workspace, List Telemetry Destination Workspaces, Remove a Telemetry Destination Workspace"
---

# Workspaces (Beta)

## List Telemetry Destination Workspaces

**GET** `/v1/organizations/telemetry_destinations/{destination_id}/workspaces`

List the workspaces on a destination's workspace list, newest entry first.

A destination whose `workspaces.type` is `all` doesn't have a list, so its page is empty. The list includes archived workspaces.

See the [OpenTelemetry export guide](../../../../api-guides/manage-claude/opentelemetry/api.md#2-choose-workspaces-for-a-destination) to learn more about choosing the workspaces of a destination.

[Parameters, response and examples](workspaces/list.md)

## Add a Telemetry Destination Workspace

**POST** `/v1/organizations/telemetry_destinations/{destination_id}/workspaces/{workspace_id}`

Add one workspace to a destination's workspace list.

Under `include` the workspace's spans start going to the destination. Under `exclude` they stop. A list holds at most 1,000 workspaces.

Adding a workspace that is already on the list changes nothing and returns the existing entry. An archived workspace that isn't on the list yet can't be added. A destination whose `workspaces.type` is `all` doesn't have a list, so the API returns 400. To change which workspaces such a destination covers, update its `workspaces`.

See the [OpenTelemetry export guide](../../../../api-guides/manage-claude/opentelemetry/api.md#2-choose-workspaces-for-a-destination) to learn more about choosing the workspaces of a destination.

[Parameters, response and examples](workspaces/add.md)

## Remove a Telemetry Destination Workspace

**DELETE** `/v1/organizations/telemetry_destinations/{destination_id}/workspaces/{workspace_id}`

Remove one workspace from a destination's workspace list.

Under `include` the workspace's spans stop going to the destination. Under `exclude` they start. An archived workspace can be removed too.

The API returns 404 when the workspace isn't on the list. A destination whose `workspaces.type` is `all` doesn't have a list, so the API returns 400.

See the [OpenTelemetry export guide](../../../../api-guides/manage-claude/opentelemetry/api.md#2-choose-workspaces-for-a-destination) to learn more about choosing the workspaces of a destination.

[Parameters, response and examples](workspaces/remove.md)

## Domain types

### Beta Deleted Telemetry Destination Workspace

- `BetaDeletedTelemetryDestinationWorkspace object`

  Confirmation that a workspace was removed from a destination's list.

  - `type: "telemetry_destination_workspace_deleted"`
  - `telemetry_destination_id: string`

    ID of the telemetry destination (`tdst_...`).

  - `workspace_id: string`

    ID of the workspace that was removed (`wrkspc_...`).

### Beta Telemetry Destination Workspace

- `BetaTelemetryDestinationWorkspace object`

  A workspace on a telemetry destination's workspace list.

  Under `include`, the destination covers the workspace. Under `exclude`, the destination covers every workspace except this one. The entry doesn't have an `id`. Its `telemetry_destination_id` and `workspace_id` together identify it.

  - `type: "telemetry_destination_workspace"`
  - `created_at: string`

    Time the workspace was added to the list.

    format: date-time

  - `telemetry_destination_id: string`

    ID of the telemetry destination (`tdst_...`).

  - `workspace_id: string`

    ID of the workspace (`wrkspc_...`).
