[[PageOutline(2-4)]]

# Linux Compile Guide for Warzone 2100 3.3+

Compile instructions for 3.1.5 versions of this game and master can be found [here](http://developer.wz2100.net/wiki/CompileGuideLinux?version=80).

## Downloading the sourcecode

The fastest download method is via [buildbot](http://buildbot.wz2100.net/files): Select an archive and extract it by running `tar xvJF warzone2100-<version>.tar.xz`.

More reliable is to clone the official source code repository with
* `git clone --depth 1 https://github.com/Warzone2100/warzone2100.git` for the latest snapshot or 
* `git clone https://github.com/Warzone2100/warzone2100.git` for the entire release history.

## Installing dependencies

### Distributions using dpkg/apt (Debian, Mint, Ubuntu)

#### Debian (tested for version 9.3.0)

```
sudo apt-get install -y autoconf build-essential zip pkg-config qtscript5-dev libsdl2-dev libpng-dev libtheora-dev libopenal-dev libvorbis-dev libglew-dev libphysfs-dev libfribidi-dev libfreetype6-dev libharfbuzz-dev libfontconfig1-dev gdb asciidoc wkhtmltopdf
```

#### Mint (tested for version 18.3)

```
sudo apt-get install -y autoconf automake build-essential qtscript5-dev libsdl2-dev libpng12-dev libtheora-dev libopenal-dev libvorbis-dev libglew-dev libphysfs-dev libfribidi-dev libfreetype6-dev libharfbuzz-dev libfontconfig1-dev libgl1-mesa-dev gdb asciidoc wkhtmltopdf
```

#### Ubuntu (tested for version 16.04.3)

```
sudo apt-get install -y autoconf automake build-essential qtscript5-dev libsdl2-dev libpng12-dev libtheora-dev libopenal-dev libvorbis-dev libglew-dev libphysfs-dev libfribidi-dev libfreetype6-dev libharfbuzz-dev libfontconfig1-dev gdb asciidoc wkhtmltopdf
```

### Distributions using dnf (Fedora)

#### Fedora (tested for version 27.1.6)

```
sudo dnf install -y autoconf automake gcc gcc-c++ qt5-qtscript-devel SDL2_net-devel libpng-devel libtheora-devel openal-soft-devel libvorbis-devel glew-devel physfs-devel libXrandr-devel fribidi-devel freetype-devel harfbuzz-devel fontconfig-devel gdb asciidoc wkhtmltopdf
```

### Distributions using pacman (Arch, Manjaro)

#### Arch (tested 2018-01-15)

```
sudo pacman -S --noconfirm qt5-script sdl2 libtheora openal libvorbis glew physfs xorg-xrandr fribidi ttf-dejavu gdb asciidoc wkhtmltopdf
```

Compiling with physfs 2.1+ currently leads to warnings/errors. Solutions:
* downgrade to version 2.0.3.-*. Old packages can either be found in /var/cache/pacman/pkg or [here](https://archive.archlinux.org/packages/p/physfs) in the ArchLinux archive.
* use [warzone2100-git](https://aur.archlinux.org/packages/warzone2100-git) from the Arch User Repository. This package includes patches for later physfs versions.
* download and apply patches for later physfs versions from ticket #4693.

## Compilation

Inside your source code directory, run `./autogen.sh && ./configure && make`.

Tarballs already include a configure script, so that `./autogen.sh` can be omitted.

To disable debug output and compile less strictly, use `./configure --disable-debug`.

For faster compilation, use `make -j<n>`, where <n> is the number of jobs run in parallel. The ideal value of <n> depends on your CPU.

## Updating translations

Tools for translations reside inside the './po' subdirectory:
* use `make -C po update-po` to update translation files
* use `sudo make -C po install` to install them
