Odamex supports extensive means of customizing game modes.

`sv_gametype`

Sets the baseline game mode:

- 0: Cooperative
  - The standard players versus monsters.  Slay monsters and collect keys in the level to reach the exit.
- 1: Deathmatch
  - Free-for-all melee.  Whoever gets the most kills in the game wins the match.
- 2: Team Deathmatch
  - Team melee.  Players are put on a team, and whichever team gets the most combined kills in the game wins the match.
- 3: Capture The Flag
  - Objective-based team game mode.  Take the enemy flag to your own flag stand to score a point, but sometimes your 
- 4: Horde
  - Players work together to cull a limitless wave of monsters.  Kill enough of them, and you can survive to fight another day.
    - Numbers higher than 4 will set it to Horde.

`sv_friendlyfire`

When set, players can injure others on the same team.  This applies to PvE and Team games, but not FFA gamemodes.

`sv_scorelimit`

The number of times a team must score the objective in a team-based gametype such as CTF.

`sv_teamspawns`

Turns all team spawns into normal deathmatch spawns - in effect, turning the map into a TDM map.

`sv_allowexit`

Allow exiting the level in all gamemodes.

`sv_doubleammo`

Give out skill 1 and 5 double ammo drops regardless of difficulty.

`sv_weapondamage`

Scaler percentage to multiply player weapon damage by.

`sv_fraglimit`

Number of frags (player kills) before a player or team wins the game.

`sv_fastmonsters`

If enabled, monsters move at skill 5 speeds.

`sv_monsterdamage`

Scaler percentage to multiply monster weapon damage by.

`sv_fragexitswitch`

When enabled, pressing the exit switch or crossing the exit line in a level will instantly kill you.

`sv_infiniteammo`

Turns on infinite ammo for all weapons.

`sv_itemsrespawn`

Respawn all items on a timer when picked up.

`sv_respawnsuper`

Enables invisibility or invulnerability powerup respawning.

`sv_itemrespawntime`

When item respawn is enabled, this controls how long it takes for items to respawn.  Doom default is 30 seconds.

`sv_monstersrespawn`

If true, monsters will respawn after being killed much like they do on skill 5.

`sv_nomonsters`

Disable monsters appearing on the map.  Note that some deathmatch maps have monsters in them, either on purpose or as a WAD-specific effect.

`sv_monstershealth`

Scaler percentage to multiply monster health by.

`sv_skill`

Skill setting to use in the game.

- 0: No things are spawned in the level at all.
- 1: I'm Too Young To Die - Easy monster and item layout, double ammo, halved player damage.
- 2: Hey Not Too Rough - Easy monster and item layout.
- 3: Hurt Me Plenty - Normal monster and item layout.
- 4: Ultra-violence - Hard monster and item layout.
- 5: Nightmare! - Hard monster and item layout, double Ammo, fast and respawning monsters, no cheats.

`sv_timelimit`

The number of minutes it takes for the game mode to end, if no other win condition has been hit.

`sv_weaponstay`

Weapons stay where they are when picked up, instead of vanishing.

`sv_keepkeys`

If a player dies and respawns, they keep all keys they had when they died.

`sv_sharekeys`

If a player picks up a key, the key is immediately shared with everyone on the server.

`sv_forcerespawn`

Force players into respawning when they die.  Without this, players can stay dead as long as they like.

`sv_forcerespawntime`

Force players into respawning after the given timeout, in seconds.

`sv_spawndelaytime`

Prevent players from immediately respawning until this number of seconds has passed.

`sv_unblockplayers`

When enabled, players who are friendly with each other can walk through each other, and their projectiles do not hit them.

`g_gametypename`

This is a custom name for the game mode.  If left blank, a default name is intuited based on other settings.  Note that this name DOES NOT appear in any known server browser.

`g_spawninv`

Customize what inventory the player should spawn with.  See the section below on "Spawn Inventory" for details.  If you're looking for the setting that gives a player respawn invulnerability, this is where you do it.

`g_ctf_notouchreturn`

If set to true, the CTF flag no longer returns when you touch it, instead forcing you to wait for it to time out.

`g_rounds`

Adds rounds to the current game mode.

- In Coop, enabling this allows you to limit the number of attempts in the map before the map is considered lost and the intermission is shown.
- In PvP game modes, the conditions under which you would normally win the game now only win a single round.  After each round, the map resets to its original state for another around.  The game is won based on round wins either through `g_roundlimit` for most wins after `n` rounds or `g_winlimit` once someone reaches `n` round wins.

`g_sides`

Adds "sides to team game modes.  This is quite context specific and currently only applies to certain game modes.

- In CTF, the game is turned into something called "Attack & Defend CTF".
  - In each round, one team is on defense, the other teams are on offense.
  - Teams that are on offense do not have a flag, instead they merely have a capture point.  Their job is to capture the defender flag before time runs out.
  - Teams that are on defense have a flag, but have no objective to take.  Their job is to defend the flag until time runs out.
  - Blue is always on defense first.  Once the round is over, the next defender is red, then green (if enabled) then back to blue.

`g_roundlimit`

Number of total rounds the game can go on for before the game ends.  Of note, this setting can also be used in Survival to limit the number of attempts the players have on a particular map.

`g_lives`

Number of lives a player has per round.  When lives are > 0, the following additional win or loss conditions are enabled.

- In Coop, all players losing their lives results in a round/game loss for the entire server.
- In Deathmatch, the last player with lives left is the winner of the round/game.
- In Team Deathmatch, the last team with players who have lives left is the winner of the round/game.

`g_lives_jointimer`

Normally, when lives are enabled, you can't join the in-progress round or game.  This variable gives you a little bit of leeway in that you _are_ allowed to join the game `n` seconds after the round or game starts.

`g_winlimit`

Number of round wins a player or team can have before the game is considered won.

`g_winnerstays`

If enabled, the winner of the last round stays in the game, and the loser is spectated.

`g_preroundtime`

Sets the amount of time before the round starts that the players can run around jockeying for position.

`g_postroundtime`

Sets the amount of time after the round that a player can cool off from the previous round.

`g_coopthingfilter`

Remove Coop things from the map.  Useful if the map you are playing is too generous with their coop loadouts.

- 0: All Coop things are retained.
- 1: Only Coop weapons are removed.
- 2: All Coop things are removed.

`g_resetinvonexit`

Reset players to their starting inventory on level exist.  Mostly useful for coop modes to prevent carrying an overpowering loadout from level to level.  Can also be used in single-player.

`sv_warmup`

Enable a 'warmup mode' before the match starts.  When the game is in warmup, enough players must "ready up" in order for the match to start.

`sv_warmup_autostart`

When warmup mode is in use, this is a fractional percentage - from 0.0 to 1.0 - for how many players need to warm up before the match starts.

`sv_countdown`

Number of seconds to wait before starting the game from warmup or restarting the game.