---
title: "Tetsuwan Scientific: Using MHS to run qPCRs to profile local pollution"
source_url: https://www.anthropic.com/physical-ai/tetsuwan-scientific
description: "Tetsuwan Scientific used the Model Hardware Standard (MHS) to run qPCRs that help profile pollution in California’s San Pedro Creek."
published: 2026-08-27
updated: 2026-12-15
---

# Tetsuwan Scientific: Using MHS to run qPCRs to profile local pollution

*Researchers at Tetsuwan integrated MHS with its automated biology lab platform, ResearchOS. MHS helped orchestrate a qPCR workflow to contribute to citizen science efforts to characterize pollution in California’s San Pedro Creek.*

Since the 1960s, labs have had automated machines that can pipette, seal, shake, move labware, and perform most of the other functions of a biology lab. Yet the majority of biology experimentation remains manual. Part of the reason for this is that most biology experiments are fundamentally dynamic: sample count, plate format, and the number of conditions change between runs, as do the scientific parameters, such as dilution series depth, incubation times, the number of timepoints, and so on.

Translating a single experiment configuration into an automated workflow takes a specialist, known as an automation engineer, weeks or months. So automation only pays off when a configuration is repeated at enormous scale, like in high-throughput screening, where one method is used across a library of hundreds of thousands of compounds. The bulk of experimentation remains manual, inheriting all the potential errors and reproducibility problems that entails.

Tetsuwan is building an automated biology lab, available to researchers and agents via an API. Without a way to automate both small- *and* large-scale configurations, our lab would be confined to the limited capabilities of lab automation today. We built ResearchOS to solve this. ResearchOS is an automation platform that allows users to generate, run, and manage automated workflows without prior lab automation experience within minutes. Claude works with users to turn natural-language protocols into a script written in our syntax for experiments, which is ultimately processed by a custom compiler into automation code.

*Built on top of a custom compiler, Tetsuwan’s ResearchOS makes it possible to execute automated experiments from natural-language instructions.*

