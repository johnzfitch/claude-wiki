---
title: "Using Databricks for Data Analysis · Claude Academy"
source_url: "https://support.claude.com/en/articles/12430928-using-databricks-for-data-analysis"
category: "22-Safety-Policy"
fetched_at: "2026-12-02T06:25:03Z"
tags: ["safety"]
---

# Using Databricks for Data Analysis

Integrate Claude with Databricks to access organizational data through Unity Catalog using custom functions, vector search, and natural language queries.

15 minClaude

[Open Claude](https://claude.ai/new)

The Databricks integration provides Claude with access to your organization's internal data through Unity Catalog, enabling analysis of your databases, running custom business logic, and accessing unstructured documents.

## Reminder on Databricks Components[](#reminder-on-databricks-components)

Before exploring what Claude can do with Databricks, it's important to understand three core components that exist within your Databricks workspace:

1.  **Unity Catalog Functions**: Custom Python or SQL functions your organization has created for specific calculations, data transformations, or API integrations. These might include proprietary scoring algorithms, normalized financial calculations, or business-specific data processing logic.

2.  **AI Search (formerly Vector Search)**: Semantic search indexes built on your organization's documents and datasets. These allow searching conceptually similar content even when exact keywords don't match.

3.  **Genie**: A natural language interface that translates plain English questions into SQL queries against your data. Genie uses metadata about your tables and columns to understand business terminology and generate appropriate queries.

## What This Connector Provides[](#what-this-connector-provides)

### Integration Capabilities[](#integration-capabilities)

Through the Databricks integration, Claude can access resources in your workspace:

- **Execute Custom Functions**: Claude can run Unity Catalog functions defined by your organization. This includes executing complex business logic, applying calculations, or calling external APIs through functions your team has created. For example, if your organization has built a custom customer health score function, Claude can apply it consistently across analyses.

- **Semantic Search**: Using AI Search indexes, Claude can find relevant documents and content based on meaning rather than just keywords. This is particularly useful for searching through contracts, research reports, customer feedback, or technical documentation where similar concepts might be expressed in different ways.

- **Natural Language Queries**: Through Genie, Claude can translate plain English questions into SQL queries. Instead of writing complex SQL, you can ask questions like "What was our revenue growth last quarter?" and Claude will use Genie to generate and execute the appropriate query.

- **Governed Access**: When you sign in with your own Databricks account, Claude can only access data and execute functions that your account has permission to use in Unity Catalog.

### How Claude Uses Databricks Data[](#how-claude-uses-databricks-data)

Claude applies Databricks capabilities in several ways to support comprehensive data analysis:

- **Multi-Source Analysis**: Claude combines results from database queries, vector searches, and custom functions to provide comprehensive insights. For example, when validating an investment thesis, Claude might query historical financial performance from your portfolio database, search through past due diligence reports for similar sector investments, and apply your proprietary IRR calculation function to model expected returns.

- **Iterative Exploration**: Claude can query data, analyze initial results, and refine searches based on findings. This allows for analysis where insights from one query inform the next.

- **Custom Logic Application**: By executing Unity Catalog functions, Claude applies your organization's specific rules and calculations. This ensures that proprietary metrics, adjusted calculations, and company-specific logic are applied uniformly across all analyses.

- **Contextual Query Building**: When you ask questions in plain English, Claude uses Genie to translate them into appropriate SQL queries. This translation considers your table structures, column names, and relationships to generate accurate queries that match your database structure.

- **Pattern Recognition**: Through AI Search, Claude can find patterns and similarities across documents and data. This helps in finding related issues, similar transactions, or comparable situations that might not be obvious through traditional keyword searches.

## Setting up the Databricks Connector[](#setting-up-the-databricks-connector)

This guide uses three Databricks servers, each added as a separate connector:

1.  **Functions Server:** Accesses Unity Catalog functions for calculations, business logic, and data transformations.

2.  **AI Search Server:** Enables semantic search across indexed documents and datasets.

3.  **Genie Agent Server:** Provides natural language to SQL query translation for one Genie Agent (formerly Genie Space).

Databricks also offers a **Databricks Genie** connector in the [connectors directory(opens in new tab)](https://claude.ai/directory/databricks). It connects Claude to Databricks's Genie One MCP server, which answers questions across your workspace, and is separate from the Genie Agent server in this guide.

Technical details of the Databricks connectors can be found in Databricks's [MCP Server Documentation(opens in new tab)](https://docs.databricks.com/aws/en/generative-ai/mcp/managed-mcp). Authentication with the Databricks connectors is handled via OAuth (for [Claude.ai(opens in new tab)](http://claude.ai/) and Claude Desktop).

### Adding the Connector as an Organization Owner[](#adding-the-connector-as-an-organization-owner)

Before you start, ask a Databricks workspace admin to turn on **Managed MCP Servers** on the workspace Previews page. If your workspace restricts incoming IP addresses, the admin also needs to allow Claude's.

1.  Navigate to [Organization settings \> Connectors(opens in new tab)](https://claude.ai/admin-settings/connectors).

2.  Click “Add” (or “Add connector”) and choose the custom option. If you then see “Web” and “Desktop,” select “Web.”

3.  Enter integration URL for [your Databricks workspace(opens in new tab)](https://docs.databricks.com/aws/en/generative-ai/mcp/managed-mcp)

4.  Name the integration. Remember that each Databricks server is added separately, so consider naming each uniquely (e.g., "Databricks UC", "Databricks Genie Agent", "Databricks Search")

5.  Follow any prompts to finish. If asked how people sign in, see [Get started with custom connectors using remote MCP(opens in new tab)](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

### For Individual Users[](#for-individual-users)

After an owner adds the connectors, connect each one from [your connectors(opens in new tab)](https://claude.ai/customize/connectors/yours). Learn about [finding and connecting tools(opens in new tab)](../14-Connectors/browse-skills-connectors-and-plugins-in-one-directory.md).

## Common Use Cases[](#common-use-cases)

### Available Resources Example[](#available-resources-example)

To illustrate how these capabilities work together, consider a private equity firm with the following Databricks resources configured:

### Tables in this scenario[](#tables-in-this-scenario)

1.  **portfolio_companies:** Company details, acquisition information, current valuations, and debt levels

2.  **financial_statements:** Period financials including revenue, EBITDA with adjustments, and operational metrics like customer count and churn

3.  **market_comparables:** Sector comparable companies with valuation multiples and growth rates

4.  **due_diligence_docs:** Repository of due diligence reports, analysis documents, and deal memos

### Unity Catalog Functions in this scenario[](#unity-catalog-functions-in-this-scenario)

1.  **calculate_normalized_ebitda():** Applies standard private equity adjustments to reported EBITDA, removing one-time costs and normalizing owner compensation

2.  **compute_portfolio_irr():** Calculates internal rate of return and money-on-invested-capital based on cash flows and holding periods

3.  **estimate_debt_capacity():** Models maximum leverage capacity with covenant compliance stress testing under various scenarios

### Vector Search Index in this scenario[](#vector-search-index-in-this-scenario)

1.  **due_diligence_index:** Semantic search across all due diligence documents, deal memos, and analysis reports

## Portfolio Exit Readiness Analysis[](#portfolio-exit-readiness-analysis)

Example input prompt:

Which portfolio companies are ready for exit? Show valuation ranges and expected returns based on current market multiples.



Open in Claude

For this analysis, Claude might use the different UC Functions and Genie in the following steps:

1.  **Genie**: Identify portfolio companies held \>3 years and retrieve their latest financials.

2.  **UC Function**: Call `calculate_normalized_ebitda()` for each company to apply PE adjustments.

3.  **UC Function**: Execute `compute_portfolio_irr()` to calculate IRR and MOIC for each company.

4.  **Genie**: Query market comparables and apply sector multiples to normalized EBITDA for valuation ranges.

Claude might then report its results in a summary showing exit-ready companies with IRR, MOIC, and valuation ranges based on current market multiples.

## New Deal Valuation[](#new-deal-valuation)

Example input prompt:

We're evaluating TechCorp acquisition (SaaS, \$45M revenue, \$12M EBITDA). What's a fair valuation and how much debt can we support? Include previous due diligence records in your analysis.



Open in Claude

To complete this request, Claude might follow this workflow:

1.  **Genie**: Query market comparables for similar-sized companies in target's sector to establish valuation benchmarks.

2.  **UC Function**: Call `estimate_debt_capacity()` with target metrics to model leverage scenarios and stress-test covenant compliance.

3.  **AI Search**: Search due diligence index for relevant value creation playbooks and precedent transactions.

4.  **Synthesis**: Combine results to generate valuation range, recommended capital structure, and relevant precedents.

Ideally, Claude would then respond with a report on the valuation range and a recommended offer price, while citing sources that lead to its recommendation.

## Covenant Breach Risk Assessment[](#covenant-breach-risk-assessment)

Example input prompt:

If we see a 15-25% EBITDA decline across the portfolio, which companies risk covenant breaches? What actions should we take?



Open in Claude

For this task, Claude might use the following resources:

1.  **Genie**: Identify portfolio companies with debt, focusing on those with leverage \>4x.

2.  **UC Function**: Call calculate_normalized_ebitda() for each high-leverage company to establish baseline.

3.  **UC Function**: Run estimate_debt_capacity() with 15%, 20%, and 25% decline scenarios for each company.

4.  **Genie**: Query historical financials to identify companies with deteriorating working capital trends.

Claude might then respond with a breach risk analysis, organized by company and scenario.

## Tips for Using Databricks[](#tips-for-using-databricks)

- Be specific about what data you are looking for.

  - Example: Instead of "Analyze customers", try "Show me our top 20 customers by…"

- Use "find similar" language for pattern matching

  - Example: "Find feedback that mentions issues like this complaint."

- Remember that when you sign in with your own Databricks account, Claude can only access the data that you can access.

- Custom functions provide consistent calculations. Consider adding UC Functions for calculating standardized metrics.

- Complex analyses may require multiple steps. Ask for a plan first and review Claude's proposed approach.

- [Reminder on Databricks Components](#reminder-on-databricks-components)
- [What This Connector Provides](#what-this-connector-provides)
- [Setting up the Databricks Connector](#setting-up-the-databricks-connector)
- [Common Use Cases](#common-use-cases)
- [Portfolio Exit Readiness Analysis](#portfolio-exit-readiness-analysis)
- [New Deal Valuation](#new-deal-valuation)
- [Covenant Breach Risk Assessment](#covenant-breach-risk-assessment)
- [Tips for Using Databricks](#tips-for-using-databricks)
