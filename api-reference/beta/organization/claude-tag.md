---
title: "Claude Tag (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_tag
description: "Bundles, Slack Channels, Slack Workspaces"
---

# Claude Tag (Beta)

## Domain types

### Beta API Key Scope Missing Error Details

- `BetaAPIKeyScopeMissingErrorDetails object`
  - `error_code: "api_key_scope_missing"`

### Beta Bundle Attachment Not Supported Error Details

- `BetaBundleAttachmentNotSupportedErrorDetails object`
  - `error_code: "bundle_attachment_not_supported"`

### Beta Bundle Limit Exceeded Error Details

- `BetaBundleLimitExceededErrorDetails object`
  - `error_code: "bundle_limit_exceeded"`

### Beta Bundle On Call Error Details

- `BetaBundleOnCallErrorDetails object`
  - `error_code: "bundle_on_call"`

### Beta Claude Tag Credentials Not Enabled Error Details

- `BetaClaudeTagCredentialsNotEnabledErrorDetails object`
  - `error_code: "claude_tag_credentials_not_enabled"`

### Beta Claude Tag Default Setting Source

- `BetaClaudeTagDefaultSettingSource object`

  No settings level sets a value, and the built-in default applies.

  - `type: "default"`

### Beta Claude Tag Guest Policy

- `BetaClaudeTagGuestPolicy = BetaClaudeTagGuestPolicyAllow or BetaClaudeTagGuestPolicyRestrict or BetaClaudeTagGuestPolicyChannelOnly`

  What Claude does in a channel while a Slack guest is in it, for everyone in the channel. It changes nothing in a channel without Slack guests. More types can be added.

  - `BetaClaudeTagGuestPolicyAllow object`

    Claude answers in the channel.

    - `type: "allow"`
  - `BetaClaudeTagGuestPolicyRestrict object`

    Claude does not answer in the channel.

    - `type: "restrict"`
  - `BetaClaudeTagGuestPolicyChannelOnly object`

    Claude answers with only the Bundles attached to the channel itself.

    - `type: "channel_only"`

### Beta Claude Tag Guest Policy Allow

- `BetaClaudeTagGuestPolicyAllow object`

  Claude answers in the channel.

  - `type: "allow"`

### Beta Claude Tag Guest Policy Channel Only

- `BetaClaudeTagGuestPolicyChannelOnly object`

  Claude answers with only the Bundles attached to the channel itself.

  - `type: "channel_only"`

### Beta Claude Tag Guest Policy Restrict

- `BetaClaudeTagGuestPolicyRestrict object`

  Claude does not answer in the channel.

  - `type: "restrict"`

### Beta Claude Tag Reply Mode

- `BetaClaudeTagReplyMode = BetaClaudeTagReplyModeAutomatic or BetaClaudeTagReplyModeMentionOnly or BetaClaudeTagReplyModeAlwaysAwake or BetaClaudeTagReplyModeThread`

  How Claude takes part in a Slack channel. A channel alone stores one. More types can be added.

  - `BetaClaudeTagReplyModeAutomatic object`

    Claude reads along and joins in when it can help, and pauses on its own in quiet or busy channels.

    - `type: "automatic"`
  - `BetaClaudeTagReplyModeMentionOnly object`

    Claude replies only when it is @-mentioned.

    - `type: "mention_only"`
  - `BetaClaudeTagReplyModeAlwaysAwake object`

    Like `automatic`, but Claude never pauses on its own. Available where it is enabled for the channel.

    - `type: "always_awake"`
  - `BetaClaudeTagReplyModeThread object`

    Every new top-level message in the channel gets its own reply from Claude, in a thread under it. Available where it is enabled for the channel, and only once Claude has been used in the channel.

    - `type: "thread"`

### Beta Claude Tag Reply Mode Always Awake

- `BetaClaudeTagReplyModeAlwaysAwake object`

  Like `automatic`, but Claude never pauses on its own. Available where it is enabled for the channel.

  - `type: "always_awake"`

### Beta Claude Tag Reply Mode Automatic

- `BetaClaudeTagReplyModeAutomatic object`

  Claude reads along and joins in when it can help, and pauses on its own in quiet or busy channels.

  - `type: "automatic"`

### Beta Claude Tag Reply Mode Mention Only

- `BetaClaudeTagReplyModeMentionOnly object`

  Claude replies only when it is @-mentioned.

  - `type: "mention_only"`

### Beta Claude Tag Reply Mode Thread

- `BetaClaudeTagReplyModeThread object`

  Every new top-level message in the channel gets its own reply from Claude, in a thread under it. Available where it is enabled for the channel, and only once Claude has been used in the channel.

  - `type: "thread"`

### Beta Claude Tag Setting Source

