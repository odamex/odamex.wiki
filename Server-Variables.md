When making a custom .cfg file to load, the format is `set sv_****` (unless otherwise noted). When making a list of variables in [Doomseeker](https://doomseeker.drdteam.org/), the format is `+sv_****`. Server variable settings fall into the following categories:

- `[bool]` means that the setting is a boolean, either `0/false` for off or `1/true` for on.
- `[byte]` is a whole number (integer) from 0-255.
- `[short]` is a whole number (integer) from 0-65535.
- `[number]` is a whole number that falls into neither of the prior categories.
- `[float]` is a number than can have one or more decimal places.
- `[string]` is a text string (e.g., `"My website"`), and likely should be enclosed in quotation marks (especially if there are spaces present in your desired string). 

## Client Variables

These are client variables set by clients (players) rather than server variables set by server administrators. These likely belong in a different page.

`chase_dist [short]`
<ul>
<em>Short, Default: 90, Min: -32768, Max: 32768, No Enable/Disable, Saved on the client</em><br/>
<br/>
Chase camera distance
</ul>

`chase_height [short]`
<ul>
<em>Short, Default: -8, Min: -32768, Max: 32768, No Enable/Disable, Saved on the client</em><br/>
<br/>
Height of chase camera
</ul>

`cl_centerbobonfire [bool]`
<ul>
<em>Boolean, Default: False, Saved on the client</em><br/>
<br/>
Centers the weapon bobbing when firing a weapon
</ul>

`cl_deathcam [bool]`
<ul>
<em>Boolean, Default: True, Saved on the client</em><br/>
<br/>
Dead player's view follows the actor who killed them
</ul>

`cl_movebob [float]`
<ul>
<em>Float, Default: 1.000000, Min: 0.000000, Max: 1.000000, No Enable/Disable, Saved on the client</em><br/>
<br/>
Adjust weapon and movement bobbing
</ul>

`cl_predictpickup [bool]`
<ul>
<em>Boolean, Default: True, Saved on the client</em><br/>
<br/>
Predict weapon pickups
</ul>

`cl_predictsectors [byte]`
<ul>
<em>Byte, Default: 1, Min: 0, Max: 2, No Enable/Disable, Saved on the client</em><br/>
<br/>
Move floors and ceilings immediately instead of waiting for confirmation, values are: // 0 - Don't predict any sectors // 1 - Predict all sectors based only on actor movements // 2 - Predict only sectors activated by you 
</ul>

`cl_waddownloaddir [string]`
<ul>
<em>String, No Enable/Disable, Saved on the client</em><br/>
<br/>
Set custom WAD download directory
</ul>

`co_allowdropoff [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server, Saved on the client</em><br/>
<br/>
Allow monsters can get pushed or thrusted off of ledges
</ul>

`co_blockmapfix [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server, Saved on the client</em><br/>
<br/>
Fix the blockmap collision bug
</ul>

`co_boomphys [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server, Saved on the client</em><br/>
<br/>
Use a finer-grained, faster, and more accurate test for actors, sectors and lines
</ul>

`co_fineautoaim [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server, Saved on the client</em><br/>
<br/>
Increase precision of vertical auto-aim
</ul>

`co_fixweaponimpacts [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server, Saved on the client</em><br/>
<br/>
Corrected behavior for impact of projectiles and bullets on surfaces
</ul>

`co_globalsound [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server, Saved on the client</em><br/>
<br/>
Make pickup sounds global
</ul>

`co_nosilentspawns [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server, Saved on the client</em><br/>
<br/>
Turns off the west-facing silent spawns vanilla bug
</ul>

`co_novileghosts [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server, Saved on the client</em><br/>
<br/>
Disables vanilla's ghost monster quirk that lets Arch-viles resurrect crushed monsters as unshootable ghosts
</ul>

`co_realactorheight [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server, Saved on the client</em><br/>
<br/>
Enable/Disable infinitely tall actors
</ul>

`co_removesoullimit [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server, Saved on the client</em><br/>
<br/>
Allows pain elementals to still spawn lost souls if more than 20 are present
</ul>

`co_zdoomphys [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server, Saved on the client</em><br/>
<br/>
Enable/disable ZDoom-based gravity and physics interactions
</ul>

`co_zdoomsound [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server, Saved on the client</em><br/>
<br/>
Enable sound attenuation curve + attenuation of switch sounds with distance
</ul>

`configver [string]`
<ul>
<em>String, Default: "010040", No Enable/Disable, Saved on the server, Saved on the client</em>
</ul>

`ctf_flagathometoscore [bool]`
<ul>
<em>Boolean, Default: True, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Team flag must be at home pedestal for any captures of an enemy flag returned to said pedestal to count as a point
</ul>

`ctf_flagtimeout [byte]`
<ul>
<em>Byte, Default: 10, Min: 0, Max: 255, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Time for a dropped flag to be returned automatically to its home base
</ul>

`ctf_manualreturn [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Flags dropped must be returned manually
</ul>

`debug_disconnect [bool]`
<ul>
<em>Boolean, Default: False, Saved on the client</em><br/>
<br/>
Show source file:line where a disconnect happens
</ul>

`developer [bool]`
<ul>
<em>Boolean, Default: False</em><br/>
<br/>
Debugging mode
</ul>

`g_coopthingfilter [byte]`
<ul>
<em>Byte, Default: 0, Min: 0, Max: 2, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Removes cooperative things of the map. Values are: // 0 - All Coop things are retained (default). // 1 - Only Coop weapons are removed. // 2 - All Coop things are removed.
</ul>

`g_ctf_notouchreturn [bool]`
<ul>
<em>Boolean, Default: False, Latched, Saved on the server</em><br/>
<br/>
Prevents touch-return of the flag, forcing the player to wait for it to timeout
</ul>

`g_gametypename [string]`
<ul>
<em>String, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
A custom name for the gametype. If blank, a default name is used based on currently set cvars.
</ul>

`g_horde_goalhp [float]`
<ul>
<em>Float, Default: 8.000000, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Goal health multiplier for a given round
</ul>

`g_horde_maxtotalhp [float]`
<ul>
<em>Float, Default: 10.000000, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Multiplier for maximum spawned health at a time
</ul>

`g_horde_mintotalhp [float]`
<ul>
<em>Float, Default: 4.000000, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Multiplier for minimum spawned health at a time
</ul>

`g_horde_spawnempty_max [number]`
<ul>
<em>Number, Default: 3, Min: 1, Max: 60, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Maximum number of seconds it takes to spawn a monster in an empty horde map
</ul>

`g_horde_spawnempty_min [number]`
<ul>
<em>Number, Default: 1, Min: 1, Max: 60, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Minimum number of seconds it takes to spawn a monster in an empty horde map
</ul>

`g_horde_spawnfull_max [number]`
<ul>
<em>Number, Default: 6, Min: 1, Max: 60, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Maximum number of seconds it takes to spawn a monster in a full horde map
</ul>

`g_horde_spawnfull_min [number]`
<ul>
<em>Number, Default: 2, Min: 1, Max: 60, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Minimum number of seconds it takes to spawn a monster in a full horde map
</ul>

`g_horde_waves [number]`
<ul>
<em>Number, Default: 5, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Number of horde waves per map
</ul>

`g_lives [number]`
<ul>
<em>Number, Default: 0, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Number of lives a player has before they can no longer respawn - this can result in a game loss depending on the gametype
</ul>

`g_lives_jointimer [number]`
<ul>
<em>Number, Default: 0, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
When players have limited lives, this is the number of seconds after the round or game started that new players can join - if set to zero, players need to queue and wait until the next round to join
</ul>

`g_postroundtime [number]`
<ul>
<em>Number, Default: 3, No Enable/Disable, Saved on the server</em><br/>
<br/>
Amount of time after a round before the next round/endgame
</ul>

`g_preroundreset [number]`
<ul>
<em>Number, Default: 0, Min: 0, Max: 1, Saved on the server</em><br/>
<br/>
After preround is over, reset the map one last time.
</ul>

`g_preroundtime [number]`
<ul>
<em>Number, Default: 5, No Enable/Disable, Saved on the server</em><br/>
<br/>
Amount of time before a round where you can't shoot
</ul>

`g_resetinvonexit [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Always reset players to their starting inventory on level exit
</ul>

`g_roundlimit [number]`
<ul>
<em>Number, Default: 0, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Number of total rounds the game can go on for before the game ends
</ul>

`g_rounds [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server</em><br/>
<br/>
Turns on rounds - if enabled, reaching the gametype's win condition only wins a single round, and a player or team must win a certain number of rounds to win the game
</ul>

`g_sides [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server</em><br/>
<br/>
Turns on offensive vs defensive sides for team-based game modes - teams on offense don't have to defend any team objective, teams on defense win if time expires, and if rounds are enabled the team on defense changes every round
</ul>

`g_spawninv [string]`
<ul>
<em>String, Default: "default", Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
The default inventory a player should spawn with. See the "spawninv" console command.
</ul>

`g_winlimit [number]`
<ul>
<em>Number, Default: 0, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Number of times a round must be won before a player or team wins the game
</ul>

`g_winnerstays [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server</em><br/>
<br/>
After a match winners stay in the game, losers get spectated.
</ul>

`join_password [string]`
<ul>
<em>String, No Enable/Disable, Saved on the server</em><br/>
<br/>
Clients can connect if they have this password
</ul>

`language [string]`
<ul>
<em>String, Default: "auto", No Enable/Disable, Saved on the server, Saved on the client</em><br/>
<br/>
Language to use for ingame strings
</ul>

`log_fulltimestamps [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Extended timestamp info (dd/mm/yyyy hh:mm:ss)
</ul>

`log_packetdebug [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Print debugging messages for each packet sent
</ul>

`lookspring [bool]`
<ul>
<em>Boolean, Default: True, Saved on the client</em><br/>
<br/>
Generate centerview when mlook encountered
</ul>

`net_rcvbuf [number]`
<ul>
<em>Number, Default: 131072, Min: 1500, Max: 268435456, No Enable/Disable, Saved on the server, Saved on the client</em><br/>
<br/>
Net receive buffer size in bytes
</ul>

`net_sndbuf [number]`
<ul>
<em>Number, Default: 131072, Min: 1500, Max: 268435456, No Enable/Disable, Saved on the server, Saved on the client</em><br/>
<br/>
Net send buffer size in bytes
</ul>

`port [number]`
<ul>
<em>Number, Default: 0, Can't be set, No Enable/Disable</em><br/>
<br/>
Display currently used network port number
</ul>

`r_softinvulneffect [bool]`
<ul>
<em>Boolean, Default: True, Saved on the client</em><br/>
<br/>
Change invuln to enable light googles and invert the pallete on the weapon sprite only.
</ul>

`rcon_password [string]`
<ul>
<em>String, No Enable/Disable, Saved on the server</em><br/>
<br/>
Remote console password
</ul>

`sv_aircontrol [float]`
<ul>
<em>Float, Default: 0.003906, Min: 0.000000, Max: 32768.000000, Servers tell clients when changed, No Enable/Disable, Saved on the server, Saved on the client</em><br/>
<br/>
How much control the player has in the air
</ul>

`sv_allowcheats [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Allow usage of cheats in all game modes
</ul>

`sv_allowexit [bool]`
<ul>
<em>Boolean, Default: True, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Allow use of Exit switch/teleports in all game modes
</ul>

`sv_allowjump [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Allows players to jump when set in all game modes
</ul>

`sv_allowmovebob [bool]`
<ul>
<em>Boolean, Default: True, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Allow weapon & view bob changing
</ul>

`sv_allowpwo [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Allow clients to set their preferences for automatic weapon switching
</ul>

`sv_allowredscreen [bool]`
<ul>
<em>Boolean, Default: True, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Allow clients to adjust amount of red pain screen intensity
</ul>

`sv_allowshowspawns [bool]`
<ul>
<em>Boolean, Default: True, Servers tell clients when changed, Latched, Saved on the server</em><br/>
<br/>
Allow clients to see spawn points as particle fountains
</ul>

`sv_allowtargetnames [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
When set, names of players appear in the FOV
</ul>

`sv_allowwidescreen [bool]`
<ul>
<em>Boolean, Default: True, Servers tell clients when changed, Latched, Saved on the server</em><br/>
<br/>
Allow clients to use true widescreen
</ul>

`sv_banfile [string]`
<ul>
<em>String, Default: "banlist.json", No Enable/Disable, Saved on the server</em><br/>
<br/>
Default file to save and load the banlist.
</ul>

`sv_banfile_reload [number]`
<ul>
<em>Number, Default: 0, Min: 0, Max: 86400, No Enable/Disable, Saved on the server</em><br/>
<br/>
Number of seconds to wait between automatically loading the banlist.
</ul>

`sv_callvote_coinflip [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Clients can flip a coin.
</ul>

`sv_callvote_forcespec [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Clients can vote to force a player to spectate.
</ul>

`sv_callvote_forcestart [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Clients can vote to force the match to start.
</ul>

`sv_callvote_fraglimit [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Clients can vote a new fraglimit.
</ul>

`sv_callvote_kick [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Clients can votekick other players.
</ul>

`sv_callvote_map [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Clients can vote to switch to a specific map from the server's maplist.
</ul>

`sv_callvote_nextmap [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Clients can vote on progressing to the next map.
</ul>

`sv_callvote_randcaps [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Clients can vote to force the server to pick two players from the pool of ingame players and force-spectate everyone else.
</ul>

`sv_callvote_randmap [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Clients can vote to switch to a random map from the server's maplist.
</ul>

`sv_callvote_randpickup [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Clients can vote to force the server to pick a certian number of players from the pool of ingame players and force-spectate everyone else.
</ul>

`sv_callvote_restart [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Clients can vote to reload the current map.
</ul>

`sv_callvote_scorelimit [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Clients can vote a new scorelimit.
</ul>

`sv_callvote_timelimit [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Clients can vote a new timelimit.
</ul>

`sv_clientcount [byte]`
<ul>
<em>Byte, Default: 0, Can't be set, No Enable/Disable</em><br/>
<br/>
Set to the number of connected players (for scripting)
</ul>

`sv_countdown [byte]`
<ul>
<em>Byte, Default: 5, Min: 0, Max: 60, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Number of seconds to wait before starting the game from warmup or restarting the game.
</ul>

`sv_curmap [string]`
<ul>
<em>String, Can't be set, No Enable/Disable</em><br/>
<br/>
Set to the last played map
</ul>

`sv_dmfarspawn [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server</em><br/>
<br/>
EXPERIMENTAL: When enabled in DM, players will spawn at the farthest point from each other.
</ul>

`sv_doubleammo [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Give double ammo regardless of difficulty
</ul>

`sv_download_test [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Experimental download optimization testing
</ul>

`sv_downloadsites [string]`
<ul>
<em>String, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
A list of websites to download WAD files from, separated by spaces
</ul>

`sv_email [string]`
<ul>
<em>String, Default: "email@domain.com", Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Administrator email address
</ul>

`sv_emptyfreeze [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Freezes the game state when there are no players
</ul>

`sv_emptyreset [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Reloads the current map when all players leave
</ul>

`sv_endmapscript [string]`
<ul>
<em>String, No Enable/Disable, Saved on the server</em><br/>
<br/>
Script to run at end of each map (e.g. to choose next map)
</ul>

`sv_fastmonsters [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Monsters are at nightmare speed
</ul>

`sv_flooddelay [float]`
<ul>
<em>Float, Default: 1.500000, Min: 0.000000, Max: 10.000000, No Enable/Disable, Saved on the server</em><br/>
<br/>
Chat flood protection time (in seconds)
</ul>

`sv_forcerespawn [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Force a player to respawn
</ul>

`sv_forcerespawntime [short]`
<ul>
<em>Short, Default: 30, Min: 0, Max: 32768, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Force a player to respawn after a set amount of time (in seconds)
</ul>

`sv_forcewater [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Makes water more realistic (boom maps at the moment)
</ul>

`sv_fragexitswitch [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
When enabled, exit switch will kill the player who flips it
</ul>

`sv_fraglimit [short]`
<ul>
<em>Short, Default: 0, Min: 0, Max: 65536, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Sets the amount of frags a player can accumulate before the game ends
</ul>

`sv_freelook [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Allow Looking up and down
</ul>

`sv_friendlyfire [bool]`
<ul>
<em>Boolean, Default: True, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
When set, players can injure others on the same team, it is ignored in deathmatch
</ul>

`sv_gametype [byte]`
<ul>
<em>Byte, Default: 0, Min: 0, Max: 4, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Sets the game mode, values are: // 0 = Cooperative // 1 = Deathmatch // 2 = Team Deathmatch // 3 = Capture The Flag // 4 = Horde 
</ul>

`sv_globalspectatorchat [bool]`
<ul>
<em>Boolean, Default: True, Saved on the server</em><br/>
<br/>
Players can see spectator chat
</ul>

`sv_gravity [short]`
<ul>
<em>Short, Default: 800, Min: 0, Max: 32768, Servers tell clients when changed, No Enable/Disable, Saved on the server, Saved on the client</em><br/>
<br/>
Gravity of the environment
</ul>

`sv_hostname [string]`
<ul>
<em>String, Default: "Untitled Odamex Server", Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Server name to appear on masters, clients and launchers
</ul>

`sv_infiniteammo [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Infinite ammo for all players
</ul>

`sv_intermissionlimit [short]`
<ul>
<em>Short, Default: 10, Min: 0, Max: 60, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Sets the time limit for the intermission to end (in seconds).
</ul>

`sv_itemrespawntime [short]`
<ul>
<em>Short, Default: 30, Min: 0, Max: 500, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
If sv_itemsrespawn is set, items will respawn after this time (in seconds)
</ul>

`sv_itemsrespawn [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server</em><br/>
<br/>
Items will respawn after a fixed period, see sv_itemrespawntime
</ul>

`sv_keepkeys [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Keep keys on death
</ul>

`sv_loopepisode [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Determines whether Doom 1 episodes carry over
</ul>

`sv_maxclients [byte]`
<ul>
<em>Byte, Default: 4, Min: 2, Max: 255, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Maximum clients that can connect to a server
</ul>

`sv_maxcorpses [short]`
<ul>
<em>Short, Default: 200, Min: 0, Max: 65536, No Enable/Disable, Saved on the server</em><br/>
<br/>
Maximum corpses to appear on map
</ul>

`sv_maxplayers [byte]`
<ul>
<em>Byte, Default: 4, Min: 2, Max: 255, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Maximum players that can join the game, the rest are spectators
</ul>

`sv_maxplayersperteam [byte]`
<ul>
<em>Byte, Default: 3, Min: 0, Max: 255, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Maximum number of players that can be on a team (0 means unlimited)
</ul>

`sv_maxrate [number]`
<ul>
<em>Number, Default: 200, Min: 7, Max: 100000, No Enable/Disable, Saved on the server</em><br/>
<br/>
Forces clients to be on or below this rate
</ul>

`sv_maxunlagtime [float]`
<ul>
<em>Float, Default: 1.000000, Min: 0.000000, Max: 1.000000, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Cap the maxiumum time allowed for player reconciliation (in seconds)
</ul>

`sv_monsterdamage [float]`
<ul>
<em>Float, Default: 1.000000, Min: 0.000000, Max: 100.000000, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Amount to multiply monster weapon damage by
</ul>

`sv_monstershealth [float]`
<ul>
<em>Float, Default: 1.000000, Min: 0.000000, Max: 100.000000, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Amount to multiply monster health by
</ul>

`sv_monstersrespawn [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Monsters will respawn after a period of time
</ul>

`sv_motd [string]`
<ul>
<em>String, Default: "Welcome to Odamex", Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Message Of The Day to display to clients upon connecting
</ul>

`sv_natport [short]`
<ul>
<em>Short, Default: 0, Min: 0, Max: 65536, No Enable/Disable, Saved on the server</em><br/>
<br/>
NAT firewall workaround, this is a port number
</ul>

`sv_nextmap [string]`
<ul>
<em>String, Can't be set, No Enable/Disable</em><br/>
<br/>
Set to the next map to be played
</ul>

`sv_nomonsters [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server</em><br/>
<br/>
No monsters will be present
</ul>

`sv_playerbeacons [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server</em><br/>
<br/>
When enabled, print player beacons in WDL events.This will take effect on map change.
</ul>

`sv_respawnsuper [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server</em><br/>
<br/>
Allows Invisibility/Invulnerability spheres from respawning (need sv_itemsrespawn set to 1)
</ul>

`sv_scorelimit [byte]`
<ul>
<em>Byte, Default: 5, Min: 0, Max: 255, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Game ends when team score is reached in Teamplay/CTF
</ul>

`sv_sharekeys [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Share keys found to every player.
</ul>

`sv_shufflemaplist [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Randomly shuffle the maplist
</ul>

`sv_skill [byte]`
<ul>
<em>Byte, Default: 3, Min: 0, Max: 7, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Sets the skill level, values are: // 0 - No things mode // 1 - I'm Too Young To Die // 2 - Hey, Not Too Rough // 3 - Hurt Me Plenty // 4 - Ultra-Violence // 5 - Nightmare
</ul>

`sv_spawndelaytime [float]`
<ul>
<em>Float, Default: 0.000000, Min: 0.000000, Max: 32768.000000, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Force a player to wait a period (in seconds) before respawning
</ul>

`sv_splashfactor [float]`
<ul>
<em>Float, Default: 1.000000, Min: 0.010000, Max: 100.000000, Servers tell clients when changed, No Enable/Disable, Saved on the server, Saved on the client</em><br/>
<br/>
Rocket explosion thrust effect?
</ul>

`sv_startmapscript [string]`
<ul>
<em>String, No Enable/Disable, Saved on the server</em><br/>
<br/>
Script to run at start of each map (e.g. to override cvars)
</ul>

`sv_teamsinplay [byte]`
<ul>
<em>Byte, Default: 2, Min: 2, Max: 3, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Teams that are enabled
</ul>

`sv_teamspawns [bool]`
<ul>
<em>Boolean, Default: True, Servers tell clients when changed, Latched, Saved on the server</em><br/>
<br/>
When disabled, treat team spawns like normal deathmatch spawns in Teamplay/CTF
</ul>

`sv_ticbuffer [bool]`
<ul>
<em>Boolean, Default: True, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Buffer controller input from players experiencing sudden latency spikes for smoother movement
</ul>

`sv_timelimit [float]`
<ul>
<em>Float, Default: 0.000000, Min: 0.000000, Max: 1440.000000, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Sets the time limit for the game to end (in minutes)
</ul>

`sv_unblockplayers [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server</em><br/>
<br/>
Allows players to walk through other players, and player projectiles to pass through teammates.
</ul>

`sv_upnp [bool]`
<ul>
<em>Boolean, Default: True, Saved on the server</em><br/>
<br/>
Enable UPnP support
</ul>

`sv_upnp_description [string]`
<ul>
<em>String, No Enable/Disable, Saved on the server</em><br/>
<br/>
Router-side description of port mapping
</ul>

`sv_upnp_discovertimeout [number]`
<ul>
<em>Number, Default: 2000, Min: 500, Max: 10000, No Enable/Disable, Saved on the server</em><br/>
<br/>
UPnP Router discovery timeout
</ul>

`sv_upnp_externalip [string]`
<ul>
<em>String, Can't be set, No Enable/Disable</em><br/>
<br/>
Set to the router IP address
</ul>

`sv_upnp_internalip [string]`
<ul>
<em>String, Can't be set, No Enable/Disable</em><br/>
<br/>
Set to the local machine IP address
</ul>

`sv_usemasters [bool]`
<ul>
<em>Boolean, Default: True, Saved on the server</em><br/>
<br/>
Advertise on master servers
</ul>

`sv_vote_countabs [bool]`
<ul>
<em>Boolean, Default: True, Saved on the server</em><br/>
<br/>
Count absent voters as 'no' if the vote timer runs out.
</ul>

`sv_vote_majority [float]`
<ul>
<em>Float, Default: 0.500000, Min: 0.000000, Max: 1.000000, No Enable/Disable, Saved on the server</em><br/>
<br/>
Ratio of yes votes needed for vote to pass.
</ul>

`sv_vote_speccall [bool]`
<ul>
<em>Boolean, Default: True, Saved on the server</em><br/>
<br/>
Spectators are allowed to callvote.
</ul>

`sv_vote_specvote [bool]`
<ul>
<em>Boolean, Default: True, Saved on the server</em><br/>
<br/>
Spectators are allowed to vote.
</ul>

`sv_vote_timelimit [number]`
<ul>
<em>Number, Default: 30, Min: 0, Max: 120, No Enable/Disable, Saved on the server</em><br/>
<br/>
Amount of time a vote takes in seconds.
</ul>

`sv_vote_timeout [number]`
<ul>
<em>Number, Default: 60, Min: 0, Max: 600, No Enable/Disable, Saved on the server</em><br/>
<br/>
Timeout between votes in seconds.
</ul>

`sv_waddownload [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Allow downloading of WAD files from this server
</ul>

`sv_waddownloadcap [number]`
<ul>
<em>Number, Default: 200, Min: 7, Max: 100000, No Enable/Disable, Saved on the server</em><br/>
<br/>
Cap wad file downloading to a specific rate
</ul>

`sv_warmup [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server</em><br/>
<br/>
Enable a 'warmup mode' before the match starts.
</ul>

`sv_warmup_autostart [float]`
<ul>
<em>Float, Default: 1.000000, Min: 0.000000, Max: 1.000000, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Ratio of players needed for warmup to automatically start the game.
</ul>

`sv_weapondamage [float]`
<ul>
<em>Float, Default: 1.000000, Min: 0.000000, Max: 100.000000, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Amount to multiply player weapon damage by
</ul>

`sv_weapondrop [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Enable/disable weapon drop.
</ul>

`sv_weaponstay [bool]`
<ul>
<em>Boolean, Default: True, Servers tell clients when changed, Latched, Saved on the server</em><br/>
<br/>
Weapons stay after pickup
</ul>

`waddirs [string]`
<ul>
<em>String, No Enable/Disable, Saved on the server, Saved on the client</em><br/>
<br/>
Allow custom WAD directories to be specified
</ul>