# How long moved lines stay on Elasticsearch's hot tier

How long do over-budget log lines stay on Elasticsearch's hot tier before they reach frozen? Between 30 and about 110 minutes, with ILM rolling the index over every hour.

| Phase | Message bytes an hour sent to hot | Message bytes an hour moved | Share moved |
|---|---:|---:|---:|
| Baseline, last hour | 5,254,073 | 12,768 | 0% |
| Budget on, 4 hours | 2,120,292 to 2,197,761 | 3,066,345 to 3,107,510 | 59% |
| Budget on at 2.5 times the load, 3 hours | 4,050,664 to 4,589,240 | 8,626,759 to 11,471,373 | 65% to 73% |

The 10x engine marks lines over a log statement's byte budget, and they go to an index of their own that ILM moves to frozen. Each index rolled over about 70 minutes after creation and left hot 30 to 40 minutes later.

- All 372,783 non-blank lines sent reached Elasticsearch, and all 159,536 moved records ended on frozen.
- The budget is fixed per statement, so bytes sent to hot still grew with load. [elastic-hot-tier-budget](../elastic-hot-tier-budget/) measures a limit that follows the load.

## How it was measured

A public [OpenTelemetry demo sample](https://github.com/log-10x/config/releases/tag/otel-sample-v1) was replayed for 9 hours into a self-managed Elasticsearch 9.5.5 cluster with one hot and one frozen node. The cluster's own APIs were read every 10 minutes, at ILM's default poll interval.

Elastic Cloud Hosted bills the configured size. Logsdb is measured in [elastic-store-four-ways](../elastic-store-four-ways/).

## Run it

```
cd elastic-hot-tier/rig
python3 make-replay.py <path to otel-sample-200mb.log>
MCP=<log10x-mcp checkout> python3 detach.py ../results/phases.log ./phases.sh
# after the run: bring the two nodes back on the same volumes and score
RIG_DIR=$PWD RIG_DATA=$PWD/../results/data docker compose -p elastic-rig -f compose.yaml up -d es-hot es-frozen
python3 analyze.py
```

A rerun takes 11 hours and needs Docker with about 5 GB of memory free, Node 20, Python 3 and a built log10x-mcp checkout (1.30.77).

[RECORD.md](RECORD.md) has every check, each index's ILM timeline and the hourly readings.
