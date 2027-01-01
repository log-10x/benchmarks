# Holding ClickHouse rows at a set rate as load grows

Can the rows written to ClickHouse stay at a set rate while log volume grows 2.5 times? They stayed at 0.91 to 1.13 of the set rate. With a fixed collector rule, rows reached 2.95 to 3.42 times their starting level at full load.

| Minutes | Lines a second | Rows, 10x engine | Share of the set rate | Rows, collector rule |
|---|---:|---:|---:|---:|
| 50 to 60 | 14 | 4,697 | 0.94 | 2,686 |
| 60 to 70 | 19 | 5,492 | 1.09 | 3,572 |
| 70 to 80 | 19 | 4,627 | 0.92 | 3,631 |
| 80 to 90 | 24 | 5,471 | 1.09 | 5,858 |
| 90 to 100 | 24 | 4,543 | 0.91 | 5,761 |
| 100 to 110 | 30 | 5,671 | 1.13 | 12,877 |
| 110 to 120 | 30 | 4,788 | 0.95 | 12,854 |
| 120 to 130 | 35 | 5,377 | 1.07 | 7,963 |
| 130 to 140 | 35 | 4,581 | 0.91 | 7,932 |
| 140 to 150 | 35 | 5,443 | 1.09 | 9,179 |
| 150 to 160 | 35 | 5,052 | 1.01 | 8,142 |

The highest window, at the start of an error storm, read 1.13 of the set rate against a 1.10 bound [set before the run](METHOD_TWO_ARM.md).

Insert and merge CPU for the engine's table peaked at 1.24 of its starting level, against a 1.10 bound. The collector rule's CPU read 0.40 to 1.61 of its own starting level at full load.

Lines over the limits, apart from a sample, went to a bucket in the account.

## How it was measured

A scheduled run read `system.part_log`, which records the rows in each new part, and set limits per log statement and service in the 10x engine. The collector rule moves the two chattiest services' INFO and DEBUG lines.

The set rate is 30,099 rows an hour, and the test ran on a clock six times faster than real time. Scope: one ClickStack node and one replayed demo capture.

## Run it

```
# from clickstack-rows/: recompute the comparison from the committed files
python3 rig/score.py results-two-arm --arms two

# full rerun of both setups
ARMS=two MCP=<log10x-mcp checkout with build/> GH_TOKEN=$(gh auth token) \
  CAPTURE=<path to otel-sample-200mb.log> rig/phases.sh
```

The recompute needs only Python 3. A full rerun takes 180 minutes, Docker, Node.js and the capture `clickstack-e2e/run.sh` downloads.

[RECORD.md](RECORD.md) has all three runs on this rig, with their criteria and scores.
