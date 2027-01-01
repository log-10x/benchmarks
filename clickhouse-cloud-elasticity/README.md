# ClickHouse Cloud compute with fewer rows

Does writing fewer rows lower a ClickHouse Cloud bill? Only when the service steps down a size. With 65.3% of the rows, billed compute fell to 0.749 of the full feed's rate from a 4-unit start, and stayed the same from a 3-unit start.

| Pair | Full feed's size set by | Units, full feed to kept rows | Billed $ per 15 min | Hours from cut to step down |
|---|---|---:|---:|---:|
| 1 | the autoscaler | 4.0 to 2.997 | 0.298 to 0.224 | 4.33 |
| 2 | the autoscaler, after pair 1 | 3.0 to 3.0 | 0.224 to 0.224 | no step in 10.25 |
| 3 | a 16 GiB minimum | 4.0 to 3.0 | 0.298 to 0.224 | 4.21 |
| 4 | a 16 GiB minimum | 4.0 to 3.0 | 0.298 to 0.224 | 2.91 |

The autoscaler acts below 37.5% CPU. The kept rows took the 4-unit service under that line, and the 3-unit service stayed above it.

Until the step down, both feeds paid for 4 units. A service already at its minimum size saves nothing.

## How it was measured

One service with 2 replicas in AWS us-east-1 took the full feed at 70,000 rows a second, then the rows the 10x engine kept, at 45,716. Seven queries a minute ran throughout. Billed compute comes from ClickHouse Cloud's usageCost API.

Scope: one service shape in one region, with a fixed query load. Both feeds were inserted from staged tables.

## Run it

Recompute the ratios from the committed logs:

```
cd clickhouse-cloud-elasticity
python3 cloud/arms_report.py --raw results/raw --lag-min 30
```

A full rerun needs a ClickHouse Cloud API key, Docker and a `clickhouse` client. This run spent $42.61 of credit.

[RECORD.md](RECORD.md) has the rerun steps, and [RESULT.md](RESULT.md) has every figure with its source.
