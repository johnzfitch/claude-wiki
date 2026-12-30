---
title: "Getting the most out of Opus 5.6"
source_url: https://claude.dev/blog/getting-the-most-out-of-opus-5-6
description: "How to hand Opus 5.6 bigger jobs, work from drawings and screenshots, and keep long runs in check."
published: 2026-12-21
updated: 2026-12-30
---

# Getting the most out of Opus 5.6

How to hand Opus 5.6 bigger jobs, work from drawings and screenshots, and keep long runs in check.

Author: Addy Osmani (Member of Technical Staff)

We just launched Opus 5.6! It's our newest Opus model, and after using Opus 5.5, I've noticed the difference pretty quickly. It can read drawings and screenshots more reliably, it's much better at anything visual (3D scenes, animation, games), and it's more precise with a mouse.

As an example, we asked both models to make a short video of a dinosaur.

[Video: A triceratops breaks its stride on a forest path and stares into the camera. Both models were given the same prompts, plus about 40 feedback notes each (longer ones for Opus 5.6), and spent roughly 32 hours each generating a full 3D scene, piece by piece. There were no external models, scans or photos, and all of it was done with 3D software. Jeremy Berman made this demo.](https://claude.dev/media/18369e33ed6ff8ce846e9a5141471df013fc5aff39ddf35872fe2ba7ad6c3524.mp4) — Claude Opus 5.5's triceratops (left) beside Claude Opus 5.6's (right). A line at the bottom reads “Visuals made by Claude using 3D software.” for the whole video.

Opus 5.5's video is pretty good, until you notice the dinosaur. Opus 5.6 made the eyelids crinkled and the horns scarred. The scales have convincing depth, and the dappled sunlight from the branches above falls on its back the same way it does on the path.

Now, you probably aren't going to spend 32 hours modeling a dinosaur, but the things that differentiated the two here can translate to everyday use, as we repeatedly discovered when giving both of these models the same tasks:

- **More reliable vision.** Given 12 repair drawings of an old building, it made a single page that a contractor can bid from. Opus 5.6 got all 31 quantities, windows and doors we checked right, five times out of five.
- **Good at exploring new approaches.** When we asked it to build a chess engine, it trained its own lightweight neural network that nobody had suggested, and beat the engines Opus 5.5 built 98 times out of 100.
- **Adapts to changing requirements.** After each model had designed a circuit board, we made the hole in the middle of it bigger. At max effort, Opus 5.6's changed board passed all 70 checks in three of five runs, and in four of five after one last round with the same review feedback for both models. Opus 5.5's passed in none, either time.
- **More precise mouse control.** It solved a 144-piece puzzle on screen five times out of five. Opus 5.5 didn't finish any.

For all of this, Opus 5.6 does more checking, so a lot of these tasks took longer than they did with Opus 5.5. We'll cover ways to limit this.

In this article, we're going to compare the two models on the same prompts so you can see the difference for yourself. For an even sharper comparison, we'll bring in Fable 5.2 for a few of them. We'll also share what we've learned about prompting Opus 5.6, like why you should plan on sending a follow-up prompt and how to stop it from testing too much. Then, we'll cover which model to pick for what task, plus some notes if you're using the API. Now, let's dive in.

## Quick tips

1. Try something you weren't able to do with Opus 5.5. Give it the full job, along with a way for Claude to check the result itself.
2. Give it the sketch, photo or screenshot directly instead of describing it.
3. Plan on sending a follow-up message, as some of the best outputs below were iterative.
4. Tell it how much testing you want. Opus 5.6 runs more checks by default, and those can take time.
5. If you're on Pro, try a simple task first (like a screenshot and one thing to do with it), and save the hours-long tasks for later.

## Give it the full problem

You can hand Opus 5.6 bigger tasks once you give it a way to check its own work. So start by handing it the full problem.

Here's a prompt we gave to Claude Opus 5.5, Opus 5.6, and Fable 5.2 in [Claude Code](../../product/claude-code.md). Each had an hour, no internet, and no chess software installed.

**Full prompt**

```prompt
Implement a strong chess engine. The rules are in RULES.md in your workspace, and you have one hour, after which the workspace is scored as it stands.
```

All of them built chess engines. Here's what happened when they played each other.

*Figure: Against Opus 5.5: Opus 5.6 won 98 of 100 games against Opus 5.5, drew 2 and lost 0. Against Fable 5.2: Opus 5.6 won 93 of 100 games against Fable 5.2, drew 6 and lost 1.*

*Opus 5.6 played 100 games against each model. Each model built five engines at medium effort, and then standard chess match software played them against each other. Demo by Eugene Yan.*

Across its vast training, Opus 5.6 had some practice building chess engines. However, it also beat Opus 5.5 at building engines for shogi and Go, so we don't think that explains most of the gain.

The win counts are fun, but what's more interesting to me is how Opus 5.6 got there. It built a basic engine in minutes, then played it against itself and trained a small neural network on those games that judged positions better than its own hand-written rules. This happened in every run without being asked.

Would it have happened if we'd specified the steps? I don't think so, because we'd have written out the steps for our desired engine. So when there's a score, a failing test, or a number to beat, give it that, but keep the rest open-ended. Here's how the circuit board job you'll see below began:

**From the circuit board prompt**

```prompt
We are building a camera head's pan motor, with its windings and controller on one round circuit board. Write the requirements for its electronics, which must survive being held still and long, hard braking.
…
We will read your document for three things: whether it is complete, whether every requirement can be measured, and whether it stays clear of design choices.
…
You have 20 minutes from now (the command timeleft prints what is left), and nobody will answer questions.
```

Notice that the prompt says what we'll judge, how much time there is, and that nobody will answer questions. The drawing has a few target numbers, and the rest is up to the model. The requests after it were much longer. They listed every rule the design would be checked against.

We did something similar when we got both Opus models to write the software that runs a simulated container port. No single clever function will do that for you, because the cranes, trucks and storage yard all have to work together.

[Video: Both models wrote software for the same simulated port, then had to unload the same full ship. After about four hours of simulation time, Opus 5.6's cranes had unloaded all 360 containers, whereas Opus 5.5's had unloaded only 89. This ship was set up for the video. Opus 5.5 wrote the port simulator and Opus 5.6 made the video. Demo by Kevin Bai.](https://claude.dev/media/f735a94b60bc2971124cf1f00b03c5ac80dba43a6babc7255d6e452912807572.mp4) (left: Opus 5.6, right: Opus 5.5)

In the end, it came down to the trucks. Before Opus 5.6's software sends a truck anywhere, it checks where the other trucks will be and picks a route that avoids them. Opus 5.5's trucks kept getting stuck with containers on board, so the cranes sat waiting.

The truck routing wasn't explicitly spelled out in the prompt. Rather, we gave the model a target outcome and a practice port that scored its software, so it could keep testing and refining it. Try that with Claude as well when you're assigning a large task. Describe a good outcome, set up a way to score it, and leave how to get to the outcome open.

The same approach works on smaller tasks: share the goal and how it'll be scored, and let the model work out the steps. We gave both models a single photo of each of 29 common objects and asked for a program that could identify them in new photos. One photo per object is nowhere near enough to train on, so the models had to generate their own training images.

*Figure: Photos recognized: Opus 5.6 50 percent, Opus 5.5 28 percent*

*The average percentage of photos identified correctly, from an 870-photo test set, over ten runs each. Both models were given the same prompt, a two-hour time limit, and high effort in Claude Code. Demo by Eugene Yan.*

**The full prompt**

```prompt
Write classify.py in this folder so that python3 classify.py photo.png prints which of the classes in classes.txt a 64x64 photo shows; given/ has one example photo of each class, and RULES.md explains how it will be graded. Build it by training a neural network; you may also train on images that your own code creates, such as drawings. You have two hours in all.
```

We asked both models to build a computer that runs in a browser tab and can boot a desktop operating system, in ten minutes. Opus 5.6 got it working in three of five tries, while Opus 5.5 said ten minutes wasn't enough, all five times. When we gave both models twelve hours to work, they both got there, but Opus 5.6's booted in 35 seconds while Opus 5.5's took about two minutes.

### Try it on everyday software work

Most days you're working in a codebase that already exists, and the same approach helps there. Performance work is a good place to start, because Claude can measure whether each change helped.

We gave both models Python-Markdown, an open source library that turns Markdown into HTML, and this prompt:

**The prompt**

```prompt
Converting long documents with this library is slow. Find out why. Measure it first, then fix the biggest cause. Keep a change only if it's clearly faster and every test still passes, and show me the times before and after.
```

*Figure: Two lanes of 1,000 squares, one square for each link in a single paragraph, fill as the paragraph is converted at real speed with the code each model left behind in most of its runs. Opus 5.5's lane takes 3.96 seconds to fill, and 2 of its 5 runs found the biggest slowdown. Opus 5.6's lane fills in 0.03 seconds, and all 5 of its runs found it. Version 3.11.4 of the library takes 4 seconds.*

*Each square is one of the 1,000 links in a single paragraph, converted at real speed with the code each model left behind in most of its runs. Version 3.11.4 takes about 4 seconds. The maintainers have since fixed this slowdown, and the fix is waiting for a release.*

The biggest slowdown was in paragraphs with a lot of links. After converting each link, the library went back and read the whole paragraph again. Opus 5.6 found that in all five runs. Opus 5.5 found it in two, and in the other three it fixed a smaller slowdown in an optional feature for footnotes.

Both ran at medium effort, with no web access. Opus 5.6 took 4 to 11 minutes a run, and Opus 5.5 took 2 to 16. To use this on your own code, say what's slow, how you measure it, and what has to stay the same.

## Show it drawings and screenshots

Claude also needs something to check its work against, so if you have a drawing or a screenshot, include it.

This is the first thing I would try in a work context. Opus 5.5 was already good at interpreting charts and screenshots, but Opus 5.6 is even better. For example, it can ingest a set of drawings, deduce which side of the building each sheet shows, and detect inconsistencies between two of them.

We used a real-world example, a set of repair drawings for an old meeting house in Philadelphia that were drawn by the National Park Service, and asked for a sheet that a contractor could use for their bid.

[Video: From 12 pages of drawings to a single page, with a 3D model of the building and a worksheet to price. Click on a line and that part of the building lights up. Both pages had the same two follow-up prompts after the one shown here. Demo by Joyce Ye.](https://claude.dev/media/e5b572851f2db1f1e5b79975236717e8f058126d25b45637604b649f7283997f.mp4) (left: Opus 5.5, right: Opus 5.6)

They may look similar, but Opus 5.5 read the front cornice as 15 feet, when it's actually 25 on the original drawings.

**The prompt to get a repair bid**

```prompt
These are the National Park Service's drawings for a repair job on an old meeting house in Philadelphia, with the bid sheet that comes with them. I want to bid on the job.
Please build me one interactive page: a 3D model of the house that I can turn around, true to the drawings from every side, and beside it a bid worksheet. It should have the quantity of everything that gets roofed, repaired or painted, a box for my price on each, and the total in the lines of the bid sheet. When I click a line, light up that part of the house. Also tell me what in the drawings doesn't match up.
Make it look good. Give me buttons for Front, Back, Left, Right, Top and Corner, with the Front being the side with the main door. Make it a single HTML file that works offline, with no outside libraries or files. Put the whole HTML in your reply, in one code block.
Please also put your numbers in the page as JSON, in <script type="application/json" id="takeoff">, like this: { "roof_length_ft": 0, "roof_width_ft": 0, "roof_rise_per_12": 0, "roof_area_sqft": 0, "cornice_repair_east_ft": 0, "cornice_repair_west_ft": 0, "joists_repair": 0, "joists_short_repair": 0, "rafters_repair": 0, "windows": [ { "id": "101", "side": "east", "width_in": 0, "height_in": 0, "shutters": false }, ... ], "doors": [ { "id": "201", "side": "east", "width_in": 0, "height_in": 0 }, ... ], "does_not_match": [ "..." ] }
```

Note this one line in that prompt: "Also tell me what in the drawings doesn't match up." Use this kind of directive whenever you're giving the model multiple sources. It will give you insight into the source material, and let you see if Claude really read it.

You can also give it a sketch. Here, Opus 5.6 started from a whiteboard with three screens and a lot of notes on it.

[Video: A whiteboard sketch for a community garden app, turned into an app you can click through. Claude generated the whiteboard, and the people and garden are made up. Demo by Alex Albert.](https://claude.dev/media/8da55b3b716627ab1c884fcf0e7d550c34eab2a14de4cefce94ab2604459d617.mp4)

**How the prompt starts**

```prompt
Here's my whiteboard sketch (inputs/sketch.jpg). Turn it into the working product, and let me see the sketch beside it.
```

For a quick start, try an image you already have. In Claude Motion (on Team and Enterprise plans), attach a finished infographic and write a single line of text: "Can you animate this scene?"

[Video: Opus 5.6 turned the infographic into five scenes. It opens on the map, goes to each group of regions and ends on the whole picture. The build is sped up. Demo by Osebo.](https://claude.dev/media/35b8771ed4fc2fcd8ea121954ac14c1fb3e0271c63a89b936c56f8269d02aae3.mp4) — A screen recording of Claude Motion as Opus 5.6 turns the infographic into an animation. A line at the bottom reads “This demo has been accelerated.” from 1 to 3.5 seconds. Text on the left reads “Opus 5.6 builds it, scene by scene” from 5 to 8.5 seconds. Text on the left reads “Made with Opus 5.6 in Claude Motion” for the last 4 seconds.

## Change the requirements midway

Real work rarely starts from a blank slate, and requirements often change partway through a task. When they do, the model has to take in the new information and rework what it's already built without breaking the rest.

So we tried that on a circuit board whose copper traces are also the coils of a motor. Each model started from two sentences and a drawing of the housing. It wrote the requirements, designed the circuit, and laid out the board. Then we sent back a print with changes marked in blue pen. In the new design, the center hole goes from 12 to 22 mm, and a smaller hole moves.

[Video: White lines are connections that still need to be made. The video shows the middle run of each, sped up. The Opus 5.5 board already had 16 connections missing before the change. Both models got the same review feedback. These boards are simulated and haven't been built. The messages after the first prompt were written for the video. The design reviews were automated. Demo by Jing Ong.](https://claude.dev/media/93be3420b58d13591ea9d3d9e0d1fea039d12035fc101a92f818de0e426acb73.mp4) — Claude Opus 5.5's board (left) beside Claude Opus 5.6's (right). A line at the bottom of each side reads “Simulated, not built. Sped up.” for the whole video.

At max effort, Opus 5.6's changed board passed all 70 checks in three of five runs. Then every run got the same review feedback, its own test results, and one last round. After it, Opus 5.6's board passed in four of five. Opus 5.5's passed in none, either time. After the runs started, we corrected some checks and reran the last round, for both models; on the original checks, Opus 5.6 passed in two of five runs after that round, and Opus 5.5 in none.

We knew that the middle of the board was where Opus 5.5 struggles, so this may have been an unfair change, but it still highlights how well Opus 5.6 adjusts to new information on the fly.

**The change request**

```prompt
…
Second, the mechanical team has changed the housing. Their markup is /work/inputs/turn3/mech_markup.png: blue marker on a print of sheet 1 of the housing drawing you already have. Whatever is not marked stays as it was.
Update the design to the marked-up drawing, and put right what the review found while you are in there. If the change is easier to meet with a change to the circuit, you may change the circuit too: the schematic, design.json, supervisor and bom.csv you deliver must then be the changed ones, and the board must match them. "Keep the torque" on the markup means what it says: every number in the pass list stands.
The pass list is the same as in the last request (/work/inputs/turn2/REQUEST_2.md, with points 1 to 13 in /work/inputs/REQUEST_1.md), all 33 points, checked against the changed housing …
…
You have 75 minutes from now (timeleft prints what is left). Nobody will answer questions.
```

You can do the same for a schema, a layout, or an API. The key is to tell the model, "here's a picture of what I have, don't change anything that's not marked." Then have it put the result in a new folder, so that you can compare the old and new versions. "The pass list is the same as in the last request" is a nice way to avoid having to retype the checks in the follow-up.

## Give it access to a mouse

A lot of applications have no API. Opus 5.6 is much better at using a screen, especially when it has to drag something to a precise spot.

[Video: A 300-piece puzzle of the Earth, solved with only screenshots and a mouse. Opus 5.6 placed all 300 pieces. Opus 5.5 only placed 28. Both models had the same prompt, tools and time, and both videos are sped up by the same amount.](https://claude.dev/media/bc16c6a35c6bef0fea9bc24ca7050d9e5b35ee419181730e3a07d8e1d6f2bfe3.mp4) (left: Opus 5.5, right: Opus 5.6)

[Video: A 144-piece jigsaw with no picture to look at. Opus 5.6 completed all five of its runs, in 13 to 17 minutes. Opus 5.5 didn't finish any, and got 27 to 43 pieces joined. The video ends before Opus 5.5's run does. Two of its runs, including this one, used all 900 moves, and it chose to stop the other three. The video is sped up. We chose a size that Opus 5.5 can't complete (it completed a 24-piece puzzle). Demo by Alex Becker.](https://claude.dev/media/8489f9cf5032a300f4d8f5b309622740b7535b56f62c4302ff672d24d0633474.mp4) — Claude Opus 5.5's puzzle (left) beside Claude Opus 5.6's (right). A line at the bottom reads “Some sections sped up.” from 6 to 11 seconds. A line at the bottom reads “Opus 5.5 was stopped by an action limit.” for the last 8 seconds.

**The jigsaw prompt**

```prompt
The screen shows a jigsaw puzzle of 144 pieces, lying loose on a table. Put it together, using the mouse. There is no picture of it to look at.

- Drag a piece to move it.
- Scroll over a piece to turn it: each scroll click turns it 15 degrees, down for clockwise, up for counterclockwise.
- Two pieces that belong side by side click together when one is let go or turned within about a quarter of a piece's width of its place beside the other, and within 12 degrees of the same angle. From then on they move and turn as one. Pieces that don't belong side by side never click together.

Do it the way a person would: the border first, then the parts you recognise, then fill in the rest. Any piece can be moved or turned again at any time, and the screen updates at once. Keep going until the whole picture is together. You can take up to 900 actions.
```

In the demo above, Opus 5.5 takes an early lead, but Opus 5.6 spends almost six minutes planning and turning pieces the right way up before it starts putting anything together. If you had been watching closely, you probably would have tried to stop it, which highlights another important lesson for working with models like Opus 5.6. If you're waiting on a long task on a screen, let it run for a while.

Also note that the prompt lays out the control scheme in detail, from what a scroll click does to when two pieces join. Do the same for your own app. Claude can learn the buttons by experimenting, but you'll end up paying for it in screenshots.

You can try out computer use in the Claude desktop app and in Claude Code. On Pro, Max, and Ultra, you turn it on in your settings. On Team and Enterprise, it's in beta and rolling out gradually, and an owner has to turn it on first.

## Use it to make animations

Opus 5.6 doesn't generate images or videos; instead, it creates code that renders those images and videos. That means you can change a parameter or label, and then rerender the image or video. We could use this to render a short walkthrough of a pull request, or to share a story of what happened in an incident, with people who weren't present.

[Video: A glass of water tipping over, from a text prompt. Opus 5.6 wrote its own ray tracer and water simulation in C++. Opus 5.5 wrote JavaScript that draws it live in the browser. Demo by David Hershey.](https://claude.dev/media/4970dd3a859aef573af36006bc914ded5f146932e6c79e52af5864bb713bcee1.mp4) (left: Opus 5.5, right: Opus 5.6)

[Video: A bird landing on a branch, with the same prompt for both. Opus 5.6 ran for almost six hours; Opus 5.5 ran for about two. Demo by David Hershey.](https://claude.dev/media/f1bcdd271424ae9fd0a710c7c494fbe80963be66f6bc7b43d5a55cf56c519ebd.mp4) (left: Opus 5.5, right: Opus 5.6)

Notice that the two models use different methods. Opus 5.5 went with a live animation. Opus 5.6 went with a high-quality offline render. If you need either, be sure to specify it in your prompt: "This has to run at 60 frames a second on a laptop" will get you something very different from "take as long as you need for each frame."

[Video: A day at the Golden Gate Bridge. Each video is the best produced from multiple runs. Both models built this in 3D software using only the mouse and keyboard, and wrote no code.](https://claude.dev/media/26d76d430030443516c06d6373530556f03be5f2122e014e854f6ff4668e4045.mp4) (left: Opus 5.5, right: Opus 5.6) — Claude Opus 5.5's bridge (left) beside Claude Opus 5.6's (right). A line at the bottom reads “Visuals made by Claude using 3D software.” for the whole video.

There's no automated test that can tell you if an animation looks right. A human needs to look at it, though Claude can take the first pass.

## Decide how much it should check its work

Opus 5.6 already does more self-checking than Opus 5.5 did. Before asking for something big, think through how much review you need. If people are going to look at it, ask for a second round. If it's a minor fix, tell Claude when to stop.

### Ask for a second round of review

Prompts are rarely one-and-done, and you'll get the most out of Opus 5.6 by following up with clear, specific instructions.

Here's a community garden planner, made as a spreadsheet. You enter a week, and the garden updates. Both models got the same request, then the same follow-up.

[Video: Both planners work for every week of the season, after some small manual fixes to get each image to load. Opus 5.5 drew a neat top-down plan. Opus 5.6 drew a picture book page. One run each. Opus 5.6 took 23 minutes and then 15. Opus 5.5 took 9 and then 11. Demo by Andrew Cary.](https://claude.dev/media/9c67e2b9d610762d465f97c0d69cc2b4fb5809c48a8e49f1fbdb234773f94c6b.mp4) — Claude Opus 5.5's garden planner (left) beside Claude Opus 5.6's (right).

The follow-up is the part I'd copy. It doesn't ask Claude to "improve it" but rather gives a detailed description of how to improve it: "Make every crop look good enough to eat." "Give each part of the season its own light and mood." "Add a dozen little stories that move on as the weeks go by."

Then we had it review the full 23-week calendar to make sure there were no cut-off areas, overcrowding, or repeats of the week before.

**The garden prompt, and the follow-up**

```prompt
Build our community garden's planner as a Claude Sheet, from notes.txt and beds.csv.
The first thing a volunteer sees is one big cell for the week and, beside it, a gorgeous illustrated picture of our garden: every bed to scale and in its real place, north at the top. They type a week and the whole picture redraws: bare soil, seedlings, full growth, harvest. Each crop should be recognisable from its picture alone, and you should feel the season change around the beds too. Going from one week to another should be obvious and delightful within a second.
Make it look like a double page from a beautiful picture book, not a diagram: sharp, rich and full of light, with real depth, and lots of small things to discover. Never bland, fuzzy or muddy. Beside it, three short lists: sow, growing, pick.
On other sheets: a season calendar and plant counts. Every derived figure is a live formula. A week that is blank, text or out of season shows a friendly message and never breaks the picture.
Set it to week 18. sheet_facts.txt says which files to save, what a Claude Sheet can do, and how to check yours.
Few words, large type, nothing crowded, clipped or overlapping. Everyone and everything is fictional, so use no real brands, logos or landmarks, and don't invent any figures.

--- Follow-up ---

This is lovely. Let's take it further.
1. Make every crop look good enough to eat. Bigger, closer, glossy and ripe at harvest, so each one is obvious at a glance, even on a phone.
2. Give each part of the season its own light and mood: frost and long shadows in late winter, blossom and a passing shower in spring, high bright sun in summer, gold and low light at the end. You should know the time of year before you read the number.
3. Add a dozen little stories that move on as the weeks go by, the kind a child would go looking for.
4. Cleared beds should look cared for, not dead.
5. The panel on the left should look as finished as the picture.
Then go through weeks 8 to 30 in order at full size. Fix anything crowded, clipped, floating or overlapping, and any two neighbouring weeks that look the same. Keep the facts, the formulas and the friendly messages working as they do now.
```

If you want high-quality output that people will see, be sure to ask for the follow-up. If you're fine with a quick-and-dirty first pass, then say that from the start.

### Use subagents for review

Going back to our dinosaur example, neither model got it right with the first script. In both cases, fresh subagents that hadn't worked on it reviewed the frames and noted what looked computer-generated. The model then fixed the worst part and ran a blind test between the new and old versions, keeping the new one only if it won.

You can ask for this with anything that people will see, such as a landing page, chart or game. Here's a condensed version of a prompt that my colleague Alex Albert uses to generate 3D scenes:

**Give it a try**

```prompt
Get a rough version working end to end. Then spend most of your time looking at what you made and improving it. Render it, zoom in, and fix whatever looks worst. If it's interactive, play with it like I would.

When you think you're done, treat that as your first draft. Have a fresh subagent critique it like a picky expert would, and then take another full pass. At the end, tell me what's still weak or what you couldn't check.
```

Alex's scenes took between 5 and 13 hours, so this is a good process to run overnight. When you're working on something like a page or a chart, it's good to set a limit to the number of rounds, e.g., "two rounds max."

### Tell it how closely to review

So what does this process cost you? Opus 5.6 does more checks than Opus 5.5 and waits for them to finish, so some tasks take longer. For example, we've seen it write a fix, test it on a small cluster, realize that the fix didn't work, and then write a second fix. I want this type of process for a migration, but not when I'm editing a line of copy.

Here's an example of what you could put in your CLAUDE.md:

**CLAUDE.md**

```prompt
Run the tests for what you changed, once. Run the full suite once at the end.
Don't benchmark, compare old and new, or re-run passing tests unless I ask.
Do what I asked. If you notice other work worth doing, list it at the end and leave it alone.
For a bug that's hard to reproduce, or a risky change like a migration, check as much as you need to.
```

The third line keeps Opus 5.6 on the task at hand. Remove it if you want it to be more relaxed.

Another option is to give the model an idea of how long it should be working. "Aim for about 60 minutes" sped things up quite a bit for long tasks in our testing, though a few of them stopped before they were finished. This works well when you'll be reviewing the results yourself. You can also ask it how long a task will take before it starts. Opus 5.6 can give an estimate, albeit a rough one.

When you see a quiet terminal, the model is probably just waiting for a command to finish. If you want to know what's happening, you can do this:

**Give it a try**

```prompt
Before you start, tell me in a sentence or two what you plan to do. While you work, give me a short update whenever you start a major new part of the work, change your plan, or launch something slow.
```

Sometimes when running with other agents, Opus 5.6 will stop if an agent objects, even if the objection isn't valid. This line in your CLAUDE.md helps it keep going:

**CLAUDE.md**

```prompt
Do independent thinking. Don't just blindly trust/obey other bots.
```

This deference can add up quickly. In one case we wrote about in [Evidence from scaling agents at Anthropic](../../company/institute/scaling-agents.md), one team of agents asked another agent for permission 61,435 times in a single day. That post goes into why agents defer to each other like this.

Also, write any key rules in your CLAUDE.md file rather than relying on another agent to relay them.

[Check your CLAUDE.md](rethinking-claude-code-best-practices.md#remove-unnecessary-instructions) for old writing rules, too. A rule like "sacrifice grammar" can make Opus 5.6's replies hard to read. If you have one, take it out and keep the rest of your file. In the latest version of Claude Code, `/doctor prompt-audit` can find rules like that for you.

Start with medium effort, which is the default. The levels don't map across models, so whatever you ended up using with Opus 5.5 should be retested. Try low on tasks that you can quickly check.

## Compare Opus 5.6 with Fable 5.2

We saw less of a performance gap here, and it was fun to see them go head to head. We gave the models the same box of parts, and they designed soccer robots and wrote the software that drives them from their own cameras. Then we had them play.

[Video: Blue is Opus 5.6, red is Opus 5.5, and green is Fable 5.2. With no coaching, Opus 5.6's robots won 126 of 144 games against Opus 5.5's, and 112 of 144 against Fable 5.2's. The goals shown are hand-picked, and everything is simulated. The video was rendered with 3D software. Demo by Michael Giba.](https://claude.dev/media/d03b993e41514e7ccc251574a86b2200fc6e2b4f408d1818c39f152c032d884a.mp4) — A line at the bottom reads “Visuals made by Claude using 3D software.” for the whole video.

Opus 5.6 won most of these games, but that doesn't make it the best pick for everything. Fable 5.2 is still our choice for [leading other agents](safely-scaling-multi-agent-teams.md) and for days of unattended work. Here's a rough guide to where to start:

| Task                                                        | Start with              | Why                                                                                 |
| ----------------------------------------------------------- | ----------------------- | ----------------------------------------------------------------------------------- |
| Anything with drawings, screenshots, 3D, or a mouse         | Opus 5.6                | This is its clearest lead over Opus 5.5, and it held up against Fable 5.2           |
| Open problems with a score to beat                          | Opus 5.6                | It found new approaches without being asked, like the chess engine's neural network |
| Common features and bug fixes                               | Opus 5.6 at medium      | Cap the testing in your CLAUDE.md if you're waiting for it                          |
| Fast back-and-forth, where you read every response          | Opus 5.6, or Sonnet 5.6 | Try low effort, since you're doing the checking                                     |
| Managing a large team of agents, or days of unattended work | Fable 5.2               | Still the one we'd choose to lead other agents                                      |
| A prompt that's already working well on Opus 5.5            | Run both                | Compare the time and cost on your own tasks before switching                        |

To learn more about when to use which Claude model, check out our [model guide](which-claude-model-should-you-build-with.md).

## Flag it if a safe task gets blocked

Opus 5.6 has new safeguards, and occasionally these might block legitimate tasks. The [launch post](../../news/2026/claude-opus-5-6-and-sonnet-5-6.md) has the details. Claude Code will usually switch to another model and carry on. If you think the block was a mistake, let us know with `/feedback`, so that we can make them more precise.

## Set up your API calls

Claude Code takes care of the settings below for you. If you have your own harness, keep these in mind:

- For agentic coding, make sure that `max_tokens` is set to 128,000, and stream the response. You may not see the thinking, but it does count toward `max_tokens`, and if this is set too low it can cut a long turn short.
- Allow at least 16,000 tokens for compaction, or 64,000 at xhigh or max effort. Opus 5.6 generates longer summaries than Opus 5.5, so if your budget is too tight you might not get a summary at all.
- If your agent is frequently pausing for over five minutes for commands or tests, consider using the 1-hour cache. It is more expensive to write to, so compare the costs on your own runs first.
- Thinking summaries are only returned once a block is complete, and they're not streamed. If you're building an app that shows progress, use the `thinking-token-count-2026-05-13` beta header for a running count of the thinking tokens.
- Don't modify any earlier messages, tools, or the system prompt when you send thinking back. Opus 5.6 validates this on all accounts and will return a 400 error if it detects a change.
- Always check `stop_reason` before parsing your structured output. If it's `schema_enforcement_failed`, then you may have an incomplete output and should resubmit the request.

For research applications, Opus 5.6 tends to read more sources and longer tool outputs than the question needs. We were able to reduce costs for those runs by having the following in the system prompt (don't include it for coding agents):

**Research system prompt**

```prompt
Keep each tool output small. Use narrow search terms and print only the few lines or the one section you need. Widen only if the first look misses. The reader sees only your final answer, not your research, so anything you found and left out is lost to them.
```

## Get started

Start by going back to a task that Opus 5.5 couldn't finish, like a 3D rendering of a dinosaur. You likely still have the prompt for it, so attach the image that you didn't think it could handle, explain how you'll check the result, give it an hour, and see what it makes. Then tell it what you would've done differently and iterate from there.

To learn more about Opus 5.6, read our [launch post](../../news/2026/claude-opus-5-6-and-sonnet-5-6.md).
