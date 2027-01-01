# Cutting one noisy service in Datadog: logger filters or a per-pattern limit

Can Datadog index filters cut the volume inside one service? For Kafka, yes: eight logger-name filters moved 24,440 of 29,043 events out of Standard, and one per-pattern limit moved 23,854. Neither moved an error or a warning.

| Capture | Rule set | Rules | Events moved |
|---|---|---:|---:|
| A, 29,043 events | logger-name filters | 8 | 24,440 |
| A | per-pattern limit | 1 | 23,854 |
| B, 6,226 events | A's filters, unchanged | 8 | 4,658 |
| B | A's limit, unchanged | 1 | 3,493 |

On capture A, eight filters a team writes itself moved 586 more events than the limit.

On capture B, with the rules unchanged, the filters moved 4,658 events and the limit 3,493. Of B's 317 lifecycle events, from patterns A lacks, the limit moved 95 and the filters none.

A filter looks like `service:kafka @logger.name:<class>`. The limit is a number of bytes per pattern per 240-second window, and the 10x engine marks events over it for a Flex index.

## How it was measured

The 10x engine replayed Kafka's records from two public OpenTelemetry demo captures, ten hours (A) and two hours (B). The limit was set to move 70% of A's volume, and the filters are the fewest whose events reach the same total.

Scope: two demo captures, counted from the engine's output. Nothing was sent to Datadog.

## Run it

```
cd datadog-service-control
python3 report.py --check   # recompute every table from the committed files
./run.sh                    # the full run
```

The full run needs Docker, Node 18 or later, about 2 GB of disk and under twenty minutes.

[RECORD.md](RECORD.md) has every target, the plan written on capture B and the all-services analysis.
