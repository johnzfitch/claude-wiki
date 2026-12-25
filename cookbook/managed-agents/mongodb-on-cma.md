---
title: "MongoDB on Claude Managed Agents"
source_url: https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/mongodb_on_cma/README.md
description: "Setup boilerplate for the **Fraud Review Agent with MongoDB Atlas and Claude Managed Agents** cookbook."
---

# MongoDB on Claude Managed Agents

Setup boilerplate for the [**Fraud Review Agent with MongoDB Atlas and Claude Managed Agents**](with-mongodb-atlas.md)
cookbook. The **teaching code lives inline in the notebook** — the four retrieval pipeline
builders, the custom-tool handlers, and the `requires_action` gate loop are all defined there.
This package holds only the pieces the notebook imports rather than reads.

| Module | What's inside |
| --- | --- |
| [`config.py`](https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/mongodb_on_cma/config.py) | Tunables, index names, and the MongoDB server-version check (`supports_rank_fusion`). |
| [`embeddings.py`](https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/mongodb_on_cma/embeddings.py) | An embedding + rerank client that adapts the MongoDB Atlas AI endpoint to the `voyageai` interface, so the cookbook is provider-agnostic. |
| [`tools.py`](https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/mongodb_on_cma/tools.py) | MongoDB Atlas setup — seed the collection, create the vector + Atlas Search indexes and wait until they are queryable and synced, preflight — plus the shared decision/audit document shapers used by the notebook's `record_decision` handler and the AP2 module. |
| [`ap2_mandates.py`](https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/mongodb_on_cma/ap2_mandates.py) | AP2 (Agent Payments Protocol) mandate signing and verification (ES256 JWTs) — a crypto black box the notebook calls through `verify_mandates` and acts on its verdict. |
| [`seed.py`](https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/mongodb_on_cma/seed.py) | Loads the plaintext fixture from [`../example_data/mongodb_on_cma/`](https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/example_data/mongodb_on_cma/seed_transactions.jsonl). |
| [`self_hosted_sandbox/`](mongodb-on-cma/self-hosted-sandbox.md) | The Docker image for the cookbook's Path B: a self-hosted sandbox with `pymongo` inside, where the agent queries MongoDB from `bash` and `MONGO_URI` is an ordinary container env var. Not a Python module, and nothing imports it. |

The MongoDB credential (`MONGO_URI`) only ever lives on your side of the boundary: `pymongo`
runs in the notebook's host-side handlers, never in the agent context or its sandbox. See the
cookbook for the connection pattern and the end-to-end fraud-review agent.
