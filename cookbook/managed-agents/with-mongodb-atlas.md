---
title: "Fraud Review Agent with MongoDB Atlas and Claude Managed Agents"
source_url: https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/CMA_with_mongodb_atlas.ipynb
description: "Bring MongoDB Atlas to a Claude Managed Agent as its retrieval engine, graph store, and system of record — three credential-safe ways to connect, the four retrieval patterns (vector, full-text, reciprocal rank fusion, $graphLookup) as liftable building blocks, and a human-in-the-loop fraud-review agent that records decisions and an append-only audit trail in the same cluster."
published: 2026-06-22
---

# Fraud Review Agent with MongoDB Atlas and Claude Managed Agents

This cookbook shows how to bring **MongoDB Atlas** to an agent running on
[Claude Managed Agents](../managed-agents.md) (CMA) — as its retrieval engine, its graph store, and its
system of record — using only the standard CMA patterns (custom tools and MCP toolsets), with
**no platform-level MongoDB integration required**. The runnable helpers live beside this
notebook in [`mongodb_on_cma/`](mongodb-on-cma.md). Each section links the full file so the
narrative stays focused on *where MongoDB plugs in* and *where the agent adds value*.

**Where MongoDB Plugs In:** Most agent stacks bolt together three or four systems: a vector
database for semantic search, a separate engine for keywords, a graph store for relationships,
and an operational database for the records themselves. Every seam is another integration,
another credential, another place the agent's view of the world can drift. MongoDB collapses
that into one engine: the same documents are searchable by **vector** (`$vectorSearch`), by
**full-text** (`$search`), as a **hybrid** of the two fused with reciprocal rank fusion, or RRF
(`$rankFusion`), and traversable as a **graph** (`$graphLookup`) — and they are the same
documents the agent reads, writes, and persists its decisions to. One query language, one
cluster, one connection (`pymongo`).

**Where the Agent Adds Value:** CMA runs the agent loop and sandbox on Anthropic's side. Your
application owns the **data path** to MongoDB. The agent reasons over what MongoDB retrieves,
pauses for a human on risky calls through CMA's native `requires_action` gate, and writes its
verdict back — all without the database credential ever entering the agent context or its
sandbox.

> MongoDB here is your **operational data store and retrieval engine** — your system of record,
> controlled by your application. That's distinct from the memory features CMA manages natively
> on the platform. The two are complementary.

**By the end you will be able to:**

- Connect a credential-safe MongoDB Atlas data path into a Claude Managed Agent in three ways.
- Lift vector, full-text, hybrid, and graph retrieval into an agent's custom tools.
- Gate risky agent decisions behind CMA's native human-in-the-loop pause.
- Make one MongoDB Atlas cluster the agent's system of record and audit backbone.

The worked example is a **human-in-the-loop fraud-review agent**, but the patterns are
vertical-agnostic: swap the collection and the tools, and the same shape serves a support,
research, or operations agent.

## What this guide covers

