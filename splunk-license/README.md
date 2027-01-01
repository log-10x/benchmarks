# Splunk license volume with and without log10x

How much Splunk license does compact form save? On one public Kubernetes capture, Splunk's license meter counted 63.91% fewer bytes, and every compact event expanded back to its original text in Splunk.

| Reading on Splunk's license meter | Value |
|---|---:|
| Capture sent as is | 214,841,731 bytes |
| Compact events | 74,338,244 bytes |
| Template dictionary | 3,194,224 bytes |
| Compact form in total | 77,532,468 bytes |
| Reduction | 63.91% |
| Lowest container (`ad`) | 57.86% |
| Highest container (`opensearch`) | 69.27% |

The 10x engine stores the text each log statement repeats once, in a dictionary, and sends every event as its values. The 10x app for Splunk expands each event at search time.

The container rows cover events only, without the dictionary. All 157,228 compact events expanded byte-identical through the app's macro.

## How it was measured

[The capture](https://github.com/log-10x/config/releases/tag/otel-sample-v2) is 215 MB of output from 36 Kubernetes containers. Both forms went through the same Universal Forwarder into one Splunk Enterprise 10.4.3 instance on the same license day. The figures come from Splunk's license usage log.

Other data gives other figures. Security sources, disk use and a Splunk Cloud run are in [splunk-security-sources](../splunk-security-sources/).

## Run it

```sh
# from the repository root: recompute the figures from the kept license log lines
python3 splunk-license/report.py --dir splunk-license --data splunk-license/data \
  --results splunk-license/results-2026-10-10 --check

# the full run: a throwaway Splunk container, torn down at the end
splunk-license/run.sh
```

The full run needs Docker and about 10 GB of disk, and takes about two hours.

[RECORD.md](RECORD.md) has every Splunk setting, the encode settings and all the results tables.