- `BetaClaudeTagSettingSource = BetaClaudeTagSlackChannelSettingSource or BetaClaudeTagSlackWorkspaceSettingSource or BetaClaudeTagSlackParentChannelSettingSource or 3 more`

  The settings level a value comes from. More types can be added.

  - `BetaClaudeTagSlackChannelSettingSource object`

    The value comes from the addressed Slack channel itself.

    - `type: "slack_channel"`
    - `slack_channel_id: string`

      The channel's identifier, starting with `slch_`.

  - `BetaClaudeTagSlackWorkspaceSettingSource object`

    The value comes from a Slack workspace of the organization.

    - `type: "slack_workspace"`
    - `slack_workspace_id: string`

      The workspace's identifier, starting with `slws_`.

  - `BetaClaudeTagSlackParentChannelSettingSource object`

    The value comes from the channel that a code channel was started from. A parent channel contributes `instructions` and `environment_id` only.

    - `type: "slack_parent_channel"`
    - `slack_channel_id: string`

      The parent channel's identifier, starting with `slch_`.

  - `BetaClaudeTagSlackDefaultSettingSource object`

    The value comes from the organization's Slack defaults, which have no identifier.

    - `type: "slack_default"`
  - `BetaClaudeTagDefaultSettingSource object`

    No settings level sets a value, and the built-in default applies.

    - `type: "default"`
  - `BetaClaudeTagSlackGridChannelSettingSource object`

    The value comes from the addressed channel as it is set up under another workspace of its Enterprise Grid: a channel shared across the Grid keeps one Slack channel identifier in every workspace that sees it.

    - `type: "slack_grid_channel"`
    - `slack: BetaClaudeTagSlackChannelIdentifiers`

      Slack's own identifiers for the channel under that other workspace.

      - `channel_id: string`

        Slack's identifier for the channel, starting with `C` or `G`, such as `C0456EFGH`.

        minLength: 2, maxLength: 32

      - `workspace_id: string`

        Slack's identifier for the workspace the channel is in, starting with `T`, such as `T0123ABCD`.

        minLength: 2, maxLength: 32

### Beta Claude Tag Setting Sources

- `BetaClaudeTagSettingSources object`

  For each setting, the settings level its value in `settings` comes from. Without `include_inherited`, a setting the channel or workspace stores has a source that names the channel or workspace itself, and one it does not store has null, or an empty list for `instructions`. With `include_inherited=true` no member is null: a value that no settings level sets has the source `default`.

  - `enabled: BetaClaudeTagSettingSource or null`

    The settings level `enabled` comes from.

    - `BetaClaudeTagSlackChannelSettingSource object`

      The value comes from the addressed Slack channel itself.

      - `type: "slack_channel"`
      - `slack_channel_id: string`

        The channel's identifier, starting with `slch_`.

    - `BetaClaudeTagSlackWorkspaceSettingSource object`

      The value comes from a Slack workspace of the organization.

      - `type: "slack_workspace"`
      - `slack_workspace_id: string`

        The workspace's identifier, starting with `slws_`.

    - `BetaClaudeTagSlackParentChannelSettingSource object`

      The value comes from the channel that a code channel was started from. A parent channel contributes `instructions` and `environment_id` only.

      - `type: "slack_parent_channel"`
      - `slack_channel_id: string`

        The parent channel's identifier, starting with `slch_`.

    - `BetaClaudeTagSlackDefaultSettingSource object`

      The value comes from the organization's Slack defaults, which have no identifier.

      - `type: "slack_default"`
    - `BetaClaudeTagDefaultSettingSource object`

      No settings level sets a value, and the built-in default applies.

      - `type: "default"`
    - `BetaClaudeTagSlackGridChannelSettingSource object`, described above
  - `environment_id: BetaClaudeTagSettingSource or null`

    The settings level `environment_id` comes from.

  - `guest_policy: BetaClaudeTagSettingSource or null`

    The settings level `guest_policy` comes from.

  - `instructions: array of BetaClaudeTagSettingSource`

    Every settings level that contributes text to `instructions`, broadest first, in the order their text is joined. Empty when none does.

    - `BetaClaudeTagSlackChannelSettingSource object`

      The value comes from the addressed Slack channel itself.

    - `BetaClaudeTagSlackWorkspaceSettingSource object`

      The value comes from a Slack workspace of the organization.

    - `BetaClaudeTagSlackParentChannelSettingSource object`

      The value comes from the channel that a code channel was started from. A parent channel contributes `instructions` and `environment_id` only.

    - `BetaClaudeTagSlackDefaultSettingSource object`

      The value comes from the organization's Slack defaults, which have no identifier.

    - `BetaClaudeTagDefaultSettingSource object`

      No settings level sets a value, and the built-in default applies.

    - `BetaClaudeTagSlackGridChannelSettingSource object`

      The value comes from the addressed channel as it is set up under another workspace of its Enterprise Grid: a channel shared across the Grid keeps one Slack channel identifier in every workspace that sees it.

  - `model: BetaClaudeTagSettingSource or null`

    The settings level `model` comes from.

  - `reply_mode: BetaClaudeTagSettingSource or null`

    The settings level `reply_mode` comes from: the channel when it stores one. With `include_inherited=true` and no stored mode it is `default`.

### Beta Claude Tag Settings

