# Define Grain, Primary Key and Uniqueness

_Tested on: glm-5.3-flash (Z.ai, via pi), 2026-12-19_

## When to use
You are about to create a table (or inherit one with unclear semantics) and nobody can say what one row means.

## Prompt
```text
Help me pin down the grain and keys of this table.

Table purpose: [PURPOSE]
Columns:
[PASTE COLUMNS WITH TYPES]
Sample rows (5-10, fake or redacted):
[PASTE ROWS]
Source and how rows are produced: [DESCRIPTION]

Do this:
1. State the most likely grain as "one row per ..." based on the evidence in the sample. If two grains are plausible, list both and the evidence for each.
2. Propose the primary key: the minimal set of columns that should be unique. Explain why each column is included and why a simpler key would not work.
3. Provide a SQL query that tests whether the proposed key is actually unique in the real table, and a second query that shows the worst offenders if it is not.
4. List columns that are not functionally dependent on the key (they belong in another table or signal a grain mix).
5. Flag columns that look like they are measured at a different grain (repeated values on rows of the same parent).
6. Recommend constraint/enforcement for [WAREHOUSE] (declared but unenforced PK, dbt test, merge key) and what happens on violation.
```

## Example input
```text
PURPOSE: daily ad performance
Columns: date DATE, campaign_id STRING, ad_group_id STRING, ad_id STRING, device STRING, impressions INT, clicks INT, spend NUMERIC, campaign_budget NUMERIC, campaign_name STRING
Rows: (2024-06-01, c1, g1, a1, mobile, 1000, 12, 8.10, 500, 'Summer'), (2024-06-01, c1, g1, a1, desktop, 400, 9, 5.20, 500, 'Summer'), (2024-06-01, c1, g1, a2, mobile, 700, 5, 3.00, 500, 'Summer')
Source: Google Ads API export
WAREHOUSE: BigQuery
```

## Expected output sketch
- Grain: one row per date, ad, device.
- Key: (`date`, `ad_id`, `device`); `campaign_id` and `ad_group_id` are determined by `ad_id`.
- Test query: `GROUP BY date, ad_id, device HAVING COUNT(*) > 1`.
- Dependency flags: `campaign_name` and `campaign_budget` belong to a campaign dimension; `campaign_budget` repeated per row would be summed wrongly.
- Enforcement: BigQuery PKs are not enforced, so use a dbt `unique_combination_of_columns` test.
