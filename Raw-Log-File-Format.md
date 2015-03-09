##Server Start
`[12:34:56] [Server thread/INFO]: Starting minecraft server version 1.8.3`

and some more, which are not relevant

##Chat
```
[12:34:56] [Server thread/INFO]: [Server] Server message
[12:34:56] [Server thread/INFO]: <§aplayer§r> chat message
```

##Player Join
```
[12:34:56] [User Authenticator #129/INFO]: UUID of player notch is deadbeef-b00b-1337-9001-0123456789ab
[12:34:56] [Server thread/INFO]: notch[/89.0.123.145:54321] logged in with entity id 123 at (-23.42, 321.0, 9000.1)
[12:34:56] [Server thread/INFO]: §1notch§r joined the game
```

##Double Join
```
[03:47:47] [User Authenticator #2/INFO]: UUID of player malory is 808e727f-895a-4ac2-b246-4b6da2ca9451
[03:47:47] [Server thread/INFO]: malory[/89.0.209.151:50086] logged in with entity id 13729 at (-6395.22257234767, 33.0, -927.4151400764957)
[03:47:47] [Server thread/INFO]: §6malory§r joined the game
...
[05:57:39] [User Authenticator #3/INFO]: UUID of player malory is 808e727f-895a-4ac2-b246-4b6da2ca9451
[05:57:39] [Server thread/INFO]: malory lost connection: TextComponent{text='You logged in from another location', siblings=[], style=Style{hasParent=false, color=null, bold=null, italic=null, underlined=null, obfuscated=null,
clickEvent=null, hoverEvent=null, insertion=null}}
[05:57:39] [Server thread/INFO]: §6malory§r left the game
[05:57:39] [Server thread/WARN]: handleDisconnection() called twice                                                                                                                                                            
[05:57:39] [Server thread/INFO]: malory[/85.197.59.54:57639] logged in with entity id 296028 at (-6404.964154192152, 40.0, -973.5237884167375)
[05:57:39] [Server thread/INFO]: §6malory§r joined the game
...
[07:37:26] [Server thread/INFO]: malory lost connection: <reason, see below>
[07:37:26] [Server thread/INFO]: §6malory§r left the game
```

##Player Leave
```
[12:34:56] [Server thread/INFO]: player lost connection: <reason>`
[12:34:56] [Server thread/INFO]: §2player§r left the game
```
where the `<reason>` is one of
- normal disconnect: `TextComponent{text='Disconnected', siblings=[], style=Style{hasParent=false, color=null, bold=null, italic=null, underlined=null, obfuscated=null, clickEvent=null, hoverEvent=null, insertion=null}}`
- double join: `TextComponent{text='You logged in from another location', siblings=[], style=Style{hasParent=false, color=null, bold=null, italic=null, underlined=null, obfuscated=null, clickEvent=null, hoverEvent=null, insertion=null}}`
- internal error: `TranslatableComponent{key='disconnect.genericReason', args=[Internal Exception: java.lang.StackOverflowError], siblings=[], style=Style{hasParent=false, color=null, bold=null, italic=null, underlined=null, obfuscated=null, clickEvent=null, hoverEvent=null, insertion=null}}`
- and maybe more