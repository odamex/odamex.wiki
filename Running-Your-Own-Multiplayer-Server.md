Setting up an Odamex server (for Doom multiplayer) is quite straightforward — but the details depend on your operating system and whether you want to host locally or make the server public online.

Here’s a complete step-by-step guide:

# 🧱 1. Prerequisites
Install Odamex:

Download Odamex from https://odamex.net/downloads

Have an [iwad](https://doomwiki.org/wiki/IWAD) file available (like doom2.wad from Doom II).
Odamex and odasrv will detect your iwads automatically if you have any Doom games installed via Steam or GOG. If Odasrv does not detect your iwad, feel free to copy them into a location odasrv can find them on your computer:

`Windows: C:\Users\<YourName>\Odamex\wads`

`Linux / MacOS: ~/.odamex/`

# ⚙️ 2. Run the Dedicated Server (odasrv)
The full Odamex package includes a server executable called odasrv.
You can launch odasrv via command line or by double clicking odasrv, or odasrv.exe on Windows, or odasrv.app on MacOS. If odasrv launches for a split second and exits, an iwad was not found and odasrv exited.

With the Flatpak installation of Odamex, run `flatpak run net.odamex.Odamex server`

## You can pass commands to odasrv to start the server with the requested settings.

Example command:
`odasrv -iwad doom2.wad -waddirs "c:\iwads;c:\pwads" -file mymap.wad +sv_hostname "My Doom Server" +sv_maxplayers 8 +map map01 +skill 4`

Explanation:

-waddirs → tells Odamex where your wad files are located to load

-iwad doom2.wad → Path to your main IWAD

-file mymap.wad → Any custom PWADs (optional)

+sv_hostname "My Doom Server" → Name shown in the server browser

+sv_maxplayers 8 → Max number of players

+map map01 → Starting map 

+skill 4 → Skill level (1 = easiest, 5 = hardest)


# 🧩 3. Configuration File Option
You can also use a server config file (odasrv.cfg or custom name) instead of typing everything in each time.

Example configuration files that can be tweaked come with every install of Odamex in the config-samples folder where Odamex is installed.
To launch odasrv with a saved configuration file, use:

`odasrv -config c:\path\to\myconfig.cfg`

If no `-config` option is used, odasrv will attempt to load a config named `odasrv.cfg` from the default config location:
|OS|Location|
|-|-|
|Windows (installer) | `C:\Users\<username>\Documents\My Games\Odamex |
|Windows (portable zip) | Same directory that `odasrv.exe` is in|
|macOS/Linux/BSD| `~/.odamex`|

# 🌐 4. Making It Public
Odasrv defaults to being seen online. If your Server is not showing up, likely your firewall or network configuration is blocking odasrv from allowing connections. 

Be sure to:
* [[Port Forward]] port 10666 UDP on your router to your machine.
* Ensure there is a firewall exceptions for odasrv.
* set "sv_upnp 1"
* set "sv_usemasters 1"
(These can go in odasrv.cfg.)


# 🧍‍♂️ 5. Joining the Server
Other players can find your server in Odalauncher, Doom Explorer, Doomseeker, ODX, or any other launcher that supports Odamex.

You can connect to your server from Odamex via the command line:

`connect localhost`

For further help, be sure to start a discussion or join the Odamex discord for assistance.
