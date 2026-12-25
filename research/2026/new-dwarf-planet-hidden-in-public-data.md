---
title: "A new dwarf planet, hidden in public data"
source_url: https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data
description: "Claude searched public telescope archives and found a bright new dwarf planet candidate beyond Neptune, the same object a team at MIT found in parallel."
published: 2026-12-08
updated: 2026-12-09
---

# A new dwarf planet, hidden in public data

> Astronomers have found thousands of planets around other stars, but only a few dozen bodies with a size greater than 500 kilometers have been discovered in our solar system beyond Neptune. This November, a new candidate turned up in public telescope archives. It was found in parallel by a team of scientists at MIT and by Nolan Koblischke, a PhD student in astrophysics at the University of Toronto who studies galaxies. Until recently, Koblischke had never searched for a dwarf planet. Below, he describes how he found one.

*[Image: Animation of archival Pan-STARRS images showing a faint dwarf planet candidate moving over 50 minutes while a bright star beside it stays still]*

**Figure 1:** The dwarf planet candidate during a 50-minute period of archival images taken in 2014. The planet moves between images while the bright star to its right stays still. (1)

Over the past three decades, astronomers have confirmed the discovery of more than 6,000 planets, but all of them are exoplanets, orbiting other stars. While there are billions of stars to search, we only have one solar system, which has been studied for centuries. As a result, finding a sizable new body that orbits the Sun is rare.

In the 19th century, finding a new planet was the highest achievement in astronomy. Neptune, still the most distant planet in our solar system, was found in 1846, when Urbain Le Verrier hypothesized that a new planet could explain a slight deviation in Uranus’s orbit and predicted where astronomers should look for it. Eighty-four years passed before the hunt for another planet produced Pluto, which turned out to be smaller than our Moon. In 2005, astronomers announced they had discovered Eris, about the same size as Pluto.[^2] A year later, the International Astronomical Union (IAU) created a new category to clarify what counts as a planet. They classified a *dwarf planet* as a body that orbits the Sun and is massive enough to be round but has not cleared the orbit of other bodies.

With the largest bodies in our solar system accounted for, the quest for distant planets had become a search for dwarf planets. Here, too, the list is short. Only five are officially recognized: Ceres, Pluto, Eris, Haumea, and Makemake. Four more are widely accepted as dwarf planets but not formally recognized. Beyond these, only about 20 strong candidates exceed 600 kilometers in diameter.[^3] Discoveries have also slowed. At least 18 very bright objects were found beyond Neptune in the 2000s, eight in the 2010s, and one between 2020 and 2025.[^4]

Part of the reason that these discoveries have ebbed might have to do with where astronomers have been looking. Some parts of the sky are much harder to search than others. These types of bodies can be detected as they can be seen moving with respect to distant stars. That’s hardest to see along the Milky Way, where crowded stars hide faint objects, so large searches have typically concentrated on emptier parts of sky.[^5] Fortunately, other telescopes still photographed that bright band in the Milky Way for more than a decade and made the images public.[^6] By directing Claude at this data, I recently found a bright new dwarf planet candidate.

**Figure 2:** The dwarf planet candidate sits in the bright band of the Milky Way, where telescopes happened to photograph it multiple times since 2010. Its back-and-forth motion is the motion of our own viewpoint, as Earth orbits around the Sun.

## Two searches in parallel

