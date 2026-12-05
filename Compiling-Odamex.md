* [Windows](#windows)
  * [Visual Studio Steps](#visual-studio-steps)
    * [Windows 7](#windows-7)
    * [Prerequisites](#prerequisites)
    * [Downloading a ZIP](#downloading-a-zip)
    * [Cloning the GitHub Repository (Windows)](#cloning-the-github-repository-windows)
    * [Using CMake](#using-cmake)
    * [Using Visual Studio](#using-visual-studio)
* [MacOSX](#macosx)
* [Linux](#linux)
  * [Arch Linux](#arch-linux)
  * [Ubuntu](#ubuntu)
  * [Fedora](#fedora)

# Windows

The easiest way to compile on Windows is to grab a copy of [Visual Studio](https://visualstudio.microsoft.com/downloads/) (2019 or later) as that has native CMake support when you install the C++ desktop development workload. Simply check out or unzip Odamex, navigate to the folder (at the start, click Open a local folder) and Visual Studio with the help of CMake will create solution files for you and facilitate compiling out of the box.

Of course, if one were so inclined, they could do this manually with:

```
cmd
cd odamex
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=RelWithDebInfo
```

But that would require a Windows version of [Cmake3](https://cmake.org/download/).

## Visual Studio Steps

### Windows 7

If you're using Windows 7, there's a few additional things you'll need to install on top of everything else.

1. Windows Update [KB4457144](https://www.catalog.update.microsoft.com/Search.aspx?q=KB4457144)
2. [MicrosoftRootCertificateAuthority2011.cer](http://go.microsoft.com/fwlink/?linkid=747875&clcid=0x409)
   1. Double-click "MicrosoftRootCertificateAuthority2011.cer".
   2. Click "Install Certificate…".
   3. When prompted for a location, select "&#9673; Place all certificates in the following store", then "Browse…".
   4. Select "&#128193; Trust Root Certificate Authorities", then "OK".
   5. You're ready to click "Next >", then "Finish".
   6. Wait a few seconds. You should get a "Security Warning" pop-up. Select "Yes".
3. [Microsoft .NET Framework 4.7.2](https://support.microsoft.com/en-us/topic/microsoft-net-framework-4-7-2-offline-installer-for-windows-05a72734-2127-a15d-50cf-daf56d5faec2)

### Prerequisites

#### [Git](https://github.com/git-for-windows/git/releases)

This is optional, but strongly recommended, and mandatory if you want to start [[Submitting Pull Requests]].

1. During installation, when you're asked to choose "**the default editor used by Git**", select either [Notepad++](https://notepad-plus-plus.org/) (recommended) or Notepad.
2. When you're asked to configure "**the line ending conversions**", select "&#9673; **Checkout as-is, commit Unix-style line endings**".
3. When you're asked to "**Choose a credential helper**", select "&#9673; **None**".
   * Check [here](https://stackoverflow.com/questions/37182847/how-do-i-disable-git-credential-manager-for-windows) for an explanation why.
4. You can now proceed with the rest of the defaults to "Install".

#### [CMake](https://github.com/Kitware/CMake/releases)

#### [Python](https://www.python.org/downloads/windows/)

Python is required to build odamex.wad beginning with Odamex 12.2.0. Odamex will not compile in Visual Studio without Python and odamex.wad. Supported versions are 3.7.0 or newer. The latest tested at time of writing is 3.14. It's recommended to download and install Python directly through their website.

> NOTE: You can also install Python 3 through the Visual Studio Installer "Individual components" tab later in this process. Search for "Python 3" and select either "32-bit" or "64-bit" to match your Windows architecture. E.g., `Python 3 64-bit (3.9.13) (out of support)`. Though this is not the recommended approach due to Visual Studio's available Python versions not being kept up to date.

#### [Visual Studio](https://visualstudio.microsoft.com/vs/older-downloads/)

The free Community Edition is fine for our purposes. At least 2019 is required because of a change in Odamex 12.1.0. A Windows 11 function was introduced, `PROCESS_POWER_THROTTLING_IGNORE_TIMER_RESOLUTION`. In order to compile Windows builds of Odamex 12.1.0 and later, we need the Windows 11 SDK (minimum version [10.0.22000.0](https://learn.microsoft.com/en-us/answers/questions/797603/getprocessinformation-processpowerthrottling-does)). The Windows 11 SDK (for building Windows 11 apps) can be installed on the Windows 7 OS, so Visual Studio 2019 will still work.

For best results, it is highly recommended to not manually download and install the Windows 11 SDK through [Microsoft's website](https://learn.microsoft.com/en-us/windows/apps/windows-sdk/downloads), as it's possible to download versions from here that CMake can't find. Instead, we should install it within the Visual Studio Installer (either during a fresh installation, or for customizing existing Visual Studio installations).

The Visual Studio Installer will provide a list of Windows 11 SDKs that CMake can find, so if you absolutely have to, you can manually download one of the listed versions. It just so happens that [Window's website](https://learn.microsoft.com/en-us/windows/apps/windows-sdk/downloads) lists 10.0.22621.0, so you can optionally download the [ISO file](https://go.microsoft.com/fwlink/?linkid=2312900) from there. Ideally, you should be installing components exclusively through the Visual Studio Installer.

1. Run the installer. The first thing it will do is download the installer (lol).
2. When you're asked to choose "what to install", scroll down and select "&#128437; **Desktop development with C++**".
> <img width="1156" height="624" alt="Odamex_VS2019_0" src="https://github.com/user-attachments/assets/93ab2831-0082-4957-84f8-acb80d43ef9e" />
3. Go to the "Individual components" tab at the top, and search for "Windows 11 SDK".
4. Select the highest version (10.0.22000.0 minimum).
> <img width="1156" height="624" alt="Odamex_VS2019_1" src="https://github.com/user-attachments/assets/253e0336-a040-4ce7-b43c-4b3f8a52216d" />
5. Click "Install" (you can choose to "Download all, then install", or leave it at "Install while downloading").
   * &#128161; Hint: While it's installing, you should probably uncheck "Start after installation" since there's a few things we still need to do.
   * &#128161; Hint: If you get an error message that says "Failed to download channel", you can safely ignore it with "OK".
6. When it's done and it asks you to restart, do so.

### Downloading a ZIP

This is the recommended option if you just want to build a specific release version of Odamex, or whatever the latest stable release is.

1. Go to the [GitHub](https://github.com/odamex/odamex/releases) or [SourceForge](https://sourceforge.net/projects/odamex/files/) releases pages for the version you want.
2. Download one of the files named "odamex-src-#.#.#.zip" or "odamex-src-#.#.#.tar.*z". You should have a new folder called "odamex-src-#.#.#".

### Cloning the GitHub Repository (Windows)

This is what you need to do if you're looking to start contributing to Odamex and [[Submitting Pull Requests]], or alternatively build a specific prerelease version (i.e., commit).

Note that there are a few different ways to do this. This is just going through the simplest way(s).

1. Browse to the folder in your computer you want to download Odamex to, and right-click in it ("C:\SLN" in our example).
> <img width="820" height="599" alt="Odamex_VS2019_2" src="https://github.com/user-attachments/assets/d7e43321-bb30-45a0-b0ac-e9a140f9b3aa" />
2. Select "&#10070; Git Bash Here".
3. Run (or copy and paste) the following command: `git clone --recurse-submodules https://github.com/odamex/odamex`
   * &#128161; Hint: The above will download Odamex to the "odamex" folder. You can also format it like so to download it to any arbitrary folder: `git clone --recurse-submodules https://github.com/odamex/odamex "odamex custom name"`
4. You can close Git now and start CMake.

### Using CMake

1. In "Where is the source code:", put in the folder that either Git downloaded or you extracted, and in "Where to build the binaries:", put in the new folder where want Visual Studio to actually work out of. Make sure this is a distinct folder that tells you what kind of build it is, like the version of Odamex, if it's x86 (32-bit) or x64 (64-bit), etc. In our example, it's "12-1-0_x64".
> <img width="560" height="614" alt="Odamex_VS2019_3" src="https://github.com/user-attachments/assets/4735aec2-3b5c-4772-9bb6-ac2647b91090" />
2. Click "Configure", then click "Yes" if CMake asks you you want to make a new folder (you do).
3. Change the project generator to your version of Visual Studio (2019 in our example). Change the platform to "Win32" for 32-bit, or "x64" for 64-bit ("x64" is the default).
> <img width="516" height="404" alt="Odamex_VS2019_4" src="https://github.com/user-attachments/assets/40a198fb-557e-427a-a0c9-5470b0dd9796" />
4. Click "Finish". The process will take awhile; you can go take a break and do something.
5. If everything went well, you should get no error pop-ups, the top should be filled in with red text lines, and the last line in the bottom should say something like: `Configuring done (1274.3s)`.
   * &#128161; Hint: There are tweaks you can do here for custom builds, but they're outside the scope of this basic tutorial.
6. Click "Generate". This should take no time at all. When it's done, you can close CMake.

### Using Visual Studio

1. If prompted upon launch, click "&#128459; Open a project or solution".
> <img width="1026" height="682" alt="Odamex_VS2019_5" src="https://github.com/user-attachments/assets/cb619782-c799-419e-89c6-4b8fa471549f" />
2. Browse to the new folder you made in CMake ("C:\SLN\odamex\12-1-0_x64" in our example), and select "odamex(.sln)".
3. When Visual Studio loads your .SLN file, you'll see a toolbar at the top that shows "Debug". You can change this to "Debug", "MinSizeRel", "Release", and "RelWithDebInfo". "Debug" is for testing development builds and PRs, while "RelWithDebInfo" is what the official binaries are built as.
> <img width="1040" height="744" alt="Odamex_VS2019_6" src="https://github.com/user-attachments/assets/52f26399-2e2a-4201-aae5-4a2bf052becd" />
* &#9888; CAUTION: "MinSizeRel" and "Release" won't compile properly in Visual Studio!
4. When you're done, go to "Build>&#119556; Build Solution" in the top toolbar.
5. This will be another lengthy wait while the bottom console outputs progress updates. If all goes well, it should end with:<br/>`========== Build: 14 succeeded, 0 failed, 0 up-to-date, 2 skipped ==========`

Congratulations, Odamex is compiled! To see the fruits of your labour, go to your CMake-created folder ("C:\SLN\odamex\12-1-0_x64" in our example), then "client" for odamex.exe, "odalaunch" for odalaunch.exe, or "server" for odasrv.exe, then the folder for your build type ("Debug" or "RelWithDebInfo").

#### Debugging

If you try to start the program from within Visual Studio ("&#11208; Local Windows Debugger"), and get an error pop-up:

> &#9940; Unable to start program

1. Go to the "Solution Explorer" (appearance and exact location may vary slightly by Visual Studio version), and select the "Solution…" tab.
> <img width="1040" height="744" alt="Odamex_VS2019_7" src="https://github.com/user-attachments/assets/36be9873-75e0-4506-8fd7-2f5d6b6f189a" />
2. Right-click the start of the tree, "Solution 'Odamex'", and select "&#128295; Properties".
3. In the left-hand pane, select "&#9698; Common properties", and change the "Single startup project" from "ALL_BUILD" to whatever you want to run (e.g., odalaunch for the launcher, odamex for the main client, and odasrv for the server).
> <img width="800" height="550" alt="Odamex_VS2019_8" src="https://github.com/user-attachments/assets/6aab7447-ce7c-44a1-ba61-66009601f5fc" />

# MacOSX

## MacOS 14 (Sonoma) and newer

1. Install homebrew if you don't already have it https://docs.brew.sh/Installation
2. Install the dependencies
```bash
brew install cmake ninja zstd wxwidgets sdl2 sdl2_mixer pkg-config python
```
3. Clone and cmake with ninja into whatever directory -
```bash
git clone https://github.com/odamex/odamex.git --recurse-submodules
cd odamex
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug -DUSE_LTO=0
```
4. If you encounter any build errors during the cmake command due to missing libraries, install them with brew, restart terminal, delete and remake build folder, run the cmake command again
5. After successful cmake, run the build command with cmake or ninja
```bash
ninja -C build
```
6. For debugging, you need to manually make debug symbols on Mac OS using dsymutil
```bash
dsymutil build/client/odamex.app/Contents/MacOS/odamex -o build/client/odamex.app.dSYM
dsymutil build/odalaunch/odalaunch.app/Contents/MacOS/odalaunch -o build/odalaunch/odalaunch.app.dSYM
dsymutil build/server/odasrv -o build/server/odasrv.dSYM
```
7. You can now debug in VS Code using the CodeLLDB extension and this example launch.json file
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug Odamex",
            "type": "lldb",
            "request": "launch",
            "program": "${workspaceRoot}/build/client/odamex.app",
            "args": [],
            "cwd": "${workspaceRoot}"
        }
    ]
}
```

# Linux

Python is required to build odamex.wad. Supported versions are 3.8 or newer. The latest tested at time of writing is 3.14. This should be preinstalled on just about any Linux distribution from 2020 or later.

## Arch Linux

### Quick Start

1. Ensure you have the dependencies

```bash
sudo pacman -S libpng wxwidgets-qt5 wxwidgets-gtk3 sdl2 sdl2_mixer cmake curl libx11
```

2. Now you can clone and compile Odamex

```bash
git clone https://github.com/odamex/odamex.git /tmp/odamex
cd /tmp/odamex
git checkout stable
mkdir build && cd build
# if you are installing to develop, you probably want -DCMAKE_BUILD_TYPE=Debug instead.
cmake .. -DCMAKE_BUILD_TYPE=Release
make
sudo make install
```

You can now `rm -rf /tmp/odamex` to clean up.

### Installing from the AUR

Odamex has an unofficial AUR at [here](https://aur.archlinux.org/packages/odamex)

### Running

Make sure `/usr/local/bin` is in your `PATH` as it's the default installation location for `odamex` `odalaunch` and `odasrv`

## Ubuntu

### Obtaining Odamex
This is the bare minimum amount of libraries and utilities to build "odasrv", the server binary. If you spend any amount of time building applications on Linux, it's probable you have one or more of these already installed. Before doing anything else, run the following in a Terminal window:
1. `sudo apt install build-essential cmake zlib1g-dev git libzstd-dev libx11-dev`
2. Also use `cd` to navigate to the directory where you want the Odamex source to be downloaded and built in.

#### Downloading a TAR

This is the recommended option if you just want to build a specific release version of Odamex, or whatever the latest stable release is.

1. Go to either [GitHub releases](https://github.com/odamex/odamex/releases) or [SourceForge](https://sourceforge.net/projects/odamex/files/Odamex/).
2. Download either "odamex-src-#.#.#.tar.gz" or "odamex-src-#.#.#.tar.xz" to the folder where you want Odamex to be built in.
   * **_DO NOT_** select a source download with a ".zip" extension unless you like dealing with phantom build errors.
4. In your still-open Terminal window, run `tar xf [odamex src file]`.
5. Run `cd odamex-src-#.#.#` (the folder created by the `tar xf` command).

#### Cloning the GitHub Repository (Linux)

This is recommended if you want to either contribute to or test development builds, or run them altogether.

1. With your Terminal window still open in your download directory, run `sudo apt install git` (if you do not already have Git installed).
2. Run `git clone --recurse-submodules https://github.com/odamex/odamex`
   * If you forgot to add `--recurse-submodules`, you can run `git submodule update --init --recursive` within the "odamex" source directory. The [submodules are mandatory](https://discord.com/channels/236518337671200768/846889670289653812/1051336247815180328) for compiling Odamex from a GitHub clone!
3. `cd odamex`

If you intend to build the absolute latest dev version with the most recent (potentially unstable) commits, you're done for now. If you want to build the latest stable version, you can use this trick:

4. `git checkout $(git describe --tags $(git rev-list --tags --max-count=1))`
   * NOTICE: This puts the repository in a ‘detached HEAD’ state. Good for conveniently compiling the latest stable release, but bad for making changes you want to push online. If you want to learn more about this command, visit [this Stack Overflow question](https://stackoverflow.com/questions/17414104/git-checkout-latest-tag#comment84339741_22857288).

### Compile odasrv (server binary)

1. `mkdir build`
   * This is optional, but helps to keep the odamex directory tidy.
2. `cd build`
3. `cmake -DBUILD_CLIENT=0 -DBUILD_LAUNCHER=0 -DBUILD_TESTS=0 -DCMAKE_BUILD_TYPE=**** ..`
   * `****` can be `None`, `Debug`, `Release`, `RelWithDebInfo`, or `MinSizeRel`. You can also omit `-DCMAKE_BUILD_TYPE=` and just run `cmake ..` (this will default the build to "RelWithDebInfo").
   * > 11.1.0 specifically requires `-DZLIB_INCLUDE_DIR=/usr/include/` to be added your cmake command due to the following error: `Could NOT find ZLIB (missing: ZLIB_INCLUDE_DIR) (found version "1.3.1")` (fix courtesy of DoomJoshuaBoy).
4. `make`

### Compile odamex.wad

* odamex.wad will be built when building either the client or server.
* It requires Python 3.7.0 (the `python3` package) or newer, which is preinstalled on all supported versions of Ubuntu (20.04 and newer).

### Compile odamex (client/main application)

* `sudo apt install libasound2-dev libcurl4-gnutls-dev libpng-dev libportmidi-dev libsdl2-dev libsdl2-mixer-dev libx11-dev`
  * If installing libsdl2-mixer-dev fails due to broken packages, you’ll also need to do one of two things:
    * `sudo apt remove libegl1`<br/>`sudo apt install libegl1`
    * `sudo apt upgrade`
* `cmake -DBUILD_TESTS=0 -DCMAKE_BUILD_TYPE=**** -DUSE_INTERNAL_PNG=1 ..`
  * You can skip `-DUSE_INTERNAL_PNG` if you run `sudo apt install libpng-dev`, or if you already have "libpng-dev" installed.

### Compile odalaunch (GUI server browser)

* `sudo apt install libwxgtk3.0-gtk3-dev` or `sudo apt install libgtk3.2-dev`
  * This a case where depending on your distro or even version of Ubuntu (as it updates), the command and what "wxwidgets" library to install could be different. There are several different ways "wxwidgets" headers can be obtained depending on what your graphical environment is.

### Choose What to Compile

If you've already ran the full installation command (`sudo apt install build-essential cmake git libasound2-dev libcurl4-gnutls-dev libsdl2-mixer-dev libwxgtk3.0-gtk3-dev libx11-dev zlib1g-dev`), but only want to compile certain parts of Odamex (odasrv, odamex, or odalaunch), you can add the following cmake flags (they're all turned "On" by default) to the `cmake` command:

* `-DBUILD_SERVER=0`
* `-DBUILD_CLIENT=0`
* `-DBUILD_LAUNCHER=0`
* `-DBUILD_TESTS=0`

### What is Built

When you want to copy things over to a single folder, this is what to look for in the following directories:

* /build/client/libportmidi.a
* /build/client/libtextscreen.a
* /build/client/odamex
* /build/client/odamex.wad
* /build/odalaunch/odalaunch
* /build/server/odamex.wad
* /build/server/odasrv
* /build/wad/odamex.wad

## Fedora

Instructions are the same as Ubuntu, but the packages required for the dependencies differ.

To install the minimal dependencies required to build `odasrv` and `odamex.wad`:
```
sudo dnf install make cmake g++ zlib-ng-compat-devel libzstd-compat-devel
```

The following installs the additional packages are to build the client, `odamex`:
```
sudo dnf install alsa-lib-devel libcurl-devel libpng-devel sdl2-compat-devel SDL2_mixer-devel
```

To install dependencies for building the launcher, `odalaunch`:
```
sudo dnf install wxGTK-devel
```