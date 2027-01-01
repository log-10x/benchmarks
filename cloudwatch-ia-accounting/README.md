# Cutting a CloudWatch Logs bill with Infrequent Access

How much has to move to CloudWatch Infrequent Access to cut the bill 30%? In this demo capture, 69.7% of the bytes, because Infrequent Access ingests at half the Standard price.

| Target | Bill share the plan states | GB to Infrequent Access | GB to S3 | Share of bytes moved |
|---:|---:|---:|---:|---:|
| 30% | 30.4% | 0.150 | 0.000 | 69.7% |
| 50% | 56.9% | 0.067 | 0.099 | 77.4% |
| 70% | 70.6% | 0.002 | 0.165 | 77.7% |

Ingestion in us-east-1 lists at $0.50 a GB for Standard and $0.25 for Infrequent Access. An event offloaded to S3 pays no CloudWatch ingestion.

- A log group's class is fixed at creation, so moved events go to a second log group.
- Infrequent Access has no metric filters, subscription filters, Live Tail or Anomaly Detection, so check what reads a log group before moving it.
- The 30% plan moved no errors or warnings. The 50% and 70% plans sent 53 and 51 errors to S3.

## How it was measured

The 10x engine replayed a ten-hour, 0.215 GB capture from one OpenTelemetry demo cluster under a plan for each target. Bytes are the size of the event message, which CloudWatch bills.

Dollars are AWS list prices for us-east-1, read on 2026-10-11, applied to the engine's byte counts.

## Run it

```
cd cloudwatch-ia-accounting
python3 report.py --check   # recompute every figure from the committed counts
./run.sh                    # the full run: plan, replay, count, report
```

The check needs only Python 3. The full run needs Docker, Node 18 or later and about 1 GB of disk, takes under ten minutes and needs no AWS account.

[RECORD.md](RECORD.md) has each plan's actions by container, a month at this volume, and every feature Infrequent Access lacks.
