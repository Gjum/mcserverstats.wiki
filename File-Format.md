The parsed data is stored in json format which can easily be imported. The Data gets parsed by layer 4 and read and written by layer 3.

It features the following attributes:
- UUID -> most recent player name, color
  - list of time ranges for each player
- list of players that are *midnight wrapped*
- server start (0:0:0 when *midnight wrapping*)
- last server event (can be used as crash time)
- was the server stopped in the end of the log? (for crash detection)
- ??

JSON Structure
--------------

TBD