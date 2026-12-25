---
title: "Use Claude Academy from Claude"
source_url: https://academy.claude.com/help/mcp
description: "Claude Academy is Anthropic’s free learning site for Claude. The Claude Academy connector lets Claude search Academy’s courses, tutorials, and use cases and read them for you in the conversation. It’s read-only, and you don’t need an account or sign-in."
---

# Use Claude Academy from Claude

Claude Academy is Anthropic’s free learning site for Claude. The Claude Academy connector lets Claude search Academy’s courses, tutorials, and use cases and read them for you in the conversation. It’s read-only, and you don’t need an account or sign-in.

## What the connector does

The connector is a Model Context Protocol (MCP) server at `https://academy.claude.com/mcp` with four read-only tools. Ask for a course on a topic, browse what is available for a product, or open a tutorial and work through it with Claude. Every answer links back to academy.claude.com so you can continue on the site.

### Search Claude Academy `search_academy`

Keyword search across courses, lessons, tutorials, and use cases, optionally limited to one kind of content or one product. Returns ranked results with links, and says which pages include video.

### Get a Claude Academy item `get_content`

Reads one item by its Academy path or URL. Lessons, tutorials, and use cases come back in full; a course returns its summary, objectives, and ordered lesson list. A quiz or members-only lesson returns its title and a link to open it on the site. A page with video says how many.

### List Claude Academy content `list_content`

Lists everything published on Academy, optionally filtered by kind or product. Courses show their lesson count; lessons are listed only when you ask for kind=lesson (or through their course). Items with video say how many.

### Show a Claude Academy item `show_content`

Shows you one course, lesson, tutorial, or use case. In apps that support it, the item appears as an interactive card in the conversation, where you can read it with its images. Picking a lesson on a course’s card usually opens it there. Most exercises run in the card when you use Claude in a recent version of the desktop app or of Chrome on a computer. What you type in them clears when you change lessons or close the card. Where an exercise can’t run, the card links to it on the site. You watch videos, take quizzes and quick checks, and read members-only lessons outside the card. Other apps get the item’s text and link, as with get_content.

Content is English-language; Academy’s translated pages aren’t searched. You can filter by kind (course, lesson, tutorial, use case) and by product — Claude, Claude Cowork, Claude Code, the Claude Platform, and the other products Academy covers.

## How to add it

### Claude on the web and desktop

1. Open [Claude Academy in the connectors directory](https://claude.ai/directory/claude-academy).
2. Connect it to Claude. There is nothing to sign in to, so it’s ready immediately.
3. In a chat, click **+** in the message box and make sure Claude Academy is enabled. It’s listed under **Plugins** or **Connectors**, depending on your account.

On Team and Enterprise plans an organization owner may need to enable the connector for the organization first. If it is not in the directory yet, add it as a custom connector named “Claude Academy” with the URL `https://academy.claude.com/mcp`.

### Claude Cowork

Cowork uses the same connectors as Claude on the web and desktop: connect it once with the steps above and it is available in Cowork.

### Claude Code

```
claude mcp add --transport http claude-academy https://academy.claude.com/mcp
```

Then `/mcp` inside Claude Code shows it as connected.

### Other MCP clients

It’s a standard Streamable HTTP server. Opening [https://academy.claude.com/mcp](https://academy.claude.com/mcp) in a browser returns a ready-to-paste JSON configuration snippet.

## Try these prompts

- “Search Claude Academy for courses about building MCP servers and give me the links.”

  search_academy

- “List every Academy tutorial for Claude Cowork.”

  list_content

- “Open the Academy tutorial at https://academy.claude.com/tutorials/teach-claude-your-way-of-working-using-skills and walk me through it step by step.”

  show_content

- “What does the Claude Code 101 course cover? Show me its lesson list.”

  get_content

- “Which Academy courses are about AI fluency for educators?”

  search_academy

## Troubleshooting

### Claude Academy is not responding, or shows a connection error

The endpoint is `https://academy.claude.com/mcp` exactly (a trailing slash is fine). Opening it in a browser should show a short JSON configuration. If that works, the server is up and the problem is on the client side: check that the connector is enabled in the chat’s + menu or, in Claude Code, run `/mcp`. If your network blocks academy.claude.com, ask your IT team to allow it.

### Claude says it cannot find something that is on the site

Search covers English content only, and the index refreshes with each site release, so very new content can lag briefly. Try a broader keyword, or give Claude the page URL and ask it to read that page.

### A lesson came back as an outline only

That lesson is a quiz, or is members-only on the site, so the connector carries its title but no text. Follow the link to open it on academy.claude.com.

### Claude gave me text or a link instead of a card

Not every app can show the card. Claude usually shows it when you ask for the item itself, for example “Show me that lesson,” and may ask for your permission first. Without the card, you still get the link, which opens the item on academy.claude.com.

### “not_found” or “invalid_path” when opening a URL

Reading an item uses the path of the link you give, for example `/tutorials/…`, `/courses/…`, or `/use-cases/…` on academy.claude.com, or the full URL starting with https://; a typo gives not_found. Check the link, or search first and use a result’s URL. A course limited to certain organizations also gives not_found, so open it on the site instead.

### My progress and completion badges are missing

The connector only reads public learning content. Sign in at academy.claude.com to see your progress and completion badges.

## Privacy

The connector is anonymous: there’s no account, sign-in, or token, and it doesn’t know who you are or see your conversation. It receives only the search words or page path Claude sends for a tool call and returns public Academy content. Server logs record which tool was called, the filter values used, the Academy page that was read, how many results came back or an error code, and the MCP client’s reported name and version — never the search text or who you are. Where search ranks by meaning, one of Anthropic’s service providers may also process the search words. See [What happens to what I type in search?](faq.md#what-happens-to-what-i-type-in-search)

The card also calls the connector itself, with the page’s path and which images or exercise code it needs, and the logs record those calls the same way. What you type in an exercise isn’t saved, and the card doesn’t send it to the connector or to Claude. When you open a lesson from inside the card, the card tells Claude which lesson is open. Sometimes picking a lesson writes a message from you asking Claude to teach it instead. In some apps, your browser loads the card’s images and fonts directly from academy.claude.com.

Anthropic’s [Privacy Policy](../../company/legal/privacy.md) and [Usage Policy](../../company/legal/usage-policy.md) apply.

## Support

Questions or problems with the connector: [contact support](faq.md#how-do-i-contact-support), or start with the [Claude Academy FAQ](faq.md). Found a mistake in a course or tutorial Claude read to you? Send us the page and the snippet in the support chat and we will route it to the content team.

> **For developers**
>
> The server is stateless and POST-only; one request is one JSON-RPC message, and auth-discovery probes get a JSON 404 because there is no authentication. The card is an MCP App. It loads pages, images, and exercise code through three more read-only tools, `get_content_html`, `get_content_image`, and `get_content_code`, which are marked as app-only. A client that ignores that marking lists them too.
