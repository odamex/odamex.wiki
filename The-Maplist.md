The maplist is a feature allows server administrators fine control over the maps played on their servers. By default, servers have an empty maplist. When the maplist is empty, level progression works the same as in singleplayer: play continues directly from one map to the next in their normal order as specified by (U)MAPINFO or Doom defaults. The one exception to this is when completing the final map in a wad or episode, the next map will be the first map in the wad or the first map in the next episode, depending on various factors.

Once at least one entry has been added to the maplist, it overrides the usual behavior. With a non-empty maplist, the levels played and their order is decided by the maplist. With one [exception](https://github.com/odamex/odamex/wiki/The-Maplist#lastmap), exiting a map will proceed directly to the next entry in the maplist, no matter the normal level order or if a secret exit was taken.

# Maplist Commands

## `maplist`

This command simply prints the current maplist. This command is also available to clients, allowing players to see the available maps for [voting](https://github.com/odamex/odamex/wiki/The-Maplist#voting).

## `addmap`

### `lastmap`

## `insertmap`

## `delmap`

## `clearmaplist`

## `setlobbymap`

## `clearlobbymap`

## `gotomap`

## `randmap`

Running this commands selects a random maplist entry and immediately goes to it.

# Maplist CVARs

## `sv_shufflemaplist`

Enabling this CVAR modifies the behavior of the maplist so that the next maplist entry is chosen at random instead of choosing the next entry in the linear order.

# Voting

Servers may allow players to call a vote to change the current map.

## `sv_callvote_map`

Enabling this CVAR gives clients access to `callvote map <maplist index>`. A valid maplist index, as seen when printing the maplist with `maplist`, must be provided. If a map vote passes, play immediately proceeds to the specified maplist index.

## `sv_callvote_nextmap`

Enabling this CVAR gives clients access to `callvote nextmap`. If a nextmap vote passes, play immediately proceeds to the next map in the progression, following whatever the current method for determining the next map is.

## `sv_callvote_randmap`

Enabling this CVAR gives clients access to `callvote randmap`. If a randmap vote passes, the effect is the same as if the `randmap` command were run on the server.