# Disk use of ClickStack's log table in different layouts

How much disk can ClickStack's log table save with the original text kept? Adding a message-type column to the sort key made the table 13.1% smaller, with the original text and the full-text index kept.

| Layout | Rows | Bytes on disk | Smaller than published | Full-text index on Body |
|---|---:|---:|---:|---|
| ClickStack as published | 197,430 | 8,225,547 | reference | kept |
| Original text, type in sort key | 197,430 | 7,148,605 | 13.1% | kept |
| Original text, sorted by type | 197,430 | 6,451,087 | 21.6% | kept |
| 10x compact events in Body | 159,170 | 6,999,850 | 14.9% | values only |

Sorting by type first weakens the time-range primary key.

For ClickHouse, 10x keeps the original text and adds the message type. The SQL decoder tested here misread 78% of compact rows and is not offered.

Writing fewer rows also saves compute. Half the rows, sampled uniformly, cost 39% of the insert and merge CPU, and a quarter cost 17%.

## How it was measured

One public [OpenTelemetry demo capture](https://github.com/log-10x/config/releases/tag/otel-sample-v2) was loaded into ClickStack's published `otel_logs` schema on ClickHouse 26.8.3.105, at ZSTD(1). Bytes come from ClickHouse's system tables after OPTIMIZE FINAL. The compact row includes its template dictionary.

Scope: one capture, in a single table. CPU is ClickHouse's insert and merge time.

## Run it

```
cd clickhouse-clickstack
KEEP=1 ./run.sh      # the storage tables, leaves ClickHouse up
./run_labeled.sh     # original text plus a message-type column
```

The scripts need Docker and about 4 GB of disk. The storage run downloads the capture and takes about 20 minutes.

[RECORD.md](RECORD.md) has the other layouts, the decoder diagnosis and the insert, merge and query runs.
