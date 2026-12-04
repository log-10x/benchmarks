# Splunk security sources: the test tables

The license, disk and event results come from the Splunk Enterprise 10.4.3 run described in the [README](README.md). The Splunk Cloud and data model results come from the same Windows Security and FortiGate events on Splunk Cloud Platform 10.7, with a field profile on each Receiver.

## Data and add-ons

| Used | From |
|---|---|
| Windows Security classic, FortiGate traffic and UTM | [Splunk BOTS v1](https://github.com/splunk/botsv1) |
| Windows Security XML | [Splunk attack_data](https://github.com/splunk/attack_data) |
| Kubernetes application log | [OpenTelemetry demo](https://github.com/open-telemetry/opentelemetry-demo), our capture |
| Custom access-control log | our generator |
| Add-ons | [Windows 12.0.0](https://splunkbase.splunk.com/app/742), [FortiGate 1.6.10](https://splunkbase.splunk.com/app/2846), [CIM 8.8.0](https://splunkbase.splunk.com/app/1621) |

## License per sourcetype

| Sourcetype | Raw GB | Compact GB | Saved |
|---|---:|---:|---:|
| WinEventLog | 15.23 | 3.29 | 78.4% |
| XmlWinEventLog | 1.51 | 0.43 | 71.2% |
| fortigate_traffic, fortigate_utm | 4.02 | 2.43 | 39.5% |
| Kubernetes container log | 2.67 | 0.97 | 63.8% |
| Custom access-control log | 6.16 | 2.92 | 52.5% |
| All five | 29.59 | 10.05 | 66.0% |

Compact GB includes the template records, each new template sent once.

## Splunk Cloud

On Splunk Cloud Platform 10.7, the same Windows Security and FortiGate events indexed raw and compact side by side returned identical results on every search compared, with 65% less license.

| Source | Raw MB | Compact MB | Saved |
|---|---:|---:|---:|
| Windows Security, classic | 1,071.6 | 232.9 | 78% |
| Windows Security, XML | 386.8 | 110.4 | 71% |
| FortiGate traffic and UTM | 510.3 | 341.2 | 33% |
| All three, with templates | 1,968.7 | 691.9 | 65% |

The searches compared are in [CHECKS.md](CHECKS.md).

## Disk per index

With fields at search time, every index is smaller than raw. Fields a profile attaches, which data models read, can grow the index while license still goes down.

| Index | Fields | Against raw |
|---|---|---:|
| Windows classic | at search time | 55% smaller |
| Application | at search time | 37% smaller |
| Custom | at search time | 12% smaller |

The figures count all bucket files, with hot buckets rolled. Data model summaries and the template index are extra.

## Data models

With field profiles and each source's add-on, CIM data model searches returned raw's rows with no change to the search, and CIM field coverage per model, the check the CIM Validator app makes, equals raw.

| Data model | Source |
|---|---|
| Authentication | Windows Security |
| Change | Windows Security |
| Endpoint processes, with command lines | Windows Security |
| Network Traffic, with bytes and packets | FortiGate |
| Intrusion Detection | FortiGate IPS |

## Events and fields

Event counts equal raw at every step on every source, and the rebuilt text equals raw on every event compared. Fields equal raw apart from a few the [docs](https://doc.log10x.com/apps/receiver/compact/splunk/#known-limits) list.

## Setup

No compile step runs, because templates come from the events. Each supported source has a ready-made field profile to select on the 10x Receiver, and a switch in the app indexes each event under its original sourcetype.
