# Check searches, raw and compact

Each search runs on two indexes that hold the same Windows Security or FortiGate events, one raw and one compact, over the same time range. Replace `<raw index>` and `<compact index>` with the two index names. The compact search is the raw one with the compact index and, in the last two groups, the `tx` macro after the index.

Most searches end in `| tojson ... | stats count as rows sum(h) as fingerprint`, which turns the result table into one number so the two copies are easy to compare. Remove that part to see the rows.

## Event counts and CIM data models

Event counts, and tstats over the Authentication, Change, Endpoint, Network Traffic and Intrusion Detection models, and how many events carry each CIM field. No change to the search.

### Same event counts in both copies, any source

The two copies contain the same events.

On both copies:

```spl
| tstats count where index=<raw index> OR index=<compact index> by index sourcetype
```

Raw and compact return the same count for each sourcetype in both indexes.

### Authentication data model, Windows

Authentication detections built on tstats read this model. The search has no macro in it.

On the raw copy:

```spl
| tstats fillnull_value="(n)" count from datamodel=Authentication where index=<raw index> by Authentication.action Authentication.app Authentication.user Authentication.src Authentication.dest Authentication.signature_id | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

On the compact copy:

```spl
| tstats fillnull_value="(n)" count from datamodel=Authentication where index=<compact index> by Authentication.action Authentication.app Authentication.user Authentication.src Authentication.dest Authentication.signature_id | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

Raw and compact return the same rows and the same fingerprint.

### Change data model, Windows

Account and object changes, as change-tracking detections read them.

On the raw copy:

```spl
| tstats fillnull_value="(n)" count from datamodel=Change where index=<raw index> by All_Changes.action All_Changes.change_type All_Changes.object_category All_Changes.user All_Changes.dest | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

On the compact copy:

```spl
| tstats fillnull_value="(n)" count from datamodel=Change where index=<compact index> by All_Changes.action All_Changes.change_type All_Changes.object_category All_Changes.user All_Changes.dest | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

Raw and compact return the same rows and the same fingerprint.

### Endpoint.Processes data model, with command lines, Windows

Process starts with their command lines and paths, as process-based detections read them.

On the raw copy:

```spl
| tstats fillnull_value="(n)" count from datamodel=Endpoint.Processes where index=<raw index> by Processes.dest Processes.user Processes.process Processes.parent_process Processes.process_path | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

On the compact copy:

```spl
| tstats fillnull_value="(n)" count from datamodel=Endpoint.Processes where index=<compact index> by Processes.dest Processes.user Processes.process Processes.parent_process Processes.process_path | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

Raw and compact return the same rows and the same fingerprint.

### Network_Traffic data model, with bytes and packets, FortiGate

Firewall traffic by action, source and port, destination and port, transport, application and rule, with byte and packet sums.

On the raw copy:

```spl
| tstats fillnull_value="(n)" count sum(All_Traffic.bytes) as bytes sum(All_Traffic.packets) as packets from datamodel=Network_Traffic where index=<raw index> by All_Traffic.action All_Traffic.src All_Traffic.src_port All_Traffic.dest All_Traffic.dest_port All_Traffic.transport All_Traffic.app All_Traffic.rule | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

On the compact copy:

```spl
| tstats fillnull_value="(n)" count sum(All_Traffic.bytes) as bytes sum(All_Traffic.packets) as packets from datamodel=Network_Traffic where index=<compact index> by All_Traffic.action All_Traffic.src All_Traffic.src_port All_Traffic.dest All_Traffic.dest_port All_Traffic.transport All_Traffic.app All_Traffic.rule | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

Raw and compact return the same rows and the same fingerprint.

### Intrusion_Detection data model, FortiGate IPS

IPS attacks by signature, severity, source and destination.

On the raw copy:

```spl
| tstats fillnull_value="(n)" count from datamodel=Intrusion_Detection where index=<raw index> by IDS_Attacks.signature IDS_Attacks.severity IDS_Attacks.src IDS_Attacks.dest | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

On the compact copy:

```spl
| tstats fillnull_value="(n)" count from datamodel=Intrusion_Detection where index=<compact index> by IDS_Attacks.signature IDS_Attacks.severity IDS_Attacks.src IDS_Attacks.dest | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

Raw and compact return the same rows and the same fingerprint.

