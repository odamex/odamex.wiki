Command line parameters are passed when the program is started. Below are a list of commonly used command line parameters. Those prefixed with - can only be passed when the application is started, while + denotes a console command. A console command can also be passed while the application is running.

`--version`
* Prints the version to stdout. On win32 client, outputs to a file in the CWD.

`+exec x`
* Loads the commands located in the specified file (x being the file path).

`-config x`
* Loads an alternate configuration file (as opposed to `odasrv.cfg` in the current folder or `~/.odamex/odasrv.cfg`).

`-port x`
* A UDP port to listen on.

`-waddir x`
* A folder to search for PWADs. odasrv will search the following locations for PWADs and IWADs (in this order):
  * `-iwad/-file` (full paths or relative to current working folder)
  * `-waddir`
  * `$DOOMWADDIR` (environment variable, not recommended)
  * `$DOOMWADPATH` (environment variable)
  * `$HOME` (environment variable)
* When specifying multiple paths in `-waddir`, separate them by spaces. When specifying multiple paths in an environment variable, separate them by semicolons (i.e. `export DOOMWADPATH=/usr/local/games/WADs;/usr/local/share/games/WADs`).

`-iwad x`
* Specifies the full path to the IWAD to use. Alternately, a path relative to `-waddir` can be given.

`-deh x`
* Specifies the full path to a standalone DeHackEd patch to use. Alternatively, a path relative to `-waddir` can be given.

`-bex x`
* Specifies the full path to a standalone BEX patch to use. Alternatively, a path relative to `-waddir` can be given.

`-devparm x`
* Runs the server in development mode.

`-skill x`
* Skill level.
  * 0: No things mode
  * 1: I'm too young to die
  * 2: Hey not too rough
  * 3: Hurt me plenty
  * 4: Ultra-Violence
  * 5: Nightmare (typical value for multiplayer games)
* Note that if using offline, the `-warp` parameter must also be used.

`-warp x`
* Starts the server on the specified map. For Ultimate DOOM-/Chex Quest-style maps, the format is `-warp 1 5` (for E1M5). For DOOM II-style maps, it's `-warp 15` (for MAP15).

`+map x`
* Adds a map to the map rotation list. Separate multiple maps with spaces.

`-timer x`
* A timelimit

`-avg x`
* Austin Virtual Gaming mode, Deathmatch and 20 minute time limit.

`-background x`
* [TO DO]

`-file x`
* A PWAD or PWADs to load. Separate multiple PWADs with a space, i.e.:
  * `-file "dwango5.wad" "judas23_.wad"`

`+logfile x`
* Sets the file and/or director to create a logfile for all activities during the server or game. If just a single name, a log file with the specified name will be created in the same directory the odamex or odasrv binaries are located (if used offline or online, respecitvely). If a whole directory is specified, it will be made there (e.g., `/home/share/mylog.log`).
  * Note that if you do not specify a file extension in your file name, the log file will be extensionless. 

`-heapsize x` DEPRECATED
* Sets the amount of memory, in megabytes, to be allocated for the Zone memory allocator.
* No longer does anything and will be removed in the future.

`-maxclients x`
* The maximum number of clients that can connect to the server. x can be a whole number from 0 to 255.

`-stepmode x`
* [TO DO]

`-blockmap x`
* [TO DO]

`-noflathack`
* [TO DO]