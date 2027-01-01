# Pattern names across engine releases

Do pattern names survive an engine upgrade? Across three releases, 1.1.140 to 1.1.142, none of the 198,801 events measured changed its name or hash.

| Capture | Releases | Events | Events changed | Patterns renamed |
|---|---|---:|---:|---:|
| OTel demo, 2 hours | 1.1.140 to 1.1.141 | 41,573 | 0 | 0 of 582 |
| OTel demo, 2 hours | 1.1.141 to 1.1.142 | 41,573 | 0 | 0 of 582 |
| OTel demo, 10 hours | 1.1.140 to 1.1.141 | 157,228 | 0 | 0 of 2,687 |
| OTel demo, 10 hours | 1.1.141 to 1.1.142 | 157,228 | 0 | 0 of 2,687 |

A per-pattern budget, a routing rule or a cost report keys on the pattern name or its hash, so a stable name keeps those rules working after an upgrade.

Names come from library words, so changing the library can rename patterns. All three releases carried the same symbol library, so the test isolates the engine.

## How it was measured

Each release read the same two public captures from a file, [otel-sample-v1](https://github.com/log-10x/config/releases/tag/otel-sample-v1) and [intent-data-v1](https://github.com/log-10x/benchmarks/releases/tag/intent-data-v1). A script compared the results event by event.

Scope: two captures of one application, the OpenTelemetry demo, with one library.

## Run it

```
cd naming-stability
python3 bench/compare.py --render | diff - results/results.md   # check the table against compare.json
NS_PRUNE=1 ./run.sh                                             # full rerun: downloads both captures, pulls the three images
```

The check needs only Python. The full rerun needs Docker, curl and Python 3, and took one to three minutes per release on an Intel macOS laptop, plus the image pulls.

[RECORD.md](RECORD.md) has each release's changes, the full method and the files.
