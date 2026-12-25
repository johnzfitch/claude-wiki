---
title: "Claude Cookbooks"
source_url: https://github.com/anthropics/claude-cookbooks/blob/main/README.md
description: "The Claude Cookbooks provide code and guides designed to help developers build with Claude, offering copy-able code snippets that you can easily integrate into your own projects."
---

# Claude Cookbooks

The Claude Cookbooks provide code and guides designed to help developers build with Claude, offering copy-able code snippets that you can easily integrate into your own projects.

## Prerequisites

To make the most of the examples in this cookbook, you'll need a Claude API key (sign up for free [here](https://www.anthropic.com)).

While the code examples are primarily written in Python, the concepts can be adapted to any programming language that supports interaction with the Claude API.

If you're new to working with the Claude API, we recommend starting with our [Claude API Fundamentals course](https://github.com/anthropics/courses/tree/master/anthropic_api_fundamentals) to get a solid foundation.

## Explore Further

Looking for more resources to enhance your experience with Claude and AI assistants? Check out these helpful links:

- [Anthropic developer documentation](../api-guides/build-with-claude/prompt-engineering/overview.md)
- [Anthropic support docs](https://support.anthropic.com)
- [Anthropic Discord community](https://www.anthropic.com/discord)

## Contributing

The Claude Cookbooks thrives on the contributions of the developer community. We value your input, whether it's submitting an idea, fixing a typo, adding a new guide, or improving an existing one. By contributing, you help make this resource even more valuable for everyone.

To avoid duplication of efforts, please review the existing issues and pull requests before contributing.

If you have ideas for new examples or guides, share them on the [issues page](https://github.com/anthropics/anthropic-cookbook/issues).

## Table of recipes

### Capabilities
- [Classification](capabilities/classification/overview.md): Explore techniques for text and data classification using Claude.
- [Retrieval Augmented Generation](capabilities/retrieval-augmented-generation/overview.md): Learn how to enhance Claude's responses with external knowledge.
- [Summarization](capabilities/summarization/overview.md): Discover techniques for effective text summarization with Claude.

### Tool Use and Integration
- [Tool use](https://github.com/anthropics/anthropic-cookbook/tree/main/tool_use): Learn how to integrate Claude with external tools and functions to extend its capabilities.
  - [Customer service agent](tool-use/customer-service-agent.md)
  - [Calculator integration](tool-use/calculator-tool.md)
  - [SQL queries](misc/how-to-make-sql-queries.md)

### Third-Party Integrations
- [Retrieval augmented generation](https://github.com/anthropics/anthropic-cookbook/tree/main/third_party): Supplement Claude's knowledge with external data sources.
  - [Vector databases (Pinecone)](third-party/pinecone/rag-using-pinecone.md)
  - [Web pages](misc/read-web-pages-with-haiku.md)
- [Embeddings with Voyage AI](third-party/voyageai/how-to-create-embeddings.md)

### Multimodal Capabilities
- [Vision with Claude](https://github.com/anthropics/anthropic-cookbook/tree/main/multimodal):
  - [Getting started with images](multimodal/getting-started-with-vision.md)
  - [Best practices for vision](multimodal/best-practices-for-vision.md)
  - [Interpreting charts and graphs](multimodal/reading-charts-graphs-powerpoints.md)
  - [Extracting content from forms](multimodal/how-to-transcribe-text.md)
- [Generate images with Claude](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/illustrated_responses.ipynb): Use Claude with Stable Diffusion for image generation.

### Advanced Techniques
- [Sub-agents](multimodal/using-sub-agents.md): Learn how to use Haiku as a sub-agent in combination with Opus.
- [Upload PDFs to Claude](misc/pdf-upload-summarization.md): Parse and pass PDFs as text to Claude.
- [Automated evaluations](misc/building-evals.md): Use Claude to automate the prompt evaluation process.
- [Enable JSON mode](misc/how-to-enable-json-mode.md): Ensure consistent JSON output from Claude.
- [Create a moderation filter](misc/building-moderation-filter.md): Use Claude to create a content moderation filter for your application.
- [Prompt caching](misc/prompt-caching.md): Learn techniques for efficient prompt caching with Claude.
- [Cost optimization](cost-optimization.md): Work through a cost optimization checklist on an agent, measuring pass rate and cost per task to find the Pareto-optimal configuration.
- [Latency optimization](latency-optimization.md): Work through the latency levers on an agent, measuring time to first token, task time, and accuracy to pick the fastest configuration that clears your quality bar.

## Additional Resources

- [Anthropic on AWS](https://github.com/aws-samples/anthropic-on-aws): Explore examples and solutions for using Claude on AWS infrastructure.
- [AWS Samples](https://github.com/aws-samples/): A collection of code samples from AWS which can be adapted for use with Claude. Note that some samples may require modification to work optimally with Claude.
