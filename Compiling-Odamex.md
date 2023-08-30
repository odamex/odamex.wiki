# Compiling Odamex

## Windows

**Needs to be written. Please contribute!**

## MacOSX

**Needs to be written. Please contribute!**

## Linux

### Quick Start for Arch Linux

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
