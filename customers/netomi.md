---
title: "A conversation with Puneet Mehta and Justin Wexler about how Netomi is enabling the agentic web with Claude"
source_url: https://claude.com/customers/netomi
description: "Netomi adapts websites in under a second at less than 10% of the cost. Read the Q & A to see how they build on the Claude Platform."
updated: 2026-12-11
---

# A conversation with Puneet Mehta and Justin Wexler about how Netomi is enabling the agentic web with Claude

- **Industry:** Software
- **Company size:** Medium
- **Product:** Claude Platform
- **Location:** North America
- **Sub-second adaptation** of the digital experience to each customer’s activity as they browse
- **Less than 10% of the cost** to adapt a full website in real time, compared with running every interaction through a frontier model live

Netomi builds the AI that large enterprises use to help their customers online. For years that meant the chat assistant on an airline’s or a retailer’s website, which reaches only a small share of the people who visit. With ADX Studio, its new Agentic Digital Experience product, Netomi enables the whole site to adapt to each customer as they browse while staying inside the brand’s policies. Claude powers Cortex, the interface digital teams use to set their objectives, and enables it to reason through much of each brand’s context in advance, which is what makes this practical at the scale of the web.

We spoke with Puneet Mehta, Founder and CEO of Netomi, and Justin Wexler, President of Netomi, about why the chat window falls short, how Netomi made frontier reasoning fast and affordable enough to run across a whole website, and what changes for the teams that run a brand’s digital experience.

## Let’s start with the basics. What does Netomi do, and how has that changed?

**Puneet Mehta:** Our ambition is to make a brand’s entire digital presence intelligent. A global enterprise knows a great deal about its customers and its business, yet most websites are still built around pages and journeys that someone decided long before the customer arrived.

We’ve spent years bringing customer-facing AI into some of the world’s largest enterprises, and conversation was the first place customers met it. Our recent technical breakthroughs make it possible for frontier reasoning to run continuously across the whole digital experience, at the speed and scale of the web. We call this new category Agentic Digital Experience, or ADX. With ADX Studio, the enterprise sets the direction, and the experience takes shape around each customer as they explore.

## Before we get into how it works, why did you build on Claude, and which models are you using?

**Puneet Mehta:** When a brand’s digital experience can reason, the way its teams manage it has to change. They can’t design every variation in advance, and they also can’t give frontier AI unlimited discretion over a global brand. So we built Cortex, the Claude-powered interface in ADX Studio.

In Cortex, teams describe their business objectives in natural language, and Claude reasons through them against the brand’s products, policies, and competing priorities. Teams can then simulate how the experience would unfold for customers in different circumstances before anything goes live.

That takes sophisticated reasoning, which is why we chose Claude. We evaluated five frontier models in Cortex, and Claude Fable 5.2 came out ahead on the measures we care about most, which are reliability, accuracy, safety, and quality. Claude Opus 5.5 also performed strongly, with attractive speed and economics compared with our existing models. We’re working toward making Fable the default for Cortex’s most demanding reasoning.

## Can you make that concrete? What does a digital team actually do in Cortex?

**Justin Wexler:** Imagine a retailer that wants more repeat purchases without driving up returns or hurting customer satisfaction. Those goals can pull against each other. In Cortex, the team describes its priorities in natural language, and Claude reasons through the trade-offs using everything we know about the brand’s products, policies, and customers.

A returning customer might see an easy way to reorder something they buy regularly, while someone who just bought that product wouldn’t be prompted to buy it again. As the visit unfolds, ADX uses multi-objective optimization to balance the chance of an immediate purchase against its effect on returns, customer satisfaction, and the longer-term relationship.

In our Experience Simulator, teams can watch how ADX responds to synthetic customers with different histories, goals, and circumstances. They refine their objectives and policies before deployment, then measure the live experience against them. The team directs the outcomes it cares about without having to script every possible customer journey.

## You’ve spent years building chat assistants. What’s wrong with the chat window?

**Justin Wexler:** Most of the industry has pointed frontier intelligence at the chatbot. You can call it a concierge or an AI agent, but it’s still a small part of the digital experience. A traveler can spend twenty minutes comparing flights, connections, and seats, then open a chatbot and get asked, “How can I help?” They’ve been showing the airline what matters to them the whole time, and the chatbot starts the conversation as though none of that happened.

