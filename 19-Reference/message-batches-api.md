---
title: "Introducing the Message Batches API | Claude by Anthropic"
source_url: "https://www.anthropic.com/news/message-batches-api"
category: "19-Reference"
fetched_at: "2026-12-25T06:25:36Z"
tags: ["api", "news-research"]
---

# Introducing the Message Batches API

Claude now offers a Message Batches API that processes large volumes of queries asynchronously at lower cost.

- 

  Category [Product updates](https://www.anthropic.com/resources/product-updates)
- 

  Product Claude Platform
- 

  Date October 8, 2024
- 

  Reading time 4 min
- 


Contents

1.  [High throughput at half the cost](#high-throughput-at-half-the-cost)
2.  [Pricing](#pricing)
3.  [Customer Spotlight: Quora](#customer-spotlight-quora)
4.  [Get started](#get-started)

***Update:** The Message Batches API is Generally Available on the Anthropic API. Customers using Claude in Amazon Bedrock can use batch inference. Batch predictions is also available in preview on Google Cloud’s Vertex AI. (December 17, 2024)*  
  
  
We’re introducing a new [Message Batches API](https://docs.anthropic.com/en/docs/build-with-claude/message-batches)—a powerful, cost-effective way to process large volumes of queries asynchronously.

Developers can send batches of up to 10,000 queries per batch. Each batch is processed in less than 24 hours and costs 50% less than standard API calls. This makes processing non-time-sensitive tasks more efficient and cost-effective.

The Batches API is available today in public beta with support for Claude 3.5 Sonnet, Claude 3 Opus, and Claude 3 Haiku on the Anthropic API. Customers using Claude in Amazon Bedrock can use [batch inference](https://docs.aws.amazon.com/bedrock/latest/userguide/batch-inference.html). Support for batch processing for [Claude on Google Cloud’s Vertex AI](https://cloud.google.com/vertex-ai/generative-ai/docs/partner-models/use-claude) is coming soon.

## High throughput at half the cost

Developers often use Claude to process vast amounts of data—from analyzing customer feedback to translating languages—where real-time responses aren't necessary.

Instead of managing complex queuing systems or worrying about rate limits, you can use the Batches API to submit groups of up to 10,000 queries and let Anthropic handle the processing at a 50% discount. Batches will be processed within 24 hours, though often much quicker. Additional benefits include:

- **Enhanced throughput:** Enjoy higher rate limits to process much larger request volumes without impacting your standard API rate limits.
- **Scalability for big data:** Handle large-scale tasks such as dataset analysis, classification of large datasets, or extensive model evaluations without infrastructure concerns.

The Batches API unlocks new possibilities for large-scale data processing that were previously less practical or cost-prohibitive. For example, analyzing entire corporate document repositories—which might involve millions of files—becomes more economically viable by leveraging our batching discount.

## Pricing

The Batches API allows you to take advantage of infrastructure cost savings and is offered at a 50% discount for both input and output tokens.

[TABLE]

## Customer Spotlight: Quora

[Quora](https://cloud.google.com/customers/quora?hl=en), a user-based question-and-answer platform, leverages Anthropic's Batches API for summarization and highlight extraction to create new end-user features.

"Anthropic's Batches API provides cost savings while also reducing the complexity of running a large number of queries that don't need to be processed in real time," said Andy Edmonds, Product Manager at Quora. "It's very convenient to submit a batch and download the results within 24 hours, instead of having to deal with the complexity of running many parallel live queries to get the same result. This frees up time for our engineers to work on more interesting problems.”

## Get started

To start using the Batches API in public beta on the Anthropic API, explore our [documentation](https://docs.anthropic.com/en/docs/build-with-claude/message-batches) and [pricing page](https://docs.anthropic.com/en/docs/build-with-claude/message-batches).

## Keep exploring

Explore more product news and best practices for teams building with Claude.

[Explore all resources](https://www.anthropic.com/resources)


Article Dec 21, 2026

### Claude Opus 5.6 and Claude Sonnet 5.6

More thorough, more perceptive models for the work teams do most. Claude Opus 5.6 brings new depth to complex coding and 3D design, and Claude Sonnet 5.6 can bring higher quality to everyday reports, reviews, and bug fixes.

Claude apps

2 more: Claude Code and Claude PlatformClaude CodeClaude Platform

(opens in new tab)[](https://www.anthropic.com/resources/articles/claude-3d-builds)

Article Dec 21, 2026

### Turn ideas into physical objects with Claude 3D Builds

Go from idea to 3D model with Claude 3D Builds, now in beta.

Claude apps


Article Dec 17, 2026

### Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers

Claude Platform


Article Dec 17, 2026

### Talk instead of type with Claude in more apps and languages

Dictate in almost any app on your computer, have Claude help you write, and translate conversations out loud.

Claude apps


Article Dec 16, 2026

### Let users sign up and connect to your plugin with their Claude account

Developers can now add Claude as a sign in option for their plugin. Available today in beta.

Claude apps


Article Dec 16, 2026

### Advancing Claude for Microsoft 365

Claude Enterprise

View more
