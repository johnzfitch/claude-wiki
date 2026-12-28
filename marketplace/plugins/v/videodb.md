---
title: "VideoDB"
source_url: https://claude.com/marketplace/plugins/videodb
description: "Video editing, transcripts, summaries, clips, highlights, Shorts and Reels, subtitles and video search. Answers, summaries and translations come from VideoDB's hosted AI models. The VideoDB server uploads media, creates shareable playback/download links, switches collections between public and private, sends webhook alerts and feedback, and can permanently delete media, collections and analysis…"
updated: 2026-12-28
---

# VideoDB

Video editing, transcripts, summaries, clips, highlights, Shorts and Reels, subtitles and video search. Answers, summaries and translations come from VideoDB's hosted AI models. The VideoDB server uploads media, creates shareable playback/download links, switches collections between public and private, sends webhook alerts and feedback, and can permanently delete media, collections and analysis data. Processing and GPU sandbox compute use account credits. Desktop screen/audio capture requires a

[Add to Claude](https://claude.ai/plugins/id/52e93c02-c63f-4724-9716-d283e23e64e3%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Photos and videos (my own), Designs and media, Files and documents
- **Source:** [GitHub](https://github.com/video-db/skills)
- **Listed:** September 2026
- **More info:** [Developer website](https://docs.videodb.io/), [Documentation](https://docs.videodb.io/), [Support](https://discord.com/invite/py9P639jGz), [Privacy policy](https://videodb.io/legal/privacy), [Terms of service](https://videodb.io/legal/terms)

## What’s included

### Connectors

- **Videodb**: Connects to mcp.videodb.io
  - Plugin URL: `https://mcp.videodb.io/mcp`
  - Sign-in: Required
  - Tools: `add_subtitles`, `aggregate_index`, `ask_collection`, `ask_video`, `compile_clips`, `connect_rtstream`, `create_collection`, `create_event`, `create_highlight_clip`, `create_index`, `create_rtstream_alert`, `create_rtstream_index`, `delete_audio`, `delete_collection`, `delete_image`, `delete_index`, `delete_scene_index`, `delete_understanding`, `delete_video`, `download_stream`, `download_timeline_render`, `export_rtstream_recording`, `generate_clip`, `generate_thumbnail`, `generate_transcript`, `get_account_usage`, `get_analyzer_output`, `get_audio`, `get_collection`, `get_image`, `get_index`, `get_index_records`, `get_media_download_url`, `get_rtstream`, `get_rtstream_index_records`, `get_rtstream_scenes`, `get_rtstream_stream`, `get_rtstream_transcript`, `get_rtstream_understanding_records`, `get_scene_index`, `get_transcode_status`, `get_transcript`, `get_understanding`, `get_video`, `index_rtstream_audio`, `index_rtstream_scenes`, `index_scenes`, `index_spoken_words`, `legacy_search_collection`, `legacy_search_video`, `list_assets`, `list_audios`, `list_collections`, `list_events`, `list_images`, `list_indexes`, `list_invoices`, `list_rtstream_alerts`, `list_rtstream_indexes`, `list_rtstream_scene_indexes`, `list_rtstream_understandings`, `list_rtstreams`, `list_scene_indexes`, `list_thumbnails`, `list_understandings`, `list_videos`, `query_index`, `reframe_video`, `remove_video_storage`, `render_timeline`, `search_collection`, `search_rtstream`, `search_video`, `search_videos_by_title`, `semantic_search`, `set_rtstream_alert_status`, `set_rtstream_index_status`, `set_rtstream_scene_index_status`, `set_rtstream_status`, `set_rtstream_transcript_status`, `set_rtstream_understanding_status`, `transcode_media`, `translate_transcript`, `understand_rtstream`, `understand_video`, `update_collection`, `update_video`, `upload_media`

### Skills

- **screen-recorder**: Screen recording and live video with prior notice and consent from affected people. Connect cameras or live streams (RTSP, RTMP, HLS), monitor events and send webhook alerts, search or play back strea…
- **transcribe-video**: Transcribe a video or audio file to text. Use when the user wants the transcript of a YouTube video, podcast, interview, lecture, meeting or call recording, voice note or their own file ("transcribe t…
- **vertical-shorts-and-reels**: Turn a long video into vertical Shorts, Reels or TikToks, with the moments picked for the user. Use when the user wants the best parts, highlights, funniest moments or strongest hooks found in a podca…
- **video-clips**: Cut clips from a video. Use when the user wants a clip of a time range ("cut 1:10 to 1:40", "trim the first 30 seconds"), a highlight reel or supercut of the moments that match what they name ("every…
- **video-editor**: Video editing on a timeline. Use when the user wants to edit a video or put one together from their clips, photos and audio ("edit this into a Reel", "merge these clips", "add music and a title", "mak…
- **video-search**: Find a moment in a video or ask a question about it. Use when the user wants to search inside a video, a library, or a meeting recording ("find where they talk about pricing", "which scenes show a pho…
- **video-subtitles**: Burn subtitles or captions into a video. Use when the user wants subtitles added to a video, Reel, Short or TikTok ("add captions to this", "subtitle this video", "white text on a black box"), with a…
- **video-summarizer**: Summarize or analyze a video. Use when the user wants a summary, TL;DR, key points, takeaways, notes, chapters with timestamps, meeting notes or action items from a YouTube video, podcast, lecture, we…
- **videodb**: Set up VideoDB and write code against the VideoDB Python SDK. Use for "setup videodb" or "/videodb setup", when the user wants Python code, a script or a notebook rather than a chat answer, for bulk u…

### Commands

- **/clip**: Cut a clip or highlight reel from a video. Usage - /videodb:clip \<YouTube link, URL or m- id> \<mm:ss-mm:ss | "highlights of ...">
- **/find**: Find a moment in a video or ask it a question. Usage - /videodb:find \<YouTube link, URL or m- id> \<what to look for, or a question>
- **/setup**: Set up VideoDB in this project: SDK, API key and the hosted MCP server, then verify the connection
- **/shorts**: Pick the best moments of a long video for vertical Shorts, Reels or TikToks. Usage - /videodb:shorts \<YouTube link, URL or m- id> [how many, how long, what kind of moments]
- **/subtitles**: Burn subtitles into a video. Usage - /videodb:subtitles \<YouTube link, URL or m- id> [style, e.g. "white on black box" or "translate to Spanish"]. For the transcript as text use /videodb:transcript…
- **/summarize**: Summarize or analyze a video. Usage - /videodb:summarize \<YouTube link, URL or m- id> [key points | chapters | action items | "scene by scene" | "editing breakdown"]
- **/transcript**: Get the transcript of a video or audio file. Usage - /videodb:transcript \<YouTube link, URL or m- id> [timestamps | speakers | srt | vtt | "translate to Spanish"]
