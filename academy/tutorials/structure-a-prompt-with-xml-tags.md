---
title: "Structure a prompt with XML tags"
source_url: https://academy.claude.com/tutorials/structure-a-prompt-with-xml-tags
description: "Wrap each part of your prompt in a descriptive XML tag to help Claude tell the parts apart."
---

# Structure a prompt with XML tags

A prompt often has several parts, such as your instructions and a document for Claude to read. XML tags are labels in angle brackets, such as `<new_policy>`, that show Claude what each part is.

To see why tags help, pretend you're Claude. An online shop's app sends you this prompt:

```
Summarize the new text of our returns policy in two sentences for
the help center. The old text is there for background.

Returns are accepted within 30 days. Sale items can be returned for
store credit. Return shipping is free for members.
Returns are accepted within 45 days. Opened electronics can't be
returned. Refunds go to the original payment method.
```

Which policy is new? The prompt doesn't say, so you'd have to guess.

Claude can't tell either, so Claude might summarize both policies to be safe. Then customers who visit the help center would see two different deadlines for returning an item.

Now suppose the app wraps the old policy in `<old_policy>` tags and the new policy in `<new_policy>` tags. The tags tell Claude which policy is new, so Claude can summarize the right one.

**Wrap each part of your prompt in its own XML tag, and name the tag for what's inside.**

> **The online shop and its policies are made up**
>
> Claude's replies on this page come from Claude Opus 5.5. Yours might look different.

## Add XML tags to a prompt

XML tags come in pairs. The opening tag, such as `<new_policy>`, goes before a part of your prompt. The closing tag, `</new_policy>`, goes after that part and has a slash before the name. Together, the two tags show Claude where that part starts and ends.

Tags are plain text, so you type them right into the prompt in your app's code. Here's how the online shop's app does that in Python:

```python
prompt = f"""<instructions>
Summarize the new text of our returns policy in two sentences
for the help center. The old text is there for background.
</instructions>

<old_policy>
{old_policy}
</old_policy>

<new_policy>
{new_policy}
</new_policy>"""
```

This prompt has three parts: the instructions, the old policy, and the new policy. Each part gets its own pair of tags. Before sending the prompt, the app replaces `{old_policy}` and `{new_policy}` with the text of the two policies.

With the tags in place, Claude summarizes only the new policy:

```
You can return most items within 45 days of purchase, and refunds go
back to your original payment method. Opened electronics can't be
returned.
```

Below, try the prompt with tags and without them. Then swap the order of the policies to see whether Claude still summarizes the new one.

*[Interactive exercise: Add or remove the tags]*

> **To control the format of Claude's reply, add instructions**
>
> Tags tell Claude what each part of your prompt is, but not how to write the reply. For example, if Claude adds a comment after the summary, you could add "Reply with only the summary" to your instructions. [Write a prompt your app can ship](write-a-prompt-your-app-can-ship.md) shows how to write instructions like that.

## Choose names for your tags

There's no official list of tag names, so you choose your own. Each name should say what's inside the tag, so Claude knows what that part of the prompt is.

A name such as `text_2` doesn't tell Claude much. Suppose the online shop's app puts the old policy in `<text_1>` tags and the new policy in `<text_2>` tags. Those tags show where each policy starts and ends, but the names don't say which policy is new. Claude has to guess again, and might start a reply with "I'm assuming Text 2 is the new policy." That guess is correct, but Claude's next guess might be wrong.

**Quick check:** A school's app asks Claude to give feedback on a student's essay. The prompt includes the student's essay and a sample essay that the teacher wrote. Which tags should the app put around the two essays?

- \<essay_1> and \<essay_2> — Numbers don't tell Claude which essay is the student's.
- \<student_essay> and \<sample_essay> **(correct)** — Right: the names tell Claude which essay is which.
- One pair of \<essays> tags around both essays — One pair of tags doesn't show Claude where one essay ends and the other starts.

## Where to go next

Now you can add tags to a prompt of your own. Choose a prompt with at least two parts, such as your instructions and a document.

1. Send the prompt without tags, and save Claude's reply.
2. Wrap each part of the prompt in a tag that says what the part is. Leave the rest of the prompt as it is.
3. Send the prompt again with the same text filled in, and compare the two replies. Check whether Claude mixed up any parts, such as by summarizing the wrong document.

If Claude doesn't mix up any parts in either reply, try a prompt with parts that are easier to confuse, such as two versions of the same document.

Claude's replies vary, so one comparison is only a start. To test your prompt many times, use an eval, which is a test that measures Claude's replies against goals you set. The [Introduction to evals](https://academy.claude.com/courses/introduction-to-evals) course shows you how.

> **Tags alone don't protect your app from harmful instructions**
>
> Text that other people write, such as a customer's message, could include instructions meant to trick Claude. If your prompt includes text like that, read [Mitigate jailbreaks and prompt injections](../../api-guides/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks.md).
