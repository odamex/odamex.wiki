## Odamex 0.5.0 (r1793)

Release date: August 24th, 2010

### Changes

General Odamex Changes:
<ul>
Dozens of bug fixes and code optimizations.<br/>
Further improved netcode for large games and coop.<br/>
Improved weapon/item desync issues.<br/>
Improved Odamex protocol.<br/>
<code>logfile</code> ccmd reimplemented and improved. Servers now log at start up by default.<br/>
Added new console command <code>waddirs</code>. This command, when set by users, will allow odamex to search any directories listed for iwads and pwads.<br/>
Boom editing features are now fully supported.<br/>
Chex Quest now recognized as an iwad. It will automatically load chex.deh along with chex.wad if it is found.<br/>
Removal of gold team support. Odamex will eventually move towards dynamic team settings.
</ul>

Odamex Client Changes:
<ul>
New reorganized, scrollable menus.<br/>
Fix saving/loading for single player games.<br/>
Allow resolutions to be set manually when <code>autoadjust_video_settings</code> cvar is disabled.<br/>
Addition of Chocolate Doom's Endoom viewer. Toggled with <code>r_showendoom</code> cvar.<br/>
ALT+F4 now brings up the quit screen on windows platforms.
</ul>

Odamex Server Changes:
<ul>
Most server cvars are now preceded by a sv_* prefix. For more information, visit [[Server Variables]].<br/>
A new cvar, <code>sv_motd</code>, which will display a "Message of the Day" to any connecting clients.<br/>
Changed cvar <code>co_level8soundfeature</code> to be under server control.
</ul>

Odamex Launcher Changes:
<ul>
Improved GUI.<br/>
New graphical ping indicators.<br/>
New server detail window which shows server version, revision, and settings.
</ul>

### [Downloads](http://sourceforge.net/projects/odamex/files/Odamex/0.5.0/)

