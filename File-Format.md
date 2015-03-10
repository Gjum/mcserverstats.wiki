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
  - [12345678-1234-1234-1234-1234567890ab, notch, 1425999906]
times:
  - [12345678-1234-1234-1234-1234567890ab, notch, 1425999900, 1425999901]
  - [12345678-1234-1234-1234-1234567890ab, notch_renamed, 1425999902, 1425999904]
  - [12345678-1234-1234-1234-123456789000, jeb_, 1425999903, 1425999905]
```

## JSON Structure
```json
{
  "first-event": "11:00:00",
  "last-event": "12:34:56",
  "started": true,
  "stopped": false,
  "times": [
    {
      "uuid": "1234",
      "name": "notch",
      "from": "11:11:00",
      "to": "11:11:01"
    },
    {
      "uuid": "1234",
      "name": "notch_renamed",
      "from": "11:11:02",
      "to": "11:11:03"
    },
    {
      "uuid": "2345",
      "name": "jeb_",
      "from": "11:11:04",
      "to": "11:11:05"
    }
  ],
  "still-online": [
    {
      "uuid": "1234",
      "name": "notch",
      "from": "11:11:06"
    }
  ]
}
```