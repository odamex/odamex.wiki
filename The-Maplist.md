The maplist is a feature allows server administrators fine control over the maps played on their servers. By default, servers have an empty maplist. When the maplist is empty, level progression works the same as in singleplayer: play continues directly from one map to the next in their normal order as specified by (U)MAPINFO or Doom defaults. The one exception to this is when completing the final map in a wad or episode, the next map will be the first map in the wad or the first map in the next episode, depending on various factors.

Once at least one entry has been added to the maplist, it overrides the usual behavior. With a non-empty maplist, the levels played and their order is decided by the maplist. With one [exception](https://github.com/odamex/odamex/wiki/The-Maplist#lastmap), exiting a map will proceed directly to the next entry in the maplist, no matter the normal level order or if a secret exit was taken.

# Maplist Commands

## `maplist`

This command simply prints the current maplist. This command is also available to clients, allowing players to see the available maps for [voting](https://github.com/odamex/odamex/wiki/The-Maplist#voting).

## `addmap`

Usage: `addmap <map lump> [<wads>...] [lastmap=<map1,map2,...>]`\
- Required:
  - `<map lump>`: The lump name of the map to be loaded for this maplist entry
- Optional:
  - `[<wads>...]`: A space separated list of the wads to be loaded for this entry
  - `[lastmap=<map1,map2,...>]`: A

Appends an entry to the end of the maplist. When progression reaches this maplist entry, the wads specified will be loaded, and then the specified map lump will be loaded. If the list of wads is omitted or does not begin with an IWAD, the currently loaded at the time the command was run will be implicitly inserted into the list. After the list of wads, there is an optional `lastmap=` parameter, which allows this maplist entry to contain a range of maps instead of a single map.

### `lastmap`



See the [examples](https://github.com/odamex/odamex/wiki/The-Maplist#examples) below for clarification on how this works.

## `insertmap`

Usage: `addmap <map lump> [<wads>...] [lastmap=<map1,map2,...>]`\
- Required:
  - `<maplist index>`: index idk
  - `<map lump>`: The lump name of the map to be loaded for this maplist entry
- Optional:
  - `[<wads>...]`: A space separated list of the wads to be loaded for this entry
  - `[lastmap=<map1,map2,...>]`: A

The same as addmap except that the entry is inserted into the maplist at the specified index. The index must be valid, i.e. in the range [1, current maplist length + 1].

## `delmap`

Usage: `delmap <maplist index>`

Removes the entry at the specified index from the maplist.

## `clearmaplist`

Clears the current maplist. When creating a server configuration file that is intended to be executed while the server is running, it is advisable to run this before any other maplist commands to be sure that you are starting from a clean slate.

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

# Examples