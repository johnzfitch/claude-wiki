---
title: "Let users sign up and connect to your plugin with their Claude account"
source_url: https://claude.com/resources/articles/connect-plugins-with-claude-account
description: "Developers can now add Claude as a sign in option for their plugin. Available today in beta."
published: 2026-12-16
---

# Let users sign up and connect to your plugin with their Claude account

*Developers can now add Claude as a sign in option for their plugin. Available today in beta.*

Starting today, users can sign up or sign in to supported plugins with their Claude account. Plugins connect Claude to apps and tools. When Claude suggests relevant ones in chat, like a research database for citing sources, new users often need an account first. Now, they can use their Claude account to create one, making it easier to add plugins with fewer logins to manage.

*[Image: Sign in with Claude for plugins]*

## For plugin developers: reach more Claude users

Claude can suggest a plugin to users at the moment they need it. If they’re new to the product, the sign up step can often be where potential new users fall off. To make that step simpler, developers can now add Claude as a sign in option from their plugin’s MCP server.

This helps developers:

- **Acquire new users.** Reduce drop-offs at sign up by making it easier for Claude users to try a product for the first time.
- **Get more existing users connected.** Users who already have an account with a plugin can link to it with their Claude account.

In addition to plugins, developers can add Claude as a sign in option on the login page of their own app or website. If their customers use Claude Platform, developers can also let eligible organizations [link their billing](linked-billing-on-claude-platform.md).

Signing in with Claude works alongside [auto-connect](../../claude-apps/connectors/building/enterprise-managed-auth.md), which lets Team and Enterprise admins connect plugins for everyone in their organization. Supporting both gives a plugin more reach by making it easier for individuals and organizations to connect.

## For Claude users: manage fewer logins

Whether users are signing up for a new app or connecting a plugin, signing in with Claude gives them one less login to manage. Users can now sign in with Claude to plugins from Airtable, Apollo, Clerk, Consensus, Descript, Evernote, Harvest, HyperFrames, Lucid, monday.com, Netlify, Runway, Sentry, Supabase, Supermetrics, Vercel, vidIQ, Webflow, Wix, WordPress.com, Zapier and Zoho, with HubSpot and Plaud coming soon.

*[Image: Sign in with Claude is available on supported plugins]*

## Getting started

The beta is available on Free, Pro, Max, Ultra and Team plans. Signing in with Claude is for account creation and login only and doesn’t include Claude credits or usage from a Claude plan.

Developers can add support for signing in with Claude by creating an app in [Claude Console](https://platform.claude.com/customers/oauth-apps) and following the steps in the [docs](../../api-guides/manage-claude/oauth-apps/sign-in-with-claude.md).
