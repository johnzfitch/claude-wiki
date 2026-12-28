---
title: "Voila API"
source_url: https://claude.com/marketplace/plugins/voila-api
description: "Voila API: shipment creation, tracking, history, manifesting, webhooks, Sorted/Peoplevox/Mintsoft/Veeqo/JD integration"
updated: 2026-12-28
---

# Voila API

Voila API: shipment creation, tracking, history, manifesting, webhooks, Sorted/Peoplevox/Mintsoft/Veeqo/JD integration

Claude Code:

```
claude plugin install voila-api@claude-plugins-official
```

- **Install in:** Claude Code
- **Made by:** [Thomas Sedman](https://github.com/TSedmanDC)
- **Source:** [GitHub](https://github.com/TSedmanDC/Voila-API-Skill.git)

A definitive integration guide for the Voila API by The Despatch Company. This plugin equips Claude with comprehensive knowledge of Voila's REST API schemas, shipment workflows, and courier management capabilities — covering shipment creation, real-time tracking, manifesting, collections, webhooks, and pricing. It supports three shipping workflows: Smart Shipping (automatic courier selection), Manual Selection, and Bulk Asynchronous processing.

Includes detailed endpoint documentation across nine categories: authentication, couriers, labeling, tracking, smart shipping, pricing and services, webhooks, utilities, and third-party integrations with platforms like Sorted, Peoplevox, Mintsoft, Veeqo, and JD. Bundled Node.js and Python scripts let you query live courier data and field requirements directly.

**How to use:** Once installed, ask Claude about any Voila API operation. Try prompts like: `"Create a shipment using Smart Shipping to a UK address"`, `"How do I set up webhooks for tracking updates?"`, `"Show me how to authenticate with the Voila API"`, `"List available courier services and pricing for my parcel"`, or `"Help me integrate Voila with Mintsoft"`. You can also use `/voila-api` to invoke the skill directly.
