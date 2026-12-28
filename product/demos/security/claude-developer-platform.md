---
title: "Security API integration"
source_url: https://assets.claude.ai/brand/artifacts/solutions/security/claude_developer_platform.html
description: "Demo shown on “Claude for Cybersecurity”"
updated: 2026-12-28
---

# Security API integration

agent.py Python

```
from claude_agent_sdk import Agent

agent = Agent(
    model="claude-opus-4-8",
    system="Security co-pilot for Acme Defend.",
    mcp_servers=[
        {"name": "vuln_scanner", "cmd": "./mcp/scanner"},
        {"name": "asset_graph",  "cmd": "./mcp/assets"},
        {"name": "patch_engine", "cmd": "./mcp/patches"},
    ],
)

# Fan out to specialized subagents in parallel
result = await agent.run(
    task=finding,
    subagents=["triage", "severity", "remediate"],
    parallel=True,
    sandbox=True,
)
```

Response  
3 subagents · 4.1s  
{  
"triage": {  
"verdict": "true_positive",  
"confidence": 0.94,  
"vector": "ssrf"  
},  
"severity": {  
"cvss": 8.1,  
"blast_radius": "3 services",  
"exploitable_now": true  
},  
"remediate": {  
"patch": "diff --git a/api/fetch.py...",  
"tests_pass": true,  
"pr_ready": true  
}  
}
