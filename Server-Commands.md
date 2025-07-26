Commands players can enter into the game console (summoned with the tilde or `~` key). Some server commands can also be called by server administrators in their server terminal windows (if the terminal is available for this).

Some commands here are entered by themselves (e.g., cheats), but others do require a value to be entered with them.

- `[bool]` means that the setting is a boolean, either `0/false` for off or `1/true` for on.
- `[byte]` is a whole number (integer) from 0-255.
- `[short]` is a whole number (integer) from 0-65535.
- `[number]` is a whole number that falls into neither of the prior categories.
- `[float]` is a number than can have one or more decimal places.
- `[string]` is a text string (e.g., `"My website"`), and likely should be enclosed in quotation marks (especially if there are spaces present in your desired string) If you want new lines/returns in your text strings, you use the `\n` escape character. E.g., `"My website:\nhttps://odamex.net`".

# General Commands

`exit`
<ul>
When used in a single player game, Odamex will immediately exit without displaying a <a href="https://doomwiki.org/wiki/Quit_messages">quit message</a>.<br/>
<br/>
When used in a server console, the server will shut down.<br/>
<br/>
When used while playing in an online game, Odamex will immediately disconnect from the game and exit.<br/>
<br/>
When used while playing in an online game and using <code>rcon</code> access, the server will shut down while keeping the local Odamex client open.
</ul>

`help [string]`
<ul>
<em>String</em><br/>
<br/>
Gives helpful information on [[Server Variables]] when <code>[string]</code> is one.
</ul>