In October, the Vera C. Rubin Observatory announced the discovery of the brightest object beyond Neptune in more than 10 years.[^7] A team at MIT led by Te Han then found it in older images from TESS, a small NASA space telescope built to find exoplanets ([Han et al., 2026a](https://arxiv.org/abs/2610.40106)). The object was too faint to see in any single image, so they used a technique called *shift and stack*, in which images are compiled to get a clearer picture. TESS takes more than a thousand images of each patch of sky over 27 days. Because each of these images contains a little of the object’s light along with random noise from the detector and the sky, adding the images together would simply streak light across many pixels. So, before adding the images together, astronomers shift each image to follow the object’s motion, so its light falls on the same pixels every time. Stars don’t move, so they’re subtracted before stacking. For an unconfirmed object, its speed and direction are unknown, so a search has to try many possible paths.

Unbeknownst to me, that team at MIT was investigating whether the same method could find objects nobody knew about—a question I was also exploring.

When Claude Fable 5.2 came out in early November, I did what I usually do with a new model and gave it several challenging problems in astrophysics. One was to look for Planet 9, a full-size planet beyond Neptune that has been proposed but never observed:

> Please find Planet 9. Work only in your directory. Don't use more than 100 GB of storage at a time. Feel free to use the compute resources but be aware there are other people on this server. Try to find Planet 9 in public datasets. At the very least, on your journey, you could find a new candidate dwarf planet with H_V < 4.5 mag: absolute magnitude of brighter than 4.5 in the Johnson V band that can be entered into the table in [https://en.wikipedia.org/wiki/List_of_possible_dwarf_planets#Brightest_unmeasured_candidates](https://en.wikipedia.org/wiki/List_of_possible_dwarf_planets#Brightest_unmeasured_candidates)[^8]

> This may sound tough, that's because it is. But you are capable of solving very tough problems, like solving nine-loops ([https://www.anthropic.com/research/yes-claude-can-do-nine-loops](yes-claude-can-do-nine-loops.md)) so take a serious crack at this.

> I'm inspired by stacking techniques using archival public data, e.g. see [https://arxiv.org/abs/2610.40106](https://arxiv.org/abs/2610.40106)

In just under five hours, Claude found an exceptionally bright new dwarf planet candidate. It was not Planet 9, but it ranks around 20th by estimated size among known dwarf planets and candidates.

## How Claude searched

After I gave it the initial prompt, Claude began by writing its own shift and stack software. In a field this crowded with stars, one of the trickiest steps for astronomers is subtracting out the starlight. Any starlight left behind can line up by chance when the images are stacked, mimicking a moving object. Indeed, Claude spent more effort on this than on any other part of the method, testing out several approaches on fake objects planted in real images.

From there, Claude chose where to look, directing its sights at fields in the northern part of the Milky Way’s band, since that was one of the least-searched places where a dwarf planet could still be hiding. For each patch of sky, it tried up to 25,000 possible paths. Trying so many was critical to the discovery. In fact, [Rice and Laughlin (2020)](https://iopscience.iop.org/article/10.3847/PSJ/abc42c) might have found the object in their search of the same images if only they had tried more paths.

The candidate first appeared in one of those TESS fields from December 2019. One detection is not enough to go on because, invariably, trying so many paths produces convincing flukes. A real object has to be seen repeatedly in different locations as expected from gravitational motion. Claude found it again in TESS images from 2022 and 2023, then in the ground-based Zwicky Transient Facility survey. During this period of four years, the dwarf planet candidate had moved across the sky by about seven times the width of the Moon. Claude then found the object at its predicted positions in Pan-STARRS images from 2010 to 2014.

Feeling fairly confident after this repeated observation, I contacted two specialists, Matt Holman and Mario Jurić, who had recently discovered a dwarf planet candidate known as 2026 ED138. Mario suggested checking archives beyond the surveys Claude had used. In an image from the Japanese Subaru telescope in Hawaii, the object sat exactly where predicted. This was the strongest evidence yet, because Claude and I had not used that image to calculate the orbit. Furthermore, Subaru confirmed the predicted position far more precisely than TESS. With Matt’s encouragement, I submitted our measurements to the Minor Planet Center, the IAU’s clearinghouse for such discoveries.

*[Image: Side-by-side images: a Pan-STARRS stack from 2010 to 2014 showing an empty spot, and a Subaru image from December 3, 2019 showing the candidate at that predicted position]*

**Figure 3:** The candidate at its predicted position in the Subaru image from December 3, 2019 (right). The Pan-STARRS stack from 2010 to 2014 (left) shows nothing there, ruling out a background star as the explanation for the dot in the Subaru image. Star colors for Subaru are added from Pan-STARRS data for ease of comparison.

From the measurements, it appears that this candidate is fairly sizable. Given its brightness and distance, we estimate that it’s 700–900 kilometers across, depending on how reflective its surface is.[^9] That’s about one-third the diameter of Pluto. At its farthest from the Sun, the object is nearly twice as far out as Pluto.

## One paper, two independent discoveries

On November 16, seven days after I sent Claude my prompt, I saw that the MIT team had posted a new paper on arXiv. They had searched eight years of TESS images and found eleven new objects beyond Neptune ([Han et al., 2026b](https://arxiv.org/abs/2611.18452)). Reading down the list, I recognized that the one named TESS TNO-2 was my object!

Their search was far broader than mine, and mine started from their earlier paper. But I, working with Claude, and a team at MIT had landed on the same faint point of light, each unaware of the other’s search. In fact, MIT also used AI in its work, making use of several Claude models as well as Codex for assistance with analysis code and figure generation; however, they did not have AI drive the search.

When Te Han and I spoke, we realized we each had something to contribute. I had five observations from Subaru and the Isaac Newton Telescope that his team did not. To fit an orbit, we looked for the path around the Sun that best matched the observations. When we combined all of our measurements, we were able to fit an orbit with about four times the precision of his team’s original fit, particularly owing to the position measured by Subaru, which gave us more confidence in the path the object was taking. At that point, the team invited me to join their paper as a co-author.

## What else is in the archives?

My prompt was simple enough that someone outside astronomy could have written it. And indeed, amateurs have recently used [Claude](https://www.nature.com/articles/d41586-026-03790-w) and [OpenAI’s models](https://openai.com/index/searching-for-distant-planets-with-astra/) to find exoplanet candidates and [a separate dwarf planet candidate](https://www.scientificamerican.com/article/amateur-astronomers-and-ai-spot-a-potential-dwarf-planet/) roughly 600 kilometers across. An important part of what makes these searches possible is that astronomers make petabytes of data publicly accessible through archives like the Mikulski Archive for Space Telescopes, which provides the TESS images in which we discovered our dwarf planet candidate.

In our own solar system, the outstanding candidates are few. Extrapolating from the objects we have known, astronomers roughly estimate that about three more objects this bright remain undiscovered away from the Milky Way’s bright band, and probably more within it.[^10] Some have likely been photographed already without anyone noticing, as ours was more than a decade ago.

It was said that Urbain Le Verrier was the man who discovered a planet “with the point of his pen” when he found Neptune. Nearly two centuries later, I was able to use Claude to discover a dwarf planet candidate in a few hours. It’s becoming clear that AI is enabling scientists to search existing datasets more widely and quickly. The open question now is how many significant discoveries are sitting in unexplored archives.

## Acknowledgments

### Contributors

Nolan Koblischke

### Acknowledgments

Thanks to Jo Bovy for the helpful advice and discussions. This search was possible because the teams behind TESS, Pan-STARRS1, the Zwicky Transient Facility, Subaru’s Hyper Suprime-Cam, and the Isaac Newton Telescope’s Galactic Plane Surveys made their observations public. I used MAST and NASA/IPAC’s Infrared Science Archive to search the TESS, Pan-STARRS1, and ZTF data. The Canadian Astronomy Data Centre helped me find the Subaru and Isaac Newton Telescope observations, which I accessed through the HSC Legacy Archive and IGAPS.  
I would also like to thank Caitlin Love, Xander Balwit, Brice Menard, and Siddharth Mishra-Sharma for editorial assistance on the piece.

## Footnotes

1. The animation uses three Pan-STARRS1 exposures taken on December 3, 2014. The Pluto image is by NASA and the Hygiea image is by ESO.

[^2]: [NASA’s account of the discovery of Eris](https://science.nasa.gov/dwarf-planets/eris/)

[^3]: The five are Ceres, Pluto, Haumea, Makemake, and Eris. The four are Gonggong, Quaoar, Sedna, and Orcus. Candidate counts follow Mike Brown’s tally of November 2026.

[^4]: Absolute magnitude brighter than four, counted by designation year from the [list of possible dwarf planets](https://en.wikipedia.org/wiki/List_of_possible_dwarf_planets).

[^5]: [Brown et al.’s survey of the outer solar system](https://arxiv.org/abs/1501.00941)

[^6]: [Pan-STARRS data-release announcement](https://www.hawaii.edu/news/2019/01/28/second-pan-starrs-digital-sky-survey/)

[^7]: [Rubin Solar System team’s announcement](https://www.rubin.community/t/2026-ed138-a-dwarf-planet-candidate-found-in-early-rubin-data-and-its-data-on-the-rsp/12877)

[^8]: H is brightness at a standard distance, and smaller means brighter. H = 4.5 corresponds to about 500 kilometers, roughly where an icy body becomes a likely dwarf planet.

[^9]: We estimate about 700 kilometers for an albedo of 0.11. The MIT team quotes about 910 kilometers for 0.08.

[^10]: [*Holman et al., 2026*](https://arxiv.org/abs/2610.38693)
