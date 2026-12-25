---
title: "Adapt a standard textbook page to every reading level"
source_url: https://academy.claude.com/use-cases/adapt-a-standard-textbook-page-to-every-reading-level
description: "Claude Opus reads a single source page in detail and returns a finished file for each audience that needs it. Here, one textbook spread becomes a slide deck and reading handouts at three levels."
---

# Adapt a standard textbook page to every reading level

## 1. Describe the task

Claude Opus reads a photographed or scanned page closely enough to pick up the small text, diagram labels, and captions, and produces several versions of the materials the way you describe. That applies whether it's a lesson at three reading levels, a training doc for different experience levels, onboarding guides for different roles, or customer docs for different audiences. Opus is also good at producing and checking documents and slides, so the files usually come back complete on the first pass.

Here, a single textbook spread on plate tectonics becomes a slide deck and three reading handouts for one class period.

> I've attached:
>
> - tectonics-textbook-p214-215.jpg (the source spread, including the diagram and sidebar)
> - state-standards-ess2.txt (the standards these need to map to)
> - my-class-roster-levels.csv (which students are at which reading level — A below grade, B at grade, C above)
>
> From the textbook spread, build me:
>
> 1. One slide deck (8–10 slides) covering the core ideas, with the diagram redrawn simply on its own slide
> 2. Three versions of a one-page reading handout — Level A, B, C — same concepts, different vocabulary and sentence length
> 3. A short exit-ticket worksheet (3 questions) that checks the standard, same questions for everyone
>
> Keep every version on the same concepts and the same standard. List the vocabulary you simplified for Level A.

## 2. Give Claude context

Attach the page as a photo or scan, the standards or learning objectives it needs to map to, and your rules for each version. Opus reads the small text and diagram labels in a clear, full-size photo or scan, so the full spread works without cropping to the section you want.

On a paid plan, pick the latest Opus model in the model menu. With [file creation](../../help/features/create-and-edit-files-with-claude.md), the deck and handouts come back as real .pptx and .docx files.

### Required context

- The page as a photo, scan, or PDF
- The standards or learning objectives the materials should map to
- In the prompt, your rules for each version: how many, what changes, what stays the same

## 3. What Claude creates

Claude reads the page, including the diagram and any sidebar text, and builds the materials the way you described. You get a slide deck, the three reading handouts as separate .docx files, and the exit ticket — each mapped to the standard you named. A short note lists what vocabulary was simplified at each level and anything from the page that didn't fit.

> Built from tectonics-textbook-p214-215.jpg, mapped to ESS2-1 and ESS2-2.
>
> Attached: tectonics-slides.pptx (9 slides) · tectonics-reading-A.docx · tectonics-reading-B.docx · tectonics-reading-C.docx · tectonics-exit-ticket.docx
>
> All three handouts cover: plate boundaries (convergent, divergent, transform), what drives plate motion, two surface results (mountains, trenches). Level C adds the mantle-convection sidebar; A and B leave it out.
>
> Vocabulary simplified for Level A: lithosphere → "Earth's outer shell" · asthenosphere → "the softer layer below" · subduction → "one plate slides under another." Sentence length kept under 15 words.
>
> Left out of all versions: the textbook's "Careers in Geology" box (not part of the standard you named).
>
> The diagram on slide 4 is a simplified redraw — three boundary types, labeled, no extra annotation. The original's small inset map didn't reproduce clearly enough to include.

## 4. Follow up prompts

Continue the conversation with Claude to refine, expand, or explore further.

### Add additional versions for more learners

The rules for each version are already stated, so adding a fourth is one line. Opus keeps to your earlier rules while adding the new version.

> Add a Level A-EL version: same as Level A, with a glossary box of the five key terms in both English and Spanish, and one labeled-diagram question instead of question 3.

### Rebuild the deck with a different emphasis

When the slides need to lead with a different idea, ask for the reorder. The file output stays complete on the rebuild.

> Rebuild the slide deck so it opens with the surface results (mountains, trenches, earthquakes) and gets to boundary types second. Keep it to 9 slides.

### Set it up to repeat

Without a project, you upload the page and restate your rules in each new conversation. In a [project](../tutorials/customize-claude-cowork.md), the rules sit in project instructions and the unit's files stay with the project. You can drag the files in, and if you use the desktop app, you can also point the project at the unit's folder so Claude reads from your computer. Write the standards and version rules into project instructions once, and every page in that unit is one short prompt away from the full set of files.

> Build the deck, three reading handouts, and exit ticket for tectonics-textbook-p218-219.jpg. Use the standards and version rules in project instructions.

## 5. Tricks, tips, and troubleshooting

**Match the model to the work**

Opus models are built for tasks that need close reading and a finished file at the end, like this one. Sonnet models are the everyday choice for drafting, planning, and back-and-forth on a lesson idea. Haiku models are the quick option for a fast answer or a simple rewrite. Here, the input is a dense page image and the output is a set of documents, so start with Opus.

**For more than one lesson, point a project at the folder**

Without a project, you repeat your instructions and attach your files in every new conversation. In a project, your standards and version rules go in the project instructions, and the unit's source pages go in the project's files. Drag the pages in, or use the desktop app to point the project at their folder. The same prompt then produces the deck and handouts for every page.

**Ask Claude to list its changes alongside the output**

Whenever Claude is rewriting, simplifying, or adapting something you gave it, add a line to the prompt asking for a list of what it changed and what it left out. That list is what you review. You check the decisions Claude made rather than comparing every output to the original yourself.

## 6. Ready to try for yourself?
