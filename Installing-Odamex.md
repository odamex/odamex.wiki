As of now, binary packages are available on the Windows and OS X platforms, and as a Flatpak for Linux platforms. For all other platforms, please refer to [[Compiling Odamex]] for compiling instructions for your operating system. Binary packages are built from various GitHub snapshots, and the source is a tarballed version of GitHub snapshots as well. You can download Odamex binaries from the following:

* [Github Releases](https://github.com/odamex/odamex/releases)
* [SourceForge](https://sourceforge.net/projects/odamex/files/)

# Windows

## Windows Installer

This is the preferred install method for Odamex. Downloading and then running the installer will present two options:

<ul>
<strong>→ Install for me only (recommended)<br/>
⛨ Install for all users</strong>
</ul>

**Install for me only:** This option installs Odamex to the Programs directory for the currently logged in user.  This does not require Administrator permissions, and is considered the “safe” option.

**Install for all users:** This option installs Odamex to Program Files.  This is handy if your computer has multiple user accounts and you want a single version of Odamex accessible to all of them.  However, installing for all users requires administrative permissions.

No matter which option you choose, installing Odamex using the installer will do three important things.

* All savegames, configurations, saved demos, and screenshots will be written to your “My Documents” directory, under “My Games” and then “Odamex”.
* Odamex demos (files with the extension ODD) will be configured to open automatically with Odamex.
* You will be able to uninstall Odamex from “Add/Remove Programs”.

## Windows Zip

If you do not care to install Odamex, there is also a portable distribution available.

You can obtain this package either on the [Downloads](https://odamex.net/downloads) page or through the dropdown options in the website’s navigation bar. Simply extract the .ZIP file to a new folder, and Odamex can run directly out of said folder.

Unlike the installed version, the portable version of Odamex will save savegames, configurations and screenshots to the extracted program folder.  It will also not automatically assign demos (.ODD files) to be opened by Odamex, although you can override this manually by either attempting to open an .ODD file, or right clicking on one and selecting “Open with”. Both should take you to a dialogue box that says, “Windows can't open this type of file (.odd)”. Do the following:

1. "**Try an app on this PC ↓**"
2. Make sure that "**Always use this app to open .odd files**" is checked (🗹)
3. Scroll all the way down until you get to "**Look for another app on this PC**".
4. Navigate in the folder explorer to where the Odamex client, odamex.exe, is installed or unzipped to. Click it.

# Mac OSX

You can find a **.DMG** (Disc image!) file on the [Downloads](https://odamex.net/downloads) page! Most Mac applications downloaded from outside the Store come inside a DMG file. Double-click the DMG file to open it, and you’ll see a Finder window. Often these will include the application itself, some form of arrow, and a shortcut to the Applications folder. Simply drag the application’s icon to your Applications folder and you’re done: **Odamex is ready to go!**

# Linux

Odamex has a Flatpak distribution available. When checking out the [Downloads](https://odamex.net/downloads) page, download one of the ".flatpak" options. Visit [Flathub](https://flathub.org/en/apps/net.odamex.Odamex) for more information.

If Flatpak doesn't work for you, you may need to try [[Compiling Odamex]] for your distro.

# Installing a Doom Resource File

[TO DO]

# Obtaining a Resource File from Doom Versions Installed From Steam

[TO DO, https://odamex.net/wiki/How_to_install#Obtaining_a_resource_file_from_Doom_versions_installed_from_Steam is quite out of date]

# Running Odamex

Odamex comes with three binary executables :

* **Odalaunch**: This is the official Odamex Launcher. You will use this to see online servers and join online games.
* **Odamex**: This is the Odamex executable. If you want to hop directly into the program for Singleplayer or testing purposes, this is what you want. Please note that there is no "listen server" functionality at this time, and you must connect to a dedicated server to actually play a multiplayer game.
* **Odasrv**: This is the dedicated server executable.

# See Also

[[Setting Odamex up on Debian]]