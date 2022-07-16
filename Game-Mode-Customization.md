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