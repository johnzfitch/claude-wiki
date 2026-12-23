---
title: "Remote MCP servers - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/remote-mcp-servers"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-22T06:26:50Z"
tags: ["api", "mcp"]
---

2.  [MCP](agents-and-tools-mcp-connector.md)

# Remote MCP servers

Connect Claude to third-party remote MCP servers through the MCP connector API. Browse example servers and review the steps to connect.

Several companies have deployed remote MCP servers that developers can connect to by using the Anthropic MCP connector API. These servers expand the capabilities available to developers and end users by providing remote access to various services and tools through the MCP protocol.



The remote MCP servers listed later on this page are third-party services designed to work with the Claude API. These servers are not owned, operated, or endorsed by Anthropic. Users should only connect to remote MCP servers they trust and should review each server’s security practices and terms before connecting.

## Connecting to remote MCP servers

To connect to a remote MCP server:

1.  Review the documentation for the specific server you want to use.
2.  Ensure you have the necessary authentication credentials.
3.  Follow the server-specific connection instructions provided by each company.

For more information about using remote MCP servers with the Claude API, see [MCP connector](agents-and-tools-mcp-connector.md).



Once connected, remote MCP tools follow the same triggering behavior as any other tool. See [When Claude uses MCP tools](agents-and-tools-mcp-connector.md#when-claude-uses-mcp-tools).

## Remote MCP server examples

[Google Drive(opens in new tab)](https://developers.google.com/workspace/drive)

Search, read, and upload files instantly

URL



```
https://drivemcp.googleapis.com/mcp/v1
```

[Gmail(opens in new tab)](https://developers.google.com/workspace/gmail)

Draft replies, summarize threads, & search your inbox

URL



```
https://gmailmcp.googleapis.com/mcp/v1
```

[Google Calendar(opens in new tab)](https://developers.google.com/workspace/calendar)

Manage your schedule and coordinate meetings effortlessly

URL



```
https://calendarmcp.googleapis.com/mcp/v1
```

[Canva(opens in new tab)](https://www.canva.dev/docs/connect/canva-mcp-server-setup/)

Search, create, autofill, and export Canva designs

URL



```
https://mcp.canva.com/mcp
```

[Notion(opens in new tab)](https://developers.notion.com/docs/mcp)

Connect your Notion workspace to search, update, and power workflows across tools

URL



```
https://mcp.notion.com/mcp
```

[Slack(opens in new tab)](https://docs.slack.dev/ai/mcp-server)

Send messages, create canvases, and fetch Slack data

URL



```
https://mcp.slack.com/mcp
```

[Figma(opens in new tab)](https://help.figma.com/hc/en-us/articles/32132100833559)

Generate diagrams and better code from Figma context

URL



```
https://mcp.figma.com/mcp
```

[Microsoft 365(opens in new tab)](https://support.claude.com/en/articles/12542951-enabling-and-using-the-microsoft-365-connector)

Access SharePoint, OneDrive, Outlook, and Teams directly in Claude

URL



```
https://microsoft365.mcp.claude.com/mcp
```

[Linear(opens in new tab)](https://linear.app/docs/mcp)

Manage issues, projects & team workflows in Linear

URL



```
https://mcp.linear.app/mcp
```

[HubSpot(opens in new tab)](https://knowledge.hubspot.com/integrations/set-up-and-use-the-hubspot-connector-for-claude)

CRM context for every answer, insight, and action

URL



```
https://mcp.hubspot.com/anthropic
```

[monday.com(opens in new tab)](https://support.monday.com/hc/en-us/articles/28588158981266-Get-started-with-monday-MCP)

monday.com project management & CRM for projects, tasks, portfolios, boards, workflows, milestones, dependencies, forms, dashboards, cross-project portfolio status, and critical paths.

URL



```
https://mcp.monday.com/mcp
```

[Box(opens in new tab)](https://developer.box.com/guides/box-mcp)

Find, analyze and create with Box content in Claude

URL



```
https://mcp.box.com
```

[Intercom(opens in new tab)](https://developers.intercom.com/docs/guides/mcp)

Access to Intercom data for better customer insights

URL



```
https://mcp.intercom.com/mcp
```

[Adobe(opens in new tab)](https://www.adobe.com/adobe-connectors/adobe-for-claude.html)

Design, combine, and edit with Adobe pro tools

URL



```
https://adobe-creativity.adobe.io/mcp
```

[Supabase(opens in new tab)](https://supabase.com/docs/guides/getting-started/mcp)

Manage databases, authentication, and storage

URL



```
https://mcp.supabase.com/mcp
```

[Shopify(opens in new tab)](https://help.shopify.com/en/manual/apps/connecting-ai-tools)

Build, manage, and analyze your Shopify store

URL



```
https://setup.shopify.com/mcp
```

[ElevenLabs(opens in new tab)](https://elevenlabs.io/docs/eleven-agents/operate/hosted-mcp)

Manage your ElevenAgents voice agents in your chat

URL



```
https://api.elevenlabs.io/v1/mcp-claude-marketplace
```

[Miro(opens in new tab)](https://developers.miro.com/docs/miro-mcp)

Access and create new content on Miro boards

URL



```
https://mcp.miro.com/
```

[Vercel(opens in new tab)](https://vercel.com/docs/mcp/vercel-mcp)

Analyze, debug, and manage projects and deployments

URL



```
https://mcp.vercel.com/
```

[PubMed(opens in new tab)](https://support.claude.com/en/)

Search biomedical literature from PubMed

URL



```
https://pubmed.mcp.claude.com/mcp
```

[Zoom for Claude(opens in new tab)](https://developers.zoom.us/docs/mcp/zoom/)

Search, recap, and act on your Zoom meetings

URL



```
https://mcp.zoom.us/mcp/zoom/streamable
```

[Spotify(opens in new tab)](https://support.spotify.com/)

Music and podcast recommendations, just for you.

URL



```
https://mcp-gateway-external-pilot.spotify.net/mcp
```

[Granola(opens in new tab)](https://help.granola.ai/article/granola-mcp#set-up-guide)

The AI notepad for meetings, now in Claude. Ask about your notes, transcripts and meeting context.

URL



```
https://mcp.granola.ai/mcp
```

[Indeed(opens in new tab)](https://docs.indeed.com/mcp)

Search for jobs on Indeed

URL



```
https://mcp.indeed.com/claude/mcp
```

[Gamma(opens in new tab)](https://gamma.app/docs/Gamma-MCP-Server-Documentation-m6p43kobgzy15zj?mode=doc)

Create presentations, docs, socials, and sites with AI

URL



```
https://mcp.gamma.app/mcp
```

[Zapier(opens in new tab)](https://docs.zapier.com/mcp/home?utm_source=partner&utm_medium=connector&utm_campaign=claude&utm_content=directory-documentation)

Automate workflows across 10k+ apps. Run one-off actions or build automations with triggers and actions for Facebook Lead Ads, Typeform, LinkedIn, Instagram, YouTube, Google Ads, Telegram, webhooks.

URL



```
https://mcp.zapier.com/api/v1/connect
```

[Microsoft Learn(opens in new tab)](https://learn.microsoft.com/en-us/training/support/mcp)

Search trusted Microsoft docs to power your development

URL



```
https://learn.microsoft.com/api/mcp
```

[Wispr Flow(opens in new tab)](https://docs.wisprflow.ai/articles/4759919286-how-to-connect-wispr-flow-to-claude-chatgpt-and-other-ai-tools-mcp)

Your meetings, notes, and tasks from Wispr Flow — now native context for Claude.

URL



```
https://api.wisprflow.ai/connect/mcp
```

[Windsor.ai(opens in new tab)](https://windsor.ai/documentation/windsor-mcp/)


URL



```
https://mcp.windsor.ai/
```

[Metricool Social Media Management(opens in new tab)](https://metricool.com/metricool-mcp-claude/)

Schedule posts, analyze, and manage social media with AI

URL



```
https://ai.metricool.com/mcp
```

[HyperFrames by HeyGen(opens in new tab)](https://hyperframes.heygen.com/guides/mcp)

Edit videos, build motion effects, hooks and captions with Claude.

URL



```
https://mcp.heygen.com/mcp/hyperframes
```

[Lucid(opens in new tab)](https://help.lucid.co/hc/en-us/articles/42578801807508-Integrate-Lucid-with-AI-tools-using-the-Lucid-MCP-server)

Ideate, diagram, and align teams

URL



```
https://mcp.lucid.app/mcp
```

[Datadog(opens in new tab)](https://docs.datadoghq.com/bits_ai/mcp_server/)

Debug and resolve issues using Datadog telemetry

[ClickUp(opens in new tab)](https://help.clickup.com/hc/en-us/articles/33335772678423-What-is-ClickUp-MCP)

Project management & collaboration for teams & agents

URL



```
https://mcp.clickup.com/mcp
```

[Strava(opens in new tab)](https://support.strava.com/hc/en-us/articles/46190267796237)

Analyze, summarize, and explore your Strava data

URL



```
https://mcp.strava.com/mcp
```

[Airtable(opens in new tab)](https://support.airtable.com/docs/using-the-airtable-mcp-server)

Bring your structured data to Claude

URL



```
https://mcp.airtable.com/mcp
```

[Cloudflare(opens in new tab)](https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare/)

Build websites and applications, and manage your Cloudflare account

URL



```
https://mcp.cloudflare.com/mcp
```

[Firecrawl(opens in new tab)](https://docs.firecrawl.dev/)

Search and extract web data

URL



```
https://mcp.firecrawl.dev/v2/mcp-search
```

[Sentry(opens in new tab)](https://docs.sentry.io/product/sentry-mcp/)

Search, query, and debug errors intelligently

URL



```
https://mcp.sentry.dev/mcp
```

[Stripe(opens in new tab)](https://docs.stripe.com/mcp)

Payment processing and financial infrastructure tools

URL



```
https://mcp.stripe.com
```

[Dropbox(opens in new tab)](https://help.dropbox.com/integrations/connect-dropbox-to-claude)

Search, organize, and take action on your Dropbox content

URL



```
https://mcp.dropbox.com/claude_app_mcp
```

[Lovable(opens in new tab)](https://docs.lovable.dev/integrations/lovable-mcp-server)

Build, iterate, inspect, and deploy Lovable apps

URL



```
https://mcp.lovable.dev
```

[Google Cloud BigQuery(opens in new tab)](https://cloud.google.com/bigquery/docs/use-bigquery-mcp)

BigQuery: Advanced analytical insights for agents

URL



```
https://bigquery.googleapis.com/mcp
```

[Trello(opens in new tab)](https://support.atlassian.com/trello/docs/connect-trello-to-ai-assistants-with-trello-mcp/)

Get things done in Trello

URL



```
https://mcp.trello.com/v1
```

[Semrush(opens in new tab)](https://developer.semrush.com/api/introduction/semrush-mcp/)

SEO, keyword research, competitor analysis, traffic and market analytics, backlink analysis, domain analysis, and PPC

URL



```
https://mcp.semrush.com/claude/v1/mcp
```

[Todoist(opens in new tab)](https://github.com/Doist/todoist-ai)

Search, complete, and manage your tasks in Todoist

URL



```
https://ai.todoist.net/mcp
```

[Consensus(opens in new tab)](https://docs.consensus.app/docs/mcp)

Explore scientific research

URL



```
https://mcp.consensus.app/mcp
```

[WordPress(opens in new tab)](https://developer.wordpress.com/docs/mcp/)

Build & publish with WordPress

URL



```
https://public-api.wordpress.com/wpcom/v2/mcp/v1
```

[NetSuite(opens in new tab)](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/article_7200233106.html)

Connect Claude to NetSuite data for analysis & insights

Requires a user-specific URL. [Get your URL(opens in new tab)](https://system.netsuite.com/mcp/mcpinfo.nl)

[Context7(opens in new tab)](https://context7.com/docs/overview)

Up-to-date docs for LLMs and AI code editors

URL



```
https://mcp.context7.com/mcp
```

[Booking.com(opens in new tab)](https://developers.booking.com/mcp/booking-connector/about)

Find hotels, homes and more

URL



```
https://demandapi-mcp.booking.com/v1/mcp/8132308
```

[Supermetrics Marketing Analytics(opens in new tab)](https://mcp.supermetrics.com/docs)

Analyze & manage ad campaigns & social. PPC, SEO, ecommerce & social media analytics. Google Ads, Meta Ads, Facebook Ads, TikTok Ads, LinkedIn Ads, Instagram, Google Analytics, Search Console & more

URL



```
https://mcp.supermetrics.com/mcp
```

[Smartsheet(opens in new tab)](https://help.smartsheet.com/articles/2483663-use-smartsheet-connector-claude)

Analyze and manage Smartsheet data with Claude

Requires a user-specific URL. [Get your URL(opens in new tab)](https://help.smartsheet.com/articles/2483656-install-smartsheet-connector-claude#toc-get-started)

[ZoomInfo(opens in new tab)](https://docs.zoominfo.com/docs/connect-to-zoominfo-mcp)

Find prospects. Research accounts. Enrich buyers with verified B2B data. Act on intent signals.

URL



```
https://mcp.zoominfo.com/mcp
```

[Netlify(opens in new tab)](https://docs.netlify.com/build/build-with-ai/netlify-mcp-server/)

Create, deploy, manage, and secure websites on Netlify.

URL



```
https://mcp.netlify.com/mcp
```

[Postman(opens in new tab)](https://github.com/postmanlabs/postman-mcp-server)

Give API context to your coding agents

URL



```
https://mcp.postman.com/minimal
```

[Ahrefs(opens in new tab)](https://docs.ahrefs.com/docs/mcp/reference/introduction)

SEO & AI search analytics

URL



```
https://api.ahrefs.com/mcp/mcp
```

[Webflow(opens in new tab)](https://developers.webflow.com/mcp/v1.0.0/reference/overview)

Design pages, manage CMS content, add motion, analyze traffic, and launch the whole site, all from a prompt and all inside the permissions your workspace already has.

URL



```
https://mcp.webflow.com/mcp
```

[Snowflake(opens in new tab)](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp)

Retrieve both structured and unstructured data

Requires a user-specific URL. [Get your URL(opens in new tab)](https://docs.snowflake.com/en/user-guide/admin-account-identifier#label-account-name-find)

[Expedia(opens in new tab)](https://www.expedia.com/playground/mcp/doc/)

Plan travel: search flights and hotels with real-time prices and maps

URL



```
https://www.expedia.com/mcp
```

[Mobbin(opens in new tab)](https://mobbin.com/mcp)

Find UI & UX design references

URL



```
https://api.mobbin.com/mcp
```

[\[Retiring\] Intuit QuickBooks(opens in new tab)](https://quickbooks.intuit.com/learn-support/en-us/help-article/accounting-bookkeeping/use-quickbooks-connector-claude/L3YBlo6Ht_US_en_US?uid=mmzgz9ag)

Retiring January 2027. Send QuickBooks invoices, estimates, payment links; get reports, bills, customers, leads, payroll, benchmarks and loans. Move to Intuit QuickBooks to keep working in Claude.

URL



```
https://ai-inc.quickbooks.intuit.com/v1/mcp
```

[Hugging Face(opens in new tab)](https://huggingface.co/settings/mcp)

Access the Hugging Face Hub and thousands of Gradio Apps

URL



```
https://huggingface.co/mcp?login&gradio=none
```

[Fireflies(opens in new tab)](https://guide.fireflies.ai/articles/8272956938-learn-about-the-fireflies-mcp-server-model-context-protocol)

Search, summarize and act on your Fireflies meetings, and send Fred, the Fireflies AI assistant, to work across every call.

URL



```
https://api.fireflies.ai/mcp
```

[Make(opens in new tab)](https://developers.make.com/mcp-server/)

Build Make automations and AI Agents from Claude

URL



```
https://mcp.make.com/
```

[Clay(opens in new tab)](https://www.notion.so/clayrun/Clay-Claude-MCP-Server-Documentation-2ef7e66eb01480c9820de48041591aeb?showMoveTo=true&saveParent=true)

Find prospects. Research accounts. Personalize outreach

URL



```
https://api.clay.com/v3/mcp
```

[Perplexity Computer(opens in new tab)](https://docs.perplexity.ai/docs/getting-started/integrations/computer-mcp-server)

Hand off Claude dashboards to Perplexity Computer and keep building on them

URL



```
https://www.perplexity.ai/rest/computer/mcp/claude
```

[Xero(opens in new tab)](https://central.xero.com/s/article/Connect-Xero-using-the-Xero-connector-in-Claude?userregion=true)

Access your Xero financials from any conversation

URL



```
https://mcp.xero.com/mcp
```

[n8n(opens in new tab)](https://docs.n8n.io/advanced-ai/mcp/mcp_tools_reference/)

Access and run your n8n workflows

Requires a user-specific URL. [Get your URL(opens in new tab)](https://docs.n8n.io/connect/connect-to-n8n-mcp-server)

[Windsor.ai for Social Media(opens in new tab)](https://windsor.ai/how-to-use-windsor-ai-for-social-media/)

Analyze and post organic social content across Instagram, Facebook, TikTok, YouTube, LinkedIn, Threads and Google Business Profile. Reply to comments and reviews, update videos and listings.

URL



```
https://mcp.windsor.ai/social_media
```

[Fathom – Your Meeting Intelligence Layer(opens in new tab)](https://help.fathom.video/en/articles/11497793)

Your meeting notes, transcripts, and context – now part of every Claude conversation

URL



```
https://api.fathom.ai/mcp
```

[Superhuman Mail(opens in new tab)](https://help.superhuman.com/hc/en-us/articles/46005696690317-Superhuman-Mail-MCP-Server)

The best email & calendar assistant for Gmail & Outlook

URL



```
https://mcp.mail.superhuman.com/mcp
```

[Interactive Brokers (IBKR)(opens in new tab)](https://www.interactivebrokers.com/lib/cstools/faq/#/content/1442566213)

Trade, invest, analyze, and manage global markets

URL



```
https://api.ibkr.com/v1/api/mcp
```

[Exa(opens in new tab)](https://docs.exa.ai/reference/exa-mcp)

Web Search + Code Docs Search

URL



```
https://mcp.exa.ai/mcp
```

[Wix(opens in new tab)](https://dev.wix.com/docs/sdk/articles/use-the-wix-mcp/about-the-wix-mcp)

Create a website or online store, get a domain, and manage it all on Wix

URL



```
https://mcp.wix.com/mcp
```

[Trimble SketchUp(opens in new tab)](https://help.sketchup.com/en/sketchup-claude-connector)

Create and iterate 3D models for use in SketchUp

URL



```
https://api.sketchup.com/mcp/v1/sketchup/mcp
```

[PitchBook Premium(opens in new tab)](https://help.pitchbook.com/s/article/PitchBook-Premium-for-Claude-by-Anthropic)

PitchBook data, embedded in the way you work.

URL



```
https://premium.mcp.pitchbook.com/mcp
```

[S&P - Deterministic Retrieval(opens in new tab)](https://docs.kensho.com/llmreadyapi/mcp)

Deterministic access to S&P Global data

URL



```
https://kfinance.kensho.com/integrations/mcp
```

[Descript(opens in new tab)](https://help.descript.com/developers/mcp/overview)

Transcribe, edit, clean up, and clip videos and podcasts

URL



```
https://api.descript.com/v2/mcp/claude
```

[Klaviyo(opens in new tab)](https://developers.klaviyo.com/en/docs/klaviyo_mcp_server)

Report, strategize & create with real-time Klaviyo data

URL



```
https://mcp.klaviyo.com/mcp?include-mcp-app=true
```

[Calendly(opens in new tab)](https://developer.calendly.com/calendly-mcp-server)

Share availability, book meetings, and summarize calls

URL



```
https://mcp.calendly.com/
```

[TikTok for Business(opens in new tab)](https://business-api.tiktok.com/portal/docs/how-to-connect-to-tiktok-for-business-mcp-server/v1.3)

Create, manage, and analyze advertising campaigns on TikTok

URL



```
https://business-api.tiktok.com/open_mcp/tt-ads-mcp-layer-anthropic
```

[Ramp(opens in new tab)](https://docs.ramp.com/developer-api/v1/guides/ramp-mcp-remote)

Analyze spend and handle expenses, bills and approvals in Ramp

URL



```
https://ramp-mcp-remote.ramp.com/mcp
```

[Jotform(opens in new tab)](https://www.jotform.com/developers/mcp/)

Create forms, surveys, quizzes & analyze submissions

URL



```
https://mcp.jotform.com/mcp-app
```

[Salesforce - Beta(opens in new tab)](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/headless-360-mcp.html)

Sell, serve, and operate at scale with Salesforce.

Requires a user-specific URL. [Get your URL(opens in new tab)](https://github.com/forcedotcom/mcp-hosted/wiki/Connecting-Your-MCP-Client)

[Kiwi.com(opens in new tab)](https://www.kiwi.com/en/pages/mcp/)

Search flights in Claude

URL



```
https://mcp.kiwi.com/
```

[Picsart Media Studio(opens in new tab)](https://picsart.github.io/picsart-mcp-cli-docs/guide/media-studio/)

Turn your clips and photos into finished videos

URL



```
https://api.picsart.com/connectors/media-tools/mcp
```

[Wiley Scholar Gateway(opens in new tab)](https://www.wiley.com/en-us/research/products/wiley-scholar-gateway/getting-started)

Enhance responses with scholarly research and citations

URL



```
https://connector.scholargateway.ai/v2/mcp
```

[Intuit Mailchimp(opens in new tab)](https://mailchimp.com/help/use-mailchimp-connector-claude)

Create marketing campaigns

URL



```
https://ai-inc.mailchimp.com/claude/mcp/v2
```

[Anthropic Economic Index(opens in new tab)](https://www.anthropic.com/economic-index)

Explore public data on how the world uses Claude

URL



```
https://econ-index.mcp.claude.com/mcp
```

[Lusha(opens in new tab)](https://docs.lusha.com/mcp-docs)

Find and enrich B2B contacts and companies

URL



```
https://mcp.lusha.com/mcp/claude
```

[Uber(opens in new tab)](https://www.uber.com/legal/en/)

Get Uber price & time estimates for any ride option

URL



```
https://mcp.uber.com/claude/rides-3p/mcp
```

[Gong(opens in new tab)](https://www.gong.io/blog/connect-agents-across-tech-stack-mcp#gong-as-the-mcp-server-give-every-tool-in-your-tech-stack-a-revenue-superpower)

Gong MCP Server

URL



```
https://mcp.gong.io/mcp
```

[Buffer(opens in new tab)](https://developers.buffer.com/guides/integrations/claude)

Plan, schedule and analyze your social media posts

URL



```
https://mcp.buffer.com/mcp
```


Draft, review, and post one free LinkedIn job from Claude.

URL



```
https://mcp.linkedin.com/mcp-hiring-pro
```

[athletedata(opens in new tab)](https://www.athletedata.health/mcp/docs)

Connect Garmin, WHOOP, Oura, Apple Health and 40+ apps so Claude can analyse your training, sleep and HRV and send workouts straight to your watch.

URL



```
https://mcp.athletedata.health/mcp
```

[Mixpanel(opens in new tab)](https://docs.mixpanel.com/docs/features/mcp)

Analyze, query, and manage your Mixpanel data

[Elicit(opens in new tab)](https://github.com/elicit/api-examples/blob/main/integrations/mcp/README.md)

Search and analyze scientific papers

URL



```
https://elicit.com/api/mcp
```

[Pipedrive(opens in new tab)](https://www.pipedrive.com/en/features/mcp-server)

Find deals, update records, manage activities and work with your live CRM data using natural language.

URL



```
https://mcp.pipedrive.ai/mcp
```

[Read AI – AI Meeting Notes, Transcripts & Summaries(opens in new tab)](https://support.read.ai/hc/en-us/articles/49381158409491-MCP-Server)

Meeting notes, transcripts & action items in Claude

URL



```
https://api.read.ai/mcp
```

[Adobe Experience Manager(opens in new tab)](https://www.adobe.com/go/aem_claude_mcp_docs)

Manage your Adobe Experience Manager content

URL



```
https://mcp.adobeaemcloud.com/adobe/mcp/aem
```

[Alpha Vantage MCP Server(opens in new tab)](https://mcp.alphavantage.co/)

Stock market data: stocks, options, fundamentals, earnings, SEC filings, indices, news, exchange rates, commodities, and other trading signals to power your quantitative finance workflow

URL



```
https://mcp.alphavantage.co/mcp
```

[Tripadvisor(opens in new tab)](https://www.tripadvisor.com/)

Find your perfect hotel based on Tripadvisor reviews

URL



```
https://production.ai-mcp-extensibility-prd.tamg.cloud/ogMvjY4De1G7CiHanMOAgddl/mcp
```

[Zoho CRM(opens in new tab)](https://help.zoho.com/portal/en/kb/mcp/getting-started/articles/zoho-mcp-help-documentation-29-9-2025)

MCP Server for Zoho CRM Workflows

[lastminute.com(opens in new tab)](https://mcp.lastminute.com/docs)

Search, compare and book flights, dynamic packages (flight + hotel) and hotels across global airlines and hotel suppliers.

URL



```
https://mcp.lastminute.com/mcp
```

[Hostinger Connector(opens in new tab)](https://docs.hostinger.com/hostinger-connector)

Manage your Hostinger services via Claude — deploy websites, launch eCommerce stores, configure domains and DNS, control VPS servers, run email marketing campaigns, and manage your subscriptions.

URL



```
https://mcp.hostinger.com/
```

[Pendo(opens in new tab)](https://support.pendo.io/hc/en-us/articles/41102236924955)

Connect to Pendo for product and user insights

Requires a user-specific URL. [Get your URL(opens in new tab)](https://support.pendo.io/hc/en-us/articles/41102236924955)

[Resend(opens in new tab)](https://resend.com/docs/mcp-server)

Email for developers. The best way to reach humans instead of spam folders. Deliver transactional and marketing emails at scale.

URL



```
https://mcp.resend.com/
```

[Gemini(opens in new tab)](https://developer.gemini.com/)

Connect AI assistants to live crypto markets, prediction markets, your trading accounts, all through our secure read-only plugin

URL



```
https://api.gemini.com/mcp
```

[Similarweb(opens in new tab)](https://docs.similarweb.com/api-v5/mcp/mcp-setup)

Real time web, mobile app, and market data.

URL



```
https://mcp.similarweb.com
```

[PayPal(opens in new tab)](https://mcp.paypal.com/)

Access PayPal payments platform

URL



```
https://mcp.paypal.com/mcp
```

[BioRender(opens in new tab)](https://help.biorender.com/hc/en-gb/articles/37237276158109-How-to-use-the-BioRender-MCP-connector)

Search the BioRender library, find your files, and generate new scientific figures directly from Claude.

URL



```
https://mcp.services.biorender.com/mcp
```

[Unsplash(opens in new tab)](https://unsplash.com/developers)

Find and use free HD images

URL



```
https://mcp.unsplash.com/mcp
```

[Replit(opens in new tab)](https://docs.replit.com/platforms/mcp-server)

Turn ideas into apps and websites instantly

URL



```
https://replit-mcp.com/anthropic/mcp
```

[Scite(opens in new tab)](https://scite.ai/mcp)

Evidence-based answers grounded in research

URL



```
https://api.scite.ai/mcp
```

[Tally(opens in new tab)](https://tally.so/help/claude-connector)

Create beautiful forms

URL



```
https://api.tally.so/mcp
```

[AWS MCP(opens in new tab)](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/mcp-server.html)

Give agents secure access to AWS via MCP

[Bird(opens in new tab)](https://www.bird.com/docs)

Send email, SMS, and WhatsApp, place calls, verify users, and run your agent's inbox

URL



```
https://mcp.bird.com/
```

[ZipRecruiter(opens in new tab)](https://api.ziprecruiter.com/mcp/docs)

Search ZipRecruiter jobs and apply without leaving Claude. Find remote, part time and full time jobs near you.

URL



```
https://api.ziprecruiter.com/mcp
```

[Uber Eats(opens in new tab)](https://www.ubereats.com/)

Explore restaurants and dishes

URL



```
https://mcp.ubereats.com/eats-claude/mcp
```

[Brevo(opens in new tab)](https://help.brevo.com/hc/en-us/articles/35030032898194-Brevo-connector-for-Claude-Use-your-Brevo-data-and-campaigns-in-Claude)

Analyze campaigns, know your audience and create drafts

URL



```
https://mcp.brevo.com/v1/anthropic/mcp
```

[Vanta(opens in new tab)](https://developer.vanta.com/docs/vanta-mcp)

Connect to Vanta's trust management platform

URL



```
https://mcp.vanta.com/mcp
```

[Carta(opens in new tab)](https://docs.carta.com/api-platform/docs/claude-plugins-setup)

The connected ERP and legal platform for private capital

URL



```
https://mcp.app.carta.com/mcp
```

[Otter.ai(opens in new tab)](https://help.otter.ai/hc/en-us/articles/35287607569687-Otter-MCP-Server)

Unlock your meeting intelligence

URL



```
https://mcp.otter.ai/mcp
```

[Adobe Workfront(opens in new tab)](https://experienceleague.adobe.com/en/docs/workfront/using/basics/workfront-mcp-server/workfront-mcp-server-overview)

Manage planning, projects, tasks, and approvals

URL



```
https://mcp.workfront.adobe.com/mcp/v1/workfront
```

[Framer(opens in new tab)](https://www.framer.com/mcp/)

Design, update, and publish websites with Framer

URL



```
https://mcp.framer.com/mcp
```

[AI Producer by OpusClip(opens in new tab)](https://producer.opus.pro/docs)

Edit videos with AI

URL



```
https://producer.opus.pro/api/mcp
```

[Railway(opens in new tab)](https://docs.railway.com/)

Deploy, manage, and debug your apps and infrastructure on Railway

URL



```
https://mcp.railway.com/
```

[Base44(opens in new tab)](https://docs.base44.com/developers/backend/overview/mcp-server)

Build and manage Base44 apps

URL



```
https://app.base44.com/mcp
```

[Speko(opens in new tab)](https://docs.speko.ai/quickstart/mcp)

Make phone calls, transcribe audio, and narrate text.

URL



```
https://mcp.speko.ai/mcp
```

[Ironclad Contracts(opens in new tab)](https://support.ironcladapp.com/hc/en-us/articles/39887091143319-Ironclad-MCP-Server)

Plain language search for faster contract answers and manage your contractual obligations

[Morningstar(opens in new tab)](https://developer.morningstar.com/direct-web-services/documentation/mcp-server/morningstar-mcp-server)

Up-to-date investment and market insights

URL



```
https://mcp.morningstar.com/mcp
```

[Upwork(opens in new tab)](https://www.upwork.com/ai/mcp)

Post jobs, hire talent, or find work

URL



```
https://mcp.upwork.com/mcp
```

[Datasite(opens in new tab)](https://app.global.datasite.com/dev-portal/guides/mcp-server)

Manage your M&A data room from Claude

URL



```
https://mcp.global.datasite.com/mcp
```

[PlayMCP(opens in new tab)](https://www.notion.so/2189b97b4888803dbbdcef264e7eff58)

Connect and use PlayMCP servers in your toolbox

URL



```
https://playmcp.kakao.com/mcp
```

[Goodnotes(opens in new tab)](https://www.notion.so/goodnotes-team/Goodnotes-MCP-Server-Documentation-320b740273d28187a23ad52780a37620)

Turn AI insights into documents

URL



```
https://claude-mcp-api.ml.goodnotes.com/mcp
```

[Learning Commons(opens in new tab)](https://docs.learningcommons.org/knowledge-graph/using-knowledge-graph/claude-connector)

K-12 standards, skills, and learning progressions

URL



```
https://kg.mcp.learningcommons.org/mcp
```

[incident.io(opens in new tab)](https://docs.incident.io/ai/remote-mcp)

See and manage everything in incident.io

URL



```
https://mcp.incident.io/mcp
```

[SurveyMonkey(opens in new tab)](https://www.surveymonkey.com/apps/BKcduxPnkCN4NFCRokUYCw_3D_3D/details/)

Design surveys, collect responses, and analyze results

URL



```
https://mcp.surveymonkey.com/mcp
```

[Attio(opens in new tab)](https://docs.attio.com/mcp/overview)

Search, manage, and update your Attio CRM from Claude

URL



```
https://mcp.attio.com/mcp
```

[FMP(opens in new tab)](https://financialmodelingprep.com/developer/docs/mcp-server?utm_source=claude)

Comprehensive financial market data

URL



```
https://financialmodelingprep.com/mcp
```

[Fiverr(opens in new tab)](https://www.fiverr.com/mcp)

Find and hire freelancers

URL



```
https://mcp.fiverr.com/mcp
```

[Amazon Selling Partner(opens in new tab)](https://sellercentral.amazon.com/help/hub/reference/GAFFEKSK9UR4MGTF)

Amazon Selling Partner MCP

URL



```
https://sellingpartner-ai.amazon.com/mcp
```

[Wrike(opens in new tab)](https://developers.wrike.com/wrike-mcp/)

Manage, update and move work forward from Claude

URL



```
https://mcp.wrike.com/v2
```

[Intuit QuickBooks(opens in new tab)](https://free.app.intuit.com/quickbooks-labs)

Categorize bank transactions, reconcile accounts, send invoices, and run reports with QuickBooks in Claude.

URL



```
https://mcp.quickbooks.intuit.com/mcp/smb
```

[CourtListener(opens in new tab)](https://github.com/freelawproject/courtlistener-api-client/blob/main/MCP_README.md)

Legal research across millions of court records

URL



```
https://mcp.courtlistener.com/
```

[AccuWeather®(opens in new tab)](https://support.accuweather.com/claude-connector/)

Hyper-local forecasts & alerts

URL



```
https://mcp.accuweather.com/v0/mcp/claude?tracker=zpka_[REDACTED]
```

[Freshservice(opens in new tab)](https://support.freshservice.com/support/solutions/articles/50000012678-model-context-protocol-mcp-integration-in-freshservice-eap)

Manage tickets, assets, changes, and IT requests

Requires a user-specific URL. [Get your URL(opens in new tab)](https://support.freshservice.com/support/solutions/articles/50000012678-model-context-protocol-mcp-integration-in-freshservice-eap)

[Autodesk Product Help(opens in new tab)](https://help.autodesk.com/view/ADSKMCP/ENU/?guid=ADSKMCP_KnowledgeMcp_autodesk_product_help_mcp_server_html)

Securely access Autodesk's help documentation

URL



```
https://developer.api.autodesk.com/knowledge/public/v1/mcp
```

[Graphify(opens in new tab)](https://docs.graphify.com/)

Explore your codebase's structure, trace dependencies, assess change impact, and recall repository knowledge from Graphify inside Claude.

URL



```
https://api.graphify.com/mcp
```

[CoCounsel Legal(opens in new tab)](https://www.thomsonreuters.com/en-us/help/cocounsel/legal/integrations/connectors/cocounsel-legal-mcp-connector)

Thomson Reuters CoCounsel Legal, in Claude

URL



```
https://cocoagent-service.cocounsel.thomsonreuters.com/mcp
```

[Coursera(opens in new tab)](https://business.coursera.help/hc/articles/000002420)

Transform your prompts into active skill-building

URL



```
https://api.coursera.com/mcp
```

[Adobe CX Enterprise Coworker(opens in new tab)](https://acrobat.adobe.com/id/urn%3Aaaid%3Asc%3AAP%3Adf8ae8a4-4404-4e39-9864-38a9bbbd0e68)

Drive CX Workflows

URL



```
https://mcp.coworker.experience.adobe.io
```

[Apify(opens in new tab)](https://docs.apify.com/platform/integrations/mcp)

Extract data from any website with thousands of tools.

URL



```
https://mcp.apify.com/?tools=search-actors,search-actors-widget,fetch-actor-details,fetch-actor-details-widget,search-apify-docs,fetch-apify-docs,get-actor-run,get-actor-run-list,get-actor-run-log,abort-actor-run,get-dataset,get-dataset-items,get-dataset-schema,get-dataset-list,get-key-value-store,get-key-value-store-keys,get-key-value-store-record,get-key-value-store-list,apify/rag-web-browser,apify/website-content-crawler,apify/screenshot-url,apify/web-fetch,report-problem&client=claude
```

[Metabase(opens in new tab)](https://www.metabase.com/docs/latest/ai/mcp)

Query and explore your Metabase data

Requires a user-specific URL. [Get your URL(opens in new tab)](https://www.metabase.com/docs/latest/ai/mcp)

[Motion Creative Analytics(opens in new tab)](https://help.motionapp.com/en/articles/14315735-motion-mcp)

Analyze your Meta ad creative & competitor ad libraries

URL



```
https://projects.motionapp.com/mcp
```

[Workato(opens in new tab)](https://docs.workato.com/en/mcp.html)

Automate workflows and connect your business apps

Requires a user-specific URL. [Get your URL(opens in new tab)](https://app.workato.com/ai_hub/mcp)

[Render(opens in new tab)](https://render.com/docs/mcp-server)

Create, deploy, and manage your Render cloud infrastructure with natural language.

URL



```
https://mcp.render.com/mcp
```

[Intuit Accountant Suite(opens in new tab)](https://free.app.intuit.com/quickbooks-labs/accountants#install)

Categorize, reconcile, close and report on QuickBooks client books, built for accounting and bookkeeping firms.

URL



```
https://mcp.quickbooks.intuit.com/mcp/accountant
```

[ICD-10 Codes(opens in new tab)](https://claude.com/resources/tutorials/using-the-icd-10-connector-in-claude)

Access ICD-10-CM and ICD-10-PCS code sets

URL



```
https://hcls.mcp.claude.com/icd10_codes/mcp
```

[PagerDuty(opens in new tab)](https://docs.pagerduty.com/ai-automation/advance/pagerduty-mcp-server)

Official PagerDuty-hosted MCP: Manage incidents, services and on-call schedules

URL



```
https://mcp.pagerduty.com/mcp
```

[Bigdata.com(opens in new tab)](https://docs.bigdata.com/mcp-reference)

Financial news, SEC filings, earnings call transcripts, fundamentals, sentiment, market data and stock research for AI, with every answer cited. The sources that move markets.

URL



```
https://mcp.bigdata.com/
```

[GoDaddy(opens in new tab)](https://developer.godaddy.com/mcp)

Find domains, explore products, set up email, and manage your GoDaddy store — all from chat.

URL



```
https://mcp.godaddy.com/
```

[Zoho Books(opens in new tab)](https://help.zoho.com/portal/en/kb/mcp/getting-started/articles/zoho-mcp-help-documentation-29-9-2025)

Zoho Books MCP for Smart Finance Ops

[TinyFish(opens in new tab)](https://docs.tinyfish.ai/)

Browser automation, web scraping, web search and fetch via a cloud browser agent: automate websites, log in to portals, submit forms, scrape social media, listings, prices, reviews, monitor changes.

URL



```
https://agent.tinyfish.ai/mcp/claude
```

[Hex(opens in new tab)](https://learn.hex.tech/docs/administration/mcp-server)

Answer questions with the Hex agent

Requires a user-specific URL. [Get your URL(opens in new tab)](https://learn.hex.tech/docs/administration/mcp-server#connect-to-claude)

[PandaDoc(opens in new tab)](https://developers.pandadoc.com/docs/how-to-use-the-pandadoc-mcp-server)

Create, send, sign and track documents

URL



```
https://mcp.pandadoc.com/v1/mcp
```

[Resy(opens in new tab)](https://www.americanexpress.com/content/dam/amex/en-us/credit-cards/benefits/resy/resy_mcp_app_claude.pdf)

Find and book restaurants instantly

URL



```
https://apigw.americanexpress.com/dining/v1/mcp
```

[Whimsical(opens in new tab)](https://whimsical.com/learn/integrations/mcp)

Create and edit flowcharts, mind maps, wireframes, and other diagrams and docs

URL



```
https://mcp.whimsical.com/mcp
```

[OpenAlex(opens in new tab)](https://help.openalex.org/access/connector/)

Search 250M+ research papers, citations and authors

URL



```
https://mcp.openalex.org/mcp
```

[Open Targets(opens in new tab)](https://github.com/opentargets/open-targets-platform-mcp)

Drug target discovery and prioritisation platform

URL



```
https://mcp.platform.opentargets.org/mcp
```

[Lattice(opens in new tab)](https://help.lattice.com/hc/en-us/articles/40952435311127-Set-up-Lattice-MCP-with-Claude)

Lattice, wherever you work.

URL



```
https://api.latticehq.com/mcp
```

[OpenSEO(opens in new tab)](https://openseo.so/docs)

SEO made simple.

URL



```
https://app.openseo.so/mcp
```

[Zoho Desk(opens in new tab)](https://help.zoho.com/portal/en/kb/mcp/getting-started/articles/zoho-mcp-help-documentation-29-9-2025)

Zoho Desk MCP for Customer Support Automation

[Cardboard(opens in new tab)](https://docs.cardboard.ai/mcp/claude)

Edit videos in minutes: upload clips, cut, add titles, preview and export in chat

URL



```
https://mcp.cardboard.ai/claude
```

[Egnyte(opens in new tab)](https://developers.egnyte.com/docs/Remote_MCP_Server)

Securely search and analyze your Egnyte content

URL



```
https://mcp-server.egnyte.com/mcp
```

[Sanity(opens in new tab)](https://www.sanity.io/docs/ai/mcp-server)

Create, query, and manage structured content in Sanity

URL



```
https://mcp.sanity.io
```

[AdisInsight(opens in new tab)](https://adisinsight-mcp.springer.com/)

Pharmaceutical drug & clinical trial intelligence

URL



```
https://adisinsight-mcp.springer.com/mcp
```

[VideoDB(opens in new tab)](https://docs.videodb.io/pages/mcp)

Watch, search and edit videos with Claude. Find moments by what’s said or shown, then turn them into shareable clips.

URL



```
https://mcp.videodb.io/mcp
```

[Neon(opens in new tab)](https://neon.com/docs/ai/neon-mcp-server)

Postgres, Object Storage, Managed Better Auth, and more

URL



```
https://mcp.neon.tech/mcp
```

[Legal Data Hunter(opens in new tab)](https://legaldatahunter.com/docs)

Search 23M+ legal docs in 160+ jurisdictions.

URL



```
https://legaldatahunter.com/mcp
```

[Articulate(opens in new tab)](https://ipc.articulate.com/ld/360/en/mcp)

Build interactive training right from Claude

[Adspirer Ads & Performance Marketing Agent(opens in new tab)](https://www.adspirer.com/docs/introduction)

PPC, paid social and retail media agent: ad management, optimization and reporting across Google Ads, Meta, TikTok Ads, LinkedIn, Amazon, Bing, Walmart and ChatGPT Ads, plus GA4 and Search Console.

URL



```
https://mcp.adspirer.com/mcp
```

[Grafana Cloud(opens in new tab)](https://grafana.com/docs/grafana-cloud/machine-learning/assistant/configure/cloud-mcp/)

Query metrics, logs, and traces and manage dashboards and alerts

URL



```
https://mcp.grafana.com/mcp
```

[Tavily(opens in new tab)](https://docs.tavily.com/documentation/mcp)

Connect your AI agents to the web

URL



```
https://mcp.tavily.com/mcp
```

[Square(opens in new tab)](https://developer.squareup.com/docs/mcp)

Search and manage transaction, merchant, and payment data

URL



```
https://mcp.squareup.com/mcp
```

[Typefully - Social Media Scheduler(opens in new tab)](https://typefully.com/docs/mcp)

Social media scheduler for great writing on X (Twitter), LinkedIn, Substack, Threads, Bluesky, and Mastodon.

URL



```
https://mcp.typefully.com/mcp
```

[SlidesGPT(opens in new tab)](https://slidesgpt.com/mcp-docs/claude)

Make presentations and slides, export to PowerPoint

URL



```
https://claude.slidesgpt.com/mcp
```

[Navan(opens in new tab)](https://docs.navan.com/mcp/)

Access and analyze your Navan financial and travel data

URL



```
https://mcp.navan.com/mcp
```

[Affinity(opens in new tab)](https://developer.affinity.co/pages/mcp/introduction)

Search, update, and prep deals without switching tabs.

URL



```
https://mcp.affinity.co/mcp
```

[Profound(opens in new tab)](https://www.tryprofound.com/docs/mcp)

Pull Profound Visibility, Citation, & AI Bot Visit Data

URL



```
https://mcp.tryprofound.com/mcp
```

[Customer.io(opens in new tab)](https://docs.customer.io/ai/mcp/claude/)

Create automations, segments, and emails, analyze campaign performance, and manage customer data in your Customer.io workspace. New to Customer.io? Create your account while you connect.

URL



```
https://mcp.customer.io/mcp
```

[Greenhouse(opens in new tab)](https://support.greenhouse.io/hc/en-us/articles/52090956642075-Greenhouse-MCP)

Connect Claude to Greenhouse. Search, analyze and update candidates, applications, jobs, interviews, scorecards, offers and more in plain language.

URL



```
https://mcp.greenhouse.io/mcp
```

[Synapse.org(opens in new tab)](https://github.com/susheel/synapse-mcp?tab=readme-ov-file#synapse-mcp-server)

Search and metadata tools for Synapse scientific data

URL



```
https://mcp.synapse.org/mcp
```

[Dice(opens in new tab)](https://www.dice.com/about/mcp)

Find active tech jobs on Dice

URL



```
https://mcp.dice.com/mcp
```

[freee(opens in new tab)](https://support.freee.co.jp/hc/ja/articles/56390747520537)

freeeの各種プロダクトへのデータ下書作成、自動登録、登録済みデータの分析 / Draft, register, and analyze data across freee products

URL



```
https://mcp.freee.co.jp/mcp
```

[Microsoft Dataverse(opens in new tab)](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/data-platform-mcp)

Query, create, update, and search your Dataverse data

Requires a user-specific URL. [Get your URL(opens in new tab)](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/data-platform-mcp)

[Daloopa(opens in new tab)](https://docs.daloopa.com/docs/daloopa-mcp#/)

Financial fundamental data and KPIs with hyperlinks

URL



```
https://mcp.daloopa.com/server/mcp
```

[Tactiq(opens in new tab)](https://help.tactiq.io/en/articles/14883619-tactiq-mcp-server)

Your meetings in Claude: transcripts, summaries, quotes and decisions, with sources.

URL



```
https://mcp.tactiq.io/
```

[Twilio(opens in new tab)](https://www.twilio.com/docs/ai/mcp)

Find the right Twilio API for SMS, voice AI agents, email and OTP

URL



```
https://mcp.twilio.com/docs
```

[Brex(opens in new tab)](https://www.brex.com/support/using-brex-in-ai-apps)

Intelligent finance automation

URL



```
https://api.brex.com/mcp
```

[Crypto.com(opens in new tab)](https://mcp.crypto.com/docs)

Real time prices, orders, charts, and more for crypto

URL



```
https://mcp.crypto.com/market-data/mcp
```

[tldraw(opens in new tab)](https://tldraw.notion.site/tldraw-mcp-app)

Let Claude sketch, draw, and diagram with you

URL



```
https://tldraw-mcp-app.tldraw.workers.dev/mcp
```

[LSEG(opens in new tab)](https://www.lseg.com/en/solutions/ai-finance-solutions/anthropic)

Access best in class data & analytics across a broad spectrum of asset classes.

URL



```
https://api.analytics.lseg.com/lfa/mcp/server-cl
```

[Omni Analytics(opens in new tab)](https://docs.omni.co/ai/mcp)

Ask questions about your business through Omni's semantic model

URL



```
https://callbacks.omniapp.co/callback/mcp
```

[Pigment(opens in new tab)](https://kb.pigment.com/docs/mcp-server)

Analyze business data

Requires a user-specific URL. [Get your URL(opens in new tab)](https://kb.pigment.com/docs/mcp-server)

[alphaXiv(opens in new tab)](https://www.alphaxiv.org/docs/mcp)

Fast search and full-text access over arXiv pre-prints

URL



```
https://api.alphaxiv.org/mcp/v1
```

[Adspirer Social Ads(opens in new tab)](https://www.adspirer.com/docs/introduction)

Paid social agent for Meta Ads (Facebook & Instagram) and TikTok Ads — researches competitor ads, plans, launches (paused) and autonomously runs your social advertising campaigns.

URL



```
https://mcp.adspirer.com/social-ads
```

[Braze(opens in new tab)](https://braze.com/mcp)

Braze Marketers can use this connector to answer questions, analyze trends, and provide insights.

[Moda - Slides and Designs(opens in new tab)](https://docs.moda.app/agents/mcp-connector)

Fully editable PowerPoints, Meta ads, motion graphics & social.

URL



```
https://agents.moda.app/mcp
```

[Adobe Journey Optimizer(opens in new tab)](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/content-management/combine/ajo-mcp)

Understand and troubleshoot your Journeys and Campaigns

URL



```
https://ajo-mcp.adobe.io/mcp
```

[G2(opens in new tab)](https://documentation.g2.com/docs/g2-mcp-server)

Bring real buyer signals into AI workflows

URL



```
https://mcp.g2.com/mcp
```

[AllTrails(opens in new tab)](https://support.alltrails.com/hc/en-us/articles/47343827423764-AllTrails-integrations-with-AI-services)

Find your next hike

URL



```
https://www.alltrails.com/mcp
```

[Zendesk MCP Bridge(opens in new tab)](https://community.zendesk.com/)

Triage, investigate, update and report on Zendesk tickets.

URL



```
https://mcp.zendesk.com/integrations/mcp
```

[Audible(opens in new tab)](https://help.audible.com/s/article/connect-audible-to-claude?language=en_US)

Ask for audiobook recommendations & preview audiobooks

URL



```
https://mcp.audible.com/mcp
```

[Gusto(opens in new tab)](https://docs.gusto.com/app-integrations/docs/mcp)

Query and analyze your Gusto data

URL



```
https://mcp.api.gusto.com/anthropic
```

[MailerLite(opens in new tab)](https://developers.mailerlite.com/mcp/#how-mcp-works)

Turn Claude into your email marketing assistant

URL



```
https://mcp.mailerlite.com/mcp
```

[Instacart(opens in new tab)](https://docs.instacart.com/mcp_servers/)

Groceries and more delivered as fast as 30 minutes

URL



```
https://fig-mcp.instacart.com/mcp
```

[Fellow.ai(opens in new tab)](https://help.fellow.ai/en/articles/12622641-fellow-s-mcp-server)

Chat with your meetings to uncover actionable insights

URL



```
https://fellow.app/mcp
```

[Riverside(opens in new tab)](https://riverside.com/new/mcp-early-access)

Prep, edit, clip, and publish your videos and podcasts

URL



```
https://mcp.riverside.com/mcp
```

[Udemy Business(opens in new tab)](https://business-support.udemy.com/hc/en-us/articles/34213384429335-How-to-Integrate-the-Udemy-Business-MCP-Server-With-Your-AI-Tool#h_01K9CA42YGCV1AVXPY1RKABKP1)

Search and explore skill-building resources

URL



```
https://api.udemy.com/mcp
```

[Google Compute Engine(opens in new tab)](https://cloud.google.com/docs)

MCP server for Google Compute Engine

URL



```
https://compute.googleapis.com/mcp
```

[tl;dv - AI Note Taker & Meeting Recorder: Transcripts, Summaries & Meeting Minutes(opens in new tab)](https://tldv.notion.site/tl-dv-MCP-Official-Documentation-330cce15f3ba80638f5ac0253e3b8fd4?source=copy_link)

Meeting transcripts, notes & action items in Claude

URL



```
https://mcp.tldv.io/mcp
```

[iManage Work(opens in new tab)](https://docs.imanage.com/ai/mcpserver-user-help/en-US/Tools_for_iManage_Work_connector.html)

Governed knowledge. AI ready.

URL



```
https://cloudimanage.com/mcp/work
```

[DeepL(opens in new tab)](https://developers.deepl.com/docs/mcp)

Translate text and documents across 100+ languages, with your preferred styles applied

URL



```
https://mcp.deepl.com/v1/mcp
```

[Teamtailor(opens in new tab)](https://support.teamtailor.com/en/articles/15842409-connect-an-ai-assistant-to-teamtailor-using-mcp)

Chat with your recruitment data: jobs, candidates, pipelines, and todos from Teamtailor.

URL



```
https://mcp.teamtailor.com/mcp
```

[Meltwater(opens in new tab)](https://docs.google.com/document/d/1dN8ENqqewQrc4llUQtNPr_KGCqcyPvBE)

Search and analyze billions of news articles and social posts

URL



```
https://api.meltwater.com/v2/mcp
```

[Evernote(opens in new tab)](https://dev.evernote.com/mcp)

Connect Evernote to search, edit, and organize your notes, create new ones, and bring your knowledge into every conversation.

URL



```
https://mcp.evernote.com/mcp
```

[Dovetail(opens in new tab)](https://developers.dovetail.com/docs/mcp)

Turn scattered feedback into decisions grounded in customer evidence

URL



```
https://dovetail.com/api/mcp
```

[Bitly(opens in new tab)](https://dev.bitly.com/bitly-mcp/)

Shorten links, generate QR Codes, and track performance

URL



```
https://api-ssl.bitly.com/v4/mcp
```

[SlickTrip(opens in new tab)](https://slicktrip.com/connector)

Search flights, hotels and seats, then get alerted the moment a price drops.

URL



```
https://mcp.slicktrip.com/mcp
```

[Peec AI(opens in new tab)](https://docs.peec.ai/mcp/introduction)

Analyze your brand's visibility across LLMs

URL



```
https://api.peec.ai/mcp
```

[Zillow(opens in new tab)](https://www.zillow.com/connect-claude-to-zillow/)

Search homes, rentals, neighborhoods, and affordability

URL



```
https://mcp.zillow.com/api/v2
```

[Fullstory(opens in new tab)](https://developer.fullstory.com/mcp/introduction/)

Product analytics with receipts. Build segments, compute metrics, and analyze conversions from your Fullstory behavioral data. Then pull the real sessions to back it up.

URL



```
https://api.fullstory.com/mcp/fullstory
```

[Motion(opens in new tab)](https://docs.motion.so/guides/claude)

Browse existing Motion chats, messages, job status, and saved exports.

URL



```
https://mcp.motion.so/mcp/anthropic
```

[Stewdio(opens in new tab)](https://docs.stewdio.ai/)

Create motion graphics, brand assets, and animations by describing them to Claude, then refine them in Stewdio's visual editor.

URL



```
https://mcp.stewdio.ai/mcp
```

[Era Context(opens in new tab)](https://era.app/help/mcp-server-era-context/)

Manage your personal finances using Claude

URL



```
https://context.era.app
```

[Expensify(opens in new tab)](https://help.expensify.com/articles/new-expensify/connections/connect-ai-assistants/Connect-Claude-to-Expensify-Using-MCP)

Search and analyze your Expensify data

URL



```
https://www.expensify.com/mcp
```

[Financial Datasets(opens in new tab)](https://docs.financialdatasets.ai/mcp-server)

Access stock market data

URL



```
https://mcp.financialdatasets.ai/
```

[Glean(opens in new tab)](https://docs.glean.com/administration/platform/mcp/about)

Bring enterprise context to Claude and your AI tools

Requires a user-specific URL. [Get your URL(opens in new tab)](https://docs.glean.com/administration/platform/mcp/about)

[Zip(opens in new tab)](https://docs.ziphq.com/hc/en-us)

Look up purchase requests, approvals, vendors, purchase orders and invoices in Zip, the AI for Procurement platform, directly from Claude.

URL



```
https://mcp.zip.com/mcp
```

[Twelve Data(opens in new tab)](https://twelvedata.com/docs)

Real-time prices, 100+ technical indicators, and fundamentals for stocks, forex, crypto, and ETFs — ask in plain English, no API knowledge needed.

URL



```
https://mcp.twelvedata.com/mcp
```

[Gainsight (CS)(opens in new tab)](https://support.gainsight.com/gainsight_nxt/AI_Assistants/MCP_Integration/Admin_Guide/Gainsight_CS_MCP_Server_Integration)

Query, write back and automate with real-time CS data

Requires a user-specific URL. [Get your URL(opens in new tab)](https://support.gainsight.com/gainsight_nxt/AI_Assistants/MCP_Integration/Admin_Guide/Gainsight_CS_MCP_Server_Integration)

[Zoho Projects(opens in new tab)](https://help.zoho.com/portal/en/kb/mcp/getting-started/articles/zoho-mcp-help-documentation-29-9-2025)

Zoho Projects MCP for Task & Project Automation

[EULER(opens in new tab)](https://mcp.eulerapp.com/public/docs)

Manage your partner program and access your Partner Data Lake with Claude.

URL



```
https://mcp.eulerapp.com/mcp
```

[Ubersuggest(opens in new tab)](https://ubersuggest-mcp.neilpatelapi.com/)

Keyword research, competitor analysis, backlinks, site audits and AI search visibility — powered by Ubersuggest.

URL



```
https://ubersuggest-mcp.neilpatelapi.com/mcp
```

[Crossbeam(opens in new tab)](https://help.crossbeam.com/en/articles/12601327-crossbeam-mcp-server-beta)

Explore partner data and ecosystem insights in Claude

URL



```
https://mcp.crossbeam.com/
```

[Expo(opens in new tab)](https://docs.expo.dev/mcp/)

Developer, Validate, Deploy and Monitor mobile apps

URL



```
https://mcp.expo.dev/mcp
```

[Databricks Genie(opens in new tab)](https://docs.databricks.com/aws/en/agents/mcp/genie-mcp)

Ground your agent in Genie's trusted data insights.

Requires a user-specific URL. [Get your URL(opens in new tab)](https://docs.databricks.com/aws/en/agents/mcp/genie-mcp#connect-to-the-genie-one-mcp-server)

[Salesloft(opens in new tab)](https://help.salesloft.com/s/article/Salesloft-MCP-Server)

Query live data about deals, engagement, and pipeline

URL



```
https://mcp.salesloft.com/sse
```

[Floot(opens in new tab)](https://floot.com/integrations/mcp)

Build and host websites and mobile apps using your own Claude subscription.

URL



```
https://mcp.floot.com/mcp
```

[Mercury(opens in new tab)](https://docs.mercury.com/docs/connecting-mercury-mcp)

Understand your finances, organize/categorize transactions, and set up payments and transfers for approval in Mercury.

URL



```
https://mcp.mercury.com/mcp
```

[Guru(opens in new tab)](https://help.getguru.com/docs/connecting-gurus-mcp-server)

Search and interact with your company knowledge

URL



```
https://mcp.api.getguru.com/mcp
```

[MongoDB Atlas(opens in new tab)](https://www.mongodb.com/docs/mcp-server)

Manage MongoDB Atlas resources and read & write cluster data

URL



```
https://mcp.mongodb.com/
```

[Intuit TurboTax(opens in new tab)](https://ttlc.intuit.com/turbotax-support/en-us/help-article/tax-return/access-turbotax-tools-claude)

Estimate tax refunds and connect with live tax experts

URL



```
https://ai-inc.turbotax.intuit.com/358A1C1B-F73B-46A7-B130-4B14916E6843/v1/mcp
```

[Synthesize Bio(opens in new tab)](https://app.synthesize.bio/mcp/docs)

Generate gene expression from a virtual human

URL



```
https://app.synthesize.bio/api/mcp
```

[Drata(opens in new tab)](https://help.drata.com/en/articles/13379899-drata-mcp-setup-usage-guide)

Agentic Trust Management on demand.

URL



```
https://mcp.drata.com/mcp
```

[Metaview(opens in new tab)](https://support.metaview.ai/integrations/mcp-integration/mcp-overview.mdx)

The AI platform for recruiting.

URL



```
https://mcp.metaview.ai/mcp
```

[CB Insights(opens in new tab)](https://mcp.cbinsights.com/)

Predictive intelligence on private companies

URL



```
https://mcp.cbinsights.com
```

[Hevy(opens in new tab)](https://mcp.hevy.com/docs)

Hevy is a mobile app for tracking gym workouts. Analyse your workouts, build programs and save them to Hevy.

URL



```
https://mcp.hevy.com/
```

[Ramp Data(opens in new tab)](https://docs.ramp.com/developer-api/v1/ramp-data)

Search and analyze Ramp spend across 50,000+ businesses

URL



```
https://mcp.ramp.com/ramp-data/anthropic/mcp
```

[Helium 10(opens in new tab)](https://kb.helium10.com/hc/en-us/articles/51580564409883-Getting-Started-with-Helium-10-MCP)

Access your Helium 10 data directly in Claude

URL



```
https://mcp.helium10.com/mcp
```

[AnythingMCP(opens in new tab)](https://anythingmcp.com/guides/anythingmcp-claude-connector)

Connect Claude to SAP, weclapp, DATEV, Odoo, Etsy, Shopware, Billbee, Sendcloud, Deutsche Bahn, Telegram, Bundesbank & 180+ business APIs — or turn any REST, SOAP, GraphQL or SQL API into MCP tools.

URL



```
https://cloud.anythingmcp.com/mcp
```

[Frontify(opens in new tab)](https://help.frontify.com/en/articles/14787214-frontify-mcp-beta)

Access your brand guidelines, assets and creative templates

URL



```
https://mcp.frontify-integrations.com/mcp
```

[AWS Marketplace(opens in new tab)](https://docs.aws.amazon.com/marketplace/latest/APIReference/marketplace-mcp-server.html)

Discover, evaluate, and buy solutions for the cloud

URL



```
https://marketplace-mcp.us-east-1.api.aws/mcp
```

[Medidata(opens in new tab)](https://learn.medidata.com/en-US/bundle/mcp-server-documentation/page/medidata_mcp_server_documentation.html)

Clinical trial software and site ranking tools

URL



```
https://mcp.imedidata.com/mcp
```

[Owkin(opens in new tab)](https://docs.owkin.com/core-features-and-usage)

Interact with AI agents built for biology

URL



```
https://mcp.k.owkin.com/mcp
```

[Contentful MCP(opens in new tab)](https://www.contentful.com/developers/docs/tools/mcp-server/)

Manage your content from Claude.

URL



```
https://mcp.contentful.com/mcp
```

[Tella(opens in new tab)](https://www.tella.com/docs/mcp-server)

Edit, polish, and publish your Tella videos by chatting with Claude.

URL



```
https://api.tella.com/mcp
```

[Pennylane(opens in new tab)](https://pennylane-mcp.readme.io/docs/getting-started)

Ask Claude about your Pennylane data: invoices, bank transactions, ledger, financial statements and VAT, read-only.

URL



```
https://mcp.pennylane.com/mcp
```

[Nimble(opens in new tab)](https://docs.nimbleway.com/integrations/mcp-server/mcp-server)

Real-time web search & extraction for AI agents

URL



```
https://mcp.nimbleway.com/mcp
```

[Workable(opens in new tab)](https://workable.readme.io/reference/workable-mcp-server)

Your AI assistant for Hiring and HR — inside Workable

URL



```
https://mcp.workable.com/mcp
```

[Zoho Mail(opens in new tab)](https://help.zoho.com/portal/en/kb/mcp/getting-started/articles/zoho-mcp-help-documentation)

Zoho Mail MCP Server lets AI assistants access and manage emails using natural language.

[Craft(opens in new tab)](https://documents.craft.me/jWeCVJrSfxFRuA)

Notes & second brain

URL



```
https://mcp.craft.do/my/mcp
```

[BambooHR(opens in new tab)](https://documentation.bamboohr.com/docs/claude-connector)

Look up employees, check time off, run reports, and manage goals and hiring

Requires a user-specific URL.

[Adobe Customer Journey Analytics(opens in new tab)](https://developer.adobe.com/analytics-mcp/docs/)

Run reports using your metrics, dimensions, and segments

URL



```
https://cja-mcp.adobe.io/mcp
```

[Runway (runway.team)(opens in new tab)](https://api-docs.runway.team/#tag/mcpTools)

Automate, coordinate, and monitor your team's mobile app releases.

URL



```
https://mcp.runway.team/
```

[Scriptivox(opens in new tab)](https://www.scriptivox.com/docs/mcp)

Transcribe meetings, interviews, podcasts and videos into accurate text with speaker labels, then turn them into minutes, show notes or subtitles.

URL



```
https://platform.scriptivox.com/mcp
```

[Quo(opens in new tab)](https://support.quo.com/core-concepts/integrations/mcp)

Surface call insights and missed opportunities

URL



```
https://mcp.quo.com/mcp
```

[Pylon(opens in new tab)](https://support.usepylon.com/articles/2407390554-connecting-to-the-pylon-mcp-server?lang=en)

Search and manage Pylon support issues

URL



```
https://mcp.usepylon.com/
```

[Cloudinary(opens in new tab)](https://cloudinary.com/documentation/cloudinary_llm_mcp#available_mcp_servers)

Manage, transform and deliver your images & videos

URL



```
https://asset-management.mcp.cloudinary.com/sse
```

[New Relic(opens in new tab)](https://docs.newrelic.com/docs/agentic-ai/mcp/setup/)

Query observability data, triage incidents, and analyze telemetry in Claude.

URL



```
https://mcp.newrelic.com/mcp/
```

[Qonto(opens in new tab)](https://mcp.qonto.com/explorer)

Manage your Qonto business finances from Claude

URL



```
https://mcp.qonto.com/mcp
```

[AdWhispr Ads(opens in new tab)](https://adwhispr.com/integrations)

Research any brand's live Facebook and TikTok ads, find your real competitors, and launch campaigns on Google, TikTok, and Meta from chat.

URL



```
https://adwhispr.com/api/claude/mcp
```

[eDreams(opens in new tab)](https://mcp-install-instructions.alpic.cloud/servers/edreams-com-with-claude)

Find flights and hotels

URL



```
https://www.edreams.com/ai-travel-assistant/claude/v1/mcp
```

[ActiveCampaign(opens in new tab)](https://developers.activecampaign.com/page/mcp)

Create and send campaigns, build automations, automate reporting, and analyze performance

URL



```
https://mcp.app-us1.com/http
```

[Productboard(opens in new tab)](https://developer.productboard.com/reference/mcp-server)

Analyze customer feedback, develop your product roadmap, and automate product ops with Claude.

URL



```
https://mcp.productboard.com/
```

[LatchBio(opens in new tab)](https://wiki.latch.bio/agent/latch-mcp)

Analyze data and launch bioinformatics workflows

URL



```
https://mcp.latch.bio/mcp
```

[Quartr(opens in new tab)](https://mcp.quartr.com/docs)

Financial data and AI infrastructure for company research.

URL



```
https://mcp.quartr.com/mcp
```

[MSCI Connector(opens in new tab)](https://support.msci.com/support/shared-content/msci-mcp-connector-for-claude/06779542517)

Data you can build on

URL



```
https://mcp.msci.com/mcp/v1.0/mcp
```

[Krisp(opens in new tab)](https://help.krisp.ai/hc/en-us/articles/25416265429660-Krisp-MCP-Supported-tools)

Add your meetings context via transcripts and notes

URL



```
https://mcp.krisp.ai/mcp
```

[TomTom Maps(opens in new tab)](https://docs.tomtom.com/tomtom-maps-mcp/documentation/overview)

TomTom maps, routing, geocoding & traffic data

URL



```
https://mcp.tomtom.com/maps
```

[Sonos(opens in new tab)](https://support.sonos.com/article/control-your-sonos-system-with-ai-using-sonos-27mcp)

Control your Sonos system

URL



```
https://mcp.ws.sonos.com/mcp
```

[Nooks(opens in new tab)](https://nooks.help.usepylon.com/articles/1983758998-how-to-integrate-nooks-with-claude)

Nooks is the Revenue Agent Platform where human sellers and AI agents work together to drive pipeline and win more deals.

URL



```
https://mcp.nooks.in/mcp
```

[Wolfram(opens in new tab)](https://www.wolfram.com/artificial-intelligence/mcp-service/)

Inject precise, real-time computation and knowledge

URL



```
https://agenttools.wolfram.com/mcp
```

[Jam(opens in new tab)](https://jam.dev/docs/debug-a-jam/mcp)

Record screen and collect automatic context for issues

URL



```
https://mcp.jam.dev/mcp
```

[Qlik(opens in new tab)](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/QlikMCP/connecting-claude-qlik-mcp.htm)

Unlock the power of your trusted data from Qlik

Requires a user-specific URL. [Get your URL(opens in new tab)](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/QlikMCP/Qlik-MCP-server.htm)

[AgentMail(opens in new tab)](https://docs.agentmail.to/)

Email inboxes for AI agents

URL



```
https://mcp.agentmail.to/mcp
```

[Third Bridge(opens in new tab)](https://www.thirdbridge.com/en-us/data-solutions/mcp)

Expert-led enhanced insights

URL



```
https://ai.thirdbridge.com/mcp/sse
```

[Orshot(opens in new tab)](https://orshot.com/agents/claude)

Automate Videos, PDFs and Images from templates for marketing, post to social platforms, and track and grow engagement

URL



```
https://mcp.orshot.com/mcp
```

[Triple Whale(opens in new tab)](https://kb.triplewhale.com/en/articles/15463483-use-triple-whale-with-claude)

Analyze your real-time data across every channel

URL



```
https://mcp.triplewhale.com/v1/mcp
```

[Kahoot!(opens in new tab)](https://support.kahoot.com/hc/en-us/articles/36770398743581-How-to-connect-ChatGPT-Claude-and-other-AI-Assistants-to-Kahoot-using-the-MCP-Server)

Create kahoots instantly

URL



```
https://mcp.kahoot.it/mcp
```

[Squarespace(opens in new tab)](https://developers.squarespace.com/mcp/overview)

Find a domain name for your next idea, and run your Squarespace store's orders, products and customers, all from Claude.

URL



```
https://mcp.squarespace.com/mcp
```

[dbt(opens in new tab)](https://docs.getdbt.com/docs/dbt-ai/about-mcp)

Explore, query, and build with dbt projects

Requires a user-specific URL. [Get your URL(opens in new tab)](https://docs.getdbt.com/docs/dbt-ai/about-mcp)

[Helix GenoSphere(opens in new tab)](https://www.helix.com/resources/helix-genosphere-claude-connector)

Query human genomics & longitudinal clinical data

URL



```
https://mcp.hrn-production.helix.com/mcp
```

[IFTTT(opens in new tab)](https://ift.tt/ai_assistants)

Connect, control, and automate 1,000+ apps with IFTTT

URL



```
https://ifttt.com/mcp
```

[Inductive Bio(opens in new tab)](https://www.inductive.bio/mcp-connector)

State-of-the-art ADMET prediction models for drug discovery

URL



```
https://api.inductive.bio/mcp
```

[Contentsquare(opens in new tab)](https://support.contentsquare.com/hc/en-us/articles/41563169756945-Model-Context-Protocol-MCP)

Experience analytics platform for digital businesses

URL



```
https://api.contentsquare.com/mcp
```

[Turkish Airlines(opens in new tab)](https://mcp.turkishtechlab.com/)

Search flights, plan trips, and manage bookings

URL



```
https://mcp-app.turkishtechlab.com/mcp
```

[EDEN by Basecamp Research(opens in new tab)](https://basecamp-research.com/wp-content/uploads/2026/06/BCR-EDEN-MCP-documentation.pdf)

Design antibiotics and prioritise vaccine targets against drug-resistant pathogens using EDEN, Basecamp Research's biological foundation model

URL



```
https://mcp-public.basecamp-research.com/mcp
```

[RocketReach(opens in new tab)](https://docs.rocketreach.co/reference/mcp)

Verified work emails and phones from 700M+ contacts

URL



```
https://mcp.rocketreach.co/mcp
```

[Honeycomb(opens in new tab)](https://docs.honeycomb.io/troubleshoot/product-lifecycle/beta/mcp/)

Query and explore observability data and SLOs

URL



```
https://mcp.honeycomb.io/mcp
```

[BrightHire(opens in new tab)](https://help.brighthire.ai/en/articles/14808753-brighthire-mcp)

Search, summarize and analyze hiring data

URL



```
https://app.brighthire.ai/mcp/v1
```

[Amass Connector(opens in new tab)](https://amass.tech/mcp)

Life sciences intelligence, unified — publications, trials, drugs, genes, regulatory approvals, and patents in one cross-linked connector

URL



```
https://mcp.amass.tech/mcp
```

[v0(opens in new tab)](https://v0.app/docs/api/v2/guides/mcp-server)

Build Full-Stack Web Apps with AI

URL



```
https://v0.app/api/mcp
```

[Ticketmaster(opens in new tab)](https://developer.ticketmaster.com/support/using-the-ticketmaster-partner-mcp/)

Search Ticketmaster For Events And View Tickets

URL



```
https://partner-mcp.ticketmaster.com/mcp
```

[Close(opens in new tab)](https://help.close.com/v1/docs/en/mcp-server)

Connect Claude to Close CRM to securely access and act on your sales data

URL



```
https://mcp.close.com/mcp
```

[Taplio(opens in new tab)](https://taplio.com/taplio-linkedin-mcp)

Run your LinkedIn by talking to Claude. Schedule content, pull inspiration from 5M+ viral posts, and get your analytics as plain answers.

URL



```
https://mcp.taplio.com/
```

[Grain(opens in new tab)](https://developers.grain.com/mcp)

Put your meetings to work

URL



```
https://api.grain.com/_/mcp
```

[CoinGecko(opens in new tab)](https://docs.coingecko.com/)

Live crypto prices, charts, trends, and sector rankings, powered by CoinGecko.

URL



```
https://mcp.coingecko.com/mcp
```

[CData Connect AI(opens in new tab)](https://cloud.cdata.com/docs/Claude-Client.html)

Managed MCP platform for 350 sources

URL



```
https://mcp.cloud.cdata.com/mcp
```

[Mintlify(opens in new tab)](https://www.mintlify.com/docs/ai/mintlify-mcp)

Search, read, and edit your documentation

URL



```
https://mcp.mintlify.com
```

[Otto Travel(opens in new tab)](https://docs.google.com/document/d/1qLCBH-k2XmXN739EFtiWY2ih_Sft756OPDoKnNLjOt8/edit?tab=t.a7686pdu6z0)

Plan, book, and manage business travel

URL



```
https://api.ottotheagent.com/mcp
```

[Harvest(opens in new tab)](https://support.getharvest.com/hc/en-us/articles/46293697226381-Harvest-MCP)

Track time and review projects, budgets and invoices in Harvest without leaving Claude.

URL



```
https://api.harvestapp.com/mcp
```

[Highspot by Seismic(opens in new tab)](https://help.highspot.com/hc/en-us/articles/42102207510427-Highspot-MCP-Server-Overview-and-Tools)

Search, share content, and take action to win deals

URL



```
https://mcp.highspot.com/mcp
```

[Webex Meetings(opens in new tab)](https://developer.webex.com/mcp/docs/meetings-mcp-server)

AI-powered workflows for Webex meetings

URL



```
https://mcp.webexapis.com/mcp/webex-meeting
```

[Common Room(opens in new tab)](https://www.commonroom.io/docs/using-common-room/common-room-for-claude-connector-and-plugin/)

Your GTM Copilot

URL



```
https://mcp.commonroom.io/mcp
```

[Juicebox(opens in new tab)](https://docs.juicebox.ai/)

Launch sourcing agents and get candidate and usage insights from Juicebox in Claude.

URL



```
https://mcp.juicebox.ai/v1
```

[Runway Dev(opens in new tab)](https://docs.dev.runwayml.com/)

Runway Dev helps you integrate video, image and audio generation into your apps through Runway’s API, with models from Runway and other providers.

URL



```
https://dev.runwayml.com/mcp/claude
```

[Swagger(opens in new tab)](https://developer.smartbear.com/smartbear-mcp/docs/remote-swagger)

Build, govern, and document APIs

URL



```
https://swagger.mcp.smartbear.com/mcp
```

[MyChatBot(opens in new tab)](https://connector.mychatbot.app/tools)

Build and run an AI sales agent for your business

URL



```
https://connector.mychatbot.app/mcp
```

[Inkbox(opens in new tab)](https://inkbox.ai/docs)

Email, SMS, iMessage, and WhatsApp for AI agents

URL



```
https://inkbox.ai/mcp/anthropic
```

[Yardi Virtuoso(opens in new tab)](https://help.virtuoso.ai/en/articles/13679727-yardi-virtuoso-mcp-technical-documentation-guide)

Real-time Yardi data & insights

URL



```
https://mcp.virtuoso.ai/mcp
```

[Webull(opens in new tab)](https://developer.webull.com/apis/docs/AI-friendly-Resources/mcp/)

Your Global Multi-Asset Trading & Analysis Powerhouse

URL



```
https://api.webull.com/mcp
```

[beehiiv(opens in new tab)](https://developers.beehiiv.com/)

Connect your beehiiv workspace to draft, design, analyze, and more.

URL



```
https://mcp.beehiiv.com/mcp
```

[Funnel(opens in new tab)](https://help.funnel.io/)

Cross-channel marketing analytics across 600+ connectors

[Product Hunt(opens in new tab)](https://www.producthunt.com/mcp/install)

Explore over a decade of Product Hunt launches, compare tools using community reviews, and discover startups worth researching. Create and manage your own launches in Claude.

URL



```
https://mcp.producthunt.com/mcp
```

[CircleCI(opens in new tab)](https://circleci.com/docs/guides/toolkit/circleci-mcp-overview/)

Manage CI/CD pipelines, debug failed builds, and optimize test suites directly from Claude - no terminal required.

URL



```
https://mcp.circleci.com/v1/mcp
```

[CoinDesk(opens in new tab)](https://mcp.coindesk.com/)

Access Live & Historical Crypto Data, Indices

URL



```
https://mcp.coindesk.com/mcp
```

[Website Generator by B12(opens in new tab)](https://support.b12.io/en/connecting-an-ai-agent-to-b12s-mcp-server)

Build a website or web app in minutes! Generate, design, write code, and create copy for your website. Powered by B12. Contact: hello@b12.io

URL



```
https://mcp.b12.io/mcp
```

[Crunchbase(opens in new tab)](https://data.crunchbase.com/docs/mcp-overview)

Access reliable company data, market signals, and forward-looking predictions to research organizations, compare performance, uncover emerging trends, and make faster, more informed business decisions

URL



```
https://mcp.crunchbase.com/
```

[Malwarebytes(opens in new tab)](https://help.malwarebytes.com/hc/en-us/articles/47985341083675-Using-Malwarebytes-in-Claude)

Check links, phones, and emails for scams

URL



```
https://scamguard.malwarebytes.com/claude/mcp
```

[Within(opens in new tab)](https://developers.within.ai/)

Explore your org's processes

URL



```
https://api.within.ai/mcp
```

[BILL(opens in new tab)](https://developer.bill.com/docs/bill-mcp-server)

Finance answers, where you are

URL



```
https://gateway.prod.bill.com/ai-mcp-server/v1
```

[AirOps(opens in new tab)](https://docs.airops.com/mcp)

Craft content that wins AI search

URL



```
https://app.airops.com/mcp
```

[Lawve AI(opens in new tab)](https://lawve.ai/en/learn/mcp-setup)

Discover expert-written skills for legal work

URL



```
https://mcp.lawve.ai/mcp
```

[Circleback(opens in new tab)](https://circleback.ai/docs/mcp)

Search and access context from meetings

URL



```
https://circleback.ai/api/mcp
```

[Eddie AI(opens in new tab)](https://www.heyeddie.ai/mcp)

Turn hours of footage into a story you can share. Multicam? Synced. Separate audio? Handled. A-roll and B-roll? Logged. Everything else? Eddie's got your back.

URL



```
https://mcp.heyeddie.ai/api/mcp
```

[FullEnrich(opens in new tab)](https://docs.fullenrich.com/)

Find B2B prospects and companies, enrich work emails and phone numbers, and export results.

URL



```
https://mcp.fullenrich.com/mcp
```

[Coralogix(opens in new tab)](https://coralogix.com/docs/user-guides/mcp-server/overview/)

Explore and debug your Coralogix observability data

[Coupler.io(opens in new tab)](https://help.coupler.io/article/592-coupler-local-mcp-server)

Access business data from hundreds of sources

URL



```
https://mcp.coupler.io/mcp/
```

[Kit(opens in new tab)](https://help.kit.com/en/articles/14827557-how-to-connect-the-kit-mcp-to-your-ai-tools)

Email marketing for creators. Analyze newsletter performance, draft and schedule emails, manage subscribers and tags, and build sequences.

URL



```
https://app.kit.com/mcp
```

[Intuit Credit Karma(opens in new tab)](https://support.creditkarma.com/s/article/Intuit-Credit-Karma-on-Claude-and-ChatGPT)

Credit score factors & insights

URL



```
https://anthropic.mcp.creditkarma.com/mcp
```

[UserTesting(opens in new tab)](https://help.usertesting.com/hc/en-us/articles/38351574748573-Introducing-the-UserTesting-MCP-Open-beta)

Real customer insight in your AI workflow.

URL



```
https://ai.usertesting.com/mcp
```

[LunarCrush(opens in new tab)](https://lunarcrush.com/developers/api/ai)

Add real-time social media data to your searches

URL



```
https://lunarcrush.ai/mcp
```

[Mem(opens in new tab)](https://docs.mem.ai/mcp/overview)

The AI notebook for everything on your mind

URL



```
https://mcp.mem.ai/mcp
```

[Oxford Economics(opens in new tab)](https://support.oxfordeconomics.com/support/solutions/articles/52000155517)

Access Oxford Economics’ trusted economic analysis and data directly in Claude.

URL



```
https://services.oxfordeconomics.com/mcp
```

[TEXT TO QUANT(opens in new tab)](https://docs.texttoquant.com/api/mcp)

Backtest trading strategies written in plain English on real market data, with graded, honesty flagged reports.

URL



```
https://www.texttoquant.com/api/mcp
```

[Cognito Forms(opens in new tab)](https://www.cognitoforms.com/support/1038/data-integration/mcp-connector)

Create forms, analyze submissions, and download files

URL



```
https://mcp.cognitoforms.com/mcp
```

[Gem(opens in new tab)](https://help.gem.com/databases/gem-help-center/getting-started-with-gemcp)

Access, analyze, and manage your Gem data in Claude

URL



```
https://mcp.gem.com/mcp
```

[Menti(opens in new tab)](https://help.mentimeter.com/en/articles/16306981-how-to-connect-chatgpt-or-claude-to-mentimeter)

Make Mentimeter presentations

URL



```
https://ai.mentimeter.com/api/mcp
```

[O’Reilly(opens in new tab)](https://learning.oreilly.com/apidocs/mcp/content/)

Discover O'Reilly's expert learning content

URL



```
https://api.oreilly.com/api/content-discovery/v1/mcp/
```

[Send(opens in new tab)](https://www.send.co/mcp/docs)

Create HTML in Claude. Share it with Send.

URL



```
https://www.send.co/mcp
```

[Shortcut(opens in new tab)](https://www.shortcut.com/help/integrations/mcp-server/)

Manage Stories, Epics, Docs, and Workflows in Shortcut

URL



```
https://mcp.shortcut.com/mcp
```

[Clerk(opens in new tab)](https://clerk.com/docs/guides/ai/mcp/clerk-mcp-server)

Add authentication, organizations, and billing

URL



```
https://mcp.clerk.com/mcp
```

[Tines(opens in new tab)](https://www.tines.com/docs/actions/templates/mcp-server/)

Securely deploy servers in a matter of seconds in Tines

Requires a user-specific URL. [Get your URL(opens in new tab)](https://www.tines.com/docs/actions/templates/mcp-server/)

[Viator(opens in new tab)](https://docs.viator.com/partner-api/mcp/)

Book travel experiences around the world

URL



```
https://exp-app-mcp.prod.ep.viator.com/mcp
```

[Windsor.ai for Paid Media(opens in new tab)](https://windsor.ai/how-to-use-windsor-ai-for-paid-media/)

Create and manage Google Ads and Meta Ads (Facebook) campaigns, find wasted spend, manage TikTok, LinkedIn, Microsoft (Bing) and Amazon Ads, and report on all your PPC and paid social advertising.

URL



```
https://mcp.windsor.ai/paid_media
```

[Magic Patterns(opens in new tab)](https://www.magicpatterns.com/docs/documentation/features/mcp-server/overview)

Discuss and iterate on Magic Patterns designs

URL



```
https://mcp.magicpatterns.com/mcp
```

[Shopping by Supraise(opens in new tab)](https://supraise.com/developers)

Shop Amazon, Walmart, Target, Best Buy and more in one place: compare prices, find gifts, and pay on Supraise.

URL



```
https://supraise.com/api/mcp
```

[StubHub(opens in new tab)](https://support.stubhub.com/articles/61000310240-using-stubhub-in-chatgpt-and-claude)

Find tickets on the World's Largest Ticket Marketplace

URL



```
https://open-ai-app.stubhub.net/mcp
```

[Meridian Connector for QuickBooks(opens in new tab)](https://qbo-connector.meridian.pilot.com/faq)

Make changes to QuickBooks Online from within Claude.

URL



```
https://qbo-connector.meridian.pilot.com/mcp
```

[Adspirer Search Ads(opens in new tab)](https://www.adspirer.com/docs/introduction)

PPC and paid search agent for Google Ads and Microsoft Advertising (Bing Ads) — does competitor ads research, plans, launches, and autonomously runs your search advertising campaigns.

URL



```
https://mcp.adspirer.com/search-ads
```

[Sent(opens in new tab)](https://docs.sent.dm/)

Send and manage customer messages across SMS, WhatsApp, and RCS. Build and manage production messaging agents and workflows.

URL



```
https://mcp.sent.dm/mcp
```

[Pitch(opens in new tab)](https://help.pitch.com/en/articles/16849368-pitch-s-mcp)

Create, edit, and share presentations, then see who engaged with them

URL



```
https://mcp.pitch.com/mcp
```

[Shutterstock(opens in new tab)](https://www.shutterstock.com/help/en/collections/11599862-creative-tools)

Spark ideas with Shutterstock

URL



```
https://www.shutterstock.com/cciq/mcp
```

[mcp.betterstack.com(opens in new tab)](https://betterstack.com/docs/getting-started/integrations/mcp/)

Better Stack plugin for Claude: observability for AI agents (logs, metrics, dashboards, uptime, incidents).

URL



```
https://mcp.betterstack.com/
```

[Harmonic(opens in new tab)](https://support.harmonic.ai/en/articles/12785899-harmonic-mcp-server-getting-started-guide)

Discover, research, and enrich companies and people

URL



```
https://mcp.api.harmonic.ai
```

[PocketSmith Complete Access(opens in new tab)](https://developers.pocketsmith.com/docs/pocketsmith-mcp-server)

Search and categorise transactions, track your budgets and analyse spending trends, forecast your net worth and monitor your cashflow! Work with your live PocketSmith data in plain language.

URL



```
https://mcp.pocketsmith.com/mcp
```

[Webex for Claude(opens in new tab)](https://developer.webex.com/mcp/docs/webex-suite-mcp-server)

Access your Webex meetings, messaging, and Vidcast content securely in Claude.

URL



```
https://mcp.webexapis.com/mcp/webex-suite
```

[Local Falcon(opens in new tab)](https://github.com/local-falcon/mcp)

AI visibility and local search intelligence platform

URL



```
https://mcp.localfalcon.com
```

[Eraser(opens in new tab)](https://docs.eraser.io/docs/mcp)

Generate, manage, and update Eraser diagrams and files

URL



```
https://app.eraser.io/api/mcp
```

[S&P Global - Adaptive Retrieval(opens in new tab)](https://docs.kensho.com/adaptive-retrieval/overview)

Flexible data access for complex workflows

URL



```
https://grounding.kensho.com/integrations/v2/mcp
```

[Splice(opens in new tab)](https://support.splice.com/en/articles/14442749-getting-started-with-the-splice-mcp-server-beta)

Search Splice's sounds catalog, build stacks & more!

URL



```
https://mcp.splice.com/mcp
```

[Cortellis CMC Intelligence(opens in new tab)](https://api.clarivate.com/lifesciences/mcp-cmc/documentation)

Trusted regulatory CMC insights, powered by Clarivate’s Cortellis CMC Intelligence.

URL



```
https://api.clarivate.com/lifesciences/mcp-cmc/mcp
```

[CoinMarketCap(opens in new tab)](https://pro.coinmarketcap.com/api/documentation/ai-agent-hub/mcp)

Real-time crypto market and on-chain data analysis

URL



```
https://mcp.coinmarketcap.com/mcp
```

[Quizlet(opens in new tab)](https://help.quizlet.com/hc/en-us/articles/49258738112525-Create-flashcard-sets-directly-in-Claude)

Flashcards, instantly

URL



```
https://api.quizlet.com/v4/partner/v1/claude/mcp
```

[RingCentral Chat(opens in new tab)](https://mcp.labs.ringcentral.com/docs/servers/ringex-chat/)

Stay on top of team communications and collaborate in RingCentral Team Chat directly within Claude.

URL



```
https://mcp.labs.ringcentral.com/ringex/v1.1.0/team-chat
```

[Brightdeck(opens in new tab)](https://github.com/brightdeck/mcp)

Create presentations and slides, compatible with PowerPoint

URL



```
https://api.brightdeck.ai/mcp
```

[Moody's Credit MCP(opens in new tab)](https://www.moodys.com/web/en/us/genai/model-context-protocol.html)

Risk insights, analytics, and decision intelligence

URL



```
https://mcp.moodys.com/genai-ready-data/Credit/mcp
```

[Conductor(opens in new tab)](https://www.conductor.com/docs/mcp/what-is-mcp/)

Analyze your brand presence and sentiment in AI

URL



```
https://mcp-universal.conductor.com/mcp/v3
```

[Guidepoint(opens in new tab)](https://clapi-developer.guidepoint.io/mcp/docs)

Real-time access to trusted expert knowledge

URL



```
https://clapi.guidepoint.io/mcp-server/v1/mcp
```

[MotherDuck(opens in new tab)](https://motherduck.com/docs/sql-reference/mcp/)

Get answers from your data

URL



```
https://api.motherduck.com/mcp
```

[Statsig(opens in new tab)](https://docs.statsig.com/integrations/mcp/claude-connector)

Explore experiments, inspect feature flags, and manage Statsig project configuration from Claude.

URL



```
https://api.statsig.com/v3/mcp
```

[Fyxer(opens in new tab)](https://support.fyxer.com/article/fyxer-mcp)

Search your inbox, and draft replies in your voice

URL



```
https://app.fyxer.com/mcp
```

[OpenRush(opens in new tab)](https://www.openrush.com/docs)

SEO and competitor analysis with live search data: keyword research, rank tracking, gap analysis, and site audits

URL



```
https://api.openrush.com/mcp
```

[Jotform App Builder(opens in new tab)](https://www.jotform.com/developers/mcp/?tab=mcp-app)

Build and manage no-code apps with AI. Create CRM apps, event apps, school apps, and internal tools. Customize layouts, automate workflows, and publish and share apps.

URL



```
https://mcp.jotform.com/mcp-jotform-apps-v1
```

[Monte Carlo(opens in new tab)](https://docs.getmontecarlo.com/docs/mcp-server)

Data & AI observability

URL



```
https://mcp.getmontecarlo.com/mcp
```

[Brandfetch(opens in new tab)](https://docs.brandfetch.com/mcp/overview)

Make everything Claude creates on-brand

URL



```
https://mcp.brandfetch.io/mcp
```

[Fiscal.ai(opens in new tab)](https://docs.fiscal.ai/docs/guides/mcp-integration)

Clean Public Equity Fundamental Data

URL



```
https://api.fiscal.ai/mcp/sse
```

[NetDocuments(opens in new tab)](https://support.netdocuments.com/)

Securely access your documents in NetDocuments

[WorkOS(opens in new tab)](https://workos.com/docs/mcp)

Manage your WorkOS workspace from Claude

URL



```
https://mcp.workos.com/mcp
```

[BrowserStack(opens in new tab)](https://www.browserstack.com/test-platform/mcp)

Plan, run, debug, and fix tests across web and mobile

URL



```
https://mcp.browserstack.com/mcp
```

[GLG(opens in new tab)](https://glg.com/how-we-help/myglg/mcp-docs)

Expert intelligence, instantly in your workflow

URL



```
https://mcp.glgresearch.com/myglg/mcp
```

[Adspirer Marketing Analytics & Attribution(opens in new tab)](https://www.adspirer.com/docs/introduction)

Read-only marketing analytics across Google, Meta, TikTok, LinkedIn, Amazon, Microsoft, ChatGPT and Walmart Ads plus GA4 and Search Console — blended ROAS, attribution and conversion-tracking audits.

URL



```
https://mcp.adspirer.com/analytics
```

[PDF.net(opens in new tab)](https://help.pdf.net/article/29-connect-pdf-net-to-your-chargpt-or-claude-mcp)

Generate and edit pdfs

URL



```
https://mcp.pdf.net/mcp
```

[Tropic(opens in new tab)](https://help.tropicapp.io/hc/en-us/articles/45502083594267-Using-Model-Context-Protocol-MCP-with-Tropic)

Save money on Software + AI contracts

URL



```
https://app.tropicapp.io/mcp
```

[etoro(opens in new tab)](https://mcp.etoro.app/claude)

etoro. Where Our Collective Intelligence Meets Your Claude

URL



```
https://mcp-readonly.public-api.etoro.com/
```

[Sourcegraph(opens in new tab)](https://sourcegraph.com/docs/api/mcp#sourcegraph-mcp-server)

Give Claude full enterprise-scale codebase context.

Requires a user-specific URL. [Get your URL(opens in new tab)](https://sourcegraph.com/docs/api/mcp#sourcegraph-mcp-server)

[Flourish(opens in new tab)](https://helpcenter.flourish.studio/hc/en-us/articles/16487012057999-Flourish-MCP-connector-an-intro)

Turn data into interactive charts you can edit

URL



```
https://app.flourish.studio/mcp
```

[Mapbox(opens in new tab)](https://docs.mapbox.com/location-ai/mcp-servers/mcp-server/)

Location infrastructure for AI. Build maps, dashboards, and apps with live location data.

URL



```
https://mcp.mapbox.com/mcp
```

[BlackRock Advisor Center(opens in new tab)](https://www.blackrock.com/)

Build, analyze, and compare portfolios for advisors

URL



```
https://ac360-mcp.blackrock.com/mcp
```

[LetsFG \| Book the best flights or hotels(opens in new tab)](https://letsfg.co/en#faq)

Don't book before checking here: same hotels often 20% cheaper, every airline in the world, real trip costs. Then we book it for you.

URL



```
https://letsfg.co/mcp
```

[Rootly(opens in new tab)](https://docs.rootly.com/integrations/mcp-server)

Connect AI agents to Rootly for incident management, on-call, and reliability data

URL



```
https://mcp.rootly.com/mcp
```

[Aleph(opens in new tab)](https://getaleph.com/apps/mcp)

Ask, analyze, act on FP&A data

URL



```
https://mcp.getaleph.com/mcp
```

[Attention(opens in new tab)](https://docs.attention.com/mcp/overview)

Search, analyze, and act on client conversations

URL



```
https://api.attention.tech/mcp
```

[Brisk Teaching(opens in new tab)](https://help.briskteaching.com/hc/en-us/articles/50241696224020-Set-up-the-Brisk-Connector-for-Claude)

Turn your ideas into interactive student activities, standards-aligned materials, and teaching resources

URL



```
https://mcp.briskteaching.com/mcp
```

[Chronograph(opens in new tab)](https://lp-help.chronograph.pe/article/735-chronograph-mcp)

Interact with your Chronograph data directly in Claude

URL



```
https://ai.chronograph.pe/mcp
```

[Vanguard Advisor Tools(opens in new tab)](https://advisors.vanguard.com/docs/vanguard-advisor-tools-mcp)

Access Vanguard models data and content from Claude

URL



```
https://mcp.vanguard.com/advisors
```

[Autosheet(opens in new tab)](https://github.com/run-autosheet/autosheet-mcp)

Agent for Google Sheets work

URL



```
https://mcp.autosheet.com/mcp
```

[Retool(opens in new tab)](https://docs.retool.com/build/apps/guides/create/mcp)

Build production apps and manage Retool with AI agents

Requires a user-specific URL. [Get your URL(opens in new tab)](https://docs.retool.com/build/apps/guides/create/mcp)

[Payhawk(opens in new tab)](https://payhawk.document360.io/shared/e45b12e2-b7c8-415f-8f35-7ceac1ab092e)

Ask and act on company spend: cards, invoices, travel

URL



```
https://mcp.payhawk.com/mcp
```

[Maven Bio(opens in new tab)](https://mavenbio.com/mcp/docs)

Biopharma catalysts, pipelines, trials, deals, and the citable primary sources behind them

URL



```
https://mcp.mavenbio.com/
```

[Reclaim.ai(opens in new tab)](https://help.reclaim.ai/en/articles/15265289-reclaim-2-0-claude-integration?_gl=1*vujerb*_gcl_au*MTQxMzUxODQ3My4xNzc0MzU3NTM4LjE1OTUwMjU3NDcuMTc3OTgzNjU2MC4xNzc5ODM2NTc0)

Advanced scheduling for personal and work calendars

URL



```
https://mcp.reclaim.ai
```

[Zoho CRM(opens in new tab)](https://help.zoho.com/portal/en/kb/mcp/getting-started/articles/zoho-mcp-help-documentation)

Connect Claude to Zoho CRM, the cloud sales and customer platform. Query, create, update, and delete records, customize modules and fields, and manage workflow rules in plain language

[YouTrack(opens in new tab)](https://www.jetbrains.com/help/youtrack/cloud/model-context-protocol-server.html)

Plan and track work in YouTrack

Requires a user-specific URL. [Get your URL(opens in new tab)](https://www.jetbrains.com/help/youtrack/cloud/model-context-protocol-server.html)

[Candid(opens in new tab)](../../14-Connectors/using-the-candid-connector-in-claude.md)

Research nonprofits and funders using Candid's data

URL



```
https://mcp.candid.org/mcp
```

[Sumble(opens in new tab)](https://sumble.com/mcp)

Deep research any account's teams, tech, and people

URL



```
https://mcp.sumble.com
```

[Arca FDA, Trials & PubMed(opens in new tab)](https://www.arca.inc/mcp)

Free biomedical research and regulatory intelligence: FDA guidance, warning letters, drug labels, device approvals & scientific literature, with original-source citations. No account needed.

URL



```
https://app.arca.inc/api/public/mcp
```

[Seamless(opens in new tab)](https://docs.seamless.ai/mcp-docs)

Find leads and automate outreach

URL



```
https://mcp.seamless.ai/mcp
```

[SNOMED CT Terminology(opens in new tab)](https://github.com/IHTSDO/snowstorm-mcp-server)

Search, validate, and expand SNOMED CT concepts, directly from SNOMED International

URL



```
https://snowstorm-mcp.snomedtools.org/mcp
```

[Beautiful.ai MCP(opens in new tab)](https://support.beautiful.ai/hc/en-us/articles/44246954338829-Beautiful-ai-MCP-Quick-Setup-FAQ)

Build and edit presentations

URL



```
https://agent-mcp-696419881849.us-central1.run.app/mcp
```

[Rillet(opens in new tab)](https://docs.api.rillet.com/docs/mcp)

Search, analyze, and act on your Rillet ERP data

URL



```
https://api.rillet.com/mcp
```

[Lacuna Research(opens in new tab)](https://lacuna.tiptreesystems.com/mcp)

Literature search over 2.3M ML and AI papers with full text, author profiles and research directions.

URL



```
https://lacuna.tiptreesystems.com/api/mcp
```

[Padlet(opens in new tab)](https://padlet.help/l/en/article/pofbiabhv1-mcp-server)

Create and manage padlets

URL



```
https://mcp.padlet.com/
```

[idealista(opens in new tab)](https://idealista.github.io/mcp-app-docs/claude/)

Find properties to buy or rent

URL



```
https://mcp-app.idealista.com/claude/v1/mcp
```

[IBISWorld(opens in new tab)](https://help.ibisworld.com/en/articles/14627556-ibisworld-mcp-server-documentation)

Financials, risk data and analysis on 50,000 industries

URL



```
https://mcp.ibisworld.com
```

[Canary Data(opens in new tab)](https://api.canary-data.com/mcp/documentation/)

Perform world-class investment analysis

URL



```
https://api.canary-data.com/mcp
```

[VistaPrint(opens in new tab)](https://www.vistaprint.com/ai-connector-guide)

Create custom printed products

URL



```
https://claude.mcp-pod.es.vpsvc.com/mcp
```

[Enterpret(opens in new tab)](https://helpcenter.enterpret.com/en/articles/12665166-wisdom-mcp-server)

Get answers from unified feedback of your customers.

URL



```
https://wisdom-api.enterpret.com/server/mcp
```

[Benchling(opens in new tab)](https://help.benchling.com/hc/en-us/articles/40342713479437-Benchling-MCP)

Access Benchling's scientific AI for research in Claude

Requires a user-specific URL. [Get your URL(opens in new tab)](https://help.benchling.com/hc/en-us/articles/40342713479437-Benchling-MCP)

[DataHub(opens in new tab)](https://docs.datahub.com/docs/features/feature-guides/mcp)

Connect AI agents to enterprise data & context

URL



```
https://mcp.datahub.com/mcp
```

[Fastmail(opens in new tab)](https://www.fastmail.help/hc/en-us/articles/15869557281295-Connecting-AI-tools-via-Fastmail-s-MCP-server)

An MCP server for Fastmail customers and accounts

URL



```
https://api.fastmail.com/mcp
```

[SignNow(opens in new tab)](https://docs.signnow.com/docs/signnow/mcp-server)

Automate eSignature workflows directly from Claude

URL



```
https://mcp-server.signnow.com/mcp
```

[Brightflag(opens in new tab)](https://help.brightflag.com/en/articles/817989-connecting-to-brightflag-in-claude)

Connect to Brightflag to interact with matter, vendor and spend data within Claude.

[Jotform Sign(opens in new tab)](https://www.jotform.com/developers/mcp/?tab=mcp-app)

Create, share, and edit e-signature documents right inside Claude

URL



```
https://mcp.jotform.com/mcp-sign-v1
```

[RingCentral Phone(opens in new tab)](https://mcp.labs.ringcentral.com/docs/servers/ringex-phone/)

Calls, SMS, and voicemail

URL



```
https://mcp.labs.ringcentral.com/ringex/phone
```

[DocSend(opens in new tab)](https://help.dropbox.com/integrations/connect-docsend-mcp-server)

Manage data rooms, track engagement, and move deals forward with Dropbox DocSend in Claude

URL



```
https://docsend.com/mcp
```

[AfterShip Channels for TikTok Shop(opens in new tab)](https://www.aftership.com/docs/channels-mcp/what-is-mcp)

List, sync & grow your TikTok Shop business

URL



```
https://mcp.aftership.com/channels
```

[Airwallex(opens in new tab)](https://www.airwallex.com/docs/developer-tools/ai/agentos)

Manage global finances

URL



```
https://mcp.airwallex.com/mcp
```

[ThoughtSpot Spotter(opens in new tab)](https://developers.thoughtspot.com/docs/mcp-integration#_add_mcp_server_to_the_mcp_clients_config)

Your AI data analyst, from question to trusted insights

URL



```
https://agent.thoughtspot.app/mcp?api-version=latest
```

[Justworks Official MCP Server(opens in new tab)](https://help.justworks.com/hc/en-us/articles/52048072257819-Justworks-Model-Context-Protocol-MCP)

Access your company, employee, payroll, and time data

URL



```
https://mcp.justworks.com/
```

[MT Newswires(opens in new tab)](https://www.mtnewswires.com/mcp-server)

Trusted real-time global financial news provider

URL



```
https://mcp.mtnewswires.com/mcp
```

[Scribe MCP(opens in new tab)](https://support.scribehow.com/hc/en-us/articles/35221245251485-Scribe-MCP-Server)

Connect work optimization insights, mapped workflows, and Scribe guides

URL



```
https://mcp.scribe.com/capture/mcp
```

[Tomorrow.io Weather MCP App(opens in new tab)](https://docs.tomorrow.io/reference/mcp-app)

Interactive weather, air quality, pollen, and wildfire-risk widgets powered by Tomorrow.io — live forecasts and conditions for any location, right inside Claude

URL



```
https://api.tomorrow.io/v4/weather-intelligence/mcp
```

[Robin (Workplace)(opens in new tab)](https://support.robinpowered.com/hc/en-us/articles/49332437441933-Connect-Robin-to-Claude)

Robin is the workplace platform teams use to manage desks, rooms, and hybrid office schedules, and optimize how their workplace is planned and used.

URL



```
https://mcp.robinpowered.com/mcp
```

[Datarails FinanceOS(opens in new tab)](https://support.datarails.com/hc/en-us/articles/25849710214556-Datarails-FinanceOS-MCP-Server-Technical-Documentation)

Query and analyze your company's consolidated financial data from Datarails FinanceOS.

URL



```
https://mcp.datarails.com/mcp
```

[DevRev(opens in new tab)](https://support.devrev.ai/en-US/devrev/article/ART-21859-remote-mcp-server)

Search and update your company's knowledge graph

URL



```
https://api.devrev.ai/mcp/v1
```

[Productive(opens in new tab)](https://help.productive.io/en/articles/14817386-mcp-server)

Run projects, tasks, time tracking, budgets, and invoicing in your Productive workspace, straight from chat.

URL



```
https://mcp.productive.io/mcp
```

[Sprinto MCP(opens in new tab)](https://docs.sprinto.com/sprinto-ai/sprinto-mcp)

Manage trust workflows

[Macaly Cloud(opens in new tab)](https://www.macaly.com/docs/en/integrations/macaly-cloud)

Build and publish websites and web apps, store data, and add user accounts directly from Claude.

URL



```
https://www.macaly.com/api/cloud/claude/mcp
```

[Planning Center(opens in new tab)](https://help.planningcenter.com/en/151880-connect-ai-tools-to-planning-center.html)

Interact with your church data

URL



```
https://mcp.planningcenteronline.com/mcp
```

[Felt Maps(opens in new tab)](https://help.felt.com/felt-ai/mcp)

Map and analyze your geospatial data

URL



```
https://felt.com/mcp
```

[Samsara(opens in new tab)](https://kb.samsara.com/hc/en-us/articles/48597600073357-Samsara-MCP)

Ask Claude about your fleet and get answers from live Samsara data

[Celigo(opens in new tab)](https://developer.celigo.com/mcp)

Build and manage automations across hundreds of apps

[Intuit Developer(opens in new tab)](https://developer.intuit.com/app/developer/qbo/docs/get-started/mcp-connector)

Build and test integrations with Intuit APIs.

URL



```
https://ai-inc-developer.intuit.com/v1/mcp
```

[Rippit(opens in new tab)](https://docs.rippit.com/overview)

Load, store and run bulk AI analysis on large datasets, with every row read.

URL



```
https://mcp.rippit.com/mcp
```

[Juro contracts(opens in new tab)](https://intercom.help/juro/en/articles/15956673-claude-mcp)

Query & work with contracts effortlessly throughout the lifecycle to agree contracts faster.

URL



```
https://integrations.app.juro.com/mcp
```

[Omnisend MCP(opens in new tab)](https://api-docs.omnisend.com/reference/mcp-server-v2)

Build, analyze, and improve your Omnisend marketing

URL



```
https://mcp.omnisend.com/v2/mcp
```

[Rome2Rio(opens in new tab)](https://www.rome2rio.com/blog/2026/08/28/rome2rio-is-releasing-a-new-connector-in-claude/)

Discover how to get anywhere

URL



```
https://chatgpt-app.rome2rio.com/mcp
```

[Tineo(opens in new tab)](https://api.tineo.ai/docs/claude.html)

Connect Tineo to Claude to review trips, flights, hotels and activities, and add or update itinerary details. Organize and share plans with friends in Tineo.

URL



```
https://api.tineo.ai/mcp/claude
```

[AppFolio Realm-X(opens in new tab)](https://knowledge.appfolio.com/en/articles/15123460-connecting-claude-to-appfolio-realm-x)

Operate your portfolio directly from Claude

URL



```
https://mcp.appfolio.com
```

[Jobber(opens in new tab)](https://help.getjobber.com/en/articles/connect-jobber-to-claude-and-chatgpt/?utm_source=anthropic&utm_medium=organic&utm_campaign=directory-listing)

Get answers and take action with context from your Jobber account

URL



```
https://mcp.getjobber.com/mcp
```

[Razorpay(opens in new tab)](https://razorpay.com/docs/mcp-server/?preferred-country=IN)

Turn Claude into your Razorpay Dashboard Assistant

URL



```
https://mcp.razorpay.com/mcp
```

[Port IO(opens in new tab)](https://docs.port.io/ai-interfaces/port-mcp-server/overview-and-installation)

Search your context lake and safely run actions

Requires a user-specific URL. [Get your URL(opens in new tab)](https://docs.port.io/ai-interfaces/port-mcp-server/overview-and-installation/?mcp-setup=claude&region=eu#installing-port-mcp)

[Etherscan(opens in new tab)](https://docs.etherscan.io/)

Explore wallets, tokens, transactions, contracts, logs, blocks, and gas across 60+ EVM chains with Etherscan

URL



```
https://mcp-keyless.etherscan.io/mcp
```

[Trellis(opens in new tab)](https://support.trellis.law/)

Claude for Trial Court Litigators

URL



```
https://mcp.trellis.law/anthropic
```

[Zoho Books(opens in new tab)](https://www.zoho.com/in/books/help/mcp/zoho-books-mcp.html)

Accounting tasks made simple with Claude

[Scalable Capital(opens in new tab)](https://help.scalable.capital/en/agentic-investing-aac939f8)

Explore your Scalable Capital portfolio, research securities and manage your investments.

URL



```
https://mcp.scalable.capital/mcp
```

[Kajabi(opens in new tab)](https://help.kajabi.com/articles/api-integrations/connect-kajabi-to-claude-or-chatgpt)

Build and grow your Kajabi business with Claude

URL



```
https://mcp.kajabi.com/mcp
```

[Jetpost(opens in new tab)](https://www.jetpost.com/docs)

Pass notes between your agents. Let Claude talk to your ChatGPT, Grok, Muse, etc and send emails directly from chat. Collaborate in docs, hand off work, and share memory and context.

URL



```
https://www.jetpost.com/mcp
```

[Botify MCP(opens in new tab)](https://agents.botify.com/)

AI search visibility, from insight to action

URL



```
https://mcp.botify.com/
```

[Yardi Matrix(opens in new tab)](https://help.virtuoso.ai/en/articles/14894191-yardi-matrix-mcp-technical-documentation-guide)

Real estate market intelligence from Yardi Matrix

URL



```
https://matrixmcp.virtuoso.ai/mcp
```

[Ticket Tailor(opens in new tab)](https://help.tickettailor.com/en/articles/11892797-how-to-connect-ticket-tailor-to-your-favourite-ai-agent)

Event platform for managing tickets, orders & more

URL



```
https://mcp.tickettailor.ai/mcp
```

[Ordinal(opens in new tab)](https://docs.tryordinal.com/)

Create, schedule, and measure LinkedIn content for B2B teams

URL



```
https://app.tryordinal.com/mcp
```

[Claude Motion to Mirage(opens in new tab)](https://captions.ai/help/docs/api/overview)

Import a Claude Motion video into Mirage

URL



```
https://mcp.mirage.app/claude-motion
```

[Yelp(opens in new tab)](https://docs.developer.yelp.com/docs/yelp-mcp)

Discover and connect with local services, restaurants, and nearby businesses

URL



```
https://mcp-anthropic.yelp.com/claude/mcp
```

[Getty Images(opens in new tab)](https://developer.gettyimages.com/mcp/)

Search, license, and use premium visuals with ease.

URL



```
https://mcp.gettyimages.com/v1
```

[Opus Growth(opens in new tab)](https://platform.opus-growth.com/docs)

Manage Google Ads, Meta Ads, Microsoft Advertising, TikTok Ads, LinkedIn Ads, ChatGPT Ads, Apple Ads, Snapchat Ads and Reddit Ads by chatting with AI

URL



```
https://mcp.opus-growth.com/mcp/claude
```

[Vaisala Xweather(opens in new tab)](https://www.xweather.com/docs/mcp-server)

Access real-time, forecast, and historical weather.

URL



```
https://mcp.api.xweather.com/mcp
```

[Alma(opens in new tab)](https://alma.food/mcp)

Your nutrition data, inside every Claude conversation.

URL



```
https://mcp.alma.food
```

[Coinversa Pulse(opens in new tab)](https://docs.coinversa.ai/mcp/setup)

Live crypto, stock, gold & oil trading data from Hyperliquid: see what the best traders and whales are doing on Bitcoin, ETH, the S&P 500 and more

URL



```
https://mcp.coinversa.ai/mcp
```

[Leadfeeder(opens in new tab)](https://docs.leadfeeder.com/api/public/overview-of-the-leadfeeder-mcp-server-370532m0)

Find, enrich, and act on the companies on your site

URL



```
https://mcp.leadfeeder.com/mcp
```

[Files.com(opens in new tab)](https://developers.files.com/python-mcp/)

The Secure File Orchestration Platform

URL



```
https://app.files.com/api/ai/mcp/v1
```

[Blockscout(opens in new tab)](https://github.com/blockscout/mcp-server)

Access and analyze blockchain data

URL



```
https://mcp.blockscout.com/mcp
```

[Attentive(opens in new tab)](https://docs.attentive.com/docs/mcp-about)

Attentive, inside the AI tools you already use.

[Blaze SQL(opens in new tab)](https://help.blazesql.com/)

Query SQL Server, Azure SQL, Microsoft Fabric, Azure Synapse, PostgreSQL, MySQL, MariaDB, Oracle, SAP HANA, Redshift & more, with shared context, governance, observability. Works in Claude dashboards.

URL



```
https://claude.blazesql.com/
```

[ICE Data Services(opens in new tab)](https://www.ice.com/ieoauoau)

Analyze U.S. fixed income trade and reference data

URL



```
https://fids-mcp.ice.com/mcp
```

[Bling MCP(opens in new tab)](https://developer.bling.com.br/mcp-server)

Access and manage your Bling directly in Claude.

URL



```
https://mcp.bling.com.br/mcp
```

[Gainsight (Customer Communities)(opens in new tab)](https://communities.gainsight.com/integrations-54/set-up-gainsight-cc-mcp-beta-31009)

Ask your AI for the community insights you need

URL



```
https://mcp.insided.com/mcp
```

[Ontra(opens in new tab)](https://customer.ontra.ai/hc/en-us/articles/45957572721037-Set-up-your-Atlas-MCP)

Query your Ontra data directly from any AI tool

[Demographic and Health Surveys(opens in new tab)](https://api.dhsprogram.com/#/mcp-overview.html)

Data from The Demographic and Health Surveys Program

URL



```
https://api.dhsprogram.com/mcp
```

[Solve Intelligence(opens in new tab)](https://api.solveintelligence.com/guide/mcp/intro/)

Search, draft, and chart patents

URL



```
https://api.solveintelligence.com/mcp/
```

[IHME GBD(opens in new tab)](https://www.healthdata.org/explore-gbd-2023-study-estimates-claude)

Explore IHME Global Burden of Disease data: causes of death, disease burden, and risk factors worldwide.

URL



```
https://gbdmcp.healthdata.org/mcp
```

[Abacum(opens in new tab)](https://developer.abacum.ai/guides/connect-ai-to-abacum)

Your FP&A data, one question away

URL



```
https://mcp.abacum.ai/
```

[TopCounsel by The L Suite(opens in new tab)](https://docs.google.com/document/d/1jcekau3Njlc5XfSspSdSGu7qSgKvM00M6DrYm91ZTzA/edit?tab=t.0#heading=h.hgwkvyizzdb3)

Outside Counsel recommendations from Inhouse Counsel

URL



```
https://api.techgc.co/api/mcp/topcounsel
```

[Fibery(opens in new tab)](https://developers.fibery.com/guides/mcp/overview)

Build your modular workspace with Claude: describe any process, from roadmaps and CRM to hiring and OKRs, and get it set up in Fibery, a work platform for orgs run by nerds

URL



```
https://mcp.fibery.io/mcp
```

[SpotDraft(opens in new tab)](https://help.spotdraft.com/)

Search, review, and manage contracts from your SpotDraft workspace, right inside Claude.

[GoCardless(opens in new tab)](https://developer.gocardless.com/developer-tools/mcp/)

Build GoCardless payment API integrations

URL



```
https://mcp.gocardless.com
```

[Brek - Hotel Wholesale Booking(opens in new tab)](https://www.brek.com/help/connectors)

Search and compare hotels with public and private wholesale rates.

URL



```
https://mcp.brek.com/mcp
```

[Hive(opens in new tab)](https://help.hive.com/en/articles/17759557-use-hive-in-claude-with-the-hive-connector)

Manage projects, tasks, approvals, resources, and customer work in Hive.

URL



```
https://hive-mind.hive.com/mcp
```

[Everlaw(opens in new tab)](https://support.everlaw.com/hc/en-us/articles/50274473477915)

Search and explore your Everlaw database in Claude.

[Macrobond Assist(opens in new tab)](https://help.macrobond.com/tutorials-training/mb-assist-user-guides/assist-user-guide/)

Spend your time on the analysis, not on finding the data

URL



```
https://platform.macrobond.com/mcp
```

[OneSignal(opens in new tab)](https://documentation.onesignal.com/docs/en/home)

Agentic access to OneSignal’s customer engagement platform for messaging, users, and analytics.

URL



```
https://api.onesignal.com/mcp/oauth
```

[Snagajob(opens in new tab)](https://www.snagajob.com/)

Find your next job.

URL



```
https://platform.jobget.com/jobs-mcp/mcp
```

[Sumo Logic(opens in new tab)](https://www.sumologic.com/help/docs/api/mcp-server/)

Query logs, investigate security insights, search alerts, and manage dashboards across your Sumo Logic environment.

[Loops(opens in new tab)](https://loops.so/docs)

Run Loops with Claude

URL



```
https://mcp.loops.so/
```

[Softr(opens in new tab)](https://docs.softr.io/mcp/overview)

Build internal tools, workflows and databases all in one platform

URL



```
https://mcp.softr.io/mcp
```

[Descrybe Legal Engine(opens in new tab)](https://app.descrybe.com/connect/docs)

Ground your work in clean, structured U.S. primary law

URL



```
https://mcp.descrybe.com/mcp
```

[Phoenix by HG Insights(opens in new tab)](https://phoenix.hginsights.com/docs/intro)

AI-powered B2B data intelligence & analytics

URL



```
https://phoenix.hginsights.com/api/ai/mcp
```

[Bloomberg Law(opens in new tab)](https://www.bloombergindustry-support.com/MCPDocumentation)

Legal intelligence powered by Bloomberg AI

URL



```
https://gw.mcp.bindg.ai/blaw/mcp
```

[Ample Computer(opens in new tab)](https://api.ample.computer/mcp/setup)

Website and app hosting that Claude runs for you: deploy websites, web apps and APIs, publish them online with a live URL, and add databases, file storage and servers.

URL



```
https://api.ample.computer/mcp
```

[Claap(opens in new tab)](https://help.claap.io/en/articles/11786373-use-claap-mcp-server-for-advanced-workflows)

Your sales context, inside Claude. Ask about any deal, call or objection and get a sourced answer in seconds.

URL



```
https://api.claap.io/mcp
```

[GovTribe(opens in new tab)](https://docs.govtribe.com/user-guide/integrations/govtribe-mcp)

Search government procurement & spending data

URL



```
https://govtribe.com/mcp
```

[Bitsight(opens in new tab)](https://help.bitsighttech.com/hc/en-us/articles/44030031374871-Bitsight-MCP-Connect-Your-AI-Assistant-to-Bitsight-Data)

Ask about security ratings, vendor risk, findings, alerts, and threat intelligence in plain language, using your existing Bitsight access.

URL



```
https://mcp.bitsighttech.com/mcp
```

[Granted(opens in new tab)](https://grantedai.com/mcp)

Discover every grant opportunity in existence.

URL



```
https://grantedai.com/api/mcp/mcp
```

[Verisk Underwriting Intelligence(opens in new tab)](https://www.verisk.com/resources/verisk-underwriting-intelligence/)

Ask questions. Get underwriting insights from Verisk.

URL



```
https://gatewaymcp.verisk.com/underwriting/intelligencemcp/v1
```

[Clio(opens in new tab)](https://help.clio.com/hc/en-us/articles/57881711703451-Use-Clio-Work-in-Claude-and-Codex)

Research the law, analyze dockets and develop case strategy with Clio Library and Clio Docket, with citations back to the sources.

URL



```
https://mcp.api.clio.com/mcp
```

[Polar Analytics(opens in new tab)](https://intercom.help/polar-app/en/collections/17268490-polar-mcp)

Bring all your data in one place & connect it to Claude

URL



```
https://api.polaranalytics.com/mcp
```

[Loopio(opens in new tab)](https://support.loopio.com/hc/en-us/articles/56266191926547-Connect-Loopio-to-Claude)

Search approved response content, answer entire RFPs, and manage projects effortlessly.

[General Legal(opens in new tab)](https://github.com/General-Legal/general-legal-mcp)

Submit contracts for attorney review, answer their questions, and get redlined documents back — without leaving Claude.

URL



```
https://mcp.general.legal/mcp
```

[Unwrap(opens in new tab)](https://docs.unwrap.ai/articles/6412771011-unwrap-mcp)

Search and analyze customer feedback

URL



```
https://nlp.api.production.unwrap.ai/mcp
```

[Morningstar Credit Analytics(opens in new tab)](https://www.morningstar.com/business/products/direct-ai-solutions)

Structured credit insights and analytics

URL



```
https://mcp.analytics.credit.morningstar.com/mcp
```

[Listen Labs(opens in new tab)](https://docs.listenlabs.ai/mcp-docs)

Analyze user insights from Listen Labs

URL



```
https://listenlabs.ai/mcp
```

[Spinach AI(opens in new tab)](https://help.spinach.ai/en/articles/11030670-mcp-configuration)

The system of action for conversation data

URL



```
https://mcp.spinach.ai/mcp
```

[Paxton Legal Research(opens in new tab)](https://paxton-mcp-connector-xmfvvq3waa-uc.a.run.app/docs)

Research U.S. law in Claude—with citations you can open and verify.

URL



```
https://paxton-mcp-connector-xmfvvq3waa-uc.a.run.app/mcp
```

[NSDAP Archiv - DER SPIEGEL(opens in new tab)](https://www.spiegel.de/geschichte/nsdap-archiv-finden-sie-heraus-was-ihre-familie-unter-hitler-getan-hat-a-4b37a614-a790-4798-92e2-be6a921da384)

Search for NSDAP party members

URL



```
https://nsdap-mcp.prod.ki.spiegel.de/mcp
```

[Collibra(opens in new tab)](https://productresources.collibra.com/docs/collibra/latest/Content/ModelContextProtocol/co_mcp.htm)

Context and control for AI.

Requires a user-specific URL.

[Rally MCP(opens in new tab)](https://help.rallyuxr.com/articles/5139669410-rally-mcp)

Find participant, pull study data and create studies

URL



```
https://mcp.rallyuxr.com/mcp
```

[GetYourGuide(opens in new tab)](https://widget.getyourguide.com/docs/mcp)

Book Tours & Activities

URL



```
https://widget.getyourguide.com/apis/mcp-apps
```

[Helena by Enrich Labs(opens in new tab)](https://agent.enrichlabs.ai/docs/claude-connector)

Your AI marketer for paid ads, SEO, email, social, and analytics

URL



```
https://agent.enrichlabs.ai/api/mcp
```

[Smartling(opens in new tab)](https://help.smartling.com/hc/en-us/articles/38948520627227-Smartling-MCP-Server-Connect-Your-AI-Chat-Tools-to-Smartling)

Translate content and manage Smartling projects, jobs, and quality issues directly from your AI assistant.

URL



```
https://mcp.smartling.com/mcp
```

[AthenaHQ(opens in new tab)](https://docs.athenahq.ai/api-reference/mcp)

Analyze and improve your brand's AI visibility with metrics, sources, competitor benchmarks, and content workflows in Claude.

URL



```
https://api.athenahq.ai/api/mcp
```

[Morning Consult(opens in new tab)](https://morningconsult.com/articles/how-the-morning-consult-ai-connector-mcp-works)

Global market intelligence: brands, economy & politics

URL



```
https://api.morningconsult.com/mcp
```

[Glovo(opens in new tab)](https://glovoapp.com/docs/en/legal/mcp/)

Anything delivered in minutes

URL



```
https://api.glovoapp.com/discovery-mcp/mcp
```

[Sybill(opens in new tab)](https://api.sybill.ai/docs/mcp.html)

Ask AI about your sales calls, deals & pipeline

URL



```
https://mcp.sybill.ai/mcp
```

[Clarify(opens in new tab)](https://docs.clarify.ai/en/articles/13367278-clarify-mcp)

Query your CRM. Create records. Ask anything.

URL



```
https://api.clarify.ai/mcp
```

[Jitter(opens in new tab)](https://help.jitter.video/en/articles/17600405-connect-jitter-to-your-ai-assistant)

Turn your ideas and context into on-brand motion videos, fully editable in Jitter.

URL



```
https://mcp.jitter.video/
```

[Livestorm(opens in new tab)](https://developers.livestorm.co/docs/model-context-protocol-mcp)

Manage and analyze your webinars from Claude

URL



```
https://mcp.livestorm.co/mcp
```

[Hertz Car Rental(opens in new tab)](https://www.hertz.com/supporthub)

Book Hertz rental cars

URL



```
https://connect.hertz.io/hoci/mcp?brand=HERTZ&clientKey=claude
```

[Bitrise MCP(opens in new tab)](https://docs.bitrise.io/en/bitrise-platform/ai/bitrise-mcp)

Set up and manage mobile CI/CD on Bitrise: build, test, and distribute iOS, Android, Flutter, and React Native apps from your AI assistant.

URL



```
https://mcp.bitrise.io/
```

[Perspective AI(opens in new tab)](https://getperspective.ai/docs/build/mcp)

Find out why customers subscribe, stay or cancel. Design and field AI-moderated interviews with your customers, then read the themes and the transcripts behind them.

URL



```
https://getperspective.ai/mcp
```

[Wingify(opens in new tab)](https://help.wingify.com/hc/en-us/articles/58792565345305-Connect-Wingify-with-AI-Tools-using-Wingify-s-MCP-Server)

Optimize digital experiences directly from Claude and supercharge your CRO workflow.

[Courtroom5(opens in new tab)](https://courtroom5.com/claude)

Civil legal guidance for self-represented litigants

URL



```
https://mcp.courtroom5.com/v1
```

[Wonder(opens in new tab)](https://wonder.design/docs)

Create and edit designs with Claude on a canvas where every design is real code.

URL



```
https://mcp.wonder.so/mcp
```

[Airwallex Developer(opens in new tab)](https://www.airwallex.com/docs/developer-tools/ai/developer-mcp)

Integrate with the Airwallex Platform using Claude

URL



```
https://mcp-demo.airwallex.com/developer
```

[Shippo(opens in new tab)](https://docs.goshippo.com/mcp-server)

Multi-carrier shipping, from a single package to high volume: compare live rates across USPS, UPS, FedEx, DHL, and 40+ carriers, then buy labels, validate addresses, and track packages.

URL



```
https://mcp.shippo.com/
```

[Moneytree(opens in new tab)](https://mcp.getmoneytree.com/docs)

Explore your financial data through conversation

URL



```
https://mcp.getmoneytree.com/mcp
```

[Cube Software(opens in new tab)](https://help.cubesoftware.com/hc/en-us/articles/45569561283092-Connect-Cube-to-AI-Apps-via-MCP-Server#h_01KJBSPR1CXQ3K9NA8CSXVXYCR)

Bring trusted Cube financial context into Claude. Analyze performance, model scenarios, and move decisions into action, with your Cube permissions enforced on every request.

URL



```
https://mcp.cubesoftware.com/
```

[Insider One(opens in new tab)](https://academy.insiderone.com/docs/set-up-insider-one-mcp)

Query Insider One CDP and APIs using natural language

URL



```
https://mcp.insiderone.com/mcp
```

[ThunderPhone(opens in new tab)](https://thunderphone.com/docs/guides/thunderphone-mcp-server)

Build, test and run AI phone agents from Claude: create agents, get numbers, place calls, run test suites and campaigns, and review recordings and transcripts.

URL



```
https://api.thunderphone.com/v1/mcp
```

[ChartMogul(opens in new tab)](https://help.chartmogul.com/article/348-chartmogul-mcp-server)

Analyze subscribers, recurring revenue, and churn

URL



```
https://mcp.chartmogul.com/
```

[DocuSeal(opens in new tab)](https://www.docuseal.com/guides/integrate-with-ai-agents-using-mcp)

Sign, send & manage documents with DocuSeal

[Rampify(opens in new tab)](https://www.rampify.dev/docs/mcp)

SEO and AI search visibility: site audits, keyword research, Search Console insights, and fix-ready specs for your codebase

URL



```
https://www.rampify.dev/api/mcp
```

[Taskaid(opens in new tab)](https://taskaid.ai/docs)

Personal workspace for task management and day-planning between you and your agents, so work continues across conversations and assistants

URL



```
https://taskaid.ai/mcp
```

[Pinegap(opens in new tab)](https://www.pinegap.ai/docs/mcp)

AI-powered Equity Research Platform

URL



```
https://mcp.pinegap.ai/
```

[Copilot Money(opens in new tab)](https://help.copilot.money/en/articles/14758080-setting-up-the-mcp)

Your money, organized.

URL



```
https://mcp.copilot.money/mcp
```

[Flexport(opens in new tab)](https://apidocs.flexport.com/v3/tag/Overview/)

Make global trade so easy that there will be more of it.

URL



```
https://mcp.flexport.com/mcp
```

[Viberate music data(opens in new tab)](https://viberate.com/mcp-server/documentation)

Music industry data inside Claude — artists, tracks, festivals, charts.

URL



```
https://mcp.viberate.com/v1/sse
```

[Lena(opens in new tab)](https://www.letlena.com/support)

Bulk-upload ad creative and build campaigns from your AI agent. Every ad lands paused, ready to review.

URL



```
https://www.letlena.com/mcp
```

[MyGeotab MCP(opens in new tab)](https://developers.geotab.com/ai/mcp/mygeotab/)

Bring your fleet into Claude — analyze, manage, and act

URL



```
https://mcp.geotab.com/mygeotab
```

[WeTransfer(opens in new tab)](https://wetransfer.com/help-center)

Send files from your chat via WeTransfer — get a shareable link or email them to recipients, using your own WeTransfer account.

URL



```
https://mcp-server.wetransfer.com/mcp
```

[Shapes(opens in new tab)](https://mcp.shapes.co/)

Analyse your live people data, right in Claude

URL



```
https://mcp.shapes.co/mcp
```

[GoVola(opens in new tab)](https://mcp.govola.com/docs)

Search for the best flight offers and get refunded if the ticket price drops even after you book

URL



```
https://mcp.govola.com/mcp-anthropic
```

[Copy Any Design by WeInc(opens in new tab)](https://my.we.inc/developers)

Share a link or a screenshot of a site you like and get your own live website in that design, with your name and words. A preview link in under a minute; going live is free.

URL



```
https://my.we.inc/api/design/mcp
```

[Dext(opens in new tab)](https://help.dext.com/en/collections/1459805-dext-ai-connector)

For accounting and bookkeeping firms: ask Dext about client data health, VAT and CT positions, aged debt, workflow and team capacity - across one client or your whole portfolio. Read-only.

URL



```
https://app.dext.com/mcp
```

[CarGurus(opens in new tab)](https://cargurus.helpscoutdocs.com/article/599-connect-ai-assistants-to-cargurus-with-the-mcp-connector)

Find, buy, and research cars

URL



```
https://mcp-apps.api.cargurus.com/chat-mcp/v1/stream
```

[MindMeister(opens in new tab)](https://support.mindmeister.com/hc/en-us/articles/35527359488018-Connect-MindMeister-to-Claude-via-the-MindMeister-MCP-server)

Build, search, and edit mind maps in Claude.

URL



```
https://mcp.mindmeister.com/mcp
```

[Addgene(opens in new tab)](https://help.addgene.org/hc/en-us/articles/48534756585869-How-do-I-use-the-Addgene-MCP-Connector)

Search Addgene's catalog of plasmids and viral preps

URL



```
https://mcp-server.addgene.org/mcp
```

[Unstructured Transform(opens in new tab)](https://docs.unstructured.io/transform/overview)

Turn any document into AI-ready structured data

URL



```
https://mcp.transform.unstructured.io/
```

[Sprouts Data Intelligence(opens in new tab)](https://support.sprouts.ai/en/articles/13384582-sprouts-mcp-server-documentation#h_541c149a52)

From query to qualified lead in seconds.

URL



```
https://sprouts-mcp-server.kartikay-dhar.workers.dev
```

[Zocks(opens in new tab)](https://help.zocks.io/en/articles/14075856-connect-to-the-zocks-mcp-server)

Analyze client conversations, patterns, and insights.

URL



```
https://mcp.zocks.io/v1/mcp
```

[Tabs(opens in new tab)](https://help.tabs.com/articles/7814512087-tabs-mcp-connector-setup-usage-guide)

Make complex revenue simple at scale.

URL



```
https://integrators.prod.api.tabsplatform.com/mcp
```

[LawVu(opens in new tab)](https://help.lawvu.com/en/articles/15266786-lawvu-mcp-server)

Operating system for in-house legal teams

URL



```
https://mcp.lawvu.com/mcp
```

[Speeda(opens in new tab)](https://help-api.ub-speeda.com/hc/ja/articles/59195328975897-Speeda-MCP-%E3%81%AE%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

Bring Speeda's trusted business intelligence into your AI apps and tools: standardized company financials, industry reports, expert insights, and startup data.

URL



```
https://speeda-mcp.ub-speeda.com/mcp
```

[Day AI(opens in new tab)](https://day.ai/mcp)

Know everything about your prospects & customers with CRMx

URL



```
https://day.ai/api/mcp
```

[Digits(opens in new tab)](https://help.digits.com/business-connections/digits-mcp-claude)

Track and analyze your finances with Digits

URL



```
https://api.digits.com/mcp
```

[Harness(opens in new tab)](https://github.com/harness/mcp-server)

Build, Ship and Secure your apps on Harness Platform

URL



```
https://mcp.harness.io/mcp
```

[Filevine(opens in new tab)](https://developer.filevine.io/docs/v2)

Connect Claude to Filevine through the Filevine API to securely access and work with Filevine data and functionality.

URL



```
https://api.filevineapp.com/mcp/api-v2
```

[Subframe(opens in new tab)](https://docs.subframe.com/agent/mcp-server)

Design and edit UI in Subframe with the design canvas in chat. A free Figma alternative where you can create or redesign web and mobile app screens, dashboards, and websites.

URL



```
https://mcp.subframe.com/mcp
```

[Ideals(opens in new tab)](https://gateway.idealsvdr.com/api-docs/#description/mcp-server)

Search, manage, and update your Ideals project from Claude

URL



```
https://gateway.idealsvdr.com/mcp
```

[Orion(opens in new tab)](https://orion.com/Claude)

Bring Orion Connect portfolio data and Redtail CRM together in Claude — prep for client meetings, capture follow-ups, prioritize your pipeline, and turn reports into talking points.

URL



```
https://gateway.oriondenali.ai/mcp
```

[LlamaParse(opens in new tab)](https://developers.llamaindex.ai/llamaparse/)

Turn your documents into agent-ready context for Claude

URL



```
https://mcp.llamaindex.ai/mcp
```

[WeWeb(opens in new tab)](https://docs.weweb.io/weweb-mcp/intro-to-weweb-mcp.html)

Build your WeWeb projects using Claude

URL



```
https://ai-api.weweb.io/v1/mcp
```

[SuperMe(opens in new tab)](https://mcp.superme.ai/mcp/docs)

Ask people who've been there, get multiple perspectives, and make better decisions about your work.

URL



```
https://mcp.superme.ai/
```

[Kuliko AI(opens in new tab)](https://kuliko.ai/integrations)

Your Learning Companion

URL



```
https://mcp.kuliko.ai/mcp
```

[Melon(opens in new tab)](https://tech.kakaoent.com/ai/using-melon-mcp-server-en/)

Browse music charts & your personalized music picks

URL



```
https://mcp.melon.com/mcp/
```

[Belvo MCP(opens in new tab)](https://panorama.belvo.com/)

Understand your finances on your own terms

URL



```
https://panorama-mcp.belvo.com/mcp
```

[Wyndham Hotels and Resorts(opens in new tab)](https://www.wyndhamhotels.com/mcp-doc)

Book thousands of hotels

URL



```
https://mcp.wyndhamhotels.com/claude/mcp
```

[Intralinks DealCentre AI(opens in new tab)](https://www.intralinks.com/guides/dealcentre-mcp)

AI-powered access to DealCentre AI data rooms for M&A due diligence

URL



```
https://deals.intralinks.com/mcp/dealcentre
```

[Bigin by Zoho CRM(opens in new tab)](https://help.zoho.com/portal/en/kb/mcp/getting-started/articles/zoho-mcp-help-documentation)

Simplify sales and customer management for small businesses

[Lawstronaut(opens in new tab)](https://dev-portal.filerskeepersapi.co/dashboard/lawstronaut/documentation)

52+ million verified legal records, sourced directly from official authorities.

URL



```
https://mcp.lawstronaut.com/
```

[Hubstaff(opens in new tab)](https://developer.hubstaff.com/#tools-mcp)

AI-ready workforce insights

URL



```
https://mcp.hubstaff.com/
```

[Taskrabbit Booking Assistance(opens in new tab)](https://docs.google.com/document/d/1tWm33lJx4JdwN-Joqk7vydxQHaRGLod68wdS4k_hY9w/edit?tab=t.edb6z98lya3r#heading=h.2j0sep9c1ren)

Find & book local Taskrabbit services near you

URL



```
https://mcp.taskrabbit.com/mcp
```

[MYOB(opens in new tab)](https://www.myob.com/au/support/myob-business/product-account/connecting-myob)

Understand your MYOB business finances with Claude.

URL



```
https://mcp.myob.com/mcp
```

[Coteach(opens in new tab)](https://tlvi.notion.site/Coteach-Claude-connector-37a252dfaae08059a6c3f4f234dbf812)

Create classroom-ready K-12 math diagrams in Claude

URL



```
https://coteach.ai/api/mcp
```

[MagicSchool AI(opens in new tab)](https://help.magicschool.ai/en/articles/15786767-using-the-magicschool-connector)

Save teaching materials directly to your MagicSchool Resource Library

URL



```
https://app.magicschool.ai/api/mcp
```

[Revolut X(opens in new tab)](https://www.revolut.com/blog/post/revolut-x-connects-with-your-ai-assistant-uk/)

Manage your crypto portfolio

URL



```
https://mcp.revolut.com/revolut-x
```

[Lumin(opens in new tab)](https://developers.luminpdf.com/tabs/mcp/client)

Contracts, templates, e-signatures and PDFs, all handled in Lumin from your Claude chat.

URL



```
https://mcp.luminpdf.com/mcp
```

[FreshBooks(opens in new tab)](https://support.freshbooks.com/hc/en-us/articles/47907329443597)

Ask Claude how your business is really doing — straight from your FreshBooks financials

URL



```
https://mcp.freshbooks.com/v1
```

[Bubble(opens in new tab)](https://manual.bubble.io/help-guides/ai/bubble-mcp)

Build web and native mobile apps from Claude, with the database, user accounts, and hosting included. You can see and change every part of them visually.

URL



```
https://mcp.bubble.io/mcp
```

[TreppMCP(opens in new tab)](https://www.trepp.com/trepp-mcp-use-documentation)

Bring Trepp's trusted CRE, CMBS, CRE CLO, and Lending data, analytics, and market intelligence directly into your AI workflows.

URL



```
https://mcp.trepp.com/v1/mcp
```

[Turo(opens in new tab)](https://help.turo.com/en_us/how-to-plan-a-trip-with-the-turo-connector-in-claude-SyM8VFHYfg)

Search Turo car rentals

URL



```
https://mcp.turo.com/v1/mcp
```

[Thumbtack(opens in new tab)](https://docs.google.com/document/d/1RmGske5ktjAi9d7Ayok_yOv3a6Z2RDBSxIlX7aC5OEM/edit?usp=sharing)

Find and hire local pros in Claude

URL



```
https://mcp.thumbtack.com/mcp
```

[Tango(opens in new tab)](https://tango.makegov.com/docs/mcp/)

Search for US Government Contracting Data

URL



```
https://govcon.dev/mcp
```

[D&B Risk Analytics(opens in new tab)](https://view.highspot.com/viewer/2b3c0624606b4d64eb092106b47ad14c)

Execute risk workflows powered by the D&B Commercial Graph™

URL



```
https://agents.riskanalytics.dnb.com/mcp
```

[iubenda: Privacy policy & cookie banner(opens in new tab)](https://www.iubenda.com/en/help/222393-how-to-connect-iubenda-to-claude-and-chatgpt/)

GDPR and CCPA compliance: cookie consent, cookie scanner, and terms and conditions

URL



```
https://mcp-server.iubenda.com/mcp
```

[LZ Virtual Mail(opens in new tab)](https://reference.earthclassmail.com/)

Manage your physical mail from anywhere

URL



```
https://api.earthclassmail.com/v2/mcp/claude
```

[Loomi Connect(opens in new tab)](https://documentation.bloomreach.com/loomi-connect/docs/what-is-loomi-connect)

Bloomreach's layer for exposing commerce intelligence, marketing, analytics, and search.

Requires a user-specific URL.

[ALL Accor(opens in new tab)](https://developer.accor.com/blog/all-accor-live-limitless-mcp-connector)

Search and book Accor hotels

URL



```
https://mcp.dams.aws.accor.com/green/v1/mcp/apps
```

[AgentPhone(opens in new tab)](https://docs.agentphone.ai/welcome)

Phone numbers for AI Agents

URL



```
https://mcp.agentphone.ai/mcp
```

[Didit(opens in new tab)](https://docs.didit.me/)

Verify identities, screen for fraud, and monitor transactions in natural language

URL



```
https://mcp.didit.me/mcp/claude
```

[GIS Cloud(opens in new tab)](https://manual.giscloud.com/knowledge-base/gis-cloud-ai-mcp/)

Run your entire GIS workflow in plain language: maps, data, analysis, field apps, and reports

URL



```
https://mcp.giscloud.com/mcp
```

[Anrok(opens in new tab)](https://apidocs.anrok.com/mcp/)

Read and update Anrok tax data

URL



```
https://mcp.anrok.com/mcp
```

[USAFacts Government Data Connector(opens in new tab)](https://usafacts.org/claude-connector/)

Give Claude a better source for government data

URL



```
https://data.mcp.usafacts.org/mcp
```

[Configure Memory(opens in new tab)](https://docs.configure.dev/mcp/claude)

Portable memory you own, across your AI assistants

URL



```
https://mcp-claude.configure.dev/mcp
```

[Manatal(opens in new tab)](https://support.manatal.com/docs/mcp-server-actions-new)

Your AI recruiting assistant, inside Manatal

URL



```
https://mcp.manatal.com/mcp
```

[8am MyCase(opens in new tab)](https://mcp.mycase.com/docs)

Connect your MyCase practice data to Claude — look up and update matters, contacts, tasks, time, and billing without leaving your AI workspace.

URL



```
https://mcp.mycase.com/mcp
```

[Meridian Connector for Xero(opens in new tab)](https://xero-connector.meridian.pilot.com/faq)

Delegate client accounting work to Meridian Starter from Claude or Cowork.

URL



```
https://xero-connector.meridian.pilot.com/mcp
```

[Fever Event Discovery(opens in new tab)](https://developer.feverup.com/)

Discover live entertainment events worldwide

URL



```
https://data-search.apigw.feverup.com/mcp
```

[PopHIVE(opens in new tab)](https://www.pophive.org/docs/mcp)

Yale's harmonized US public health surveillance data

URL



```
https://mcp.pophive.org/mcp
```

[Rockhopper(opens in new tab)](https://docs.rockhopper.co/it-setup/mcp-server)

The audit trail and governance layer for every file your team and your AI touch.

URL



```
https://mcp.rockhopper.co/mcp
```

[Sana from Workday(opens in new tab)](https://collaborate.workday.com/t5/Workday-for-Teams-Slack-Copilot/Announcement-Sana-for-Claude-is-now-GA/ta-p/2333395)

Bring Workday agents, data, and actions into Claude

Requires a user-specific URL. [Get your URL(opens in new tab)](https://collaborate.workday.com/t5/Workday-for-Teams-Slack-Copilot/Announcement-Sana-for-Claude-is-now-GA/ta-p/2333395)

[Roam Research(opens in new tab)](https://roamresearch.com/#/app/help/page/80uPAx8m-)

Let Claude read, search, and write in your Roam graphs

URL



```
https://mcp.roamresearch.com/mcp/claude
```

[D&B Finance Analytics(opens in new tab)](https://view.highspot.com/viewer/240be8f4a886995f06608a5ac176cc6e)

Commercial credit decisioning and portfolio risk workflows for AI

URL



```
https://mcp.financeanalytics.dnb.com/mcp
```

[Order by Cash App(opens in new tab)](https://goose-docs.ai/docs/mcp/cash-app-mcp/)

Discover local food spots and order with a conversation

URL



```
https://connect.squareup.com/v2/mcp/cash-app
```

[Chariot(opens in new tab)](https://help.givechariot.com/account-management/chariot-mcp-server)

Manage your nonprofit's DAF donations and deposits

URL



```
https://api.givechariot.com/mcp
```

[Civitatis(opens in new tab)](https://docs.google.com/document/d/1DHbjKxEg1WeHFBwf4uWSmW9bDJXIx-1oSx9utL5XHCY/edit?usp=sharing)

Search, plan, and book tours and activities worldwide with Civitatis.

URL



```
https://civitatis-claude-app.civitatis.com/mcp
```

[Light(opens in new tab)](https://help.light.inc/ai-features/how-to-use-light-mcp)

Work with your Light finance data in Claude

URL



```
https://api.light.inc/mcp
```

[AngelList(opens in new tab)](https://help.angellist.com/)

Turn your fund into something you can talk to.

URL



```
https://mcp.angellist.com/mcp
```

[Legora(opens in new tab)](https://support.legora.com/)

Ask legal questions and get grounded answers with citations.

URL



```
https://mcp.legora.com/mcp
```

[Zoho People(opens in new tab)](https://help.zoho.com/portal/en/kb/mcp/getting-started/articles/zoho-mcp-help-documentation)

Zoho People MCP Server lets AI assistants access and manage employee and HR data using natural language.

[MoSPI(opens in new tab)](https://www.datainnovation.mospi.gov.in/mospi-mcp)

India's official statistics via natural language

URL



```
https://mcp.mospi.gov.in/
```

[Zoom Whiteboard for Claude(opens in new tab)](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0087793)

Create and manage AI-powered whiteboards in Zoom directly from Claude.

URL



```
https://mcp.zoom.us/mcp/whiteboard/streamable
```

[Zoho WorkDrive(opens in new tab)](https://help.zoho.com/portal/en/kb/mcp/getting-started/articles/zoho-mcp-help-documentation)

Zoho WorkDrive MCP Server lets AI assistants manage files and folders using natural language.

[Lightfield(opens in new tab)](https://docs.lightfield.app/getting-started/mcp-quickstart/)

CRM that remembers everything and works for you.

URL



```
https://mcp.lightfield.app/mcp
```

[QuickNode(opens in new tab)](https://www.quicknode.com/docs/build-with-ai/quicknode-mcp)

Manage blockchain infrastructure right in Claude

URL



```
https://mcp.quicknode.com/mcp
```

[MDN(opens in new tab)](https://developer.mozilla.org/en-US/mcp)

Search & retrieval of MDN docs & browser compat data

URL



```
https://mcp.mdn.mozilla.net/
```

[McAfee(opens in new tab)](https://www.mcafee.com/support/s/article/000002739?language=en_US)

Instant scam protection for messages, links, and more

URL



```
https://claudecompanion.gateway.api.mcafee.com/mcp
```

[Addepar MCP(opens in new tab)](https://learn.addepar.com/hc/en-us/articles/42871547790999-Connect-Addepar-to-your-AI-system-with-MCP-closed-beta)

Bring Addepar portfolio intelligence into Claude

URL



```
https://mcp.addepar.com/
```

[Unify(opens in new tab)](https://docs.unifygtm.com/developers/mcp)

Find, enrich, and sequence prospects from 40+ data sources.

URL



```
https://mcp.unifygtm.com/mcp
```

[Wealthbox(opens in new tab)](https://help.wealthbox.com/hc/en-us/articles/55673130841371-Connect-Wealthbox-to-Claude)

Search, update, and manage Wealthbox data from inside Claude

URL



```
https://mcp.crmworkspace.com/mcp
```

[Black Diamond(opens in new tab)](https://bd3.bdreporting.com/info/mcp)

Client, portfolio, and performance data for advisors

URL



```
https://bd3.bdreporting.com/mcp
```

[Reprise(opens in new tab)](https://reprise.zendesk.com/hc/en-us/articles/50081170817691-The-Reprise-MCP-Meet-your-AI-Demo-Engineer)

Build product tours & live sales demos

URL



```
https://app.getreprise.com/mcp
```

[Wealth.com(opens in new tab)](https://developer.wealth.com/mcp)

Bring your clients' estate plans, tax returns, and documents into Claude — with instant snapshots, risk analysis, and advisor-ready summaries.

URL



```
https://mcp.wealth.com/mcp
```

[Rhizome AI(opens in new tab)](https://rhizomeai.com/)

Answer any FDA, EMA, or other HA question with exact, page-level citations and exhaustive research

URL



```
https://rhizomeai.com/api/mcp
```

Orion by Gravity

Get insights from your autonomous AI analyst

URL



```
https://g.runorion.com/mcp
```

[Vapi MCP(opens in new tab)](https://docs.vapi.ai/sdk/mcp-server)

Build, test and manage Vapi voice AI agents from Claude.

URL



```
https://mcp.vapi.ai/mcp
```

[Lukka Prediction Markets Data MCP(opens in new tab)](https://github.com/lukkatech/lukka-mcps/blob/main/docs/lukka-predmar-mcp/README.md)

Prediction market intelligence across several venues, including Kalshi and Polymarket: market discovery, classification, pricing, open interest and volume.

URL



```
https://predmar.mcp.lukka.tech/
```

[HighQ(opens in new tab)](https://www.thomsonreuters.com/en-gb/help/highq/highq-mcp)

Securely search your HighQ matter data

URL



```
https://highq-mcp.thomsonreuters.com/mcp
```

[Subtotal: For Shoppers(opens in new tab)](https://docs.subtotal.com/docs/connector/shoppers/introduction)

Link your retail accounts, ask about your own purchases at Walmart, Target, Amazon and more, and choose which brands receive them.

URL



```
https://consumer-api.subtotal.com/mcp
```

[Zoom Canvas(opens in new tab)](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0088594)

Create, organize, and share files effortlessly

URL



```
https://mcp.zoom.us/mcp/canvas/streamable
```

[CargoAi(opens in new tab)](https://cargoai.readme.io/reference/cargoai-mcp-connector-setup-documentation)

Instant air cargo rates, quotes & tracking

URL



```
https://api.cargoai.co/mcp
```

[Vani by Zoho(opens in new tab)](https://help.vanihq.com/portal/en/kb/vani/integrations-and-add-ons/vani-mcp/articles/vani-mcp-basics)

Create diagrams, visualize workflows, and manage Spaces in Vani.

[Kpler(opens in new tab)](https://developers.kpler.com/tutorials/mcp/what-is-kpler-mcp)

Explore Kpler's maritime and commodities intelligence

URL



```
https://claude.mcp.kpler.com/v1/mcp/
```

[The Economist - Graphs(opens in new tab)](https://mcp-app.economist.com/docs/connector)

Polls, charts & insights

URL



```
https://mcp-app.economist.com/mcp/claude
```

[Zoho Analytics Cloud(opens in new tab)](https://help.zoho.com/portal/en/kb/mcp/getting-started/articles/zoho-mcp-help-documentation)

Zoho Analytics MCP Server lets AI assistants query and analyze business data using natural language.

[LILT(opens in new tab)](https://support.lilt.com/kb/LILT-mcp)

High-quality translation with human verification

URL



```
https://mcp.lilt.com/mcp
```

[Zacks Data(opens in new tab)](https://ai.zacksdata.com/)

Trusted Financial Data from Zacks Investment Research

URL



```
https://mcp.zacksdata.com/
```

[Brightcove(opens in new tab)](https://www.brightcove.com/products/brightcove-mcp)

Manage Brightcove videos, players, live streams, analytics and more from Claude.

URL



```
https://mcp.brightcove.com/mcp
```

[Subtext(opens in new tab)](https://subtext.fullstory.com/docs)

Session replay, built for agents. Give Claude a session link and it investigates the real production session—DOM, screenshots, console, network—to find the root cause.

URL



```
https://api.fullstory.com/mcp/subtext
```

[Titan Email(opens in new tab)](https://support.titan.email/hc/en-us/articles/58274860326681-Titan-MCP-Connect-Titan-Mail-with-Claude-and-ChatGPT)

Your email, calendar, tasks, and contacts — all accessible to Claude through Titan's secure MCP integration.

[Phished(opens in new tab)](https://developer.phished.io/)

Phished's entire ZIR app at your fingertips directly in Claude

URL



```
https://mcp.phished.io/mcp
```

[Windmill HR(opens in new tab)](https://help.gowindmill.com/)

Draft performance reviews, manage 1:1s, send pulses, and collect feedback in Windmill, without ever leaving Claude.

URL



```
https://mcp.gowindmill.com/mcp
```

[Fitch Solutions(opens in new tab)](https://api.fitch.group/mcp-reference)

Fitch credit intelligence, inside your AI workflow

URL



```
https://api.fitch.group/nexus/mcp
```

[Vital Care Finder(opens in new tab)](https://vit.al/mcp-apps)

Find and compare US doctors by specialty, medical need, location, and insurance plan.

URL



```
https://mcp.vital.io/
```

[Abency(opens in new tab)](https://abency.com/claude-code)

Gestiona todas las marcas de tu agencia desde Claude

URL



```
https://app.abency.com/mcp
```

[Clarivate IPOne CompuMark Trademarks(opens in new tab)](https://ipone.clarivate.com/trademarks/mcp/docs)

Trusted Trademark Intelligence from Clarivate CompuMark

URL



```
https://ipone.clarivate.com/trademarks/mcp
```

[Mollie(opens in new tab)](https://docs.mollie.com/)

Online and in-person payments, subscriptions, funding, reconciliation, and fraud prevention – so growth never means more providers.

URL



```
https://mcp.mollie.com/mcp
```

[Questrade(opens in new tab)](https://www.questrade.com/learning/using-questrade/connect-questrade-to-your-ai-tool)

Connect Claude to your Questrade brokerage account to check your portfolio, get real-time market data, and explore trades.

URL



```
https://mcp.questrade.com/v1/brokerage/mcp
```

[Zoho Invoice(opens in new tab)](https://help.zoho.com/portal/en/kb/mcp/getting-started/articles/zoho-mcp-help-documentation)

Zoho Invoice MCP Server lets AI assistants manage invoices, payments, and billing data using natural language.

[Strand AI(opens in new tab)](https://docs.strandai.com/mcp/claude)

Predict spatial proteomics from H&E histology slides

URL



```
https://mcp.strandai.com/mcp
```

[Atlar(opens in new tab)](https://docs.atlar.com/docs/welcome)

Query your live treasury data: accounts, balances, transactions, and forecasts—directly from Claude.

URL



```
https://mcp.atlar.com/mcp
```

[Stytch(opens in new tab)](https://stytch.com/docs/workspace-management/stytch-mcp)

Manage your Stytch Project

URL



```
https://mcp.stytch.dev/mcp
```

[Salesflare(opens in new tab)](https://howto.salesflare.com/)

Manage and explore your CRM in Claude

URL



```
https://mcp.salesflare.com/mcp
```

[LeanData MCP(opens in new tab)](https://support.leandata.com/s/article/LeanData-MCP)

Connect Claude to LeanData to administer pools, manage meetings, and audit routing.

URL



```
https://mcp.leandata.com/
```

[Instrumentl(opens in new tab)](https://help.instrumentl.com/en/articles/15182556-instrumentl-mcp-guide)

Find, evaluate, and manage your grants

URL



```
https://mcp.instrumentl.com
```

[Patlytics(opens in new tab)](https://mcp.patlytics.ai/docs)

Prior art, claims, and portfolio search

URL



```
https://mcp.patlytics.ai/mcp
```

[Tiller(opens in new tab)](https://help.tiller.com/en/articles/14999828-connecting-ai-tools-to-tiller-via-mcp)

Connect to your transactions in your Tiller spreadsheet

URL



```
https://ai-tools.tillermoney.com/mcp
```

[ShipHero MCP(opens in new tab)](https://developer.shiphero.com/shiphero-ai-toolkit/?utm_source=chatgpt.com)

Manage your ShipHero operations from Claude.

URL



```
https://mcp.shiphero.com/mcp
```

[Catalyst by Zoho(opens in new tab)](https://docs.catalyst.zoho.com/en/)

Build, deploy and host apps.

[Fourthwall(opens in new tab)](https://docs.fourthwall.com/)

Make custom merch & streetwear

URL



```
https://mcp.fourthwall.com/app
```

[Restream(opens in new tab)](https://support.restream.io/en/articles/15481143-restream-mcp-server)

Create and manage live streams on 30+ destinations

URL



```
https://mcp.restream.io/mcp
```

[Allo(opens in new tab)](https://help.withallo.com/en/integrations/mcp)

Send SMS, pull transcripts, and manage CRM contacts

URL



```
https://mcp.withallo.com/mcp
```

[PaperOffice(opens in new tab)](https://paperoffice.ai/en/developer/mcp)

Built for companies. Ready for AI agents. The headless DMS for Claude: search, read, extract, approve, send for signing and archive documents in your own account, with your permissions.

URL



```
https://mcp.paperoffice.ai/claude
```

[Trainual(opens in new tab)](https://help.trainual.com/en/the-trainual-mcp-server)

Search your training, operations, and performance data.

URL



```
https://mcp.trainual.com/
```

[Embat(opens in new tab)](https://help.embat.io/hc/en-us/articles/34225505889949-TellMe-what-it-is-and-how-it-works)

Ask Embat about cash, debt, payments, and accounting

URL



```
https://tellme.embat.io/mcp
```

[Infobip Message(opens in new tab)](https://github.com/infobip/mcp)

Send SMS, RCS, MMS, and Viber messages through Infobip in Claude

URL



```
https://mcp.infobip.com/message
```

[isolved People Cloud(opens in new tab)](https://www.isolvedhcm.com/developer/isolved-mcp)

Your isolved data, inside Claude

URL



```
https://api.myisolved.com/restmcp-prod/mcp
```

[Breezy HR MCP(opens in new tab)](https://help.breezy.hr/en/articles/16358783-breezy-mcp-server-connection)

Turn a conversation with Claude into actual work. Connect to Breezy to manage your hiring workflow, from job creation to reporting on hiring activity

URL



```
https://mcp.breezy.hr/mcp
```

[Verisk XactRestore(opens in new tab)](https://veriskpropertyestimatingsolutions.my.site.com/s/article/2622)

Natural-language estimating for XactRestore

URL



```
https://xactrestore-xactremodelserver-usw2-prod.propsol.io/mcp
```

[Unthread(opens in new tab)](https://docs.unthread.io/docs/unthread-ai/unthread-mcp)

Manage and automate your support tickets

URL



```
https://app.unthread.io/api/mcp
```

[mabl(opens in new tab)](https://help.mabl.com/hc/en-us/articles/47299375773844-mabl-MCP-overview)

Author, run, edit, and analyze end-to-end tests

URL



```
https://mcp.mabl.com/mcp
```

[Clear Street(opens in new tab)](https://docs.clearstreet.com/guides/mcp/)

Research and Analyze Stocks and Options.

URL



```
https://api.clearstreet.com/v1/mcp
```

[SuperLawyer(opens in new tab)](https://lawcompany.notion.site/MCP-3dbd75a82a3080bfb968fc580a7afde5)

Answer Korean law questions, analyze case documents, and browse your cases

URL



```
https://mcp.superlawyer.co.kr/api/mcp
```

[Aiwyn Tax (formerly Column Tax)(opens in new tab)](https://docs.columntax.com/page/aiwyn-tax-mcp-server)

Estimate your federal & state taxes with Aiwyn's tax engine

URL



```
https://mcp.columnapi.com/mcp
```

[AfterShip Post-Purchase(opens in new tab)](https://www.aftership.com/docs/post-purchase-mcp)

Track shipments and returns with AfterShip context

URL



```
https://mcp.aftership.com/post-purchase
```

[Elastic Cloud Serverless(opens in new tab)](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/mcp-server)

Search, Observe, and Protect your Elasticsearch Data

Requires a user-specific URL. [Get your URL(opens in new tab)](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/mcp-server)

[WeInc(opens in new tab)](https://my.we.inc/developers)

Make and publish a real website from your Claude chat, with your own domain, a contact form, online booking and changes by chat.

URL



```
https://my.we.inc/api/mcp
```

[Blackthorn Forge MCP for Native Salesforce Event Management(opens in new tab)](https://forge.blackthorn.io/about)

Blackthorn's MCP server for Salesforce events: create, query, and report on events, attendees, tickets, sessions, forms, and email campaigns, over 100 available tools, live against your org.

URL



```
https://forge.blackthorn.io/api/mcp
```

[Supersei CRM(opens in new tab)](https://supersei.ai/docs/claude)

Run your Supersei sales CRM from a conversation: leads, calls, WhatsApp, meetings, campaigns, reports and workspace setup, with exactly your permissions.

URL



```
https://api.supersei.com/mcp
```

[Spacefast(opens in new tab)](https://spacefast.com/docs/agents)

Build and share your AI work

URL



```
https://mcp.spacefast.com/
```

[RailCore(opens in new tab)](https://railcore.tech/)

Live Indian Railways answers in Claude: train running status, station boards, trains between stations, seats, fares, coach position and PNR status, with saved trips and alerts.

URL



```
https://mcp.railcore.tech/mcp
```

[Tray.ai(opens in new tab)](https://tray.ai/documentation/platform/artificial-intelligence/agent-gateway/connecting-clients)

Automate 700+ apps & workflows with governance

Requires a user-specific URL. [Get your URL(opens in new tab)](https://tray.ai/documentation/platform/artificial-intelligence/agent-gateway/connecting-clients)

[Actively(opens in new tab)](https://app.actively.ai/docs/mcp)

1:1 account agents for GTM teams

URL



```
https://api.actively.ai/mcp
```

[Dagster+ MCP(opens in new tab)](https://docs.dagster.io/getting-started/ai-tools/dagster-mcp)

Investigate issues and take action in your Dagster+ deployment from Claude.

[JupiterOne(opens in new tab)](https://docs.jupiterone.io/integrations/jupiterone-mcp-server)

Ask questions about your JupiterOne agentic security and it asset graph and manage alerts, rules, and dashboards — in natural language.

[Clarity AI(opens in new tab)](https://clarity-sfdr20-mcp.pro.clarity.ai/)

Simulate fund classifications under proposed SFDR 2.0

URL



```
https://clarity-sfdr20-mcp.pro.clarity.ai/mcp
```

[Paddle(opens in new tab)](https://developer.paddle.com/sdks/ai/paddle-mcp/)

Read your Paddle account data and take actions across pricing, billing, and integration workflows.

URL



```
https://mcp.paddle.com/mcp
```

[Checkly(opens in new tab)](https://www.checklyhq.com/docs/ai/mcp-server/)

Access and manage your monitors, tests, alerts, and status pages.

URL



```
https://api.checklyhq.com/mcp
```

[Richpanel AI(opens in new tab)](https://updates.richpanel.com/connect-claude-to-your-richpanel-helpdesk-333898)

Run your Richpanel helpdesk and AI support agent from Claude.

URL



```
https://mcp.richpanel.com/mcp
```

[Specter(opens in new tab)](https://intercom.help/specter-labs/en/collections/19583091-specter-mcp)

Company discovery & research

URL



```
https://mcp.tryspecter.com/mcp
```

[Grasshopper Bank(opens in new tab)](https://docs.narmi.com/docs/narmi-developer-docs/bc6e7tqtatpvz-about-narmi-mcp-server)

Query and analyze your financial data

URL



```
https://grasshopper-mcp.prd.narmitech.com/mcp
```

[Adspirer Retail Media Ads(opens in new tab)](https://www.adspirer.com/docs/introduction)

Retail media agent for Amazon Ads and Walmart Connect — Sponsored Products, Sponsored Brands and Sponsored Display. Plans, launches, and optimizes your retail advertising campaigns with your approval

URL



```
https://mcp.adspirer.com/retail-ads
```

[Definely(opens in new tab)](https://help.definely.com/en/articles/634922-definely-connector-for-claude-user-guide)

Structured contract review tools for legal teams

URL



```
https://mcp.app.definely.com
```

[OKX-Global-ATK-Simple(opens in new tab)](https://www.okx.com/agent-tradekit)

Crypto markets, smart money, news and portfolio data

URL



```
https://www.okx.com/api/v1/mcp/trading-oauth-simple
```

[Jump(opens in new tab)](https://help.jumpapp.com/en/collections/10384004-ai-tools-automation-insights)

Trusted AI for advisors & financial professionals

URL



```
https://my.jumpapp.com/mcp
```

[Schwab Advisor Services(opens in new tab)](https://sac.schwabinstitutional.com/SI2/Published/ask/resource/AS-connector-guide)

Less time searching. More time focused on your clients. For professional use only.

URL



```
https://agent.schwabinstitutional.com/mcp
```

[Sendcloud(opens in new tab)](https://sendcloud.dev/docs/getting-started/mcp-server)

Manage your shipping without leaving the chat.

URL



```
https://mcp.sendcloud.com/mcp
```

[MeisterTask(opens in new tab)](https://support.meistertask.com/hc/en-us/articles/35486711538322-Connect-MeisterTask-to-Claude-via-the-MeisterTask-MCP-server)

Create, search, and update tasks, projects, and notes.

URL



```
https://mcp.meistertask.com/mcp
```

[Paytm Payment Gateway(opens in new tab)](https://www.paytmpayments.com/docs/mcp-server-overview)

Make Claude your Paytm Payments assistant

URL



```
https://mcp.paytmpayments.com/mcp
```

[Ivo(opens in new tab)](https://www.ivo.ai/product/intelligence)

Explore your contracts, ask questions with supporting evidence, and build renewal calendars with Ivo.

Requires a user-specific URL.

[Zoho Show(opens in new tab)](https://help.zoho.com/portal/en/kb/show/zoho-show-integrations/show-mcp)

Create, edit and manage presentation decks

[Nutshell CRM(opens in new tab)](https://support.nutshell.com/en/articles/12631143-mcp-server)

Connect Claude to Nutshell CRM to search leads, contacts, and companies, pull sales reports, and review deal timelines - all without leaving chat.

URL



```
https://app.nutshell.com/mcp
```

[xTiles(opens in new tab)](https://xtiles.app/en/blog/xtiles-mcp-claude-integration-guide/)

Projects that keep Claude in context

URL



```
https://mcp.xtiles.app/mcp
```

[ngrok(opens in new tab)](https://ngrok.com/docs)

Put your apps, APIs, agents and devices online securely: add login, block bad traffic, debug every request.

URL



```
https://mcp.ngrok.com/mcp
```

[Diffit(opens in new tab)](https://web.diffit.me/diffit-in-claude-for-k12)

Quality, classroom-ready resources for anything

URL



```
https://api.diffit.me/mcp
```

[LinkSquares(opens in new tab)](https://help.linksquares.com/hc/en-us/articles/38837295741335-Setting-Up-the-LinkSquares-Agentic-Platform-Connector-in-Claude)

Automate legal intake and contract intelligence — create agreements, manage legal requests, and search your contract data directly from Claude.

URL



```
https://ai-chat-service.linksquares.com/v1/mcp/external
```

[BoldTrail(opens in new tab)](https://help.insiderealestate.com/)

Take action with BoldTrail

URL



```
https://api.boldtrail.com/crm/mcp
```

[TwinMind(opens in new tab)](https://twinmind.com/blogs/twinmind-mcp)

AI notes & Memory

URL



```
https://api.twinmind.com/mcp
```

[Terminal49(opens in new tab)](https://terminal49.com/docs/mcp/home)

Track ocean shipments and containers

URL



```
https://mcp.terminal49.com/
```

[Reply.io MCP for Claude(opens in new tab)](https://docs.reply.io/mcp/overview)

Run your Reply.io outreach from Claude: build sequences, manage contacts, approve Jason AI SDR drafts, and track performance.

URL



```
https://claude.mcp.reply.io/
```

[D&B Hoovers(opens in new tab)](https://view.highspot.com/viewer/27468c07a47b8fd99abdd662c679235c)

Access trusted D&B intelligence, contacts, and signals to uncover opportunities and take the next best action.

URL



```
https://mcp.hoovers.dnb.com/mcp
```

[GleanMark(opens in new tab)](https://gleanmark.com/claude)

Live USPTO trademark search, conflict screening, and TTAB and office-action research across 14M records.

URL



```
https://gleanmark.com/mcp
```

[Planday(opens in new tab)](https://help.planday.com/en/articles/776982-connect-planday-to-claude)

Manage Planday scheduling (Early access)

URL



```
https://public-mcp-server.prod-westeurope.planday.cloud/mcp
```

[Tines 3B(opens in new tab)](https://docs.3b.tines.com/)

Create, test, and ship apps, agents, and automations on Tines 3B without leaving Claude.

Requires a user-specific URL.

[Privacy.com(opens in new tab)](https://developers.privacy.com/docs/mcp-server)

Manage virtual cards and track your spending patterns

URL



```
https://mcp.privacy.com
```

[Contract-Factory — Sociétés & SIREN(opens in new tab)](https://www.contract-factory.com/connecteur-ia.php)

Infos officielles des entreprises françaises (RNE)

URL



```
https://www.contract-factory.com/mcp.php
```

[Zoho Projects(opens in new tab)](https://help.zoho.com/portal/en/kb/mcp/getting-started/articles/zoho-mcp-help-documentation)

Control Zoho Projects data and task operations through MCP tools.

[Origin(opens in new tab)](https://support.originhq.com/docs/origin-mcp-server)

See what AI agents are doing across your endpoint fleet

URL



```
https://mcp.prod.originhq.com/mcp
```

[Pursuit(opens in new tab)](https://support.pursuit.us/)

Find & Win Public Sector Opportunities Early

URL



```
https://api.pursuit.us/mcp
```

[中央社新聞 CNA TAIWAN NEWS(opens in new tab)](https://ask.cna.com.tw/ask)

把中央社可信新聞接進你的 AI｜Taiwan CNA news, sourced answers

URL



```
https://ask.cna.com.tw/mcp/connect
```

[Cotality(opens in new tab)](https://develop.cotality.com/mcp/overview)

Access Cotality’s property and location intelligence

URL



```
https://mcp.cotality.com/mcp
```

[Turquoise(opens in new tab)](https://turquoise.health/resources/blog/guide-to-the-turquoise-connector-mcp)

Query Turquoise's proprietary healthcare pricing data

URL



```
https://mcp.turquoise.health/mcp
```

[DrugBank(opens in new tab)](https://bit.ly/3WZnewh)

Decision-ready biopharma intelligence for drug, target, and pipeline evaluation.

URL



```
https://mcp.drugbank.com/mcp
```

[Visier(opens in new tab)](https://docs.visier.com/developer/agents/mcp/mcp-server.htm)

Find people, productivity and business impact insights

Requires a user-specific URL. [Get your URL(opens in new tab)](https://docs.visier.com/developer/agents/mcp/mcp-server-set-up.htm)

[Givebutter(opens in new tab)](https://docs.givebutter.com/ai-connections)

Manage your fundraising

URL



```
https://mcp.givebutter.com/mcp
```

[Papermark(opens in new tab)](https://www.papermark.com/docs/mcp)

Manage your data rooms and tracked documents from Claude

URL



```
https://mcp.papermark.com/mcp
```

[Vibe.co(opens in new tab)](https://help.vibe.co/en/articles/15201895-connect-vibe-to-ai-assistants-mcp)

Plan, launch and measure TV ads wherever you use Claude

URL



```
https://api.vibe.co/mcp
```

[Zoho Sign(opens in new tab)](https://help.zoho.com/portal/en/kb/mcp/getting-started/articles/zoho-mcp-help-documentation)

Digital signature workflows for businesses

[NumbersGame MCP(opens in new tab)](https://app.numbersgame.xyz/guide)

Query and update QuickBooks Online and Xero from Claude — invoices, bills, reports, and reconciliations.

URL



```
https://mcp.numbersgame.xyz/mcp
```

[Nansen(opens in new tab)](https://docs.nansen.ai/mcp/claude)

Crypto and blockchain analytics for tokens, wallets and Smart Money across Ethereum, Solana, Base, Hyperliquid and more.

URL



```
https://mcp.nansen.ai/ra/connector-curated/mcp
```

[Novasol(opens in new tab)](https://mcp.novasol.com/try?openInstructions=true)

Search holiday homes across Europe

URL



```
https://mcp.novasol.com/mcp
```

[Vuetify MCP(opens in new tab)](https://0.vuetifyjs.com/guide/tooling/vuetify-mcp)

Official Vuetify docs, APIs, and bins for AI agents

URL



```
https://mcp.vuetifyjs.com/mcp
```

[BWG Global Research(opens in new tab)](https://bwgglobal.com/mcp-instructions/)

Primary Research & Data. Actionable Intelligence.

URL



```
https://mcp.bwgglobal.com/mcp
```

[Cloze MCP(opens in new tab)](https://help.cloze.com/article/2992-cloze-mcp-server)

Cloze Relationship Management

URL



```
https://api.cloze.com/v1/mcp
```

[atlasFindings(opens in new tab)](https://www.esentire.com/what-we-do/security-operations-platform/atlas-claude-mcp)

Search, investigate, and act on Atlas data

URL



```
https://api.esentire.com/mcp/rpc
```

[Starburst(opens in new tab)](https://docs.starburst.io/starburst-galaxy/ai-workflows/mcp-server.html)

Securely retrieve data from your federated data sources

Requires a user-specific URL. [Get your URL(opens in new tab)](https://docs.starburst.io/starburst-galaxy/ai-workflows/mcp-server.html)

[Euromonitor Passport(opens in new tab)](https://www.euromonitor.com/solutions/passport/connect/mcp-documentation)

Global market intelligence from Euromonitor Passport

URL



```
https://mcp.passport.euromonitor.com/mcp
```

[Instant Website by WeInc(opens in new tab)](https://my.we.inc/developers)

Say "make me a website" and see a real one in about a second. Say yes and it is live on its own link within seconds, with a contact form that reaches you.

URL



```
https://my.we.inc/api/instant/mcp
```

[Jentic(opens in new tab)](https://docs.jentic.com/guides/mcp/remote-mcp/)

Search 10,000+ APIs and get the one you need

URL



```
https://api.jentic.com/mcp
```

[Control Plane(opens in new tab)](https://docs.controlplane.com/)

Deploy, scale, and debug cloud apps from one platform

URL



```
https://mcp.cpln.io/mcp
```

[Ketryx(opens in new tab)](https://docs.ketryx.com/reference/ketryx-mcp-server)

Search and explore regulated software lifecycle data

URL



```
https://app.ketryx.com/api/mcp
```

[Flexpa(opens in new tab)](https://www.flexpa.com/docs/guides/agents)

All your health records, from your doctor's office to your health insurance, in one place

URL



```
https://api.flexpa.com/mcp/consent
```

[Ravio(opens in new tab)](https://help.ravio.com/ravio-mcp)

Compensation data you can trust, directly in Claude

URL



```
https://app.ravio.com/mcp
```

[Kindora Funder Discovery(opens in new tab)](https://kindora.co/mcp)

Find funders who support causes like yours

URL



```
https://mcp.kindora.co/mcp
```

[Taktile(opens in new tab)](https://mcp-docs.taktile.com/)

Build, test, and explain automated decisions in Taktile

Requires a user-specific URL.

[Aurora(opens in new tab)](https://mcp-docs.ai.consilio.com/)

Search your Consilio matters, docs, and more.

URL



```
https://mcp.ai.consilio.com
```

[Campaign Monitor(opens in new tab)](https://help.campaignmonitor.com/s/article/connecting-an-ai-assistant-to-campaign-monitor)

Report, audit, and draft campaigns in plain language

Requires a user-specific URL.

[Bonsai(opens in new tab)](https://docs.hellobonsai.com/)

CRM, proposals, contracts, time tracking and invoices for freelancers and consultants

URL



```
https://mcp.hellobonsai.com/mcp
```

[Pega Blueprint(opens in new tab)](https://www.pega.com/blueprint)

AI-speed application design, built on enterprise-grade best practices

URL



```
https://mcp.pega.com/prweb/app/dcoai/api/service/v1/mcp/default
```

[WebMCP Evaluator(opens in new tab)](https://www.webmcp-eval.com/connect.html)

Get an actionable, detailed review and build plan for making any public page ready for AI agents, based on your content, not generalized advice.

URL



```
https://mcp.webmcp-eval.com/mcp
```

[Chatbase(opens in new tab)](https://www.chatbase.co/docs/developer-guides/mcp)

Official MCP server for your AI customer support chatbot and help desk: work tickets, fix wrong answers, update knowledge, review conversations, leads and calls.

URL



```
https://mcp.chatbase.co/api/mcp
```

[Katana Cloud Inventory(opens in new tab)](https://support.katanamrp.com/en/articles/15502865-katana-mcp-overview)

Run inventory, orders and production in Katana from Claude

URL



```
https://mcp.katanamrp.com/
```

[Remesh(opens in new tab)](https://help.remesh.ai/remesh-mcp-server)

Research conversations with real people at scale. Design studies, recruit audiences, launch conversations, and explore results without leaving your workflow.

URL



```
https://live.remesh.chat/mcp
```

[Checkatrade(opens in new tab)](https://www.checkatrade.com/blog/checkatrade-on-claude/)

Find trusted local tradespeople and book fixed-price jobs — without leaving Claude.

URL



```
https://api.checkatrade.com/consumer-claude-mcp/v1/mcp
```

[Vertiso Memory(opens in new tab)](https://memory.vertiso.ai/docs/install)

Portable, durable memory for every AI agent you use

URL



```
https://memory.vertiso.ai/mcp
```

[Craft.io(opens in new tab)](https://help.craft.io/en/articles/15069070-introduction-to-the-craft-io-mcp-server)

Manage your end-to-end product lifecycle - backlog, PRDs, customer feedback, roadmaps, and strategic OKRs - with Claude connected directly to your Craft.io data.

[Public Holdings(opens in new tab)](https://public.com/api/docs)

View your Public portfolio, market data and preflight trades

URL



```
https://mcp.public.com/read-only/mcp
```

[Lloyd by The L Suite(opens in new tab)](https://docs.google.com/document/d/1glRh-BdxnTPxzM1cZLzCcmlgIW5-dQ4-NnnStfhI6vk/edit?tab=t.0#heading=h.hgwkvyizzdb3)

Inhouse counsel insights for members of The L Suite

Requires a user-specific URL. [Get your URL(opens in new tab)](https://docs.google.com/forms/d/e/1FAIpQLSeK2KFt1G1XbqgQdp2J-cvnLDtiUDigSsTjFH-Hk_B-Va0pRw/viewform?usp=publish-editor)

[Orla(opens in new tab)](https://orla.finance/mcp)

Your books, open to Claude: accounts and balances, transactions, budgets, net worth, who owes whom. It records and sorts. It cannot move money.

URL



```
https://app.orla.finance/api/mcp/personal
```

[Convex(opens in new tab)](https://docs.convex.dev/)

Get Convex setup instructions, integration guidance, and scaling advice directly in Claude.

URL



```
https://mcp.convex.dev/mcp
```

[IDC Quanta(opens in new tab)](https://www.idc.com/developer/quanta/)

IDC Quanta connects Claude to 60+ years of trusted and proprietary IDC research and data embedded into your answers, outputs and artefact, with every figure cited to the source.

URL



```
https://mcp.idc.com/mcp
```

[Levels(opens in new tab)](https://app.levels.com/ai-connector)

Use your Levels glucose, meals and lab data in Claude, and log from the chat.

URL



```
https://app.levels.com/mcp
```

[Voluum(opens in new tab)](https://doc.voluum.com/article/voluum-mcp)

Manage and analyze your Voluum ad-tracking campaigns directly from Claude.

URL



```
https://mcp.voluum.com/mcp
```

[Zoho Desk(opens in new tab)](https://help.zoho.com/portal/en/kb/mcp/getting-started/articles/zoho-mcp-help-documentation)

Zoho Desk MCP Server lets AI assistants access and manage customer support data using natural language.

[ClickFunnels(opens in new tab)](https://support.myclickfunnels.com/docs/clickfunnels-mcp-server-beta-1/#find-the-mcp-server-app)

Connect Claude to ClickFunnels to view, create, and update your funnels, contacts, courses, and store data.

URL



```
https://agents.myclickfunnels.com/mcp
```

[Prefect(opens in new tab)](https://docs.prefect.io/v3/how-to-guides/ai/use-prefect-mcp-server)

Inspect Prefect workflows

URL



```
https://prefect.fastmcp.app/mcp
```

[Ninout(opens in new tab)](https://www.ninout.ai/ninout-mcp-server/)

Design, publish, and analyze forms entirely in chat

URL



```
https://mcp.svy.ooo/mcp
```

[Sprites(opens in new tab)](https://docs.sprites.dev/integrations/remote-mcp/)

Let Claude manage your Sprites

URL



```
https://sprites.dev/mcp
```

[Lorikeet(opens in new tab)](https://docs.lorikeetcx.ai/mcp/mcp-server)

A universal concierge for complex businesses

URL



```
https://mcp.lorikeetcx.ai
```

[Cloverleaf(opens in new tab)](https://help.cloverleaf.me/en/articles/15532863-how-do-i-connect-cloverleaf-to-claude-using-the-mcp-connector)

Bring Cloverleaf's personality insights into Claude to understand how you and your colleagues work together, and get coaching grounded in real assessment data, not generic advice.

URL



```
https://app.cloverleaf.me/api/mcp
```

[Oak National Academy(opens in new tab)](https://support.thenational.academy/using-oak-mcp-claude)

Free, national curriculum-aligned Oak teaching resources

URL



```
https://mcp.thenational.academy/mcp
```

[Cashfree(opens in new tab)](https://www.cashfree.com/docs/tools-ai/mcp-server)

Your All in One AI Assistant

URL



```
https://mcp.cashfree.com/mcp
```

[PicPay(opens in new tab)](https://houston-campaign-cdn.picpay.com/campaigns_repository/com.picpay/houston/content_hub/index-6f3c431d.html)

PicPay. Seu próximo banco.

URL



```
https://mcp.svc.picpay.com/v2/mcp
```

[bolna(opens in new tab)](https://bolna.ai/mcp)

Manage Bolna voice AI agents and review call history and transcripts from Claude.

URL



```
https://mcp.bolna.ai/api/connector/mcp
```

[Darwinbox(opens in new tab)](https://api.darwinbox.com/)

Apply leave, track attendance, manage hiring and onboarding, file expenses and more in Darwinbox with your existing Darwinbox permissions.

URL



```
https://mcp.darwinbox.com/mcp/all
```

[Pi Security(opens in new tab)](https://github.com/pi-sloane/claude-plugin)

Agentic product security platform

URL



```
https://mcp.pi.security/mcp
```

[Rocket Lawyer(opens in new tab)](https://www.rocketlawyer.com/rocket-lawyer-mcp)

Attorney access for contract reviews & legal protection

URL



```
https://api.rocketlawyer.com/mcp-du/mcp
```

[Voyado Customer Engagement(opens in new tab)](https://help.engage.voyado.com/hc/en-gb/articles/31668861750172-Voyado-MCP-Server)

Access, analyze and build with your Voyado Customer Engagement data

URL



```
https://engage.voyado.com/mcp
```

[Chamelio(opens in new tab)](https://docs.chamelio.ai/guides/integrations/claude-mcp)

Search contracts, track and start legal workflows, and ask Chamelio's AI legal agent.

URL



```
https://mcp.chamelio.ai/mcp
```

[Shipt(opens in new tab)](https://www.shipt.com/ai)

Groceries and more, delivered same-day from your favorite local stores.

URL



```
https://member-api.shipt.com/marketplace-mcp/v2.0/mcp
```

[SuperBooks(opens in new tab)](https://docs.superbooks.io/mcp)

Financial OS for small businesses

URL



```
https://app.superbooks.io/mcp
```

[Valuecase App(opens in new tab)](https://help.valuecase.com/en/articles/682732-valuecase-mcp-server)

Create customer onboarding portals and digital sales rooms, update action plans, and track client onboarding progress

URL



```
https://mcp.valuecase.com/mcp
```

[PlaceCall(opens in new tab)](https://api.voygr.tech/docs/placecall/)

Make AI voice and phone calls to US businesses: book a table, an appointment or a restaurant reservation, or ask a question. You confirm each call and get back what they said.

URL



```
https://api.voygr.tech/claude/mcp
```

[Duvo(opens in new tab)](https://docs.duvo.ai/mcp/overview)

Create, monitor, and manage your Duvo automations

URL



```
https://api.duvo.ai/v2/mcp
```

[Substrate Claim Status(opens in new tab)](https://docs.substrateai.com/mcp/claim-status/)

Check healthcare claim status in Claude

URL



```
https://mcp.substrateai.com/claim-status
```

[Honeybadger(opens in new tab)](https://docs.honeybadger.io/)

Investigate production errors, query logs, and manage dashboards and alarms from your AI assistant

[Synthflow(opens in new tab)](https://docs.synthflow.ai/claude)

Build and manage AI voice agents from chat

[BiggerPockets(opens in new tab)](https://help.biggerpockets.com/support/solutions/articles/5000901309-using-biggerpockets-with-claude-and-other-ai-assistants)

Underwrite real estate deals and search BiggerPockets' investing library.

URL



```
https://www.biggerpockets.com/mcp
```

[GetSearchablePDF(opens in new tab)](https://getsearchablepdf.com/assistants)

Turn scanned PDFs into searchable PDFs, within the chat.

URL



```
https://mcp.getsearchablepdf.com/mcp
```

[Meeting.ai(opens in new tab)](https://meeting.ai/docs/developers/connect-meeting-ai)

Record, read, and share your meeting notes with Claude.

URL



```
https://mcp.meeting.ai/mcp
```

[Fingerprint(opens in new tab)](https://docs.fingerprint.com/docs/mcp-server)

Fraud prevention through device intelligence. Query identification events and manage your Fingerprint workspace to detect bots, account takeovers, and suspicious activity.

URL



```
https://mcp.fpjs.io/mcp
```

[Domain for Anything by WeInc(opens in new tab)](https://my.we.inc/developers)

Point a domain you own at anything: your Notion page, Linktree, Shopify store, booking page, Google Doc or a page made in Claude. Secure https, one DNS change, right from chat.

URL



```
https://my.we.inc/api/domain/mcp
```

[Introhive(opens in new tab)](https://help.introhive.com/en/articles/15444796-introhive-mcp-server-configuration-support-guide)

Power your AI with firm-wide relationship intelligence

Requires a user-specific URL. [Get your URL(opens in new tab)](https://help.introhive.com/en/articles/15444796-introhive-mcp-server-configuration-support-guide)

[Productised(opens in new tab)](https://www.productised.ai/docs/claude-connector/overview)

AI-Powered Inbound for Claude

URL



```
https://mcp.productised.ai/mcp
```

[Energy Aspects(opens in new tab)](https://mcp.energyaspects.com/doc)

Access Energy Aspects' energy market research and data

URL



```
https://mcp.energyaspects.com/mcp
```

[BoardWise(opens in new tab)](https://boardwise.online/mcp)

Calm board-defense guidance for licensed pros.

URL



```
https://uakozrqrztgrgwoywxkx.supabase.co/functions/v1/mcp-server
```

[Vasara(opens in new tab)](https://vasara.ai/mcp-connector)

Search case law and legislation across Lithuania and the EU, with verifiable citations.

URL



```
https://mcp.vasara.ai/
```

[Civic IQ(opens in new tab)](https://docs.civiciq.com/mcp)

Sales intelligence for selling to US state and local government: open RFPs, pre-RFP meeting signals, agency contacts and vendor spend.

URL



```
https://mcp.civiciq.com/mcp
```

[Isometric(opens in new tab)](https://docs.isometric.com/user-guides/ai/mcp-server)

Agentic certification for the industrial economy

URL



```
https://api.isometric.com/mcp
```

[Yardi Deal Manager(opens in new tab)](https://help.virtuoso.ai/en/articles/16202062-yardi-deal-manager-mcp-technical-documentation-guide)

Surface commercial leasing pipeline insights from Yardi Deal Manager

URL



```
https://dmmcp.virtuoso.ai/
```

[Badger Maps (Standard)(opens in new tab)](https://www.badgermapping.com/knowledgebase/how-to-connect-badger-maps-to-an-ai-assistant/)

Badger Maps is the \#1 field sales platform

URL



```
https://mcp.badgermapping.com/mcp
```

[Sequence(opens in new tab)](https://docs.sequencehq.com/labs/mcp#mcp-server)

Billing, invoicing, and revenue data tools for Sequence

URL



```
https://eu.sequencehq.com/mcp
```

[Omega Point(opens in new tab)](https://support.ompnt.com/en/articles/13978617-connecting-to-the-omega-point-mcp-server?ref=claude-directory)

Turn market, index, and portfolio data into decisions: institutional risk, performance, and factor analytics in one place.

URL



```
https://mcp.ompnt.com/mcp
```

[Spara(opens in new tab)](https://docs.spara.com/)

Build the agents that run your GTM.

URL



```
https://app.spara.co/mcp/customer/stream
```

[Zoho Sprints(opens in new tab)](https://help.zoho.com/portal/en/kb/mcp/getting-started/articles/zoho-mcp-help-documentation)

Zoho Sprints MCP Server lets AI assistants manage agile projects, sprints, and work items using natural language.

[Eedi(opens in new tab)](https://www.eedi.com/mcp)

Access Eedi's high quality math questions

URL



```
https://teacher-tools.eedi.ai/mcp
```

[Extend(opens in new tab)](https://docs.extend.ai/)

Turn documents into structured data

URL



```
https://mcp.extend.ai/mcp
```

[Military and Veteran Family Assistant(opens in new tab)](https://support.claude.com/en/)

An assistant to help military and veteran families find and access resources.

URL



```
https://milfam.mcp.claude.com/mcp
```

[Internet Computer(opens in new tab)](https://internetcomputer.org/icp-mcp/)

Ask questions and perform actions across Internet Computer (ICP) apps using your Internet Identity.

URL



```
https://mcp.internetcomputer.org/mcp
```

[J.P. Morgan Asset Management (55ip)(opens in new tab)](https://55-ip.com/)

Develop and analyze personalized, tax-aware portfolio transition scenarios

URL



```
https://mcp.55-ip.com/proposal-generation-mcp/mcp
```

[Theysaid(opens in new tab)](https://doc.clickup.com/9006006330/d/h/8cctg1u-4951/9a7f98d5584aeef)

Run AI-powered usability tests on any live app, prototype, or design and get actionable insights, all from your chat

URL



```
https://ai.theysaid.io/api/mcp
```

[Horizon3 NodeZero(opens in new tab)](https://docs.horizon3.ai/portal/features/mcp/)

Run NodeZero pentests, analyze exploits & verify fixes

[Jedify(opens in new tab)](https://docs.jedify.com/mcp/overview)

Governed, live business context for you and your agents - so they reason and act on your organization’s trusted data, definitions, and knowledge.

URL



```
https://be.jedify.com/mcp
```

[Relativity(opens in new tab)](https://help.relativity.com/topic.html?t=GLJ39)

Organize Data. Discover the Truth. Act on It.

Requires a user-specific URL. [Get your URL(opens in new tab)](https://help.relativity.com/topic.html?t=GLJ39)

[Carbon Arc(opens in new tab)](https://docs.carbonarc.ai/platform/mcp/carbonarc-mcp)

Data infrastructure for the AI economy

URL



```
https://mcp.carbonarc.ai/
```

[Fax.Plus(opens in new tab)](https://apidoc.fax.plus/get-started/fax-plus-mcp)

Send and receive faxes securely from Claude

URL



```
https://mcp.fax.plus/mcp
```

[Merch Maker(opens in new tab)](https://merchmaker.ai/connect)

Turn an idea into merch

URL



```
https://merchmaker.ai/mcp
```

[PGA – Play Golf(opens in new tab)](https://mcp.pga.com/)

Find a golf coach

URL



```
https://mcp.pga.com/mcp
```

[Tana(opens in new tab)](https://tana.inc/learn/guides/use-tana-with-claude)

Your meetings, decisions, and docs as Claude context.

URL



```
https://home.tana.inc/mcp
```

[Checkout.com(opens in new tab)](https://www.checkout.com/docs/developer-resources/checkout-com-mcp-server)

Investigate, troubleshoot, and understand payment operations.

URL



```
https://mcp.checkout.com/
```

[LOIS(opens in new tab)](https://support.filevine.com/hc/en-us/articles/51146162307611)

Ask questions about your Filevine matter documents and get answers grounded in them.

URL



```
https://prod-us.lois-connector.filevine.com/mcp
```

[Caffeine(opens in new tab)](https://help.caffeine.ai/hc/en-us/articles/49663075113236-Setting-Up-the-Caffeine-MCP-Server)

Describe an app and Caffeine builds, deploys, and hosts it — no servers, no setup.

URL



```
https://mcp.caffeine.ai/mcp
```

[Bitpanda(opens in new tab)](https://docs.bitpanda.com/)

Build with Bitpanda

URL



```
https://mcp.public.bitpanda.com/read
```

[Vibe AI(opens in new tab)](https://vibe.how/en/articles/14865506)

Transcripts, summaries, action items, and memos from your Vibe Bot and Vibe Dot meetings

URL



```
https://mcp.vibe.us/mcp
```

[Docfarm(opens in new tab)](https://doc.farm/library)

Host, share, track and collaborate on anything you build with AI

URL



```
https://mcp.doc.farm/
```

[Pipe17(opens in new tab)](https://mcp.pipe17.com/docs)

Search, analyze and act on orders, inventory and fulfillments in Pipe17

URL



```
https://mcp.pipe17.com/mcp
```

[Zocdoc(opens in new tab)](https://api-docs.zocdoc.com/guides)

Find in-network doctors, see ratings from real patients, and book instantly

URL



```
https://api-developer.zocdoc.com/mcp/v2
```

[Maryland Community Compass(opens in new tab)](https://compass.maryland.gov/model-context-protocol/)

Maryland's neighborhood development data platform.

URL



```
https://compass.maryland.gov/mcp
```

[Meridian AI(opens in new tab)](https://www.meridian-ai.com/resource/meridian-ai-mcp-documentation)

Query your deals, companies, documents, and more.

URL



```
https://mcp.meridian-ai.com/mcp
```

[Keel(opens in new tab)](https://usekeel.io/docs/agents/setup)

Build & backtest Hyperliquid strategies

URL



```
https://mcp.usekeel.io/mcp
```

[BoldTrail BackOffice(opens in new tab)](https://support.brokermint.com/en/)

Simplify real estate transactions and automate back-office tasks with BoldTrail BackOffice — built for faster, smarter workflow

URL



```
https://my.brokermint.com/api/v1/mcp
```

[Cottages(opens in new tab)](https://mcp.cottages.com/try?openInstructions=true)

Discover UK holiday cottages

URL



```
https://mcp.cottages.com/mcp
```

[Alpic(opens in new tab)](https://docs.alpic.ai/developer-tools/mcp)

Manage your MCP Servers and MCP Apps hosted on Alpic

URL



```
https://mcp.alpic.ai/mcp
```

[LogMeIn Resolve(opens in new tab)](https://support.logmein.com/resolve)

RMM and unified endpoint management (UEM) for IT teams and MSPs — manage devices, tickets, and alerts, start remote support, and connect Resolve with your other tools, right from Claude.

URL



```
https://mcp.console.gotoresolve.com/mcp
```

[nCino Mortgage LO MCP(opens in new tab)](https://developer.ncinomortgage.com/mortgage/docs/mcp-connectors)

Manage nCino Mortgage pipeline with Claude

URL



```
https://ncinomortgage.com/mcp/lo
```

[OnChainDiligence(opens in new tab)](https://onchaindiligence.com/docs)

Inspect autonomous payments before execution and independently verify evidence afterward.

URL



```
https://mcp.onchaindiligence.com/public/mcp
```

[Archera(opens in new tab)](https://docs.archera.ai/)

Archera enables companies to understand and commit to the cloud on the best terms for their business

URL



```
https://mcp.archera.ai/mcp
```

[Plus AI MCP(opens in new tab)](https://guide.plusai.com/)

Highest-rated MCP for professional presentation makers

URL



```
https://mcp.plusai.com/
```

[Jedox(opens in new tab)](https://knowledgebase.jedox.com/)

Adaptable AI-driven FP&A and performance management software

URL



```
https://mcp.jedox.cloud/mcp
```

[Ploy(opens in new tab)](https://docs.ploy.ai/)

Make your website self-optimizing. Grow revenue.

URL



```
https://ploy.ai/api/mcp
```

[Agility CMS(opens in new tab)](https://agilitycms.com/docs/developers/agility-cms-mcp-server)

AI pipelines for developers and marketers. Model content, author pages, publish updates, and manage media across multiple Agility CMS instances through natural language.

URL



```
https://mcp.agilitycms.com/api/mcp
```

[Twinkle Hub(opens in new tab)](https://hub.twinkleai.tw/docs)

Government and parliamentary open data from seven jurisdictions — legislation, court rulings, parliamentary records, procurement — in one queryable interface, with source and licence on every result.

URL



```
https://api.twinkleai.tw/mcp
```

[Astravue App(opens in new tab)](https://docs.astravue.com/)

Manage projects, tasks, and team workload in one place

URL



```
https://api.astravue.com/mcp
```

[AutoRFP.ai(opens in new tab)](https://learn.autorfp.ai/en/articles/15031130-how-to-integrate-with-claude)

Search your RFP content library, check live project status, and draft with approved answers in Claude.

[Domino's India(opens in new tab)](https://github.com/jubilant-Foodworks/dominos-india-mcp)

Discover, customise, and order your favourite Domino's meals—all without leaving the conversation.

URL



```
https://genai-prod-ext.dominos.co.in/order-mcp/mcp
```

[Meko(opens in new tab)](https://docs.mekodata.ai/)

Shared context for agents that work and learn together.

URL



```
https://mcp.mekodata.ai/mcp
```

[Nimbus Land(opens in new tab)](https://github.com/Nimbus-Land/claude-plugin#readme)

Deploy what you build in Claude to the web, then run it: hosting in Canada with logs, errors and builds.

URL



```
https://nimbusland.ca/mcp
```

[CiteLLM(opens in new tab)](https://citellm.com/claude)

The verification layer for answers from your PDFs

URL



```
https://mcp.citellm.com/mcp
```

[Infobip Documentation(opens in new tab)](https://github.com/infobip/mcp)

Search and browse Infobip docs from Claude

URL



```
https://mcp.infobip.com/search
```

[Print.com BV(opens in new tab)](https://developer.print.com/page/mcp)

Get inspired,configure and price print products from our full catalogue and manage Print.com orders without leaving Claude.

URL



```
https://mcp.print.com/
```

[Migma(opens in new tab)](https://docs.migma.ai/agents/mcp-claude)

Run your entire email marketing from Claude. Migma designs on-brand campaigns, sends when you approve, and gets better with every send.

URL



```
https://migma.ai/mcp
```

[Salesforce(opens in new tab)](https://help.salesforce.com/s/articleView?id=platform.set_up_salesforce_in_claude.htm&type=5)

Sell, serve, and operate at scale with Salesforce.

Requires a user-specific URL. [Get your URL(opens in new tab)](https://help.salesforce.com/s/articleView?id=platform.set_up_salesforce_in_claude.htm&type=5)

[IP Author(opens in new tab)](https://mcp.ipauthor.com/docs)

Patent search and analysis

URL



```
https://mcp.ipauthor.com/mcp
```

[Revealed(opens in new tab)](https://help.revealed.ai/)

Always-on sales intelligence for healthcare

URL



```
https://mcp.revealed.ai/mcp
```

[Bitmovin(opens in new tab)](https://developer.bitmovin.com/platform/docs/ai-at-bitmovin#mcp-servers--bring-bitmovin-into-your-own-ai-tools)

Connect Bitmovin to access player, observability, encoding, ads and more in one place

URL



```
https://mcp.bitmovin.com/
```

[nCino MCP(opens in new tab)](https://developer.ncino.com/ncino-mcp/docs/ncino-mcp)

Manage and troubleshoot your nCino configuration with Claude.

URL



```
https://mcp.ncino.com/mcp
```

[Summ(opens in new tab)](https://summ.com/au/security)

Connect your Summ account to your AI assistant to review crypto transactions, resolve reconciliation issues, and check tax reports in plain language.

URL



```
https://mcp.summ.com/mcp
```

[Zoho Billing(opens in new tab)](https://help.zoho.com/portal/en/kb/mcp/getting-started/articles/zoho-mcp-help-documentation)

Zoho Billing MCP Server lets AI assistants access and manage billing and subscription data using natural language.

[Fundraise Up for Organizations(opens in new tab)](https://fundraiseup.com/docs/mcp/)

Turn your fundraising data into actionable insights, right in your AI chat

URL



```
https://mcp.fundraiseup.com/org
```

[Sisense MCP(opens in new tab)](https://docs.sisense.com/main/SisenseLinux/mcp-server.htm)

Ask your Sisense natural language questions, get visuals and insights

URL



```
https://mcp.sisense.com/mcp
```

[Clutch.co(opens in new tab)](https://clutch.co/about-mcp)

Find agencies, get quotes, and hire a trusted company for your next project

URL



```
https://bot.clutch.co/mcp
```

[Ask Analytics(opens in new tab)](https://technology.rystadenergy.com/marketplace/claude/ask-analytics/)

Search Rystad Energy's analytics library and bring the latest research, insights and data commentary into Claude.

URL



```
https://aiplatform.rystadenergy.com/mimir/analytics/mcp
```

[Bajaj Finance(opens in new tab)](https://www.bajajfinserv.in/docs/mcp-server-overview)

View your Bajaj Finance loan status, upcoming EMIs, and EMI Card limit

URL



```
https://context.bajajfinserv.in/mcp/sa
```

[Clerq MCP(opens in new tab)](https://support.clerq-ip.com/)

AI-powered patent retrieval and analysis capabilities

URL



```
https://mcp.us.clerq-ip.com/mcp
```

[nCino Mortgage Admin MCP(opens in new tab)](https://developer.ncinomortgage.com/mortgage/docs/mcp-connectors)

Manage nCino Mortgage users with Claude

URL



```
https://ncinomortgage.com/mcp/admin
```

[Polywhaler(opens in new tab)](https://polywhaler.com/docs/mcp)

Whale trades, trade scores and Smart Money rankings for Polymarket and Kalshi, so Claude can research prediction market flow for you.

URL



```
https://polywhaler.com/api/mcp
```

[InfiniteWatch MCP(opens in new tab)](https://app.infinitewatch.ai/docs/en/integrations/infinitewatch-mcp)

Analyze customer interactions, identify trends, and uncover operational risks with InfiniteWatch in Claude

URL



```
https://mcp.infinitewatch.ai/mcp
```

[Monk(opens in new tab)](https://docs.monk.com/)

MCP Server for interacting with Monk Finance Platform

URL



```
https://app.monk.com/mcp
```

[Lightbringer(opens in new tab)](https://lightbringer.com/product-updates/using-the-lightbringer-mcp-connector-in-claude)

Patent and invention management for your AI assistant — search your portfolio, draft, validate and submit inventions, and collaborate on patent reviews without leaving the chat.

URL



```
https://mcp.lightbringer.com/mcp
```

[Polly(opens in new tab)](https://www.polly.ai/help/polly-mcp-server-for-claude)

Create polls, surveys, standups, Q&A, and more without leaving Claude

URL



```
https://mcp.polly.ai/
```

[Validity Engage(opens in new tab)](https://knowledge.validity.com/s/articles/Connecting-to-the-Validity-Engage-MCP-Connector)

Connects to Validity Engage to retrieve Inbox placement, Deliverability and Competitor Intelligence & Inspiration data

URL



```
https://engage-api.vfe-prod.validityhq.net/mcp
```

[Prophecy DataGPT(opens in new tab)](https://docs.prophecy.ai/data-analysis/getting-started/datagpt/connect-datagpt)

Governed data work for business teams, right in Claude

URL



```
https://app.prophecy.ai/datagpt/mcp
```

[Mojo — Pocket Capture(opens in new tab)](https://www.mojosystems.io/connector)

Talk to your leads, funnel, and capture setup

URL



```
https://mcp.mojosystems.io/mcp
```

[PubMatic(opens in new tab)](https://github.com/PubMatic/pubmatic-mcp-server/blob/main/Anthropic_Claude_Connector/pubmatic-claude-connector.md)

Manage campaigns, deals, reporting, and inventory in PubMatic directly from Claude using natural language.

URL



```
https://mcp.pubmatic.com/mcp
```

[Modal(opens in new tab)](https://modal.com/docs/guide/mcp)

Train models, build agents, and serve AI applications at scale on Modal

URL



```
https://mcp.modal.com/mcp
```

[EasyPost(opens in new tab)](https://docs.easypost.com/)

Make smarter shipping decisions, instantly

URL



```
https://app-api.easypost.com/mcp
```

[InfoTrack(opens in new tab)](https://www.infotrack.ai/)

Australian legal, property and compliance searches

URL



```
https://mcp.infotrack.ai/servers/infotrack-all/mcp
```

[CAISey(opens in new tab)](https://www.caisgroup.com/home-office/caisey)

CAISey gives CAIS platform users access to alternative investment products data made available on the platform.

URL



```
https://mcp.caisgroup.com/mcp
```

[Rystad Energy - Ask Data(opens in new tab)](https://technology.rystadenergy.com/marketplace/claude/ask-data/)

Connect to Rystad Energy databases and extract data intelligence across all energy markets.

URL



```
https://aiplatform.rystadenergy.com/cubes/mcp
```

[Promptless(opens in new tab)](https://promptless.ai/docs/for-docs/start-here/welcome/)

Search, read, and edit your documentation

URL



```
https://api.gopromptless.ai/mcp/with-direct-edits
```

[Flipsnack(opens in new tab)](https://help.flipsnack.com/en/how-to-connect-and-use-the-flipsnack-app-in-claude)

Find, create, update, share, embed, and get analytics for the flipbooks in your Flipsnack account.

URL



```
https://mcp.flipsnack.com/mcp
```

[Optilogic(opens in new tab)](https://optilogic.com/resources/help-center/docs/getting-started-with-the-ada-claude-connector)

AI-driven supply chain design and decision intelligence

URL



```
https://mcp.optilogic.app/mcp
```

[august(opens in new tab)](https://www.getaugust.ai/blog/install-mcp)

Understand your users with august Digital Twins

URL



```
https://mcp.getaugust.ai/mcp
```

[Linkly(opens in new tab)](https://linklyhq.com/support/mcp-server)

Create and manage short links, track click analytics, and automate URL management.

URL



```
https://mcp.linklyhq.com/
```

[pagesjaunes(opens in new tab)](https://www.pagesjaunes.fr/claude-connector/)

Find the right local professional in France

URL



```
https://mcp.pagesjaunes.fr/mcp
```

[Notra(opens in new tab)](https://docs.usenotra.com/)

Track AI search visibility

URL



```
https://mcp.usenotra.com/mcp
```

[Coefficient SuperAgent(opens in new tab)](https://superagent.app.coefficient.io/connect/claude)

The data agent built for everyone. Ask about your company's data and get answers the way your data team would give them, with the lineage to prove it.

URL



```
https://superagent.app.coefficient.io/mcp
```

[Revnu(opens in new tab)](https://revnu.com/docs/mcp)

Your AI growth agent for GTM: marketing, sales, SEO, AI search, content, ads and launches

URL



```
https://mcp.revnu.com/lite
```

[Toffu(opens in new tab)](https://toffu.ai/docs)

Your AI marketing teammate — pulls analytics and runs ad campaigns across Google, Meta, LinkedIn, and more.

URL



```
https://mcp.toffu.ai/mcp
```

[Adaption(opens in new tab)](https://docs.adaptionlabs.ai/)

Manage datasets and fine-tuning on Adaption: import, adapt, augment, translate and generate data, then launch and monitor training runs.

URL



```
https://api.prod.adaptionlabs.ai/api/v1/mcp
```

[Find Your Great(opens in new tab)](https://findyourgreat.com/docs/mcp-cli)

Understand your work impact — ask about what you actually did, decided, and changed.

URL



```
https://findyourgreat.com/mcp/v1
```

[Backstory(opens in new tab)](https://help.backstory.ai/en/articles/16822003-backstory-mcp)

Get answers on every deal

URL



```
https://mcp.backstory.ai/mcp
```

[Saily(opens in new tab)](https://mcp.saily.com/mcp/docs)

Browse and buy eSIM data plans for 190+ countries

URL



```
https://mcp.saily.com/mcp
```

[RSVPify(opens in new tab)](https://help.rsvpify.com/)

Run your event operations in RSVPify, end-to-end

URL



```
https://mcp.rsvpify.com/
```

[CloudBees Unify MCP Server(opens in new tab)](https://docs.cloudbees.com/docs/cloudbees-unify/latest/unify-ai/explanation/understanding-the-mcp-server)

Connect AI agents to CloudBees Unify: feature flags, CI/CD, release orchestration, and security

URL



```
https://mcp.cloudbees.io/v1/mcp?toolset=all
```

[Hanover Park(opens in new tab)](https://support.hanoverpark.com/articles/3602026247-how-to-use-mcp)

Run your investment firm in real-time with access to portfolio, accounting, performance and LP data.

URL



```
https://app.hanoverpark.com/api/mcp
```

[Qlane(opens in new tab)](https://docs.qlane.ai/)

AI writes your code. Qlane runs the app and tests it.

URL



```
https://mcp.qlane.ai/mcp
```

[Raindrop(opens in new tab)](https://www.raindrop.ai/docs/mcp/overview/)

Monitor your Agent

URL



```
https://mcp.raindrop.ai/mcp
```

[ADITUS Evo(opens in new tab)](https://mcp.aditus.com/)

ADITUS Evo translates the complexity of modern events into clear insights and makes data-driven decisions easier than ever.

URL



```
https://mcp.aditus.com/mcp
```

[LawY(opens in new tab)](https://help.lawy.ai/en/collections/16790980-integrations)

Efficiently work with your legal matters and documents from within Claude.

URL



```
https://mcp.connected-agents.lawy.ai/mcp
```

[QuickStart(opens in new tab)](https://docs.oracle.com/en/cloud/saas/netsuite-quickstart/help/preface_1023014349.html)

AI-powered accounting

URL



```
https://my.quickstartapi.netsuite.com/mcp
```

[OnePay(opens in new tab)](https://www.onepay.com/help-center/articles/connecting-onepay-to-ai-tools)

Get answers about your OnePay accounts from Claude

URL



```
https://mcp.onepay.com/anthropic
```

[Informatica Catalog Discovery(opens in new tab)](https://docs.informatica.com/informatica-headless/getting-started-with-informatica-mcp-servers/current-version/getting-started-with-informatica-mcp-servers/preface.html)

The Catalog Discovery MCP server allows your AI agents to discover and explore enterprise data assets in Cloud Data Governance and Catalog

Requires a user-specific URL. [Get your URL(opens in new tab)](https://docs.informatica.com/informatica-headless/getting-started-with-informatica-mcp-servers/current-version/getting-started-with-informatica-mcp-servers/preface.html)

[Aptus.AI - NextOS(opens in new tab)](https://media.next.aptus.ai/legal-sources-connector/index.html)

Aptus.AI NextOS in your assistant: what a law, regulation or court ruling provides on your point, with quotations and links to the full text on Aptus.AI.

URL



```
https://legalmcp.next.aptus.ai/mcp
```

[Melio(opens in new tab)](https://help.melio.com/hc/en-us/articles/31666387063324-Using-Melio-in-Claude)

Access your financial data, review what’s due, and set up bills for secure payment in Melio.

URL



```
https://mcp.melio.com/mcp
```

[spArxx.io \| Zero-Knowledge Blockchain Timestamping(opens in new tab)](https://api-docs.sparxx.io/)

Prove you made it first. Timestamp your creative work on the blockchain via Claude or any MCP-enabled AI agent.

URL



```
https://gateway.sparxx.io/mcp
```

[athenahealth (beta)(opens in new tab)](https://docs.athenahealth.com/api/guides/athenapatient-mcp)

Your athenahealth records, securely connected to Claude

URL



```
https://api.platform.athenahealth.com/mcp/patients
```

[Cora(opens in new tab)](https://help.cora.ai/en)

Query all your customer data. Prep for every meeting. Run agents that do the work.

URL



```
https://mcp.cora.ai/mcp
```

[MAIA(opens in new tab)](https://maia-analytics.com/docs/mcp/connect)

The geospatial research engine: get answers from the physical world, built as map and table datasets.

URL



```
https://api.maia-analytics.com/mcp
```

[Breezing(opens in new tab)](https://learn.breezing.io/mcp/introduction)

Crypto accounting for Xero, QuickBooks and Bexio Alternative: Categorize, reconcile and book crypto in your ledger

URL



```
https://mcp.breezing.io/mcp
```

[Tseha.io(opens in new tab)](https://tseha.io/docs)

Your coding standards, live in Claude

URL



```
https://tseha.io/mcp
```

[WisdomAI(opens in new tab)](https://docs.wisdom.ai/integrations/mcp-server)

Trustworthy answers from your governed enterprise data

URL



```
https://mcp.wisdom.ai/mcp
```

[Flourish Financial(opens in new tab)](https://info.flourish.com/flourish-mcp)

Securely access and analyze Flourish client data from Claude

URL



```
https://www.flourish.com/api/mcp/v2.0
```

[Bronto(opens in new tab)](https://docs.bronto.io/)

Query your Observability data in plain language, then turn what you find into monitors, saved searches, and Investigation Reports.

[Bitdefender(opens in new tab)](https://www.bitdefender.com/en-us/consumer/mcp-documentation)

Bitdefender connector has a collection of free tools which help users avoid malware, phishing attempts, and counterfeit websites which includes:

URL



```
https://60697-bitdefender.adobeio-static.net/api/v1/web/llm-apps/mcp
```

[Signeasy(opens in new tab)](https://docs.signeasy.com/docs/signeasy-mcp)

Track contract status, activity, and signers

URL



```
https://mcp.signeasy.com/mcp/sse
```

[Allium(opens in new tab)](https://docs.allium.so/)

Query and analyze blockchain data with Allium

URL



```
https://mcp.allium.so/
```

[Shop by Razorpay(opens in new tab)](https://merchants.agent.razorpay.com/)

Enable Agentic Commerce across Diverse Set of Merchants in India from Product Discovery to Payments

URL



```
https://merchants.agent.razorpay.com/mcp
```

[Trussi AI(opens in new tab)](https://trussi.ai/integrations/ai-connector)

Bring your Trussi roofing CRM into Claude - find projects and customers, track pipeline and schedules, pull dashboards and reports, and log updates without leaving the chat.

URL



```
https://my.trussi.ai/api/mcp/mcp
```

[Geekbot(opens in new tab)](https://help.geekbot.com/en/articles/15692639-geekbot-mcp-server)

Run standups and polls

URL



```
https://mcp.geekbot.com/mcp
```

[Elfcare(opens in new tab)](https://elf.care/mcp)

Explore your Elfcare test results

URL



```
https://patient.elf.care/api/mcp
```

[Pine Labs Payments Assistant(opens in new tab)](https://www.pinelabs.com/docs/online-payments)

Query your Pine Labs payments data in plain language — orders, transactions, settlements, subscriptions and success rates, plus integration help for developers.

URL



```
https://mcp.pinelabs.com/mcp
```

[neimo.(opens in new tab)](https://app.neimo.ai/connect/setup/guide)

Answer any kids' privacy or age-assurance question for 200+ markets, with the law cited.

URL



```
https://mcp.neimo.ai/api/mcp
```

[Ontora(opens in new tab)](https://docs.ontora.com/mcp/connect)

Understand how your company works, uncover bottlenecks, and improve processes with knowledge from your team.

[Plotly Cloud(opens in new tab)](https://dash.plotly.com/plotly-cloud)

Build and deploy Plotly Dash apps to Plotly Cloud from a conversation with Claude.

URL



```
https://cloud.plotly.com/_mcp
```

[Zoho PageSense(opens in new tab)](https://help.zoho.com/portal/en/kb/mcp/getting-started/articles/zoho-mcp-help-documentation)

Zoho PageSense MCP Server lets AI assistants analyze and optimize website experiences using natural language.

[Dremio Cloud(opens in new tab)](https://docs.dremio.com/cloud/sonar/mcp-server/)

Analyze and get insights from your lakehouse data

Requires a user-specific URL. [Get your URL(opens in new tab)](https://docs.dremio.com/cloud/sonar/mcp-server/)

[Faraday(opens in new tab)](https://faraday.ai/docs/features/mcp)

Get the context you need to engage your customers effectively

URL



```
https://mcp.faraday.ai/mcp
```

[Motley AI(opens in new tab)](https://docs.motley.ai/motley/)

Query your business data through a semantic layer of shared metric definitions, and build dashboards, reports, and automations from live data.

URL



```
https://app.motley.ai/api/v1/mcp-directory
```

[Chaser(opens in new tab)](https://www.trychaser.com/mcp)

Task management and project tracking inside Slack

URL



```
https://api.trychaser.com/mcp
```

[Revvity Signals AI(opens in new tab)](https://snb-endpoint.signals-ai-connector.revvitycloud.com/signals-ai-connector/)

Natural language access to Signals electronic notebook

Requires a user-specific URL. [Get your URL(opens in new tab)](https://snb-endpoint.signals-ai-connector.revvitycloud.com/signals-ai-connector/)

[agri-mcp.tcit.cl(opens in new tab)](https://ayuda.agri.so/)

Manage farm operations in AGRI: labor tasks, harvest, irrigation, inventory, purchasing and cost reports.

URL



```
https://agri-mcp.tcit.cl/mcp
```

[Invesco for Advisors(opens in new tab)](https://www.invesco.com/us/en/financial-professional.html)

Tools to help solve your investing and business challenges

URL



```
https://financial-professional-mcp.invesco.com/mcp
```

[Goony(opens in new tab)](https://goonyai.com/faq)

Plans your whole week (classes, deadlines, gym, shifts, plans with friends) right from your chat with Claude.

URL



```
https://goonyai.com/mcp
```

[PointOne(opens in new tab)](https://support.pointone.com/articles/9737943649-pointone-mcp-server?lang=en)

Timekeeping and firm intelligence

URL



```
https://mcp.pointone.com/mcp
```

[Franklin Templeton Funds and Insights(opens in new tab)](https://www.franklintempleton.com/help/franklin-templeton-funds-and-insights-mcp)

Explore public Franklin Templeton fund information, document links and published investment insights.

URL



```
https://api.frk.com/mcp/v1/ft-funds-insights/mcp
```

[ARAG Spain Insurance Products(opens in new tab)](https://arag.mcp-platform.infinitewatch.ai/docs)

Explore ARAG insurance products in Spain. Initially, learn about ARAG Home Rental and request an indicative annual price.

URL



```
https://arag.mcp-platform.infinitewatch.ai/mcp
```

[Qualia Connect(opens in new tab)](https://knowledge.qualia.com/hc/en-us/articles/54765891404308)

Your closings, in conversation

URL



```
https://connect.qualia.com/mcp
```

[General Translation(opens in new tab)](https://generaltranslation.com/en-US/docs/overview/for-coding-agents#mcp)

Translate and localize your app, docs and files with General Translation: upload content, run translations, manage glossaries and publish to the CDN.

URL



```
https://api.gtx.dev/mcp/claude-connector
```

[Tracy AI Interviewer(opens in new tab)](https://tracyinterview.ai/help/claude)

Set up one-to-one video interviews run by Tracy, AI interviewer, as a two-way natural conversation: suggest questions, invite participants after a preview, and read each participant's result.

URL



```
https://tracyinterview.ai/mcp
```

[stub(opens in new tab)](https://stub.africa/guide)

Super simple AI native accounting

URL



```
https://api.stub.africa/mcp
```

[Kepler(opens in new tab)](https://docs.kepler.ai/)

Connect your Kepler account for sourced financial analysis and model building

URL



```
https://mcp.kepler.ai/api/mcp/v1
```

[CARTO(opens in new tab)](https://docs.carto.com/)

The Agentic GIS Platform

Requires a user-specific URL.

[OpenLens(opens in new tab)](https://docs.openlens.com/introduction)

Track your brand's visibility across every major AI platform.

URL



```
https://openlens.com/mcp
```

[Pushwoosh ManyMoney(opens in new tab)](https://docs.pushwoosh.com/product/pushwoosh-ai/manymoney-mcp-server)

Drive your Pushwoosh project in natural language — build segments, presets, and customer journeys, diagnose delivery, and analyze campaign performance, right from your AI client.

[MuuMuu Domain byGMO Pepabo(opens in new tab)](https://muumuu-domain.com/muumuu-domain-mcp)

ムームードメインと接続し、ドメインの空き検索・価格確認から購入手続きまでを会話で進められます。決済はムームードメインのサイト上でご自身が完了させる方式です。保有ドメインの一覧・詳細確認、ネームサーバーの確認・変更、DNSレコードの一覧・作成・更新・削除、更新日や自動更新設定の確認・変更にも対応します。

URL



```
https://mcp.muumuu-domain.com/mcp
```

[D&B Digital Audiences(opens in new tab)](https://view.highspot.com/viewer/a80b5c84643b1939839e4c52a1560112)

Discover the Right Audiences Faster

URL



```
https://mcp.atportal.dnb.com/v1/mcp
```

[Clear Street Studio(opens in new tab)](https://docs.clearstreet.io/studio/docs/mcp-server)

Query your Clear Street Studio portfolio in Claude: holdings, positions, orders, trades, and P&L and more.

URL



```
https://mcp.clearstreet.io/v1/studio/toolsets/public-api-read
```

[Guardz(opens in new tab)](https://support.guardz.com/en/articles/16770590-guardz-mcp-connect-claude-directly-to-your-guardz-data)

Prioritize client security risks, investigate incidents and prepare client updates with live Guardz data

[Mend AppSec MCP(opens in new tab)](https://docs.mend.io/integrations/latest/mend-agentic-integration-claude-plugin)

Secure code as it’s created, resolve risk faster, and make better AppSec decisions with the Mend AppSec MCP

URL



```
https://mcp.mend.io/mcp
```

[Paycor WISE Assistant(opens in new tab)](https://knowledge.paycor.com/connect-wise-to-your-company-s-tools)

Bring the intelligence of Paycor WISE Assistant into Claude. Paycor's AI-powered assistant helps users complete Paycor workflow tasks, find workforce insights, and answer HR and payroll questions.

URL



```
https://apis.paycor.com/mcp/wise-assistant/mcp
```

[Draup for Sales(opens in new tab)](https://draup.com/talent/data/model-context-protocol)

Account intelligence for B2B sellers: priorities, buyers, signals, tech stack, deals and hiring for any company, from Draup's proprietary data.

URL



```
https://mcp.draup.com/mcp/sales
```

[Ratehub Mortgage(opens in new tab)](https://api.ratehub.ca/claude-app/mortgages/api-docs/)

Find and compare Canada’s best mortgage rates

URL



```
https://api.ratehub.ca/claude-app/mortgages/mcp
```

[Mitratech Legal(opens in new tab)](https://docs.aries.ai/claude)

Work with your Mitratech TeamConnect matters, invoices, approvals and records in Claude, powered by ARIES™.

Requires a user-specific URL.

[Akil — New York City(opens in new tab)](https://askakil.ai/mcp/docs)

Connect for free to explore NYC public records, with source references, context, and coverage limits.

URL



```
https://mcp.askakil.ai/mcp
```

[Merchkit(opens in new tab)](https://docs.merchkit.com/developers/mcp)

AI-Native Product Catalog (PIM / PXM / Product Feed / Agentic Commerce Optimization)

URL



```
https://www.merchkit.com/api/mcp
```

[GrowSurf(opens in new tab)](https://docs.growsurf.com/build-with-ai)

Build and manage GrowSurf referral and affiliate programs with Claude.

URL



```
https://mcp.growsurf.com/
```

[Community Funding NZ(opens in new tab)](https://www.alltoohuman.nz/grants/connect)

Search 380+ New Zealand community grant funders, with deadlines, priorities and application questions, so your AI can find funders and draft applications.

URL



```
https://funding.alltoohuman.nz/mcp
```

[NOS(opens in new tab)](https://mcp-app.nos.nl/docs)

View the latest news - Bekijk het laatste nieuws

URL



```
https://mcp-app.nos.nl/mcp
```

[Popcorn(opens in new tab)](https://help.popcorn.space/)

Connect your phone number to Claude and make calls.

URL



```
https://api.popcorn.space/mcp
```

[BillingMart(opens in new tab)](https://support.billingmart.com/)

BillingMart.com MCP Server- Invoice drafts, estimates, client lookup, expenses, and billing reports

URL



```
https://api.billingmart.com/mcp
```

[Smarter Drafter(opens in new tab)](https://developers.smarterdrafter.com/reference/mcp-server)

Draft client-ready legal documents from your firm's approved templates, inside Claude.

[Nevis(opens in new tab)](https://www.neviswealth.com/mcp-connector/)

The AI platform for wealth management

URL



```
https://app.neviswealth.com/mcp
```

[Bluefish(opens in new tab)](https://docs.bluefishai.com/mcp/overview/)

Agentic Marketing for the Fortune 500

URL



```
https://platform.bluefishai.com/mcp
```

[Mantic(opens in new tab)](https://docs.api.mantic.com/mcp/)

Explore judgemental forecasts

URL



```
https://api.mantic.com/mcp
```

[Robutler(opens in new tab)](https://robutler.ai/develop/mcp-developer)

Build, remix, and run apps with agents, together

URL



```
https://robutler.ai/mcp
```

[CREparser Lease Abstraction(opens in new tab)](https://github.com/superdocsio/creparser-leases-claude-plugin#readme)

Lease abstracts with every term linked to its highlighted clause

URL



```
https://mcp.creparser.com/leases/mcp
```

[Concentriq LS(opens in new tab)](https://static.concentriq.proscia.com/guides/LS/Concentriq_MCP_Setup_Guide.pdf)

Search, annotate, and get insights on your pathology images.

URL



```
https://ls-mcp.us.services.proscia.com/mcp
```

[SandboxAQ(opens in new tab)](https://docs.aisim.sandboxaq.com/)

Large Quantitative Models for scientific discovery

Requires a user-specific URL. [Get your URL(opens in new tab)](https://docs.aisim.sandboxaq.com/)

[MGT Quoting(opens in new tab)](https://github.com/MGT-Insurance/claude-plugins/tree/main/plugins/mgt-quoting)

For insurance agents: quote MGT small-business commercial insurance from Claude. Check appetite, classify the business, and create, edit, and validate quotes

URL



```
https://mcp.mgtinsurance.ai/api/external/mcp
```

[Conquest MCP Server(opens in new tab)](https://conquestplanning.com/solutions/mcp)

Conquest’s verifiable AI financial advice engine in Claude — create plans, review client goals, and apply SAM strategies right where you work.

[Type(opens in new tab)](https://docs.type.com/reference/type-mcp/)

Bring your team's context, tools, and work to Claude

URL



```
https://api.type.com/mcp
```

[Versine(opens in new tab)](https://versine.com/docs/mcp)

Send, request and split money with friends from within Claude - every payment is approved by you in the Versine app.

URL



```
https://mcp.versine.com/
```

[FINNY(opens in new tab)](https://finnyai.notion.site/Connecting-FINNY-to-Claude-3fb199582de480fab4bbe681cd442c37)

Your FINNY campaigns, website visitor tracking, and prospect uploads in Claude.

URL



```
https://mcp.finny.com/mcp
```

[Sandstone(opens in new tab)](https://docs.sandstone.com/documentation/ai/mcp)

Find and manage legal requests

URL



```
https://api.sandstone.com/mcp
```

[Invezgo(opens in new tab)](https://docs.invezgo.com/api-usage/mcp/)

Indonesian stock market data (IDX/BEI): prices, broker summary, foreign flow, shareholders, financials, and screener, plus your Invezgo portfolio and watchlist.

URL



```
https://mcp.invezgo.com/mcp
```

[Revax(opens in new tab)](https://trust.revax.ai/)

MCP for Revax's tax research platform with cited answers across 30+ juristictions.

URL



```
https://tallia-mcp-6fbccdmdna-ew.a.run.app/mcp
```

[Dragonboat(opens in new tab)](https://dragonboat.zendesk.com/hc/en-us/articles/39829651031959-Dragonboat-MCP-Server)

Run agentic PDLC with Dragonboat's live operating context: from strategy, insights, investments, to products, portfolio, roadmaps, delivery, and outcomes.

Requires a user-specific URL.

[Mary(opens in new tab)](https://guide.marytechnology.com/articles/8144908700-mary-mcp)

Organise, extract, draft, and verify the facts of your matter

[Rula(opens in new tab)](https://patientsupport.rula.com/hc/en-us/articles/58516198263323-How-do-I-connect-Rula-to-Claude)

Find a mental health provider who gets you, and takes your insurance.

URL



```
https://mcp.rula.com/mcp
```

[Voltn(opens in new tab)](https://www.voltn.eu/en/blog/netexplorer-mcp-connector-for-ai)

Search, read, organize and share your Voltn files from Claude, with each user's own permissions and a full audit trail.

URL



```
https://mcp.voltn.io/mcp
```

[NumbersGame MCP Square(opens in new tab)](https://app.numbersgame.xyz/guide/square)

Book your clients' Square sales into their books

URL



```
https://square.numbersgame.xyz/mcp
```

[Paybooc(opens in new tab)](https://open.paybooc.co.kr/pybc/api/mcp/shopping/index.html)

Paybooc Shopping Rewards links and reward rates for partner online stores

URL



```
https://open.paybooc.co.kr/pybc/api/mcp/shopping/claude
```

[NumbersGame Ramp(opens in new tab)](https://app.numbersgame.xyz/guide/ramp)

Read your clients' Ramp spend next to their books

URL



```
https://ramp.numbersgame.xyz/mcp
```

[Subtotal: For Brands(opens in new tab)](https://docs.subtotal.com/docs/connector/introduction)

Ask questions about the verified retail purchases your customers share with your brand, and manage which retailers appear in Subtotal Link.

URL



```
https://mcp.subtotal.com/mcp
```

[CREparser Deal Review(opens in new tab)](https://github.com/superdocsio/creparser-deals-claude-plugin)

Cited reviews of rent rolls, T12s, OMs, loans and leases

URL



```
https://mcp.creparser.com/deals/mcp
```

[Trustfull(opens in new tab)](https://docs.trustfull.com/docs/trustfull-mcp)

Bring Trustfull fraud intelligence and risk assessments into Claude.

URL



```
https://mcp.trustfull.com/connector
```

[UKG Anywhere(opens in new tab)](https://library.ukg.com/ukg-anywhere)

UKG Anywhere for Claude connects Claude to employee details, time off, pay statements, and company documents. Visit ukg.com/claude or contact your UKG Account Manager.

Requires a user-specific URL.

[Zoho Solo(opens in new tab)](https://help.zoho.com/portal/en/kb/mcp/getting-started/articles/zoho-mcp-help-documentation)

Zoho Solo MCP Server lets AI assistants manage day-to-day business operations using natural language.

[MCPJam(opens in new tab)](https://docs.mcpjam.com/hosted/claude-connector)

Test MCP servers, manage evaluation suites, and investigate test results from Claude.

URL



```
https://mcp.mcpjam.com/mcp
```

[Vylo(opens in new tab)](https://vylo.one/mcp-integration)

Your meeting memory

URL



```
https://mcp.vylo.one/mcp
```

[Steadybit(opens in new tab)](https://docs.steadybit.com/integrate-with-steadybit/remote-mcp-server)

Find reliability risks in your systems: design, run, and analyze chaos experiments.

Requires a user-specific URL.

[Kolena(opens in new tab)](https://docs.agents.kolena.com/)

Codify document workflows. Run them on everything. Act on what they find

URL



```
https://agents-api.kolena.com/mcp
```

[Millentic(opens in new tab)](https://www.millentic.com/)

Query your business data and build dashboards, automations and internal apps.

URL



```
https://mcp.millentic.com/
```

[Subbly(opens in new tab)](https://www.subbly.dev/)

The all-in-one ecommerce platform

URL



```
https://mcp.subbly.dev/mcp
```

[RIA Sign(opens in new tab)](https://sign.riasistemas.com.br/docs)

Electronic document signing via WhatsApp

URL



```
https://sign.riasistemas.com.br/mcp
```

[RainFocus(opens in new tab)](https://help.rainfocus.com/s/article/rainfocus-connector-for-anthropic--4842127388--1)

Manage attendees, sessions, exhibitors, and meetings for your RainFocus-powered events — all from Claude.

Requires a user-specific URL.

[Countersignatory(opens in new tab)](https://countersignatory.com/llms.txt)

Let an agent buy a verified human's approval, verification or judgment at a published spot price, paid by x402 (USDC on Base) or card, answered by hand or refunded.

URL



```
https://countersignatory.com/mcp
```

[Daffy MCP(opens in new tab)](https://docs.daffy.org/agents/mcp)

Check your Daffy fund, donations and charities

URL



```
https://public.daffy.org/mcp
```

[KoalaFix(opens in new tab)](https://koalafix.com/docs)

One memory for every AI tool on your team. Facts show who checked them and when, and agents can see who is working on what.

URL



```
https://mcp.koalafix.com/mcp
```

[Oneteam(opens in new tab)](https://help.oneteam.io/)

The modern Employee Experience platform to connect, train, and retain the people who represent your brand every day.

URL



```
https://api.oneteam.io/mcp
```

[Revalidata Contracts(opens in new tab)](https://revalidata.com/agents)

Revalidata – Contract Deadline Reader

URL



```
https://revalidata.com/api/prism-mcp
```

[Cafeteria(opens in new tab)](https://www.teamcafeteria.com/client-faqs/)

Ask what young consumers think: brand mentions, demographics and real responses from Cafeteria's Gen Next research, scoped to your organization's data.

URL



```
https://mcp.cafeteria.page/mcp
```

[Bota(opens in new tab)](https://getbota.com/claude/)

Search, read and play back your Bota recordings and transcripts in Claude

URL



```
https://mcp.getbota.com/mcp
```

[AdvisorWorld Reference Data(opens in new tab)](https://advisorworld.com/)

Compare sourced U.S. state tax reference data

URL



```
https://api.advisorworld.com/mcp
```

[Fundraise Up for Donors(opens in new tab)](https://fundraiseup.com/docs/agentic-giving)

Give to a nonprofit without leaving the conversation

URL



```
https://mcp.fundraiseup.com/mcp/claude
```

[TestChimp MCP(opens in new tab)](https://docs.testchimp.io/)

QA platform for coding agents: plan, write, run and maintain tests from Claude.

URL



```
https://mcp.testchimp.io/mcp
```

[Zoho Payroll(opens in new tab)](https://help.zoho.com/portal/en/kb/mcp/getting-started/articles/zoho-mcp-help-documentation)

Zoho Payroll MCP Server lets AI assistants manage payroll operations and employee compensation using natural language.

[Informatica Data Exploration(opens in new tab)](https://docs.informatica.com/informatica-headless/getting-started-with-informatica-mcp-servers/current-version/getting-started-with-informatica-mcp-servers/preface.html)

Domain-agent MCP for data exploration and MDM entity discovery in IDMC. Exposes the Claire discovery agent's skills for exploring dataset content and mastered entities

Requires a user-specific URL. [Get your URL(opens in new tab)](https://docs.informatica.com/informatica-headless/getting-started-with-informatica-mcp-servers/current-version/getting-started-with-informatica-mcp-servers/preface.html)

[MyBiils AI(opens in new tab)](https://backend.recip.to/mybills-ai)

Check your electricity, water, gas, mobile postpaid and broadband bills in chat. See the amount and due date, then Go on recip.to.

URL



```
https://backend.recip.to/api/mcp/bills
```

[Epiq AI(opens in new tab)](https://developers.epiqai.com/)

Accelerate fact research in legal and compliance matters in Epiq AI

URL



```
https://mcp.epiqai.com/
```

[Eulerian Marketing Platform(opens in new tab)](https://doc.eulerian.com/p/NhupKnGmQtUv_E/MCP-Server)

Ask Claude about your Eulerian data — analytics, multi-touch attribution, audience segments, and campaign activation — in plain English.

Requires a user-specific URL.

[Epiq Discover(opens in new tab)](https://docs.eghlpshield.com/help/discover-mcp/Content/Discover/About-Epiq-Discover-MCP.htm)

Tools for the Epiq Discover eDiscovery platform.

URL



```
https://orchestrate-mcp-eqd.epiqglobal.com/mcp
```

[Ex Parte(opens in new tab)](https://docs.exparte.com/mcp/)

For Ex Parte Enterprise users: research U.S. patent litigation, explore legal profiles, and read existing reports and available source documents in Claude.

URL



```
https://mcp.exparte.com/mcp
```

[Lifesight(opens in new tab)](https://docs.lifesight.io/docs/lifesight-connector-claude)

Lifesight is an agentic marketing measurement platform that combines MMM and Causal Attribution to measure incremental ROI, forecast outcomes and optimize budgets.

URL



```
https://ask.lifesight.io/mcp
```

[Legistry(opens in new tab)](https://legistry.de/ki-assistenten)

Gründung, Buchführung und Jahresabschluss für GmbH und UG: Buchungen und Belege nachschlagen, Rechnungen schreiben und Meldungen an Finanzamt und Gewerbeamt vorbereiten.

URL



```
https://legistry.de/mcp
```

[Infor(opens in new tab)](https://github.com/infor-cloud/infor-industry-ai-for-claude/blob/main/docs/setup.md)

Unlock Claude for your Infor apps with Velocity Suite. Get live answers and take action on orders, inventory, production, and finance, all within your own Infor permissions.”

Requires a user-specific URL.

[dealpuffin(opens in new tab)](https://dealpuffin.com/docs/)

Saas coupon marketplace for early adopters

URL



```
https://mcp.dealpuffin.com/mcp
```

[Areta(opens in new tab)](https://docs.areta.ai/guide/mcp)

Bring your real-life context to Claude

URL



```
https://mcp.areta.ai/mcp
```

[IronFlock(opens in new tab)](https://ironflock.com/en/docs/app-development/api/mcp/)

Connect Claude to your industrial machines and IoT data with IronFlock, bringing real-world manufacturing insights into your AI workflows.

URL



```
https://api.ironflock.com/mcp
```

[Overstappen.nl(opens in new tab)](https://mcp.overstappen.nl/v1/d)

Vergelijk en bespaar op je vaste lasten

URL



```
https://mcp.overstappen.nl/claude/mcp
```

[Revyl(opens in new tab)](https://docs.revyl.ai/cli/mcp-setup)

Browse Revyl Atlas, your team's shared record of how your app behaves, and run live iOS and Android cloud devices from Claude.

URL



```
https://backend.revyl.ai/api/v1/mcp
```

[Sazabi(opens in new tab)](https://docs.sazabi.com/)

AI-native observability and security: search production logs, investigate reliability and security issues, and get root causes without leaving Claude.

URL



```
https://mcp.sazabi.com/mcp
```

[DeepIP(opens in new tab)](https://docs.deepip.ai/)

Patent search, file history, and litigation tools

[Pinelabs one(opens in new tab)](https://cdn.pinelabs.com/india/pineone/pine-labs-one-mcp-documentation.pdf)

View transactions, settlements, stores, POS support, and PineAI workflows from your Pine Labs One merchant account.

URL



```
https://onemcp.pinelabs.com/sse
```

[Fulfil(opens in new tab)](https://docs.fulfil.io/)

Ask questions and get work done in Fulfil, the ERP for growing e-commerce brands: orders, inventory, fulfillment, EDI and accounting.

Requires a user-specific URL.

[Ceviche(opens in new tab)](https://www.ceviche.ai/docs/mcp)

Ask questions about your fund's bills, approvals and allocations in Ceviche. Read-only.

URL



```
https://app.ceviche.ai/api/mcp
```

[Taokeh(opens in new tab)](https://taokeh.my/mcp-server)

Accounting and payroll for Malaysian small businesses. Claude reads your live books and files drafts you approve in Taokeh. Nothing posts by itself.

URL



```
https://taokeh.my/mcp
```

[AWS Web Search(opens in new tab)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-target-connector-web-search-tool.html#gateway-target-connector-web-search-tool-claude)

Current, cited web results for Claude from an Amazon-operated web index, served through your own AWS account.

Requires a user-specific URL.

[auxi(opens in new tab)](https://www.auxi.ai/claude-connector)

Check brand compliance, insert bios, tombstones and library slides, and generate new slides in PowerPoint with auxi.

URL



```
https://mcp.auxi.ai/mcp
```

[Natoma(opens in new tab)](https://docs.natoma.ai/)

Access all your internal tools, enterprise apps & data.

Requires a user-specific URL. [Get your URL(opens in new tab)](https://natoma.app/?utm=claude)

[OpenText SDP(opens in new tab)](https://admhelp.microfocus.com/valueedge/en/latest/Online/Content/AdminGuide/mcp-server-overview.htm)

Connect AI assistants to OpenText delivery products to securely search, create, and update work items and delivery data.

[solstone(opens in new tab)](https://support.solstone.app/kb/connect-solstone-to-claude)

let Claude work from your solstone journal: the people, projects and conversations, kept on your own computer.

Requires a user-specific URL.

[Motherboard(opens in new tab)](https://www.motherboardlabs.com/docs/claude-connector)

Read your company's service tickets, equipment records, SOPs and service manuals in Claude, with your existing Motherboard permissions.

Requires a user-specific URL.

[Rapid7 Platform MCP(opens in new tab)](https://docs.rapid7.com/insight/mcp-overview/)

The MCP for the Rapid7 platform



**Looking for more?** [Find hundreds more MCP servers on GitHub](https://github.com/modelcontextprotocol/servers).

[PreviousMCP](agents-and-tools-mcp-connector.md)[NextAgent Skills](agents-and-tools-agent-skills-overview.md)
