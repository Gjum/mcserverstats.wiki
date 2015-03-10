The parsed data is stored in JSON format which can easily be imported. The data gets parsed by layer 4 and read and written by layer 3.

It features the following attributes:
- UUID -> most recent player name, color
  - list of time ranges for each player
- list of players that are *midnight wrapped*
- server start (0:0:0 when *midnight wrapping*)
- last server event (can be used as crash time)
- was the server stopped in the end of the log? (for crash detection)
- ??

## YAML Structure
```yaml
started: true
stopped: false
first_event: 1425999800
last_event: 1425999999
online:
  notch: [12345678-1234-1234-1234-1234567890ab, 1425999906]
times:
  - [notch, 12345678-1234-1234-1234-1234567890ab, 1425999900, 1425999901]
  - [notch_renamed, 12345678-1234-1234-1234-1234567890ab, 1425999902, 1425999904]
  - [jeb_, 12345678-1234-1234-1234-123456789000, 1425999903, 1425999905]
```