That’s the limit of turn-based AI. It waits for a question and tries to complete a task, but a digital experience is a scene that keeps changing, with many signals and decisions happening at once. Our stream-based agentic system follows the experience as it unfolds and adapts it in real time. Turn-based AI is task-oriented. Stream-based AI is scene-aware.

We work with the two largest airlines in the world. For one of them, we handle about 6.4 million chat visits a year, compared with more than 2.2 billion visits across its digital experiences. Why limit frontier intelligence to a corner of the website when it could shape the whole experience?

## If the customer isn’t typing anything, how does the site know what they need?

**Puneet Mehta:** Customers show a lot about what they’re trying to do without typing a word. We draw on three sources of context, which are what’s happening in the world, what the brand already knows about the customer, and how they behave during the visit. Is a traveler comparing the same two itineraries again and again? Are they spending more time on seat availability than on ticket prices? Those signals tell us something about what matters to them.

Working within each brand’s privacy and consent policies, we bring those signals together and keep refining our picture of the customer’s circumstances as the visit goes on.

When something is genuinely ambiguous, the AI can ask a quick question right there in the experience. Conversation is very powerful in those moments. It just shouldn’t require the customer to leave the experience and explain everything from scratch.

> “Much of what a model needs to understand about a brand stays the same from one customer to the next, so why reason through it billions of times?”
>
> — Puneet Mehta, Founder and CEO, Netomi

## Why not just run a frontier model on every page view?

**Puneet Mehta:** Because the latency and economics of frontier models weren’t designed for continuous reasoning at the speed and scale of the web. We’re bringing ADX to one of the largest banks in the world, and its website alone receives more than 10 billion visits a year. Every visit produces a steady stream of signals as customers explore and compare options. To keep the experience fast and efficient at that scale, we optimized when and how a frontier model reasons, so it isn’t working through the bank’s entire business context every time something changes.

That meant rethinking the architecture, and three new technologies work together.

The first is our stream-based agentic runtime, which keeps interpreting the scene, including what the customer is doing, which elements are on screen, and how they relate to one another. That lets it adapt content, offers, and layout together as circumstances change.

The second is our digital world model, a structured graph of the brand’s products, content, policies, and actions and the relationships between them, so every page and interaction is understood in the context of the whole brand.

The third is primed reasoning. Much of what a model needs to understand about a brand stays the same from one customer to the next, so why reason through it billions of times? Claude Fable 5.2 is among the models we use to work through much of that complexity in advance, and the conclusions are kept in the digital world model. One brand we work with has about 4,000 products, for example, and that reasoning happens once, then again when a new product comes in. The runtime draws on that prepared work as customers browse and saves live reasoning for what’s actually changing.

These three together deliver sub-second adaptations of the digital experience at less than 10% of the cost of running the full website through a frontier model live.

## How does this change the job of the people who run a brand’s website?

**Justin Wexler:** Today, digital teams spend much of their time designing pages, mapping customer journeys, and optimizing individual conversion points. They decide how customers should experience the brand long before those customers arrive.

When the experience itself can reason, that role changes. Teams define what the brand stands for, what it wants to achieve, and the trade-offs it’s willing to make. In Cortex, they direct that intelligence, explore how it behaves in different circumstances, and refine their priorities over time. As customers explore, ADX weighs competing priorities across marketing, commerce, and service and adapts the experience around them.

It might seem counterintuitive, but sometimes a sale is a bad thing. You win the moment, but if the customer returns the product and calls support, they might swear off the whole brand. Digital teams can now direct how the enterprise’s collective judgment shapes millions of individual customer relationships, with customer lifetime value as the main objective.

## Last question. What does a brand’s website look like a few years from now?

**Justin Wexler:** I think the very idea of a website is going to change. For thirty years, the internet has been organized around pages, menus, and journeys that someone designed in advance. Why should every customer have to navigate the same experience?

Imagine something closer to stepping into a video game, a digital world that responds to what you’re doing, remembers what’s happened, and keeps evolving as you explore. Every customer has a unique experience, but they’re all interacting with the same brand, grounded in its knowledge, values, and policies. That’s what excites me about the agentic web. You’re entering a digital world that responds to you and draws on the knowledge and judgment of the entire enterprise.

> “Every customer has a unique experience, but they’re all interacting with the same brand, grounded in its knowledge, values, and policies.”
>
> — Justin Wexler, President, Netomi
