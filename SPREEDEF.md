# SPREEDEF (Odamex)

SPREEDEF is a lump exclusive to Odamex used to define information about kill sprees and multi-kills, including their colors, text, and sounds.

There are 6 predefined spree levels, triggered after a set number of kills. The 6th level continues repeating to emphasize dominance.

Multi-kills are also defined in this lump.

---

## Overview

SPREEDEF defines:

- Spree thresholds
- Multi-kill timing
- Display text and colors
- Sound effects

It supports:

- LANGUAGE lump tokens (strings beginning with `$`)
- Inline comments using `//`

---

## Structure

The SPREEDEF lump must begin and end with `{` and `}`.

```
{
    // definitions here
}
```

---

## Required Keys

- `spreekillinterval` (Default: 5)  
  Number of kills required to trigger a spree in PvP.

- `spreedamageinterval` (Default: 10000)  
  Amount of damage required to trigger a spree in PvE.

- `multikillinterval` (Default: 4)  
  Time window (in seconds) between kills to count as a multi-kill.

- `spreeendedplayertext`  
  Text shown when a spree is ended by another player.

- `spreeendedselftext`  
  Text shown when a spree is ended by the player or environment.

- `spreeendedmonstertext`  
  Text shown when a spree is ended by a monster.

- `repeatingspreetext`  
  Text shown when the maximum spree level repeats.

---

## Spree Definitions

- Must start at `spree 1`
- Must be sequential with no gaps

Example:

```
spree 1 = {
    color = "brick"
    text = "$OSPREE1"
    broadcasttext = "$OBSPREE1"
    gamesfx = "spree/spree1"
}
```

### Spree Keys

- `color` — Text color  
- `text` — Name of the spree (can use LANGUAGE token)  
- `broadcasttext` — Message shown to other players  
- `gamesfx` — Sound effect (SNDINFO token)

### Broadcast Text Tokens

- `%o` — player name (spree holder)  
- `%s` — spree name  

Example:

```
"%o is on a %s!"
```

---

## Multi-Kill Definitions

- Must start at `multi 2`
- Must be sequential with no gaps

Example:

```
multi 2 = {
    color = "blue"
    text = "$OMULTI2"
    gamesfx = "multi/multi2"
}
```

### Multi-Kill Keys

- `color`
- `text`
- `gamesfx`

---

## Colors

```
brick, tan, gray, grey, green, brown, gold, red, blue,
orange, white, yellow, untranslated, black, lightblue,
cream, olive, darkgreen, darkred, darkbrown, purple,
darkgray, darkgrey, cyan
```

---

## Default Spree Levels

### Killing Sprees (PvP kills / PvE damage)

- Killing Spree — 5 / 5000  
- Rampage — 10 / 10000  
- Dominating — 15 / 15000  
- Unstoppable — 20 / 20000  
- Untouchable — 25 / 25000  
- Legendary — 30 / 30000  

---

## Multi-Kill Chains

- Double Kill — 2  
- Triple Kill — 3  
- Multi Kill — 4  
- Ultra Kill — 5  
- Overkill — 6  
- Mega Kill — 7  
- Monster Kill — 8  
- Mythic Kill — 9  
- Killionaire — 10  
- Terminator — 11+  

---

## Behavior

SPREEDEF modifies Odamex behavior so that:

- Spree and multi-kill intervals are defined here
- All spree text and broadcast messages are defined here
- Spree end messages are defined here
- Maximum spree level repeats indefinitely

---

## Example

```
{
    // Spree intervals
    spreekillinterval = 5
    spreedamageinterval = 5000

    // Multi kill interval
    multikillinterval = 4

    // Spree messages
    spreeendedplayertext = "$OSPREEENDP"
    spreeendedselftext = "$OSPREEENDS"
    spreeendedmonstertext = "$OSPREEENDM"
    repeatingspreetext = "$OSPREEREP"

    // Sprees
    spree 1 = {
        color = white
        text = "$OSPREE1"
        broadcasttext = "$OBSPREE1"
        gamesfx = "spree/spree1"
    }

    spree 2 = {
        color = blue
        text = "$OSPREE2"
        broadcasttext = "$OBSPREE2"
        gamesfx = "spree/spree2"
    }

    spree 3 = {
        color = green
        text = "$OSPREE3"
        broadcasttext = "$OBSPREE3"
        gamesfx = "spree/spree3"
    }

    spree 4 = {
        color = yellow
        text = "$OSPREE4"
        broadcasttext = "$OBSPREE4"
        gamesfx = "spree/spree4"
    }

    spree 5 = {
        color = cyan
        text = "$OSPREE5"
        broadcasttext = "$OBSPREE5"
        gamesfx = "spree/spree5"
    }

    spree 6 = {
        color = gold
        text = "$OSPREE6"
        broadcasttext = "$OBSPREE6"
        gamesfx = "spree/spree6"
    }

    // Multi kills
    multi 2 = {
        color = white
        text = "$OMULTI2"
        gamesfx = "multi/multi2"
    }

    multi 3 = {
        color = tan
        text = "$OMULTI3"
        gamesfx = "multi/multi3"
    }

    multi 4 = {
        color = blue
        text = "$OMULTI4"
        gamesfx = "multi/multi4"
    }

    multi 5 = {
        color = brick
        text = "$OMULTI5"
        gamesfx = "multi/multi5"
    }

    multi 6 = {
        color = cyan
        text = "$OMULTI6"
        gamesfx = "multi/multi6"
    }

    multi 7 = {
        color = cream
        text = "$OMULTI7"
        gamesfx = "multi/multi7"
    }

    multi 8 = {
        color = orange
        text = "$OMULTI8"
        gamesfx = "multi/multi8"
    }

    multi 9 = {
        color = purple
        text = "$OMULTI9"
        gamesfx = "multi/multi9"
    }

    multi 10 = {
        color = darkgreen
        text = "$OMULTI10"
        gamesfx = "multi/multi10"
    }

    multi 11 = {
        color = gold
        text = "$OMULTI11"
        gamesfx = "multi/multi11"
    }
}
```