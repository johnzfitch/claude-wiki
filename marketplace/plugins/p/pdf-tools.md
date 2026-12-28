---
title: "PDF Tools"
source_url: https://claude.com/marketplace/plugins/pdf-tools
description: "Open any PDF already on your computer and work with it: read and search it in an interactive viewer, fill and sign forms, extract text and data, merge, split,…"
updated: 2026-12-28
---

# PDF Tools

Open any PDF already on your computer and work with it: read and search it in an interactive viewer, fill and sign forms, extract text and data, merge, split, and compare documents. Your files never leave your machine.

[Add to Claude](https://claude.ai/directory/ant.dir.gh.silverstein.pdf-filler-simple)

- **Developer tier:** Verified
- **Made by:** [Open Document Alliance](https://github.com/Open-Document-Alliance)
- **Listed:** March 2026
- **More info:** [Documentation](https://github.com/Open-Document-Alliance/PDF-Tools/blob/master/README.md), [Support](https://github.com/Open-Document-Alliance/PDF-Tools/issues)

PDF Tools turns Claude Desktop into a complete PDF workstation with local file operations. Claude can fetch PDFs from URLs, inspect them visually, fill forms, manage pages, add signature/date zones, apply local signatures or text, extract structured data, and return document content to the selected MCP host for analysis.

This package targets Claude Desktop and other local MCP hosts today. It does not yet include a remote Claude/Cowork connector.

\*\*Interactive PDF Viewer:\*\*

• View PDFs with page navigation, zoom, search, text selection, and fullscreen

• See form fields in a sidebar with fill status

• Use visual page management to reorder, rotate, and remove pages before saving

• Switch into Sign mode to work with signature/date zones on the PDF

\*\*Sign Mode & Local Signatures:\*\*

• Detect signature, initials, printed-name, and date zones with visible coordinates Claude can reason from

• Draw or reuse saved local signatures

• Place signatures, dates, or other text on detected or custom zones

• Inspect a region, preview it, and turn it into a typed signing zone when the automatic detector is not enough

• Keep edits local, with active-document tracking and automatic backup behavior for same-file mutations

\*\*URL-to-PDF Workflows:\*\*

• Fetch PDFs from HTTP(S) URLs to the user's local machine, including cases where Claude's WebFetch is blocked

• Open downloaded PDFs immediately in the viewer for fill, sign, page management, extraction, or analysis

• Use page-bounded reads, text search, page renders, and region renders instead of one brittle all-document operation

\*\*Forms & Reusable Profiles:\*\*

• Fill W-9s, 1099s, rental applications, waivers, and any fillable PDF

• Save personal or business details as reusable profiles

• List, load, and apply saved profiles so repeated forms take seconds instead of minutes

• Bulk fill many PDFs from CSV data and validate required fields before submission

\*\*Page Organization Tools:\*\*

• Merge multiple PDFs into one document

• Split PDFs by exact page ranges or regular intervals

• Rotate and reorder pages, or apply a full page plan in one pass

• Keep the original intact by saving organized output as a new file

\*\*Extraction, Rendering & Analysis:\*\*

• Read existing PDF text layers for summarization, question answering, and research workflows

• Read specific page ranges and search PDF text with page-numbered snippets

• Convert supported born-digital page ranges to deterministic Markdown with explicit coverage gaps

• Render full pages or bounded regions to PNG for host/model vision on scanned or image-heavy documents

• If a selected \`read_pdf_content\` extraction has no text, return a rendered image of page 1 when available

• Keep rendering and text recognition distinct: page and region renders are raster images, not OCR text

• Treat mixed text/raster documents and raster pages after page 1 as potentially unrecognized by broad text reads

• Extract structured data to CSV

• Inspect page-level details like orientation, text presence, images, and likely blank pages

• Review metadata such as page count, dimensions, form fields, and file size

\*\*Local file operations and host-aware privacy:\*\* PDF Tools reads, renders, edits, and saves files on the user's machine and does not upload them to a separate PDF service. Text, images, or metadata returned through MCP may be processed under the selected host or model provider's data terms. Claude Desktop users choose which folders PDF Tools may read from or write to.

\*\*Works with many PDF types:\*\* Forms, contracts, research papers, technical manuals, invoices, financial statements, scanned documents, municipal packets, and encrypted PDFs. The local runtime does not currently bundle OCR; optional local OCR remains planned rather than shipped.

\*\*Best for:\*\* People who need more than a viewer: operators processing forms, lawyers organizing contracts, accountants handling tax documents, researchers reviewing papers, and anyone who wants local PDF file operations with their chosen MCP host.

## Tools

`display_pdf`, `list_pdfs`, `read_pdf_fields`, `fill_pdf`, `bulk_fill_from_csv`, `save_profile`, `load_profile`, `list_profiles`, `fill_with_profile`, `extract_to_csv`, `validate_pdf`, `read_pdf_content`, `read_pdf_pages`, `read_pdf_layout`, `convert_pdf_to_markdown`, `verify_table_proposal`, `render_pdf_page`, `render_pdf_region`, `search_pdf_text`, `get_pdf_resource_uri`, `get_pdf_identity`, `merge_pdfs`, `split_pdf`, `rotate_pdf_pages`, `reorder_pdf_pages`, `inspect_pdf_accessibility`, `compare_pdfs`, `get_pdf_info`, `apply_page_plan`, `get_page_analysis`, `fetch_pdf_from_url`, `create_signature`, `get_allowed_directories`, `list_signatures`, `load_signature`, `get_active_document`, `set_active_document`, `add_signature_field`, `apply_signature`, `prepare_signing_packet`, `detect_signature_zones`, `apply_text`, `reveal_in_finder`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
