# SPL Cheat Sheet

SPL is Splunk's Search Processing Language. Each command takes the results of the previous one through the pipe (`|`). This sheet lists what each command is for. Field names depend on your data.

## Searching

| Idea | What it does | Example |
| --- | --- | --- |
| index and sourcetype | Narrow the search to one data set | `index=main sourcetype=cp_log` |
| Field filter | Match events by field value | `user=richards` |
| Wildcard | Match partial values | `file_name="*hefeweizen*"` |
| Search all indexes | Find where an IP appears; slow, so keep the time range short | `index=* 172.16.16.245` |
| tag | Search by CIM tag instead of sourcetype | `tag=authentication` |

## Counting and listing

| Command | What it does | Example |
| --- | --- | --- |
| `stats count by` | Count events per value | `\| stats count by sourcetype` |
| `stats values()` | List every distinct value of a field on one page | `\| stats values(Activity_Details)` |
| `timechart count by` | Count events in time buckets, split by a field | `\| timechart count by employee_first_name` |

## Shaping results

| Command | What it does |
| --- | --- |
| `table` | Show only the fields you choose |
| `sort` | Order by a field (`sort _time` oldest first, `sort -_time` newest first) |
| `dedup` | Remove duplicate values of a field |
| `where` | Filter results with a condition, for example `where City!=""` |
| `head` | Keep only the first N results |

## Combining and enriching

| Command | What it does |
| --- | --- |
| `eval` | Create or change a field |
| `coalesce()` | Take the first non-empty field; used to merge fields with different names from two sources, e.g. `eval src=coalesce(src,SourceIp)` |
| `iplocation` | Add city, region, country, latitude and longitude for an IP field |
| `geostats` | Aggregate by location for a map visualisation |
| `transaction` | Group related events, such as DNS queries by one host |

## Data models

| Idea | What it does |
| --- | --- |
| `tstats` | Fast statistics from accelerated data models, such as `datamodel=Endpoint.Processes` |
| `from datamodel:` | Read a data model's events, such as the Web model for URLs |
| CIM | Common Information Model; data only joins a data model if it follows CIM and has the right tag |

## Tiny reference examples

```
index=dtex sourcetype=dtex_st_activities Activity_Group=FileSystemActivity Source_File_Extension=lockbit
| stats count by Device_Name
```
Counts hosts that show the ransomware file extension.

```
index=main sourcetype="cp_log" user="richards"
| iplocation src
| where City!=""
| table src City Region Country _time
| dedup src
| sort _time
```
Maps a user's login sources over time.

## Habits

- Start with a broad search, then narrow.
- Shorten the time range on big environments.
- Use `stats values()` to see the possible values of an unfamiliar field.
- Research any keyword or code you do not recognise.