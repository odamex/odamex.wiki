The maplist is a feature allows server administrators fine control over the maps played on their servers. By default, servers have an empty maplist. When the maplist is empty, level progression works the same as in singleplayer: play continues directly from one map to the next in their normal order as specified by (U)MAPINFO or Doom defaults. The one exception to this is when completing the final map in a wad or episode, the next map will be the first map in the wad or the first map in the next episode, depending on various factors.

Once at least one entry has been added to the maplist, it overrides the usual behavior. With a non-empty maplist, the levels played and their order is decided by the maplist. With one [exception](https://github.com/odamex/odamex/wiki/The-Maplist#lastmap), exiting a map will proceed directly to the next entry in the maplist, no matter the normal level order or if a secret exit was taken.

# Maplist Commands

## `maplist`

This command simply prints the current maplist. This command is also available to clients, allowing players to see the available maps for [voting](https://github.com/odamex/odamex/wiki/The-Maplist#voting).

## `addmap`

Usage: `addmap <map lump> [<wads>...] [lastmap=<map1,map2,...>]`
- Required:
  - `<map lump>`: The lump name of the map to be loaded for this maplist entry
- Optional:
  - `[<wads>...]`: A space separated list of the wads to be loaded for this entry
  - `[lastmap=<map1,map2,...>]`: A comma separated list of map transitions that end this entry

Appends an entry to the end of the maplist. When progression reaches this maplist entry, the wads specified will be loaded, and then the specified map lump will be loaded. If the list of wads is does not begin with an IWAD, loading that maplist entry will not change the IWAD, which may lead to unexpected results. If the list of wads is omitted, the wad list of the previous maplist entry will be used instead, or the current set of loaded wads if the maplist is empty. After the list of wads, there is an optional `lastmap=` parameter, which allows this maplist entry to contain a range of maps instead of a single map.

### `lastmap`

The `lastmap=` parameter allows specifying a comma separated list of map *transitions* that trigger the end of this maplist entry. 

See the [examples](https://github.com/odamex/odamex/wiki/The-Maplist#examples) below for clarification on how this works.

## `insertmap`

Usage: `insertmap <map lump> [<wads>...] [lastmap=<map1,map2,...>]`
- Required:
  - `<maplist index>`: The index at which to insert the new maplist entry
  - `<map lump>`: The lump name of the map to be loaded for this maplist entry
- Optional:
  - `[<wads>...]`: A space separated list of the wads to be loaded for this entry
  - `[lastmap=<map1,map2,...>]`: A comma separated list of map transitions that end this entry

The same as addmap except that the entry is inserted into the maplist at the specified index. The index must be valid, i.e. in the range [1, current maplist length + 1].

## `delmap`

Usage: `delmap <maplist index>`

Removes the entry at the specified index from the maplist.

## `clearmaplist`

Clears the current maplist. When creating a server configuration file that is intended to be executed while the server is running, it is advisable to run this before any other maplist commands to be sure that you are starting from a clean slate.

## `setlobbymap`
Usage: `setlobbymap <map lump> [<wads>...]`
- Required:
  - `<map lump>`: The lump name of the map to be loaded as the lobby
- Optional:
  - `[<wads>...]`: A space separated list of the wads to be loaded when returning the lobby

Sets the specified map as the server's lobby. Each time a map (not a maplist entry) is completed, the server will go to the lobby map instead of the next maplist entry. If no wads are specified, it will instead reload the current wad and go to its first map (this is likely a bug and is subject to change).

See [sv_emptyreset](https://github.com/odamex/odamex/wiki/The-Maplist#sv_emptyreset) for more info.

## `clearlobbymap`

Clears the set lobby map.

## `gotomap`

Usage: `gotomap <map>`
- `<map>`: A maplist index or map lump name

Immediately changes to the specified map. The map argument must either be a valid maplist index, or a map lump name that appears exactly once in the maplist.

For example, with the below maplist, `gotomap map01` would produce an error and do nothing, `gotomap map02` would go to Doom 2 MAP02, and `gotomap 3` would go to TNT MAP01.

```
1. doom2.wad MAP01
2. doom2.wad MAP02
3. tnt.wad MAP01
```

## `randmap`

Running this commands selects a random maplist entry and immediately goes to it.

# Maplist CVARs

## `sv_shufflemaplist`

Enabling this CVAR modifies the behavior of the maplist so that the next maplist entry is chosen at random instead of choosing the next entry in the linear order.

## `sv_emptyreset`

When this CVAR is enabled, the server will reset the current map (not the current maplist entry) when all players leave the server. If a lobby map is set, it will instead first change the current map to the lobby map.

# Voting

Servers may allow players to call a vote to change the current map.

## `sv_callvote_map`

Enabling this CVAR gives clients access to `callvote map <maplist index>`. A valid maplist index, as seen when printing the maplist with `maplist`, must be provided. If a map vote passes, play immediately proceeds to the specified maplist index.

## `sv_callvote_nextmap`

Enabling this CVAR gives clients access to `callvote nextmap`. If a nextmap vote passes, play immediately proceeds to the next map in the progression, following whatever the current method for determining the next map is.

## `sv_callvote_randmap`

Enabling this CVAR gives clients access to `callvote randmap`. If a randmap vote passes, the effect is the same as if the `randmap` command were run on the server.

# Examples