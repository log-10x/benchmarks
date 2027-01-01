# Querying ClickStack logs after moving rows to S3

Can ClickStack still count and search logs after most rows move to S3? Yes: a count of one message type through one Merge table returned 36,395, the same as before the move.

| Measurement | Result |
|---|---|
| One type's count, Merge table | 36,395 |
| Same count, hot table alone | 3,688 |
| 30-day query with a day filter | 12 GETs, 468 ms |
| 30-day query with a time filter only | 180 GETs, 7,449 ms |
| Lines lost to a killed container, engine acknowledging after writing | 0 of 197,430 |

ClickHouse skips an object by its path, which holds the service and the day. Add a day filter, because a query bounded only by time opens every object in the bucket.

Insert and merge CPU was 10.1 seconds with nothing moved and 8.1 with a limit per message type. It was 2.7 with a collector rule that moves the two busiest services' INFO and DEBUG lines, whose rows carry no message type to count by.

With the engine acknowledging after writing, killing the collector, the engine or both lost 0 lines in two runs and stored at most 997 of 197,430 twice. With the engine acknowledging on receipt, the same kills lost 24,900 to 32,203 lines.

## How it was measured

A 197,430-line OpenTelemetry demo capture went through the [clickstack-e2e](../clickstack-e2e/) setup. The 30 day partitions are copies of one run's objects. GETs and CPU come from ClickHouse's own logs, and lost lines from a sequence number inside every line.

Scope: one laptop, one demo capture. Timings compare only with each other.

## Run it

```
cd clickstack-e2e-gaps
../clickstack-e2e/run.sh        # once: the base run; fetches the capture, checks its sha256
./gap1_multiday_pruning.sh      # or any gap*.sh; LINES=20000 for a short run
```

Each script needs about 7 GB of Docker memory and 3 GB of disk. Two need more (see `lib.sh`):

- Gap 3 needs an engine jar in `PATCHED_JAR`, with `TENX_CONFIG_TREE` and `TENX_MODULES_TREE` set.
- The acknowledge-after-writing runs in gap 4 need the same, or an engine image that answers after writing in `CSE_ENGINE_IMAGE`.

[RECORD.md](RECORD.md) has what each script measures, each run's build and settings, and a guide to [results/](results/).
