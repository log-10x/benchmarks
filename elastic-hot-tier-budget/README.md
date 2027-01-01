# Holding Elasticsearch's hot tier at a set size

Can Elasticsearch's hot tier stay at a set size while log volume jumps 2.5 times? From 20 minutes after the jump it stayed between 0.94 and 1.04 times the budget, with moved lines written to a warm node.

The budget was 63 MB, and the feed stepped from 56 to 140 lines a second.

| Setup | Moved lines written to | Mean, 20 minutes before | Peak in the hour | End of the hour |
|---|---|---:|---:|---:|
| 10x engine | warm node | 61.6 MB | 65.7 MB | 65.2 MB |
| Reroute by service | warm node | 47.4 MB | 78.7 MB | 78.7 MB |
| 10x engine | hot node | 59.9 MB | 90.0 MB | 64.2 MB |
| Reroute by service | hot node | 50.0 MB | 85.9 MB | 81.8 MB |

Write moved lines to a warm node. Written to hot first, they took the tier to a peak of 1.43 times the budget, above the reroute's peak.

The bound was 1.10 times the budget from 20 minutes after the jump. With moved lines on warm, none of 25 readings went over it. With moved lines on hot, 13 of 24 did.

## How it was measured

A scheduled run read the hot node's store and set the 10x engine's byte limit per log statement to fit the budget. A second cluster got the same lines, with a fixed Fluent Bit reroute of the largest service. Each cluster received every non-blank line.

- The test ran on a clock six times faster than real time, so lines stayed 2 hours on hot.
- Moved lines peaked at 20.7 MB on warm.

Scope: one run per setup, on two self-managed Elasticsearch 9.5.5 clusters replaying one public OpenTelemetry demo sample.

## Run it

The scores are committed: [results-two-arm-warm/score.out](results-two-arm-warm/score.out) for the warm node and [results-two-arm/score.json](results-two-arm/score.json) for the hot node.

A full rerun takes about four hours. It needs Docker with room for 7.1 GiB of container limits, a built log10x-mcp checkout and a GitHub token that can push a policy branch.

[RECORD.md](RECORD.md) has the rerun commands, every run with its criteria, and the rig.
