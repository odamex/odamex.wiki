Horde game mode is specified by setting up your [[Server Variables]] and setting `sv_gametype` to `4`.

# Horde Console Commands

`hordeinfo`

Tells you everything about the current horde wave.  Even works online if you are client.  Sample output is below:

```
[Define: Tangerine Skies]
Weapons: 3 4
Min Group Health: 150
Max Group Health: 300 (Difficulty: E)
Min Total Health: 900 = waveMaxGroup:300 * g_horde_mintotalhp:4 * skillLevel:0.75
Max Total Health: 2250 = waveMaxGroup:300 * g_horde_maxtotalhp:10 * skillLevel:0.75
Goal Health: 1800 = waveMaxGroup:300 * g_horde_goalhp:8 * skillLevel:0.75
[Wave: 1]
State: Pressure
Current Spawn Rate: 2-4sec
Empty/Full Spawn Rate: 1-3sec, 2-6sec
Alive Health: 1530
Killed Health: 210
Boss Health: 0
Boss Damage: 0
```

There are a few things here that require explanation.  Min and Max group health come from the wave definition itself, and determines the lower and upper bound, in HP, that a group of monsters will be spawned with.

Min and Max total health designate the minimum and maximum desired health of monsters that are currently alive in the wave right now.  These are calculated values that take the maximum wave health, various cvars, and the current skill level into account.  When the total number of monsters in the level reaches the maximum wave health, no more monsters are spawned in the level.  However, if you go under the minimum wave health, Horde will start spawning at a frenetic pace until it gets to the minimum.

Current Spawn Rate is a calculated range that dictates how often the game will spawn a group of monsters.  This is faster the closer you get to the minimum total health and slower the closer you get to the maximum total health, which is given by the Empty/Full Spawn Rate.

Finally, Alive Health is how much health's worth of monsters is currently alive in the map.  Killed Health is how much health has been killed by players.  Boss Health and Boss Damage are similar, but for bosses.

`hordedefine all`

Print a list of all known horde wave definitions.

`hordedefine wave <NUMBER>`

Print a list of all horde wave definitions that can be selected on wave `<NUMBER>`.

`hordewave <DEF NAME>`

Restarts the current wave with a new definition named `DEF NAME`.  `DEF NAME` can be a partial string match.

`hordenextwave`

Automatically advances to the next wave.

`hordeboss`

Spawns the boss of the current wave.


# Horde Configuration variables


`g_horde_extralife`

Chance to spawn an `extra life powerup` in Horde.
The value is the chance this spawns when a powerup is awarded, capped at 4x as likely.
If `g_lives` isn't greater than 0, this cvar has no effect. Defaults to `0`.


`g_horde_resurrect`

Chance to spawn a `resurrect teammate powerup` in Horde.
The value is the chance this spawns when a powerup is awarded, capped at 4x as likely.
If `g_lives` isn't greater than 0, this cvar has no effect. Defaults to `0`.

`g_horde_waves`

Number of horde waves per level.  Defaults to `5`.

`g_horde_mintotalhp`

Multiplier for the amount of monster health that the game will spawn at a minimum, below which monsters will start spawning incredibly quickly.  Increasing this number will cause monsters to spawn quicker with fewer monsters in the map.  Defaults to `4`.

`g_horde_maxtotalhp`

Multiplier for the amount of monster health that the game will spawn at a maximum, above which monsters will no longer spawn.  Increasing this number will cause monsters to spawn in slower over a longer period of time.  You do get a larger number of monsters that can exist in the map at once, but most maps get full monsters long before the max total HP and will start tripping over each other and infighting each other to death.  Defaults to `10`.

`g_horde_goalhp`

Multiplier for the amount of monster health that must be killed before the boss will spawn.  Defaults to `8`, and you can see what effect this multiplier has on the current wave using `hordeinfo`.

`g_horde_spawnempty_min`

Minimum number of seconds it takes for a monster to spawn in the horde map when the total HP is closer to the minimum.

`g_horde_spawnempty_max`

Maximum number of seconds it takes for a monster to spawn in the horde map when the total HP is closer to the minimum.

`g_horde_spawnfull_min`

Minimum number of seconds it takes for a monster to spawn in the horde map when the total HP is closer to the maximum.

`g_horde_spawnfull_max`

Maximum number of seconds it takes for a monster to spawn in the horde map when the total HP is closer to the maximum.

# Horde Mapping

Horde uses a number of unique things that spawn monsters and items based on the current `HORDEDEF` definition.  Although you can put vanilla items and monsters in the map, it's not recommended, as this subverts the wave definition and decreases the longevity of the map.

## Standard THINGS

### Player Deathmatch Start (ID:11)

Spawns a Horde player.  This is the only THING grandfathered in from vanilla Doom.  It's generally a good idea for players to have spread out spawn points, though sometimes having spawn points centered around a particular part of the map might make for interesting verisimilitude.

Aside from player starts, there are four types of THINGS that must be on every map.

### Monster Spawner (ID:5302)

Can spawn any type of monster.  Can spawn a maximum of four 64 width monsters arranged in a grid.  Larger monsters can also spawn if there's enough clearance.

### Boss Spawner (ID:5303)

