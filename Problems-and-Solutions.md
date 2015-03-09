Problems
--------

#### midnight wrapping
When a server is running multiple days, the log events get split at midnight, so the latest log file does not contain a `join` for every online player.

#### ghost players
A player that is online, but inactive, so the latest log files contain no entries that the player is still online.

#### incomplete logs
In the event of a crash a log might end unexpectedly, making accurate calculations impossible. This can be detected by the beginning of the next log, but the time of the crash should be calculated as correctly as possible and used as logout time for eventually online users.

Solutions
---------

Convert all log files (except the `latest.log` maybe) to a format that contains
all required information, such as
- every join and leave event, with the associated player's UUID
- players online when the log file was closed
- a mapping from in-game name to UUID for all players still online

Detailed file format documentation: [here](https://github.com/Gjum/mc-logalyzer/wiki/File-Format).

When parsing log files, assume
- there is a parsed pendant of every previous log file
- oldest log files are read first
- the oldest log file was created by starting the server, not by *midnight wrapping*
- there should be a stop event for each start event (excluding the first), so if there is a start event without a stop event, the server likely has crashed and we need to handle *incomplete logs*

This makes sure that every player join is noticed, and no *ghost players* are online.

Detailed list of every exception that needs to be handled and tested is on the [Parser](https://github.com/Gjum/mc-logalyzer/wiki/Parsing#parser-test-cases) wiki page.