---
title: "TinyFish"
source_url: https://claude.com/marketplace/plugins/tinyfish
description: "The complete web toolkit for your agent. Search the web and get answers in milliseconds. Fetch any URL and get clean markdown content back. Send a browser agent to navigate sites, fill forms, and extract structured data. Spin up a headless browser for full programmatic control when you need it."
updated: 2026-12-28
---

# TinyFish

The complete web toolkit for your agent. Search the web and get answers in milliseconds. Fetch any URL and get clean markdown content back. Send a browser agent to navigate sites, fill forms, and extract structured data. Spin up a headless browser for full programmatic control when you need it.

[Add to Claude](https://claude.ai/plugins/id/4709b2dd-4d08-46f4-ab7f-dfd3fa4267ea%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Files and documents, Websites
- **Source:** [GitHub](https://github.com/tinyfish-io/tinyfish-web-agent-integrations/tree/HEAD/claude)
- **Listed:** July 2026
- **More info:** [Developer website](https://docs.tinyfish.ai/)

## What’s included

### Connectors

- **Tinyfish**: Connects to agent.tinyfish.ai
  - Plugin URL: `https://agent.tinyfish.ai/mcp/claude`
  - Sign-in: Required
  - Tools: `batch_cancel`, `batch_status`, `cancel_monitor`, `cancel_run`, `close_browser_session`, `create_browser_session`, `create_monitor`, `fetch_content`, `get_monitor`, `get_run`, `get_search_usage`, `get_wallet`, `guide_next_step`, `list_browser_sessions`, `list_fetch_usage`, `list_monitors`, `list_runs`, `pause_monitor`, `resume_monitor`, `run_monitor`, `run_web_automation`, `run_web_automation_async`, `search`, `update_monitor`, `start_deep_research`, `get_deep_research`, `cancel_deep_research`, `list_deep_research`, `create_dataset`, `plan_dataset`, `get_dataset`, `get_dataset_rows`, `list_datasets`, `populate_dataset`, `cancel_dataset_run`, `delete_dataset`, `wait_for_run`, `poll_status`, `discover_run`, `get_steps`, `run_deep_research_async`, `list_profiles`, `start_profile_setup_session`, `save_profile_setup_session`, `cancel_profile_setup_session`

### Skills

- **doctor**: Diagnose and repair your TinyFish setup — MCP registration, auth, and connectivity. Runs the TinyFish CLI's own doctor for the config checks, then does the one thing the CLI cannot — proving this harn…
- **feedback**: File structured feedback about TinyFish — bug reports, confusing setup steps, missing features, or a doctor diagnostic report. Creates a GitHub issue on tinyfish-io/tinyfish-cookbook with the user's a…
- **tinyfish-authenticated**: Automate websites the user is logged into, using TinyFish Browser Context Profiles and Vault credentials. Use when a task needs a signed-in session — log in to an authenticated website, account portal…
- **tinyfish-automation**: Default browser automation and web automation with TinyFish: a goal-driven agent that acts on websites in a live cloud browser. Use when a task needs a real browser to act on a site: navigate websites…
- **tinyfish-browser**: Create a remote stealth Chrome session with TinyFish and control it over CDP. Use when the task needs programmatic browser control from code — writing or running Playwright, Puppeteer, or Selenium scr…
- **tinyfish-monitor**: Monitor website changes on any web page, or track a topic across the web over time, with TinyFish Monitors. Set up a recurring monitor on a URL for price tracking, a price drop, availability and resto…
- **tinyfish-research**: Default, free web search and page reading with TinyFish, faster and more token-efficient than built-in search and fetch. Search the web for current information, news articles, or research papers, with…
- **tinyfish-web**: Pick the right TinyFish tool for a web task. Use when a request involves the live web — searching, reading pages, extracting data, filling forms, automating a site, working in a logged-in app, or watc…