ResearchOS connects users to the automated lab, but the lab itself presents a formidable orchestration challenge. It is, after all, a menagerie of pipetting robots,[^1] robotic arms, and automated labware that all use different languages and all have their quirks. We implemented MHS to allow us to use Claude as an orchestration layer over that fleet by enabling these devices to communicate with one another and with the user. To test MHS, we put the platform to work on a citizen science project in Pacifica, California, running quantitative PCRs (qPCRs) to characterize sources of fecal contamination in the San Pedro Creek, which for decades have been [at dangerously high levels](https://www.cbsnews.com/sanfrancisco/news/linda-mar-beach-pacifica-pollution-human-waste-contamination/).

## Implementing MHS in a qPCR workflow

One of the most commonly used protocols in many biology labs, the polymerase chain reaction (PCR) copies DNA with nothing but a metal block, called a thermocycler, that heats up and cools down. DNA is a two-stranded molecule, and heating it separates the strands so they can be duplicated. Cooling the strands lets primers—short pieces of DNA that match the edges of the region you want copied—stick to those strands and mark where copying should start. Warming the strands back up, though not as much as before, lets an enzyme called a polymerase extend each primer along the strand it’s stuck to, copying it. qPCR adds a dye that glows brighter as copies accumulate, so we know how many copies there were to begin with. We can use this to measure how strongly a gene is switched on, to detect and quantify a pathogen in a patient sample, and, as in our case, to measure how much of a specific organism is present in an environmental sample.

*A screenshot taken from the “procedure” page of ResearchOS, which shows users a graphical representation of their experiment after a protocol is uploaded.*

qPCRs require a viscous, soap-like reagent known as a “master mix,” which contains the chemistry shared between reactions. These liquid properties make master mix especially prone to creating bubbles and foam when pipetted, which can cause inaccurate pipetting and degrade the quality of the experiment. With MHS, we were able to connect a camera that detects such errors and triggers an automated recovery process.

*Claude, using MHS, operates a camera to take pictures of each transfer. The pictures are processed by a computer vision algorithm to identify pipetting errors, such as bubbles and foam. Claude can then intervene when an error is detected.*

In one case, the camera identified bubbles in the master mix, which was in a tube held by a robotic arm. There was nothing the robotic arm alone could do to get rid of the bubbles. So ResearchOS scanned the lab for MHS-connected devices that could help, and Claude suggested an error handling strategy to us via Slack: move the tube to a centrifuge and briefly spin it at a low speed to draw the liquid to the bottom of the well, eliminating the bubbles. Through MHS, Claude was then able to issue the appropriate commands to the centrifuge.

This orchestration layer also allows protocols to stay hardware-independent. For example, a protocol might call for spinning a plate down at 15,000 × rpm for five minutes, without naming a specific type of centrifuge. ResearchOS can use MHS to query the network for a compatible centrifuge, learn its driver interface, and then use Claude to convert the force specified in the protocol into whatever parameters that specific machine accepts. For a machine that only takes rotor speed, for instance, that means dividing the force by the radius of the centrifuge’s rotor. The protocol author never even has to know which centrifuge was used, nor how the measurement was converted.

*Multiple lab robots work in tandem to execute a qPCR workflow and troubleshoot errors.*

## Improving compiler heuristics with MHS

We also used Claude to set up a closed-loop optimization experiment to improve our compiler, which translates high-level code into instructions our lab equipment can execute. We took our qPCR protocol and compiled it into a range of realistic worklists that spanned a variety of experimental setups, such as testing different primer sets with different combinations of samples, sample numbers, and replicates (multiple runs of the same sample). From this, we determined how many different types of liquid transfers our compiler could implement. We then tried out those transfers on a robot under varying conditions, and measured their accuracy and precision with a tracer dye. When an experiment finished, Claude retrieved the accuracy data from the plate reader via MHS, analyzed and visualized it, and suggested tweaks to improve our compiler’s model of transfer precision. With more precise predictions and known systematic offsets (predictable errors in measured values), the compiler was able to make more informed machine layout and tip-reuse tradeoffs, which will ultimately help make our experiments faster, cheaper, and more accurate.

Over the course of this experiment we tested 9,143 individual dispenses, 300 unique transfer types (liquid × tip × volume × dispense count × over-aspiration), and 1,508 measured conditions across four types of liquid. On held-out experiments, the model Claude and MHS helped refine predicted multi-dispense precision roughly 12% more accurately than the manufacturer’s technical specification, beating it on 31 of 45 runs (sign-test p ≈ 0.001). This increased to roughly 17% on our most-replicated data.

## Preliminary data from the San Pedro Creek

Although these were just early tests, the preliminary data from our qPCR testing corroborated the San Pedro Creek Watershed Coalition’s [finding](https://www.sfgate.com/local/article/pacifica-beach-human-waste-22279337.php) that humans are the primary contributor to fecal contamination in San Pedro Creek. We used qPCR to amplify fragments of bacterial DNA specific to different host organisms, such as humans, horses, birds, and dogs.

We were able to detect the presence of *E. coli* with a general 16S marker, as well as the presence of *Bacteroides* bacteria using the AllBac primer. 16S is a ribosomal RNA gene shared by all bacteria. By designing primer sets to interrogate sequences of 16S that contain interspecies variations, the host species can be identified (in this case, *E. coli*).

*qPCR Amplification plot of HF183, a marker specific to bacterial species originating from human feces.*

*The qPCR experiment’s amplification curves show that the only source-specific marker detected was for humans (BacH, HF183). Note that Mean Cts are not comparable between markers.*

We also saw clear amplification of human-associated *Bacteroides* using the HF183 and BacH primers. No other host-specific *Bacteroides* were detectable in our experiment. In future experiments, we aim to better characterize the source of contamination and quantitatively evaluate the concentration of human-associated *Bacteroides* in the wastewater.

Ultimately, the improved device integration, orchestration, and real-time error recovery made possible by MHS will be critical to bridging the gap between hardware, scientists, and models. As tools like ResearchOS and MHS improve the capabilities of lab automation, we believe experimentation will become increasingly accessible, reproducible, and programmable.

*To read more about the optimization and community science aspects of this project, [visit our blog](http://tetsuwan.com/blog/mhs).*

[All case studies](../physical-ai.md)

## Footnotes

[^1]: *Known as “liquid handlers” within lab automation. Note that 6-DoF arms are not the same as liquid handlers; liquid handlers are optimized specifically for pipetting rather than for general use. Workcells—which combine multiple lab robots into a single system—usually employ both liquid handlers (for pipetting) and robotic arms (for transferring plates and other labware).*
