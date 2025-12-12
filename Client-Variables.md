## Odamex Client 12.0.0 Console Variables

These are the console variables known to the Odamex Client as of revision 12.0.0.

In order to understand some of the documentation below, it's important to get some definitions out of the way first. Console variables fall into the following categories:
- `[bool]` means that the setting is a boolean, either `0/false` for off or `1/true` for on.
- `[byte]` is a whole number (integer) from 0-255.
- `[short]` is a whole number (integer) from 0-65535.
- `[number]` is a whole number that falls into neither of the prior categories.
- `[float]` is a number than can have a decimal point.
- `[string]` is a text string (e.g., `"My website"`), and likely should be enclosed in quotation marks (especially if there are spaces present in your desired string). If you want newlines/returns in your text strings, you use the `
` escape character. E.g., `"My website:
https://odamex.net"`.

<dl>

`am_backcolor [string]`
<dd>

*Default: "00 00 3a", No Enable/Disable, Saved on the client*

</dd>

`am_cdwallcolor [string]`
<dd>

*Default: "00 00 5a", No Enable/Disable, Saved on the client*

</dd>

`am_classicmapstring [bool]`
<dd>

*Default: False, Saved on the client*

</dd>

`am_exitcolor [string]`
<dd>

*Default: "ff ff 00", No Enable/Disable, Saved on the client*

</dd>

`am_fdwallcolor [string]`
<dd>

*Default: "1a 1a 8a", No Enable/Disable, Saved on the client*

</dd>

`am_followplayer [bool]`
<dd>

*Default: True, Saved on the client*

</dd>

`am_gridcolor [string]`
<dd>

*Default: "44 44 88", No Enable/Disable, Saved on the client*

</dd>

`am_lockedcolor [string]`
<dd>

*Default: "bb bb bb", No Enable/Disable, Saved on the client*

</dd>

`am_notseencolor [string]`
<dd>

*Default: "00 22 6e", No Enable/Disable, Saved on the client*

</dd>

`am_ovcdwallcolor [string]`
<dd>

*Default: "00 00 5a", No Enable/Disable, Saved on the client*

</dd>

`am_overlay [byte]`
<dd>

*Default: 0, Min: 0, Max: 3, No Enable/Disable, Saved on the client*

</dd>

`am_ovexitcolor [string]`
<dd>

*Default: "ff ff 00", No Enable/Disable, Saved on the client*

</dd>

`am_ovfdwallcolor [string]`
<dd>

*Default: "1a 1a 8a", No Enable/Disable, Saved on the client*

</dd>

`am_ovgridcolor [string]`
<dd>

*Default: "44 44 88", No Enable/Disable, Saved on the client*

</dd>

`am_ovlockedcolor [string]`
<dd>

*Default: "bb bb bb", No Enable/Disable, Saved on the client*

</dd>

`am_ovnotseencolor [string]`
<dd>

*Default: "00 22 6e", No Enable/Disable, Saved on the client*

</dd>

`am_ovshare [bool]`
<dd>

*Default: False, Saved on the client*

Overlay automap uses the same custom colors as the non-overlayed automap.</dd>

`am_ovteleportcolor [string]`
<dd>

*Default: "ff a3 00", No Enable/Disable, Saved on the client*

</dd>

`am_ovthingcolor [string]`
<dd>

*Default: "dark grey", No Enable/Disable, Saved on the client*

</dd>

`am_ovthingcolor_countitem [string]`
<dd>

*Default: "sky blue", No Enable/Disable, Saved on the client*

</dd>

`am_ovthingcolor_friend [string]`
<dd>

*Default: "dark green", No Enable/Disable, Saved on the client*

</dd>

`am_ovthingcolor_item [string]`
<dd>

*Default: "navy", No Enable/Disable, Saved on the client*

</dd>

`am_ovthingcolor_monster [string]`
<dd>

*Default: "74 fc 6c", No Enable/Disable, Saved on the client*

</dd>

`am_ovthingcolor_nocountmonster [string]`
<dd>

*Default: "yellow", No Enable/Disable, Saved on the client*

</dd>

`am_ovthingcolor_projectile [string]`
<dd>

*Default: "orange", No Enable/Disable, Saved on the client*

</dd>

`am_ovtswallcolor [string]`
<dd>

*Default: "10 32 7e", No Enable/Disable, Saved on the client*

</dd>

`am_ovwallcolor [string]`
<dd>

*Default: "00 8b ff", No Enable/Disable, Saved on the client*

</dd>

`am_ovxhaircolor [string]`
<dd>

*Default: "80 80 80", No Enable/Disable, Saved on the client*

</dd>

`am_ovyourcolor [string]`
<dd>

*Default: "d8 e8 fc", No Enable/Disable, Saved on the client*

</dd>

`am_rotate [bool]`
<dd>

*Default: False, Saved on the client*

</dd>

`am_showitems [bool]`
<dd>

*Default: True, Saved on the client*

</dd>

`am_showlocked [bool]`
<dd>

*Default: False, Saved on the client*

Show locked doors on the automap even when custom colors are disabled.</dd>

`am_showmonsters [bool]`
<dd>

*Default: True, Saved on the client*

</dd>

`am_showsecrets [bool]`
<dd>

*Default: True, Saved on the client*

</dd>

`am_showtime [bool]`
<dd>

*Default: True, Saved on the client*

</dd>

`am_teleportcolor [string]`
<dd>

*Default: "ff a3 00", No Enable/Disable, Saved on the client*

</dd>

`am_thickness [byte]`
<dd>

*Default: 1, Min: 0, Max: 6, No Enable/Disable, Saved on the client*

Scale the thickness of the automap lines by this value. Set to 0 for auto.</dd>

`am_thingcolor [string]`
<dd>

*Default: "dark grey", No Enable/Disable, Saved on the client*

</dd>

`am_thingcolor_countitem [string]`
<dd>

*Default: "sky blue", No Enable/Disable, Saved on the client*

</dd>

`am_thingcolor_friend [string]`
<dd>

*Default: "dark green", No Enable/Disable, Saved on the client*

</dd>

`am_thingcolor_item [string]`
<dd>

*Default: "navy", No Enable/Disable, Saved on the client*

</dd>

`am_thingcolor_monster [string]`
<dd>

*Default: "74 fc 6c", No Enable/Disable, Saved on the client*

</dd>

`am_thingcolor_nocountmonster [string]`
<dd>

*Default: "yellow", No Enable/Disable, Saved on the client*

</dd>

`am_thingcolor_projectile [string]`
<dd>

*Default: "orange", No Enable/Disable, Saved on the client*

</dd>

`am_tswallcolor [string]`
<dd>

*Default: "10 32 7e", No Enable/Disable, Saved on the client*

</dd>

`am_usecustomcolors [bool]`
<dd>

*Default: False, Saved on the client*

</dd>

`am_wallcolor [string]`
<dd>

*Default: "00 8b ff", No Enable/Disable, Saved on the client*

</dd>

`am_xhaircolor [string]`
<dd>

*Default: "80 80 80", No Enable/Disable, Saved on the client*

</dd>

`am_yourcolor [string]`
<dd>

*Default: "d8 e8 fc", No Enable/Disable, Saved on the client*

</dd>

`am_yourcolor [string]`
<dd>

*Default: "d8 e8 fc", No Enable/Disable, Saved on the client*

</dd>

`chase_dist [short]`
<dd>

*Default: 90, Min: -32768, Max: 32768, No Enable/Disable, Saved on the client*

Chase camera distance</dd>

`chase_height [short]`
<dd>