### CIM field coverage, Windows

For each data model, the number of events that carry each CIM field. This is the check the CIM Validator app makes.

On the raw copy:

```spl
| tstats count count(Authentication.action) as action count(Authentication.app) as app count(Authentication.src) as src count(Authentication.src_user) as src_user count(Authentication.user) as user count(Authentication.dest) as dest count(Authentication.signature) as signature count(Authentication.signature_id) as signature_id count(Authentication.authentication_method) as authentication_method from datamodel=Authentication where index=<raw index> | eval model="Authentication" | append [| tstats count count(All_Changes.action) as action count(All_Changes.change_type) as change_type count(All_Changes.object) as object count(All_Changes.object_category) as object_category count(All_Changes.object_attrs) as object_attrs count(All_Changes.status) as status count(All_Changes.user) as user count(All_Changes.dest) as dest count(All_Changes.src) as src count(All_Changes.result) as result from datamodel=Change where index=<raw index> | eval model="Change"] | append [| tstats count count(Processes.process) as process count(Processes.process_name) as process_name count(Processes.process_id) as process_id count(Processes.process_path) as process_path count(Processes.parent_process) as parent_process count(Processes.parent_process_name) as parent_process_name count(Processes.parent_process_id) as parent_process_id count(Processes.user) as user count(Processes.dest) as dest count(Processes.process_exec) as process_exec from datamodel=Endpoint.Processes where index=<raw index> | eval model="Endpoint.Processes"] | table model count * | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

On the compact copy:

```spl
| tstats count count(Authentication.action) as action count(Authentication.app) as app count(Authentication.src) as src count(Authentication.src_user) as src_user count(Authentication.user) as user count(Authentication.dest) as dest count(Authentication.signature) as signature count(Authentication.signature_id) as signature_id count(Authentication.authentication_method) as authentication_method from datamodel=Authentication where index=<compact index> | eval model="Authentication" | append [| tstats count count(All_Changes.action) as action count(All_Changes.change_type) as change_type count(All_Changes.object) as object count(All_Changes.object_category) as object_category count(All_Changes.object_attrs) as object_attrs count(All_Changes.status) as status count(All_Changes.user) as user count(All_Changes.dest) as dest count(All_Changes.src) as src count(All_Changes.result) as result from datamodel=Change where index=<compact index> | eval model="Change"] | append [| tstats count count(Processes.process) as process count(Processes.process_name) as process_name count(Processes.process_id) as process_id count(Processes.process_path) as process_path count(Processes.parent_process) as parent_process count(Processes.parent_process_name) as parent_process_name count(Processes.parent_process_id) as parent_process_id count(Processes.user) as user count(Processes.dest) as dest count(Processes.process_exec) as process_exec from datamodel=Endpoint.Processes where index=<compact index> | eval model="Endpoint.Processes"] | table model count * | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

Raw and compact return the same rows and the same fingerprint.

### CIM field coverage, FortiGate

Network_Traffic, Intrusion_Detection and Malware, field by field.

On the raw copy:

