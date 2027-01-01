# Counting inserted rows in ClickHouse

Which ClickHouse system table counts inserted rows exactly? `system.part_log` matched the table's 22,367 rows. `system.query_log` was off by 1,948 or 7,519, depending on the entry kind.

| Source | Rows | Against the logs table |
|---|---:|---|
| `count()` on `default.otel_logs` | 22,367 | the count to match |
| `system.parts`, active rows | 22,367 | equal |
| `system.part_log`, NewPart rows | 22,367 | equal |
| `system.query_log`, kind Insert | 24,315 | off by +1,948 |
| `system.query_log`, kind AsyncInsertFlush | 14,848 | off by -7,519 |

ClickStack's exporter inserts asynchronously, and each insert lists three tables in the query log. A filter on the logs table cannot pick out its rows, so use the query log as a cross-check only.

```sql
SELECT sum(rows) FROM system.part_log
WHERE event_type = 'NewPart' AND database = 'default' AND table = 'otel_logs'
```

## How it was measured

One public OpenTelemetry demo capture went through the [clickstack-e2e](../clickstack-e2e/) setup, ClickStack 2.38.0 on ClickHouse 26.5.7.64. Every count was read after flushing the system logs.

[clickstack-rows](../clickstack-rows/) uses this count to hold a row rate as load grows.

## Run it

```
# from clickstack-rows-gate/, with the capture that clickstack-e2e/run.sh downloads
CSE_DATA_DIR=../clickstack-e2e/data ./run.sh
```

A run needs Docker and writes to [results/](results/), where the [results file](results/clickstack-rows-gate-2026-10-23.md) lists each query and its answer.

[RECORD.md](RECORD.md) has the full record, with the engine's counters and the store setup.
