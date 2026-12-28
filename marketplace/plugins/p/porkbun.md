---
title: "Porkbun"
source_url: https://claude.com/marketplace/plugins/porkbun
description: "Register and manage domains, DNS, DNSSEC, SSL, email forwarding, the marketplace, static hosting, and webhooks through the official Porkbun API."
updated: 2026-12-28
---

# Porkbun

Register and manage domains, DNS, DNSSEC, SSL, email forwarding, the marketplace, static hosting, and webhooks through the official Porkbun API.

[Add to Claude](https://claude.ai/directory/ant.dir.gh.oborseth.porkbun-mcp)

- **Developer tier:** Verified
- **Made by:** [Porkbun LLC](https://porkbun.com/)
- **Listed:** August 2026
- **More info:** [Documentation](https://porkbun.com/api/json/v3/documentation), [Support](https://github.com/oborseth/Porkbun-MCP/issues), [Privacy policy](https://porkbun.com/legal/agreement/privacy_policy)

The official Porkbun MCP server exposes the Porkbun v3 API as native tools for AI agents. Register, renew, and transfer domains; manage DNS and DNSSEC records; retrieve SSL bundles; configure nameservers, glue, URL forwarding, and domain contacts; provision and deploy Secure Static Hosting; and subscribe to signed webhooks — all from your assistant.

Built for autonomous use: write tools attach an Idempotency-Key so retries never double-charge, and per-key domain/IP allowlists let you scope a key to exactly what an agent should touch. The documentation-search and mock tools work with no credentials, and you can mint a free, isolated \*\*sandbox\*\* key to rehearse the full lifecycle without spending money or touching a real registry.

## Tools

`ping`, `check_domain`, `get_registration_requirements`, `get_pricing`, `list_marketplace`, `list_domains`, `get_domain`, `get_balance`, `get_api_settings`, `get_nameservers`, `list_dns_records`, `list_dnssec_records`, `list_url_forwards`, `list_glue_records`, `list_transfers`, `get_transfer_status`, `get_ssl_bundle`, `get_contacts`, `register_domain`, `renew_domain`, `transfer_domain`, `update_auto_renew`, `update_nameservers`, `update_contacts`, `list_hosting_plans`, `create_hosting`, `get_hosting`, `deploy_site`, `list_hosting_files`, `delete_hosting_file`, `make_hosting_dir`, `delete_hosting`, `create_sandbox_key`, `sandbox_topup`, `sandbox_reset`, `sandbox_trigger_webhook`, `mock_call`, `create_dns_record`, `update_dns_record`, `delete_dns_record`, `create_dnssec_record`, `delete_dnssec_record`, `create_url_forward`, `delete_url_forward`, `create_glue_record`, `update_glue_record`, `delete_glue_record`, `list_doc_topics`, `read_doc`, `search_docs`, `get_webhook_event_types`, `list_webhooks`, `get_webhook`, `list_webhook_deliveries`, `get_webhook_delivery`, `create_webhook`, `update_webhook`, `rotate_webhook_secret`, `test_webhook`, `resend_webhook`, `delete_webhook`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
