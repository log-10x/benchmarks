# ClickStack with over-limit rows in S3

Can one ClickStack query read both ClickHouse and S3? Yes: of the records the 10x engine returned, 13,010 stayed in ClickHouse, 24,526 went to the bucket, and one Merge table counted all 37,536.

| Query | Rows read | S3 GETs | ms |
|---|---:|---:|---:|
| ClickStack table, last hour | 12,012 | 0 | 8 |
| Merge, one service, last hour | 25,793 | 6 | 77 |
| Merge, one service, one day | 25,793 | 6 | 43 |
| Merge, last hour (HyperDX's filter) | 37,536 | 14 | 118 |
| Merge, text search | 37,536 | 14 | 99 |
| Counts table, by service | 2,539 | 0 | 6 |

ClickHouse skips objects by name, and each name holds the service and the day. A service filter read 6 objects. A time-only filter, the kind HyperDX sends, read all 14.

Pruning across thirty days is measured in [clickstack-e2e-gaps](../clickstack-e2e-gaps/).

## How it was measured

The input is the first 50,000 lines of a public OpenTelemetry demo capture. An OpenTelemetry Collector sends each record to the 10x engine, which marks records over a byte limit on three services, and the collector writes those to the bucket.

ClickStack, the engine, the collector and MinIO run in containers, and each query ran on a cold cache. Scope: one machine, with MinIO as the S3-compatible store.

## Run it

```
cd clickstack-e2e
./run.sh              # everything, about fifteen minutes
LINES=20000 ./run.sh  # a smaller slice of the capture
```

A run needs Docker with about 8 GB of memory and downloads the capture on first use.

[RECORD.md](RECORD.md) has the pipeline and the checks, and [the results file](results/clickstack-e2e-2026-09-15.md) has every number and config.