- `BetaClaudeTagSettings object`

  Claude Tag settings. Without `include_inherited`, a setting that is null is not set on the settings level and is inherited. With it, `enabled` and `guest_policy` are never null, `instructions`, `model` and `environment_id` are null when no settings level sets them, and `reply_mode` is null unless the channel itself stores one.

  - `enabled: boolean or null`

    Whether Claude is on. The nearest settings level that sets it decides.

  - `environment_id: string or null`

    The environment Claude's sessions run in, starting with `env_`, or the identifier of a self-hosted runner pool, starting with `ccpool_`. The nearest settings level that sets it decides.

  - `guest_policy: BetaClaudeTagGuestPolicy or null`

    What Claude does in a channel while a Slack guest is in it. The nearest settings level that sets it decides.

    - `BetaClaudeTagGuestPolicyAllow object`

      Claude answers in the channel.

      - `type: "allow"`
    - `BetaClaudeTagGuestPolicyRestrict object`

      Claude does not answer in the channel.

      - `type: "restrict"`
    - `BetaClaudeTagGuestPolicyChannelOnly object`

      Claude answers with only the Bundles attached to the channel itself.

      - `type: "channel_only"`
  - `instructions: string or null`

    Instructions for Claude. Instructions add up: the text of every settings level that sets it is joined, broadest first.

  - `model: string or null`

    The model Claude uses: a model identifier or the name of a model line. The nearest settings level that sets it decides. When none does, Claude uses the product's default model.

  - `reply_mode: BetaClaudeTagReplyMode or null`

    How Claude takes part in the channel. Only a channel stores one, and no settings level passes one on, so it is always null on a workspace. Null on a channel means the channel stores none yet: Claude then follows the reply mode chosen in Slack, if one was, else `automatic`. A stored reply mode can be changed but never cleared.

    - `BetaClaudeTagReplyModeAutomatic object`

      Claude reads along and joins in when it can help, and pauses on its own in quiet or busy channels.

      - `type: "automatic"`
    - `BetaClaudeTagReplyModeMentionOnly object`

      Claude replies only when it is @-mentioned.

      - `type: "mention_only"`
    - `BetaClaudeTagReplyModeAlwaysAwake object`

      Like `automatic`, but Claude never pauses on its own. Available where it is enabled for the channel.

      - `type: "always_awake"`
    - `BetaClaudeTagReplyModeThread object`

      Every new top-level message in the channel gets its own reply from Claude, in a thread under it. Available where it is enabled for the channel, and only once Claude has been used in the channel.

      - `type: "thread"`

### Beta Claude Tag Settings Create

- `BetaClaudeTagSettingsCreate object`

  The settings in a request that sets a Slack channel up. A setting left out is not set. A setting sent as null is cleared.

  - `enabled: optional boolean or null`

    Whether Claude is on. `true` on a channel turns Claude on in it even when its workspace stores `false`. Null clears it.

  - `environment_id: optional string or null`

    The environment Claude's sessions run in: the identifier of an active environment of the organization, starting with `env_`, or of a self-hosted runner pool of the organization that every member may use, starting with `ccpool_`. Null clears it.

    minLength: 1, maxLength: 64

  - `guest_policy: optional BetaClaudeTagGuestPolicy or null`

    What Claude does in a channel while a Slack guest is in it. Null clears it.

    - `BetaClaudeTagGuestPolicyAllow object`

      Claude answers in the channel.

      - `type: "allow"`
    - `BetaClaudeTagGuestPolicyRestrict object`

      Claude does not answer in the channel.

      - `type: "restrict"`
    - `BetaClaudeTagGuestPolicyChannelOnly object`

      Claude answers with only the Bundles attached to the channel itself.

      - `type: "channel_only"`
  - `instructions: optional string or null`

    Instructions for Claude, up to 8,192 characters after leading and trailing white space is trimmed. Null or blank text clears them.

  - `model: optional string or null`

    The model Claude uses: the identifier of a model, or the name of a model line, that the organization is entitled to for Claude Tag. Null clears it.

    minLength: 1, maxLength: 128

  - `reply_mode: optional BetaClaudeTagReplyMode or null`

    How Claude takes part in the channel: `automatic`, `mention_only`, `always_awake` or `thread`. Only a channel takes one: an update of a workspace that sends a value is refused, and one that sends null changes nothing. Null never clears it: sent to a channel that stores none it changes nothing, and sent to a channel that stores one it is refused, because a stored reply mode can be changed but never cleared; a caller that wants Claude's default behavior sends `automatic`.

    - `BetaClaudeTagReplyModeAutomatic object`

      Claude reads along and joins in when it can help, and pauses on its own in quiet or busy channels.

      - `type: "automatic"`
    - `BetaClaudeTagReplyModeMentionOnly object`

      Claude replies only when it is @-mentioned.

      - `type: "mention_only"`
    - `BetaClaudeTagReplyModeAlwaysAwake object`

      Like `automatic`, but Claude never pauses on its own. Available where it is enabled for the channel.

      - `type: "always_awake"`
    - `BetaClaudeTagReplyModeThread object`

      Every new top-level message in the channel gets its own reply from Claude, in a thread under it. Available where it is enabled for the channel, and only once Claude has been used in the channel.

      - `type: "thread"`

### Beta Claude Tag Settings Update