`horde***`
<ul>
See [[Horde Console, Mapping, and HORDEDEF#horde-console-commands]] for a full list of Horde-related commands.
</ul>

`logfile [string]`
<ul>
<em>String, Default: odasrv.log</em><br/>
<br/>
Sets the file and/or director to create a logfile for all activities during the server or game. If just a single name, a log file with the specified name will be created in the same directory the odamex or odasrv binaries are located (if used offline or online, respecitvely). If a whole directory is specified, it will be made there (e.g., <code>/home/share/mylog.log</code>).<br/>
<br/>
Note that if you do not specify a file extension in your file name, the log file will be extensionless.
</ul>

`map MAP##`
<ul>
Goes directly to the given map (can be in the format of <code>E#M#</code>, <code>MAP##</code>, or any other map name).<br/>
<br/>
Note that if <code>map</code> is typed by itself with no map specified, the console will print the number and name of the current map.<br/>
<br/>
<strong>NOTICE!</strong> This command lacks the ability to differentiate between PWADs on online games that swap between multiple PWADs. Furthermore, using this command in an online game as a player will immediately disconnect you into a single-player game unless you have rcon access and preface the command with <code>rcon </code>.
</ul>

`playerinfo <id>`
<ul>
Lists information about a specific player. &lt;ID #&rg; can be found through either the `playerlist`, `players`, or `showscores` commands. 
</ul>

`players`
<ul>
Print a list of all players currently playing. The most useful function of this command is to get a list of player IDs next to the player names.<br/>
<br/>
NOTE: If this is used in the console, the effect is the same as using <code>playerlist</code>.

```
 <id><name>
  1. first player
  2. second player
```
</ul>

`port`
<ul>
Displays the current port (the `port` from the full "address:port").
</ul>

`say [string]`
<ul>
<em>String</em><br/>
<br/>
Displays <code>[string]</code> to the public chat.<br/>
<br/>
May be entered in a server terminal. Not available in single-player.
</ul>

`say_team [string]`
<ul>
<em>String</em><br/>
<br/>
Displays a chat message to everyone in your team. If the current gametype isn't a team game, the chat message will be displayed to everyone the same as <code>say</code>.<br/>
<br/>
May be entered in a server terminal. Not available in single-player.
</ul>

`say_to [player] [string]`
<ul>
<em>String</em><br/>
<br/>
Displays the chat message in <code>[string]</code> to a specific player. <code>[player]</code> must be a player's name. To get a list of players in the console, use <code>players</code>.<br/>
<br/>
May be entered in a server terminal. Not available in single-player.
</ul>

`version`
<ul>
Prints the full Odamex version number in the format of <code>Odamex v#.#.# ([branch], g[git version])</code>
</ul>

`wad [IWAD] [PWAD]`
<ul>
<em>String</em><br/>
<br/>
Changes the current WAD to the specified WAD and optional PWAD(s).<br/>
<br/>
<strong>NOTICE!</strong> Using this command in an online game as a player will immediately disconnect you into a single-player game unless you have rcon access and preface the command with <code>rcon </code>.
</ul>

# Console-only

`bumpgamma`
<ul>
Bumps the gamma correction. This is the same as pressing F11 on the keyboard.<br/>
</ul>

`chasecam`
<ul>
Changes the viewpoint to a chasecam behind the user.<br/>
<br/>
Note that this is a cheat locked behind <code>sv_allowcheats</code>.
</ul>

`connect [ip address:port]`
<ul>
<em>String</em><br/>
<br/>
Connects to the chosen online server. If you're already in an online game, this will disconnect you from that game's server regardless of whether or not you chose a valid address.<br/>
<br/>
An example of a valid input is <code>connect 24.96.51.127:20601</code>.
</ul>

`disconnect`
<ul>
This abruptly ends the current game and (if online) disconnects you from whatever server you're on.
</ul>

`give [string]`
<ul>
<em>String</em><br/>
<br/>
Gives the user whatever item is specified. Note that this is a cheat locked behind <code>sv_allowcheats</code>. The following strings may be given as values:

* all
  * ammo (maxes out ammo counts)
    * Bullets
    * Cells
    * Rockets
    * Shells
  * armor/Mega Armor (blue armor)
  * backpack
  * health (resets health to 100%)
  * keys
    * Blue Keycard
    * Blue Skull Key
    * Red Keycard
    * Red Skull Key
    * Yellow Keycard
    * Yellow Skull Key
  * weapons
    * BFG9000
    * Chaingun
    * Chainsaw
    * Plasma Gun
    * Rocket Launcher
    * Shotgun
    * Super Shotgun
* Armor Bonus/Basic Armor (green armor)
* Berserk
* Computer Map
* Invisibility
* Invulnerability
* Light Amplification Visor
* Radiation Suit
</ul>

`god`
<ul>
Makes the user invincible. Equivalent to ZDoom's "iddqd".<br/>
<br/>
Note that this is a cheat locked behind <code>sv_allowcheats</code>.
</ul>

`netplay [string]`
<ul>
<em>String</em><br/>
<br/>
Plays the netdemo file (.odd) indicated in string. [string] can either be a relative path to the main Odamex executable ("odamex[.exe]"), or an absolute path (e.g., "C:\stuff\my netdemo.odd").<br/>
<br/>
Note that if you run this command while in an online game, you'll be disconnected, and the netdemo won't play.
</ul>

`noclip`
<ul>
Allows moving through walls and other objects, much like using the "charlesjacoboi", "idclip", or "idspispopd" cheat codes.<br/>
<br/>
Note that this is a cheat locked behind <code>sv_allowcheats</code>.
</ul>

`r_painintensity [float]`
<ul>
<em>Float, Default: 0.5, Min: 0.000000, Max: 1.000000</em><br/>
<br/>
Changes how opaque the damage tint is. 
</ul>

`reconnect`
<ul>
Immediately reconnects to the last network game you was disconnected from.
</ul>

`serverinfo`
<ul>
Prints a list of various [[Server Variables]] used.
</ul>

# Multiplayer-only

`flagnext`
<ul>
Like <code>spynext</code> but instead of going through all players, it cycles through CTF players currently holding flags (if any).<br/>
<br/>
Note that this only works in the CTF gametypes, and only when used as a spectator to prevent competitive abuse.
</ul>

`netrecord`
<ul>
Starts recording a netdemo. The netdemo file will be named "Odamex_[GAMETYPE]_YYYYMMDD_HHMMSS_[PWAD].WAD_[MAP].odd", and placed in the directory with odamex.exe or the primary odamex executable.<br/>
<br/>
Note that's no way to record offline or standard demos with Odamex.
</ul>

`r_enemycolor [RRGGBB]`
<ul>
<em>String, Default: "40 cf 00"</em><br/>
<br/>
Changes the color used by <code>r_forceenemycolor</code>. The format is that the six characters are three sets of hexadecimal values for the colors <strong>R</strong>ed, <strong>G</strong>reen, and <strong>B</strong>lue.
</ul>

`r_forceenemycolor [bool]`
<ul>
<em>Bool, Default: False</em><br/>
<br/>
Changes the color of all enemy players to another color specified by the user, but not the user's own color. The other players see no change from their own points of view. This setting can be used in the following Game Types: Cooperative, Team DM, CTF, and Horde.<br/>
<br/>
You can change what this color is with <code>r_enemycolor</code>.
</ul>

`r_forceteamcolor [bool]`
<ul>
<em>Bool, Default: False</em><br/>
<br/>
Changes the color of all teammates to another color specified by the user, but not the user's own color. The other players see no change from their own points of view. This setting can be used in the following Game Types: Deathmatch, Team DM, and CTF.<br/>
<br/>
You can change what this color is with <code>r_teamcolor</code>.
</ul>

`r_teamcolor [RRGGBB]`
<ul>
<em>String, Default: "40 cf 00"</em><br/>
<br/>
Changes the color used by <code>r_forceteamcolor</code>. The format is that the six characters are three sets of hexadecimal values for the colors <strong>R</strong>ed, <strong>G</strong>reen, and <strong>B</strong>lue.
</ul>

`rcon_logout`
<ul>
Logs out of rcon if already logged in. See <code>rcon_password</code> below for how to log into rcon.
</ul>

`rcon_password [string]`
<ul>
Enables a player or spectator in an online game to have rcon (Remote Control) access to change protected server settings. <code>rcon_password</code> must be set in the server configuration file for this to have any effect.<br/>
<br/>
Usage after getting rcon access is <code>rcon [the protected command you want]</code>. E.g., you might type <code>rcon map map20</code> to arbitrarily change the map without a vote, <code>rcon sv_allowcheats 1</code> to enable cheats, etc.
</ul>

`ready`
<ul>
Marks the user's name as green in the scoreboard, indicating that that player is ready to start the match.
</ul>

`spectate`
<ul>
Become a spectator.
</ul>

`spy [string]`
<ul>
<em>String</em><br/>
<br/>
Spies on a specific player (if permitted). <code>[string]</code> must be a player's name. To get a list of players in the console, use <code>players</code>.<br/>
<br/>
Unlike with <code>spynext</code> or F12, this can't be cycled with F12. Use <code>spy</code> with no string to unfollow the currently chosen player.
</ul>

`spynext`
<ul>
Spies on another teammate. Equivalent to pressing F12 on the keyboard.
</ul>

`stopnetdemo`
<ul>
Stops recording a netdemo (if currently recording one).
</ul>

## Voting

See [[Server Variables#voting]] for details on the related server variables.

`callvote coinflip`
<ul>
Call a vote to flip a coin. If the vote passes, a message will immediately be printed to all users whether the result is "heads" or "tails".<br/>
<br/>
<code>sv_callvote_coinflip</code> must be set to `true` for this vote to work.
</ul>

`callvote forcespec [number]`
<ul>
Call a vote to force a current player to become a spectator. The <code>[number]</code> is a player ID, obtainable with the <code>players</code> command.<br/>
<br/>
<code>sv_callvote_forcespec</code> must be set to `true` for this vote to work.
</ul>

`callvote forcestart`
<ul>
If <code>sv_warmup</code> is enabled, this calls a vote to force the match to exit warmup mode and start.<br/>
<br/>
Both <code>sv_callvote_forcestart</code> and <code>sv_warmup</code> must be set to `true` for this vote to work. 
</ul>

`callvote fraglimit [short]`
<ul>
Call a vote to change the fraglimit.<br/>
<br/>
<code>sv_callvote_fraglimit</code> must be set to `true` for this vote to work.
</ul>

`callvote kick [number]`
<ul>
Call a vote to kick a user (player or spectator) currently in the server. The <code>[number]</code> is a player ID, obtainable with the <code>players</code> command.<br/>
<br/>
<code>sv_callvote_kick</code> must be set to `true` for this vote to work.
</ul>

`callvote map [IWAD.WAD] [PWAD.WAD] MAP##`<br/>
`callvote map [map index number]`
<ul>
Call a vote to change the current map to a specific map. If PWAD switching isn't used, the WADs can be omitted. The map can be whatever the map is, whether `E#M#` (Ultimate DOOM map), `MAP##` (DOOM II map), or any other title a custom PWAD might use like `ROCKFORT`.<br/>
<br/>
You can get a list of WADs or map indexes in a server with the `maplist` command<br/>
<br/>
<code>sv_callvote_map</code> must be set to `true` for this vote to work.
</ul>

`callvote nextmap`
<ul>
Call a vote to go to the next map in the maplist. Note that for these votes to work, the server needs to have a maplist.<br/>
<br/>
<code>sv_callvote_nextmap</code> must be set to `true` for this vote to work.
</ul>

`callvote randcaps`
<ul>
Call a vote to pick two players at random, then force spectate everyone else that's currently playing. Note that for these votes to work, the gametype must be a team game.<br/>
<br/>
<code>sv_callvote_randcaps</code> must be set to `true` for this vote to work.
</ul>

`callvote randmap`
<ul>
Call a vote to go to a random map in the maplist. Note that for these votes to work, the server needs to have a maplist.<br/>
<br/>
<code>sv_callvote_randmap</code> must be set to `true` for this vote to work.
</ul>

`callvote randpickup [number]`
<ul>
Similar to <code>callvote randcaps</code>, but with a number specified.<br/>
<br/>
<code>sv_callvote_randpickup</code> must be set to `true` for this vote to work.
</ul>

`callvote restart`
<ul>
Call a vote to reload the current map.<br/>
<br/>
<code>sv_callvote_restart</code> must be set to `true` for this vote to work.
</ul>

`callvote scorelimit [byte]`
<ul>
Call a vote to change the scorelimit. Note that the gametype must be CTF (<code>3</code>) for these votes to have any effect.<br/>
<br/>
<code>sv_callvote_scorelimit</code> must be set to `true` for this vote to work.
</ul>

`callvote timelimit [float]`
<ul>
Call a vote to change the timelimit.<br/>
<br/>
<code>sv_callvote_timelimit</code> must be set to `true` for this vote to work.
</ul>

# Server Commands

These commands are only available in the server console or terminal. Note that they can be accessed in-game by gaining rcon access with `rcon_password`, and prefacing each command with `rcon <command>`.

## Maps

For a detailed overview of all map-related commands, see [[The Maplist]].

`addmap [MAP##] [IWAD] [PWAD]`
<ul>
<em>String</em><br/>
<br/>
Adds a map to the maplist. Normally not used outside of a .cfg file. The map can be any name (E#M#, MAP##, LOBBY, etc.). The WAD names are optional and are usually only used if the maplist switches between multiple WADs with identical map names.<br/>
<br/>
Note: You do not need to keep specifying the wad after its loaded for each subsequent addmap command, doing this will cause the server to reconnect any clients when the map changes, thus any clients which reconnect will have their "state" (weapons, ammo, points) reset.<br/>
<br/>
For maplists having mixed maps from several different WADs, you can format it this way. Note that a map doesn't need the prior map's WADs listed if they're the same.

```
addmap map01 doom2.wad duel2015.wad <--iwad followed by pwad first
addmap map02
addmap map01 doom2.wad dwango5.wad
addmap map02
addmap map01 doom2.wad
addmap map02
```
</ul>

`clearmaplist`
<ul>
Clears the maplist.
</ul>

## Others

`playerlist`
<ul>
Prints a list of all connected users in the following format:<br/>
<br/>

`
(<player ID>): <player name>  - <IP address>:<port> - time:<seconds> - ping:<ping> - frags:<frags> - deaths:<deaths>
`
</ul>

`showscores`
<ul>
Call the info that would typically show at the end of a game at any time with this command. Lists all clients on the server in the following format:<br/>
<br/>
<em>ID - Address - Name || Kills - Deaths - K/D - Time</em>
</ul>

## Bans

The Odamex server fully supports ban lists (blacklists) and exception lists (whitelists). Currently, both lists are not automatically saved to a file, so server administrators have to input them every time or use the "+exec" command and input the list to another file before loading the server.

For detailed information on how to structure bans, visit [[Frequently Asked Questions#Banning Players]].

### Ban list

`addban <ip address> <string>`
<ul>
Bans all players whose IP fall under this entry from entering the server. This will not automatically kick them from the server.<br/>
<br/>
<code>&lt;string&gt;</code> is a non-negative length of time. For example, you can type "permanent", "5 seconds", "5 minutes", "5 hours", "5 days", "5 weeks", "5 months", or "5 years" (all time length designations can be truncated, e.g. "5 seco", "5 s", etc.). If no string is given, "permanent" is the default.
</ul>

`banlist`
<ul>
Displays all the entires in the ban list. 
</ul>

`delban <ban id>`
<ul>
Deletes this particular entry from the ban list. To get a ban ID, use <code>banlist</code>. NOTE: This is <strong>not</strong> player ID.
</ul>

`kick <player ID> <string>`
<ul>
Kicks a player from the server without banning that player. <code>&lt;string&gt;</code> is optional, and can give a reason for the kick.
</ul>

### Exception list

`addexception <IP address> <string>`
<ul>
Allows players whose IP also falls under a ban list entry to enter the server. <code>&lt;string&gt;</code> is optional, and can give a reason for the exception.
</ul>

`delexception <exception ID>`
<ul>
Deletes this particular exception from the exception list. To get an exception ID, use <code>exceptionlist</code>. NOTE: This is <strong>not</strong> player ID or ban ID.
</ul>

`exceptionlist`
<ul>
Displays all the entries in the exception list. 
</ul>

# Deprecated Commands

These commands no longer exist in Odamex.

`clearbans`

`clearexceptions`

`kickban`