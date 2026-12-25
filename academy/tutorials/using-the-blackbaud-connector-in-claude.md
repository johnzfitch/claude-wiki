---
title: "Using the Blackbaud connector in Claude"
source_url: https://academy.claude.com/tutorials/using-the-blackbaud-connector-in-claude
description: "Connect Claude to Raiser's Edge NXT to access donor records, gift history, events, and draft personalized communications."
---

# Using the Blackbaud connector in Claude

The Blackbaud connector gives Claude secure access to your Raiser's Edge NXT fundraising data. Look up donor profiles, review gift history, search events, and draft personalized communications through natural language.

The Blackbaud integration relies on Claude's ability to [use remote connectors](../../help/connectors/connectors-extend-claude-capabilities.md).

## What this connector provides

- **Constituent profiles:** Access detailed donor records including contact information, affiliations, and giving history
- **Constituent search:** Search donors by full or partial name across your database
- **Event discovery:** Search fundraising events by name or keyword and retrieve details like dates, locations, and funds raised
- **Gift records:** View donation amounts, dates, donors, and associated campaigns
- **Communications:** Draft personalized thank-you notes and donor outreach referencing specific gifts
- **Real-time data:** Fetch current information directly from Raiser's Edge NXT

## Setting up the connector

### For Blackbaud marketplace admins

1. Navigate to the Claude for Blackbaud app in the Blackbaud Marketplace
2. Connect to your Blackbaud environment
3. Approve scopes for constituent and event data access

### For organization owners

1. Open the [connectors directory](https://claude.ai/directory)
2. Search for Blackbaud and open its page
3. Select `Connect for your team` or `Add for your team`
4. Follow any prompts to finish

### For individual users

1. Log in to Claude with your enterprise account
2. Open the [connectors directory](https://claude.ai/directory)
3. Search for Blackbaud, open its page, and connect it to Claude
4. Sign in with your Blackbaud ID and grant permissions
5. The connector shows as "Connected" when complete

## Common use cases

### Donor lookup

> Show me the profile for Jane Smith, including her contact information and recent donations.

*When to use: Preparing for donor meetings, reviewing relationships, verifying contact details.*

### Gift history analysis

> What are the details of John Doe's donations over the past year? Include amounts, dates, and campaigns.

*When to use: Reviewing engagement, preparing acknowledgments, analyzing patterns. Works well with 1–3 year timeframes.*

### Event research

> Find any events titled 'Annual Gala' and show details including attendance and funds raised.

*When to use: Planning future events, comparing performance, researching past activities.*

### Thank-you letter drafting

> Draft a personalized thank-you email to Sarah Johnson for her recent $500 donation to the Building Fund campaign.

*When to use: Following up on donations, acknowledging major gifts. Claude retrieves donor info and gift details for personalized communications.*

### Constituent search

> Find all constituents named Williams in our database.

*When to use: Locating donors with partial names, finding family members.*

## Tips for using the connector

- Use full donor names for accurate constituent lookups
- Specify time periods in gift history requests
- Ask naturally, as if asking a colleague
- Combine multiple requests when helpful
- Review AI-generated communications before sending, especially with sensitive donor data
- Claude only accesses data your Blackbaud account authorizes