- `BetaClaudeTagSettingsUpdate object`

  The settings to change. A setting left out is unchanged. A setting sent as null is cleared, so it is inherited.

  - `enabled: optional boolean or null`

    Whether Claude is on. `true` on a channel turns Claude on in it even when its workspace stores `false`. Null clears it.

  - `environment_id: optional string or null`

    The environment Claude's sessions run in: the identifier of an active environment of the organization, starting with `env_`, or of a self-hosted runner pool of the organization that every member may use, starting with `ccpool_`. Null clears it.

    minLength: 1, maxLength: 64

  - `guest_policy: optional BetaClaudeTagGuestPolicy or null`

    What Claude does in a channel while a Slack guest is in it. Null clears it.

    - `BetaClaudeTagGuestPolicyAllow object`

      Claude answers in the channel.

      - `type: "allow"`
    - `BetaClaudeTagGuestPolicyRestrict object`

      Claude does not answer in the channel.

      - `type: "restrict"`
    - `BetaClaudeTagGuestPolicyChannelOnly object`

      Claude answers with only the Bundles attached to the channel itself.

      - `type: "channel_only"`
  - `instructions: optional string or null`

    Instructions for Claude, up to 8,192 characters after leading and trailing white space is trimmed. Null or blank text clears them.

  - `model: optional string or null`

    The model Claude uses: the identifier of a model, or the name of a model line, that the organization is entitled to for Claude Tag. Null clears it.

    minLength: 1, maxLength: 128

  - `reply_mode: optional BetaClaudeTagReplyMode or null`

    How Claude takes part in the channel: `automatic`, `mention_only`, `always_awake` or `thread`. Only a channel takes one: an update of a workspace that sends a value is refused, and one that sends null changes nothing. Null never clears it: sent to a channel that stores none it changes nothing, and sent to a channel that stores one it is refused, because a stored reply mode can be changed but never cleared; a caller that wants Claude's default behavior sends `automatic`.

    - `BetaClaudeTagReplyModeAutomatic object`

      Claude reads along and joins in when it can help, and pauses on its own in quiet or busy channels.

      - `type: "automatic"`
    - `BetaClaudeTagReplyModeMentionOnly object`

      Claude replies only when it is @-mentioned.

      - `type: "mention_only"`
    - `BetaClaudeTagReplyModeAlwaysAwake object`

      Like `automatic`, but Claude never pauses on its own. Available where it is enabled for the channel.

      - `type: "always_awake"`
    - `BetaClaudeTagReplyModeThread object`

      Every new top-level message in the channel gets its own reply from Claude, in a thread under it. Available where it is enabled for the channel, and only once Claude has been used in the channel.

      - `type: "thread"`

### Beta Claude Tag Slack Channel Identifiers

- `BetaClaudeTagSlackChannelIdentifiers object`

  The identifiers Slack shows for a channel. They are Slack's own, not identifiers of this API.

  - `channel_id: string`

    Slack's identifier for the channel, starting with `C` or `G`, such as `C0456EFGH`.

    minLength: 2, maxLength: 32

  - `workspace_id: string`

    Slack's identifier for the workspace the channel is in, starting with `T`, such as `T0123ABCD`.

    minLength: 2, maxLength: 32

### Beta Claude Tag Slack Channel Setting Source

- `BetaClaudeTagSlackChannelSettingSource object`

  The value comes from the addressed Slack channel itself.

  - `type: "slack_channel"`
  - `slack_channel_id: string`

    The channel's identifier, starting with `slch_`.

### Beta Claude Tag Slack Default Setting Source

- `BetaClaudeTagSlackDefaultSettingSource object`

  The value comes from the organization's Slack defaults, which have no identifier.

  - `type: "slack_default"`

### Beta Claude Tag Slack Grid Channel Setting Source

- `BetaClaudeTagSlackGridChannelSettingSource object`, described above

### Beta Claude Tag Slack Parent Channel Setting Source

- `BetaClaudeTagSlackParentChannelSettingSource object`

  The value comes from the channel that a code channel was started from. A parent channel contributes `instructions` and `environment_id` only.

  - `type: "slack_parent_channel"`
  - `slack_channel_id: string`

    The parent channel's identifier, starting with `slch_`.

### Beta Claude Tag Slack Workspace Identifiers

- `BetaClaudeTagSlackWorkspaceIdentifiers object`

  The identifier Slack shows for a workspace. It is Slack's own, not an identifier of this API.

  - `workspace_id: string`

    Slack's identifier for the workspace, starting with `T`, such as `T0123ABCD`.

### Beta Claude Tag Slack Workspace Setting Source

- `BetaClaudeTagSlackWorkspaceSettingSource object`

  The value comes from a Slack workspace of the organization.

  - `type: "slack_workspace"`
  - `slack_workspace_id: string`

    The workspace's identifier, starting with `slws_`.

### Beta Claude Tag Writes Not Enabled Error Details

- `BetaClaudeTagWritesNotEnabledErrorDetails object`
  - `error_code: "claude_tag_writes_not_enabled"`

### Beta Compliance Configuration Restricted Error Details

- `BetaComplianceConfigurationRestrictedErrorDetails object`
  - `error_code: "compliance_configuration_restricted"`

### Beta Domain Already Exists Error Details

- `BetaDomainAlreadyExistsErrorDetails object`
  - `domain_id: string`

    That Bundle Domain's identifier, starting with `apr_`.

  - `error_code: "domain_already_exists"`

### Beta Domain Limit Exceeded Error Details

- `BetaDomainLimitExceededErrorDetails object`
  - `error_code: "domain_limit_exceeded"`

### Beta Domain Read Only Error Details

- `BetaDomainReadOnlyErrorDetails object`
  - `error_code: "domain_read_only"`

### Beta Organization Level Scoped API Key Required Error Details

- `BetaOrganizationLevelScopedAPIKeyRequiredErrorDetails object`
  - `error_code: "organization_level_scoped_api_key_required"`

### Beta Plugin Limit Exceeded Error Details

- `BetaPluginLimitExceededErrorDetails object`
  - `error_code: "plugin_limit_exceeded"`

### Beta Plugin Not Available Error Details

- `BetaPluginNotAvailableErrorDetails object`
  - `error_code: "plugin_not_available"`
  - `plugin_ids: array of string`

    Each identifier of the request that names no Plugin available to the organization, in the order sent.

### Beta Repository Limit Exceeded Error Details

- `BetaRepositoryLimitExceededErrorDetails object`
  - `error_code: "repository_limit_exceeded"`

