# Same pattern name on two machines: log10x and Drain3

Do two machines give the same log line the same pattern name? Two 10x engines agreed on 299,997 of 300,000 lines. Two Drain3 copies agreed on 60.22% of the lines whose shape occurs 2 to 10 times, and on 99.49% of all lines.

Share of probe lines both copies named the same, mean of 10 trials:

| Shape occurs in stream | Probes per trial | Drain3 template | Drain3 cluster_id | Engine pattern hash |
|---|---:|---:|---:|---:|
| once | 136 | 0.9859 | 0.0007 | 1.0000 |
| 2 to 10 times | 204 | 0.6022 | 0.0005 | 1.0000 |
| 11 to 100 times | 589 | 0.9118 | 0.0051 | 1.0000 |
| 101 to 1,000 times | 916 | 0.9788 | 0.0070 | 1.0000 |
| over 1,000 times | 28,152 | 1.0000 | 0.0646 | 1.0000 |
| all probes | 30,000 | 0.9949 | 0.0609 | 1.0000 |

Drain compares each new line against the text it stored for that group and blanks out every spot where they differ, so each copy's text depends on the lines it saw. Drain3 can also rewrite a stored template without reporting a change.

The engine's names come from a symbol library built from source code or from the shipped binaries and images, before the first log line arrives.

[drain3-vs-log10x](../drain3-vs-log10x/) measures the same question when lines arrive in a different order.

## How it was measured

A public [197,430-line capture](https://github.com/log-10x/config/releases/tag/otel-sample-v1) was shuffled and split in half, one half per copy. Then both copies named the same 30,000 lines, in each of 10 trials. Drain3 0.9.11 ran its strongest tested configuration against engine 1.1.142.

## Run it

```
cd pattern-identity
./run.sh                 # full run, writes every artifact under results/
PIB_QUICK=1 ./run.sh     # identity experiment at 60,000 lines and 3 trials
```

The script needs Python 3.13 and downloads the sample. The Drain3 split takes about 19 minutes, and the engine split takes about 35 and needs Docker.

The same measurement, with more context: https://www.log10x.com/blog/drain-pattern-groups-change/

[RECORD.md](RECORD.md) has every experiment, with the conditions set before the run and how each came out.
