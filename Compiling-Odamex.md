# Windows

The easiest way to compile on Windows is to grab a copy of [Visual Studio](https://visualstudio.microsoft.com/downloads/) (2017, 2019 or 2022) as that has native CMake support when you install the C++ desktop development workload. Simply check out or unzip Odamex, navigate to the folder (at the start, click Open a local folder) and Visual Studio with the help of CMake will create solution files for you and facilitate compiling out of the box.

Of course, if one were so inclined, they could do this manually with:

```
cmd
cd odamex
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=RelWithDebInfo
```

But that would require a Windows version of [Cmake3](https://cmake.org/download/).

NOTE: Microsoft Visual Studio will offer the following build types:

* Debug
* MinSizeRel
* Release
* RelWithDebInfo

MinSizeRel and Release will not compile! As a matter of fact, the official Odamex releases are compiled as RelWithDebInfo.

## Odamex 12.1.0 (and later)

Beginning with Odamex 12.1.0, a Windows 11 function was introduced, `PROCESS_POWER_THROTTLING_IGNORE_TIMER_RESOLUTION`. In order to compile Windows builds of Odamex 12.1.0 and later, we need the Windows 11 SDK (minimum version [10.0.22000.0](https://learn.microsoft.com/en-us/answers/questions/797603/getprocessinformation-processpowerthrottling-does)). The Windows 11 SDK (for building Windows 11 apps) can be installed on the Windows 10 OS, so Visual Studio 2022 will still work.

For best results, it is highly recommended to not manually download and install the Windows 11 SDK through [Microsoft's website](https://learn.microsoft.com/en-us/windows/apps/windows-sdk/downloads), as it's possible to download versions from here that CMake can't find. Instead, we should install it within the Visual Studio Installer (either during a fresh installation, or for customizing existing Visual Studio installations).

<img width="1238" height="626" alt="Visual_Studio_Windows_SDK" src="https://github.com/user-attachments/assets/28326f8b-9047-4bd6-bd87-65d764ab98c2" />

In the above example, we're selecting "Windows 11 SDK (10.0.22621.0)".

The Visual Studio Installer will provide a list of Windows 11 SDKs that CMake can find, so if you absolutely have to, you can manually download one of the listed versions. It just so happens that [Window's website](https://learn.microsoft.com/en-us/windows/apps/windows-sdk/downloads) lists 10.0.22621.0, so you can optionally download the [ISO file](https://go.microsoft.com/fwlink/?linkid=2312900) from there. Ideally, you should be installing components exclusively through the Visual Studio Installer.

# MacOSX

**Needs to be written. Please contribute!**

# Linux

## Arch Linux

### Quick Start

1. Ensure you have the dependencies

```bash
sudo pacman -S libpng wxwidgets-qt5 wxwidgets-gtk3 sdl2 sdl2_mixer cmake curl
```

2. You will need to build & compile [deutex](https://github.com/Doom-Utils/deutex) beforehand.

This will install it to `/usr/local/bin/deutex`

```bash
git clone https://github.com/Doom-Utils/deutex.git /tmp/deutex
cd /tmp/deutex
./configure
make
sudo make install
```

You can now `rm -rf /tmp/deutex` to clean up.

3. Now you can clone and compile Odamex

```bash
git clone https://github.com/odamex/odamex.git /tmp/odamex
cd /tmp/odamex
git checkout stable
mkdir build && cd build
# if you are installing to develop, you probably want -DCMAKE_BUILD_TYPE=RelWithDebInfo instead.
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
1. `sudo apt install build-essential cmake zlib1g-dev libzstd-dev`
2. Also use `cd` to navigate to the directory where you want the Odamex source to be downloaded and built in.

#### Downloading a ZIP

This is the recommended option if you just want to build a specific release version of Odamex, or whatever the latest stable release is.

1. Go to either [GitHub releases](https://github.com/odamex/odamex/releases) or [SourceForge](https://sourceforge.net/projects/odamex/files/Odamex/).
2. Download either "odamex-src-#.#.#.tar.gz" or "odamex-src-#.#.#.tar.xz" to the folder where you want Odamex to be built in.
   * **_DO NOT_** select a source download with a ".zip" extension unless you like dealing with phantom build errors.
4. In your still-open Terminal window, run `tar xf [odamex src file]`.
5. Run `cd odamex-src-#.#.#` (the folder created by the `tar xf` command).

#### Cloning the GitHub Repository

This is recommended if you want to either contribute to or test development builds, or run them altogether.

1. With your Terminal window still open in your download directory, run `sudo apt install git` (if you do not already have Git installed).
2. Run `git clone --recurse-submodules https://github.com/odamex/odamex`
   * If you forgot to add `--recurse-submodules`, you can run `git submodule update --init --recursive` within the "odamex" source directory.
3. `cd odamex`

If you intend to build the absolute latest dev version with the most recent (potentially unstable) commits, you're done for now. If you want to build the latest stable version, you can use this trick:

4. `git checkout $(git describe --tags $(git rev-list --tags --max-count=1))`
   * NOTICE: This puts the repository in a ‘detached HEAD’ state. Good for conveniently compiling the latest stable release, but bad for making changes you want to push online. If you want to learn more about this command, visit [this Stack Overflow question](https://stackoverflow.com/questions/17414104/git-checkout-latest-tag#comment84339741_22857288).

### Compile odasrv (server binary)

1. `mkdir build`
   * This is optional, but helps to keep the odamex directory tidy.
2. `cd build`
3. `cmake -DBUILD_CLIENT=0 -DCMAKE_BUILD_TYPE=**** ..`
   * `****` can be `None`, `Debug`, `Release`, `RelWithDebInfo`, or `MinSizeRel`. You can also omit `-DCMAKE_BUILD_TYPE=` and just run `cmake ..` (this will default the build to "RelWithDebInfo").
   * If you get the error `Could NOT find ZLIB (missing: ZLIB_INCLUDE_DIR) (found version "1.3.1")`, add `-DZLIB_INCLUDE_DIR=/usr/include/` to your cmake command (fix courtesy of DoomJoshuaBoy).
4. `make`

### Compile odamex.wad

* `sudo apt install deutex`

### Compile odamex (client/main application)

* `sudo apt install libasound2-dev libcurl4-gnutls-dev libpng-dev libportmidi-dev libsdl2-dev libsdl2-mixer-dev`
  * If installing libsdl2-mixer-dev fails due to broken packages, you’ll also need to do one of two things:
    * `sudo apt remove libegl1`<br/>`sudo apt install libegl1`
    * `sudo apt upgrade`
* `cmake -DCMAKE_BUILD_TYPE=**** -DUSE_INTERNAL_PNG=1 ..`
  * You can skip `-DUSE_INTERNAL_PNG` if you run `sudo apt install libpng-dev`, or if you already have "libpng-dev" installed.

### Compile odalauch (GUI server browser)

* `sudo apt install libwxgtk3.0-gtk3-dev`
  * This a case where depending on your distro or even version of Ubuntu (as it updates), the command and what "wxwidgets" library to install could be different. There are several different ways "wxwidgets" headers can be obtained depending on what your graphical environment is.
  * Odalaunch is compatible with wxWidgets version **3.1.x and below**. Any attempt to use a version higher than this will result in Odalaunch segfaulting a few seconds after launching.

### Choose What to Compile

If you've already ran the full installation command (`sudo apt install build-essential cmake deutex git libasound2-dev libcurl4-gnutls-dev libsdl2-mixer-dev libwxgtk3.0-gtk3-dev libx11-dev zlib1g-dev`), but only want to compile certain parts of Odamex (odasrv, odamex, or odalaunch), you can add the following cmake flags (they're all turned "On" by default) to the `cmake` command:

* `-DBUILD_SERVER=0`
* `-DBUILD_CLIENT=0`
* `-DBUILD_LAUNCHER=0`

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
sudo dnf install make cmake deutex g++ zlib-ng-compat-devel libzstd-compat-devel
```

The following installs the additional packages are to build the client, `odamex`:
```
sudo dnf install alsa-lib-devel libcurl-devel libpng-devel sdl2-compat-devel SDL2_mixer-devel
```

To install dependencies for building the launcher, `odalaunch`:
```
sudo dnf install wxGTK-devel
```
Note: The version of wxGTK available in Fedora's repositories has some known issues with Odalaunch, including unstability and server sorting not working correctly.
