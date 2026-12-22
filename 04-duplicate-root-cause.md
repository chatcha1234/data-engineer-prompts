# Duplicate Rows: Find the Root Cause

_Tested on: glm-5.3-flash (Z.ai, via pi), 2026-12-19_

## When to use
A table that should be unique has duplicates and you need to know where they came from, not just how to delete them.

## Prompt
```text
Investigate duplicates in [TABLE] where [KEY] should be unique.

Pipeline that produces it: [DESCRIPTION: source -> ingestion -> transforms, with schedule and write mode (append/merge/overwrite)]
Duplicate sample (key plus all columns for 3-5 duplicated keys, including load metadata such as _loaded_at or run id):
[PASTE ROWS]
Duplicate rate and when it started: [e.g. 0.8% since 2024-05-14]

Do this:
1. Classify the duplicates from my sample: exact copies, same key with different values (updates not applied), or key collisions between different entities. Show the evidence.
2. Rank the likely root causes: re-run of an append-only load, missing unique_key in merge, late-arriving updates, source-side duplicates, join fan-out upstream, replayed stream messages (at-least-once delivery), timezone/partition boundary overlap. For each, state the specific signal in my sample that supports or rejects it.
3. Give 3 SQL queries to confirm the top 2 hypotheses (e.g. duplicates by load batch, by hour of load, whether duplicate pairs share a run id).
4. Give the fix at the right layer (prevent at the source of the problem), plus a safe one-time cleanup that keeps the correct row, using a staging table and a way to roll back.
5. Add a permanent check to detect a recurrence within one run.
Do not propose DISTINCT in the final model as the fix unless you explain what it hides.
```

## Example input
```text
TABLE: analytics.fct_signups   KEY: user_id
Pipeline: Fivetran -> raw.signups (append) -> dbt incremental model with no unique_key -> fct_signups
Sample: user_id=881 appears twice with identical values, _loaded_at 2024-05-14 02:03 and 2024-05-14 02:41; user_id=902 twice, status 'trial' then 'paid'
Rate: 0.8% since 2024-05-14
```

## Expected output sketch
- Classification: user 881 is an exact copy loaded twice in the same night (rerun/retry); user 902 is a status update appended as a new row.
- Likely cause: incremental model lacks `unique_key`, so a rerun plus status changes append duplicates.
- Queries: count duplicates by `DATE(_loaded_at)` and by `_loaded_at` hour; check if pair rows share an `invocation_id`.
- Fix: add `unique_key='user_id'` with merge and order by `_loaded_at` to keep the latest; cleanup via a deduped copy table swapped in.
- Check: `unique` test on `user_id`.
