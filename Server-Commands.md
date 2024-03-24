# Console Commands

Commands players can enter into the game console (summoned with the tilde or `~` key).

## Voting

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