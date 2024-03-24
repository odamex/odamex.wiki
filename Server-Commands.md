# Console Commands

Commands players can enter into the game console (summoned with the tilde or `~` key). Some server commands can also be called by server administrators in their server terminal windows (if the terminal is available for this).

Strings should be used surrounded with quotation marks (`"[string]"`), especially if the desired string has spaces.

`map MAP##`
<ul>
Goes directly to the given map (can be in the format of <code>E#M#</code>, <code>MAP##</code>, or any other map name).<br/>
<br/>
<strong>NOTICE!</strong> This command lacks the ability to differentiate between PWADs on online games that swap between multiple PWADs. Furthermore, using this command in an online game as a player will immediately disconnect you into a single-player game unless you have rcon access.
</ul>

## Multiplayer-only

`rcon_password [string]`
<ul>
Enables a player or spectator in an online game to have rcon (Remote Control) access to change protected server settings. <code>rcon_password</code> must be set in the server configuration file for this to have any effect.<br/>
<br/>
Usage after getting rcon access is <code>rcon [the protected command you want]</code>. E.g., you might type <code>rcon map map20</code> to arbitrarily change the map without a vote.
</ul>

### Voting

`callvote map [IWAD.WAD] [PWAD.WAD] MAP##`
<ul>
Call a vote to change the current map to a specific map. If PWAD switching isn't used, the WADs can be omitted. The map can be whatever the map is, whether `E#M#` (Ultimate DOOM map), `MAP##` (DOOM II map), or any other title a custom PWAD might use like `ROCKFORT`.<br/>
<br/>
`sv_callvote_map` must be set to `true` for this vote to work. See [[Server Variables#voting]] for details.
</ul>

`callvote nextmap`
<ul>
Call a vote to go to the next map in the maplist. Note that for these votes to work, the server needs to have a maplist.<br/>
<br/>
`sv_callvote_nextmap` must be set to `true` for this vote to work. See [[Server Variables#voting]] for details.
</ul>

`callvote randmap`
<ul>
Call a vote to go to a random map in the maplist. Note that for these votes to work, the server needs to have a maplist.<br/>
<br/>
`sv_callvote_randmap` must be set to `true` for this vote to work. See [[Server Variables#voting]] for details.
</ul>

`callvote restart`
<ul>
Call a vote to reload the current map.<br/>
<br/>
`sv_callvote_restart` must be set to `true` for this vote to work. See [[Server Variables#voting]] for details.
</ul>

## Server Commands