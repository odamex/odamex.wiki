# MAPINFO

Odamex supports three MAPINFO format types listed below.

## Hexen-style MAPINFO

Hexen-style MAPINFO is merely the foundation of ZDoom-style MAPINFO (old format). All of the Hexen definitions are supported by ZDoom-style MAPINFO. More information is available in the [Doom Wiki](https://doomwiki.org/wiki/MAPINFO) article.

## ZDoom-style MAPINFO (old format)

The original ZDoom MAPINFO format (also referred to as "old format") was a ZDoom extension of the definitions possible in Hexen MAPINFO. The full list of definitions available with ZDoom-style MAPINFO (old format) is available on the [ZDoom Wiki](https://zdoom.org/wiki/MAPINFO_(old_format)).

Note that Odamex does _**not**_ support new format MAPINFO, aka [ZMAPINFO](https://zdoom.org/wiki/MAPINFO), which was introduced in ZDoom 2.3.0. See [this PR (pull request)](https://github.com/odamex/odamex/pull/858) for details.

It's important to note that Odamex doesn't yet support all of the MAPINFO (old format) definitions. Here will be listed the ones not supported with the hopes they will be marked off the list in future Odamex updates.

### Episode Definitions

<ul>
<strong>name &lt;nice name&gt;</strong><br/>
<strong>lookup &lt;keyword&gt;</strong>
</ul>

### Map Definitions

<ul>
<strong>adddefaultmap</strong><br/>
<strong>gamedefaults</strong><br/>
<strong>doublesky</strong><br/>
<strong>sky1 &lt;texture&gt; &lt;scrollspeed&gt;</strong>

* NOTE: The sky1 MAPINFO definition works. However, the &lt;scrollspeed&gt; property doesn't.

<strong>sky2 &lt;texture&gt; &lt;scrollspeed&gt;</strong><br/>
<strong>cdid &lt;CD identification number&gt;</strong><br/>
<strong>exitpic &lt;picname&gt;</strong>

* NOTE: exitpic (and enterpic) are supported. However, [intermission scripts](https://zdoom.org/wiki/MAPINFO/Intermission_definition) (defined by <code>enterpic $LUMPNAME</code>) aren't.

<strong>enterpic &lt;picname&gt;</strong>

* NOTE: See above.

<strong>intermusic &lt;musicname&gt;</strong><br/>
<strong>bordertexture &lt;picname&gt;</strong><br/>
<strong>specialaction &lt;monstertype&gt;, &lt;action special&gt;, &lt;arg1&gt;, ...</strong><br/>
<strong>specialaction_killmonsters</strong><br/>
<strong>lightning</strong><br/>
<strong>vertwallshade &lt;amount&gt;</strong><br/>
<strong>horizwallshade &lt;amount&gt;</strong><br/>
<strong>clipmidtextures</strong><br/>
<strong>forcenoskystretch</strong><br/>
<strong>skystretch</strong><br/>
<strong>autosquences</strong><br/>
<strong>strictmonsteractivation</strong><br/>
<strong>laxmonsteractivation</strong><br/>
<strong>missileshootersactivateimpactlines</strong><br/>
<strong>missilesactivateimpactlines</strong><br/>
<strong>fallingdamage</strong><br/>
<strong>monsterfallingdamage</strong><br/>
<strong>oldfallingdamage</strong><br/>
<strong>strifefallingdamage</strong><br/>
<strong>forcefallingdamage</strong><br/>
<strong>nofallingdamage</strong><br/>
<strong>teamdamage &lt;amount&gt;</strong><br/>
<strong>airsupply &lt;amount&gt;</strong><br/>
<strong>filterstarts</strong><br/>
<strong>allowrespawn</strong><br/>
<strong>teamplayon</strong><br/>
<strong>teamplayoff</strong><br/>
<strong>noinventorybar</strong><br/>
<strong>keepfullinventory</strong><br/>
<strong>infiniteflightpowerup</strong><br/>
<strong>allowcrouch</strong><br/>
<strong>normalinfighting</strong><br/>
<strong>totalinfighting</strong><br/>
<strong>f1 &lt;image&gt;</strong><br/>
<strong>checkswitchrange</strong><br/>
<strong>nocheckswitchrange</strong><br/>
<strong>translator &lt;lumpname&gt;</strong><br/>
<strong>unfreezesingleplayerconversations</strong><br/>
<strong>Compatibility options</strong><br/>
</ul>

### Cluster Definitions

<ul>
<strong>hub</strong>
</ul>

### Skill Level Definitions

<ul>
<strong>dropammofactor &lt;decimal number&gt;</strong><br/>
<strong>name &lt;name&gt;</strong><br/>
<strong>playerclassname &lt;class&gt; &lt;name&gt;</strong><br/>
<strong>textcolor &lt;color&gt;</strong><br/>
</ul>

## UMAPINFO

UMAPINFO is a standard map list format supported by several source ports. Odamex has supported it since version 10.0.0. More information, including a list of supported source ports, is in the [Doom Wiki](https://doomwiki.org/wiki/UMAPINFO) article.

### Episode Definition

When making new episodes in UMAPINFO, there is no separate Episode Definition, unlike MAPINFO. Rather, new episodes are defined by attaching them to the first map of an episode with the `episode` definition.

The `clearepisodes` MAPINFO definition is performed in UMAPINFO by first defining an episode as `episode = clear`, followed by another `episode` definition listing the actual desired episode properties. Here's an example that creates a new episode in the E1M# maps titled "Rescue on Bazoik". Subsequent maps should _not_ have `episode` definitions unless they are the first levels of other new episodes (e.g., E1M2, E1M3, etc.).

```
map E1M1
{
	levelname = "Landing Zone"
	levelpic = "WILV00"
	nextsecret = "E1M9"
	skytexture = "CQSKY1"
	partime = 110
	episode = clear
	episode = "M_EPI1", "Rescue on Bazoik", "r"
}
```

SPECIAL NOTE: The `key` MAPINFO property is defined in UMAPINFO by a single character given in quotation marks after the title. However, it is important to note that this character **_must be lower case_** or it **_will not work_**. This is in case you're trying to copy definitions from SIGIL or SIGIL II. The UMAPINFO lumps made in those two mods are buggy.

### Combining UMAPINFO and MAPINFO

NOTE: If you include both a MAPINFO and UMAPINFO lump, Odamex will only load UMAPINFO regardless of the lump order.

The disadvantage of using UMAPINFO while modding for Odamex is that you'll be missing out on a number of ZDoom features present in its original MAPINFO format. The advantage is that you can make a mod compatible with a wider array of source ports.