mc-logalizer parses logs to a YAML database to eliminate reparsing effort and also handle [various problems](Problems-and-Solutions) that appear when trying to interpret logs.

This page references layer 3 of the [layer model](Layer-Model).
The parse file format is documented in [File Format](File-Format).

## Iterative Parsing
To save time on analyzing the logs, iterative parsing is used to only parse each log (except the latest.log) once and save the relevant data in YAML.
It works based on the following assumptions:

  - there is a parsed pendant of every previous log file (#3)
  - oldest log files are read first
  - the oldest log file was created by starting the server, not by *midnight wrapping*
  - there should be a stop event for each start event (excluding the first), so if there is a start event without a stop event, the server likely has crashed and we need to handle *incomplete logs*

This leads to the following meta-parsing process:

1. The get data-call references a specific time. Determine whether the time slice is existent (log) and present in the database (YAML) or not.
2. If it is present, skip to 3. If not, parse (layer 4) (all earlier logs if not parsed and) the log referred to.
3. Read requested data from log and return

![parsing flowchart](http://i.imgur.com/PCUDv2H.png)
<!-- generated with http://adrai.github.io/flowchart.js/
code:

st=>start: parsing call for specific time
return=>end: return data
nodata=>end: no data!
parse=>operation: parse current log
read=>operation: read
save=>operation: save to .log.json
condlog=>condition: Is there a
matching log?
condjson=>condition: Is the
log parsed?
parseprev=>inputoutput: call same routine for previous
log for incremental parsing
request online-list

st->condlog
condlog(no)->nodata
condlog(yes)->condjson
condjson(no)->parseprev->parse->save(left)->return
condjson(yes)->read->return
-->

See also the [Layer Model](Layer-Model).

## Parser Test Cases
- [ ] restart
  - [x] during the day
  - [ ] at midnight
- [x] incomplete logs
  - [x] *midnight wrapping*
    - [x] at the beginning & the end of the log
    - [x] with,
    - [ ] without players online
  - [x] server stopped
  - [x] crash:
    - [ ] java error
    - [x] no error, log looks like *midnight wrapping*
- [x] multiple consecutive logins: keep as one session?
  - [x] login from other location
    - [x] old style (join old, join new, leave old, leave new)
    - [x] new style (join old, leave old, join new, leave new)
  - [ ] client timeout, server not noticing
- [x] players online on stop
- [ ] player renaming
  - [ ] multi login
- [ ] disturbing chat
  - [ ] using keywords like stop, start, join etc.
- [ ] random lines without timestamp (e.g. java errors)
- [ ] daylight saving