Spawns round bosses.  Can spawn a monster as large as 256 width and 128 units high.

### Supply Cache Spawner (ID:5301)

Spawns weapons and supplies.  The game attempts to ensure that half of the supply cache spawns have an item in them at any given time.

### Powerup Spawner (ID:5307)

Spawns powerups.  Powerups are spawned every 30-45 seconds at one random spawn.  Powerups that are already spawned will "block" the spawn from further spawns until they're picked up.

## Extra THINGS

There are four additional types of monster spawners for special cases.

### Flying Spawner (ID:5304)

Only spawns flying monsters.

### Sniper Spawner (ID:5306)

Only spawns monsters that are 128 units wide or less and has a ranged attack.  Useful for sniper towers with no way to path to the player.

### Thin Monster Spawner (ID:5300)

Only spawns monsters that are 64 units wide or less.  Useful for parts of the map that are hard for fat monsters like Arachnotrons to traverse.

### Thin Sniper Spawner (ID:5305)

Only spawns monsters that are 64 units wide or less and has a ranged attack.  Useful for thin sniper towers that don't have a lot of room to maneuver where a normal sniper monster could get stuck due to not being able to walk.

### Thin Boss Spawner (ID:5308)

Only spawns bosses that are 128 units wide or less. 

# HORDEDEF

This is a text-mode lump that contains horde definitions, much like `MAPINFO`.

A typical definition looks like this:

```
define "My Cool Wave"
{
	grouphealth = 150, 300
	bosshealth = 2000, 4000

	weapons = "Shotgun", "Chaingun", "RocketLauncher"

	addpowerup "GreenArmor"
	addpowerup "Soulsphere"

	addmonster "DoomImp"
	addmonster "Demon"
	addmonster "ShotgunGuy" {
		chance = 0.5
		grouphealth = 120, 240
	}

	addboss "BaronOfHell"
}
```

`define <name>`

Starts a definition with a given name, which is displayed at the start of each round.

`grouphealth = <min>, <max>`

Defines the minimum and maximum size, in HP, of any single spawn of monsters.
In particular, the maximum group health is also used as a multiplier to determine the minimum total, maximum total, and goal health values, as well as indicating how early or late in the game the definition can be chosen.

The maximum grouphealth also dictates which difficulty grade is displayed at the start of each round.

Health Range | Grade | Text Color
------------ | ----- | ----------
0-500        |   E   | Light Blue
501-1000     |   D   | Green
1001-2000    |   C   | Gold
2001-3000    |   B   | Orange
3001-5000    |   A   | Red
5000+        |   X   | Dark Red

`bosshealth = <min>, <max>`

Defines the minimum and maximum size, in HP, of the boss monster or monsters.

`weapons = <weapon>[, weapon][...]`

Defines the weapons that are allowed to be given out by supply caches.
Weapons are given out in order of definition, one per supply cache.
The weapons listed here also implicitly dictates what kinds of ammo a supply cache can dole out.   In other words, if a wave doens't have a Rocket Launcher, the supply cache won't give you rockets either.
As a special case, `Berserk` is also considered a valid weapon, and will give you Berserk fist without the health.

`addpowerup <powerup> [{ ... }]`

Defines a powerup that could spawn in a powerup spawner.  Any item that can be picked up can be added as a powerup.  However, it's usually best to add useful powerups, armor, and possibly even an overpowered weapon like a BFG that you don't want as part of the normal weapon progression.

You can add a braced block after the powerup to specify additional parameters.  Known parameters are:

`chance = <weight>`

The chance that a particular powerup will be spawned.  1.0 is the default.  Numbers below 1.0 imply a lesser chance - for example 0.5 means half as likely.  Numbers above 1.0 imply a greater chance - for example 2.0 means twice as likely.

`addmonster <monster> [{ ... }]`

Defines a monster that could spawn during the round.  You can add a braced block after the monster to specify additional parameters.  Known parameters are:

`chance = <weight>`

The chance that a particular monster will be spawned.  1.0 is the default.  Numbers below 1.0 imply a lesser chance - for example 0.5 means half as likely.  Numbers above 1.0 imply a greater chance - for example 2.0 means twice as likely.

`grouphealth = <min>, <max>`

Defines the minimum and maximum size, in HP, of any single spawn of this particular monster.

`addboss = <monster> [{ ... }]`

Defines a boss that could spawn at the end of round.  You can add a braced block after the boss to specify additional parameters.  Known parameters are:

`chance = <weight>`

The chance that a particular boss will be spawned.  1.0 is the default.  Numbers below 1.0 imply a lesser chance - for example 0.5 means half as likely.  Numbers above 1.0 imply a greater chance - for example 2.0 means twice as likely.

`grouphealth = <min>, <max>`

Defines the minimum and maximum size, in HP, of any single spawn of this particular boss.

There are also some top-level commands other than defines you can use.

`cleardefines`

Clears all previously defined waves.  Note that this clears __all__ defines, including those defined in previously loaded WAD files.

`alias <newname> <oldname>`

Creates an alternative name for an existing object.  **newname** can be any valid string, but **oldname** must be the name of an existing thing.  Intended to be used for DeHackEd monsters, so you can refer to modified monsters by a convenient name instead of being forced to remember which thing a particular monster replaces.