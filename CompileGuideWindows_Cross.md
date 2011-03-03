Steps for using Mingw-cross-env:
1. Install mingw-cross-env (http://mingw-cross-env.nongnu.org/#tutorial).
2.a. Build gcc and Warzone requirements.
For example from the mingw-cross-env directory:

```
make gcc bfd gettext jpeg ogg png sdl theora vorbis zlib
```
For multiprocessors, specify JOBS to (potentially) increase build speed.

e.g.
```
make gcc bfd gettext jpeg ogg png sdl theora vorbis zlib JOBS=8
```
Note: Using make -jN will increase the amount of these packages may be build concurrently, but due to dependencies, it is likely better to specify JOBS rather than -jN.

2.b. For openal, you should get the latest files from http://hg.savannah.gnu.org/hgweb/mingw-cross-env/file/7645b9be346c/src and then add the patch from the attachments to the /mingw-cross-env-dir/src directory.

Then run:
```
make openal
```

3. Build physfs, if physfs.mk doesn't exist in /mingw-cross-env-dir/src, then get it from the attachments on this page and move them there.

Afterwards, from the /mingw-cross-env-dir/, do:
```
make physfs
```

4. Manually build and install quesoglc.
First you need to build the prerequisites (from the mingw-cross-env directory):
```
make freetype fontconfig
```
The configure command should look something like this.
```
./configure --host=i686-pc-mingw32 --enable-static --disable-shared --prefix=/opt/mingw/usr/i686-pc-mingw32/ CPPFLAGS="-DGLEW_STATIC" PKG_CONFIG_PATH=/opt/mingw/usr/i686-pc-mingw32/lib/pkgconfig --disable-executables --without-x --without-glew --without-fribidi --disable-tls ac_cv_func_malloc_0_nonnull=yes ac_cv_func_realloc_0_nonnull=yes
```
Then install it along with it's pkg-config data (you will need to remove an extraneous comma from quesoglc.pc for it to link).

5. Copy libdbghelp.a and it's header from http://download.gna.org/warzone/development/devpkg/ to /mingw-cross-env-dir/usr/i686-pc-mingw32/lib

6. Execute autogen.sh then configure like so:
```
 ./configure --host=i686-pc-mingw32 --enable-static PKG_CONFIG=i686-pc-mingw32-pkg-config --enable-debug=relaxed
```
TODO / FIXME: When you build warzone, you'll get an error about autorevision.h. The problem is that it will be cross compiled and executed under wine (if installed) which will most likely lead to an incorrect autorevision.h

I chose to comment a line out of build_tools/autorevision/Makefile.am and paste the autorevision.h generated during a normal build into the src  directory of the build directory.# Attachments

- [mxe_files.tar.xz](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/Cross/mxe_files.tar.xz)
