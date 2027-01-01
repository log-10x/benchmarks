# Holding back a log flood before it reaches Datadog

When a service starts flooding its logs, is the flood held back before it reaches Datadog? In this test it was: the default limit marked 5,555 Postgres lines for S3, in a service that had no rule of its own.

| Measure | Result |
|---|---|
| Postgres lines held by the default limit | 5,555 |
| First hold by the default limit | 26 s after the first flood line |
| First hold in services with their own rule | within 5 s |
| Lines held by the default limit outside the failure | 0 |
| ERROR lines above the limit that still passed | 48%, with the setting at 50% |
| Latency through the Receiver | median 2.15 s, p99 7.16 s, max 10.3 s |
| Receiver memory, peak | 227.7 MiB of a 512 MiB limit |

The default limit covers every service without a rule. It is twice the largest statement the plan keeps, taken from a 22-minute quiet run, so a noisy quiet run raises it.

Postgres's DETAIL and STATEMENT lines carry no level, so an ERROR that passes arrives without them.

## How it was measured

The OpenTelemetry demo ran under Docker for 75 minutes while a seeded scheduler switched its own failure flags on and off. The 10x Receiver's output was counted locally by route, and nothing was sent to a Datadog account. Memory comes from a replay of the same capture.

## Run it

The run needs Docker Desktop with about 8 GB for the VM, the OpenTelemetry demo cloned at tag 3.1.0 and log10x-mcp 1.30.58 unpacked. [rig/SETUP.md](rig/SETUP.md#reproduce) lists the images to pull and build.

```
cd datadog-containment
DEMO=/path/to/opentelemetry-demo MCP=/path/to/log10x-mcp-1.30.58 rig/go.sh
```

The run stops itself 75 minutes after the scheduler starts.

[RECORD.md](RECORD.md) has the full record, and [results/results.md](results/results.md) has every figure.
