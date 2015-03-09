mc-logalizer parses logs to a json database to eliminate reparsing effort and also handle [various problems](https://github.com/Gjum/mc-logalyzer/wiki/Problems-and-Solutions) that appear when trying to interpret logs.

This page references layer 3 of the layer model.
The parsefile format is documented [here](https://github.com/Gjum/mc-logalyzer/wiki/File-Format).

## iterative parsing
To save time on computing the logs, iterative parsing is used to only parse each log (except the latest.log) once and save data in a key-value format, namely json.
It works based on the following asumptions:

  - there is a parsed pendant of every previous log file (#3)
  - oldest log files are read first
  - the oldest logfile was created by starting the server, not by *midnight wrapping*
  - there should be a stop event for each start event (excluding the first), so if there is a start event without a stop event, the server likely has crashed and we need to handle *incomplete logs*

This leads to the following meta-parsing process:

1. The get data-call references a specific time. Determine wether the timeslice is existent (log) and present in the database (json) or not.
2. If it is present, skip to 3. If not, parse (layer 4) (all earlier logs if not parsed and) the log referred to.
3. Read requested data from log and return

![parsing flowchart](http://i.imgur.com/rJaCU8y.png)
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

st->condlog
condlog(no)->nodata
condlog(yes)->condjson
condjson(no)->parseprev->parse->save(left)->return
condjson(yes)->read->return
-->

See also [layer model](https://github.com/Gjum/mc-logalyzer/wiki/layer-model)

## parser test cases
  - restart
    - at midnight
  - incomplete logs
    - *midnight wrapping*
      - as the beginning & the end of the log
      - with & without players online
    - "soft" crash (server stops)
    - "hard" crash java error, log looks like *midnight wrapping*
  - multiple consecutive logins
    - login from other location
    - timeout relog without server noticing
  - players online on stop
  - random lines without timestamp
  - chat
    - using keywords like stop, start etc