### Beta Repository Not Available Error Details

- `BetaRepositoryNotAvailableErrorDetails object`
  - `error_code: "repository_not_available"`
  - `repositories: array of string`

    Each such entry as sent, in the order sent.

### Beta Repository Read Only Error Details

- `BetaRepositoryReadOnlyErrorDetails object`
  - `error_code: "repository_read_only"`
  - `repositories: array of string`

    Each such entry as sent, in the order sent.

### Beta Repository Renamed Error Details

- `BetaRepositoryRenamedErrorDetails object`
  - `current_names: map[string]`

    Each such entry as sent, mapped to the repository's current entry.

  - `error_code: "repository_renamed"`

### Beta Repository Writable Error Details

- `BetaRepositoryWritableErrorDetails object`
  - `error_code: "repository_writable"`
  - `repositories: array of string`

    Each such entry as sent, in the order sent.

### Beta Slack Channel Set Up Environment Not Found Error Details

- `BetaSlackChannelSetUpEnvironmentNotFoundErrorDetails object`
  - `error_code: "slack_channel_set_up_environment_not_found"`
  - `slack_channel_id: string`

    The identifier of the channel the request set up, starting with `slch_`.

### Beta Slack Channel Set Up Settings Conflict Error Details

- `BetaSlackChannelSetUpSettingsConflictErrorDetails object`
  - `error_code: "slack_channel_set_up_settings_conflict"`

    A stable code that names the cause.

  - `slack_channel_id: string`

    The identifier of the channel the request set up, starting with `slch_`.

### Beta Slack Channel Set Up Settings Refused Error Details

- `BetaSlackChannelSetUpSettingsRefusedErrorDetails object`
  - `error_code: "slack_channel_set_up_settings_refused"`

    A stable code that names the cause.

  - `slack_channel_id: string`

    The identifier of the channel the request set up, starting with `slch_`.

## Errors

### bundle_attachment_not_supported

HTTP status 400

- `error_code: "bundle_attachment_not_supported"`

  The Bundle has an attachment this API does not support editing, so the Bundle can be changed only in claude.ai.

  - `details: BetaBundleAttachmentNotSupportedErrorDetails`
    - `error_code: "bundle_attachment_not_supported"`

### bundle_limit_exceeded

HTTP status 400

- `error_code: "bundle_limit_exceeded"`

  The organization has reached the limit on Bundles.

  - `details: BetaBundleLimitExceededErrorDetails`
    - `error_code: "bundle_limit_exceeded"`

### bundle_on_call

HTTP status 400

- `error_code: "bundle_on_call"`

  This Bundle is managed in claude.ai and can't be changed through the API.

  - `details: BetaBundleOnCallErrorDetails`
    - `error_code: "bundle_on_call"`

### domain_limit_exceeded

HTTP status 400

- `error_code: "domain_limit_exceeded"`

  The Bundle holds as many Bundle Domains as it can. Only a create returns this.

  - `details: BetaDomainLimitExceededErrorDetails`
    - `error_code: "domain_limit_exceeded"`

### domain_read_only

HTTP status 400

- `error_code: "domain_read_only"`

  The Bundle Domain is read-only.

  - `details: BetaDomainReadOnlyErrorDetails`
    - `error_code: "domain_read_only"`

### plugin_limit_exceeded

HTTP status 400

- `error_code: "plugin_limit_exceeded"`

  The update adds an entry, and the list would hold more distinct entries than the limit.

  - `details: BetaPluginLimitExceededErrorDetails`
    - `error_code: "plugin_limit_exceeded"`

### plugin_not_available

HTTP status 400

- `error_code: "plugin_not_available"`

  The update adds a Plugin that is not available to the organization.

  - `details: BetaPluginNotAvailableErrorDetails`
    - `error_code: "plugin_not_available"`
    - `plugin_ids: array of string`

      Each identifier of the request that names no Plugin available to the organization, in the order sent.

### repository_limit_exceeded

HTTP status 400

- `error_code: "repository_limit_exceeded"`

  The update adds an entry, and the request or the Bundle would hold more than the limit.

  - `details: BetaRepositoryLimitExceededErrorDetails`
    - `error_code: "repository_limit_exceeded"`

### repository_not_available

HTTP status 400

- `error_code: "repository_not_available"`

  An added entry names nothing available to the organization.

  - `details: BetaRepositoryNotAvailableErrorDetails`
    - `error_code: "repository_not_available"`
    - `repositories: array of string`

      Each such entry as sent, in the order sent.

### repository_read_only

HTTP status 400

- `error_code: "repository_read_only"`

  An added entry of `repositories` would raise read-only access that the Bundle grants, and the request leaves `read_only_repositories` out.

  - `details: BetaRepositoryReadOnlyErrorDetails`
    - `error_code: "repository_read_only"`
    - `repositories: array of string`

      Each such entry as sent, in the order sent.

### repository_renamed

HTTP status 400

- `error_code: "repository_renamed"`

  An added entry is a former name of a repository that is available to the organization.

  - `details: BetaRepositoryRenamedErrorDetails`
    - `current_names: map[string]`

      Each such entry as sent, mapped to the repository's current entry.

    - `error_code: "repository_renamed"`

### repository_writable

HTTP status 400

- `error_code: "repository_writable"`

  An added entry of `read_only_repositories` names a repository that the Bundle grants write access to, and the request leaves `repositories` out.

  - `details: BetaRepositoryWritableErrorDetails`
    - `error_code: "repository_writable"`
    - `repositories: array of string`

      Each such entry as sent, in the order sent.

