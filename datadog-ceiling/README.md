# Datadog Standard indexing under a monthly budget

Can Datadog Standard indexing stay at a set monthly number while log volume grows? It did: volume grew up to 2.9 times and Standard stayed at the budget, by Datadog's own usage metric. Flex took the rest, still searchable in Log Explorer.

Events an hour on 2026-10-20 (UTC). The budget allowed 22,351 an hour in Standard.

| Hour | Phase | Standard | Flex | Ingested vs baseline |
|---|---|---:|---:|---:|
| 02:00 | baseline | 22,143 | 0 | 0.99x |
| 03:00 | baseline | 22,576 | 0 | 1.01x |
| 04:00 | budget on | 20,123 | 16,434 | 1.64x |
| 05:00 | budget on | 21,020 | 22,090 | 1.93x |
| 06:00 | budget on | 22,744 | 42,268 | 2.91x |
| 07:00 | budget on | 21,138 | 38,957 | 2.69x |
| 08:00 | budget on | 21,080 | 37,651 | 2.63x |

An hourly run reads Datadog's usage metric and sets a limit per pattern. Lines over the limit go to Flex. The first five events of each pattern and 50 more of each error pattern stay in Standard in every window.

- The 06:00 hour was 393 events over the rate, from the sample and error lines that always stay in Standard.
- A log monitor on an error storm fired, and cleared after the storm ended.
- All 381,856 lines reached Datadog.

## What Flex changes

- Ingestion is billed as before. Flex charges its own lower rate for storage, plus compute for the queries that read it.
- Log monitors run on the lines kept in Standard. Queries on Flex use Flex compute and are slower.

## How it was measured

The OpenTelemetry demo sent its logs to a real Datadog org. Two baseline hours ran with no limits, then the budget was switched on and load was raised.

The table comes from `datadog.estimated_usage.logs.ingested_events`, filtered to `datadog_is_excluded:false` and split by `datadog_index`.

Scope: one run of under eight hours on a demo application, with a budget of $10.89 a month.

## Run it

Recompute the table from the committed files, with no Datadog account:

```
cd datadog-ceiling
python3 rig/analyze.py
```

A full rerun needs Docker, a Datadog org with Flex Logs and about eight hours.

The same measurement, with more context: https://www.log10x.com/blog/cut-datadog-log-bill-per-pattern/

[RECORD.md](RECORD.md) has the rerun steps, every check and each hourly budget file.
