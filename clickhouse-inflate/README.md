# ClickHouse lambdas: pass arrays as arguments

How much does the way a ClickHouse lambda reads an array matter? With arrays passed as `arrayMap` arguments, a query over 137,418 rows took 548 ms and 41.1 MiB. With the same arrays read by subscript, it hit the memory cap and aborted.

| How the lambda reads its arrays | Outcome | Time | Peak memory |
|---|---|---:|---:|
| By subscript | aborts, code 241 | n/a | 7.2 GiB |
| By subscript, bounded settings | completes | 4,290 ms | 2.86 GiB |
| As arguments | completes | 548 ms | 41.1 MiB |

A lambda that indexes into an array captures it, and ClickHouse copies a captured array once per mapped element. An array passed as an argument is walked element by element.

```sql
-- by subscript: each row copies its arrays once per element
arrayMap(i -> concat(literals[i], ...), range(1, length(literals)))

-- as arguments: no copies
arrayMap((lit, slot, val) -> concat(lit, ...), literals, slots, values)
```

Arrays passed together must have the same length, so pad the shorter ones with `arrayResize`. ClickHouse copies a function body into a view at creation, so recreate the view after changing the function.

## How it was measured

ClickHouse 25.8.28.1 ran in Docker, pinned to 8 GiB and 8 CPUs. The query is `sum(length(decoded_log))` over a view that decodes 10x compact log events. Times average the second and third of three runs. Every figure is from [results.json](results.json).

- The bounded run used a block size of 64, 4 threads and a 6000000000-byte query limit.
- Both lambdas return the same bytes. Whether that output matches the original log text is measured in [the clickhouse-clickstack results](../clickhouse-clickstack/results/clickstack-storage-2026-09-13.md), where most rows do not match.

## Run it

```
cd clickhouse-inflate
./run.sh          # pulls the pinned ClickHouse image and writes results.json
KEEP=1 ./run.sh   # the same run, leaving the container up afterwards
```

A run needs Docker. The two aborting queries take between 2 seconds and 10 minutes, depending on the host's memory pressure.

[RECORD.md](RECORD.md) has every query, the abort message, how ClickHouse sets its memory cap and the full SQL of both lambdas.
