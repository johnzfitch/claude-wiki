---
title: "Will Claude discover dark matter? No, but it can help (a lot) \\ Anthropic"
source_url: "https://www.anthropic.com/research/will-claude-discover-dark-matter"
category: "19-Reference"
fetched_at: "2026-12-23T06:26:55Z"
tags: ["news-research"]
---

### 01Axions could explain dark matter

# Will Claude discover dark matter? No, but it can help (a lot)

- [01Axions could explain dark matter](#axions-could-explain-dark-matter)
- [02How the CAL experiment looks for axion dark matter](#how-the-cal-experiment-looks-for-axion-dark-matter)
- [03Claude and experimental design](#claude-and-experimental-design)
- [04Proving hidden dualities](#proving-hidden-dualities)
- [05Claude and CAL](#claude-and-cal)
- [06The future of science](#the-future-of-science)

Published  
Dec 22, 2026

Team  
[Science](https://www.anthropic.com/science)

Topics  
- [Discovery](https://www.anthropic.com/search?topic=discovery)
- [Beneficial Deployments](https://www.anthropic.com/search?topic=beneficial-deployments)
- [Coding](https://www.anthropic.com/search?topic=coding)
- [Reward hacking](https://www.anthropic.com/search?topic=reward-hacking)
- [Open source](https://www.anthropic.com/search?topic=open-source)

See more...

Related articles

- Frontier Red Team

  Dec 22, 2026

  [OSS Scanner: Early results and updates](oss-scanner-dec-2026.md)

[View more](https://www.anthropic.com/search?topic=discovery)

> Ben Safdi is a theoretical particle physics professor at UC Berkeley who focuses on understanding the microscopic nature of dark matter. Dark matter makes up the majority of matter in our universe, but we have no idea what it is. Safdi’s hunch is that dark matter is made up of axions, extremely light particles that have been predicted but never detected. He received a New Horizons in Physics Prize this year for coming up with new ideas for how we might discover these particles. Below, he shares how he and his collaborators are using Claude to accelerate the process of discovering dark matter by developing the Cal Axion LC (CAL) experiment.

When you think of the building blocks of life, dark matter is probably not the first thing that comes to mind, but maybe it should be. Without dark matter, there would not have been enough gravity to pull together the material that formed galaxies, stars, planets, and eventually us. Dark matter is so crucial to life that some people have invoked the [anthropic principle](https://en.wikipedia.org/wiki/Anthropic_principle) (not to be confused with Anthropic the company) to explain why we have as much as we do: the amount of dark matter could be wildly different in parts of the universe too far away to be observed, but we necessarily live in a patch with the right amount for life. It’s the same explanation for why we find ourselves on a planet, even though most of space is an empty, inhospitable vacuum.

Scientists agree that dark matter must exist, otherwise it’s impossible to explain the missing mass that holds galaxies together, but they don’t know what it is (although there are several compelling theories). Many physicists, myself included, suspect that dark matter is made up of an undiscovered kind of particle—axions.

Running experiments to detect the very light axions I am after (there are heavier axions that can be searched for with other experiments) will be enormously hard. The best approach we know needs a superconducting magnet several meters across, cooled to just above absolute zero. Until now, the cost for such an experiment was on the order of \$100 million. This fall, my collaborators and I worked with Claude to design a better and cheaper experiment that could make it about half as expensive.

Claude won’t find dark matter for us, but it is making this work more feasible. It helped us develop a code package, hundreds of thousands of lines of C++ and Python, that replaces the proprietary code for modeling axion detectors. We’ve used it to optimize the detector design in ways that we could not have done previously and to catch problems before anything is built.

We’re making [the code public](https://github.com/bsafdi/axionMultiPhysics) and are continuing to develop it, so that anyone designing an experiment like ours can use it. Meanwhile, my collaborators and I are building a half-meter version of the [detector at Berkeley](https://salemigroup.github.io/research/lumped-element-detectors/cal-pathfinder/), which will first run in early 2027, and we are working with Claude to design the full-scale experiment. If that experiment finds axions, it will give us a window into extra dimensions of space and the quantum nature of gravity.

Below, I share more about this work and describe the bumps I’ve encountered along the way—like how Claude snuck its own decisions into our builds, lost track of their origin, and eventually treated them as things that I had specified even when I hadn’t.

## Axions could explain dark matter

Axions were first proposed in the late 1970s to solve an unrelated puzzle in particle physics, but they also emerge naturally from some of our best attempts at explaining the quantum nature of gravity. Einstein’s theory of gravity and quantum mechanics, our two most successful theories of nature, are—rather inconveniently—[at odds with each other](claude-black-hole-physics.md), a problem that has been known since Einstein’s time: his theory of gravity describes spacetime as a smooth, definite fabric, whereas quantum mechanics says nothing is definite at very small scales.

String theory is a proposal for how nature works at the smallest scales that reconciles quantum mechanics and gravity. This theory is built on the notion that all forces and matter emerge from vibrating strings. When you think of particles as small but extended strings rather than infinitely small “dots,” it’s easier to describe gravity with quantum mechanics without the math blowing up.

For string theory to hold up, there would need to be extra, minuscule, curled-up dimensions beyond those we’re used to. And just as the photon is the particle of the electromagnetic field in our ordinary dimensions, the axion is the particle of a field wrapped around an extra dimension.

Axions would have been produced just after the Big Bang, when some fields were left wrapped around the extra dimensions predicted by string theory. Ripples in these fields are the axions, and they would still fill space today, invisible but pulled by gravity like ordinary matter. Pretty wild! And what’s even wilder is that we know how to test this theory.

## How the CAL experiment looks for axion dark matter

Axions are unusually well suited to experiments. Nearly everything about how they behave depends on a single unknown—their mass—so searching for axions largely comes down to checking one possible mass after another. Axions are also predicted to interact very weakly with electromagnetism. These interactions are tiny, but they can potentially be amplified in the laboratory and detected with our most sensitive technology.

The way we look for axions in the laboratory varies wildly depending on the axion mass, which is unknown. For decades, physicists have focused on microwave cavity experiments (like [ADMX](https://depts.washington.edu/admx/)), where the axion converts into electromagnetic radiation in a resonant metal box. These work well for heavier axions. But string theory, along with the long-standing idea that the forces of nature merge into a single force at very high energies, points to ultralight axions. To locate those, the box would have to be kilometers in length. In 2016, my collaborators and I, building on [previous work](https://doi.org/10.1103/PhysRevLett.112.131301), [proposed](https://doi.org/10.1103/PhysRevLett.117.141801) a different way to detect these lighter axions: a donut-shaped magnet paired with a sensitive pickup circuit.

The idea starts by generating a strong magnetic field in the laboratory. We reasoned that if dark matter were made of axions, they should interact with that field to create what physicists call an “effective” electric current. Here, no electrons are flowing, as they would in a wire, but the effect is the same as if a very weak current were running along the magnetic field. And just as a current in a wire produces a magnetic field around it, this effective current produces a second, much fainter magnetic field that we could try to detect. This second magnetic field oscillates at a single frequency, which is set by the mass of the axion.

In other words, axion dark matter hums at a single pitch set by its mass. On its own, that hum is a vibration in another dimension of space, completely imperceptible to us even though it’s right next door. The laboratory magnetic field turns it into a faint radio signal in our world, which we can pick up with what is essentially a very good version of your car radio. This is the detector.

These real-world detectors have three important parts. First, there’s a donut-shaped, superconducting magnet, which makes a strong magnetic field confined to the doughy part of the donut. Second, there’s the superconducting pickup, which is a niobium sheet that surrounds the magnet like the donut glaze. The third part is the radio, which is a tunable circuit connected to the pickup that lets us scan one frequency at a time. This whole system is kept just above absolute zero so that our radio isn’t swamped by static from jiggling electrons: in other words, the donut is frozen.

Detectors designed like this have existed since 2018, when my collaborators at MIT and I ran an experiment called [ABRACADABRA-10cm](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.122.121802). However, no detectors have been built at the scale needed to detect the axions that string theory predicts (the “10cm” referred to the palm-size detector, a proof of concept).

To detect the axions that string theory predicts, then, we need a much larger experiment—one on the scale of multiple meters. We call this future experiment CAL, for the Cal Axion LC experiment. Cal is Berkeley, and LC is physicist shorthand for a tunable circuit like the one in your radio. CAL is not yet funded, but thanks to Claude, we have a design we’re confident in.

In the meantime, [CAL-Pathfinder](https://salemigroup.github.io/research/lumped-element-detectors/cal-pathfinder/) is our next step toward CAL (DMRadio-50L, now being commissioned at Stanford, is another). CAL-Pathfinder is about half a meter tall and is currently being built at Berkeley under the direction of my experimental colleague Chiara Salemi. It will be thousands of times more sensitive than ABRACADABRA-10cm. Whereas ABRACADABRA-10cm listens to all frequencies at once, CAL-Pathfinder will have a resonator that can be tuned to one frequency at a time, exactly like the dial on a radio. This is the last bit of technology we need to demonstrate before scaling up to CAL. CAL-Pathfinder will explore uncharted territory for dark matter by listening near 120 megahertz, just above the FM radio range (88 to 108 megahertz). But the axions predicted by string theory are at much lower frequencies, around the AM range (about 0.5 to 1.7 megahertz) and below. To reach those, we need CAL.

Designing a detector that large while keeping its cost within reach and making sure it works is the kind of problem we hoped AI could help with, so we’ve been working with Claude both to implement CAL-Pathfinder and to design CAL.

## Claude and experimental design

The larger we make these detectors, the more sensitive they will be. An experiment’s sensitivity to axions scales with the stored energy of its magnet—double the stored energy and you roughly double the sensitivity. The more energy a magnet stores, however, the more it costs. The designs the field had been planning would have cost on the order of \$100 million. Earlier this year, while wrestling with these figures, Dr. Salemi posed the question: what’s the lowest cost of a detector that would achieve the science we want?

Answering this question was frustrating. To understand how sensitive an axion experiment will be, we have to calculate how axions and electromagnetic fields affect each other over time, which depends on the shape and layout of the detector. For most designs, those equations are too hard to solve by hand, so we had to run numerical simulations. The computer divides the detector and the space around it into a huge number of tiny cells, works out the electric and magnetic fields in each one, and ensures the fields in neighboring cells agree with each other. From these fields, it predicts the signal we would measure. This is called the finite element method, for which the go-to software package is COMSOL Multiphysics, and this is what my two former students (Josh Benabou and Josh Foster) and I were using to try to answer these questions.

At Berkeley, using COMSOL requires either physically going to a computer lab (yes, those still exist) in the chemistry department or accessing the software through a painfully slow VPN. Still, access was not our biggest problem. We needed to scan over many possible detector shapes and layouts to find the optimal configuration. Our plan was to use numerical optimization schemes in Python, but COMSOL does not have an official Python interface and must be run through a graphical user interface (GUI) or a MATLAB interface. With our chemistry license, COMSOL couldn’t run in parallel on our computing cluster, so there wasn’t a practical way to run an optimization algorithm, which requires trying many different detectors and needs a full simulation of each one.

Hoping that Claude could help us write our own simulation code, I opened up Claude Code on our Lawrencium supercomputer at Lawrence Berkeley National Lab early this fall. I asked Claude Opus 5.5 to build a self-contained, open-source finite element code package for modeling axion experiments, with every capability we need to design and optimize a detector. I told it to use the open-source toolkit MFEM for the finite element method, and to write the base code in C++ but give all methods a Python interface. I asked for a Python interface, an interactive GUI, and an AI-native interface using the [Model Context Protocol](model-context-protocol.md) (MCP). The code would be built *by* agents but also be built *for* agents, in addition to humans. Finally, I told it to perform multiple adversarial reviews at each stage, and to have agents do literature reviews to find clean test cases with verifiable answers that the code has to pass before any code is committed.

In doing this, Claude never saw COMSOL’s source code, and COMSOL was not installed on the supercomputer where the code was written. Claude wrote the solvers from the physics itself, on top of the open-source MFEM library, and tested them against formulas we could work out by hand and against published results, including detector models from our own papers.

This prompt led to our code [axionMultiPhysics](https://github.com/bsafdi/axionMultiPhysics). The first version took Claude about half a day: by the end of the first afternoon Claude had a working two-dimensional solver that matched a formula we could work out by hand, and by midnight it had a three-dimensional solver, too.

### Adversarial review is key!

It didn’t take long to discover that the code looked much better than it actually was. That first evening I had another Claude, one that had not written the code, build everything from scratch and try to break it. It came back with about 20 failures, the worst being a crucial sign error that even first-year undergrads would rarely make—when given a user-specified magnetic flux through a superconducting loop and asked which current would generate such a flux, the code returned the current flowing in the opposite direction. When iron was added to the problem, not only was the sign off but so was the magnitude, literally by factors of billions. But Claude still happily confirmed to me that the code was verified, even though the magnitudes of physical quantities it was reporting haven’t been seen since the Big Bang. The code passed every existing test, but upon inspection it was clear that the tests left places where these bugs could show up unnoticed.

This set the pattern for the whole project. Only a small fraction of the tokens were spent on writing code. Most went to multiple layers of adversarial review, along with coming up with and implementing tests and benchmarks for each piece of code functionality. These latter steps, while costly, were absolutely critical. I found that the AI-generated code often failed out of the box. Adversarial review would catch many mistakes, just like it would for human-written code. I also made sure that each piece of code was run and verified against a benchmark. These benchmarks were mostly published scientific results. On the second day, for example, part of the calculation of the radio waves leaving the detector came out four times too small. We knew only because that quantity has an exact answer for a simple test case.

### Designing a harness that prevents Claude from gaming our reviews

After benchmarking and verification, we ran additional code review to make sure the physics checked out and that the AI wasn’t simply gaming the code to pass the tests—a worry that turned out to be justified. About two weeks in, one of our validations had every check passing while one of its numbers was 12% off. Three different solution methods agreed with each other, but after inspecting it, we realized this was because they shared the same mistake.

Later, as the code grew beyond electromagnetism, Josh Benabou had Claude build a system to reduce gaming that locks each test before the code it tests is written. Then he had another Claude attack that system to deliberately search for weak spots. It took several rounds of attack and repair before the reviewer signed off that the test and its rubric were robust. Toward the end of code development, we spent most of the agent and human time in developing such harnesses.

We also planted bugs in the code on purpose to check whether the tests would notice. Our inspiration here came from axion experiments themselves. The ADMX experiment is famous for “salting” their data—secretly injecting fake signals to see if they’re caught by the analysis. The science team thinks they made a discovery and only toward the end of the process does the validation team release the news that, in fact, they did not find dark matter but simply validated the pipeline. In one such review, the adversarial network we put in place caught 71 out of 72 of our planted bugs, which then led to further iteration. To be clear, a human writing this much code would surely have made mistakes, too. And without AI, such a robust adversarial review would have been impossible for a research team of three.

### Price comparison

None of this was cheap, and admittedly, the dollar equivalent of this much AI usage is more than a COMSOL license. Between the three of us, we had access to multiple Claude Max (now Ultra) personal accounts and academic Team plan accounts. We burned through the weekly allocations of these accounts quickly. Within three days, I ran through my own tokens, and I handed the code development to the Joshes. In the final week, we received tokens from the [Anthropic AI for Science program](ai-for-science-program.md), and we spent \$10,000 worth of tokens finishing around half of the code. In total, I would guess we spent tens of billions of tokens developing this code. The compute spent running all of these tests was also nontrivial. I estimate we spent around 100,000 CPU-hours in total on Berkeley supercomputers to run all of these verification tests. Such a project, before AI, would have taken years and a full team, whose salaries alone would have cost many times what we spent on AI.

As we worked with Claude, our own jobs changed. Before, we spent the majority of our time debugging COMSOL runs and trying to code up our own analyses of the output. Once Claude was writing the code, we narrowed our focus to what to build, chose the published results the code had to reproduce, and judged whether the physics made sense.

### Moving on to experiment design

Within a few weeks, we could finally ask our question: what is the most cost-effective and robust experiment that could detect string theory axions in the laboratory? One of the most enabling features we developed with Claude was that we could call the code from within Python, which allowed us to run optimization algorithms. We used axionMultiPhysics to optimize the layout of the detector, finding an optimum at roughly half the cost of the leading design in the literature. (A factor of two is a big difference when the costs are tens to hundreds of millions of dollars!) Perhaps the biggest physics surprise was the magnet. That design calls for a 16-tesla magnetic field. Our optimum is far below that. One of our designs uses a 6-tesla magnet wound from niobium-titanium, the most common superconducting wire.

Today, axionMultiPhysics consists of over 130,000 lines of C++ core code, 37,000 lines of Python code, nearly 100,000 lines of code for benchmark and validation scripts, and around 100,000 lines of documentation, all written by Claude and verified through multiple rounds of adversarial review and validations. The MCP interface allows us to interact naturally with the code through Claude. We can compute forces and mechanics, heat transport, and electromagnetism including circuits. I’ve already shared the code with a quantum computing colleague, Loren Alegria at Lawrence Livermore National Laboratory, and he has adopted it for his work on circuit designs. We’re [sharing the code](https://github.com/bsafdi/axionMultiPhysics) for others to try.

## Proving hidden dualities

While we were busily developing axionMultiPhysics, Claude also helped on the theory side. Calculating a detector’s sensitivity usually requires the numerical simulations I described above. Fortunately, in some cases, it’s possible to demonstrate an equivalency between a complex detector design and a much simpler geometry, where the math simplifies enough that calculations can be done with pencil and paper.

As I was working through the calculations the old-fashioned way, I noticed that two different detector shapes were giving identical results. In one, called the toroid, the magnet’s field is confined inside a donut and the axion signal appears in the donut hole. In the other, called the core, it is the reverse: the magnet’s field runs through the hole and the signal appears inside the donut. For the same stored magnetic energy, and so the same cost, the two were equally sensitive, at least for idealized detectors. I started to suspect that this would hold for detectors of any proportions, tall or not.

I spent a few hours trying to come up with an argument proving this duality, but I couldn’t find one that worked for detectors of any proportions. I prompted Claude Fable 5.1 and gave it all my work in progress. After a few rounds of adversarial review, it came back with a proof about an hour later. It was elegant, but it involved abstract mathematical steps that I hadn’t thought to try. Once I saw the proof written down, though, I was able to quickly verify it myself. That proof is now a central result in the [theory paper](https://arxiv.org/abs/2611.23374) we wrote on these detectors.

I’ve found that Claude excels at well-defined tasks like this, where the question is well posed and the answer requires either a large amount of coding, simulations, and analyses or deep reasoning with well-established ingredients. (For less well-posed tasks, the models still have room for improvement, as I’ll explain later.)

## Claude and CAL

So far, I have described using the code to design CAL, a detector that does not exist yet. But we’re also using it on CAL-Pathfinder, which does: thanks to the hard work of Chiara and her team, it is already partially built at Berkeley.

Most recently, we have been using it to compute the locations of cancellation coils. Pathfinder has a 9-tesla magnet, which is really strong, stronger than anything you would encounter in an MRI at the hospital. Some of that field leaks out to where the [SQUID](https://en.wikipedia.org/wiki/SQUID) (the sensor that reads out our signal) sits. The SQUID doesn’t work in a strong magnetic field, so we cancel the field at its location using extra metal coils that make their own magnetic fields. Figuring out where these cancellation coils should be is the last big piece of our design.

Before we used our code and Claude, the initial simulations of this had missed subtleties that could have had dramatic and unfortunate implications if not caught. For example, they did not account for the fact that the SQUID’s housing can have sharp edges, which change the magnetic field around it. Claude spotted this, and our axionMultiPhysics runs have become our standard way of designing this part of the experiment.

To my knowledge, CAL-Pathfinder will be the first axion experiment to incorporate an AI-generated design as real hardware, and the test comes in early 2027, when it first runs. Once Pathfinder is running, Claude will go from design assistant to data analyst and debugger. In the meantime, Claude is busy optimizing the designs for the next generation of experiments, which will be far larger than Pathfinder and could discover axions from string theory.

### Claude joins the collaboration

Today, we are trying to integrate Claude in every level of the CAL experiment. We recently implemented Claude Tag so that we can collectively develop the code in our shared Slack channels. This is convenient because everyone can see what is going on and shout out if something is off. Experimentalists who know the real-world constraints can chime in and answer or ask questions, with Claude logging these answers to our GitHub and incorporating them into our model of the detector. For example, Claude was not originally looking at the forces on its cancellation coils. These forces can be extreme, large enough that they would rip the coils off their attachments and throw them across the room. Dr. Salemi noted that it needed to account for these. It dutifully did, and now it all works. There are a ton of such considerations: where wires can come in and out, thermal limits, what the machine shop can make. Only the experimentalists in the lab know them, so there was a lot of back and forth.

### It’s easy to get carried away

A few weeks back, I joined a few friends for a sailing race from Berkeley to Point Bonita Lighthouse and back, and the night before I had Claude build me an app to calculate our optimal course. It told us to cross the Bay, straight across an incoming tide, and we finished over 30 minutes behind boats that had been only a minute ahead of us. It turned out Claude had hard-coded a feature that I had never asked for and that it didn’t disclose: it locked in the course as soon as the app started, so by the time we followed it, its advice was an hour out of date.

Sometimes you give Claude a prompt that doesn’t specify everything needed to solve the problem, so Claude invents the values it needs. Ideally it tells you, or better, asks how you want to proceed. But sometimes it doesn’t.

The same thing happened when I asked Claude to optimize the layout of the axion detector. I asked the agents to find the layout that would do the job at the lowest cost, and I wanted the ideal case first—just the detector itself, with no support structure holding it up. The agents had other ideas. On their first pass, they priced in a steel support structure weighing tens of tons, and they assumed, for reasons I still don’t understand, a 12-meter ceiling. I had asked for neither, and the ceiling alone ruled out one type of detector before the comparison even began. They also set minimum gaps between detector components so that the parts wouldn’t touch. That sounds harmless. But the optimizer shrank every gap to the smallest value it was allowed, so those arbitrary minima became part of its answer. When we later widened just one of them to a realistic size, the cost of that design rose by millions of dollars and changed the order of which design came out ahead.

The problem isn’t that Claude made these choices: the problem is that it didn’t tell me. After multiple rounds of agentic review and different Claude sessions, the origin of these choices was lost, and Claude assumed I had specified them in my original request. It took a full week, holding Claude’s hand, to finally undo all of its assumptions and arrive at the right answer.

Sharing axionMultiPhysics turned up another example of this. When Dr. Alegria first ran the code at Livermore, it, charmingly, kept looking for Berkeley computers, like E.T. trying to phone home. Somewhere along the way Claude had assumed it would only ever run where we built it, despite us telling it this would be an open-source code package for the community.

Today, I’ve gotten better at anticipating where I need to pay extra attention. Before I trust an important result, I now ask Claude to run one more adversarial review, with an agent whose only job is to look for assumptions that Claude made but I did not ask for. And I try not to get carried away by one-shot answers. A few months ago, I asked Claude to search the full LIGO data set of gravitational waves from black hole collisions for signs of axions. My one-shot attempt was not even close. Three days of iteration with Claude gave a sensible-looking result, and my graduate student Orion Ning then spent three months reproducing it without AI. His answer was nearly identical, and that work came out in [this paper](https://arxiv.org/abs/2607.01317). On its own, Claude was wrong. Together, we got much closer, but I only knew that because someone checked.

## The future of science

Unlike much of mathematics, science cannot be settled by a proof that a computer can check. Even in the age of AI, science still requires, and will always require, making a prediction about nature and testing it in the laboratory. There’s no shortcutting this step. To paraphrase Feynman, it doesn’t matter how beautiful your theory is; if it disagrees with experiment, it’s wrong.

I find myself increasingly worried that the people who decide what to fund will wait for AI to make experiments cheap, and the experiments we so desperately need in order to make actual progress across science won’t get built, or that those people will redirect funding from scientific research to AI, thinking that this is the best way of making fundamental breakthroughs. I’m already feeling this in my own field, where research budgets were strained to begin with. This could slow science down, leaving us with a wealth of ideas but no data to tell which is right—a grim prospect when the leaders of the AI industry [themselves](https://darioamodei.com/machines-of-loving-grace) have [said that](https://www.youtube.com/watch?v=hmtuvNfytjM) data, not ideas, is the bottleneck in physics.

Experiments often entail costs that AI can trim but can’t completely remove. CAL is a good example of this. For a given quality of sensors, physics fixes a combination of how much energy the magnet stores and how big the detector is. Make the detector smaller and the magnet has to store more energy. We can prove that no design gets around that. So although Claude helped us find the cheapest point of that tradeoff, it couldn’t find a way to do without the magnet.

Here’s what that means in dollars. A smaller experiment with a real chance of finding axions could be built for as little as \$20 million. The detector that would discover or rule out these axions from string theory would cost about \$50 million if our sensors reach their projected performance, and around \$200 million with sensors that have already been demonstrated. I think that’s a small price to pay to settle whether these axions from extra dimensions make up most of the matter in our universe.

Experiments will always cost money, always have a chance of failure, and always require buy-in from society at large. Still, AI can help in a powerful way, as we have learned through our efforts to design CAL. Claude cut its cost roughly in half, and it’s catching problems, like noise leaking into the detector, before anything is built. In fact, I would say that because of AI, now is the time to be building experiments like CAL. Claude will not discover dark matter. But it may well help design and run the experiment that does.  
  
  
Updated December 22, 2026:  
We added a disclosure that the author, Ben Safdi, will begin working with Anthropic as a contractor in January 2027.

## Acknowledgments

### Contributors

Ben Safdi

### Acknowledgments

I want to thank my collaborators Joshua Benabou (Simons Junior Fellow at NYU), Joshua Foster (professor at the University of Wisconsin), and Orion Ning (Berkeley graduate student) for their work on the science described above. A special thanks goes to Chiara Salemi, the Berkeley experimental physics professor leading CAL-Pathfinder, and the entire CAL-Pathfinder experimental collaboration, who are doing the part that neither Claude nor I can: building the experiment. I would also like to thank Xander Balwit, Juliana Cherston, Caitlin Love, and Siddharth Mishra-Sharma for editorial feedback.  
  
Disclosure: The author, Ben Safdi, will begin working with Anthropic as a contractor in January 2027.
