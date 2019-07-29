[[PageOutline(2-4)]]

Compile instructions for older versions of this game, including 3.1.5, can be found [here](http://developer.wz2100.net/wiki/CompileGuideLinux?version=80).

# Linux Compile Guide for Warzone 2100 3.3+


## Downloading the sourcecode

The fastest download method is via [buildbot](http://buildbot.wz2100.net/files): Select an archive and extract it by running `tar xvf warzone2100-<version>.tar.xz`.

** do note the above link is for master it is not the release version. Please use http://sourceforge.net/projects/warzone2100/ for release versions** 

More reliable is to clone the official source code repository with
* `git clone --depth 1 https://github.com/Warzone2100/warzone2100` for the latest snapshot or 
* `git clone https://github.com/Warzone2100/warzone2100` for the entire release history.
* `cd warzone2100`
* `git submodule update --init --recursive`

## Installing dependencies

### General requirements
* compiling tools like [autoconf](https://www.gnu.org/software/autoconf/autoconf.html), [automake](https://www.gnu.org/software/automake/automake.html) and [gcc](https://gcc.gnu.org)
* archiving tools: zip, unzip, tar and xz
* various libraries, most importantly:
    * [Qt5 Script](https://doc.qt.io/qt-5/qtscript-index.html) >= 5.4 (or 5.6 once ticket #4720 is accepted?),
    * [SDL](https://www.libsdl.org/download-2.0.php) >= 2.0.5 (avoid version 2.0.6 due to [this bug](https://bugzilla.libsdl.org/show_bug.cgi?id=3854)),
    * [libpng](https://www.libpng.org/pub/png/libpng.html) >= 1.2,
    * [libtheora](https://theora.org),
    * [OpenAL Soft](https://kcat.strangesoft.net/openal.html),
    * [libvorbis](https://xiph.org/vorbis),
    * [GLEW](https://glew.sourceforge.net) >= 1.5.2,
    * [PhysicsFS](https://icculus.org/physfs) >= 2.0.3-3,
    * [GNU FriBiDi](https://github.com/fribidi/fribidi),
    * [Freetype](https://www.freetype.org),
    * [HarfBuzz](https://www.freedesktop.org/wiki/Software/HarfBuzz) (replaced QuesoGLG with ticket #4507),
    * [Fontconfig](https://www.freedesktop.org/wiki/Software/fontconfig)
* a display driver with OpenGL support: either Mesa or Nvidia
* for language support: [Gettext](https://www.gnu.org/software/gettext/)
* to generate crash dumps: [GDB](https://www.gnu.org/software/gdb)
* to generate documentation:
    * [AsciiDoc](http://www.methods.co.nz/asciidoc) for man pages and a HTML version of the Quick Start Guide
    * [wkhtmltopdf](https://wkhtmltopdf.org) in addition to AsciiDoc for a PDF version of the Quick Start Guide

### Distributions using dpkg/apt (Debian, Mint, MX Linux, Ubuntu)

#### Debian (tested for version 9.3.0)

```
sudo apt-get install -y autoconf build-essential zip pkg-config qtscript5-dev libsdl2-dev libpng-dev libtheora-dev libopenal-dev libvorbis-dev libglew-dev libphysfs-dev libfribidi-dev libfreetype6-dev libharfbuzz-dev libfontconfig1-dev gdb asciidoc-base wkhtmltopdf gettext
```

#### Mint (tested for version 18.3)

```
sudo apt-get install -y autoconf automake build-essential qtscript5-dev libpng12-dev libtheora-dev libopenal-dev libvorbis-dev libglew-dev libphysfs-dev libfribidi-dev libfreetype6-dev libharfbuzz-dev libfontconfig1-dev libgl1-mesa-dev gdb docbook-xsl libxml2-utils xsltproc asciidoc wkhtmltopdf gettext
```

To satisfy the dependency SDL >= 2.0.5, use one of the following methods:
* install SDL 2.0.7 manually by following [these instructions](https://wiki.libsdl.org/Installation#Linux.2FUnix)
* install SDL 2.0.6 from the repositories of Ubuntu 17.10 Artful Aardvark (supported until July 2018):

```
sudo -i
printf 'deb http://archive.ubuntu.com/ubuntu artful main restricted universe multiverse\n' >> /etc/apt/sources.list.d/official-package-repositories.list
printf 'APT::Default-Release "xenial";\n' > /etc/apt/apt.conf.d/00local
apt-get update
apt-get install -y -t artful libsdl2-dev
exit
```

#### MX Linux (tested for version 18.3)

```
sudo apt-get install -y autoconf qtscript5-dev libsdl2-dev libpng-dev libtheora-dev libopenal-dev libvorbis-dev libglew-dev libphysfs-dev libfribidi-dev libfreetype6-dev libharfbuzz-dev libfontconfig1-dev gdb xsltproc asciidoc-base wkhtmltopdf gettext
```

#### Ubuntu (tested for version 16.04.3)

```
sudo apt-get install -y autoconf automake build-essential qtscript5-dev libpng12-dev libtheora-dev libopenal-dev libvorbis-dev libglew-dev libphysfs-dev libfribidi-dev libfreetype6-dev libharfbuzz-dev libfontconfig1-dev gdb docbook-xsl libxml2-utils xsltproc asciidoc wkhtmltopdf gettext
```

To satisfy the dependency SDL >= 2.0.5, use one of the following methods:
* install SDL 2.0.7 manually by following [these instructions](https://wiki.libsdl.org/Installation#Linux.2FUnix)
* install SDL 2.0.6 from the repositories of Ubuntu 17.10 Artful Aardvark (supported until July 2018):

For Version 18.04.2

```
sudo apt-get install -y autoconf automake build-essential qtscript5-dev libpng-dev libsdl2-dev libtheora-dev libopenal-dev libvorbis-dev libglew-dev libphysfs-dev libfribidi-dev libfreetype6-dev libharfbuzz-dev libfontconfig1-dev gdb docbook-xsl libxml2-utils xsltproc asciidoc wkhtmltopdf gettext
```

```
sudo -i
printf '\ndeb http://archive.ubuntu.com/ubuntu artful main restricted universe multiverse\n' >> /etc/apt/sources.list
printf 'APT::Default-Release "xenial";\n' > /etc/apt/apt.conf
apt-get update
apt-get install -y -t artful libsdl2-dev
exit
```

### Distributions using dnf (Fedora)

#### Fedora (tested for version 27.1.6)

```
sudo dnf install -y autoconf automake gcc gcc-c++ qt5-qtscript-devel SDL2_net-devel libpng-devel libtheora-devel openal-soft-devel libvorbis-devel glew-devel physfs-devel libXrandr-devel fribidi-devel freetype-devel harfbuzz-devel fontconfig-devel gdb asciidoc wkhtmltopdf gettext
```

### Distributions using pacman (Arch, Manjaro)

#### Arch (tested 2019-06-10)

```
sudo pacman -S --noconfirm qt5-script sdl2 libtheora openal libvorbis glew physfs xorg-xrandr fribidi ttf-dejavu gdb asciidoc wkhtmltopdf gettext autoconf automake gcc
```

To compile with CMake, also run
```
sudo pacman -S base-devel cmake ninja
```

## Compilation with autotools

Inside your source code directory, run `./autogen.sh && ./configure && make`, optionally followed by `make install`.

Tarballs already include a configure script, so that `./autogen.sh` can be omitted.

To disable debug output and compile less strictly, use `./configure --disable-debug`.

This creates a "Release" build, the opposite of a "Debug" build.

For shared builds, run `./configure --with-distributor=<distributor name>`, where <distributor name> is typically the name of you or your distribution. It will be printed in your [crashdump](https://github.com/Warzone2100/old-trac-import/wiki/FileLocations#crashdumps) headers, which are helpful for developers. If no distributor was given, its name is "UNKNOWN".

For translations, a complete installation is required.

The directory for program files is given with `./configure --prefix=<path>`.

Unlike package managers, do not select '/usr', and neither try '/usr/local' (in which other programs can create disorder). Instead, a good location is '/opt/warzone2100-master'.

Optionally, update system variables: add '<path>' to "$PATH" and '<path>/share/man/man6' to "$MANPATH".

For faster compilation, use `make -j<n>`, where <n> is the number of jobs run in parallel. The ideal value of <n> depends on your CPU.

To launch the game, execute `./src/warzone2100` inside your source code directory.

For a complete installation afterwards run `make install` or `sudo make install`, depending on directory permissions.

This will copy program files into whichever prefix path was set with `./configure`, or, if none was given, '/usr/local'. You can then start the game via `<path>/bin/warzone2100`.

Inspect the contents of your installation with `tree <path>`.

If you like compressed man pages, execute `gzip <path>/share/man/man6/warzone2100*.6`.

### Generating tarballs

To generate tarballs for Unix users, follow the compile instructions given above, with two exceptions:

* AsciiDoc and wkhtmltopdf must be installed on your system.
In contrast, various libraries like Qt and SDL are not required, so that their dependency checks can be skipped as below:

```
./configure QT5_CFLAGS=' ' QT5_LIBS=' ' \
SDL_CFLAGS=' ' SDL_LIBS=' ' \
PNG_CFLAGS=' ' PNG_LIBS=' ' \
THEORA_CFLAGS=' ' THEORA_LIBS=' ' \
OPENAL_CFLAGS=' ' OPENAL_LIBS=' ' \
VORBIS_CFLAGS=' ' VORBIS_LIBS=' ' \
VORBISFILE_CFLAGS=' ' VORBISFILE_LIBS=' ' \
GLEW_CFLAGS=' ' GLEW_LIBS=' ' \
FRIBIDI_CFLAGS=' ' FRIBIDI_LIBS=' ' \
FREETYPE_CFLAGS=' ' FREETYPE_LIBS=' ' \
HARFBUZZ_CFLAGS=' ' HARFBUZZ_LIBS=' ' \
FONTCONFIG_CFLAGS=' ' FONTCONFIG_LIBS=' '
```

* use `make dist` instead of `make`. This will create a tarball named 'warzone2100-master.tar.xz' inside your source code directory.

## Compilation with Cmake

The following commands will build Warzone 2100 and install it inside the directory `~/wz/install`:

* `cmake -H. -Bbuild -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_INSTALL_PREFIX:PATH=~/wz/install -GNinja`
* `cmake --build build --target install`

### Cleaning up

To avoid old files affecting your program, aim at a clean build. Recommended procedures:
* `make clean` to remove files built by `make`
* `make distclean` to additionally remove files built by `./configure`
* before re-running `make install`, purge your prefix path by executing `rm -r <path>` or `sudo rm -r <path>`, depending on directory permissions.
* build inside a clean chroot, especially if you are a packager. Commands to be run depend on your distribution.

## Updating translations

Tools for translations reside in the './po' subdirectory:
* use `cd po; ./update-po.sh; make update-po` to update translation files
* use `make -C po install` or `sudo make -C po install`, depending on directory permissions, to install them.
If no prefix path was specified for `./configure`, they will be placed inside '/usr/local'.

## Generating documentation

Inside the './doc' subdirectory:
* use `a2x -f manpage <man page name>.6.asciidoc` to generate man pages
* use `man -l <man page name>.6` to view them
* use `a2x -f xhtml <man page name>.6.asciidoc` for HTML versions of man pages
* use `a2x -f xhtml quickstartguide.asciidoc` for an HTML version of the Quick Start Guide
* afterwards, you can use `wkhtmltopdf quickstartguide.html quickstartguide.pdf` for a PDF version of the Quick Start Guide
