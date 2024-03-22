When making a custom .cfg file to load, the format is `set sv_****` (unless otherwise noted). When making a list of variables in [Doomseeker](https://doomseeker.drdteam.org/), the format is `+sv_****`. Server variable settings fall into the following categories:

- `[bool]` means that the setting is a boolean, either `0/false` for off or `1/true` for on.
- `[int]` means that it's a number.
- `[string]` means that it's a text string (e.g., `"My website"`), and likely should be enclosed in quotation marks (especially if there are spaces present in your desired string). 

## Core Server Settings
This is core settings like server name, passwords, website, MotD (Message of the Day), etc.

`rcon_password [string]`
>This is the password for remote access to protected server settings, bans, etc. The remote password is entered in the console when rcon access is desired.`

## Compatibility Options
This is settings to help support older WADs, or to emulate older or newer physics.

`co_realactorheight [bool]`
>If false, actors have infinite height (like in Vanilla id Tech 1). If true, actors use their set height properties.
>
>Default is 0.

## Gameplay Control
These control primary gameplay mechanics.

`sv_allowcheats [bool]`
>Whether or not to allow cheats in servers. This include original cheats like `idfa`, as well as the chasecam.
>
>Default is 0.

`sv_allowjump [bool]`
>Enable or disable jumping.
>
>Default is 0.

`sv_fragexitswitch [bool]`
>Instantly frag players that try to exit a level via switch, linedef crossing, or any other standard means. Useful if you're playing deathmatch on co-op or Vanilla levels and don't want players to be able to leave.
>
>Default is 0.

`sv_fraglimit [bool]`
>When this score is reached, a deathmatch game ends with a winner declared. If it's set to 0, the match will be endless (unless `sv_timelimit` is set to a non-0 number).
>
>Default is 0.

## Voting
These change what kinds of votes players are able to cast.

`sv_callvote_map [bool]`
>Allow voting to change to a specific map.
>
>Default is 0.

`sv_callvote_nextmap [bool]`
>Allow voting to change to the next map in the maplist. Note that for these votes to work, you need to have a maplist.
>
>Default is 0.

`sv_callvote_randmap [bool]`
>Allow voting to change to a random map in the maplist. Note that for these votes to work, you need to have a maplist.
>
>Default is 0.

`sv_callvote_restart [bool]`
>Allow voting to restart the current map.
>
>Default is 0.