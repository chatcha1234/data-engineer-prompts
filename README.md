# 5 free prompts for data engineers (SQL, dbt, Airflow)

Five ready-to-use prompts from the **Data Engineer Prompt Pack** (40 prompts total). They are plain Markdown, so you can paste them into Claude, ChatGPT or another chat LLM.

The prompts were made with AI help. Each was run once on its example input with a GLM model; the SQL was not run on a real warehouse.

## How to use a prompt
1. Open a file and copy the text inside the `Prompt` code block.
2. Replace every `[PLACEHOLDER]` with your real query, log, schema, or numbers. The text after the colon inside a placeholder is a hint, so delete it.
3. Paste into your assistant. Do not paste secrets or real personal data; redact first.
4. Compare the answer with the "Expected output sketch". Treat the model's output as a starting point and verify any SQL on a non-production copy before running it.

## Included
| # | Prompt | Topic |
|---|--------|-------|
| 1 | [Row Count Explosion After a Join](01-row-count-explosion-after-join.md) | SQL debugging |
| 2 | [Incremental Model Strategy Review](02-incremental-strategy-review.md) | dbt |
| 3 | [Airflow Task Failure Log Triage](03-task-failure-log-triage.md) | Pipeline triage |
| 4 | [Duplicate Rows: Find the Root Cause](04-duplicate-root-cause.md) | Data quality |
| 5 | [Define Grain, Primary Key and Uniqueness](05-define-table-grain-and-keys.md) | Schema design |

## Want the other 35?
The full pack adds SQL optimization, dbt reviews, Airflow backfills and alerting, data quality checks, schema migrations, and pipeline documentation prompts.

Full pack, $9: https://pipeline-prompts.pages.dev

(c) 2026 Pipeline Prompts. Free to use and adapt for your own work, including at your company. Do not resell or republish the files.