*Default: -8, Min: -32768, Max: 32768, No Enable/Disable, Saved on the client*

Height of chase camera</dd>

`chasedemo [bool]`
<dd>

*Default: False*

</dd>

`chatmacro0 [string]`
<dd>

*Default: "No", No Enable/Disable, Saved on the client*

</dd>

`chatmacro1 [string]`
<dd>

*Default: "I'm ready to kick butt!", No Enable/Disable, Saved on the client*

</dd>

`chatmacro2 [string]`
<dd>

*Default: "I'm OK.", No Enable/Disable, Saved on the client*

</dd>

`chatmacro3 [string]`
<dd>

*Default: "I'm not looking too good!", No Enable/Disable, Saved on the client*

</dd>

`chatmacro4 [string]`
<dd>

*Default: "Help!", No Enable/Disable, Saved on the client*

</dd>

`chatmacro5 [string]`
<dd>

*Default: "You suck!", No Enable/Disable, Saved on the client*

</dd>

`chatmacro6 [string]`
<dd>

*Default: "Next time, scumbag...", No Enable/Disable, Saved on the client*

</dd>

`chatmacro7 [string]`
<dd>

*Default: "Come here!", No Enable/Disable, Saved on the client*

</dd>

`chatmacro8 [string]`
<dd>

*Default: "I'll take care of it.", No Enable/Disable, Saved on the client*

</dd>

`chatmacro9 [string]`
<dd>

*Default: "Yes", No Enable/Disable, Saved on the client*

</dd>

`cl_autoaim [float]`
<dd>

*Default: 5000, Min: 0, Max: 5000, Added to userinfo, No Enable/Disable, Saved on the client*

</dd>

`cl_autorecord [bool]`
<dd>

*Default: False, Saved on the client*

Automatically record netdemos</dd>

`cl_autorecord_coop [bool]`
<dd>

*Default: True, Saved on the client*

Allows cooperative netdemos from cl_autorecord CVAR.</dd>

`cl_autorecord_ctf [bool]`
<dd>

*Default: True, Saved on the client*

Allows CTF netdemos from cl_autorecord CVAR.</dd>

`cl_autorecord_deathmatch [bool]`
<dd>

*Default: True, Saved on the client*

Allows deathmatch netdemos from cl_autorecord CVAR.</dd>

`cl_autorecord_duel [bool]`
<dd>

*Default: True, Saved on the client*

Allows duel netdemos from cl_autorecord CVAR.</dd>

`cl_autorecord_horde [bool]`
<dd>

*Default: True, Saved on the client*

Allows Horde netdemos from cl_autorecord CVAR.</dd>

`cl_autorecord_teamdm [bool]`
<dd>

*Default: True, Saved on the client*

Allows team deathmatch netdemos from cl_autorecord CVAR.</dd>

`cl_autoscreenshot [bool]`
<dd>

*Default: False, Saved on the client*

Automatically capture a screenshot at the end of a match.</dd>

`cl_centerbobonfire [bool]`
<dd>

*Default: False, Saved on the client*

Centers the weapon bobbing when firing a weapon</dd>

`cl_chatsounds [byte]`
<dd>

*Default: 1, Min: 0, Max: 2, No Enable/Disable, Saved on the client*

Plays a sound when a chat message appears (0 = never, 1 = always, 2 = only teamchat)</dd>

`cl_color [string]`
<dd>

*Default: "40 cf 00", Added to userinfo, No Enable/Disable, Saved on the client*

</dd>

`cl_colorpreset [string]`
<dd>

*Default: "custom", Saved on the client*

</dd>

`cl_connectalert [bool]`
<dd>

*Default: True, Saved on the client*

Plays a sound when a player joins</dd>

`cl_customcolor [string]`
<dd>

*Default: "40 cf 00", Saved on the client*

</dd>

`cl_deathcam [bool]`
<dd>

*Default: True, Saved on the client*

Dead player's view follows the actor who killed them</dd>

`cl_disconnectalert [bool]`
<dd>

*Default: True, Saved on the client*

Plays a sound when a player quits</dd>

`cl_downloadsites [string]`
<dd>

*Default: "https://static.allfearthesentinel.com/wads/ https://doomshack.org/wads/ http://grandpachuck.org/files/wads/ https://wads.doomleague.org/ http://files.funcrusher.net/wads/ https://doomshack.org/uploads/ https://doom.dogsoft.net/getwad.php?search= https://doomshack.org/wadlist.php https://wads.firestick.games/ https://euroboros.net/zandronum/wads/ https://static.audrealms.org/wads/ https://downloadbox.captainpollutiontv.de/DooM/WADSEEKER/", No Enable/Disable, Saved on the client*

A list of websites to download WAD files from.  These websites are used if the server doesn't provide any websites to download files from, or the file can't be found on any of their sites.  The list of sites is separated by spaces.  These websites are tried in random order, and their WAD files must not be compressed with ZIP.</dd>

`cl_forcedownload [bool]`
<dd>

*Default: False*

Forces the client to download the last WAD file when connecting to a server, even if the client already has that file (requires developer 1).</dd>

`cl_gender [string]`
<dd>

*Default: "male", Added to userinfo, No Enable/Disable, Saved on the client*

</dd>

`cl_interp [number]`
<dd>

*Default: 1, Min: 0, Max: 4, No Enable/Disable, Saved on the client*

Interpolate enemy player positions</dd>

`cl_mouselook [bool]`
<dd>

*Default: False, Saved on the client*

Look up or down with mouse</dd>

`cl_movebob [float]`
<dd>

*Default: 1, Min: 0, Max: 1, No Enable/Disable, Saved on the client*

Adjust weapon and movement bobbing</dd>

`cl_name [string]`
<dd>

*Default: "Player", Added to userinfo, No Enable/Disable, Saved on the client*

</dd>

`cl_netdemodir [string]`
<dd>

*No Enable/Disable, Saved on the client*

Directory for Odamex to save netdemos to.</dd>

`cl_netdemoname [string]`
<dd>

*Default: "Odamex_%g_%d_%t_%w_%m", No Enable/Disable, Saved on the client*

Default netdemo name.  Parses the following tokens:
// %d: date in YYYYMMDD format
// %t: time in HHMMSS format
// %n: player name
// %g: gametype
// %w: WAD file loaded; either the first PWAD or the IWAD
// %m: Map lump
// %%: Literal percent sign</dd>

`cl_netgraph [bool]`
<dd>

*Default: False*

Show a graph of network related statistics</dd>

`cl_predictpickup [bool]`
<dd>

*Default: True, Saved on the client*

Predict weapon pickups</dd>

`cl_predictsectors [byte]`
<dd>

*Default: 1, Min: 0, Max: 2, No Enable/Disable, Saved on the client*

Move floors and ceilings immediately instead of waiting for confirmation, values are:
// 0 - Don't predict any sectors
// 1 - Predict all sectors based only on actor movements
// 2 - Predict only sectors activated by you
</dd>

`cl_predictweapons [bool]`
<dd>

*Default: True, Added to userinfo, Saved on the client*

Draw weapon effects immediately</dd>

`cl_prednudge [float]`
<dd>

*Default: 0.7, Min: 0.05, Max: 1, No Enable/Disable, Saved on the client*

Smooth out collisions</dd>

`cl_run [bool]`
<dd>

*Default: True, Saved on the client*

Always run</dd>

`cl_screenshotdir [string]`
<dd>

*No Enable/Disable, Saved on the client*

Directory for Odamex to save screenshots to.</dd>

`cl_screenshotname [string]`
<dd>

*Default: "Odamex_%g_%d_%t", No Enable/Disable, Saved on the client*

