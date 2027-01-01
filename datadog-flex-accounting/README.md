# What moving logs to Datadog Flex saves at list price

Does moving logs to Datadog Flex save money? At this small demo's volume, it saves $3.40 to $6.04 a month against 30-day Standard indexing and costs $0.49 to $0.86 more than 15-day.

| Target | Events moved in 10 hours | Share of bytes moved | Net per month vs 15-day | Net per month vs 30-day |
|---:|---:|---:|---:|---:|
| 30% | 67,505 | 39.9% | -$0.49 | +$3.40 |
| 50% | 90,555 | 56.1% | -$0.66 | +$4.56 |
| 70% | 119,833 | 71.2% | -$0.86 | +$6.04 |

Net is the indexing avoided, less what Flex Starter adds at its 3-month minimum. At 6 months of retention, Flex Starter costs more than it saves against either.

Standard indexing lists at $1.70 per million events for 15-day retention and $2.50 for 30-day. A moved event costs at least $1.80 per million on Flex Starter. Ingestion is billed as before.

## Compared with Datadog index filters

- At 30%, one Datadog index filter moves every event the plan moves and 18,281 more.
- None of the events the plan moved was an error or a warning.
- Filters without a status clause move 3,953 to 3,955 errors and warnings to Flex, where Datadog runs no log monitors.

## How it was measured

The 10x engine replayed the public [otel-sample-v1](https://github.com/log-10x/config/releases/tag/otel-sample-v1) capture, 157,228 events over 10 hours, under a plan for each target. The dollars are event counts at Datadog's annual list prices, read on 2026-10-13 and scaled to a 720-hour month.

Above 2 billion events a month, Datadog quotes Flex compute on request.

## Run it

```
# from the repository root: recompute every figure from the committed counts and prices
python3 datadog-flex-accounting/report.py --check

# full rerun
cd datadog-flex-accounting && ./run.sh
```

The full rerun takes under ten minutes and needs Docker, Node 18 or later, about 1 GB of disk and no Datadog account.

[RECORD.md](RECORD.md) has every rate, the plans, the filter comparison and the counting conditions.