### slack_channel_set_up_settings_refused

HTTP status 400

- `error_code: "slack_channel_set_up_settings_refused"`

  The request set the channel up, and `settings` was then refused. The channel stays set up with every setting unset.

  - `details: BetaSlackChannelSetUpSettingsRefusedErrorDetails`
    - `error_code: "slack_channel_set_up_settings_refused"`

      A stable code that names the cause.

    - `slack_channel_id: string`

      The identifier of the channel the request set up, starting with `slch_`.

### api_key_scope_missing

HTTP status 403

- `error_code: "api_key_scope_missing"`

  The API key lacks the scope the request needs: `read:claude_tag` for a read, `write:claude_tag` for a change.

  - `details: BetaAPIKeyScopeMissingErrorDetails`
    - `error_code: "api_key_scope_missing"`

### claude_tag_credentials_not_enabled

HTTP status 403

- `error_code: "claude_tag_credentials_not_enabled"`

  Bundle Credentials are not enabled for the organization. An organization owner can delete the credential in claude.ai.

  - `details: BetaClaudeTagCredentialsNotEnabledErrorDetails`
    - `error_code: "claude_tag_credentials_not_enabled"`

### claude_tag_writes_not_enabled

HTTP status 403

- `error_code: "claude_tag_writes_not_enabled"`

  Changes through the Claude Tag API are not enabled for the organization.

  - `details: BetaClaudeTagWritesNotEnabledErrorDetails`
    - `error_code: "claude_tag_writes_not_enabled"`

### compliance_configuration_restricted

HTTP status 403

- `error_code: "compliance_configuration_restricted"`

  The organization's compliance configuration does not let Claude Tag store anything new.

  - `details: BetaComplianceConfigurationRestrictedErrorDetails`
    - `error_code: "compliance_configuration_restricted"`

### organization_level_scoped_api_key_required

HTTP status 403

- `error_code: "organization_level_scoped_api_key_required"`

  The credential is not a scoped API key that is bound at the organization level.

  - `details: BetaOrganizationLevelScopedAPIKeyRequiredErrorDetails`
    - `error_code: "organization_level_scoped_api_key_required"`

### slack_channel_set_up_environment_not_found

HTTP status 404

- `error_code: "slack_channel_set_up_environment_not_found"`

  `settings.environment_id` names no Environment within the organization's reach, and the request had set the channel up by then. The channel stays set up with every setting unset.

  - `details: BetaSlackChannelSetUpEnvironmentNotFoundErrorDetails`
    - `error_code: "slack_channel_set_up_environment_not_found"`
    - `slack_channel_id: string`

      The identifier of the channel the request set up, starting with `slch_`.

### domain_already_exists

HTTP status 409

- `error_code: "domain_already_exists"`

  Another Bundle Domain of the Bundle has the same `match` and `action`.

  - `details: BetaDomainAlreadyExistsErrorDetails`
    - `domain_id: string`

      That Bundle Domain's identifier, starting with `apr_`.

    - `error_code: "domain_already_exists"`

### slack_channel_set_up_settings_conflict

HTTP status 409

- `error_code: "slack_channel_set_up_settings_conflict"`

  The request set the channel up, and something else then changed the channel or removed it. Nothing of `settings` was stored.

  - `details: BetaSlackChannelSetUpSettingsConflictErrorDetails`
    - `error_code: "slack_channel_set_up_settings_conflict"`

      A stable code that names the cause.

    - `slack_channel_id: string`

      The identifier of the channel the request set up, starting with `slch_`.

## Claude Tag › Slack Channels

### Set Up Slack Channel

**POST** `/v1/organizations/claude_tag/slack_channels`

Set a Slack channel up for Claude Tag and return it with its identifier. If the channel is already set up, whether in claude.ai, by Claude's first use in it or by an earlier request, the existing channel is returned, so the request can be repeated. `settings`, when sent, is applied as an update applies it. Before a channel is set up, Claude's Slack app confirms with Slack that the channel is in the workspace, is not archived and is visible to the app; a channel that fails the confirmation returns 404. Setting the channel up and applying `settings` are two steps: when the second is refused, the response is the refusal, the channel stays set up with every setting unset, and the error's `details.slack_channel_id` holds the channel's identifier.

[Parameters, response and examples](claude-tag/slack-channels/create.md)

### List Slack Channels

**GET** `/v1/organizations/claude_tag/slack_channels`

List the set-up Slack channels of one Slack workspace, newest first by `created_at`. A channel that is not set up is not listed: Slack holds the full list of a workspace's channels. Pass `slack_channel_id` as well to look one channel up by its Slack identifiers: `data` then holds that channel, or is empty when it is not set up, and `limit` and `page` are ignored. A workspace that the organization owns only through a Slack Enterprise Grid returns 404 until it is set up. With `include_inherited=true` each channel's `settings` holds what applies in it, and the request fails with 503 rather than resolve against a settings level that could not be read. A `page` cursor resumes only a request with the same `include_inherited`.

[Parameters, response and examples](claude-tag/slack-channels/list.md)

### Get Slack Channel

**GET** `/v1/organizations/claude_tag/slack_channels/{id}`

Get one Slack channel and its settings. By default `settings` holds what the channel itself stores: a setting that is null there is not set on the channel and is inherited. With `include_inherited=true`, `settings` holds what applies in the channel once the settings levels above it are taken into account, and the request fails with 503 rather than resolve against a settings level that could not be read. Either way `sources` names the settings level each value comes from, so a caller tells the channel's own value from an inherited one by its source, not by whether it is null.