```spl
| tstats count count(All_Traffic.action) as action count(All_Traffic.app) as app count(All_Traffic.src) as src count(All_Traffic.src_port) as src_port count(All_Traffic.dest) as dest count(All_Traffic.dest_port) as dest_port count(All_Traffic.transport) as transport count(All_Traffic.protocol) as protocol count(All_Traffic.bytes) as bytes count(All_Traffic.bytes_in) as bytes_in count(All_Traffic.bytes_out) as bytes_out count(All_Traffic.packets) as packets count(All_Traffic.rule) as rule count(All_Traffic.user) as user count(All_Traffic.vendor_product) as vendor_product from datamodel=Network_Traffic where index=<raw index> | eval model="Network_Traffic" | append [| tstats count count(IDS_Attacks.signature) as signature count(IDS_Attacks.signature_id) as signature_id count(IDS_Attacks.severity) as severity count(IDS_Attacks.category) as category count(IDS_Attacks.src) as src count(IDS_Attacks.dest) as dest count(IDS_Attacks.dest_port) as dest_port count(IDS_Attacks.action) as action count(IDS_Attacks.transport) as transport count(IDS_Attacks.vendor_product) as vendor_product from datamodel=Intrusion_Detection where index=<raw index> | eval model="Intrusion_Detection"] | append [| tstats count count(Malware_Attacks.signature) as signature count(Malware_Attacks.file_name) as file_name count(Malware_Attacks.action) as action count(Malware_Attacks.src) as src count(Malware_Attacks.dest) as dest count(Malware_Attacks.user) as user count(Malware_Attacks.category) as category count(Malware_Attacks.vendor_product) as vendor_product from datamodel=Malware where index=<raw index> | eval model="Malware"] | table model count * | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

On the compact copy:

```spl
| tstats count count(All_Traffic.action) as action count(All_Traffic.app) as app count(All_Traffic.src) as src count(All_Traffic.src_port) as src_port count(All_Traffic.dest) as dest count(All_Traffic.dest_port) as dest_port count(All_Traffic.transport) as transport count(All_Traffic.protocol) as protocol count(All_Traffic.bytes) as bytes count(All_Traffic.bytes_in) as bytes_in count(All_Traffic.bytes_out) as bytes_out count(All_Traffic.packets) as packets count(All_Traffic.rule) as rule count(All_Traffic.user) as user count(All_Traffic.vendor_product) as vendor_product from datamodel=Network_Traffic where index=<compact index> | eval model="Network_Traffic" | append [| tstats count count(IDS_Attacks.signature) as signature count(IDS_Attacks.signature_id) as signature_id count(IDS_Attacks.severity) as severity count(IDS_Attacks.category) as category count(IDS_Attacks.src) as src count(IDS_Attacks.dest) as dest count(IDS_Attacks.dest_port) as dest_port count(IDS_Attacks.action) as action count(IDS_Attacks.transport) as transport count(IDS_Attacks.vendor_product) as vendor_product from datamodel=Intrusion_Detection where index=<compact index> | eval model="Intrusion_Detection"] | append [| tstats count count(Malware_Attacks.signature) as signature count(Malware_Attacks.file_name) as file_name count(Malware_Attacks.action) as action count(Malware_Attacks.src) as src count(Malware_Attacks.dest) as dest count(Malware_Attacks.user) as user count(Malware_Attacks.category) as category count(Malware_Attacks.vendor_product) as vendor_product from datamodel=Malware where index=<compact index> | eval model="Malware"] | table model count * | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

Raw and compact return the same rows and the same fingerprint.

### Timeline, minute by minute, any source

Every minute of the time range has the same event count.

On the raw copy:

```spl
| tstats count where index=<raw index> by _time span=1m | eval t=_time | fields - _time | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

On the compact copy:

```spl
| tstats count where index=<compact index> by _time span=1m | eval t=_time | fields - _time | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

Raw and compact return the same rows and the same fingerprint.

## Field searches

Field searches written the usual way: failed logons by source and user, a threat list of IP addresses. No change to the search.

### Failed logons by source and user, Windows

A brute-force style search on fields, written the usual way.

On the raw copy:

```spl
index=<raw index> EventCode=4625 | fillnull value="(n)" src user | stats count by src user | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

On the compact copy:

```spl
index=<compact index> EventCode=4625 | fillnull value="(n)" src user | stats count by src user | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

Raw and compact return the same rows and the same fingerprint.

### A threat list as a subsearch, FortiGate

A list of 50 IP addresses fed from a subsearch, as a threat-list lookup works.

On the raw copy:

```spl
index=<raw index> [search index=<raw index> sourcetype=fortigate_traffic action=blocked | stats count by dest_ip | sort - count dest_ip | head 50 | fields dest_ip] | stats count by src_ip dest_ip | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

On the compact copy:

```spl
index=<compact index> [search index=<compact index> sourcetype=fortigate_traffic action=blocked | stats count by dest_ip | sort - count dest_ip | head 50 | fields dest_ip] | stats count by src_ip dest_ip | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

Raw and compact return the same rows and the same fingerprint.

## Original event text

The text of each event, character for character, and searches for words in it. Add `tx` after the index. This search macro from the Log10x app rebuilds each event's original text.

### One event, by eye, any source

Without the macro a compact event shows its stored form, `~hash,values`, and `tx` returns the original.

On the raw copy:

```spl
index=<raw index> | sort 1 - _time _raw | table _time _raw
```

On the compact copy:

```spl
index=<compact index> `tx` | sort 1 - _time _raw | table _time _raw
```

