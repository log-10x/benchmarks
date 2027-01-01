# Splunk license searches

These searches read license use on Splunk. Two are the Monitoring Console's own Historic License Usage searches, with its macros expanded.

| Search | What it returns |
|---|---|
| `mc_historic_no_split.spl` | License use per day, from the daily rollup |
| `mc_historic_by_index.spl` | License use per day and index, from the `Usage` records |
| `usage_by_index_sourcetype.spl` | License use per index and sourcetype. Its total matches the rollup to the byte. |
| `rollover_by_index.spl` | Nothing, because the rollup has no index field |

The daily rollup, `type="RolloverSummary"`, holds one total per license pool. Any split by index, source, host or sourcetype reads the `type="Usage"` records instead.

Fill in `HOSTNAME` and `POOL` before running the two Monitoring Console searches.
