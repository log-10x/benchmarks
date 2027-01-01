# Grouping accuracy: log10x and Drain3

How often does a log pattern mix lines from two different logging statements? The 10x engine did so for 0.01% to 0.21% of events, and [Drain3](https://github.com/logpai/Drain3) for 0.05% to 1.78% with its example masking.

| Events grouped with a different statement | OTel demo, 10 hours | OTel demo, 2 hours | ZooKeeper |
|---|---:|---:|---:|
| 10x engine | 0.01% (13) | 0.15% (63) | 0.21% (153) |
| Drain3, example-config masking | 0.05% (83) | 1.78% (734) | 0.75% (555) |
| Drain3, typed-token masking | 0.06% (99) | 1.81% (749) | 0.55% (412) |
| Drain3, factory defaults | 0.15% (239) | 3.34% (1,381) | 1.12% (831) |

A limit or a route set on a mixed pattern acts on every statement inside it. Drain3 joined Grafana's "starting to provision dashboards" with "finished to provision dashboards", for example.

## Where Drain3 does better

A split event sits outside its statement's most frequent pattern, which costs that statement an extra rule. Drain3 with example masking split fewer events on two of the three captures.

| Split events | OTel demo, 10 hours | OTel demo, 2 hours | ZooKeeper |
|---|---:|---:|---:|
| 10x engine | 4.59% | 9.95% | 1.21% |
| Drain3, example-config masking | 3.47% | 10.37% | 0.32% |

Drain3 also produced fewer patterns on those two: 865 against 2,277 on the 10-hour capture, and 58 against 97 on ZooKeeper.

## How it was measured

Every label names the source line an event came from, in `labels/`, so anyone can check one. Log10x wrote them from source code alone, before reading any tool's output. Engine 1.1.142 ran as shipped, against Drain3 0.9.11.

Both demo captures, and 2,000 of the ZooKeeper lines, were also used while the engine was developed.

## Run it

```
python3 intent/bench/summarize.py   # print the result tables from the committed scores
cd intent && ./run.sh                # full rerun
```

A full rerun needs Docker, curl and Python 3 and takes about 55 minutes on an Intel laptop.

[RECORD.md](RECORD.md) has every score table and the Drain3 settings, and [METHOD.md](METHOD.md) explains how each label was made.
