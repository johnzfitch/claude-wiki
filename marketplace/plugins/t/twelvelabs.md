---
title: "TwelveLabs"
source_url: https://claude.com/marketplace/plugins/twelvelabs
description: "TwelveLabs video AI integration. Index, search, and analyze videos using TwelveLabs' multimodal AI platform."
updated: 2026-12-28
---

# TwelveLabs

TwelveLabs video AI integration. Index, search, and analyze videos using TwelveLabs' multimodal AI platform.

[Add to Claude](https://claude.ai/plugins/id/53a1c267-01d0-4df7-9230-60555031b523%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** AI models and agents, Designs and media
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/twelvelabs-io/twelve-labs-claude-code-plugin)
- **Listed:** May 2026
- **More info:** [Developer website](https://www.twelvelabs.io/)

## What’s included

### Connectors

- **Twelvelabs MCP**: Runs on your computer

### Skills

- **assets**: Upload, list, or delete TwelveLabs assets — generic reference files (images or videos) used by entities and async-analyze. Triggers on "upload this image", "upload this video as an asset", "delete tha…
- **async-analyze**: Asynchronously analyze a video — by URL, local file path (auto-uploaded), asset ID, or base64 — no prior indexing required. Use for URL inputs, videos over 1 hour, time-based metadata extraction, mult…
- **embed**: Create, check, and retrieve video embeddings. Use when user wants to generate embeddings from a video, check embedding status, or retrieve embeddings for a video.
- **entity-search**: Set up and search for specific people or objects in videos using entity search. Use when the user wants to find a specific person, track someone across videos, or set up face/object recognition. Trigg…
- **image-search**: Search videos using an image combined with text for refined results. Use when the user wants to search with a reference image, says "find videos matching this image", "search with this picture", or wa…
- **index**: Index video files or URLs for AI search and analysis. Use when user wants to add a video for processing, says "index this video", "add this video for analysis", or mentions a video file they want to w…
- **list**: List indexed videos and available indexes. Use when user wants to know what videos they have indexed, asks "what videos do I have?", "show my videos", or needs to find a video ID for analysis.
- **search**: Search indexed videos using natural language. Use when the user wants to find specific content, moments, or scenes in their indexed videos. Triggers on phrases like "find the part where...", "search f…
- **status**: Check the status of video indexing tasks. Use when user asks about indexing progress, says "is my video ready?", "how long until indexing is done?", or wants to know if they can search/analyze yet.
- **sync-analyze**: Synchronously analyze a video to understand its content. Accepts an indexed videoId, a direct video URL, a previously uploaded asset, or a local file path (auto-uploaded). Use when the user asks "what…

### Commands

- **/analyze**: Deprecated alias for /twelvelabs:sync-analyze
- **/assets**: Upload, list, or delete TwelveLabs assets (reference images and video uploads)
- **/async-analyze**: Asynchronously analyze a video from a URL, local file, asset ID, or base64 — no prior indexing required
- **/embed**: Create video embeddings or check embedding task status
- **/entities**: Manage entity collections and entities for video search
- **/help**: Show TwelveLabs plugin help documentation
- **/index-video**: Index a video file, folder of videos, or URL, or check indexing status
- **/indexes**: List, create, or delete your TwelveLabs indexes
- **/search**: Search videos by text, image, or entity using TwelveLabs
- **/sync-analyze**: Synchronously analyze a video by ID, URL, asset, or local file path
- **/videos**: List your indexed videos

### Hooks

- **PostToolUse**: Runs after a tool call
- **PreToolUse**: Runs before a tool call
