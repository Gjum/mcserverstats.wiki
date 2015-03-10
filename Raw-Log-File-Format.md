## Server Start
`[12:34:56] [Server thread/INFO]: Starting minecraft server version 1.8.3`

and some more, which are not relevant for parsing.

## Server Stop
`[12:34:56] [Server thread/INFO]: Stopping server`

and some more, which are not relevant for parsing.

## Chat
```
[12:34:56] [Server thread/INFO]: [Server] Server message
[12:34:56] [Server thread/INFO]: <§aplayer§r> chat message
```

## Player Join
```
[12:34:56] [User Authenticator #129/INFO]: UUID of player notch is deadbeef-b00b-1337-9001-0123456789ab
[12:34:56] [Server thread/INFO]: notch[/89.0.123.145:54321] logged in with entity id 123 at (-23.42, 321.0, 9000.1)
[12:34:56] [Server thread/INFO]: §1notch§r joined the game
```

## Double Join
```
[03:47:47] [User Authenticator #2/INFO]: UUID of player malory is deadbeef-b00b-1337-9001-0123456789ab
[03:47:47] [Server thread/INFO]: malory[/89.0.123.145:54321] logged in with entity id 123 at (-23.42, 321.0, 9000.1)
[03:47:47] [Server thread/INFO]: §6malory§r joined the game
...
[05:57:39] [User Authenticator #3/INFO]: UUID of player malory is deadbeef-b00b-1337-9001-0123456789ab
[05:57:39] [Server thread/INFO]: malory lost connection: <double join reason, see below>
[05:57:39] [Server thread/INFO]: §6malory§r left the game
[05:57:39] [Server thread/WARN]: handleDisconnection() called twice
[05:57:39] [Server thread/INFO]: malory[/89.0.123.145:54321] logged in with entity id 456 at (-23.42, 321.0, 9000.1)
[05:57:39] [Server thread/INFO]: §6malory§r joined the game
...
[07:37:26] [Server thread/INFO]: malory lost connection: <normal reason, see below>
[07:37:26] [Server thread/INFO]: §6malory§r left the game
```

Pre-1.8.3, for compatibility:

```
[03:47:47] [User Authenticator #2/INFO]: UUID of player malory is deadbeef-b00b-1337-9001-0123456789ab
[03:47:47] [Server thread/INFO]: malory[/89.0.123.145:54321] logged in with entity id 123 at (-23.42, 321.0, 9000.1)
[03:47:47] [Server thread/INFO]: §6malory§r joined the game
...
[14:12:14] [User Authenticator #3/INFO]: UUID of player malory is deadbeef-b00b-1337-9001-0123456789ab
[14:12:14] [Server thread/INFO]: malory[/89.0.123.145:54321] logged in with entity id 123 at (-23.42, 321.0, 9000.1)
[14:12:14] [Server thread/INFO]: §6malory§r joined the game
[14:12:14] [Server thread/INFO]: malory lost connection: <double join reason, see below>
[14:12:14] [Server thread/INFO]: §6malory§r left the game
...
[17:37:26] [Server thread/INFO]: malory lost connection: <normal reason, see below>
[17:37:26] [Server thread/INFO]: §6malory§r left the game
```
## Player Leave
```
[12:34:56] [Server thread/INFO]: player lost connection: <reason>
[12:34:56] [Server thread/INFO]: §2player§r left the game
```
where the `<reason>` is one of
- normal disconnect: `TextComponent{text='Disconnected', siblings=[], style=Style{hasParent=false, color=null, bold=null, italic=null, underlined=null, obfuscated=null, clickEvent=null, hoverEvent=null, insertion=null}}`
- double join: `TextComponent{text='You logged in from another location', siblings=[], style=Style{hasParent=false, color=null, bold=null, italic=null, underlined=null, obfuscated=null, clickEvent=null, hoverEvent=null, insertion=null}}`
- internal error: `TranslatableComponent{key='disconnect.genericReason', args=[Internal Exception: java.lang.StackOverflowError], siblings=[], style=Style{hasParent=false, color=null, bold=null, italic=null, underlined=null, obfuscated=null, clickEvent=null, hoverEvent=null, insertion=null}}`
- and maybe more

## Color Codes
Color Codes apply to all player mentions, that are announced in chat. Notice there may also be no color code present, which defaults to white.
List of the 16 color codes:

| §  | hex val | name         |
|----|---------|--------------|
| §0 | #000000 | black        |
| §1 | #0000AA | dark_blue    |
| §2 | #00AA00 | dark_green   |
| §3 | #00AAAA | dark_aqua    |
| §4 | #AA0000 | dark_red     |
| §5 | #AA00AA | dark_purple  |
| §6 | #FFAA00 | gold         |
| §7 | #AAAAAA | gray         |
| §8 | #555555 | dark_gray    |
| §9 | #5555FF | blue         |
| §a | #55FF55 | green        |
| §b | #55FFFF | aqua         |
| §c | #FF5555 | red          |
| §d | #FF55FF | light_purple |
| §e | #FFFF55 | yellow       |
| §f | #FFFFFF | white        |

For more details and more formatting codes see the [minecraft wiki](http://minecraft.gamepedia.com/Color_codes).