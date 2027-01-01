# Splunk license on security and application sources

How much Splunk license does compact form save on security logs? Over 70 million public events from five sources, it used 66.0% less. Every event compared read back with the same text.

| Sourcetype | Raw GB | Compact GB | Saved |
|---|---:|---:|---:|
| WinEventLog | 15.23 | 3.29 | 78.4% |
| XmlWinEventLog | 1.51 | 0.43 | 71.2% |
| fortigate_traffic, fortigate_utm | 4.02 | 2.43 | 39.5% |
| Kubernetes container log | 2.67 | 0.97 | 63.8% |
| Custom access-control log | 6.16 | 2.92 | 52.5% |
| All five | 29.59 | 10.05 | 66.0% |

Compact GB includes the template records, each new template sent once.

- On Splunk Cloud Platform 10.7, every search compared on Windows Security and FortiGate returned identical results, with 65% less license.
- CIM data model searches on Windows Security and FortiGate returned the same rows as the raw index, with no change to the search.
- On disk, the classic Windows, application and custom indexes were 55%, 37% and 12% smaller.

The 10x Receiver sends the text each log statement repeats to Splunk once, and each event as its values. The Log10x app for Splunk rebuilds the original text at search time.

## How it was measured

A heavy forwarder sent one copy of each event to a raw indexer and one through the 10x Receiver to a compact indexer, on Splunk Enterprise 10.4.3. License is each indexer's own usage log, over three replayed days.

- The Windows XML set repeats a few thousand events, which raises its saving.
- The disk figures are with fields at search time.
- Field profiles for data models add indexed fields, so those indexes can use more disk while license still goes down.

## Check it yourself

[CHECKS.md](CHECKS.md) has 19 searches to run on a raw and a compact copy of the same events, with the results to expect.

[RECORD.md](RECORD.md) has the data sources and add-ons, the Splunk Cloud result, disk per index and the data models compared.
