# Incremental Model Strategy Review

_Tested on: glm-5.3-flash (Z.ai, via pi), 2026-12-19_

## When to use
You are writing or debugging an `incremental` model and worry about duplicates, missed late data, or expensive merges.

## Prompt
```text
Review the incremental strategy of this dbt model for [ADAPTER: dbt-snowflake / dbt-bigquery / dbt-postgres / dbt-redshift / dbt-databricks].

Model SQL (including config block):
[PASTE MODEL]

Facts about the source:
- Rows arrive: [e.g. append-only / updates to old rows / deletes]
- Latest-possible lateness of data: [e.g. up to 3 days]
- Approx rows per day: [N]
- Source timestamp column(s) that are reliable: [COLUMNS]

Evaluate:
1. Is the unique_key correct and is the key truly unique in the source batch? Show a query to verify.
2. Is incremental_strategy (merge / delete+insert / insert_overwrite / append / microbatch) the right one for this adapter and these facts? Explain the failure mode of the current choice.
3. Is the is_incremental() filter correct? Check for: strict > vs >= on the watermark, no lookback window for late data, timezone mismatch, NULL watermark values.
4. What happens on --full-refresh and on on_schema_change when a column is added?
5. Propose the corrected config and filter, with a lookback window sized to the lateness above.
6. Provide a test that detects duplicates in the target after two consecutive runs.
```

## Example input
```text
ADAPTER: dbt-snowflake
{{ config(materialized='incremental', unique_key='event_id') }}
select event_id, user_id, event_ts, payload from {{ ref('stg_app__events') }}
{% if is_incremental() %} where event_ts > (select max(event_ts) from {{ this }}) {% endif %}
Source: append-only, events can arrive up to 2 days late, ~20M rows/day, event_ts reliable, _loaded_at also available
```

## Expected output sketch
- Problem: watermark on max(`event_ts`) permanently skips events arriving late with older timestamps.
- Fix: filter on `_loaded_at` against the target's max `_loaded_at`, or filter `event_ts >= (select dateadd('day', -3, max(event_ts)) from {{ this }})` with merge on `event_id` so overlap is deduplicated.
- Strategy: `merge` is fine with the unique key; consider `delete+insert` for speed at 20M rows/day.
- Duplicate test: `unique` on `event_id` plus a singular test comparing counts to staging.