Default screenshot name.  Parses the following tokens:
// %d: date in YYYYMMDD format
// %t: time in HHMMSS format
// %n: player name
// %g: gametype
// %w: WAD file loaded; either the first PWAD or the IWAD
// %m: Map lump
// %%: Literal percent sign</dd>

`cl_serverdownload [bool]`
<dd>

*Default: True, Saved on the client*

Enable or disable downloading game files and resources from the internet (see cl_downloadsites for more information)</dd>

`cl_serverdownload [bool]`
<dd>

*Default: True, Saved on the client*

Enable or disable downloading game files and resources from the internet (see cl_downloadsites for more information)</dd>

`cl_showfriends [bool]`
<dd>

*Default: False, Saved on the client*

Show an indicator on friendly monsters.</dd>

`cl_showspawns [bool]`
<dd>

*Default: False, Latched, Saved on the client*

Show spawn points as particle fountains</dd>

`cl_splitnetdemos [bool]`
<dd>

*Default: False, Saved on the client*

Create separate netdemos for each map</dd>

`cl_switchweapon [byte]`
<dd>

*Default: 1, Min: 0, Max: 3, Added to userinfo, No Enable/Disable, Saved on the client*

Switch upon weapon pickup (0 = never, 1 = always, 2 = use weapon preferences, 3 = use PWO but holding fire cancels it)</dd>

`cl_team [string]`
<dd>

*Default: "blue", Added to userinfo, No Enable/Disable, Saved on the client*

</dd>

`cl_waddownloaddir [string]`
<dd>

*No Enable/Disable, Saved on the client*

Set custom WAD download directory</dd>

`cl_weaponpref_bfg [byte]`
<dd>

*Default: 2, Min: 0, Max: 8, Added to userinfo, No Enable/Disable, Saved on the client*

Weapon preference level for BFG9000</dd>

`cl_weaponpref_cg [byte]`
<dd>

*Default: 6, Min: 0, Max: 8, Added to userinfo, No Enable/Disable, Saved on the client*

Weapon preference level for chaingun</dd>

`cl_weaponpref_csw [byte]`
<dd>

*Default: 3, Min: 0, Max: 8, Added to userinfo, No Enable/Disable, Saved on the client*

Weapon preference level for chainsaw</dd>

`cl_weaponpref_fst [byte]`
<dd>

*Default: 0, Min: 0, Max: 8, Added to userinfo, No Enable/Disable, Saved on the client*

Weapon preference level for fists</dd>

`cl_weaponpref_pis [byte]`
<dd>

*Default: 4, Min: 0, Max: 8, Added to userinfo, No Enable/Disable, Saved on the client*

Weapon preference level for pistol</dd>

`cl_weaponpref_pls [byte]`
<dd>

*Default: 8, Min: 0, Max: 8, Added to userinfo, No Enable/Disable, Saved on the client*

Weapon preference level for plasma rifle</dd>

`cl_weaponpref_rl [byte]`
<dd>

*Default: 1, Min: 0, Max: 8, Added to userinfo, No Enable/Disable, Saved on the client*

Weapon preference level for rocket launcher</dd>

`cl_weaponpref_sg [byte]`
<dd>

*Default: 5, Min: 0, Max: 8, Added to userinfo, No Enable/Disable, Saved on the client*

Weapon preference level for shotgun</dd>

`cl_weaponpref_ssg [byte]`
<dd>

*Default: 7, Min: 0, Max: 8, Added to userinfo, No Enable/Disable, Saved on the client*

Weapon preference level for super shotgun</dd>

`co_allowdropoff [bool]`
<dd>

*Default: False, Servers tell clients when changed, Latched, Saved on the server, Saved on the client*

Allow monsters can get pushed or thrusted off of ledges.</dd>

