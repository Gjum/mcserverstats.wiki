##Server Start
1. `[12:34:56] [Server thread/INFO]: Starting minecraft server version XXX`
2. some more, which are not relevant

##Chat
- `[12:34:56] [Server thread/INFO]: [Server] Server message`
- `[12:34:56] [Server thread/INFO]: <§aplayer§r> chat message`

##Player Join
1. `[12:34:56] [User Authenticator #129/INFO]: UUID of player notch is deadbeef-b00b-1337-9001-0123456789ab`
2. `[12:34:56] [Server thread/INFO]: notch[/89.0.123.145:54321] logged in with entity id 123 at (-23.42, 321.0, 9000.1)`
3. `[12:34:56] [Server thread/INFO]: §1notch§r joined the game`

##Player Leave
1. `[12:34:56] [Server thread/INFO]: player lost connection: <reason>`
2. `[12:34:56] [Server thread/INFO]: §2player§r left the game`

where the `<reason>` is one of
- normal disconnect: `TextComponent{text='Disconnected', siblings=[], style=Style{hasParent=false, color=null, bold=null, italic=null, underlined=null, obfuscated=null, clickEvent=null, hoverEvent=null, insertion=null}}`
- multi join: `TextComponent{text='You logged in from another location', siblings=[], style=Style{hasParent=false, color=null, bold=null, italic=null, underlined=null, obfuscated=null, clickEvent=null, hoverEvent=null, insertion=null}}`
- internal error: `TranslatableComponent{key='disconnect.genericReason', args=[Internal Exception: java.lang.StackOverflowError], siblings=[], style=Style{hasParent=false, color=null, bold=null, italic=null, underlined=null, obfuscated=null, clickEvent=null, hoverEvent=null, insertion=null}}`
- and maybe more