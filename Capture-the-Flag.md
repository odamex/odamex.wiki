Capture the Flag (CTF) game mode is specified by setting up your [[Server Variables]] and setting `sv_gametype` to `3`.

Odamex default is for 2 teams (`sv_teamsinplay 2`). For 3-team CTF (blue, red, and green flags), set `sv_teamsinplay` to `3`. For Attack and Defend CTF, set `g_sides` to `1`.

# CTF Configuration variables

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

# CTF Mapping

A good CTF will usually have the following characteristics, including (and not necessarily limited to):

1. It is bilateral, that is to say one half of the map is a (near) exact duplicate of the other.
   * A map intended for three teams requires extra thought put into this process.
2. One half will have blue decoration, while the other map will have red decoration.
3. A good number of spawn points for all teams in or near their bases, with few or none close to the map center. They should also face a direction such that newly spawned players won't be confused about what base they're running towards from spawn.
4. Multiple paths from one end of the base to the other (so lookouts from the other team can't check a single point of entry).
5. Multiple points of entry into the base (so that defenders can't camp at one point).

The bare minimum for a functional CTF map are player team starts and flags for the Blue and Red team.
> Important! Even if you place only a Blue and Green base, or a Red and Green base, for a map intended for only two teams, this will not work! You must always have Blue and Red things for any CTF map.

## Standard THINGS

### Player Blue start (team start) (ID:5080)

A spawn point for players on the Blue team.

### Player Red start (team start) (ID:5081)

A spawn point for players on the Red team.

### Player Green start (team start) (ID:5083)

A spawn point for players on the Green team.

### Blue flag (ID:5130)

This is where the Blue team base and flag spawn at.

### Red flag (ID:5131)

This is where the Red team base and flag spawn at.

### Green flag (ID:5133)

This is where the Green team base and flag spawn at.