[Parameters, response and examples](claude-tag/slack-channels/retrieve.md)

### Update Slack Channel

**POST** `/v1/organizations/claude_tag/slack_channels/{id}`

Change the settings a Slack channel stores. The update is partial: a setting left out is unchanged, and a setting sent as null is cleared, so the channel inherits it. If any value is refused, no setting in the request is stored. A group direct message takes no settings and returns 400.

[Parameters, response and examples](claude-tag/slack-channels/update.md)

### Remove Slack Channel

**DELETE** `/v1/organizations/claude_tag/slack_channels/{id}`

Remove a Slack channel from Claude Tag. This deletes the channel's stored settings and its Bundle Targets at once, and then, in the background, the channel's sessions and their transcripts, its memory, its routines and the artifacts published from it. None of it can be restored. The channel in Slack and its messages are unchanged. The request is refused with 400 and `error.details.error_code` `slack_channel_enabled` while `enabled` resolves to `true` for the channel, as a read with `include_inherited=true` returns it: set `enabled` to `false` on the channel first. This guards against removing a channel in use by mistake; it is not a way to keep Claude out, because the removal deletes the channel's own `enabled: false` with its other settings, after which the channel inherits again and Claude's next use of it can set it up anew with a new identifier. The identifier returns 404 as soon as the request returns, so a repeated removal returns 404. A group direct message returns 400, and so does a channel that holds configuration this API does not manage.

[Parameters, response and examples](claude-tag/slack-channels/delete.md)

## Claude Tag › Slack Workspaces

### List Slack Workspaces

**GET** `/v1/organizations/claude_tag/slack_workspaces`

List the set-up Slack workspaces the organization owns, newest first by `created_at`. Pass `slack_workspace_id` to look one workspace up by its Slack identifier: `data` then holds that workspace, or is empty when it is not set up. A workspace of a Slack Enterprise Grid the organization has connected returns 404 until it is set up. With `include_inherited=true` each workspace's `settings` holds what applies in it, and the request fails with 503 rather than resolve against a settings level that could not be read. A `page` cursor resumes only a request with the same `include_inherited`.

[Parameters, response and examples](claude-tag/slack-workspaces/list.md)

### Get Slack Workspace

**GET** `/v1/organizations/claude_tag/slack_workspaces/{id}`

Get one Slack workspace and its settings. By default `settings` holds what the workspace itself stores: a setting that is null there is not set on the workspace and is inherited. With `include_inherited=true`, `settings` holds what applies in the workspace once the organization's Slack defaults are taken into account, and the request fails with 503 rather than resolve against a settings level that could not be read. Either way `sources` names the settings level each value comes from.

[Parameters, response and examples](claude-tag/slack-workspaces/retrieve.md)

### Update Slack Workspace

**POST** `/v1/organizations/claude_tag/slack_workspaces/{id}`

Change the settings a Slack workspace stores. The update is partial: a setting left out is unchanged, and a setting sent as null is cleared, so the workspace inherits it. If any value is refused, no setting in the request is stored.

[Parameters, response and examples](claude-tag/slack-workspaces/update.md)

## Claude Tag › Bundles

### List Bundles

**GET** `/v1/organizations/claude_tag/bundles`

List the organization's Bundles, newest first by `created_at`. A Bundle that Claude Tag manages for itself is not listed.

[Parameters, response and examples](claude-tag/bundles/list.md)

### Create Bundle

**POST** `/v1/organizations/claude_tag/bundles`

Create a Bundle. The new Bundle grants nothing and is not attached to anything. Two Bundles can have the same `display_name`, so sending the request again creates a second Bundle. After a timeout or a 5xx error, wait briefly, then list the Bundles before you send the request again. The request returns 400 if the organization already has 400 or more Bundles.

[Parameters, response and examples](claude-tag/bundles/create.md)

### Get Bundle

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}`

Get one Bundle. What the Bundle grants is not returned. Get Bundle Plugins, Get Bundle Repositories, List Bundle Credentials, and List Bundle Domains return its Plugins, repositories, credentials (without any secret), and domains.

[Parameters, response and examples](claude-tag/bundles/retrieve.md)

### Update Bundle

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}`

Change a Bundle's name, description, or instructions. The update is partial: a field left out is unchanged. To clear `description` or `instructions`, send null or an empty string. The later of two updates wins. Sessions that start after the change use the new instructions; sessions already running keep the ones they started with. Some Bundles are managed in claude.ai, and an update of one returns 400.

[Parameters, response and examples](claude-tag/bundles/update.md)

## Claude Tag › Bundles › Plugins

### Get Bundle Plugins

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/plugins`

Get the identifiers of the Plugins a Bundle holds.

[Parameters, response and examples](claude-tag/bundles/plugins/retrieve.md)

### Update Bundle Plugins

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/plugins`

Replace the Plugins a Bundle holds. `plugin_ids` replaces the whole list, null or an empty list clears it, and leaving it out changes nothing. Each Plugin the update adds must be available to the organization; one the Bundle already holds can always be kept. The later of two updates wins. Some Bundles are managed in claude.ai, and an update of one returns 400.

[Parameters, response and examples](claude-tag/bundles/plugins/update.md)

## Claude Tag › Bundles › Repositories

