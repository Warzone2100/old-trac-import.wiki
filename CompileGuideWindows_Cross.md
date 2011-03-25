Steps for using Mingw-cross-env:
1. Download/extract mingw-cross-env (http://mingw-cross-env.nongnu.org/#tutorial), you'll need the latest development version to avoid extra steps.

**Note:** In the commands below, I've written /mingw-cross-env-dir for the directory, substitute this for whichever directory you've chosen. For example, I'm using /opt/mingw for my directory.

**Second note:** The install step includes setting your PATH variable to include /mingw-cross-env-dir/usr/bin, whichever way you choose to set it.
2. Build gcc and Warzone requirements.
For example from /mingw-cross-env-dir:

```
make gcc zlib bfd gettext jpeg libpng ogg vorbis openal theora sdl physfs
```
For multiprocessors, specify JOBS to (potentially) increase build speed.

e.g.
```
make gcc zlib bfd gettext jpeg libpng ogg vorbis openal theora sdl physfs JOBS=8
```
Note: Using make -jN will increase the amount of these packages may be build concurrently, but due to dependencies, it is likely better to specify JOBS rather than -jN.

**Note:** Omit bfd from the command until #343 is resolved.

**Qt branch:** Append "qt" to the above make command and skip step 3.
3. Manually build and install quesoglc.
First you need to build the prerequisites (from /mingw-cross-env-dir):
```
make freetype fontconfig
```
The configure command should look something like this (from the directory containting quesoglc source).
```
./configure --host=i686-pc-mingw32 --enable-static --disable-shared --prefix=/mingw-cross-env-dir/usr/i686-pc-mingw32/ CPPFLAGS="-DGLEW_STATIC" PKG_CONFIG_PATH=/mingw-cross-env-dir/usr/i686-pc-mingw32/lib/pkgconfig --disable-executables --without-x --without-glew --without-fribidi --disable-tls ac_cv_func_malloc_0_nonnull=yes ac_cv_func_realloc_0_nonnull=yes
```
Then install it along with it's pkg-config data (you will need to remove an extraneous comma from quesoglc.pc for it to link).

4. Copy libdbghelp.a and it's header from http://download.gna.org/warzone/development/devpkg/ to /mingw-cross-env-dir/usr/i686-pc-mingw32/lib

**NOTICE:** You'll also have to copy libbfd.a and its headers until #343 is resolved.

5. Execute autogen.sh then configure like so (in the build directory / warzone directory for in-tree builds):
```
 ./configure --host=i686-pc-mingw32 --enable-static PKG_CONFIG=i686-pc-mingw32-pkg-config --enable-debug=relaxed CC_FOR_BUILD="gcc" CXX_FOR_BUILD="g++"
```# Attachments

- [mxe_files.tar.xz](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/Cross/mxe_files.tar.xz)
