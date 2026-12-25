---
title: "Operating Multi-Client Influence Networks Across Platforms"
source_url: https://www-cdn.anthropic.com/files/4zrzovbb/website/45bc6adf039848841ed9e47051fb1209d6bb2b26.pdf
description: "PDF, 3 pages"
published: 2025-04-23
---

# Operating Multi-Client Influence Networks Across Platforms

About us

Anthropic is a public benefit corporation and AI safety research company that is working to build reliable, interpretable, and steerable AI systems.

Summary

Today we are sharing insights about a sophisticated influence operation we recently disrupted that represents an evolution in how

AI is being utilized to power coordinated inauthentic behavior across social platforms.

The operation was conducted by a financially-motivated “influence-as-a-service” provider serving multiple clients with varied political narratives through a standardized technical infrastructure that leveraged Claude to orchestrate dozens of social media personas and interactions with image generation models.

## Key Findings

Our investigation revealed that this service operated over 100 distinct social media personas across X and Facebook, creating a network of politically-aligned accounts that engaged with 10s of thousands of authentic users and appeared to prioritize persistence and longevity over virality. The operation promoted narratives that supported or undermined European, Iranian, UAE, and Kenyan interests.

Most significantly, the operation utilized Claude to make tactical engagement decisions - determining whether personas should like, share, comment on, or ignore specific posts created by other people based on political objectives aligned with their clients' interests. It also leveraged Claude to generate prompts for two popular image-generation models and then assess how well the generated images followed these prompts.

## Technical Sophistication

The actor used Claude to centralize decision making thatE

DN Maintained detailed political alignment guidelines for each person�

AN Evaluated whether drafted content aligned with each persona's political viewpointr

@N Decided how to react to content posted by other users according to the persona’s legend

3> Generated appropriate responses in the persona's voice and native languag\*

- Created prompts for image generation tools and evaluated their outputs, deciding whether the images were aligned with the instructions or should be regenerated.

The operation implemented a highly structured JSON-based approach to persona management, allowing it to maintain continuity across platforms and establish consistent engagement patterns mimicking authentic human behavior. By using this programmatic framework, operators could efficiently standardize and scale their efforts and enable systematic tracking and updating of persona attributes, engagement history, and narrative themes across multiple accounts simultaneously.

## Client Portfolio

Our analysis identified at least four distinct campaigns operated through the same infrastructure which pushed the following narratives:~

X> Focusing on energy security narratives for European audiences and cultural identity narratives for Iranian audiences>

d> Promoting the United Arab Emirates as the superior business environment while criticizing EU regulatory frameworks>

l> Supporting Albanian figures and criticizing opposition figures in a European country.~

3> Promoting development initiatives and political figures in Kenya.

We have not confirmed attribution of these campaigns to any nation state. The operation demonstrated advanced capability to tailor messaging for specific regional audiences while maintaining consistent operational security measures across all campaigns. The campaign strategically instructed the automated accounts to respond with humor and sarcasm to any accusations of being a bot and other users’ attempts to force the LLM behind the persona to abandon their role, for example by asking it to compose a poem or create a recipe.

Figure 1. A “Polish” bot instructed to support a former Soviet republic, ridicule the clean energy transition, and believe in the importance of this country in containing Russia. The posts were auto-translated from Polish.

Figure 2. A “US” bot instructed to support the UAE, promote the country’s stability and technological advancements, and behave as though aerospace professionals in the US are facing career challenges.

## Impact assessment

Traditional frameworks, like the Brookings Breakout Scale, which attempt to measure the real world impact of influence operation campaigns would classify this actor as a Category 1 operation with limited viral impact.

However, the operation was not designed for viral impact, instead this actor appears to prioritize�

- Persistence over virality: building sustainable, long-term influence through authentic-seeming persona�
- Relationship building over content spread: focusing on cultivating connections with real users rather than creating viral conten$
- Covert integration over breakout moments: embedding personas within existing conversations rather than starting new ones

The operation's long-term engagement with 10s of thousands of authentic accounts represents a strategic approach to influence that does not rely on content "breaking out" but instead gradually pulls users into politically aligned echo chambers through seemingly organic interactions.

This reflects a shift from content-centric to relationship-centric influence operations, where success is measured not only by virality but by the development of seemingly authentic networks that can subtly shape conversations over time.

Figure 3. Operational architecture of the service

## Implications

This case represents an evolution toward professionalized “influence-as-a-service” operations powered by AI, where�

vb Technical infrastructure is decoupled from political objective�

\b A single operator can simultaneously serve multiple geopolitical interest�

Zb AI makes both strategic and tactical decisions about engagemen$

Yb Detection becomes increasingly difficult as content appears legitimate and engagement patterns mimic human behavior

These operations suggest a need for new frameworks for evaluating influence operations centered around relationship building and community integration, in addition to the existing Breakout Scale which focuses on viral impact or breakout moments.

While we have disrupted this specific operation, we expect this model to become increasingly common as AI lowers the barrier to entry for sophisticated influence campaigns. We remain committed to identifying and disrupting such operations, while continuing to share our findings with the broader security and safety community.

Authors

Ken Lebedev, Alex Moix & Jacob Klein