[Mac OSX Binaries](http://sourceforge.net/projects/odamex/files/Odamex/0.5.0/Odamex-OSX-0.5.0.dmg/download)

[Windows Binaries](http://downloads.sourceforge.net/project/odamex/Odamex/0.5.0/odamex-win32-0.5.0.zip?use_mirror=voxel)

[Windows Installer](http://downloads.sourceforge.net/project/odamex/Odamex/0.5.0/odamex-win32-0.5.0.exe?use_mirror=voxel)

[Source Code](http://downloads.sourceforge.net/project/odamex/Odamex/0.5.0/odamex-src-0.5.0.tar.bz2?use_mirror=voxel)

# Odamex 0.4.X Series

## Odamex 0.4.4 (r1352)

Release date: December 25th, 2009

### Changes

General Odamex Changes:
<ul>
General bug fixes and code optimizations.<br/>
Further improved client/server sector desyncs.<br/>
Improved dehacked/bex support.<br/>
Fixed memory corruption issue that affected Plutonia 2 pwad.
</ul>

Odamex Client Changes:
<ul>
Spynext works in cooperative once again.<br/>
Resolved "No Player # Start" disconnect from servers.<br/>
Fixed bug that allowed player to obtain the SSG in Ultimate Doom.<br/>
Odamex will now run with <code>-nomusic</code> in Linux unless a timidity.cfg is found. This prevent a crash caused by SDL_mixer.
</ul>

Odamex Server Changes:
<ul>
Resolved memory leak issues.<br/>
Fixed server crash when using <code>clearmaplist</code> on win32 machines<br/>
A new cvar, <code>sv_unblockplayers</code>, allows server administrators to make it so that players may pass through eachother. Useful to prevent forward progression by problematic players in cooperative.<br/>
Random item spawns in CTF appear to be corrected with revision 1284.<br/>
Cheats should work correctly for clients now when they are enabled server side.
</ul>

Odamex Launcher Changes:
<ul>
General code optimizations<br/>
Increased Mac OSX support
</ul>

### [Downloads](http://sourceforge.net/projects/odamex/files/Odamex/0.4.4/)

[Mac OSX Binaries](http://sourceforge.net/projects/odamex/files/Odamex/0.4.4/odamex-osx-0.4.4.dmg/download)

[Windows Binaries](http://downloads.sourceforge.net/project/odamex/Odamex/0.4.4/odamex-win32-0.4.4.zip?use_mirror=voxel)

[Windows Installer](http://downloads.sourceforge.net/project/odamex/Odamex/0.4.4/odamex-win32-0.4.4.exe?use_mirror=voxel)

[Source Code](http://downloads.sourceforge.net/project/odamex/Odamex/0.4.4/odamex-src-0.4.4.tar.bz2?use_mirror=voxel)

## Odamex 0.4.3 (r1228)

Release date: March 7th, 2009

### Changes

General Odamex Changes:
<ul>
Improved client/server sector desyncs<br/>
General bug fixes and code optimizations
</ul>

Odamex Client Changes:
<ul>
Windowed clients can now be scaled to the next supported resolution by just dragging the window.<br/>
Video mode testing has been restored in the options menu.<br/>
Player color selection now allows for a wider range of colors to be selected from the menu.<br/>
A new cvar, <code>co_level8soundfeature</code>, allows clients to toggle the vanilla doom map08 full volume behavior.<br/>
A new cvar, <code>snd_samplerate</code>, now allows clients to change the sound sample output rate.
</ul>

Odamex Server Changes:
<ul>
<code>sv_itemrespawntime</code> cvar allows servers to modify the amount of time (in seconds) for items to respawn.<br/>
Players no longer retain keys picked up in the previous map in coop.<br/>
<code>+map</code> and <code>-warp</code> command line parameters now work on server boot and will override the first map in a maplist.
</ul>

Odamex Launcher Changes:
<ul>
Team Deathmatch servers reporting incorrectly has been corrected.<br/>
Directory browsing has been made more user friendly.
</ul>

### [Downloads](http://sourceforge.net/projects/odamex/files/Odamex/0.4.3/)

[Mac OSX Binaries](http://downloads.sourceforge.net/project/odamex/Odamex/0.4.3/odamex-osx-0.4.3-r1245.dmg?use_mirror=voxel)

[Windows Binaries](http://downloads.sourceforge.net/project/odamex/Odamex/0.4.3/odamex-win32-0.4.3.zip?use_mirror=voxel)

[Windows Installer](http://downloads.sourceforge.net/project/odamex/Odamex/0.4.3/odamex-win32-0.4.3.exe?use_mirror=voxel)

[Source Code](http://downloads.sourceforge.net/project/odamex/Odamex/0.4.3/odamex-src-0.4.3.tar.bz2?use_mirror=voxel)

## Odamex 0.4.2 (r1169)

Release date: October 8th, 2008

### Changes

General Odamex Changes:
<ul>
Manual flag return CTF behavior corrected<br/>
Added separate CTF sound channels to prevent CTF sound cancelling<br/>
General bug fixes and code optimizations<br/>
Wall humping can now be heard again<br/>
Silent BFG behavior corrected
</ul>

Odamex Client Changes:
<ul>
Modified SDL corrects choppy mouse movement for Windows users (thanks to the [ioquake3](http://ioquake3.org/) project<br/>
Game state saving/loading restored from Zdoom 1.22 (was stripped in csDoom 0.6.2)<br/>
Players who join a server during a game are properly displayed as spectators
</ul>

Odamex Server Changes:
<ul>
<code>sv_gametype</code> cvar replaces deathmatch, teamplay, and usectf cvars.<br/>
<code>sv_teamspawns</code> cvar is implemented, allowing for DM on maps with only team starts or random spawns in team modes.<br/>
<code>sv_shufflemaplist</code> cvar is implemented.<br/>
<code>sv_doubleammo</code> cvar is implemented.
</ul>

### [Downloads](http://sourceforge.net/project/showfiles.php?group_id=144102&package_id=158375&release_id=631813)

[Windows Binaries](http://downloads.sourceforge.net/odamex/odamex-win32-0.4.2.zip?use_mirror=voxel)

[Windows Installer](http://downloads.sourceforge.net/odamex/odamex-win32-0.4.2.exe?use_mirror=voxel)

[Source Code](http://downloads.sourceforge.net/odamex/odamex-src-0.4.2.tar.bz2?modtime=1223492102&big_mirror=0)

## Odamex 0.4.1 (r1037)

Release date: August 3rd, 2008

### Changes

General Odamex Changes:
<ul>
Freelook issues resolved<br/>
General bug fixes and code optimizations<br/>
Improved weapon desyncs<br/>
Moving platforms move smoother now<br/>
Passworded server support<br/>
Wad Downloading Fixed
</ul>

Odamex Client Changes:
<ul>
Client joined/left notifications (cl_connectalert)<br/>
More mouse code improvements<br/>
"serverinfo" console command now outputs current server CVARs neatly
</ul>

Odamex Server Changes:
<ul>
Autoaim freelook bug fixed<br/>
<code>sv_emptyreset</code> CVAR works correctly again<br/>
New <code>sv_flooddelay</code> CVAR limits incoming client text by a specified time<br/>
Servers now sync CVAR states with clients
</ul>

Odamex Launcher Changes:
<ul>
Launcher now pulls servers from every specified master address
Minor improvements and fixes
</ul>

### [Downloads](https://sourceforge.net/project/showfiles.php?group_id=144102&package_id=158375&release_id=617533)

[Windows Binaries](http://downloads.sourceforge.net/odamex/odamex-win32-0.4.1.zip?use_mirror=voxel)

[Windows Installer](http://downloads.sourceforge.net/odamex/odamex-win32-0.4.1.exe?use_mirror=voxel)

[Source Code](http://downloads.sourceforge.net/odamex/odamex-src-0.4.1.tar.bz2?modtime=1217760636&big_mirror=0)

## Odamex 0.4.0 (r916)

Release date: June 6th, 2008

### Changes

Though this changelog hardly represents all changes between 0.3 and 0.4, some of the following changes will be more noticeable to the general user.

General Odamex Changes:
<ul>
New upstream release<br/>
General bug fixes and code optimizations<br/>
Improved stability<br/>
Improved client/server network prediction<br/>
Cooperative gameplay improvements<br/>
Spectator Support<br/>
True doom2.exe physics further replicated
</ul>

Odamex Client Changes:
<ul>
Mouse code improvements<br/>
Multiplayer target HUD<br/>
New audio code from Chocolate-Doom<br/>
Updated odamex.wad resources, new CTF sprites<br/>
Vastly improved doom2.exe demo playback
</ul>

Odamex Server Changes:
<ul>
New maplist options for server<br/>
Server banlist support<br/>
Server whitelist support
</ul>

Odamex Launcher Changes:
<ul>
Ability to specify Odamex directory<br/>
Multi-threaded server querying<br/>
Launcher remembers window size after closing
</ul>

### [Downloads](https://sourceforge.net/project/showfiles.php?group_id=144102&package_id=158375&release_id=604857)

[Windows Binaries](http://downloads.sourceforge.net/odamex/odamex-win32-0.4.zip?modtime=1212705764&big_mirror=0)

[Windows Installer](http://downloads.sourceforge.net/odamex/odamex-win32-0.4.exe?modtime=1212705743&big_mirror=0)

[Source Code](http://downloads.sourceforge.net/odamex/odamex-src-0.4.tar.bz2?modtime=1212706143&big_mirror=0)

# Odamex 0.3 (and older)

## Odamex 0.3 (r476)

Release date: November 4th, 2007

### Changes

A myriad of changes have been added since the previous version, such as:
<ul>
Removal of non-free resources<br/>
Cvar and code additions, removals and cleanups<br/>
Single player mode readded<br/>
More bug fixes<br/>
Demo compatibility fixes<br/>
Launcher improvements<br/>
</ul>

A comprehensive list of changes can be found in the CHANGELOG file shipped with Odamex.

### [Downloads](https://sourceforge.net/project/showfiles.php?group_id=144102&package_id=158375&release_id=551707)

[Mac OS X Binaries](http://downloads.sourceforge.net/odamex/odamex-0.3-osx.zip?modtime=1194368610&big_mirror=0)

[Windows Binaries](http://downloads.sourceforge.net/odamex/Odamex-0.3-win32.zip?modtime=1194135365&big_mirror=0)

[Source Code](http://downloads.sourceforge.net/odamex/Odamex-0.3-src.tar.bz2?modtime=1194169236&big_mirror=0)

## Odamex 0.2a (r149)

Release date: February 20th, 2007

### [Downloads](https://sourceforge.net/projects/odamex/files/Odamex/0.2a/)

[Windows Binaries](http://downloads.sourceforge.net/odamex/odamex-win32-0.2a-2.zip?modtime=1172012137&big_mirror=0)

[Source Code](http://downloads.sourceforge.net/odamex/odamex-src-0.2a-1.tar.bz2?modtime=1171989471&big_mirror=0)

## Odamex 0.1a

Release date: January 19th, 2007. 

### [Downloads](https://sourceforge.net/projects/odamex/files/Odamex/0.1a/)

[Mac OS X Binaries](http://downloads.sourceforge.net/odamex/odamex-osx-0.1a-r73.tar.bz2?modtime=1169498045&big_mirror=0)

[Windows Binaries](http://downloads.sourceforge.net/odamex/odamex-win32-0.1a.zip?modtime=1169233836&big_mirror=0)

[Source Code](http://downloads.sourceforge.net/odamex/odamex-src-0.1a.tar.bz2?modtime=1169156922&big_mirror=0)