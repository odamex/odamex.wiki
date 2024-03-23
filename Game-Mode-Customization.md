Odamex supports extensive means of customizing game modes. When making a custom .cfg file to load, the format is `set sv_****` (unless otherwise noted). When making a list of variables in [Doomseeker](https://doomseeker.drdteam.org/), the format is `+sv_****`. Server variable settings fall into the following categories:

- `[bool]` means that the setting is a boolean, either `0/false` for off or `1/true` for on.
- `[float]` means that the setting is a number than can have one or more decimal places.
- `[int]` means that it's a whole number (no decimal places).
- `[string]` means that it's a text string (e.g., `"My website"`), and likely should be enclosed in quotation marks (especially if there are spaces present in your desired string).

## Core Server Settings
This is core settings like server name, passwords, website, MotD (Message of the Day), etc.

`rcon_password [string]`
<ul>
This is the password for remote access to protected server settings, bans, etc. The remote password is entered in the console when rcon access is desired.`
</ul>

## Compatibility Options
This is settings to help support older WADs, or to emulate older or newer physics.

`co_realactorheight [bool]`
<ul>
If false, actors have infinite height (like in Vanilla id Tech 1). If true, actors use their set height properties.<br/>
<br/>
Default is 0.
</ul>

## Gameplay Control
These control various gameplay settings.

`g_gametypename [string]`

This is a custom name for the game mode. If left blank, a default name is intuited based on other settings. Note that this name DOES NOT appear in any known server browser.

Default is an empty string.

`g_spawninv [string]`

Customize what inventory the player should spawn with. See the section below on "Spawn Inventory" for details. If you're looking for the setting that gives a player respawn invulnerability, this is where you do it.

Default is default.

`g_ctf_notouchreturn [bool]`

If set to true, the CTF flag no longer returns when you touch it, instead forcing you to wait for it to time out.

Default is 0.

`g_rounds [bool]`

Adds rounds to the current game mode.

- In Coop, enabling this allows you to limit the number of attempts in the map before the map is considered lost and the intermission is shown.
- In PvP game modes, the conditions under which you would normally win the game now only win a single round. After each round, the map resets to its original state for another around. The game is won based on round wins either through `g_roundlimit` for most wins after `n` rounds or `g_winlimit` once someone reaches `n` round wins.

Default is 0.

`g_sides [bool]`

Adds "sides to team game modes. This is quite context specific and currently only applies to certain game modes.

- In CTF, the game is turned into something called "Attack & Defend CTF".
  - In each round, one team is on defense, the other teams are on offense.
  - Teams that are on offense do not have a flag, instead they merely have a capture point. Their job is to capture the defender flag before time runs out.
  - Teams that are on defense have a flag, but have no objective to take. Their job is to defend the flag until time runs out.
  - Blue is always on defense first. Once the round is over, the next defender is red, then green (if enabled) then back to blue.

Default is 0.

`g_roundlimit [int]`

Number of total rounds the game can go on for before the game ends. Of note, this setting can also be used in Survival to limit the number of attempts the players have on a particular map.

Default is 0.

`g_lives [int]`

Number of lives a player has per round. A value of 0 is the same as infinite lives. When lives are > 0, the following additional win or loss conditions are enabled.

- In Coop, all players losing their lives results in a round/game loss for the entire server.
- In Deathmatch, the last player with lives left is the winner of the round/game.
- In Team Deathmatch, the last team with players who have lives left is the winner of the round/game.

Default is 0.

`g_lives_jointimer [int]`

Normally, when lives are enabled and this value is left at 0, you can't join the in-progress round or game. This variable gives you a little bit of leeway in that you _are_ allowed to join the game `n` seconds after the round or game starts.

Default is 0.

`g_winlimit [int]`

Number of round wins a player or team can have before the game is considered won.

Default is 0.

`g_winnerstays [bool]`

If enabled, the winner of the last round stays in the game, and the loser is spectated.

Default is 0.

`g_preroundtime [int]`

Sets the amount of time before the round starts that the players can run around jockeying for position.

Default is 5.

`g_postroundtime [int]`

Sets the amount of time after the round that a player can cool off from the previous round.

Default is 3.

`g_coopthingfilter [int]`

Remove Coop things from the map. Useful if the map you are playing is too generous with their coop loadouts. Values larger than 2 will default to 2.

- 0: All Coop things are retained.
- 1: Only Coop weapons are removed.
- 2: All Coop things are removed.

`g_resetinvonexit [int]`

Reset players to their starting inventory on level exist. Mostly useful for coop modes to prevent carrying an overpowering loadout from level to level. Can also be used in single-player.

Default is 0.

## Server Control
These control core gameplay and server mechanics.

`sv_gametype [int]`

Sets the baseline game mode:

- 0: Cooperative
  - The standard players versus monsters. Slay monsters and collect keys in the level to reach the exit.
- 1: Deathmatch
  - Free-for-all melee. Whoever gets the most kills in the game wins the match.
- 2: Team Deathmatch
  - Team melee. Players are put on a team, and whichever team gets the most combined kills in the game wins the match.
- 3: Capture The Flag
  - Objective-based team game mode. Take the enemy flag to your own flag stand to score a point.
- 4: Horde
  - Players work together to cull a limitless wave of monsters. Kill enough of them, and you can survive to fight another day.
    - Numbers higher than 4 will set it to Horde.

Default is 0.

`sv_allowcheats [bool]`

Whether or not to allow cheats in servers. This include original cheats like `idfa`, as well as the chasecam.

Default is 0.

`sv_allowjump [bool]`

Enable or disable jumping.

Default is 0.

`sv_freelook [bool]`

Controls whether or not players are allowed vertical viewpoint movement via their mice.

Default is 0.

`sv_friendlyfire [bool]`

When set, players can injure others on the same team. This applies to PvE and Team games, but not FFA gamemodes.

Default is 1.

`sv_scorelimit [int]`

The number of times a team must score the objective in a team-based gametype such as CTF.

Default is 5.

`sv_teamspawns [bool]`

Turns all team spawns into normal deathmatch spawns - in effect, turning the map into a TDM map.

Default is 1.

`sv_allowexit [bool]`

Allow exiting the level in all gamemodes.

Default is 1.

`sv_doubleammo [bool]`

Give out skill 1 and 5 double ammo drops regardless of difficulty.

Default is 0.

`sv_weapondamage [float]`

Scaler percentage to multiply player weapon damage by. It can be a maximum of 100.

Default is 1.

`sv_fraglimit [int]`

Number of frags (player kills) before a player or team wins the game. If it's set to 0, the match will be endless (unless `sv_timelimit` is set to a non-0 number).

Default is 0.

`sv_fastmonsters [bool]`

If enabled, monsters move at skill 5 speeds regardless of the skill set.

Default is 0.

`sv_monsterdamage [float]`

Scaler percentage to multiply monster weapon damage by.

Default is 1.

`sv_fragexitswitch [bool]`

When enabled, pressing the exit switch or crossing the exit line in a level will instantly kill you. Useful if you're playing deathmatch on co-op or Vanilla levels and don't want players to be able to leave.

Default is 0.

`sv_infiniteammo [bool]`

Turns on infinite ammo for all weapons.

Default is 0.

`sv_itemsrespawn [bool]`

Respawn all items on a timer when picked up.

Default is 0.

`sv_respawnsuper [bool]`

Enables invisibility or invulnerability powerup respawning.

Default is 0.

`sv_itemrespawntime [int]`

When item respawn is enabled, this controls how long it takes for items to respawn.

Doom and Odamex default is 30 seconds.

`sv_monstersrespawn [bool]`

If true, monsters will respawn after being killed regardless of the skill set, much like they do on skill 5.

Default is 0.

`sv_nomonsters [bool]`

Disable monsters appearing on the map. Note that some deathmatch maps have monsters in them, either on purpose or as a WAD-specific effect.

Default is 0.

`sv_monstershealth [float]`

Scaler percentage to multiply monster health by.

Default is 1.

`sv_skill [int]`

Skill setting to use in the game.

- 0: No things are spawned in the level at all.
- 1: I'm Too Young To Die - Easy monster and item layout, double ammo, halved player damage.
- 2: Hey Not Too Rough - Easy monster and item layout.
- 3: Hurt Me Plenty - Normal monster and item layout.
- 4: Ultra-violence - Hard monster and item layout.
- 5: Nightmare! - Hard monster and item layout, double Ammo, fast and respawning monsters, no cheats.

Default is 3.

`sv_timelimit [int]`

The number of minutes it takes for the game mode to end, if no other win condition has been hit. If 0, the match will never end (unless sv_fraglimit is set to a non-0 number).

Default is 0.

`sv_weaponstay [bool]`

Weapons stay where they are when picked up, instead of vanishing.

Default is 1.

`sv_keepkeys [bool]`

If a player dies and respawns, they keep all keys they had when they died.

Default is 0.

`sv_sharekeys [bool]`

If a player picks up a key, the key is immediately shared with everyone on the server.

Default is 0.

`sv_forcerespawn [bool]`

Force players into respawning when they die. Without this, players can stay dead as long as they like.

Default is 0.

`sv_forcerespawntime [int]`

Force players into respawning after the given timeout, in seconds.

Default is 30.

`sv_spawndelaytime [int]`

Prevent players from immediately respawning until this number of seconds has passed.

Default is 0.

`sv_unblockplayers [bool]`

When enabled, players who are friendly with each other can walk through each other, and their projectiles do not hit them.

Default is 0.

`sv_warmup [bool]`

Enable a 'warmup mode' before the match starts. When the game is in warmup, enough players must "ready up" in order for the match to start.

Default is 0.

`sv_warmup_autostart`

When warmup mode is in use, this is a fractional percentage - from 0.0 to 1.0 - for how many players need to warm up before the match starts.

Default is 1.

`sv_countdown [int]`

Number of seconds to wait before starting the game from warmup or restarting the game.

Default is 5.

### Voting
These change what kinds of votes players are able to cast.

`sv_callvote_map [bool]`
<ul>
Allow voting to change to a specific map.<br/>
<br/>
Default is 0.
</ul>

`sv_callvote_nextmap [bool]`
<ul>
Allow voting to change to the next map in the maplist. Note that for these votes to work, you need to have a maplist.<br/>
<br/>
Default is 0.
</ul>

`sv_callvote_randmap [bool]`
<ul>
Allow voting to change to a random map in the maplist. Note that for these votes to work, you need to have a maplist.<br/>
<br/>
Default is 0.
</ul>

`sv_callvote_restart [bool]`
<ul>
Allow voting to restart the current map.<br/>
<br/>
Default is 0.
</ul>

## Default Odamex Server Configuration

The following is what Odamex uses if a server is started with no configuration file or customization provided.
```
set sv_motd "Welcome to Odamex"
set sv_email email@domain.com
set sv_waddownload 0
set ctf_manualreturn 0
set ctf_flagathometoscore 1
set ctf_flagtimeout 10
set sv_ticbuffer 1

set sv_dmfarspawn 0

set sv_weapondrop 0
set sv_splashfactor 1

set sv_aircontrol 0.00390625

set sv_gravity 800
set co_globalsound 0
set co_fineautoaim 0

set co_zdoomsound 0
set co_zdoomphys 0
set co_removesoullimit 0
set co_novileghosts 0
set co_allowdropoff 0
set co_boomphys 0
set co_blockmapfix 0
set co_fixweaponimpacts 0
set co_nosilentspawns 0
set co_realactorheight 0

set sv_warmup 0
set g_horde_spawnfull_max 6
set g_horde_spawnfull_min 2
set g_horde_spawnempty_max 3
set g_horde_spawnempty_min 1
set g_horde_goalhp 8
set g_horde_maxtotalhp 10
set g_horde_mintotalhp 4

set g_horde_waves 5
set g_resetinvonexit 0
set g_coopthingfilter 0

set g_winnerstays 0

set g_winlimit 0
set g_lives_jointimer 0
set g_lives 0
set g_roundlimit 0
set g_sides 0
set g_rounds 0

set g_spawninv default
set g_gametypename
set sv_downloadsites
set sv_hostname "Untitled Odamex Server"
set sv_unblockplayers 0
set sv_spawndelaytime 0
set sv_forcerespawntime 30
set sv_forcerespawn 0
set sv_allowshowspawns 1
set sv_allowwidescreen 1
set sv_allowpwo 0
set sv_allowredscreen 1
set sv_allowmovebob 1
set sv_maxunlagtime 1
set sv_sharekeys 0
set sv_keepkeys 0

set sv_weaponstay 1
set sv_intermissionlimit 10
set sv_timelimit 0
set sv_skill 3
set sv_monstershealth 1

set sv_nomonsters 0
set sv_monstersrespawn 0
set sv_itemrespawntime 30
set sv_respawnsuper 0
set sv_itemsrespawn 0
set sv_infiniteammo 0
set sv_fragexitswitch 0
set sv_monsterdamage 1
set sv_fastmonsters 0
set sv_fraglimit 0
set sv_allowtargetnames 0
set sv_freelook 0

set sv_forcewater 0
set sv_weapondamage 1

set sv_doubleammo 0
set sv_allowjump 0
set sv_allowexit 1
set sv_allowcheats 0
set sv_playerbeacons 0

set sv_teamspawns 1

set sv_scorelimit 5
set sv_friendlyfire 1
set sv_gametype 0
set sv_teamsinplay 2
set sv_maxplayersperteam 3

set sv_maxplayers 4

set sv_maxclients 4
```