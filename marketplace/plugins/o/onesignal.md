---
title: "OneSignal"
source_url: https://claude.com/marketplace/plugins/onesignal
description: "Use OneSignal in Claude to send email, push notifications, and SMS, create in-app messages, build Journeys and segments, compare campaign results, and set up the OneSignal SDK."
updated: 2027-01-01
---

# OneSignal

Use OneSignal in Claude to send email, push notifications, and SMS, create in-app messages, build Journeys and segments, compare campaign results, and set up the OneSignal SDK.

[Add to Claude](https://claude.ai/plugins/id/7d5c50b2-217d-4380-bb16-2c09f680b79e%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Works with:** Claude Code
- **Categories:** Marketing, Code, Email and messages, Servers and cloud
- **Source:** [GitHub](https://github.com/onesignal/onesignal-agent-plugin)
- **Listed:** September 2026
- **More info:** [Developer website](https://onesignal.com/), [Documentation](https://documentation.onesignal.com/docs/en/model-context-protocol), [Support](https://github.com/OneSignal/onesignal-agent-plugin/issues), [Privacy policy](https://onesignal.com/privacy_policy), [Terms of service](https://onesignal.com/tos)

The OneSignal plugin onboards your own app onto OneSignal from Claude Code. Point Claude at your project and it detects your platform, installs and initializes the OneSignal SDK, sets up your push credentials, and then proves the integration works by sending a real test notification to your device. It supports web, iOS, Android, React Native, Expo, Flutter, Cordova, Ionic, Capacitor and Unity projects.

Three skills run in order. Setup installs the SDK and adds a debug-only verification helper. Credentials walks you through the console steps for Apple APNs keys, Firebase Cloud Messaging, web push, email DNS records and SMS senders, then uploads the keys it can for you. Verify confirms on OneSignal’s side that a message was actually delivered. Every file change is shown as a diff for your approval first, secrets stay in environment variables, and the bundled OneSignal MCP server lets Claude look up users, check delivery stats and send test messages directly.

**How to use:**  
Install the plugin, then describe what you want and Claude picks the right skill. Try “Set up OneSignal in this app”, “Add push notifications to my Expo app”, “Upload my APNs .p8 key to OneSignal”, “Why isn’t my Android push delivering?”, or “Send me a test notification and confirm it arrived”. You’ll need a free OneSignal account, your App ID, a REST API key set as an environment variable, and Python 3.7 or newer. The first time Claude uses the OneSignal MCP server, you sign in once through your browser.

## What’s included

### Connectors

- **Onesignal**: Connects to api.onesignal.com
  - Plugin URL: `https://api.onesignal.com/mcp/oauth`
  - Sign-in: Required
  - Tools: `check_send_volume`, `create_alias_by_subscription`, `create_custom_events`, `create_or_update_alias`, `create_segment`, `create_subscription`, `create_template`, `create_user`, `export_audience_activity_csv`, `export_subscriptions_csv`, `get_app_channel_availability`, `get_active_warm_up_schedules`, `get_custom_events`, `get_email_domains`, `get_email_reputation`, `get_provider_metrics`, `get_provider_metrics_timeseries`, `get_segment`, `get_template`, `get_user_identity`, `get_user_identity_by_subscription`, `list_apps`, `list_messages`, `list_segments`, `list_templates`, `onesignal_config`, `onesignal_health`, `onesignal_reference_overview`, `provision_app_credentials`, `read_skills`, `send_message`, `transfer_subscription`, `unsubscribe_email`, `update_segment`, `update_subscription`, `update_subscription_by_token`, `update_template`, `update_user`, `view_message`, `view_outcomes`, `view_user`

### Skills

- **credentials**: Upload your APNs .p8 key, Firebase FCM service-account JSON, or web Site URL to OneSignal, and get guided setup for Safari certs, email SPF/DKIM/DMARC DNS records, and SMS sender registration. Use whe…
- **setup**: Set up OneSignal in your codebase by asking "set up OneSignal". Detects the platform/framework from your project, guides you through uploading push credentials, installs and sets up the SDK, then hand…
- **verify**: Verify that your OneSignal integration works end to end — builds/runs your app, waits for the first real device subscription to register, sends a real test push, and confirms server-side delivery. Use…
