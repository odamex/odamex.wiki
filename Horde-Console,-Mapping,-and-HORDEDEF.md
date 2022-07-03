# Horde Console Commands

`hordeinfo`

Tells you everything about the current horde wave.  Even works online if you are client.  Sample output is below:

```
[Define: Tangerine Skies]
Min Group Health: 150
Max Group Health: 300
Min Total Health: 900 = maxGroup:300 * cvar:4 * skill:0.75
Max Total Health: 2250 = maxGroup:300 * cvar:10 * skill:0.75
Goal Health: 1800 = maxGroup:300 * cvar:8 * skill:0.75
[Wave: 1]
State: Pressure
Alive Health: 900
Killed Health: 750
Boss Health: 0
Boss Damage: 0
```

Under Min, Max and Goal health, `maxGroup` is the maximum group spawn of the current define, `cvar` is the configured multiplier for that kind of health, and `skill` is a multiplier based on `sv_skill`, with UV being full difficulty and lesser skills scaling the numbers down.

The "State" can be one of four things; Starting, Pressure, Relax or WantBoss.  Starting is the preliminary breather at the start of a wave.  Pressure means the game is actively spawning in monsters until it hits the maximum threshold.  Relax means that game is giving you a breather until you hit the minimum threshold.  WantBoss means the gamemode is trying to spawn in all bosses for the wave before going back to Pressure/Relax.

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

`g_horde_waves`

Number of horde waves per level.  Defaults to `5`.

`g_horde_mintotalhp`

Multiplier for the amount of monster health that the game must go below before it starts spawning monsters again.  Defaults to `4`, and you can see what effect this multiplier has on the current wave using `hordeinfo`.

`g_horde_maxtotalhp`

Multiplier for the amount of monster health that the game must go above before it stops spawning monsters and lets you kill them.  Defaults to `10`, and you can see what effect this multiplier has on the current wave using `hordeinfo`.

`g_horde_goalhp`

Multiplier for the amount of monster health that must be killed before the boss will spawn.  Defaults to `8`, and you can see what effect this multiplier has on the current wave using `hordeinfo`.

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
