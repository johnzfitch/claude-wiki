---
title: "AI Producer by OpusClip"
source_url: https://claude.com/marketplace/plugins/ai-producer-by-opusclip
description: "Create an editable talking-head video in chat. Upload footage, direct cuts, captions, reframing, and motion graphics, then open the AI Producer preview to refine or export."
updated: 2026-12-28
---

# AI Producer by OpusClip

Create an editable talking-head video in chat. Upload footage, direct cuts, captions, reframing, and motion graphics, then open the AI Producer preview to refine or export.

[Add to Claude](https://claude.ai/plugins/id/b5c00326-43cf-47ed-a89d-a3cd6741ac9f%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** OpusClip
- **Categories:** Designs and media, Files and documents
- **Source:** [GitHub](https://github.com/opus-pro/ai-producer-plugin/tree/HEAD/plugins/aip)
- **Listed:** November 2026
- **More info:** [Developer website](https://producer.opus.pro/), [Support](https://www.opus.pro/contact-support), [Privacy policy](https://www.opus.pro/privacy-policy), [Terms of service](https://www.opus.pro/terms-of-service)

## What’s included

### Connectors

- **AI Producer**: Connects to producer.opus.pro
  - Plugin URL: `https://producer.opus.pro/api/mcp`
  - Sign-in: Required
  - Tools: `build_captions`, `cancel_task`, `commit_workspace`, `enhance_voice`, `find_broll`, `finish_project`, `frame_speaker`, `get_chat_history`, `get_editing_preset`, `get_export_url`, `get_motion_asset`, `get_pricing`, `get_project`, `get_project_asset`, `get_task`, `get_transcript`, `get_view_url`, `get_workspace_file`, `list_motion_assets`, `list_project_assets`, `list_projects`, `list_versions`, `list_workspace`, `materialize_motion_asset`, `present_choices`, `record_choices`, `resolve_selection`, `restore_version`, `save_editing_preset`, `sign_upload`, `sign_workspace_upload`, `start_export`, `start_project_from_attachment`, `start_transcribe_project`, `wait_task`, `list_sound_effects`, `place_sound_effects`, `list_reference_presets`, `get_web_assignment`, `get_reference_preset`

### Skills

- **aip**: Create or update an editable AI Producer video. Use when someone provides footage or an existing project and asks AI Producer to cut or edit it, add captions or subtitles, motion graphics or animated…
- **aip-composition**: AI Producer-specific composition and editor contract. Read when using the AI Producer plugin to author its HTML workspace; not the general HyperFrames creation workflow.
- **aip-dynamic-caption**: Write an AI Producer project's captions as caption moments: static text the user can select, retype and restyle in the editor, timed to the cut by a script. How to time and mount them, the default loo…
- **aip-framing**: Frame the speaker for an AI Producer project. Read once before authoring the root layout: pick the canvas first, then who owns the frame for each beat (the speaker, the footage, or the canvas), and fo…
- **aip-reference-style**: Copy a reference video's captions, motion graphics and transitions onto the user's own AI Producer edit. Use when the user supplies a reference video file, a link to one on Instagram, TikTok or YouTub…
- **aip-setup**: Set up AI Producer: connect the user's account, confirm the connection works, and start their first project from one video. Use only when the user chooses Set up for AI Producer, asks to get started w…
