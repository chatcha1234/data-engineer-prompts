# Airflow Task Failure Log Triage

_Tested on: glm-5.3-flash (Z.ai, via pi), 2026-12-19_

## When to use
An Airflow task failed and you have the log. You need root cause, blast radius and the safest rerun path, fast.

## Prompt
```text
You are an on-call data engineer. Triage this Airflow task failure. Airflow version: [VERSION]. Executor: [Celery/Kubernetes/Local]. 

DAG: [DAG_ID]   Task: [TASK_ID]   Operator: [OPERATOR]
Schedule: [CRON/DATASET]   Logical date / data interval: [DATE or INTERVAL]
Try number / retries configured: [N / M]
Did it ever succeed before? When did it last succeed? [ANSWER]
What changed recently (code, connection, infra, upstream): [CHANGES OR "unknown"]

Log (trim to the last ~150 lines plus the first error):
[PASTE LOG]

Respond in exactly these sections:
1. ROOT CAUSE: one sentence, then the log line(s) that prove it (quote them).
2. CATEGORY: code bug / bad data / upstream not ready / credentials or connection / resource (OOM, timeout, pool) / infrastructure / transient. Give your confidence (high/medium/low) and what would raise it.
3. BLAST RADIUS: which downstream tasks/DAGs/tables are affected or now stale, given the info I provided.
4. SAFE RERUN: is clearing/retrying this task idempotent? If not, what must be cleaned first? Give the exact CLI or UI steps (e.g. airflow tasks clear ... with the right flags) and whether downstream should be cleared too.
5. PERMANENT FIX: smallest change to prevent recurrence.
6. WHAT TO CHECK NEXT if my diagnosis is wrong: top 2 alternative hypotheses and the command for each.
```

## Example input
```text
Airflow 2.8, CeleryExecutor
DAG: daily_orders_load   Task: load_orders_to_snowflake   Operator: SnowflakeOperator
Schedule: 0 2 * * *   Data interval: 2024-06-10 to 2024-06-11   Try 3 of 3
Last success: 2024-06-09. Recent change: orders table got a new column `coupon_code` yesterday.
Log: ... snowflake.connector.errors.ProgrammingError: 100038 (22018): Numeric value 'N/A' is not recognized
  File "load_orders.sql", line 14: COPY INTO raw.orders FROM @stage/orders/2024-06-10/ ...
```

## Expected output sketch
- Root cause: bad data, string `'N/A'` in a numeric column in the 2024-06-10 file; quoted from log.
- Category: bad data, high confidence; raise by running `SELECT` on the staged file with `VALIDATION_MODE`.
- Blast radius: `stg_orders` and everything downstream is missing 06-10.
- Safe rerun: COPY INTO skips files already loaded, so a clear is idempotent; fix the file or use `ON_ERROR` policy first.
- Alternative: column mapping shifted by the new `coupon_code` column.
