# Compact form on 14 public LogHub datasets

How much smaller do public log datasets get in compact form? 44.7% over 14 full LogHub datasets, from 58.4% on Hadoop to 4.7% on HealthApp.

| Dataset | Events | Input bytes | Compact bytes | Reduction |
|---|---:|---:|---:|---:|
| Hadoop | 186,697 | 48,595,595 | 20,212,363 | 58.4% |
| Spark | 32,952,127 | 2,941,224,304 | 1,248,606,093 | 57.5% |
| Apache | 52,004 | 5,135,876 | 2,295,929 | 55.3% |
| OpenStack | 207,820 | 61,442,082 | 42,663,820 | 30.6% |
| HDFS | 11,175,629 | 1,577,982,906 | 1,118,008,927 | 29.1% |
| Android | 1,555,005 | 192,270,829 | 153,830,847 | 20% |
| HealthApp | 204,648 | 23,529,930 | 22,432,794 | 4.7% |
| All 14 | 52,276,250 | 5,732,535,052 | 3,167,463,894 | 44.7% |

All 14 rows are in [results/results.md](results/results.md).

The 10x engine stores each line's repeated text once as a template, and ships each line as that template's hash plus its values. Logs with more repeated message text shrink more. HealthApp and Android are mobile logs whose lines are mostly values.

Reduction counts the events and their template dictionary, before any gzip or ZSTD. It applies to platforms that bill by ingested bytes. A self-managed store also compresses what it holds, so the reduction does not carry to disk as-is.

## How it was measured

The datasets are the full files from LogHub's [Zenodo record](https://zenodo.org/records/3227177), each run once through the engine with the default symbol library that ships in the image. The 44.7% is weighted by input bytes.

Thunderbird and Windows, the two largest LogHub sets, are not in the 44.7%. [drain3-vs-log10x](../drain3-vs-log10x/) compares the engine with Drain3 on LogHub samples.

## Run it

```
cd loghub-compaction
python3 report.py --check   # recompute every figure from results/ (no Docker)
./run.sh                    # all 14 datasets, then the report and its check
./run.sh Apache Linux       # some datasets
```

A full run needs Docker, Python 3 and about 5 GB of free disk at the peak (Spark). The script downloads the archives from Zenodo.

The same measurement, with more context: https://www.log10x.com/blog/log-compaction-measured/

[RECORD.md](RECORD.md) has every dataset's figures and the full method.
