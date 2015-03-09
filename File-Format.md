The parsed data is stored in JSON format which can easily be imported. The data gets parsed by layer 4 and read and written by layer 3.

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
```json
{
  "first-event": "11:00:00",
  "last-event": "12:34:56",
  "stopped": true,
  "times": [
    {
      "uuid": "1234",
      "name": "notch",
      "color": "k",
      "from": "11:11:00",
      "to": "11:11:01"
    },
    {
      "uuid": "1234",
      "name": "notch_renamed",
      "color": "m",
      "from": "11:11:02",
      "to": "11:11:03"
    },
    {
      "uuid": "2345",
      "name": "jeb_",
      "color": "2",
      "from": "11:11:04",
      "to": "11:11:05"
    },
    {
      "uuid": "1234",
      "name": "notch",
      "color": "3",
      "from": "11:11:06",
      "to": ""
    }
  ],
  "still-online": [
    {
      "uuid": "1234",
      "name": "notch",
      "color": "k"
    }
  ]
}
```