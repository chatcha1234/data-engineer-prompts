# Row Count Explosion After a Join

_Tested on: glm-5.3-flash (Z.ai, via pi), 2026-12-19_

## When to use
A query returns more rows (or a bigger SUM) than expected after you added a JOIN, and you suspect a many-to-many fan-out.

## Prompt
```text
You are a senior data engineer debugging a SQL query on [WAREHOUSE: Snowflake/BigQuery/Postgres/Redshift].

The query is returning [OBSERVED: e.g. 1.9M rows / revenue of $4.2M] but I expect [EXPECTED: e.g. ~600k rows / $1.4M].

Query:
[PASTE QUERY]

Table grains I know of (one row per ...):
[TABLE -> GRAIN, e.g. orders -> order_id; order_items -> order_id + line_no]

Do this in order:
1. For each JOIN, state the grain of both sides and whether the join key is unique on each side. Mark any join that is many-to-many or one-to-many in a direction I did not intend.
2. Name the single most likely join causing the fan-out and explain which aggregate or row count it inflates.
3. Give me a diagnostic query (runnable, no changes to data) that proves the fan-out, e.g. COUNT(*) vs COUNT(DISTINCT key) grouped by the join key, limited to the top 20 offenders.
4. Give a corrected query using the least invasive fix (pre-aggregate the many side in a CTE, or deduplicate with a window function). Do not use SELECT DISTINCT or DISTINCT inside SUM unless you explain why it is safe here.
5. List one reconciliation check I should run after the fix.

If something about the grain is ambiguous, say so and list the assumption you made instead of asking me questions.
```

## Example input
```text
WAREHOUSE: Snowflake
OBSERVED: revenue of $4.2M for March
EXPECTED: ~$1.4M (finance report)
Query:
SELECT date_trunc('month', o.created_at) AS month, SUM(o.total_amount) AS revenue
FROM orders o
JOIN order_items i ON i.order_id = o.order_id
LEFT JOIN payments p ON p.order_id = o.order_id
WHERE o.created_at >= '2024-03-01' AND o.created_at < '2024-04-01'
GROUP BY 1;
Grains: orders -> order_id; order_items -> order_id + line_no; payments -> payment_id (split payments exist)
```

## Expected output sketch
- Join table: orders to order_items is 1:N (inflates `o.total_amount` once per line); orders to payments is 1:N (inflates again for split payments).
- Diagnosis: `total_amount` lives at order grain but is summed after two fan-outs.
- Diagnostic query counting rows per `order_id` after both joins.
- Fix: drop the unused joins, or `SUM` from an order-level CTE; the corrected query computes revenue from `orders` alone.
- Reconciliation: compare to `SELECT SUM(total_amount) FROM orders WHERE ...`.
