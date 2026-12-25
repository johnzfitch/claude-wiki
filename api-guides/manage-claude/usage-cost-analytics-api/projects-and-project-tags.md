---
title: "Report usage and cost by project and project tag"
source_url: https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api/projects-and-project-tags
description: "Track spend by project or cost code. Break down Claude Enterprise usage and cost by claude.ai project or by project tag."
updated: 2026-12-23
---

# Report usage and cost by project and project tag

Suppose each department pays for the work in its own claude.ai projects, and you need last month’s spend for each project and its cost code. A [Usage and Cost Analytics API](../usage-cost-analytics-api.md) report that’s grouped by project and project tag gives you both. A project tag is a label that your organization puts on a claude.ai project. It has a tag key, such as `cost_code`, and a value, such as `CC-4410`.

## When to use reports by project and project tag

Use reports by project and project tag when you:

* Charge the work in your projects back to a cost center, a client-matter number, or another code
* Want to know which projects cost the most
* Need the numbers for only one project or one code
* Load usage and cost for each project into your own systems

Use something else when you:

* Want totals or a CSV file without writing code: the [spend by project or tag](https://claude.ai/admin-settings/usage/projects) page in claude.ai, for the periods that it offers
* Want totals that include tags on chats and sessions, as the spend page’s totals do: [Include chat and session tags in a report](projects-and-project-tags/chat-and-session-tags.md)
* Want to set a spend limit on each member: [Spend Limits API](../spend-limits-api.md)

These reports are only for Claude Enterprise organizations. In a Claude Console organization, break down cost by workspace with the [Usage and Cost Analytics API](../usage-cost-analytics-api.md).

## How reports by project and project tag work

You can group a report by project, by project tag, or by both. Grouped by both, it has one row for each combination of project and value that has usage or cost. For example, a month’s report can have these rows, shown with names in place of project IDs:

| Project | `cost_code` | Cost (USD) |
| --- | --- | --- |
| Market analysis | `CC-4410` | $864 |
| `null` | `null` | $500 |
| Contract review | `CC-4410` | $300 |
| Office move | `null` | $150 |

A `null` marks usage that has no project or no value. Grouped by only `cost_code`, the same month has two rows: $1,164 USD for `CC-4410` and $650 USD for `null`.

Usage counts toward the value that its project had when the usage occurred, so setting, changing, or removing a project tag doesn’t move earlier usage. Only a project’s own tags count: usage outside a project has no tag value in these reports, even if its chat or session has a tag.

## Before you begin

You need the following:

* **Access to project tags:** [Track spend by cost code with project tags](../../../help/team-analytics/track-spend-cost-code-project-tags.md) says who has access, how to set up tags, and which products record a project.
* **A tag key:** This is the tag’s name on the [tags page](https://claude.ai/admin-settings/tags) under **Organization settings** in claude.ai, in lowercase and with an underscore for each space. For example, for **Cost code**, use `cost_code`.
* **Tagged projects:** Set the tag on your projects in claude.ai or [through the Admin API](../project-tags.md#tag-a-project).
* **An Analytics API key with the `read:analytics` scope:** Your primary owner [turns on the Analytics API and creates the key](../analytics-api.md#get-access-to-the-claude-enterprise-analytics-api). A [parent organization’s key](projects-and-project-tags/rules-and-limits.md#parent-organization-keys) can’t report by project tag.
* **The latest SDK or `ant` CLI, if you use one:** See [Client SDKs](../../cli-sdks-libraries/overview.md#client-sdks) or [CLI installation](../../cli-sdks-libraries/cli/quickstart.md#installation).

The sample reads the Analytics API key from the `ANTHROPIC_API_KEY` environment variable.

## Get a month’s cost by project and project tag

Get November’s cost by project and `cost_code` value, and match the project IDs to names.

### Request the report

Before you send the request, put your own tag key in place of `cost_code` wherever it appears, and keep `claude_project` as written. For another month, change both dates.

**cURL**

```bash
curl -g "https://api.anthropic.com/v1/organizations/analytics/cost?\
starting_at=2026-11-01T00:00:00Z&\
ending_at=2026-12-01T00:00:00Z&\
group_by[]=claude_project_id&\
group_by[]=tags.claude_project[cost_code]&\
limit=1000" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: analytics-usage-cost-2026-08-24" \
  -H "x-api-key: $ANTHROPIC_API_KEY"
```

**CLI**

```bash
ant beta:organization:analytics:cost list \
  --starting-at 2026-11-01T00:00:00Z \
  --ending-at 2026-12-01T00:00:00Z \
  --group-by claude_project_id \
  --group-by 'tags.claude_project[cost_code]' \
  --limit 1000
```

**Python**

```python
client = anthropic.Anthropic()

rows = client.beta.organization.analytics.cost.list(
    starting_at="2026-11-01T00:00:00Z",
    ending_at="2026-12-01T00:00:00Z",
    group_by=["claude_project_id", "tags.claude_project[cost_code]"],
    limit=1000,
)

for row in rows:
    tags = row.group.tags or {}
    cost_code = tags.get("claude_project", {}).get("cost_code")
    print(f"{row.group.claude_project_id}, {cost_code}: {row.cost.amount}")
```

**TypeScript**

```typescript
const client = new Anthropic();

const rows = await client.beta.organization.analytics.cost.list({
  starting_at: "2026-11-01T00:00:00Z",
  ending_at: "2026-12-01T00:00:00Z",
  group_by: ["claude_project_id", "tags.claude_project[cost_code]"],
  limit: 1000
});

for await (const row of rows) {
  const costCode = row.group.tags?.claude_project?.cost_code;
  console.log(`${row.group.claude_project_id}, ${costCode}: ${row.cost.amount}`);
}
```

**C#**

```csharp
using Anthropic.Models.Beta.Organization.Analytics.Cost;

AnthropicClient client = new();

var page = await client.Beta.Organization.Analytics.Cost.List(
    new()
    {
        StartingAt = DateTimeOffset.Parse("2026-11-01T00:00:00Z"),
        EndingAt = DateTimeOffset.Parse("2026-12-01T00:00:00Z"),
        GroupBy = [BetaAnalyticsCostGroupBy.ClaudeProjectID, "tags.claude_project[cost_code]"],
        Limit = 1000,
    }
);

await foreach (var row in page.Paginate())
{
    var costCode = row.Group.Tags
        ?.GetValueOrDefault("claude_project")
        ?.GetValueOrDefault("cost_code");
    Console.WriteLine($"{row.Group.ClaudeProjectID}, {costCode}: {row.Cost.Amount}");
}
```

**Go**

```go
client := anthropic.NewClient()

rows := client.Beta.Organization.Analytics.Cost.ListAutoPaging(
	context.Background(),
	anthropic.BetaOrganizationAnalyticsCostListParams{
		StartingAt: time.Date(2026, time.November, 1, 0, 0, 0, 0, time.UTC),
		EndingAt:   anthropic.Time(time.Date(2026, time.December, 1, 0, 0, 0, 0, time.UTC)),
		GroupBy: []anthropic.BetaAnalyticsCostGroupBy{
			anthropic.BetaAnalyticsCostGroupByClaudeProjectID,
			"tags.claude_project[cost_code]",
		},
		Limit: anthropic.Int(1000),
	},
)

for rows.Next() {
	row := rows.Current()
	costCode := row.Group.Tags["claude_project"]["cost_code"]
	fmt.Printf("%s, %s: %s\n", row.Group.ClaudeProjectID, costCode, row.Cost.Amount)
}
if err := rows.Err(); err != nil {
	log.Fatal(err)
}
```

**Java**

```java
import com.anthropic.models.beta.organization.analytics.cost.BetaAnalyticsCostGroupBy;
import com.anthropic.models.beta.organization.analytics.cost.CostListParams;
import java.time.OffsetDateTime;
import java.util.Map;

void main() {
    AnthropicClient client = AnthropicOkHttpClient.fromEnv();

    var params = CostListParams.builder()
        .startingAt(OffsetDateTime.parse("2026-11-01T00:00:00Z"))
        .endingAt(OffsetDateTime.parse("2026-12-01T00:00:00Z"))
        .addGroupBy(BetaAnalyticsCostGroupBy.CLAUDE_PROJECT_ID)
        .addGroupBy("tags.claude_project[cost_code]")
        .limit(1000)
        .build();
    var rows = client.beta().organization().analytics().cost().list(params);

    for (var row : rows.autoPager()) {
        var costCode = row.group().tags()
            .map(tags -> tags._additionalProperties().get("claude_project"))
            .map(project -> project.convert(Map.class))
            .map(project -> project.get("cost_code"))
            .orElse(null);
        var projectId = row.group().claudeProjectId().orElse(null);
        IO.println(projectId + ", " + costCode + ": " + row.cost().amount());
    }
}
```

**PHP**

```php
$client = new Client();

$rows = $client->beta->organization->analytics->cost->list(
    startingAt: new \DateTimeImmutable('2026-11-01T00:00:00Z'),
    endingAt: new \DateTimeImmutable('2026-12-01T00:00:00Z'),
    groupBy: ['claude_project_id', 'tags.claude_project[cost_code]'],
    limit: 1000,
);

foreach ($rows->pagingEachItem() as $row) {
    $costCode = $row->group->tags['claude_project']['cost_code'] ?? null;
    echo "{$row->group->claudeProjectID}, {$costCode}: {$row->cost->amount}\n";
}
```

**Ruby**

```ruby
client = Anthropic::Client.new

page = client.beta.organization.analytics.cost.list(
  starting_at: Time.utc(2026, 11, 1),
  ending_at: Time.utc(2026, 12, 1),
  group_by: [:claude_project_id, "tags.claude_project[cost_code]"],
  limit: 1000
)

page.auto_paging_each do |row|
  cost_code = row.group.tags&.dig(:claude_project, :cost_code)
  puts "#{row.group.claude_project_id}, #{cost_code}: #{row.cost.amount}"
end
```

The response’s `data` list holds the rows. The following is one row, with `group` abbreviated:

```json
{
  "starting_at": "2026-11-01T00:00:00Z",
  "ending_at": "2026-12-01T00:00:00Z",
  "group": {
    ...,
    "claude_project_id": "claude_proj_01KGp4eZNug9ri4kE35RSppq",
    ...,
    "tags": {
      "claude_project": {
        "cost_code": "CC-4410"
      }
    },
    ...
  },
  "cost": {
    "currency": "USD",
    "amount": "86400.000000",
    "list_amount": "96000.000000",
    "requests": 3120
  }
}
```

Amounts are decimal strings in cents, so `"86400.000000"` is $864.00 USD. Each row has two amounts:

* `amount` is the cost after discounts and before any credits. Use it to charge departments. It might not match your invoice.
* `list_amount` is the cost at list prices.

On a seat-based Enterprise plan, neither amount includes usage that seats cover.

The SDK and the `ant` CLI request every page for you. With cURL, request each page yourself. To get every row, send the same request again with `page` set to the response’s `next_page` value until its `has_more` is `false`.

### Match project IDs to names

Reports show projects as IDs, not names. To get the names of November’s projects, call the Claude Enterprise Analytics API endpoint that fits the ID, with the same Analytics API key. Send `starting_date=2026-11-01` and `ending_date=2026-12-01`, which is exclusive.

| ID starts with | Endpoint |
| --- | --- |
| `claude_proj_` | [Get Chat Project Usage](../../../api-reference/beta/organization/analytics/apps/chat/projects/list.md) |
| `chan_`, for the [new projects experience](../../../claude-code/claude-projects.md) | [Get Project Usage](../../../api-reference/beta/organization/analytics/projects/list.md) |

Both endpoints are paged, so send each request again with `page` set to `next_page` until `next_page` is `null`. The SDK and the `ant` CLI can do this for you.

Match each report row’s `claude_project_id` (java: `claudeProjectId`; php: `claudeProjectID`; csharp, go: `ClaudeProjectID`) to a `project_id` (java: `projectId`; php: `projectID`; csharp, go: `ProjectID`) in the response, and read its `project_name` (java, php: `projectName`; csharp, go: `ProjectName`). Either endpoint can leave [a project without a name](projects-and-project-tags/troubleshooting.md#a-project-has-no-name).

## Check the result

Send the sample request again with both group-by values left out. It returns a single row that totals the whole range. Apart from rounding in the last few decimal places, the `amount` (csharp, go: `Amount`) values in all of the report’s rows, from every page, add up to that total. If they don’t, find out why [the rows don’t add up](projects-and-project-tags/troubleshooting.md#the-rows-dont-add-up-to-the-total).

## Change what the report covers

Start from the same request, and change one part of it:

| To get | Change |
| --- | --- |
| One total for each value of the project tag | Leave out the `claude_project_id` group-by value. |
| One total for each project | Leave out the `tags.claude_project[cost_code]` group-by value. |
| Only the rows for one project or one code | Add a [project or project tag filter](projects-and-project-tags/rules-and-limits.md#group-and-filter-parameters). |
| Separate rows for each day | Set `time_bucket_width` (java, php: `timeBucketWidth`; csharp, go: `TimeBucketWidth`) to `1d`. |
| Token usage | Send the same parameters to the [usage endpoint](../usage-cost-analytics-api.md#usage-endpoint). Its rows have `usage` (csharp, go: `Usage`) in place of `cost` (csharp, go: `Cost`). |

Like the sample request, each of these can cover up to 31 days. The [limits on grouping by project or project tag](projects-and-project-tags/rules-and-limits.md#limits-on-grouping-by-project-or-project-tag) cover shorter time buckets and other dimensions.

## Considerations

Before you charge costs back from these reports, plan for the following:

* **Cost with no project:** Reports list some cost under no project, such as part of each claude.ai Research run’s cost and most usage from before reporting by project was available to your organization. See [what rows with no project hold](projects-and-project-tags/troubleshooting.md#some-rows-have-no-project-or-no-tag-value).
* **Project tag timing:** Tag a project before work starts in it. The project tags guide says [when reports show a project tag](../project-tags/rules-and-limits.md#when-reports-show-a-project-tag).
* **Past months:** A past month’s total for a project or tag value can change, even if its rows add up, and no fixed date marks it as final. Save each month’s report, and request the month again later to see whether [its rows changed](projects-and-project-tags/troubleshooting.md#a-past-months-rows-changed).
* **Self-reported projects and tags:** People choose the project for their work and the tags on that project. Claude doesn’t check that the work belongs to the project or tag.
* **Upgraded projects:** Reports can list a project that was [upgraded to the new projects experience](projects-and-project-tags/rules-and-limits.md#upgraded-projects-in-reports) under two IDs, so it can have two rows.

## Availability

Grouping by project and grouping by project tag are in beta and available only to Claude Enterprise organizations with access to project tags.

- **Status:** beta (beta header `analytics-usage-cost-2026-08-24`)

## More on reports by project and project tag

- [Troubleshoot reports by project and project tag](projects-and-project-tags/troubleshooting.md): Match an error or an unexpected row to its cause

## Reference

- [Rules and limits for reports by project and project tag](projects-and-project-tags/rules-and-limits.md): Look up group and filter parameters, limits, and special cases

## Related topics

- [Classify Claude Enterprise usage and cost with project tags](../project-tags.md): Set project tags from your own systems through the Admin API