Raw and compact return the same event, with the same time and text.

### Every event, text and time, any source

Time, host, source and the full text of every event in the time range.

On the raw copy:

```spl
index=<raw index> | eval h=tonumber(substr(md5(_time."|".host."|".source."|"._raw),1,7),16) | stats count sum(h) as fingerprint
```

On the compact copy:

```spl
index=<compact index> `tx` | eval h=tonumber(substr(md5(_time."|".host."|".source."|"._raw),1,7),16) | stats count sum(h) as fingerprint
```

Raw and compact return the same count and the same fingerprint.

### A word search, Windows

A word that lives in the event text, counted on both copies.

On the raw copy:

```spl
index=<raw index> "Administrator" | stats count
```

On the compact copy:

```spl
index=<compact index> `tx` "Administrator" | stats count
```

Raw and compact return the same count.

## The add-on's fields

The fields, event types and tags the Windows and FortiGate add-ons extract at search time, up to every field of every event. Add `tx` after the index. The macro rebuilds each event and applies the add-on's search-time fields, event types and tags.

### Every field of every event, Windows or FortiGate

Each event becomes one hash of all its fields and values. The index name and the Splunk-made fields `punct`, `linecount` and `date_*` are left out, because they differ by design.

On the raw copy:

```spl
index=<raw index> | fields - index tenx_* punct linecount date_* | foreach * [eval kv=mvappend(kv,"<<FIELD>>=".mvjoin(mvsort('<<FIELD>>'),"|"))] | eval h=tonumber(substr(md5(mvjoin(mvsort(kv),";")),1,7),16) | stats count as events sum(h) as fingerprint
```

On the compact copy:

```spl
index=<compact index> `tx` | fields - index tenx_* punct linecount date_* | foreach * [eval kv=mvappend(kv,"<<FIELD>>=".mvjoin(mvsort('<<FIELD>>'),"|"))] | eval h=tonumber(substr(md5(mvjoin(mvsort(kv),";")),1,7),16) | stats count as events sum(h) as fingerprint
```

Raw and compact return the same event count and the same fingerprint.

### Command lines through the add-on, Windows

`tx` applies the add-on's search-time fields, here the process fields of event 4688.

On the raw copy:

```spl
index=<raw index> EventCode=4688 | fillnull value="(n)" process process_name parent_process_name | stats count by process process_name parent_process_name | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

On the compact copy:

```spl
index=<compact index> `tx` EventCode=4688 | fillnull value="(n)" process process_name parent_process_name | stats count by process process_name parent_process_name | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

Raw and compact return the same rows and the same fingerprint.

### Failure reasons of failed logons, Windows

`FailureReason` exists only after the add-on reads the event text, so the compact search needs `tx`.

On the raw copy:

```spl
index=<raw index> EventCode=4625 | fillnull value="(n)" FailureReason TargetUserName | stats count by FailureReason TargetUserName | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

On the compact copy:

```spl
index=<compact index> `tx` EventCode=4625 | fillnull value="(n)" FailureReason TargetUserName | stats count by FailureReason TargetUserName | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

Raw and compact return the same rows and the same fingerprint.

### Event types and tags on every event, Windows or FortiGate

The set of event types and tags on each event.

On the raw copy:

```spl
index=<raw index> | eval et=mvjoin(mvsort(eventtype),"|"), tg=mvjoin(mvsort(tag),"|") | fillnull value="(n)" et tg | stats count by et tg | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

On the compact copy:

```spl
index=<compact index> `tx` | eval et=mvjoin(mvsort(eventtype),"|"), tg=mvjoin(mvsort(tag),"|") | fillnull value="(n)" et tg | stats count by et tg | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

Raw and compact return the same rows and the same fingerprint.

### IPS attack names, FortiGate

FortiGate IPS attack names, counted by signature.

On the raw copy:

```spl
index=<raw index> sourcetype=fortigate_utm subtype=ips | fillnull value="(n)" signature | stats count by signature | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

On the compact copy:

```spl
index=<compact index> `tx` sourcetype=fortigate_utm subtype=ips | fillnull value="(n)" signature | stats count by signature | tojson default_type=str fill_null=true | eval h=tonumber(substr(md5(_raw),1,7),16) | stats count as rows sum(h) as fingerprint
```

Raw and compact return the same rows and the same fingerprint.
