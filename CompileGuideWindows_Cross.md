[[PageOutline(2-4)]]

# Creating Windows installers by cross-compiling with MXE

## Setting up the build environment

1. Ensure all [MXE requirements](http://mxe.cc/#requirements) are installed on your system.

2. Download MXE into the '/opt' directory by opening a terminal and executing
   `cd /opt; git clone --depth 1 https://github.com/mxe/mxe.git`.

   You can chose an installation directory other than '/opt', but must then adjust several commands of this guide accordingly.

3. Build gcc and Warzone 2100 requirements:

   Inside your newly created directory '/opt/mxe', run

```
make gcc zlib bfd gettext jpeg libpng ogg vorbis openal theora qt5 sdl2 physfs glew freetype fontconfig fribidi libiberty nsis
```

   For faster compilation, run `make JOBS=<n> <targets>`, where '<n>' is the number of processes to run concurrently. It defaults to the number of CPUs, up to a maximum value of 6.

   This has the same effect as using the option '-j<n>' during "normal" usage of GNU make, which has a different function in our case: It merely specifies the number of packages to be built in parallel.

4. Update your environment variables:

   * amend $PATH by running `export PATH=/opt/mxe/usr/bin:$PATH`
   * create $PKG_CONFIG_PATH by running `export PKG_CONFIG_PATH=/opt/mxe/usr/i686-w64-mingw32.static/lib/pkgconfig`

5. The following files must be added in '/opt/mxe/usr/i686-w64-mingw32.static':

```
.
├── bin
│   ├── dbghelp.dll
│   ├── dbghelp.dll.license.txt
│   └── oalinst.exe
├── etc
│   └── fonts
│       ├── DejaVuSans-Bold.ttf
│       ├── DejaVuSans.ttf
│       ├── fonts.conf.wd_disable
│       └── fonts.conf.wd_enable
├── include
│   └── dbghelp.h
└── lib
    └── libdbghelp.a
```

   The easiest procedure is downloading the attached archive [raw-attachment:mxe_files.tar.xz], and extracting it inside the folder.

   Assuming the archive was put into the '~/Downloads' directory, execute:

```
cd /opt/mxe/usr/i686-w64-mingw32.static
tar xvf ~/Downloads/mxe_files.tar.xz
```

   Alternatively, you can locate and install the files yourself:
   * './include/dbghelp.h' and './lib/libdghelp.a' likely already exist
   * 'fonts.conf.wd_enable' and 'fonts.conf.wd_disable' are found inside the 'pkg/nsis' folder of your source code directory.
   * 'DejaVuSans.ttf' and 'DejaVuSans-Bold.ttf' probably reside in either '/usr/share/fonts/truetype/ttf-dejavu' or '/usr/share/fonts/TTF'.
   * on Windows, the portable installer creates a directory which contains the files 'dbghelp.dll', 'dbghelp.dll.license.txt' and 'oalinst.exe' (named 'oalinst').

## Compilation

1. Inside your source code directory, execute `autogen.sh`.

2. Afterwards, run:

```
./configure --host=i686-w64-mingw32.static --enable-static \
PKG_CONFIG=i686-w64-mingw32.static-pkg-config \
CC_FOR_BUILD=gcc CXX_FOR_BUILD=g++ \
CFLAGS='-pipe -m32 -march=i686 -O2 -Os -g -gstabs -g3' \
CXXFLAGS='-pipe -m32 -march=i686 -O2 -Os -g -gstabs -g3 -fno-exceptions' \
--enable-installer --with-installer-extdir=/opt/mxe/usr/i686-w64-mingw32.static \
--with-installer-version=3.1.4.6 --disable-debug \
--enable-portable
```

3. Execute `make`, which will create a Windows installer inside './pkg/nsis'.# Attachments

- [mxe_files.tar.xz](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/Cross/mxe_files.tar.xz)
