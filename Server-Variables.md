**Note:** We try to keep this page up to date, but if you want a list that is guaranteed to be so, run the `cvardoc` command in the latest version of Odasrv to generate `odasrv_cvardoc.html`.

When making a custom .cfg file to load, the format is `set sv_****`. When making a list of variables in [Doomseeker](https://doomseeker.drdteam.org/), the format is `+sv_****`. Server variable values fall into the following categories:

- `[bool]` means that the setting is a boolean, either `0/false` for off or `1/true` for on.
- `[byte]` is a whole number (integer) from 0-255.
- `[short]` is a whole number (integer) from 0-65535.
- `[number]` is a whole number that falls into neither of the prior categories.
- `[float]` is a number that can have one a decimal point.
- `[string]` is a text string (e.g., `"My website"`), and likely should be enclosed in quotation marks (especially if there are spaces present in your desired string) If you want new lines/returns in your text strings, you use the `\n` escape character. E.g., `"My website:\nhttps://odamex.net"`. 

## Client Variables

These are client variables set by clients (players), though some of them can be set and used by server administrators for their servers.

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
Move floors and ceilings immediately instead of waiting for confirmation, values are:

* 0 - Don't predict any sectors
* 1 - Predict all sectors based only on actor movements
* 2 - Predict only sectors activated by you 
</ul>

`cl_waddownloaddir [string]`
<ul>
<em>String, No Enable/Disable, Saved on the client</em><br/>
<br/>
Set custom WAD download directory
</ul>

`language [string]`
<ul>
<em>String, Default: "auto", No Enable/Disable, Saved on the server, Saved on the client</em><br/>
<br/>
Language to use for ingame strings
</ul>

`lookspring [bool]`
<ul>
<em>Boolean, Default: True, Saved on the client</em><br/>
<br/>
Generate centerview when mlook encountered
</ul>

`r_softinvulneffect [bool]`
<ul>
<em>Boolean, Default: True, Saved on the client</em><br/>
<br/>
Change invuln to enable light googles and invert the pallete on the weapon sprite only.
</ul>

`waddirs [string]`
<ul>
<em>String, No Enable/Disable, Saved on the server, Saved on the client</em><br/>
<br/>
Allow custom WAD directories to be specified.
</ul>

## Core Server Settings

These are core settings like server name, passwords, website, MotD (Message of the Day), etc.

`join_password [string]`
<ul>
<em>String, No Enable/Disable, Saved on the server</em><br/>
<br/>
Clients can connect if they have this password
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

`rcon_password [string]`
<ul>
<em>String, No Enable/Disable, Saved on the server</em><br/>
<br/>
Remote console password. The remote password is entered in the console when rcon access is desired.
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

`sv_flooddelay [float]`
<ul>
<em>Float, Default: 1.500000, Min: 0.000000, Max: 10.000000, No Enable/Disable, Saved on the server</em><br/>
<br/>
Chat flood protection time (in seconds)
</ul>

`sv_hostname [string]`
<ul>
<em>String, Default: "Untitled Odamex Server", Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Server name to appear on masters, clients and launchers
</ul>

`sv_maxclients [byte]`
<ul>
<em>Byte, Default: 4, Min: 2, Max: 255, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Maximum clients that can connect to a server
</ul>

`sv_maxplayers [byte]`
<ul>
<em>Byte, Default: 4, Min: 2, Max: 255, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Maximum players that can join the game. The rest are spectators.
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

`sv_ticbuffer [bool]`
<ul>
<em>Boolean, Default: True, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Buffer controller input from players experiencing sudden latency spikes for smoother movement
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

## Maplist CVARs

For a detailed overview of all map-related commands, see [[The Maplist]].

`sv_emptyreset [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Reloads the current map when all players leave
</ul>

`sv_shufflemaplist [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Randomly shuffle the maplist
</ul>

## Compatibility Variables

These are settings to help support older WADs, or to emulate older or newer physics.

`co_allowdropoff [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server, Saved on the client</em><br/>
<br/>
Allow monsters to get pushed or thrusted off of ledges
</ul>

`co_avoidhazards [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server, Saved on the client</em><br/>
<br/>
Use MBF monster_avoid_hazards behavior -- monsters will avoid some damaging sectors and crushers.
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

`co_mbfphys [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server, Saved on the client</em><br/>
<br/>
Use MBF's movement code. Fixes Mancubus fireball clipping and linedef skips.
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

`co_friend_distance [number]`
<ul>
<em>Number, Default: 128, Min: 0, Max: 2048, Servers tell clients when changed, No Enable/Disable, Saved on the server, Saved on the client</em><br/>
<br/>
Use MBF distfriend behavior -- friendlies will try to maintain this distance in mapblocks.
</ul>

`co_friend_helpertype [string]`
<ul>
<em>String, Default: "", No Enable/Disable, Saved on the server, Saved on the client</em><br/>
<br/>
Name of the actor type to spawn as a helper.
// Spawnable actors can be found using the ccmd `dumpactors`
// If empty, it uses the defined default friend in Dehacked (BEX).
// If the actor name can't be found, an MBF helper dog will be spawned
</ul>

`co_friend_ledgejumping [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server, Saved on the client</em><br/>
<br/>
Use MBF dog_jumping behavior -- friendly monsters will drop off high ledges if the target is immediately on the other side.
</ul>

`co_friend_playerhelpers [number]`
<ul>
<em>Number, Default: 0, Min: 0, Max: 64, Servers tell clients when changed, No Enable/Disable, Saved on the server, Saved on the client</em><br/>
<br/>
Use MBF player_helpers behavior -- amount of friendly things to spawn at map start.
// If in an online game, dogs spawn only once on map start per helper per player.
// The helper type is defined in BEX or through the cvar co_friend_helpertype
</ul>

`co_globalsound [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server, Saved on the client</em><br/>
<br/>
Make pickup sounds global
</ul>

`co_helpfriends [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server, Saved on the client</em><br/>
<br/>
Use MBF help_friends behavior -- monsters will help friends under 50% health.
</ul>

`co_mbfphys [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server, Saved on the client</em><br/>
<br/>
Use MBF's movement code. Fixes mancubus fireball clipping and linedef skips.
</ul>

`co_monsterbacking [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server, Saved on the client</em><br/>
<br/>
Use MBF monster_backing behavior -- monsters can strafe or retreat.
</ul>

`co_monsterfriction [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server, Saved on the client</em><br/>
<br/>
Use MBF monster_friction behavior -- monster movement is affected by ice and sludge.
</ul>

`co_monsterclimbsteep [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server, Saved on the client</em><br/>
<br/>
Use MBF monkeys behavior -- monsters will step up or down to 24 units.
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

`co_pursuit [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server, Saved on the client</em><br/>
<br/>
Use MBF comp_pursuit behavior -- monsters will change targets if their current target is out of sight and a new valid target is in sight.
</ul>

`co_realactorheight [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server, Saved on the client</em><br/>
<br/>
If false, actors have infinite height (like in Vanilla id Tech 1). If true, actors use their set height properties.
</ul>

`co_removesoullimit [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server, Saved on the client</em><br/>
<br/>
Allows pain elementals to still spawn lost souls if more than 20 are present
</ul>

`co_staylift [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server, Saved on the client</em><br/>
<br/>
Use MBF comp_staylift behavior -- monsters will try to stay on the same lift their target is on.
</ul>

`co_zdoomammo [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server, Saved on the client</em><br/>
<br/>
Enable/disable ZDoom 1.23b33-based ammo checks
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

## CTF Variables

Server-set variables specific to the CTF gametype.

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

`g_ctf_notouchreturn [bool]`
<ul>
<em>Boolean, Default: False, Latched, Saved on the server</em><br/>
<br/>
Prevents touch-return of the flag, forcing the player to wait for it to timeout
</ul>

## Gameplay Variables

These variables control various gameplay settings and playstyle tweaks.

`g_thingfilter [byte]`
<ul>
<em>Byte, Default: 0, Min: 0, Max: 3, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Removes cooperative things of the map. Values are:

* 0 - All Coop things are retained (default).
* 1 - Only Coop weapons are removed.
* 2 - All Coop things are removed.
* 3 - All pickupable things are removed.
</ul>

`g_gametypename [string]`
<ul>
<em>String, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
A custom name for the gametype. If blank, a default name is used based on currently set cvars.
</ul>

`g_horde_extralife [float]`
<ul>
<em>Float, Default: 0, Min: 0, Max: 4, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Chance to spawn an `extra life powerup` in Horde.
The value is the chance this spawns when a powerup is awarded, capped at 4x as likely.
If `g_lives` isn't greater than 0, this cvar has no effect.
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

`g_horde_resurrect [float]`
<ul>
<em>Float, 0, Min: 0, Max: 4, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Chance to spawn a `resurrect teammate powerup` in Horde.
The value is the chance this spawns when a powerup is awarded, capped at 4x as likely.
If `g_lives` isn't greater than 0, this cvar has no effect.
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
The default inventory a player should spawn with. See the "spawninv" console command. For example, "default invul:6 berserk" grants all players 6 seconds of invincibility and a Berserk at spawn.<br/><br/>Note that using this will remove all ammo and weapons from player inventory! If you want to avoid this, append "default" after "g_spawninv", like <code>g_spawninv "default Cells:50"</code>.<br/><br/>The following may be given as values:

* Bullets:[number]
* Cells:[number]
* Rockets:[number]
* Shells:[number]
* backpack (gives no ammo!)
* berserk (does not give Fist!)
  * NOTE: Giving weapons does not give ammo! This also doesn't autoselect weapons for players at start.
  * To combine weapons, format it as unseparated characters, e.g. `g_spawninv "Bullets:50 weapons:12"` would give Pistol start equipment.
* weapons:1 (Fist)
* weapons:2 (Pistol)
* weapons:3 (Shotgun)
* weapons:4 (Chaingun)
* weapons:5 (Rocket Launcher)
* weapons:6 (Plasma Gun)
* weapons:7 (BFG9000)
* weapons:A (Chainsaw)
* weapons:C (Super Shotgun)
* rweapon:*
  * This works similarly to `weapons:`, but instead of giving weapons, it autoselects this weapon for players at start. So for a true pistol start (without using the "default" keyword), you would do `g_spawninv "Bullets:50 rweapon:2 weapons:12"`. Note that if you use `rweapon` for a weapon you don't give with `weapons`, players will only have this weapon for as long as they don't switch out.
* armor1:[number]
* armor2:[number]
* health:[number]
* invul:[number] (how long in seconds players have invulnerability at map start)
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

## Server Variables

These variables control core gameplay mechanics.

`sv_aircontrol [float]`
<ul>
<em>Float, Default: 0.00390625, Min: 0.000000, Max: 32768.000000, Servers tell clients when changed, No Enable/Disable, Saved on the server, Saved on the client</em><br/>
<br/>
How much control the player has in the air
</ul>

`sv_allowcheats [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Allow usage of cheats in all game modes. This include original cheats like `idfa`, as well as the chasecam.
</ul>

`sv_allowexit [bool]`
<ul>
<em>Boolean, Default: True, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Allow use of Exit switch/teleports in all game modes
</ul>

`sv_allowfov [bool]`
<ul>
<em>Boolean, Default: True, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
Allow clients to set their field of view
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

`sv_countdown [byte]`
<ul>
<em>Byte, Default: 5, Min: 0, Max: 60, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Number of seconds to wait before starting the game from warmup or restarting the game.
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

`sv_emptyfreeze [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Freezes the game state when there are no players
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
When enabled, pressing the exit switch or crossing the exit line in a level will instantly kill you. Useful if you're playing deathmatch on co-op or Vanilla levels and don't want players to be able to leave.
</ul>

`sv_fraglimit [short]`
<ul>
<em>Short, Default: 0, Min: 0, Max: 65536, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
Sets the amount of frags a player can accumulate before the game ends. If it's set to 0, the match will be endless (unless sv_timelimit is set to a non-0 number).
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

`sv_friendlymonsterfire [bool]`
<ul>
<em>Boolean, Default: True, Servers tell clients when changed, Saved on the server</em><br/>
<br/>
When set, players and other friendly monsters can injure friendly monsters on the same team, it is ignored in deathmatch
</ul>

`sv_gametype [byte]`
<ul>
<em>Byte, Default: 0, Min: 0, Max: 4, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Sets the game mode. Values larger than 4 will set it to the highest value in the list (Horde). Values are:

* 0 = Cooperative
* 1 = Deathmatch
* 2 = Team Deathmatch
* 3 = Capture The Flag (CTF)
* 4 = Horde
<br/>
There are additional game modes that can't be set directly here.

* Last Marine Standing (LMS, Odamex's equivalent to Zandronum's Last Man Standing)
  * Like Deathmatch, but players are slowly eliminated as they run out of lives until only one player, the winner, remains. To set this gametype, you must first set the gametype to Deathmatch (<code>1</code>). Then set <code>g_lives</code> to a number larger than 0.
* Team Last Marine Standing
  * A combination of Team Deathmatch and LMS. The last team with a player or players remaining wins. To set this gametype, you must first set the gametype to Team Deathmatch (<code>2</code>). Then set <code>g_lives</code> to a number larger than 0.
* Attack & Defend CTF
  * A variant of CTF. To set this gametype, you must first set the gametype to CTF (<code>3</code>), then enable <code>g_sides</code>.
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

`sv_maxcorpses [short]`
<ul>
<em>Short, Default: 200, Min: 0, Max: 65536, No Enable/Disable, Saved on the server</em><br/>
<br/>
Maximum corpses to appear on map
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
If true, monsters will respawn after being killed regardless of the skill set, much like they do on skill 5.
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

`sv_showplayerpowerups [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server</em><br/>
<br/>
Show which powerup each player has. (1 = Show all powerups to clients. 0 = Only show Invisibility (vanilla)
</ul>

`sv_skill [byte]`
<ul>
<em>Byte, Default: 3, Min: 0, Max: 7, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server</em><br/>
<br/>
Sets the skill level, values are:

* 0 - No things mode
* 1 - I'm Too Young To Die
* 2 - Hey, Not Too Rough
* 3 - Hurt Me Plenty
* 4 - Ultra-Violence
* 5 - Nightmare!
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

`sv_timelimit [float]`
<ul>
<em>Float, Default: 0.000000, Min: 0.000000, Max: 1440.000000, Servers tell clients when changed, No Enable/Disable, Saved on the server</em><br/>
<br/>
The number of minutes it takes for the game mode to end, if no other win condition has been hit. If 0, the match will never end (unless sv_fraglimit is set to a non-0 number).
</ul>

`sv_unblockfriendly [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server</em><br/>
<br/>
Allows players and friendly monsters to walk through other friendly monsters, and player and friendly projectiles to pass thru players and other friendlies
</ul>

`sv_unblockplayers [bool]`
<ul>
<em>Boolean, Default: False, Servers tell clients when changed, Latched, Saved on the server</em><br/>
<br/>
Allows players to walk through other players, and player projectiles to pass through teammates.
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

## Voting

These change what kinds of votes players are able to cast.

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

`sv_callvote_lives [bool]`
<ul>
<em>Boolean, Default: False, Saved on the server</em><br/>
<br/>
Clients can vote to change the number of lives.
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
Clients can vote on progressing to the next map. Note that for these votes to work, the server needs to have a maplist.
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
Clients can vote to switch to a random map from the server's maplist. Note that for these votes to work, the server needs to have a maplist.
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

## Miscellaneous Variables

`configver [string]`
<ul>
<em>String, Default: "010040", No Enable/Disable, Saved on the server, Saved on the client</em>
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

`sv_clientcount [byte]`
<ul>
<em>Byte, Default: 0, Can't be set, No Enable/Disable</em><br/>
<br/>
Set to the number of connected players (for scripting)
</ul>

`sv_curmap [string]`
<ul>
<em>String, Can't be set, No Enable/Disable</em><br/>
<br/>
Set to the last played map
</ul>

`sv_nextmap [string]`
<ul>
<em>String, Can't be set, No Enable/Disable</em><br/>
<br/>
Set to the next map to be played
</ul>

## Default Odamex Server Configuration

The following is what Odamex uses if a server is started with no configuration file or customization provided.
```
set sv_motd "Welcome to Odamex"
set sv_email email@domain.com
// set sv_waddownload 0 deprecated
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
set co_zdoomammo 0

set co_zdoomsound 0
set co_zdoomphys 0

set co_mbfphys 0
set co_friend_playerhelpers 0
set co_friend_ledgejumping 0
set co_staylift 0
set co_monstersclimbsteep 0
set co_avoidhazards 0
set co_friend_distance 128
set co_monsterfriction 0
set co_monsterbacking 0
set co_helpfriends 0

set co_pursuit 0
set co_removesoullimit 0
set co_allowdropoff 0
set co_boomphys 0
set co_novileghosts 0
set co_blockmapfix 0
set co_fixweaponimpacts 0
set co_nosilentspawns 0
set co_realactorheight 0

set sv_warmup 0
set g_horde_resurrect 0
set g_horde_extralife 0
set g_horde_spawnfull_max 6
set g_horde_spawnfull_min 2
set g_horde_spawnempty_max 3
set g_horde_spawnempty_min 1
set g_horde_goalhp 8
set g_horde_maxtotalhp 10
set g_horde_mintotalhp 4

set g_horde_waves 5
set g_resetinvonexit 0
// set g_coopthingfilter 0 deprecated

set g_thingfilter 0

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
set sv_showplayerpowerups 0
set sv_hostname "Untitled Odamex Server"
set sv_unblockfriendly 0
set sv_unblockplayers 0
set sv_spawndelaytime 0
set sv_forcerespawntime 30
set sv_forcerespawn 0
set sv_allowshowspawns 0
set sv_allowwidescreen 1
set sv_allowfov 0
set sv_allowpwo 0
set sv_allowredscreen 0
set sv_allowmovebob 0
set sv_maxunlagtime 1
set sv_sharekeys 0
set sv_keepkeys 0

set sv_weaponstay 1
set sv_intermissionlimit 10
set sv_timelimit 10
set sv_skill 5
set sv_monstershealth 1

set sv_nomonsters 1
set sv_monstersrespawn 0
set sv_itemrespawntime 30
set sv_respawnsuper 0
set sv_itemsrespawn 1
set sv_infiniteammo 0
set sv_fragexitswitch 0
set sv_monsterdamage 1
set sv_fastmonsters 0
set sv_fraglimit 50
set sv_allowtargetnames 0
set sv_freelook 0

set sv_forcewater 0
set sv_weapondamage 1

set sv_doubleammo 0
set sv_allowjump 0
set sv_allowexit 0
set sv_allowcheats 0
set sv_playerbeacons 0

set sv_teamspawns 1

set sv_scorelimit 0
set sv_friendlymonsterfire 1
set sv_friendlyfire 1
set sv_gametype 1
set sv_teamsinplay 2
set sv_maxplayersperteam 0

set sv_maxplayers 4

set sv_maxclients 4
```

## Deprecated Variables

These variables no longer exist in Odamex. Do not use them in your configurations.

`co_level8soundfeature`

`co_zdoomspawndelay`

`g_coopthingfilter` (replaced by `g_thingfilter`)

`spectate_password`

`sv_antiwallhack`

`sv_networkcompression`

`sv_speedhackfix`

`sv_unlag`

`sv_warmup_countdown`

`sv_website`

`sv_waddownload`

`sv_waddownloadcap`