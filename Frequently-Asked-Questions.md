# General Questions

## Why Odamex?
Odamex follows the philosophy of the free software movement. We feel that as a community we can make our software better. Since we feel so strongly about this belief we have chosen to release the Odamex source code under the GNU GPLv2 [[license]].

## Will Odamex support advanced features?
That depends entirely on what you consider advanced features. Odamex strives for full Boom and MBF21 + DSDHacked compatibility, has partial support for various ID24 features, and also has other enhancements over regular Doom such as mouse look and jumping (which can both be turned off on the server level).

## Where is the best place to get help with Odamex fast?
If our wiki does not answer your questions, the best place to ask for help is our [Discord](https://discord.gg/X4vyaWBxrD) server. Many users are online that are willing to help within minutes. After that would of course be our [Message Boards](https://odamex.net/boards).

## I'm on Windows and am using a portable zip release and Odamex won't launch or is just a black screen?
You probably have an outdated MS Visual C++ runtime. Run the exe found in the redist folder to install the version required by Odamex.

## I'm using the Linux Flatpak version and want to launch Odamex from a third-party launcher. How do I do that?
If the launcher supports typing in any command for launching, use `flatpak run net.odamex.Odamex client` for the client and `flatpak run net.odamex.Odamex server` for the server.

Ex.

<img width="566" height="203" alt="image" src="https://github.com/user-attachments/assets/ad2752b4-2f3e-4b9e-ac82-a22ce2c9cf64" />

Otherwise, if the launcher requires a path to an executable, create a text file with the following contents (replace "client" with "server" if you want to launch a server instance):
```bash
#!/bin/sh
flatpak run net.odamex.Odamex client "$@"
```
The name and location of this file does not matter, but you will need to mark it as executable. Your file browser probably has an option to do this in the right-click context menu. If not, open a terminal and type `chmod +x <path to your file>`. Now, this file can be used as the Odamex executable in launchers that require a file path.

# Requirements

## What platforms can Odamex run on?

Odamex has been tested and has been confirmed to compile and run on the following operating systems and chipsets:

* Intel x86
  * Windows 8+
  * Linux
  * FreeBSD
  * OpenBSD
  * Solaris
  * Mac OS X
* PowerPC
  * Mac OS X
  * Linux
* SPARC
  * Solaris
* CONSOLE
  * Microsoft Xbox
    * (Only versions of Odamex 0.8.X and older will work. Most Xbox-oriented servers use 0.7.0 instead of 0.8.X due to bugs in the latter. The cause is 0.8.X's usage of SDL2, and Xbox's lack of support for it. Modern Odamex versions getting Xbox support will likely not happen.

      Additionally, binary downloads of the Xbox port can't be provided due to licensing issues using Microsoft's official Xbox Development Kit. See [this file](https://github.com/odamex/odamex/blob/stable/Xbox/README.Xbox) for details.)
  * Nintendo Wii (Experimental)
    * (See above Xbox note. Additionally, online connectivity doesn't work. See [this message board post](https://odamex.net/boards/index.php?topic=2323.0) for details.)

If your operating system and chipset combination is not listed above, however, this does not necessarily mean that Odamex will not run on it. Odamex was designed with portability in mind, and it may very well run on your favorite system and we may not even know it. If you can get Odamex to compile and run on an operating system/chipset combination not listed here, please let us know.

## Are there any set hardware requirements?

Not really. Given the software requirements being fulfilled, Odamex has run on pretty much everything we've thrown at it. If you can find a hardware combination that fulfills the software requirements but that Odamex will not run on, let us know.

## What data files are required?

A retail copy of Doom, Doom II or Final Doom are required in order to play those games.  For a free alternative, check out [FreeDoom](https://freedoom.github.io/).  Odamex also works with Chex Quest and HacX.

# Playability

## What's up with this? I can't connect to some of the servers!

Updates to the codebase are frequent. There are some servers which are running out-of-date versions of Odamex, some that are running the latest public release of Odamex, and some that are running SVN versions of Odamex. We suggest that all servers and clients run the latest public (stable) release of Odamex unless they are specifically marked as development servers. If you see someone running an older version, please contact the server administrator.

## There seems to be some weird behavior in general. Odamex acts funny/disconnects me unexpectedly/crashes/other bad things.

Bugs, unfortunately, are a real and present part of software development. Odamex is no exception. The good news, however, is that you - yes you - regardless of software development or prior experience, can help us track down and fix these bugs. Please read the section on [[Bugs]] for more information on how you can help.

## Help! Everyone moves too fast and I get killed within seconds!

Please read the article about [[gameplay]] for a short introduction to Doom's very unique style of Deathmatch.

## I am a veteran doom2.exe player. What does Odamex offer me?

With the default server configuration, Odamex offers a client/server multiplayer environment that closely emulates the standard gameplay mechanics created by id Software back in 1993 with the initial release of Doom. Additionally, the default mouse settings match that of the original exe. However the option for ZDoom mouse options is also present.

## I love enhanced gameplay and features. What does Odamex offer me?

Players who prefer an enhanced experience to Doom can play in teamplay modes, such as Team Deathmatch and Capture the Flag. They also have the option to jump and to use freelook to guide their vertical aiming on servers which allow it (see the `sv_freelook` and `sv_allowjump` [[server variables]]). Widescreen support, uncapped framerate, and limited ZDoom 1.23 support are also optional features.

## How do I record and/or playback Demo files?

Odamex supports its own demo format as well as playback of classic and extended format Doom demos. Check out the `netrecord` and `netplay` [[Server Commands]].

# Security

## What is being done about the security of Odamex?

- Multiple master support has been added to protect our network
- All important communication paths have challenge/response spoof protection
- `rcon_password` uses MD5 digest so that passwords are not sent in plain text

## How will cheaters be dealt with?

Please see our information on cheating in the [[Cheating]] article.

# Development

## I want to contribute to Odamex! What can I do to help?

There are many things you can do to contribute to Odamex. You could help by reporting [[bugs]] or by spreading the word around to your friends. If you are a programmer, you can submit changes by [[submitting pull requests]] to the development team for possible inclusion in the next revision.

## I found a bug! What should I do?

Please post your bug to [Github Issues](https://github.com/odamex/odamex/issues).

# Banning Players

## Are wildcards supported for IPs?

Yes, wildcards can be used in the add and delete commands. But, you can not use them in the delete commands in order to wildcard-delete all entries. (For example, putting 127.*.*.* will delete the 127.*.*.* entry but not the 127.0.0.1 entry)

## Do I need to type in the entire IP?

No. Incomplete IPs will be completed by using the last octet of the IP. For example, "addban 0" will add an entry for 0.0.0.0, "addban 127.0" will add an entry for 127.0.0.0, and "addban *" will add an entry for *.*.*.*, creating a exceptionlist-required server.

## What exactly is the exception list and what can I do with it?

The exception list is basically the "whitelist" to the server. It negates entries that are put in the ban list. This is important for those caught in a wildcard IP ban. Also, if you want a private server without using passwords, you can wildcard IP ban everybody (*.*.*.*) and make exceptions as you see fit.

## Will the Odamex staff produce or require a "global ban/exception list" in order to reside on the Odamex master list?

**No.** All bans and exceptions are completely at the server level. However, this does not stop server administrators from cooperating with each other and creating their own "global list". The Odamex staff is not responsible for any list created under a group of servers.

## Is there a simple way to maintain a ban/exception list between multiple servers?

If you maintain multiple servers and would like shared ban/exception lists, you can combine `exec` along with `sv_endmapscript`.

On initial server launch you can include:

```
+exec /ban/list/location +sv_endmapscript "exec /ban/list/location"
```

The ban list file should contain the following:

```
addban 127.0.0.1 Server abuse
addban 192.168.1.* Cheating
addexception 192.168.1.100 Caught in range ban
```

The following commands will add bans and exceptions accordingly. The ban list will be updated at the end of the map, note however that any banned clients that are connected will not be removed if they are still inside the server, if they disconnect their ban will take effect on the next map load.

# Odamex's Community Views

## What is Odamex's server management and community policy?

First and foremost, our community is strongly against [[cheating]].

Secondly, we are against the "big brother" mentality. Our reach and authority only applies to the services we provide. The Odamex team is not interested in policing every server, nor are we interested in micromanaging every little bit of use of our products. It is thanks to the individuals that volunteer their time that we are able to offer what we do for you, the player.

We are for transparency, open discussion and understanding of issues, and we are always willing to discuss them rationally if a problem happens to arise.

# Misc

## What does the name "Odamex" mean?

The word Odamex is not necessarily an acronym. It is not represented as such anywhere in the application or this website. However, it was originally thought of as such, so included below are some ideas of what it could be:

 - What fraggle says when he is trying to get X working in Linux. "&lt;fraggle&gt; oh, damn X!"
 - "Oh! Yes! Fur!" as read in Russian
 - Online Doom Multiplayer EXperience