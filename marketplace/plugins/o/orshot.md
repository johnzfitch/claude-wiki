---
title: "Orshot"
source_url: https://claude.com/marketplace/plugins/orshot
description: "Make videos, social posts, carousels, ads and PDFs from Orshot templates, then post and schedule them. Works with the Orshot connector (https://mcp.orshot.com/mcp): add it and sign in so the skills can design, render and post."
updated: 2026-12-28
---

# Orshot

Make videos, social posts, carousels, ads and PDFs from Orshot templates, then post and schedule them. Works with the Orshot connector (https://mcp.orshot.com/mcp): add it and sign in so the skills can design, render and post.

[Add to Claude](https://claude.ai/plugins/id/e8cd2ec0-57b9-4082-91de-59648cefa519%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Orshot
- **Categories:** Designs and media, Files and documents
- **Source:** [GitHub](https://github.com/orshot-hq/orshot-agent-skills/tree/HEAD/plugins/orshot)
- **Listed:** December 2026
- **More info:** [Developer website](https://orshot.com/agents/claude), [Documentation](https://orshot.com/docs/integrations/mcp-server), [Support](https://orshot.com/contact), [Privacy policy](https://orshot.com/privacy), [Terms of service](https://orshot.com/terms)

## What’s included

### Connectors

- **Orshot**: Connects to mcp.orshot.com
  - Plugin URL: `https://mcp.orshot.com/mcp`
  - Sign-in: Required
  - Tools: `orshot_add_brand_color`, `orshot_auth_status`, `orshot_batch_render`, `orshot_batch_render_template`, `orshot_configure_embed`, `orshot_confirm_image_upload`, `orshot_confirm_upload`, `orshot_create_dynamic_url`, `orshot_create_image_upload_url`, `orshot_create_template_design`, `orshot_create_template_folder`, `orshot_create_upload_url`, `orshot_create_workflow`, `orshot_delete_brand_audio`, `orshot_delete_brand_color`, `orshot_delete_brand_font`, `orshot_delete_brand_image`, `orshot_delete_brand_video`, `orshot_delete_dynamic_url`, `orshot_delete_template`, `orshot_delete_template_folder`, `orshot_delete_workflow`, `orshot_discard_social_post`, `orshot_duplicate_template`, `orshot_generate_image`, `orshot_generate_image_from_library`, `orshot_get_account`, `orshot_get_best_time_to_post`, `orshot_get_brand_audio`, `orshot_get_brand_colors`, `orshot_get_brand_fonts`, `orshot_get_brand_images`, `orshot_get_brand_kit`, `orshot_get_brand_videos`, `orshot_get_dynamic_url`, `orshot_get_embed_config`, `orshot_get_library_template_modifications`, `orshot_get_render_job`, `orshot_get_social_analytics`, `orshot_get_social_analytics_daily`, `orshot_get_social_followers`, `orshot_get_social_post`, `orshot_get_social_post_analytics`, `orshot_get_studio_template`, `orshot_get_studio_template_modifications`, `orshot_get_template_sharing`, `orshot_get_workflow`, `orshot_get_workflow_connection_data`, `orshot_get_workflow_run`, `orshot_get_workflow_sharing`, `orshot_get_workflow_webhook`, `orshot_get_workspace`, `orshot_import_brand_website`, `orshot_list_connected_integrations`, `orshot_list_library_templates`, `orshot_list_social_accounts`, `orshot_list_social_posts`, `orshot_list_studio_templates`, `orshot_list_template_folders`, `orshot_list_workflow_nodes`, `orshot_list_workflow_runs`, `orshot_list_workflows`, `orshot_list_workspace_logs`, `orshot_list_workspaces`, `orshot_move_template_to_folder`, `orshot_patch_template_elements`, `orshot_place_image`, `orshot_publish_social_draft`, `orshot_publish_social_post`, `orshot_rename_template_folder`, `orshot_render_library_template`, `orshot_render_template`, `orshot_reset_dynamic_url_signature`, `orshot_run_workflow`, `orshot_scan_brand_website`, `orshot_search_stock_media`, `orshot_set_active_workspace`, `orshot_undo_brand_import`, `orshot_update_brand_audio_tags`, `orshot_update_brand_color_tags`, `orshot_update_brand_font_tags`, `orshot_update_brand_image_tags`, `orshot_update_brand_video_tags`, `orshot_update_profile`, `orshot_update_social_post`, `orshot_update_template_design`, `orshot_update_template_sharing`, `orshot_update_workflow`, `orshot_update_workflow_sharing`, `orshot_update_workspace`, `orshot_upload_brand_audio`, `orshot_upload_brand_font`, `orshot_upload_brand_image`, `orshot_upload_brand_video`, `orshot_use_stock_media`, `orshot_validate_workflow`, `orshot_verify_design`

### Skills

- **orshot**: Image, PDF and video generation from Orshot templates, through the hosted MCP server (OAuth, no API key) or the REST API. Covers connecting, finding a template and its parameter keys, render options (…
- **orshot-ad-creative**: Static ad creative generator with Orshot: Facebook and Instagram ad creatives, Meta story ads, catalog ads and display banners rendered from one template with real headlines, offers, prices, logos and…
- **orshot-blog-images**: Featured image and OG image generator for blog posts with Orshot: an on-brand cover for every post (WordPress featured image, Open Graph image) plus 3 to 6 in-article images, rendered from templates w…
- **orshot-carousel**: TikTok slideshow and carousel generator with Orshot: faceless TikTok photo-mode slideshows, Instagram carousels and LinkedIn carousels from a template, hook on slide one and CTA on the last, brand fon…
- **orshot-design**: Design craft for Orshot studio templates: one focal point, a 2-font type system, 60-30-10 color, copy that still fits when the data changes, restrained motion, the brand kit when the design should be…
- **orshot-pdf-generator**: Invoice and certificate PDF generator with the Orshot API: design an invoice, receipt, quote, certificate, report, proposal, ticket or offer letter once, then render one designed PDF per row or event…
- **orshot-social-media-content**: Social media post generator with Orshot: on-brand Instagram, LinkedIn, Facebook, X, Pinterest and TikTok posts and stories (events, launches, hiring, stats, quotes, menus, listings, deals, match score…
- **orshot-social-media-scheduler**: Social media scheduler and auto-poster with Orshot: schedule posts or auto-post to Instagram, TikTok, LinkedIn, X, Facebook, YouTube, Pinterest, Threads, Bluesky, Reddit, Telegram, Snapchat and Google…
- **orshot-video-generator**: Faceless video and YouTube Shorts maker with Orshot: product and promo reels, real estate listing reels, tips and listicle reels, launch teasers, animated chart and stat explainers, testimonial and br…
- **orshot-youtube-thumbnail**: YouTube thumbnail maker with Orshot: thumbnails built from a frame of the video, the host's face cutout and the hook words, rendered from one template per channel style so every video in a series matc…

### Commands

- **/create-carousel**: Turn a topic, a blog post or a list into a multi-slide carousel for Instagram, LinkedIn or TikTok with Orshot.
- **/create-reel**: Make a short vertical video (Reel, TikTok or Short) with Orshot, with music and captions, and show it in the chat.
- **/create-social-post**: Make an on-brand social post (Instagram, LinkedIn, Facebook, X and more) with Orshot and show it in the chat.
- **/schedule-social-post**: Post or schedule a render to your social accounts with Orshot (Instagram, TikTok, LinkedIn, Facebook, YouTube, X, Threads, Pinterest and more).