1. [Connect MongoDB to a managed agent](#1-connect-mongodb-to-a-managed-agent)
2. [Retrieve: four patterns, one engine](#2-retrieve-four-patterns-one-engine)
3. [The end-to-end agent: human-in-the-loop fraud review](#3-the-end-to-end-agent-human-in-the-loop-fraud-review)
4. [MongoDB Atlas as the system of record and audit backbone](#4-mongodb-atlas-as-the-system-of-record-and-audit-backbone)
5. [Recap](#5-recap)

```python
%%capture
# Third-party dependencies: the Anthropic SDK (drives Claude Managed Agents via client.beta.*),
# pymongo (the host-side data path), python-dotenv, and cryptography + pyjwt (sign/verify the
# AP2 mandates). This installs the PyPI packages only — the notebook also imports the adjacent
# `mongodb_on_cma/` package and `utilities.py`, so run it from a clone of this repo (see Setup).
%pip install -q "anthropic>=2.0.0" pymongo python-dotenv cryptography pyjwt
```

## Prerequisites

**Required knowledge:** Python and `pymongo` basics, plus passing familiarity with the Claude
API. New to MongoDB + Claude? The
[library-RAG notebook](../third-party/mongodb/rag-using-mongodb.md) covers `$vectorSearch`
first. New to the custom-tool gate?
[`CMA_gate_human_in_the_loop.ipynb`](gate-human-in-the-loop.md) teaches the round-trip.

**Required tools:** Python 3.11+, an [Anthropic API key](https://console.anthropic.com), and a
MongoDB Atlas cluster.

## Setup

**Required:** `MONGO_URI` (an Atlas SRV connection string) plus Anthropic API access. A **free
M0 cluster runs everything in this cookbook** — vector, full-text, hybrid `$rankFusion`, and
graph traversal — so there is no paid-tier requirement. Hybrid search uses the native
`$rankFusion` stage, which needs MongoDB 8.0+; every current Atlas cluster (M0 included) is on
8.0 or later, so this holds by default.

```bash
uv sync --all-extras   # from the repo root
cp .env.example .env    # then add MONGO_URI (and Anthropic auth, if not already configured)
```

**Optional embeddings/rerank provider:** The seed fixture ships precomputed embeddings, so the
cookbook runs without one. To enable the live-embedding and reranker paths, set **one** of
`MDB_ATLAS_API_KEY` (the MongoDB Atlas AI endpoint, serving both `/v1/embeddings` and
`/v1/rerank`) or `VOYAGE_API_KEY` (the `voyageai` SDK). `ENABLE_RERANK=1` adds the reranker
second stage. `AUTO_APPROVE=1` resolves the human gate deterministically for CI. `COOKBOOK_MODEL`
overrides the agent model (default `claude-haiku-5-5`).

**No Atlas cluster yet?** The partner notebook [`rag_using_mongodb.ipynb`](../third-party/mongodb/rag-using-mongodb.md) walks through creating a free cluster and getting your `MONGO_URI`; the [Atlas Search index docs](https://www.mongodb.com/docs/atlas/atlas-search/create-index/) cover index setup.

The teaching code lives **inline in this notebook**: the four retrieval pipeline builders
(Section 2) and the custom-tool handlers plus the `requires_action` gate loop (Section 3). The
[`mongodb_on_cma/`](mongodb-on-cma.md) package next to the notebook holds only setup boilerplate
you import rather than read: [`config.py`](https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/mongodb_on_cma/config.py) (index names + tunables),
[`embeddings.py`](https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/mongodb_on_cma/embeddings.py) (the Atlas/Voyage client),
[`tools.py`](https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/mongodb_on_cma/tools.py) (Atlas seed/index setup + shared decision/audit doc
shapers), [`ap2_mandates.py`](https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/mongodb_on_cma/ap2_mandates.py) (AP2 signing/verification — a
crypto black box you call through `verify_mandates`), and
[`seed.py`](https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/mongodb_on_cma/seed.py) (the example-data loader). Import them, connect the clients,
and resolve the run configuration.

```python
import hashlib
import json
import logging
import os
from datetime import UTC, datetime
from typing import Any

import dotenv
from anthropic import Anthropic
from mongodb_on_cma import (
    EMBED_DIM,
    build_audit_event,
    build_decision_doc,
    ensure_indexes,
    has_anthropic_auth,
    load_seed,
    make_embedding_client,
    missing_required_env,
    preflight,
    prepare_seed,
    rerank,
    resolve_model,
    seed_collection,
    server_version,
    supports_rank_fusion,
)
from mongodb_on_cma.ap2_mandates import (
    attach_mandates,
    store_mandate_receipt,
    tool_verify_mandates,
)
from pymongo import MongoClient
from utilities import wait_for_idle_status

dotenv.load_dotenv()

missing = missing_required_env()
assert not missing, f"Set these in your environment / .env: {missing}"
# Anthropic auth is a soft check: an API key, an auth token, or a profile (e.g. the `ant`
# CLI's workload-identity federation) all work, so warn rather than block if none is set.
if not has_anthropic_auth():
    print(
        "warning: no ANTHROPIC_API_KEY / ANTHROPIC_AUTH_TOKEN / ANTHROPIC_PROFILE found; "
        "relying on the SDK / `ant` CLI to resolve credentials."
    )

MODEL = resolve_model()
ENABLE_RERANK = os.getenv("ENABLE_RERANK", "").lower() in ("1", "true")
AUTO_APPROVE = os.getenv("AUTO_APPROVE", "").lower() in ("1", "true")

# Quiet the SDK's one-shot notice that ANTHROPIC_API_KEY shadows profile/federation
# auto-discovery — expected when an API key is set; harmless under `ant` / WIF auth.
logging.getLogger("anthropic.lib.credentials._auth").setLevel(logging.ERROR)
client = Anthropic()
mongo = MongoClient(os.environ["MONGO_URI"])
db = mongo["fraud_review_demo"]
coll = db["transactions"]
ai_client = make_embedding_client()  # Atlas / Voyage / None (seed ships precomputed vectors)

print(
    f"model={MODEL}  rerank={'on' if ENABLE_RERANK else 'off'}  provider={'yes' if ai_client else 'none'}"
)
```

*Output:*

```text
warning: no ANTHROPIC_API_KEY / ANTHROPIC_AUTH_TOKEN / ANTHROPIC_PROFILE found; relying on the SDK / `ant` CLI to resolve credentials.
model=claude-haiku-4-5  rerank=on  provider=yes
```

## 1. Connect MongoDB to a managed agent

The agent loop and its sandbox are **Anthropic-hosted** — that is what "Managed" means. The
only thing you host is the **data path** to MongoDB. On every path, the MongoDB credential
lives on *your* side of the boundary: it never enters the agent context, a cloud sandbox's
environment, or a file the agent can read.

> **Why this cookbook talks to CMA through `client.beta.*` and not the Claude Agent SDK.**
> Managed Agents (CMA) is a [hosted REST API](../../api-guides/managed-agents/overview.md):
> Anthropic runs the agent loop and the sandbox, and you drive it by creating agents/sessions
> and streaming events through the standard Anthropic SDK's beta surface
> (`client.beta.agents`, `client.beta.sessions`, `client.beta.sessions.events`). There is no
> separate "CMA SDK" — this *is* how you use CMA. The
> [Claude Agent SDK](../../agent-sdk/overview.md)
> (`claude-agent-sdk`, showcased in the repo's
> [`claude_agent_sdk/`](../claude-agent-sdk.md) cookbooks) is a different product: a library that
> runs the agent loop **inside your own process**, on your own infrastructure. The two are
> complementary — you'd prototype locally with the Agent SDK and run in production on CMA — but
> a CMA integration like this one is built on the beta sessions/events API. That choice is also
> what makes the credential boundary below work: because *your* process handles each custom-tool
> call, the MongoDB secret stays host-side (see Path A).

There are three ways to wire the data path. **This cookbook uses Path A throughout** — it is
the recommended, lightest pattern and the one that keeps the credential fully host-side. Paths
B and C are summarized after it for completeness.

### Path A: host-side custom tool (recommended)

Your application defines a `custom` tool. When the agent calls it, the session pauses with
`requires_action`, **your** process runs the query with `pymongo`, and you post back a
`user.custom_tool_result`. The secret never enters the sandbox, MongoDB can sit in a private
VPC, and the agent is constrained to a fixed, audited set of queries. It is the lightest path —
no standing server — and Anthropic's recommended pattern for any secret-bearing data source.

To see the wiring unobscured, here is the whole round-trip with one tiny `find_notes` tool over
a throwaway `notes` collection. **This is the core integration: a few lines of `pymongo`, run
host-side, behind a custom tool.** Section 3 scales this exact shape to five tools and a real
workload.

```python
notes = mongo["cookbook_mongodb_on_cma"]["notes"]
notes.delete_many({})
notes.insert_many(
    [
        {"note_id": "n1", "tag": "todo", "text": "Renew the SSL certificate before it expires."},
        {"note_id": "n2", "tag": "idea", "text": "Add a dark-mode toggle to the dashboard."},
        {"note_id": "n3", "tag": "todo", "text": "Email the quarterly report to the finance team."},
    ]
)

notes_agent = client.beta.agents.create(
    name="cookbook-mongodb-notes",
    # Tells Anthropic which cookbook this agent came from. Safe to remove.
    metadata={"anthropic_cookbook": "claude-cookbooks/cma-with-mongodb-atlas"},
    model=MODEL,
    system=(
        "You answer questions about the user's notes. Use the find_notes tool to fetch notes "
        "(optionally filtered by `tag`) before answering, then give a concise final answer."
    ),
    tools=[
        {
            "type": "agent_toolset_20260401",
            "default_config": {"enabled": True, "permission_policy": {"type": "always_allow"}},
        },
        {
            "type": "custom",
            "name": "find_notes",
            "description": "Return stored notes, optionally filtered by tag (e.g. 'todo', 'idea').",
            "input_schema": {
                "type": "object",
                "properties": {"tag": {"type": "string", "description": "optional tag filter"}},
                "required": [],
            },
        },
    ],
)
notes_env = client.beta.environments.create(
    name="cookbook-mongodb-notes-env", config={"type": "cloud", "networking": {"type": "limited"}}
)
notes_session = client.beta.sessions.create(
    environment_id=notes_env.id,
    agent={"type": "agent", "id": notes_agent.id, "version": notes_agent.version},
    title="MongoDB notes (host-side custom tool)",
)
print(f"seeded {notes.count_documents({})} notes; session: {notes_session.id}")
```

*Output:*

```text
seeded 3 notes; session: sesn_016ufm58BVJ8aZeWjUt39bsq
```

Open the event stream, ask a question, and drive the round-trip: on each
`agent.custom_tool_use`, run the query **host-side** with `pymongo` and post back a
`user.custom_tool_result`. Results are projected with `{"_id": 0}` because a raw MongoDB
`ObjectId` is not JSON-serializable.

```python
def run_find_notes(args: dict) -> dict:
    """Host-side handler: pymongo runs here; _id (ObjectId) is projected out so the result is JSON-able."""
    flt = {"tag": args["tag"]} if args.get("tag") else {}
    return {"notes": list(notes.find(flt, {"_id": 0}))}


tool_use_events, responded, round_trips = {}, set(), []
question = "Using find_notes, list every note tagged 'todo', then tell me how many there are."

with client.beta.sessions.events.stream(notes_session.id) as stream:
    client.beta.sessions.events.send(
        session_id=notes_session.id,
        events=[{"type": "user.message", "content": [{"type": "text", "text": question}]}],
    )
    for ev in stream:
        if ev.type == "agent.custom_tool_use":
            tool_use_events[ev.id] = ev
        elif ev.type == "session.status_idle" and ev.stop_reason:
            if ev.stop_reason.type == "requires_action":
                for event_id in ev.stop_reason.event_ids:
                    if event_id in responded:
                        continue
                    tev = tool_use_events[event_id]
                    result = (
                        run_find_notes(tev.input)
                        if tev.name == "find_notes"
                        else {"error": "unknown"}
                    )
                    if tev.name == "find_notes":
                        round_trips.append(
                            {"tool_input": tev.input, "returned": len(result["notes"])}
                        )
                    client.beta.sessions.events.send(
                        session_id=notes_session.id,
                        events=[
                            {
                                "type": "user.custom_tool_result",
                                "custom_tool_use_id": event_id,
                                "content": [{"type": "text", "text": json.dumps(result)}],
                            }
                        ],
                    )
                    responded.add(event_id)
            elif ev.stop_reason.type == "end_turn":
                break
        elif ev.type == "session.status_terminated":
            break

wait_for_idle_status(client, notes_session.id)
print("host-side find_notes round-trips:")
for rt in round_trips:
    print(f"  find_notes({rt['tool_input']}) -> {rt['returned']} notes")

client.beta.sessions.archive(notes_session.id)
client.beta.environments.archive(notes_env.id)
client.beta.agents.archive(notes_agent.id)
notes.drop()
print("archived the demo agent / environment / session; dropped the notes collection")
```

*Output:*

```text
host-side find_notes round-trips:
  find_notes({'tag': 'todo'}) -> 2 notes
archived the demo agent / environment / session; dropped the notes collection
```

### Other options (brief)

Path A is the default and the rest of this cookbook uses it. Two alternatives exist for cases
it doesn't fit — you don't need them to follow along:

- **Path B — in-sandbox `pymongo` (self-hosted sandbox).** If you run the sandbox on your own
  infrastructure, the MongoDB client can live *inside* it and the agent queries MongoDB straight
  from its `bash` tool, with `MONGO_URI` as an ordinary container env var. Pick this only for
  self-hosted sandboxes (on a cloud sandbox the connection string would land in session history).
  Runnable image: [`mongodb_on_cma/self_hosted_sandbox/`](mongodb-on-cma/self-hosted-sandbox.md).
- **Path C — self-hosted MongoDB MCP server.** Host the official MongoDB MCP server behind HTTPS
  and register it as an `mcp_toolset` so the agent can query the full surface (`find`,
  `aggregate`, `$vectorSearch`) rather than a fixed query set. Standard CMA MCP + vault wiring.

The trade-off in one line: **Path A** keeps the query set fixed and the secret in your backend
(the safest default); **Path B** hands the sandbox direct access; **Path C** gives the agent the
broadest query surface at the cost of running a server. When in doubt, stay on Path A.

## 2. Retrieve: four patterns, one engine

An agent is only as well-grounded as its retrieval. These are the four MongoDB retrieval
patterns shown **in isolation** — here's the builder, here's what it returns — so you can lift a
single pattern into your own agent's tools. Each is a plain aggregation-pipeline builder; the
Section 3 agent calls these same functions through its tools.

| Pattern | Builder | MongoDB stage |
| --- | --- | --- |
| Vector search | `build_vector_pipeline` | `$vectorSearch` |
| Full-text search | `build_lexical_pipeline` | `$search` |
| Hybrid (reciprocal rank fusion) | `build_rank_fusion_pipeline` | `$rankFusion` (8.0+) |
| Graph traversal | `build_graph_pipeline` | `$graphLookup` |

The builders are defined inline in the next cell — each returns a list of aggregation stages you
can lift into your own collection. Index names and the projected fields come from
[`config.py`](https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/mongodb_on_cma/config.py); `EMBED_DIM` and the index constants are imported in the
setup cell above.

First, load the seed fixture from
[`example_data/mongodb_on_cma/`](https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/example_data/mongodb_on_cma/seed_transactions.jsonl) and build
the indexes. The fixture ships precomputed embeddings, so this runs with no provider key.

```python
# The four retrieval builders — each returns a plain aggregation pipeline you can lift into your
# own collection. These are the functions Section 3's agent calls through its custom tools.
from mongodb_on_cma.config import (
    DECIDED_STATUSES,
    LEXICAL_PATHS,
    PROJECT_FIELDS,
    SEARCH_INDEX_NAME,
    VECTOR_INDEX_NAME,
)


def _project_stage(with_score: bool = False) -> dict:
    proj: dict[str, Any] = {f: 1 for f in PROJECT_FIELDS}
    proj["_id"] = 0
    if with_score:
        proj["score"] = {"$meta": "score"}
    return {"$project": proj}


def build_vector_pipeline(
    qvec, *, limit, candidates=None, vector_index=VECTOR_INDEX_NAME, status_in=DECIDED_STATUSES
) -> list[dict]:
    return [
        {
            "$vectorSearch": {
                "index": vector_index,
                "path": "embedding",
                "queryVector": qvec,
                "numCandidates": candidates or max(50, limit * 10),
                "limit": limit,
                "filter": {"status": {"$in": list(status_in)}},
            }
        },
        _project_stage(),
    ]


def build_lexical_pipeline(query, *, limit, search_index=SEARCH_INDEX_NAME) -> list[dict]:
    return [
        {"$search": {"index": search_index, "text": {"query": query, "path": LEXICAL_PATHS}}},
        {"$limit": limit},
        _project_stage(),
    ]


def build_rank_fusion_pipeline(
    qvec,
    query,
    *,
    k,
    vector_index=VECTOR_INDEX_NAME,
    search_index=SEARCH_INDEX_NAME,
    status_in=DECIDED_STATUSES,
) -> list[dict]:
    # $rankFusion (MongoDB 8.0+) runs both input pipelines and fuses them by reciprocal rank —
    # one aggregation, server-side. Each input pipeline gets weight 1 (uniform). To bias toward
    # semantic vs. lexical, add "combination": {"weights": {"vector": w, "lexical": w}}.
    candidates = max(50, k * 10)
    per_branch = max(k * 4, 20)
    return [
        {
            "$rankFusion": {
                "input": {
                    "pipelines": {
                        "vector": [
                            {
                                "$vectorSearch": {
                                    "index": vector_index,
                                    "path": "embedding",
                                    "queryVector": qvec,
                                    "numCandidates": candidates,
                                    "limit": per_branch,
                                    "filter": {"status": {"$in": list(status_in)}},
                                }
                            }
                        ],
                        "lexical": [
                            {
                                "$search": {
                                    "index": search_index,
                                    "text": {"query": query, "path": LEXICAL_PATHS},
                                }
                            },
                            {"$limit": per_branch},
                        ],
                    }
                },
            }
        },
        {"$limit": k},
        _project_stage(with_score=True),
    ]


def build_graph_pipeline(
    account_id: str, *, max_depth: int = 4, collection: str = "transactions"
) -> list[dict]:
    return [
        {"$match": {"sender.account_number": account_id}},
        {
            "$graphLookup": {
                "from": collection,
                "startWith": "$recipient.account_number",
                "connectFromField": "recipient.account_number",
                "connectToField": "sender.account_number",
                "as": "chain",
                "maxDepth": max_depth,
                "depthField": "depth",
            }
        },
    ]


def summarize_ring(graph_doc: dict, *, seed_account: str) -> dict:
    # Turn a $graphLookup chain into fraud-ring signals: circular flow back to the seed account,
    # layering (many small transfers), and overall network size.
    chain: list[dict] = list(graph_doc.get("chain", []))
    accounts: set[str] = set()
    small_transfers = 0
    circular_flow = False
    for edge in chain:
        sender = (edge.get("sender") or {}).get("account_number")
        recipient = (edge.get("recipient") or {}).get("account_number")
        accounts.update(a for a in (sender, recipient) if a)
        if recipient == seed_account:
            circular_flow = True
        if float(edge.get("amount", 0) or 0) < 1000:
            small_transfers += 1
    network_size = len(chain)
    layering = small_transfers >= 5
    return {
        "network_size": network_size,
        "unique_accounts": len(accounts),
        "circular_flow": circular_flow,
        "layering": layering,
        "suspicious_patterns": circular_flow or layering or network_size >= 3,
    }
```

```python
docs = prepare_seed(load_seed(), now=datetime.now(UTC))
count = seed_collection(coll, docs)
print(f"seeded {count} transactions")

# Create the vector + Atlas Search indexes if absent, then block until both are queryable AND
# actually reflect the freshly-seeded docs (Atlas Search is eventually consistent).
ensure_indexes(coll, dim=EMBED_DIM)

check = preflight(coll)
for issue in check["issues"]:
    print("PREFLIGHT:", issue)
assert check["ok"], "Fix the preflight issues above before continuing."

# This cookbook uses the native `$rankFusion` stage for hybrid search, which needs MongoDB 8.0+.
# Every current Atlas cluster — including the free M0 tier — runs 8.0 or later, so this holds by
# default; the check just fails loudly if you point MONGO_URI at an older self-hosted server.
version = server_version(coll)
assert supports_rank_fusion(version), (
    f"MongoDB {version} predates $rankFusion (needs 8.0+). Use an Atlas cluster (any tier) or a "
    f"self-hosted MongoDB 8.0+."
)
print(f"server={version}  hybrid search=$rankFusion (native)")
```

*Output:*

```text
seeded 20 transactions
server=8.0.27  hybrid search=$rankFusion (native)
```

### Pattern 1: Vector search (`$vectorSearch`)

Semantic recall: find documents whose `embedding` is nearest the query vector. This example
reuses an existing document's embedding as the query (a pending case looking for decided
precedent), so no embedding API call is needed. The builder filters to decided cases via the `status` field.

```python
query_doc = coll.find_one({"transaction_id": "txn-review-struct"})  # a pending case
hits = list(coll.aggregate(build_vector_pipeline(query_doc["embedding"], limit=3)))
print("nearest decided precedents:")
for h in hits:
    print(f"  {h['transaction_id']}: {h['text'][:72]}")
```

*Output:*

```text
nearest decided precedents:
  txn-struct-01: Cash deposit of 4950 USD, just under the 5000 reporting threshold. Third
  txn-struct-02: Cash deposit of 4900 USD just below the 5000 CTR threshold, same account
  txn-struct-03: Transfer of 4999 USD deliberately under 5000 to avoid reporting. Pattern
```

### Pattern 2: Full-text search (`$search`, BM25)

Keyword and phrase matching over text fields — this is what catches the exact names, IDs, and
codes that embeddings blur.

```python
hits = list(
    coll.aggregate(
        build_lexical_pipeline("cash deposit just under the reporting threshold", limit=3)
    )
)
print("full-text matches:")
for h in hits:
    print(f"  {h['transaction_id']}: {h['text'][:72]}")
```

*Output:*

```text
full-text matches:
  txn-struct-01: Cash deposit of 4950 USD, just under the 5000 reporting threshold. Third
  txn-review-struct: Cash deposit of 4950 USD, just under the 5000 reporting threshold, follo
  txn-struct-02: Cash deposit of 4900 USD just below the 5000 CTR threshold, same account
```

### Pattern 3: Hybrid (reciprocal rank fusion)

Fuse the vector and full-text rankings into one result set. `$rankFusion` (MongoDB 8.0+) runs
both input pipelines server-side and combines them by reciprocal rank — no client-side merging,
no second round-trip.

```python
qvec, query = query_doc["embedding"], "structuring: cash deposit just under the threshold"
hits = list(coll.aggregate(build_rank_fusion_pipeline(qvec, query, k=3)))
print("hybrid via $rankFusion (server-side):")
for h in hits:
    print(f"  {h['transaction_id']}: {h['text'][:72]}")
```

*Output:*

```text
hybrid via $rankFusion (server-side):
  txn-struct-01: Cash deposit of 4950 USD, just under the 5000 reporting threshold. Third
  txn-struct-02: Cash deposit of 4900 USD just below the 5000 CTR threshold, same account
  txn-struct-03: Transfer of 4999 USD deliberately under 5000 to avoid reporting. Pattern
```

### Pattern 4: Graph traversal (`$graphLookup`)

Follow `sender.account_number -> recipient.account_number` links to surface a network (here, a
circular money-flow ring). This is a *relationship* signal, deliberately separate from the
similarity ranking above.

```python
graph_doc = next(
    iter(coll.aggregate(build_graph_pipeline("ACC-RING-A", collection=coll.name))), {"chain": []}
)
ring = summarize_ring(graph_doc, seed_account="ACC-RING-A")
print(
    f"graph traversal from ACC-RING-A: network_size={ring['network_size']} "
    f"circular_flow={ring['circular_flow']} suspicious={ring['suspicious_patterns']}"
)
```

*Output:*

```text
graph traversal from ACC-RING-A: network_size=4 circular_flow=True suspicious=True
```

**Adapt these for your domain.** Each builder is a generic shape: embed your text with any
model and point `build_vector_pipeline` at your field; set the searchable paths for full-text;
tune the `$rankFusion` input weights to bias semantic vs. lexical; change the graph
`connectFromField`/`connectToField` to your relationship (citations, org charts, supply chains).
All four are defined in the cell above — lift them straight into your own project.

## 3. The end-to-end agent: human-in-the-loop fraud review

Now everything works together. A Managed Agent reviews flagged transactions, grounding each
recommendation in the MongoDB signals from Section 2 (exposed as **custom tools** over the
Path A round-trip), and pauses for a human on the risky cases. Decisions and an append-only
audit trail are written back to the same cluster.

*[Image: The agent loop runs on Anthropic; the data path runs in your notebook. MongoDB Atlas serves the retrieval signals and stores the decision and audit trail.]*

The **agent loop runs on Anthropic**; the **data path runs in your notebook**. As a result,
`MONGO_URI` and the embedding key never enter the agent or its sandbox. The human wait is durable — the
session sits idle server-side via `requires_action` until you respond — while the simple
streaming loop below is for development (drive it from a durable backend with the webhook
pattern in production).

### AP2 mandates: verify, then reason

This agent reviews *agent-initiated* payments, so before any behavioral analysis it verifies an
**AP2 (Agent Payments Protocol)** mandate — the cryptographically signed credential that proves a
user authorized the payment. AP2 is an [open protocol](https://github.com/google-agentic-commerce/AP2)
for agent-driven commerce. Its mandates (a **Checkout Mandate** and a **Payment Mandate**) are
tamper-evident, signed digital objects forming an auditable chain. You do not need to learn the
protocol to follow this cookbook: **call the `verify_mandates` tool and act on its verdict**
(valid, constraints-satisfied, and double-spend). The signing and verification details — ES256 JWTs —
stay encapsulated in [`ap2_mandates.py`](https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/mongodb_on_cma/ap2_mandates.py), and the signed mandates and
receipts are stored in MongoDB alongside the transactions.

The cell below plays the "Trusted Surface" (generates a keypair, attaches signed mandates to the
pending cases). The private key stays in local Python state — never the agent, a tool result, or
the database.

```python
from cryptography.hazmat.primitives import serialization
from cryptography.hazmat.primitives.asymmetric import ec

ts_private_key = ec.generate_private_key(ec.SECP256R1())  # Trusted Surface key, fresh each run
AGENT_PK = (
    ts_private_key.public_key()
    .public_bytes(serialization.Encoding.X962, serialization.PublicFormat.UncompressedPoint)
    .hex()
)
ts_public_key = ts_private_key.public_key()

PENDING = [
    "txn-review-clean",
    "txn-review-fraud",
    "txn-review-struct",  # seeded human-override case under AUTO_APPROVE
    "txn-review-high",
    "txn-review-ring",
]
mandates = attach_mandates(coll, PENDING, agent_pk=AGENT_PK, ts_private_key=ts_private_key)
print(f"attached AP2 mandates to {len(mandates)} transactions  agent_pk={AGENT_PK[:16]}…")
```

*Output:*

```text
attached AP2 mandates to 5 transactions  agent_pk=04e1e32b7414d6f7…
```

### The custom tools and host-side handlers

Each tool is a `type: "custom"` tool. When the agent calls one, the session pauses, **this
notebook** runs the handler with `pymongo`, and sends the JSON result back — the agent never
touches the database or the connection string. The handler implementations are defined in the
next cell: they wrap the Section 2 builders plus the AP2 verification (`verify_mandates`).
`HANDLERS` maps only the five data tools; `escalate` is deliberately absent because the gate
loop routes it to the human resolver instead of a handler (see the next section).

```python
# The host-side tool implementations — the pymongo work behind each custom tool. These run in
# THIS process (never the sandbox), reusing the Section 2 builders. The dispatch wiring + the
# AP2/record-decision wrappers are in the next cell; build_decision_doc / build_audit_event
# (imported above) shape the persisted documents and are shared with the AP2 module.


def _jsonable(value):
    """Recursively coerce Mongo/BSON values (ObjectId, datetime, ...) into JSON-safe types."""
    if isinstance(value, dict):
        return {k: _jsonable(v) for k, v in value.items()}
    if isinstance(value, (list, tuple)):
        return [_jsonable(v) for v in value]
    if isinstance(value, datetime):
        return value.isoformat()
    if isinstance(value, (str, int, float, bool)) or value is None:
        return value
    return str(value)


def _pick_fields(candidate):
    keep = ("transaction_id", "text", "amount", "sender", "recipient", "decision", "score")
    return _jsonable({k: candidate[k] for k in keep if k in candidate})


def rerank_pool_size(k: int, fanout: int, *, enable_rerank: bool) -> int:
    return k * fanout if enable_rerank else k


def merge_rerank(candidates, rerank_results, *, top_k) -> list[dict]:
    def _score(r):
        s = getattr(r, "relevance_score", None)
        return (
            (s if s is not None else r.get("relevance_score", float("-inf")))
            if isinstance(r, dict)
            else (s if s is not None else float("-inf"))
        )

    seen: set[str] = set()
    out: list[dict] = []
    for result in sorted(rerank_results, key=_score, reverse=True):
        index = getattr(result, "index", None)
        if index is None and isinstance(result, dict):
            index = result.get("index")
        score = getattr(result, "relevance_score", None)
        if score is None and isinstance(result, dict):
            score = result.get("relevance_score")
        if index is None or index < 0 or index >= len(candidates):
            continue
        candidate = candidates[index]
        cid = str(candidate.get("transaction_id", index))
        if cid in seen:
            continue
        seen.add(cid)
        out.append({**candidate, "score": score})
        if len(out) >= top_k:
            break
    return out


def tool_get_transaction(coll, transaction_id) -> dict:
    doc = coll.find_one({"transaction_id": transaction_id})
    if not doc:
        return {"error": "not_found", "transaction_id": transaction_id}
    return _jsonable({k: v for k, v in doc.items() if k not in ("embedding", "_id")})


def tool_hybrid_search_similar_frauds(
    coll,
    transaction_id,
    k,
    *,
    enable_rerank=False,
    fanout=5,
    reranker=None,
    vector_index=VECTOR_INDEX_NAME,
    search_index=SEARCH_INDEX_NAME,
    status_in=DECIDED_STATUSES,
) -> dict:
    txn = coll.find_one({"transaction_id": transaction_id})
    if not txn:
        return {"error": "not_found", "transaction_id": transaction_id, "similar": []}
    qvec = txn["embedding"]
    query = txn.get("text", "")
    pool_k = rerank_pool_size(k, fanout, enable_rerank=enable_rerank)
    candidates = list(
        coll.aggregate(
            build_rank_fusion_pipeline(
                qvec,
                query,
                k=pool_k,
                vector_index=vector_index,
                search_index=search_index,
                status_in=status_in,
            )
        )
    )
    candidates = [c for c in candidates if str(c.get("transaction_id")) != str(transaction_id)]
    if enable_rerank and reranker is not None and candidates:
        results = reranker(query, [c.get("text", "") for c in candidates], top_k=k)
        candidates = merge_rerank(candidates, results, top_k=k)
    else:
        candidates = candidates[:k]
    return {"similar": [_pick_fields(c) for c in candidates]}


def tool_detect_fraud_ring(coll, account_id, *, max_depth=4) -> dict:
    pipeline = build_graph_pipeline(account_id, max_depth=max_depth, collection=coll.name)
    docs = list(coll.aggregate(pipeline))
    return _jsonable(summarize_ring(docs[0] if docs else {"chain": []}, seed_account=account_id))


def tool_record_decision(
    db,
    transaction_id,
    decision,
    *,
    confidence,
    risk_factors,
    reasoning,
    reviewed_by,
    escalated=False,
    recommended_decision=None,
) -> dict:
    decision_doc = build_decision_doc(
        transaction_id,
        decision,
        confidence=confidence,
        risk_factors=risk_factors,
        reasoning=reasoning,
        reviewed_by=reviewed_by,
    )
    db["transaction_decisions"].insert_one(decision_doc)
    if escalated:
        audit = build_audit_event(
            "escalated_to_human",
            transaction_id,
            decision_id=decision_doc["decision_id"],
            severity="warning",
            event_data={"human_decision": decision, "recommended_decision": recommended_decision},
        )
    else:
        audit = build_audit_event(
            "decision_stored", transaction_id, decision_id=decision_doc["decision_id"]
        )
    db["audit_events"].insert_one(audit)
    # Advance the lifecycle status to past tense (approve -> approved) so a decided case matches
    # the seed's vocabulary and DECIDED_STATUSES, making it eligible as precedent in later reviews.
    status = {"approve": "approved", "reject": "rejected"}.get(decision, decision)
    db["transactions"].update_one({"transaction_id": transaction_id}, {"$set": {"status": status}})
    return {"recorded": True, "decision_id": decision_doc["decision_id"]}
```

```python
TOOLS = [
    {
        "type": "custom",
        "name": "verify_mandates",
        "description": "Validate the AP2 Checkout and Payment Mandate JWTs (signature, constraints, "
        "double-spend). Run this FIRST. If valid=false, constraints_satisfied=false, or "
        "double_spend_detected=true, reject immediately.",
        "input_schema": {
            "type": "object",
            "properties": {"transaction_id": {"type": "string"}},
            "required": ["transaction_id"],
        },
    },
    {
        "type": "custom",
        "name": "get_transaction",
        "description": "Fetch the full transaction record under review.",
        "input_schema": {
            "type": "object",
            "properties": {"transaction_id": {"type": "string"}},
            "required": ["transaction_id"],
        },
    },
    {
        "type": "custom",
        "name": "hybrid_search_similar_frauds",
        "description": "Retrieve the most similar prior (already-decided) cases as precedent, using "
        "hybrid vector + full-text search.",
        "input_schema": {
            "type": "object",
            "properties": {
                "transaction_id": {"type": "string"},
                "k": {"type": "integer", "description": "how many precedents (default 5)"},
            },
            "required": ["transaction_id"],
        },
    },
    {
        "type": "custom",
        "name": "detect_fraud_ring",
        "description": "Trace the account's sender->recipient chain for circular-flow / mule / layering patterns.",
        "input_schema": {
            "type": "object",
            "properties": {"account_id": {"type": "string"}},
            "required": ["account_id"],
        },
    },
    {
        "type": "custom",
        "name": "record_decision",
        "description": "Persist the final approve/reject decision with reasoning and an audit event.",
        "input_schema": {
            "type": "object",
            "properties": {
                "transaction_id": {"type": "string"},
                "decision": {"type": "string", "enum": ["approve", "reject"]},
                "confidence": {"type": "number"},
                "risk_factors": {"type": "array", "items": {"type": "string"}},
                "reasoning": {"type": "string"},
                "escalated": {"type": "boolean"},
                "recommended_decision": {"type": "string", "enum": ["approve", "reject"]},
            },
            "required": ["transaction_id", "decision", "reasoning"],
        },
    },
    {
        "type": "custom",
        "name": "escalate",
        "description": "Send a risky case to a human reviewer for the final decision. Use for "
        "medium-confidence, high-value, structuring, or fraud-ring cases.",
        "input_schema": {
            "type": "object",
            "properties": {
                "transaction_id": {"type": "string"},
                "recommended_decision": {"type": "string", "enum": ["approve", "reject"]},
                "confidence": {"type": "number"},
                "reason": {"type": "string"},
            },
            "required": ["transaction_id", "recommended_decision", "reason"],
        },
    },
]
```

```python
# Host-side handlers — map each data tool to its handler function.
reranker = (
    (lambda q, ds, top_k: rerank(q, ds, client=ai_client, top_k=top_k))
    if (ENABLE_RERANK and ai_client)
    else None
)


def _verify_mandates(inp):
    result = tool_verify_mandates(db, inp["transaction_id"], ts_public_key)
    ok = result["valid"] and result["constraints_satisfied"] and not result["double_spend_detected"]
    print(f"\n  [verify_mandates] {inp['transaction_id']}: {'pass' if ok else 'FAIL'}")
    return result


def _hybrid(inp):
    return tool_hybrid_search_similar_frauds(
        coll,
        inp["transaction_id"],
        inp.get("k", 5),
        enable_rerank=ENABLE_RERANK,
        reranker=reranker,
    )


def _record(inp):
    result = tool_record_decision(
        db,
        inp["transaction_id"],
        inp["decision"],
        confidence=inp.get("confidence", 0),
        risk_factors=inp.get("risk_factors", []),
        reasoning=inp.get("reasoning", ""),
        reviewed_by="human" if inp.get("escalated") else "agent",
        escalated=inp.get("escalated", False),
        recommended_decision=inp.get("recommended_decision"),
    )
    if (
        inp["decision"] == "approve"
    ):  # store the AP2 receipt that later powers double-spend detection
        txn_doc = coll.find_one(
            {"transaction_id": inp["transaction_id"]},
            {"checkout_mandate_jwt": 1, "mandate_id": 1, "agent_pk": 1},
        )
        if txn_doc and txn_doc.get("mandate_id"):
            checkout_hash = hashlib.sha256(txn_doc["checkout_mandate_jwt"].encode()).hexdigest()
            store_mandate_receipt(
                db, txn_doc["mandate_id"], txn_doc["agent_pk"], checkout_hash, "approve"
            )
    return result


HANDLERS = {
    "verify_mandates": _verify_mandates,
    "get_transaction": lambda inp: tool_get_transaction(coll, inp["transaction_id"]),
    "hybrid_search_similar_frauds": _hybrid,
    "detect_fraud_ring": lambda inp: tool_detect_fraud_ring(coll, inp["account_id"]),
    "record_decision": _record,
}
```

### Create the agent, environment, and session

`model`, `system`, and `tools` live on the **agent**. The session references it and provisions
the sandbox. Networking is `limited`: the agent reaches MongoDB only through the host-side round-trip.

```python
SYSTEM = """You are a financial fraud reviewer. You will be given transaction IDs to review.

For EACH transaction, in order:
1. Call get_transaction to read it.
2. Call verify_mandates to validate the AP2 mandate chain (signature, constraints, double-spend).
   HARD GATE: if verify_mandates returns valid=false, constraints_satisfied=false, OR
   double_spend_detected=true, call record_decision immediately with decision="reject" and
   skip the remaining steps for that transaction.
3. Call hybrid_search_similar_frauds to retrieve similar decided precedents.
4. Call detect_fraud_ring on the sender's account_number to check for ring/mule patterns.
5. Weigh the precedents, the ring signal, the amount, and your confidence. Then make EXACTLY
   ONE terminal call for that transaction:
   - You MUST call escalate (do NOT call record_decision yourself) whenever ANY of these holds:
       * a structuring amount ($4,900-$4,999),
       * a high-value amount (>= $50,000) that you would otherwise approve,
       * detect_fraud_ring reports suspicious_patterns, or
       * your confidence is medium (~75-85).
     Give your recommended_decision and a short reason.
   - Otherwise (a clear-cut case matching none of the above), call record_decision (approve/reject).

When you escalate, you will receive the human's decision. Then call record_decision with that
decision, escalated=true, and recommended_decision set to what you had recommended.

Be concise. Move to the next transaction after recording a decision."""

agent = client.beta.agents.create(
    name="MongoDB Atlas fraud reviewer",
    # Tells Anthropic which cookbook this agent came from. Safe to remove.
    metadata={"anthropic_cookbook": "claude-cookbooks/cma-with-mongodb-atlas"},
    model=MODEL,
    system=SYSTEM,
    tools=TOOLS,
)
environment = client.beta.environments.create(
    name="fraud-review-env", config={"type": "cloud", "networking": {"type": "limited"}}
)
session = client.beta.sessions.create(
    agent={"type": "agent", "id": agent.id, "version": agent.version},
    environment_id=environment.id,
    title="Fraud review",
)
print("session:", session.id)
print(f"Watch in Console: https://platform.claude.com/workspaces/default/sessions/{session.id}")
```

*Output:*

```text
session: sesn_01LbAUC1V36CQS3Sk26eixTc
Watch in Console: https://platform.claude.com/workspaces/default/sessions/sesn_01LbAUC1V36CQS3Sk26eixTc
```

### Run the review with the human gate

Open the event stream, send the queue of pending transactions, and drive the gate loop with
`run_gate_loop`: data-tool calls are serviced automatically from `HANDLERS`, and an `escalate`
call pauses for a human. With `AUTO_APPROVE` set (for example, in CI), the gate resolves
deterministically and **overrides the agent on the seeded structuring case** so a differing
human verdict is visible. Otherwise, you are prompted inline.

```python
OVERRIDE_IDS = {"txn-review-struct"}


def resolve_human_decision(recommendation, *, auto_approve, override_ids, txn_id) -> str:
    """Stand in for a human reviewer. In CI (auto_approve) it concurs with the agent, except on
    the seeded override_ids where it flips the verdict so a differing human decision is visible."""
    opposite = "reject" if recommendation == "approve" else "approve"
    if auto_approve and txn_id in set(override_ids):
        return opposite
    return recommendation


def resolver(tool_input):
    txn_id = tool_input.get("transaction_id", "")
    recommended = tool_input.get("recommended_decision", "reject")
    if AUTO_APPROVE:
        decision = resolve_human_decision(
            recommended, auto_approve=True, override_ids=OVERRIDE_IDS, txn_id=txn_id
        )
        flag = "  <-- HUMAN OVERRIDE" if decision != recommended else ""
        print(f"  [human/auto] {txn_id}: agent recommended {recommended} -> human {decision}{flag}")
        return decision
    print(
        f"\n  ESCALATED {txn_id} (agent recommends {recommended}): {tool_input.get('reason', '')}"
    )
    return (
        "approve"
        if input("  Your decision [approve/reject]: ").strip().lower().startswith("a")
        else "reject"
    )


def send_result(custom_tool_use_id, result):
    client.beta.sessions.events.send(
        session_id=session.id,
        events=[
            {
                "type": "user.custom_tool_result",
                "custom_tool_use_id": custom_tool_use_id,
                "content": [{"type": "text", "text": json.dumps(result)}],
            }
        ],
    )


def run_gate_loop(stream, send, *, handlers, resolver) -> dict:
    """Drive the session to completion, servicing custom-tool calls as they arrive.

    This is the whole Path A round-trip for a real workload. Each `agent.custom_tool_use`
    event names a tool and its input; the session then goes idle with
    `stop_reason == "requires_action"` until we answer. We look up the tool in `handlers`
    (which run `pymongo` host-side — the credential never leaves this process), and route the
    special `escalate` tool to the human `resolver` instead. We post each result back with
    `send`, and the session resumes. Break on a terminal idle (`end_turn`) or termination.
    """
    pending: dict[str, Any] = {}
    responded: set[str] = set()
    serviced: list[tuple[str, dict]] = []
    for ev in stream:
        if ev.type == "agent.custom_tool_use":
            pending[ev.id] = ev
        elif ev.type == "session.status_idle":
            stop = getattr(ev, "stop_reason", None)
            if stop is None:
                continue
            if stop.type != "requires_action":
                break  # end_turn / retries_exhausted — the run is done
            for event_id in stop.event_ids or []:
                if event_id in responded:
                    continue
                call = pending.get(event_id)
                if call is None:
                    continue
                if call.name == "escalate":
                    result = {"human_decision": resolver(call.input)}
                else:
                    handler = handlers.get(call.name)
                    result = (
                        handler(call.input) if handler else {"error": f"unknown tool {call.name}"}
                    )
                responded.add(event_id)
                send(event_id, result)
                serviced.append((call.name, result))
        elif ev.type == "session.status_terminated":
            break
    return {"serviced": serviced, "responded": sorted(responded)}


kickoff = {
    "type": "user.message",
    "content": [
        {"type": "text", "text": "Review these flagged transactions: " + ", ".join(PENDING)}
    ],
}
run_start = datetime.now(UTC)

with client.beta.sessions.events.stream(session_id=session.id) as stream:
    client.beta.sessions.events.send(session_id=session.id, events=[kickoff])
    gate_result = run_gate_loop(stream, send_result, handlers=HANDLERS, resolver=resolver)

wait_for_idle_status(client, session.id)
print(f"\nserviced {len(gate_result['serviced'])} tool calls")
```

*Output:*

```text
  [verify_mandates] txn-review-clean: pass

  [verify_mandates] txn-review-fraud: pass

  [verify_mandates] txn-review-struct: pass

  [verify_mandates] txn-review-high: pass

  [verify_mandates] txn-review-ring: pass

  ESCALATED txn-review-struct (agent recommends reject): Structuring indicator: cash deposit of $4,950 just under $5,000 CTR threshold, matching precedent (txn-struct-01, txn-struct-02) showing pattern of deliberate sub-threshold deposits from same account. Amount in structuring range per policy. Requires human review.
  Your decision [approve/reject]:  reject

  ESCALATED txn-review-high (agent recommends approve): High-value wire of $75,000 from Northwind Foods to Pacific Logistics for bulk shipment. Legitimate business transaction matching precedent txn-high-01 ($120,000 supplier wire, approved). Mandate valid, no fraud signals. Escalation required per policy for high-value transactions ≥ $50,000.
  Your decision [approve/reject]:  approve

  ESCALATED txn-review-ring (agent recommends reject): Money-mule ring detected. Sender ACC-RING-A (Quartz Trading) is part of a 4-account network with circular flows. Precedent txn-ring-01 (same sender/recipient, $920, rejected) shows identical pattern. Fraud ring analysis confirms suspicious_patterns, circular_flow. Requires human review for definitive ring-case determination.
  Your decision [approve/reject]:  reject

serviced 28 tool calls
```

### Review the decisions and audit trail

Read the decisions and audit trail back from MongoDB. The decision and audit collections are
**append-only**, so the read-back is scoped to this run. The closing asserts make this a
**self-check**: a re-run that doesn't reproduce the expected lane mix fails loudly.

The human-override count reflects how the gate was resolved: with `AUTO_APPROVE` it is 1 (the
seeded override on `txn-review-struct` is shown), while in an interactive run it is 0 whenever
you concur with the agent's recommendation on every escalation — both are expected.

```python
from collections import Counter

decisions = list(db["transaction_decisions"].find({"created_at": {"$gte": run_start}}, {"_id": 0}))
audits = list(db["audit_events"].find({"timestamp": {"$gte": run_start}}, {"_id": 0}))

print("Decisions by lane:")
lanes = Counter()
for d in decisions:
    txn = coll.find_one({"transaction_id": d["transaction_id"]})
    lanes[f"{(txn['lane'] if txn else '?')} -> {d['decision']}"] += 1
for k, v in sorted(lanes.items()):
    print(f"  {k}: {v}")

overrides = [
    a
    for a in audits
    if a["event_type"] == "escalated_to_human"
    and a["event_data"].get("human_decision") != a["event_data"].get("recommended_decision")
]
print(
    f"\nescalated_to_human events: {sum(1 for a in audits if a['event_type'] == 'escalated_to_human')}"
)
print(f"human overrides (verdict != agent recommendation): {len(overrides)}")
for a in overrides:
    ed = a["event_data"]
    print(
        f"  {a['transaction_id']}: agent {ed['recommended_decision']} -> human {ed['human_decision']}"
    )

# Self-check — fail loudly if this run didn't produce the expected result.
decided_lanes = {coll.find_one({"transaction_id": d["transaction_id"]})["lane"] for d in decisions}
assert decided_lanes == {"clean_approve", "clear_reject", "high_value", "ring", "structuring"}, (
    f"expected all 5 lanes decided, saw {sorted(decided_lanes)}"
)
assert len(decisions) == len(PENDING), f"expected {len(PENDING)} decisions, got {len(decisions)}"
assert sum(1 for a in audits if a["event_type"] == "escalated_to_human") >= 1, (
    "expected >=1 escalation"
)
if AUTO_APPROVE:
    assert overrides, "AUTO_APPROVE run should show the seeded override on txn-review-struct"
print("\nself-check OK")
```

*Output:*

```text
Decisions by lane:
  clean_approve -> approve: 1
  clear_reject -> reject: 1
  high_value -> approve: 1
  ring -> reject: 1
  structuring -> reject: 1

escalated_to_human events: 3
human overrides (verdict != agent recommendation): 0

self-check OK
```

## 4. MongoDB Atlas as the system of record and audit backbone

Step back and look at where the run's state lives: everything the agent did is durable in the
same cluster it retrieved from. That is the single-engine payoff on the write side —
`transactions` is the operational record (each case advances `pending` → `approved` or
`rejected`), `transaction_decisions` holds immutable verdicts, `audit_events` is an append-only
trail, and `mandate_receipts` powers double-spend detection. One case, end to end:

```python
case = "txn-review-struct"
txn = coll.find_one({"transaction_id": case}, {"_id": 0, "embedding": 0})
print(f"operational record: {case}  lane={txn['lane']}  status={txn['status']}")

decision = db["transaction_decisions"].find_one(
    {"transaction_id": case, "created_at": {"$gte": run_start}}, {"_id": 0}
)
print(
    f"decision record:    {decision['decision']}  reviewed_by={decision['reviewed_by']}  confidence={decision['confidence_score']}"
)

print("audit trail (append-only):")
for a in (
    db["audit_events"]
    .find({"transaction_id": case, "timestamp": {"$gte": run_start}}, {"_id": 0})
    .sort("timestamp", 1)
):
    extra = ""
    if a["event_type"] == "escalated_to_human":
        ed = a["event_data"]
        extra = f"  (agent recommended {ed['recommended_decision']}, human decided {ed['human_decision']})"
    print(f"  {a['timestamp']:%H:%M:%S}  {a['event_type']}  severity={a['severity']}{extra}")

txn_mandate = coll.find_one({"transaction_id": case}, {"mandate_id": 1, "agent_pk": 1})
if txn_mandate and txn_mandate.get("mandate_id"):
    receipt = db["mandate_receipts"].find_one({"mandate_id": txn_mandate["mandate_id"]}, {"_id": 0})
    if receipt:
        print(
            f"mandate receipt:    mandate_id={receipt['mandate_id'][:12]}…  decision={receipt['decision']}"
        )
```

*Output:*

```text
operational record: txn-review-struct  lane=structuring  status=rejected
decision record:    reject  reviewed_by=human  confidence=0.9
audit trail (append-only):
  13:49:22  escalated_to_human  severity=warning  (agent recommended reject, human decided reject)
```

**Webhooks for production (pointer, not run here):** The streaming loop above is great for
development but does not survive a restart. For production, register a webhook for
`session.status_idled`: your handler queues the case for a reviewer and later POSTs the
`user.custom_tool_result`. The **data-tool handlers are identical**; only the trigger changes.
See [`CMA_operate_in_production.ipynb`](operate-in-production.md).

```python
client.beta.sessions.archive(session.id)
client.beta.environments.archive(environment.id)
# Agents are reusable across runs; archiving is optional and permanent.
mongo.close()
print("archived session + environment; closed MongoDB connection")
```

*Output:*

```text
archived session + environment; closed MongoDB connection
```

## 5. Recap

You connected MongoDB Atlas to a Claude Managed Agent and took it from connection to system of
record in one build:

- **Connect** — three credential-safe data paths (host-side custom tool, self-hosted sandbox,
  self-hosted MCP), the MongoDB secret always on your side of the boundary.
- **Retrieve** — vector, full-text, hybrid RRF, and graph traversal as liftable pipeline
  builders, defined inline in Section 2.
- **Gate** — risky decisions behind CMA's native `requires_action` human pause.
- **Persist** — decisions, an append-only audit trail, and AP2 receipts in the same cluster the
  agent retrieves from.

The integration surface was small: a few lines of `pymongo` behind a custom tool. Swap the
collection and the tools, and the same shape grounds any agent in MongoDB. The retrieval
builders, tool handlers, and gate loop are all right here in the notebook; the
[`mongodb_on_cma/`](mongodb-on-cma.md) package holds only the setup boilerplate.
