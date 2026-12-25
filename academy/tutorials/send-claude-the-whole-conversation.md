---
title: "Send Claude the whole conversation with each new message"
source_url: https://academy.claude.com/tutorials/send-claude-the-whole-conversation
description: "Save every message in a list and send Claude the whole list, so Claude always knows what's been said."
---

# Send Claude the whole conversation with each new message

When people chat with Claude in your app, they expect Claude to remember what they've said. But the Claude API doesn't remember earlier messages. So your app needs to send Claude the whole conversation with each new message.

For example, an online clothing shop's app lets customers ask Claude about returns. Here's a chat with a customer named Leo, who wants to return a rain jacket:

*[Interactive exercise: A chat between Leo and Claude in the shop's app]*

If the app sent only Leo's question, Claude wouldn't know what "it" means.

**To help Claude remember a conversation, save every message in a list. Send Claude the whole list with each new message, and don't change what's already in the list.**

> **The shop and its app are made up for this tutorial.** Before you run any code, follow the [quickstart](../../api-guides/get-started.md) to set up the Claude API.

## Save the conversation in a list

Your app keeps one list of messages for each conversation. When someone writes a new message, your app does two things. Here's what the shop's app does when Leo asks, "Can I still return it?"

*[Interactive exercise: The two things the app does with the list of messages]*

In the shop's app, the list is named `history`, and a function named `ask` does both things. Click any part of the code to see what that part does:

*[Interactive exercise: The ask function]*

To try the `ask` function, put these setup lines at the top of your file:

```python
import anthropic

client = anthropic.Anthropic()
SYSTEM_PROMPT = ("You answer questions about returns for a clothing shop. "
                 "Unworn items can be returned within 30 days of delivery.")
```

Leo's conversation starts with an empty list. Then the app calls `ask` each time Leo writes:

```python
history = []

ask(history, "My rain jacket from order 4821 was delivered on November 2. "
             "It's unworn, but a size too small.")
response = ask(history, "Can I still return it?")
```

> **Start a new list for each conversation.** If two customers shared a list, Claude could tell one customer about the other customer's order.

If you don't want to send the whole conversation every time, try [message threads](../../api-guides/build-with-claude/message-threads.md), a beta feature.

## Save all of Claude's reply

Claude's reply can include more than the answer that people read. The reply comes in pieces called blocks, and two kinds are common:

- **Thinking blocks** contain Claude's thinking before the answer. With Claude Opus 5.6, the blocks look empty by default, but they still contain the full thinking in encrypted form.
- **Text blocks** contain the answer.

Save every block exactly as Claude sent it, even the blocks that look empty. When your app sends the thinking blocks back with the next message, Claude can build on that thinking.

The `ask` function saves every block, because `response.content` is Claude's whole reply. To show people only the answer, pick out the text blocks:

```python
for block in response.content:
    if block.type == "text":
        print(block.text)
```

## Don't change what you've already sent

During a conversation, keep three things the same:

- Every message in the list, including Claude's replies
- The system prompt
- Any tools, which are functions that Claude can use

If your app changes one of these, Claude's saved thinking no longer matches the conversation. On [some models](../../api-guides/build-with-claude/preserved-thinking/prefix-checks.md#what-each-model-does-when-the-prefix-check-fails), including Claude Opus 5.6, the API can then return a 400 error instead of a reply. If your app needs to change one of these, see [what to do instead](../../api-guides/build-with-claude/preserved-thinking/change-tools-or-instructions.md).

If an earlier message is wrong, put the correction in the next message. For example, Leo might realize that he gave the wrong order number. The app keeps Leo's first message as it is, and Leo gives the right number in his next message.

> **Tell Claude today's date.** Claude doesn't know the date, which is why Claude told Leo, "Yes, as long as today is December 2 or earlier." If your app's answers depend on the date, start the person's next message with a sentence like "Today's date is November 19, 2026." Don't put the date in the system prompt, because the system prompt needs to stay the same during a conversation.