`co_avoidhazards [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Use MBF monster_avoid_hazards behavior -- monsters will avoid some damaging sectors and crushers.</dd>

`co_blockmapfix [bool]`
<dd>

*Default: False, Servers tell clients when changed, Latched, Saved on the server, Saved on the client*

Fix the blockmap collision bug</dd>

`co_boomphys [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Use a finer-grained, faster, and more accurate test for actors, sectors and lines</dd>

`co_boomphys [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Use a finer-grained, faster, and more accurate test for actors, sectors and lines</dd>

`co_boomphys [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Use a finer-grained, faster, and more accurate test for actors, sectors and lines</dd>

`co_fineautoaim [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Increase precision of vertical auto-aim</dd>

`co_fixweaponimpacts [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Corrected behavior for impact of projectiles and bullets on surfaces</dd>

`co_friend_distance [number]`
<dd>

*Default: 128, Min: 0, Max: 2048, Servers tell clients when changed, No Enable/Disable, Saved on the server, Saved on the client*

Use MBF distfriend behavior -- friendlies will try to maintain this distance in mapblocks.</dd>

`co_friend_helpertype [string]`
<dd>

*No Enable/Disable, Saved on the server, Saved on the client*

Name of the actor type to spawn as a helper.
// Spawnable actors can be found using the ccmd `dumpactors`
// If empty, it uses the defined default friend in Dehacked (BEX).
// If the actor name can't be found, an MBF helper dog will be spawned
</dd>

`co_friend_ledgejumping [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Use MBF dog_jumping behavior -- friendly monsters will drop off high ledges if the target is immediately on the other side.</dd>

`co_friend_playerhelpers [number]`
<dd>

*Default: 0, Min: 0, Max: 64, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server, Saved on the client*

Use MBF player_helpers behavior -- amount of friendly things to spawn at map start.
// If in an online game, dogs spawn only once on map start per helper per player.
// The helper type is defined in BEX or through the cvar co_friend_helpertype.</dd>

`co_globalsound [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Make pickup sounds global</dd>

`co_globalsound [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Make pickup sounds global</dd>

`co_helpfriends [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Use MBF help_friends behavior -- monsters will help friends under 50% health.</dd>

`co_mbfphys [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Use MBF's movement code. Fixes mancubus fireball clipping and linedef skips.</dd>

`co_mbfphys [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Use MBF's movement code. Fixes mancubus fireball clipping and linedef skips.</dd>

`co_monsterbacking [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Use MBF monster_backing behavior -- monsters can strafe or retreat.</dd>

`co_monsterfriction [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Use MBF monster_friction behavior -- monster movement is affected by ice and sludge.</dd>

`co_monstersclimbsteep [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Use MBF monkeys behavior -- monsters will step up or down to 24 units.</dd>

`co_nosilentspawns [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Turns off the west-facing silent spawns vanilla bug</dd>

`co_novileghosts [bool]`
<dd>

*Default: False, Servers tell clients when changed, Latched, Saved on the server, Saved on the client*

Disables vanilla's ghost monster quirk that lets Arch-viles resurrect crushed monsters as unshootable ghosts</dd>

`co_novileghosts [bool]`
<dd>

*Default: False, Servers tell clients when changed, Latched, Saved on the server, Saved on the client*

Disables vanilla's ghost monster quirk that lets Arch-viles resurrect crushed monsters as unshootable ghosts</dd>

`co_pursuit [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Use MBF comp_pursuit behavior -- monsters will change targets if their current target is out of sight and a new valid target is in sight.</dd>

`co_realactorheight [bool]`
<dd>

*Default: False, Servers tell clients when changed, Latched, Saved on the server, Saved on the client*

Enable/Disable infinitely tall actors</dd>

`co_removesoullimit [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Allows pain elementals to still spawn lost souls if more than 20 are present</dd>

`co_staylift [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Use MBF comp_staylift behavior -- monsters will try to stay on the same lift their target is on.</dd>

`co_zdoomammo [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Enable/disable ZDoom 1.23b33-based ammo checks</dd>

`co_zdoomphys [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Enable/disable ZDoom-based gravity and physics interactions</dd>

`co_zdoomsound [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server, Saved on the client*

Enable sound attenuation curve + attenuation of switch sounds with distance</dd>

`con_buffersize [number]`
<dd>

*Default: 1024, Min: 512, Max: 65536, No Enable/Disable, Saved on the client*

Size of console scroll-back buffer</dd>

`con_coloredmessages [bool]`
<dd>

*Default: True, Saved on the client*

Activates colored messages in printed messages</dd>

`con_midtime [float]`
<dd>

*Default: 3, Min: 1, Max: 10, No Enable/Disable, Saved on the client*

Number of seconds to display messages in the middle of the screen</dd>

`con_notifytime [float]`
<dd>

*Default: 3, Min: 1, Max: 10, No Enable/Disable, Saved on the client*

Number of seconds to display messages to top of the HUD</dd>

`con_scaletext [number]`
<dd>

*Default: 0, Min: 0, Max: 4, No Enable/Disable, Saved on the client*

Scale factor of console text (0 = auto).</dd>

`con_scrlock [bool]`
<dd>

*Default: True, No Enable/Disable, Saved on the client*

</dd>

`configver [string]`
<dd>

*Default: "012000", No Enable/Disable, Saved on the server, Saved on the client*

</dd>

`debug_disconnect [bool]`
<dd>

*Default: False, Saved on the client*

Show source file:line where a disconnect happens</dd>

`developer [bool]`
<dd>

*Default: False*

Debugging mode</dd>

`g_ctf_notouchreturn [bool]`
<dd>

*Default: False, Latched, Saved on the server*

Prevents touch-return of the flag, forcing the player to wait for it to timeout</dd>

`g_gametypename [string]`
<dd>

*Servers tell clients when changed, No Enable/Disable, Saved on the server*

A custom name for the gametype.  If blank, a default name is used based on currently set cvars.</dd>

`g_horde_extralife [float]`
<dd>

*Default: 0, Min: 0, Max: 4, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server*

Chance to spawn an `extra life powerup` in Horde.
The value is the chance this spawns when a powerup is awarded, capped at 4x as likely.
If `g_lives` isn't greater than 0, this cvar has no effect.</dd>

`g_horde_goalhp [float]`
<dd>

*Default: 8, Servers tell clients when changed, No Enable/Disable, Saved on the server*

Goal health multiplier for a given round</dd>

`g_horde_maxtotalhp [float]`
<dd>

*Default: 10, Servers tell clients when changed, No Enable/Disable, Saved on the server*

Multiplier for maximum spawned health at a time</dd>

`g_horde_mintotalhp [float]`
<dd>

*Default: 4, Servers tell clients when changed, No Enable/Disable, Saved on the server*

Multiplier for minimum spawned health at a time</dd>

`g_horde_resurrect [float]`
<dd>

*Default: 0, Min: 0, Max: 4, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server*

Chance to spawn a `resurrect teammate powerup` in Horde.
The value is the chance this spawns when a powerup is awarded, capped at 4x as likely.
If `g_lives` isn't greater than 0, this cvar has no effect.</dd>

`g_horde_spawnempty_max [number]`
<dd>

*Default: 3, Min: 1, Max: 60, Servers tell clients when changed, No Enable/Disable, Saved on the server*

Maximum number of seconds it takes to spawn a monster in an empty horde map</dd>

`g_horde_spawnempty_min [number]`
<dd>

*Default: 1, Min: 1, Max: 60, Servers tell clients when changed, No Enable/Disable, Saved on the server*

Minimum number of seconds it takes to spawn a monster in an empty horde map</dd>

`g_horde_spawnfull_max [number]`
<dd>

*Default: 6, Min: 1, Max: 60, Servers tell clients when changed, No Enable/Disable, Saved on the server*

Maximum number of seconds it takes to spawn a monster in a full horde map</dd>

`g_horde_spawnfull_min [number]`
<dd>

*Default: 2, Min: 1, Max: 60, Servers tell clients when changed, No Enable/Disable, Saved on the server*

Minimum number of seconds it takes to spawn a monster in a full horde map</dd>

`g_horde_waves [number]`
<dd>

*Default: 5, Servers tell clients when changed, No Enable/Disable, Saved on the server*

Number of horde waves per map</dd>

`g_lives [number]`
<dd>

*Default: 0, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server*

Number of lives a player has before they can no longer respawn - this can result in a game loss depending on the gametype</dd>

`g_lives_jointimer [number]`
<dd>

*Default: 0, Servers tell clients when changed, No Enable/Disable, Saved on the server*

When players have limited lives, this is the number of seconds after the round or game started that new players can join - if set to zero, players need to queue and wait until the next round to join</dd>

`g_postroundtime [number]`
<dd>

*Default: 3, No Enable/Disable, Saved on the server*

Amount of time after a round before the next round/endgame</dd>

`g_preroundreset [number]`
<dd>

*Default: 0, Min: 0, Max: 1, Saved on the server*

After preround is over, reset the map one last time.</dd>

`g_preroundtime [number]`
<dd>

*Default: 5, No Enable/Disable, Saved on the server*

Amount of time before a round where you can't shoot</dd>

`g_resetinvonexit [bool]`
<dd>

*Default: False, Servers tell clients when changed, No Enable/Disable, Saved on the server*

Always reset players to their starting inventory on level exit</dd>

`g_roundlimit [number]`
<dd>

*Default: 0, Servers tell clients when changed, No Enable/Disable, Saved on the server*

Number of total rounds the game can go on for before the game ends</dd>

`g_rounds [bool]`
<dd>

*Default: False, Servers tell clients when changed, Latched, Saved on the server*

Turns on rounds - if enabled, reaching the gametype's win condition only wins a single round, and a player or team must win a certain number of rounds to win the game</dd>

`g_sides [bool]`
<dd>

*Default: False, Servers tell clients when changed, Latched, Saved on the server*

Turns on offensive vs defensive sides for team-based game modes - teams on offense don't have to defend any team objective, teams on defense win if time expires, and if rounds are enabled the team on defense changes every round</dd>

`g_spawninv [string]`
<dd>

*Default: "default", Servers tell clients when changed, No Enable/Disable, Saved on the server*

The default inventory a player should spawn with.  See the "spawninv" console command.</dd>

`g_thingfilter [byte]`
<dd>

*Default: 0, Min: -1, Max: 3, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server*

Removes some things from the map. Values are:
// -1 - Multiplayer things are added in singleplayer.
// 0 - All things are retained (default).
// 1 - Only Coop weapons are removed.
// 2 - All Coop things are removed.
// 3 - All pickupable things are removed.
</dd>

`g_winlimit [number]`
<dd>

*Default: 0, Servers tell clients when changed, No Enable/Disable, Saved on the server*

Number of times a round must be won before a player or team wins the game</dd>

`g_winnerstays [bool]`
<dd>

*Default: False, Servers tell clients when changed, Latched, Saved on the server*

After a match winners stay in the game, losers get spectated.</dd>

`gammalevel [float]`
<dd>

*Default: 1, No Enable/Disable, Saved on the client*

Gamma correction level</dd>

`hud_anchoring [float]`
<dd>

*Default: 1, Min: 0, Max: 1, No Enable/Disable, Saved on the client*

HUD anchoring (0.0: Center, 1.0: Corners)</dd>

`hud_bigfont [bool]`
<dd>

*Default: False, Saved on the client*

Use BIGFONT for certain HUD items - intended as a stopgap feature for streamers</dd>

`hud_crosshair [byte]`
<dd>

*Default: 0, Min: 0, Max: 255, No Enable/Disable, Saved on the client*

Type of crosshair, 0 means no crosshair</dd>

`hud_crosshaircolor [string]`
<dd>

*Default: "ff ff ff", No Enable/Disable, Saved on the client*

Crosshair color</dd>

`hud_crosshairdim [bool]`
<dd>

*Default: False, Saved on the client*

Crosshair transparency</dd>

`hud_crosshairhealth [bool]`
<dd>

*Default: True, Saved on the client*

Color of crosshair represents health level</dd>

`hud_crosshairscale [bool]`
<dd>

*Default: True, Saved on the client*

Crosshair scaling</dd>

`hud_demobar [bool]`
<dd>

*Default: True, Saved on the client*

Shows the netdemo bar and timer on the HUD.</dd>

`hud_demoprotos [bool]`
<dd>

*Default: False, Saved on the client*

Debug protocol messages while demo is paused.</dd>

`hud_extendedinfo [number]`
<dd>

*Default: 0, Min: 0, Max: 4, No Enable/Disable, Saved on the client*

Show kills, items, and secrets:
// 0: Off
// 1: DIGFONT
// 2: SMALLFONT
// 3: DIGFONT, vertical arrangement
// 4: SMALLFONT, vertical arrangement</dd>

`hud_feedobits [bool]`
<dd>

*Default: True, Saved on the client*

Show obituaries in the event feed.</dd>

`hud_feedtime [float]`
<dd>

*Default: 3, Min: 1, Max: 10, No Enable/Disable, Saved on the client*

How long entries show in the event feed, in seconds.</dd>

`hud_gamemsgtype [byte]`
<dd>

*Default: 2, Min: 1, Max: 2, No Enable/Disable, Saved on the client*

Game message type</dd>

`hud_heldflag [number]`
<dd>

*Default: 1, Min: 0, Max: 2, No Enable/Disable, Saved on the client*

Show the held flag border</dd>

`hud_heldflag_flash [bool]`
<dd>

*Default: True, Saved on the client*

Enables the flashes around the flag border.</dd>

`hud_hordeinfo_debug [bool]`
<dd>

*Default: False*

Show debugging information for horde.</dd>

`hud_mousegraph [bool]`
<dd>

*Default: False, Saved on the client*

Display mouse values</dd>

`hud_revealsecrets [byte]`
<dd>

*Default: 1, Min: 0, Max: 3, No Enable/Disable, Saved on the client*

Get a notification if you or another player finds a secret.</dd>

`hud_scale [bool]`
<dd>

*Default: True, Saved on the client*

HUD scaling</dd>

`hud_scalescoreboard [float]`
<dd>

*Default: 0, No Enable/Disable, Saved on the client*

Scoreboard scaling</dd>

`hud_scaletext [byte]`
<dd>

*Default: 2, Min: 1, Max: 4, No Enable/Disable, Saved on the client*

Scaling multiplier for chat and midprint</dd>

`hud_show_scoreboard_ondeath [bool]`
<dd>

*Default: True, Saved on the client*

Show the scoreboard on death.</dd>

`hud_speedometer [bool]`
<dd>

*Default: False, Saved on the client*

Show the HUD speedometer</dd>

`hud_targetcount [byte]`
<dd>

*Default: 2, Min: 0, Max: 32, No Enable/Disable, Saved on the client*

Number of players to reveal</dd>

`hud_targethealth_debug [bool]`
<dd>

*Default: False, Saved on the client*

Show health of friendly players you're aiming at - this feature has known shortcomings with inaccurate health values and will be fixed in a future version of Odamex, enable at your peril</dd>

`hud_targetnames [bool]`
<dd>

*Default: True, Saved on the client*

Show names of players you're aiming at</dd>

`hud_timer [number]`
<dd>

*Default: 1, No Enable/Disable, Saved on the client*

Show the HUD timer:
// 0: No Timer
// 1: Count-down Timer
// 2: Count-up timer</dd>

`hud_transparency [float]`
<dd>

*Default: 1, Min: 0, Max: 1, No Enable/Disable, Saved on the client*

HUD transparency</dd>

`i_skipbootwin [bool]`
<dd>

*Default: False, Saved on the client*

Don't show the IWAD selector on boot.</dd>

`idmypos [bool]`
<dd>

*Default: False*

Shows current player position on map</dd>

`in_autosr50 [bool]`
<dd>

*Default: True, Saved on the client*

+strafe activates automatic SR50</dd>

`invertmouse [bool]`
<dd>

*Default: False, Saved on the client*

Invert vertical mouse movement</dd>

`joy_active [number]`
<dd>

*Default: 0, No Enable/Disable, Saved on the client*

Selects the joystick device to use</dd>

`joy_deadzone [float]`
<dd>

*Default: 0.2, Min: 0, Max: 0.75, No Enable/Disable, Saved on the client*

</dd>

`joy_fastsensitivity [float]`
<dd>

*Default: 15, No Enable/Disable, Saved on the client*

</dd>

`joy_forwardaxis [float]`
<dd>

*Default: 1, No Enable/Disable, Saved on the client*

</dd>

`joy_freelook [bool]`
<dd>

*Default: False, Saved on the client*

Look up or down with the joystick</dd>

`joy_invert [float]`
<dd>

*Default: 0, Min: 0, Max: 1, Saved on the client*

</dd>

`joy_lefttrigger_deadzone [float]`
<dd>

*Default: 0.2, Min: 0.01, Max: 1, No Enable/Disable, Saved on the client*

Sets the required pressure to trigger a press on the left trigger (Analog controllers only)</dd>

`joy_lookaxis [float]`
<dd>

*Default: 3, No Enable/Disable, Saved on the client*

</dd>

`joy_righttrigger_deadzone [float]`
<dd>

*Default: 0.2, Min: 0.01, Max: 1, No Enable/Disable, Saved on the client*

Sets the required pressure to trigger a press on the right trigger (Analog controllers only)</dd>

`joy_sensitivity [float]`
<dd>

*Default: 10, No Enable/Disable, Saved on the client*

</dd>

`joy_strafeaxis [float]`
<dd>

*Default: 0, No Enable/Disable, Saved on the client*

</dd>

`joy_turnaxis [float]`
<dd>

*Default: 2, No Enable/Disable, Saved on the client*

</dd>

`language [string]`
<dd>

*Default: "auto", No Enable/Disable, Saved on the server, Saved on the client*

Language to use for ingame strings</dd>

`lookspring [bool]`
<dd>

*Default: True, Saved on the client*

Generate centerview when mlook encountered</dd>

`lookstrafe [bool]`
<dd>

*Default: False, Saved on the client*

Strafe with mouse</dd>

`m_filter [bool]`
<dd>

*Default: False, Saved on the client*

Smooth mouse input</dd>

`m_forward [float]`
<dd>

*Default: 1, Min: 0, Max: 100, No Enable/Disable, Saved on the client*

</dd>

`m_pitch [float]`
<dd>

*Default: 1, Min: 0, Max: 100, No Enable/Disable, Saved on the client*

Vertical mouse sensitivity</dd>

`m_side [float]`
<dd>

*Default: 2, Min: 0, Max: 100, No Enable/Disable, Saved on the client*

</dd>

`m_yaw [float]`
<dd>

*Default: 1, Min: 0, Max: 100, No Enable/Disable, Saved on the client*

</dd>

`message_showobituaries [bool]`
<dd>

*Default: False, Saved on the client*

Show player death messages on the message line.</dd>

`message_showpickups [bool]`
<dd>

*Default: True, Saved on the client*

Show item pickup messages on the message line.</dd>

`mouse_sensitivity [float]`
<dd>

*Default: 1, Min: 0, Max: 100, No Enable/Disable, Saved on the client*

Overall mouse sensitivity</dd>

`mouse_type [byte]`
<dd>

*Default: 1, No Enable/Disable, Saved on the client*

Use vanilla Doom or ZDoom mouse sensitivity scaling (DEPRECATED)</dd>

`msg [number]`
<dd>

*Default: 0, No Enable/Disable, Saved on the server, Saved on the client*

</dd>

`msg0color [byte]`
<dd>

*Default: 6, Min: 0, Max: 22, No Enable/Disable, Saved on the client*

Color used for Pickup messages.</dd>

`msg1color [byte]`
<dd>

*Default: 5, Min: 0, Max: 22, No Enable/Disable, Saved on the client*

Color used for obituary messages.</dd>

`msg2color [byte]`
<dd>

*Default: 2, Min: 0, Max: 22, No Enable/Disable, Saved on the client*

Color used for all regular messages.</dd>

`msg3color [byte]`
<dd>

*Default: 3, Min: 0, Max: 22, No Enable/Disable, Saved on the client*

Color used for chat messages.</dd>

`msg4color [byte]`
<dd>

*Default: 8, Min: 0, Max: 22, No Enable/Disable, Saved on the client*

Color used for team-chat messages.</dd>

`msgmidcolor [byte]`
<dd>

*Default: 5, Min: 0, Max: 22, No Enable/Disable, Saved on the client*

Color used for centered messages.</dd>

`mute_enemies [bool]`
<dd>

*Default: False, Saved on the client*

Mute enemy players chat.</dd>

`mute_spectators [bool]`
<dd>

*Default: False, Saved on the client*

Mute spectators chat.</dd>

`net_rcvbuf [number]`
<dd>

*Default: 131072, Min: 1500, Max: 268435456, No Enable/Disable, Saved on the server, Saved on the client*

Net receive buffer size in bytes</dd>

`net_sndbuf [number]`
<dd>

*Default: 131072, Min: 1500, Max: 268435456, No Enable/Disable, Saved on the server, Saved on the client*

Net send buffer size in bytes</dd>

`noise [bool]`
<dd>

*Default: False*

</dd>

`novert [bool]`
<dd>

*Default: True, Saved on the client*

Disable vertical mouse movement</dd>

`port [number]`
<dd>

*Default: 0, Can't be set, No Enable/Disable*

Display currently used network port number</dd>

`print_stdout [bool]`
<dd>

*Default: False, Saved on the client*

Print console text to stdout</dd>

`r_clipmaskedspecial [bool]`
<dd>

*Default: True*

Vertically clip masked midtextures when surrounding sectors have differing specials (mimics Hexen and DSDA-Doom behavior)</dd>

`r_drawflat [bool]`
<dd>

*Default: False*

Disables all texturing of walls, floors and ceilings</dd>

`r_drawplayersprites [float]`
<dd>

*Default: 1, Min: 0, Max: 1, No Enable/Disable, Saved on the server, Saved on the client*

Weapon Transparency</dd>

`r_enemycolor [string]`
<dd>

*Default: "40 cf 00", No Enable/Disable, Saved on the client*

</dd>

`r_flashhom [bool]`
<dd>

*Default: False*

Draws flashing colors where there is HOM</dd>

`r_forceenemycolor [bool]`
<dd>

*Default: False, Saved on the client*

Changes the color of all enemies to the color specified by r_enemycolor</dd>

`r_forceteamcolor [bool]`
<dd>

*Default: False, Saved on the client*

Changes the color of all teammates to the color specified by r_teamcolor</dd>

`r_linearsky [bool]`
<dd>

*Default: False, Saved on the client*

Render skies without horizonal stretching</dd>

`r_loadicon [bool]`
<dd>

*Default: True, Saved on the client*

Display the disk icon when loading data from disk</dd>

`r_optimize [string]`
<dd>

*Default: "detect", No Enable/Disable, Saved on the client*

Rendering optimizations</dd>

`r_painintensity [float]`
<dd>

*Default: 0.5, Min: 0, Max: 1, No Enable/Disable, Saved on the client*

Intensity of red pain effect</dd>

`r_particles [bool]`
<dd>

*Default: True, Saved on the client*

Draw particles</dd>

`r_showendoom [byte]`
<dd>

*Default: 0, Min: 0, Max: 2, No Enable/Disable, Saved on the client*

Display the ENDDOOM text after quitting</dd>

`r_skypalette [bool]`
<dd>

*Default: False, Saved on the client*

Invulnerability sphere changes the palette of the sky</dd>

`r_softinvulneffect [bool]`
<dd>

*Default: True, Saved on the client*

Change invuln to enable light googles and invert the pallete on the weapon sprite only.</dd>

`r_stretchsky [byte]`
<dd>

*Default: 2, Min: 0, Max: 2, No Enable/Disable, Saved on the client*

Stretch sky textures. (0 - always off, 1 - always on, 2 - auto)</dd>

`r_teamcolor [string]`
<dd>

*Default: "40 cf 00", No Enable/Disable, Saved on the client*

</dd>

`r_viewsize [string]`
<dd>

*Default: "0", Can't be set, No Enable/Disable*

Set to the current video resolution</dd>

`r_wipetype [byte]`
<dd>

*Default: 1, Min: 0, Max: 3, No Enable/Disable, Saved on the client*

</dd>

`screenblocks [byte]`
<dd>

*Default: 10, Min: 3, Max: 12, No Enable/Disable, Saved on the client*

Selects the size of the visible window</dd>

`show_messages [bool]`
<dd>

*Default: True, Saved on the client*

</dd>

`snd_announcervolume [float]`
<dd>

*Default: 1, Min: 0, Max: 1, No Enable/Disable, Saved on the client*

Announcer volume</dd>

`snd_channels [byte]`
<dd>

*Default: 32, Min: 4, Max: 32, No Enable/Disable, Saved on the client*

Number of channels for sound effects</dd>

`snd_crossover [bool]`
<dd>

*Default: False, Saved on the client*

Stereo switch</dd>

`snd_gamesfx [bool]`
<dd>

*Default: True, Saved on the client*

Game SFX</dd>

`snd_mididelay [number]`
<dd>

*Default: 0, Min: 0, Max: 2000, No Enable/Disable, Saved on the client*

MIDI delay after reset (0 to 2000 milliseconds)</dd>

`snd_midifallback [bool]`
<dd>

*Default: True, Saved on the client*

MIDI instrument fallback (0: Disable, 1: Enable)</dd>

`snd_midireset [byte]`
<dd>

*Default: 1, Min: 0, Max: 3, No Enable/Disable, Saved on the client*

MIDI reset type (0: None, 1: GM, 2: GS, 3: XG)</dd>

`snd_midisysex [bool]`
<dd>

*Default: False, Saved on the client*

Read SysEx from MIDI files (0: Disable, 1: Enable)</dd>

`snd_musicdevice [string]`
<dd>

*No Enable/Disable, Saved on the client*

Music output device for the chosen music subsystem</dd>

`snd_musicsystem [byte]`
<dd>

*Default: 3, No Enable/Disable, Saved on the client*

Music subsystem preference</dd>

`snd_musicvolume [float]`
<dd>

*Default: 0.5, Min: 0, Max: 1, No Enable/Disable, Saved on the client*

Music volume</dd>

`snd_nomusic [bool]`
<dd>

*Default: False, Saved on the client*

Disables music</dd>

`snd_oplbank [number]`
<dd>

*Default: 1, Min: 0, Max: 2, No Enable/Disable, Saved on the client*

OPL instrument set</dd>

`snd_oplchips [number]`
<dd>

*Default: 6, Min: 1, Max: 8, No Enable/Disable, Saved on the client*

Number of emulated OPL chips</dd>

`snd_oplcore [number]`
<dd>

*Default: 0, Min: 0, Max: 2, No Enable/Disable, Saved on the client*

OPL emulation quality</dd>

`snd_oplpan [bool]`
<dd>

*Default: True, No Enable/Disable, Saved on the client*

Full-range OPL panning</dd>

`snd_samplerate [number]`
<dd>

*Default: 44100, Min: 22050, Max: 192000, No Enable/Disable, Saved on the client*

Audio samplerate</dd>

`snd_sfxvolume [float]`
<dd>

*Default: 0.5, Min: 0, Max: 1, No Enable/Disable, Saved on the client*

Sound effect volume</dd>

`snd_votesfx [bool]`
<dd>

*Default: True, Saved on the client*

Enable vote UI sounds</dd>

`snd_voxtype [byte]`
<dd>

*Default: 2, Min: 1, Max: 2, No Enable/Disable, Saved on the client*

Voice announcer type</dd>

`st_scale [byte]`
<dd>

*Default: 1, Min: 0, Max: 1, Saved on the client*

</dd>

`sv_aircontrol [float]`
<dd>

*Default: 0.00390625, Min: 0, Max: 32768, Servers tell clients when changed, No Enable/Disable, Saved on the server, Saved on the client*

How much control the player has in the air</dd>

`sv_allowcheats [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server*

Allow usage of cheats in all game modes</dd>

`sv_allowexit [bool]`
<dd>

*Default: True, Servers tell clients when changed, Saved on the server*

Allow use of Exit switch/teleports in all game modes</dd>

`sv_allowfov [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server*

Allow clients to set their field of view</dd>

`sv_allowjump [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server*

Allows players to jump when set in all game modes</dd>

`sv_allowmovebob [bool]`
<dd>

*Default: True, Servers tell clients when changed, Saved on the server*

Allow weapon & view bob changing</dd>

`sv_allowpwo [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server*

Allow clients to set their preferences for automatic weapon switching</dd>

`sv_allowredscreen [bool]`
<dd>

*Default: True, Servers tell clients when changed, Saved on the server*

Allow clients to adjust amount of red pain screen intensity</dd>

`sv_allowshowspawns [bool]`
<dd>

*Default: True, Servers tell clients when changed, Latched, Saved on the server*

Allow clients to see spawn points as particle fountains</dd>

`sv_allowtargetnames [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server*

When set, names of players appear in the FOV</dd>

`sv_allowwidescreen [bool]`
<dd>

*Default: True, Servers tell clients when changed, Latched, Saved on the server*

Allow clients to use true widescreen</dd>

`sv_countdown [byte]`
<dd>

*Default: 5, Min: 0, Max: 60, Latched, No Enable/Disable, Saved on the server*

Number of seconds to wait before starting the game from warmup or restarting the game.</dd>

`sv_doubleammo [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server*

Give double ammo regardless of difficulty</dd>

`sv_downloadsites [string]`
<dd>

*Servers tell clients when changed, No Enable/Disable, Saved on the server*

A list of websites to download WAD files from, separated by spaces</dd>

`sv_fastmonsters [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server*

Monsters are at nightmare speed</dd>

`sv_forcerespawn [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server*

Force a player to respawn</dd>

`sv_forcerespawntime [short]`
<dd>

*Default: 30, Min: 0, Max: 32768, Servers tell clients when changed, No Enable/Disable, Saved on the server*

Force a player to respawn after a set amount of time (in seconds)</dd>

`sv_forcewater [bool]`
<dd>

*Default: False, Servers tell clients when changed, No Enable/Disable, Saved on the server*

Makes water more realistic (boom maps at the moment)</dd>

`sv_fragexitswitch [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server*

When enabled, exit switch will kill the player who flips it</dd>

`sv_fraglimit [short]`
<dd>

*Default: 0, Min: 0, Max: 65536, Servers tell clients when changed, No Enable/Disable, Saved on the server*

Sets the amount of frags a player can accumulate before the game ends</dd>

`sv_freelook [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server*

Allow Looking up and down</dd>

`sv_friendlyfire [bool]`
<dd>

*Default: True, Servers tell clients when changed, Saved on the server*

When set, players can injure others on the same team, it is ignored in deathmatch</dd>

`sv_friendlymonsterfire [bool]`
<dd>

*Default: True, Servers tell clients when changed, Saved on the server*

When set, players and other friendly monsters can injure friendly monsters on the same team, it is ignored in deathmatch</dd>

`sv_gametype [byte]`
<dd>

*Default: 0, Min: 0, Max: 4, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server*

Sets the game mode, values are:
// 0 = Cooperative
// 1 = Deathmatch
// 2 = Team Deathmatch
// 3 = Capture The Flag
// 4 = Horde
</dd>

`sv_gravity [short]`
<dd>

*Default: 800, Min: 0, Max: 32768, Servers tell clients when changed, No Enable/Disable, Saved on the server, Saved on the client*

Gravity of the environment</dd>

`sv_hostname [string]`
<dd>

*Default: "Untitled Odamex Server", Servers tell clients when changed, No Enable/Disable, Saved on the server*

Server name to appear on masters, clients and launchers</dd>

`sv_infiniteammo [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server*

Infinite ammo for all players</dd>

`sv_intermissionlimit [short]`
<dd>

*Default: 10, Min: 0, Max: 60, Servers tell clients when changed, No Enable/Disable, Saved on the server*

Sets the time limit for the intermission to end (in seconds).</dd>

`sv_itemrespawntime [short]`
<dd>

*Default: 30, Min: 0, Max: 500, Servers tell clients when changed, No Enable/Disable, Saved on the server*

If sv_itemsrespawn is set, items will respawn after this time (in seconds)</dd>

`sv_itemsrespawn [bool]`
<dd>

*Default: False, Servers tell clients when changed, Latched, Saved on the server*

Items will respawn after a fixed period, see sv_itemrespawntime</dd>

`sv_keepkeys [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server*

Keep keys on death</dd>

`sv_maxclients [byte]`
<dd>

*Default: 0, Servers tell clients when changed, Latched, No Enable/Disable*

maximum clients who can connect to server</dd>

`sv_maxplayers [byte]`
<dd>

*Default: 0, Servers tell clients when changed, Latched, No Enable/Disable*

maximum players who can join the game, others are spectators</dd>

`sv_maxplayersperteam [byte]`
<dd>

*Default: 0, Servers tell clients when changed, Latched, No Enable/Disable*

Maximum number of players that can be on a team</dd>

`sv_maxunlagtime [float]`
<dd>

*Default: 1, Min: 0, Max: 1, Servers tell clients when changed, No Enable/Disable, Saved on the server*

Cap the maxiumum time allowed for player reconciliation (in seconds)</dd>

`sv_monsterdamage [float]`
<dd>

*Default: 1, Min: 0, Max: 100, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server*

Amount to multiply monster weapon damage by</dd>

`sv_monstershealth [float]`
<dd>

*Default: 1, Min: 0, Max: 100, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server*

Amount to multiply monster health by</dd>

`sv_monstersrespawn [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server*

Monsters will respawn after a period of time</dd>

`sv_nomonsters [bool]`
<dd>

*Default: False, Servers tell clients when changed, Latched, Saved on the server*

No monsters will be present</dd>

`sv_playerbeacons [bool]`
<dd>

*Default: False, Servers tell clients when changed, Latched, Saved on the server*

When enabled, print player beacons in WDL events.This will take effect on map change.</dd>

`sv_respawnsuper [bool]`
<dd>

*Default: False, Servers tell clients when changed, Latched, Saved on the server*

Allows Invisibility/Invulnerability spheres from respawning (need sv_itemsrespawn set to 1)</dd>

`sv_scorelimit [byte]`
<dd>

*Default: 5, Min: 0, Max: 255, Servers tell clients when changed, No Enable/Disable, Saved on the server*

Game ends when team score is reached in Teamplay/CTF</dd>

`sv_sharekeys [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server*

Share keys found to every player.</dd>

`sv_showplayerpowerups [bool]`
<dd>

*Default: False, Servers tell clients when changed, Latched, Saved on the server*

Show which powerup each player has. (1 = Show all powerups to clients. 0 = Only show Invisibility (vanilla)</dd>

`sv_skill [byte]`
<dd>

*Default: 3, Min: 0, Max: 7, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server*

Sets the skill level, values are:
// 0 - No things mode
// 1 - I'm Too Young To Die
// 2 - Hey, Not Too Rough
// 3 - Hurt Me Plenty
// 4 - Ultra-Violence
// 5 - Nightmare</dd>

`sv_spawndelaytime [float]`
<dd>

*Default: 0, Min: 0, Max: 32768, Servers tell clients when changed, No Enable/Disable, Saved on the server*

Force a player to wait a period (in seconds) before respawning</dd>

`sv_splashfactor [float]`
<dd>

*Default: 1, Min: 0.01, Max: 100, Servers tell clients when changed, No Enable/Disable, Saved on the server, Saved on the client*

Rocket explosion thrust effect?</dd>

`sv_teamsinplay [byte]`
<dd>

*Default: 2, Min: 2, Max: 3, Servers tell clients when changed, Latched, No Enable/Disable*

Teams that are enabled</dd>

`sv_teamspawns [bool]`
<dd>

*Default: True, Servers tell clients when changed, Latched, Saved on the server*

When disabled, treat team spawns like normal deathmatch spawns in Teamplay/CTF</dd>

`sv_timelimit [float]`
<dd>

*Default: 0, Min: 0, Max: 1440, Servers tell clients when changed, No Enable/Disable, Saved on the server*

Sets the time limit for the game to end (in minutes)</dd>

`sv_unblockfriendly [bool]`
<dd>

*Default: False, Servers tell clients when changed, Latched, Saved on the server*

Allows players and friendly monsters to walk through other friendly monsters, and player and friendly projectiles to pass thru players and other friendlies.</dd>

`sv_unblockplayers [bool]`
<dd>

*Default: False, Servers tell clients when changed, Latched, Saved on the server*

Allows players to walk through other players, and player projectiles to pass through teammates.</dd>

`sv_warmup [bool]`
<dd>

*Default: False, Servers tell clients when changed, Latched, Saved on the server*

Enable a 'warmup mode' before the match starts.</dd>

`sv_warmup_autostart [float]`
<dd>

*Default: 1, Min: 0, Max: 1, Latched, No Enable/Disable, Saved on the server*

Ratio of players needed for warmup to automatically start the game.</dd>

`sv_weapondamage [float]`
<dd>

*Default: 1, Min: 0, Max: 100, Servers tell clients when changed, Latched, No Enable/Disable, Saved on the server*

Amount to multiply player weapon damage by</dd>

`sv_weapondrop [bool]`
<dd>

*Default: False, Servers tell clients when changed, Saved on the server*

Enable/disable weapon drop.</dd>

`sv_weaponstay [bool]`
<dd>

*Default: True, Servers tell clients when changed, Latched, Saved on the server*

Weapons stay after pickup</dd>

`ui_dimamount [float]`
<dd>

*Default: 0.7, Min: 0, Max: 1, No Enable/Disable, Saved on the client*

</dd>

`ui_dimcolor [string]`
<dd>

*Default: "00 00 00", No Enable/Disable, Saved on the client*

</dd>

`ui_transblue [byte]`
<dd>

*Default: 0, Min: 0, Max: 255, No Enable/Disable, Saved on the client*

</dd>

`ui_transgreen [byte]`
<dd>

*Default: 0, Min: 0, Max: 255, No Enable/Disable, Saved on the client*

</dd>

`ui_transred [byte]`
<dd>

*Default: 0, Min: 0, Max: 255, No Enable/Disable, Saved on the client*

</dd>

`use_joystick [bool]`
<dd>

*Default: True, Saved on the client*

</dd>

`vid_320x200 [bool]`
<dd>

*Default: False, Saved on the client*

Enable 320x200 video emulation</dd>

`vid_32bpp [bool]`
<dd>

*Default: False, Saved on the client*

Enable 32-bit color rendering</dd>

`vid_640x400 [bool]`
<dd>

*Default: False, Saved on the client*

Enable 640x400 video emulation</dd>

`vid_autoadjust [bool]`
<dd>

*Default: True, Saved on the client*

Force fullscreen resolution to the closest available video mode.</dd>

`vid_defheight [short]`
<dd>

*Default: 720, No Enable/Disable, Saved on the client*

</dd>

`vid_defwidth [short]`
<dd>

*Default: 1280, No Enable/Disable, Saved on the client*

</dd>

`vid_displayfps [byte]`
<dd>

*Default: 0, Min: 0, Max: 2, No Enable/Disable*

Display frames per second.
1: Full Graph.
2: Just FPS Counter.</dd>

`vid_filter [string]`
<dd>

*No Enable/Disable, Saved on the client*

Set render scale quality setting for SDL 2.0, one of "nearest","linear","best"</dd>

`vid_fullscreen [byte]`
<dd>

*Default: 0, No Enable/Disable, Saved on the client*

Full screen video mode</dd>

`vid_gammatype [byte]`
<dd>

*Default: 1, Min: 0, Max: 1, No Enable/Disable, Saved on the client*

Select between ZDoom and DOS Doom gamma correction</dd>

`vid_maxfps [float]`
<dd>

*Default: 60, No Enable/Disable, Saved on the client*

Maximum framerate (0 indicates unlimited framerate)</dd>

`vid_overscan [float]`
<dd>

*Default: 1, Min: 0.5, Max: 1, No Enable/Disable, Saved on the client*

Overscan matting (as a percentage of the screen area)</dd>

`vid_pillarbox [bool]`
<dd>

*Default: False, Saved on the client*

Pillarbox 4:3 resolutions in widescreen</dd>

`vid_ticker [bool]`
<dd>

*Default: False*

Vanilla Doom frames per second indicator</dd>

`vid_vsync [bool]`
<dd>

*Default: False, Saved on the client*

Enable/Disable vertical refresh sync (vsync)</dd>

`vid_widescreen [byte]`
<dd>

*Default: 1, No Enable/Disable, Saved on the client*

Widescreen mode (0: Off, 1: Auto, 2: 16:10, 3: 16:9, 4: 21:9, 5: 32:9)</dd>

`waddirs [string]`
<dd>

*No Enable/Disable, Saved on the server, Saved on the client*

Allow custom WAD directories to be specified</dd>

`wi_oldintermission [bool]`
<dd>

*Default: False, Saved on the client*

Use Vanilla's intermission screen if there are 4 players or less on cooperative gamemodes.</dd></dl>