### Get Bundle Repositories

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/repositories`

Get the GitHub repositories a Bundle grants Claude write access or read-only access to, by their current names. Access to a personal account's repositories and access that Claude's GitHub App cannot use now are not returned.

[Parameters, response and examples](claude-tag/bundles/repositories/retrieve.md)

### Update Bundle Repositories

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/repositories`

Replace the GitHub repositories a Bundle grants Claude write access or read-only access to. A list left out is unchanged, and null or an empty list clears it. To move a repository from one list to the other, send both lists. An entry the list does not hold must be available to the organization. Access that a read does not return is left as it is, except that adding `owner/*` removes access to a repository that Claude's GitHub App no longer reaches in that GitHub organization. The later of two updates wins. Some Bundles are managed in claude.ai, and an update of one returns 400.

[Parameters, response and examples](claude-tag/bundles/repositories/update.md)

## Claude Tag › Bundles › Credentials

### List Bundle Credentials

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/credentials`

List the credentials a Bundle holds, newest first by `created_at`. No secret is returned.

[Parameters, response and examples](claude-tag/bundles/credentials/list.md)

### Create Bundle Credential

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/credentials`

Add a credential to a Bundle. Sessions that use the Bundle can then reach the credential's hosts and paths with any HTTP method. Claude Tag adds the credential to those requests. In an Anthropic-hosted environment, this does not apply to Claude's fetch tool or to API requests and Git operations on GitHub. The secret is not tried against the service, and no response returns it. The request can be sent again after a timeout or a 5xx: it returns 409 if the credential was stored.

[Parameters, response and examples](claude-tag/bundles/credentials/create.md)

### Get Bundle Credential

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/credentials/{credential_id}`

Get one credential of a Bundle. No secret is returned.

[Parameters, response and examples](claude-tag/bundles/credentials/retrieve.md)

### Update Bundle Credential

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/credentials/{credential_id}`

Change a credential of a Bundle. It keeps its identifier. If any field is refused, no field is stored. A field left out is unchanged. You must include the secret if the update lets the credential match requests that it did not match before or changes a setting in `auth`. A credential whose `read_only` is true is changed in claude.ai.

[Parameters, response and examples](claude-tag/bundles/credentials/update.md)

### Delete Bundle Credential

**DELETE** `/v1/organizations/claude_tag/bundles/{bundle_id}/credentials/{credential_id}`

Delete a credential and the access to hosts that it gave. Claude Tag stops sending it within about a minute. This does not revoke the secret at the service. You cannot undo a deletion.

[Parameters, response and examples](claude-tag/bundles/credentials/delete.md)

## Claude Tag › Bundles › Domains

### List Bundle Domains

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/domains`

List the hosts that a Bundle allows or blocks, newest first by `created_at`.

[Parameters, response and examples](claude-tag/bundles/domains/list.md)

### Create Bundle Domain

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/domains`

Allow or block requests in the sessions that can use a Bundle. In an Anthropic-hosted environment, this does not apply to Claude's fetch tool or to API requests and Git operations on GitHub. A Bundle attached closer to the channel can override a block. Allowing a named host covers only `GET`, `HEAD`, and `OPTIONS` by default and stops other methods that only the environment allowed. The request can be sent again after a timeout or a 5xx: it returns 409 if the Bundle Domain was stored.

[Parameters, response and examples](claude-tag/bundles/domains/create.md)

### Get Bundle Domain

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/domains/{domain_id}`

Get one Bundle Domain.

[Parameters, response and examples](claude-tag/bundles/domains/retrieve.md)

### Update Bundle Domain

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/domains/{domain_id}`

Change a Bundle Domain. It keeps its identifier. A field left out is unchanged, also inside `match`. A change of `action` must also send `ports`, `methods`, and `path_patterns`.

[Parameters, response and examples](claude-tag/bundles/domains/update.md)

### Delete Bundle Domain

**DELETE** `/v1/organizations/claude_tag/bundles/{bundle_id}/domains/{domain_id}`

Delete a Bundle Domain. Requests that it allowed or blocked are then decided by what else covers them.

[Parameters, response and examples](claude-tag/bundles/domains/delete.md)

## Claude Tag › Bundles › Targets

### List Bundle Targets

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/targets`

List the Slack channels and Slack workspaces a Bundle is attached to, newest first by `created_at`. Only channels and workspaces the organization owns are listed; a Bundle that is attached to anything else has no Bundle Target for it.

[Parameters, response and examples](claude-tag/bundles/targets/list.md)

### Attach Bundle

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/targets`

Attach a Bundle to a Slack channel or a Slack workspace. A Bundle attached to a workspace can be used in the workspace and in every channel in it. Attaching a Bundle to a channel or workspace it is already attached to returns the existing Bundle Target. The channel or workspace must be set up: attaching never sets a channel up. A group direct message takes no Bundle and returns 400.

[Parameters, response and examples](claude-tag/bundles/targets/create.md)

### Get Bundle Target

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/targets/{target_id}`

Get one Bundle Target. Returns 404 when `target_id` is the identifier of another Bundle's Bundle Target, or the Bundle Target was detached.

[Parameters, response and examples](claude-tag/bundles/targets/retrieve.md)

### Detach Bundle

**DELETE** `/v1/organizations/claude_tag/bundles/{bundle_id}/targets/{target_id}`

Detach a Bundle from a Slack channel or a Slack workspace. A repeated detach returns 404.

[Parameters, response and examples](claude-tag/bundles/targets/delete.md)
