# Splunk license on security and application sources

What do Splunk license, disk and searches look like when Windows Security, FortiGate and three other sources are indexed in compact form? Over three replayed days on Splunk Enterprise, the same 70 million public events used 66.0% less license in compact form, template records counted. Event counts equal raw at every step on every source, and on these sources every compared event read back with the same text.

The 10x Receiver sends the text each log statement repeats to Splunk once, as a template record, and each event as its values. The Log10x app for Splunk rebuilds the original text at search time. For data models, a field profile on the Receiver attaches the fields a source's add-on reads to each compact event as indexed fields.

## License per sourcetype

| Sourcetype | Raw GB | Compact GB | Saved |
|---|---:|---:|---:|
| WinEventLog | 15.23 | 3.29 | 78.4% |
| XmlWinEventLog | 1.51 | 0.43 | 71.2% |
| fortigate_traffic, fortigate_utm | 4.02 | 2.43 | 39.5% |
| Kubernetes container log | 2.67 | 0.97 | 63.8% |
| Custom access-control log | 6.16 | 2.92 | 52.5% |
| All five | 29.59 | 10.05 | 66.0% |

Compact GB includes the template records, each new template sent once. Classic Windows Security saved the most and FortiGate the least.

- On Splunk Cloud Platform 10.7, the same Windows Security and FortiGate events indexed raw and compact side by side returned identical results on every search compared, with 65% less license.
- With fields at search time, the classic Windows, application and custom indexes were 55%, 37% and 12% smaller on disk than raw.
- With field profiles, CIM data model searches on Windows Security and FortiGate returned raw's rows with no change to the search.

## How it was measured

Splunk Enterprise 10.4.3 ran with CIM and the Windows and FortiGate add-ons: a Universal Forwarder, a heavy forwarder, a raw indexer, a compact indexer and a search head. The heavy forwarder parsed each event once and sent one copy to the raw indexer and one through Fluent Bit and the 10x Receiver to the compact indexer. The data is 70 million public events, about 10 GB a day for three days, replayed in hours. License is each indexer's own license usage log, summed over the replay.

## Limits

- The 66.0% belongs to these five sources. The Windows XML set is a few thousand events repeated, which favors compaction.
- Fields a profile attaches for data models are indexed, so those indexes can grow on disk while license still goes down.
- Detections ran as searches. Enterprise Security was not part of the test.

## Check it yourself

[CHECKS.md](CHECKS.md) has 19 searches in four groups, each written for a raw and a compact copy of the same Windows Security or FortiGate events, with what both copies return. They cover event counts, the CIM data models, field searches, the original text and the add-on's fields.

[RECORD.md](RECORD.md) has the data sources and add-ons, the Splunk Cloud result, disk per index, the data models compared and what setup takes.
