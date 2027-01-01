# Elasticsearch storage: logsdb, pattern_text and compact events

Which option stores logs in the least space on Elasticsearch? Logsdb with `pattern_text` did, at 34.7% of a raw index. Compact events on logsdb took 44.1% to 53.3%.

| Index | Index mode | Store | Share of raw | Share of logsdb |
|---|---|---:|---:|---:|
| Raw | standard | 20,107,900 B | 100% | 167.6% |
| Logsdb | logsdb | 12,000,374 B | 59.7% | 100% |
| Logsdb, pattern_text | logsdb, sorted on template id | 6,974,760 B | 34.7% | 58.1% |
| Compact | standard | 14,905,394 B | 74.1% | 124.2% |
| Compact on logsdb | logsdb | 10,720,088 B | 53.3% | 89.3% |
| Compact on logsdb, sorted | logsdb, sorted on template id | 8,874,049 B | 44.1% | 73.9% |

The 10x engine stores each repeated format string once and ships each event as a reference to it plus the values that change. Every compact figure includes the template index.

- Compact events on logsdb took less space than logsdb alone. Use logsdb mode with them: in standard mode they took 24.2% more.
- The sort needs `index.sort.field`, as in Elastic's "Custom sorting" example.
- `pattern_text` ran with Elastic's paid features on. The free basic license turns its templating off.
- The plugin that expands compact events at search time is built for Elasticsearch 8.17.0.

## How it was measured

A public [OpenTelemetry demo capture](https://github.com/log-10x/config/releases/tag/otel-sample-v1) of 197,430 JSON lines was indexed six ways. The compact form decoded to the sample byte for byte. Each figure is the primary store after a force merge to one segment, averaged over two repetitions.

Scope: disk use on one self-managed Elasticsearch 9.5.5 node.

## Run it

```
cd elastic-store-four-ways
./run.sh report   # re-render results/results.md from the committed results/
./run.sh          # full run: encode, decode check, six variants twice, report
```

The report needs Python 3. A full run also needs Docker, curl, about 2 GB of memory and 3 GB of free disk, and takes about 10 minutes.

[RECORD.md](RECORD.md) has the full record, with each repetition and the license probe.
