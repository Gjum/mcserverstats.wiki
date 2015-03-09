Functionality can be splitted into two main tasks: Parsing logs incrementally and using this data to create output. A user would only call for a graph and logs can be parsed only if needed.

A layer model is introduced to organize the various tasks.

1. layer provides UI, possibly merge with layer 2
  - for certain use-cases (e.g. "create timeline of last 24h for website")
  - for detailed interaction with layer 2 (every possibility)
  - interface to get multiple text outputs at once
2. layer calculates the end data
  - generalized versions of all possible tasks (e.g. "draw timeline from `$time1` to `$time2` with precision `$minutes` using colors `$xyz` and `$fill` empty spaces")
    - timeline graph
    - (punchcard)
    - text output (e.g. "online time of `$user` in last hour", "length of session of every currently online player" or "cumulative activity since `$date`" (backup optimization))
    - data presentation form modular?
    - ...
  - calculate data required to fulfill these tasks
3. layer organizes data storage in parsed files
  - pass requested data to layer 2
    - is the data present in the database? read
    - is it not? needs to be created first
  - json for zipped logs is fixed while latest.log needs to be passed every time
  - handle incremental data parsing/reading
  - issue layer 4 to write data from certain log to certain json file
4. layer
  - parse a given logfile into a given json file
  - automatically unzip
  - follow parsing assumptions