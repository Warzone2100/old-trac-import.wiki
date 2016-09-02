## Steps for using Mingw-cross-env
1.  Install the mingw-cross-env requirements: http://mingw-cross-env.nongnu.org/#requirements

2.  Download mingw-cross-env:
    ```
    git clone https://github.com/mxe/mxe.git
    ```
    **Note:** The commands below use `mingw-cross-env/` as the base directory where mingw-cross-env resides. Replace this with the path you actually use, e.g. `/opt/mingw/`.

    **Second note:** The install step includes setting your PATH variable to include `mingw-cross-env/usr/bin`.

3. Build gcc and Warzone requirements (in `mingw-cross-env/`):
    ```
    make gcc JOBS=4 zlib bfd gettext jpeg libpng ogg vorbis openal theora qt5 sdl2 physfs glew freetype fontconfig fribidi libiberty nsis
    ```
    `JOBS=X` specifies how many processes to run concurrently, corresponding to `-jX` in normal make runs. `-jX` will build X packages in parallel, this is much less useful.

    Add `mingw-cross-env/usr/bin` to the PATH, e.g.
    ```
    export PATH=/opt/mingw/usr/bin:$PATH
    ```


    Add `mingw-cross-env/usr/i686-w64-mingw32.static/lib/pkgconfig` to PKG_CONFIG_PATH, e.g.
    ```
    export PKG_CONFIG_PATH=/opt/mingw/usr/i686-w64-mingw32.static/lib/pkgconfig
    ```

  

4. Add some additionally needed files:

    From http://download.gna.org/warzone/development/devpkg/2.3-cross/20100127-devpkg_tarbomb-2.3.tar.bz2
    ```
    bin/dbghelp.dll.license.txt 
    bin/dbghelp.dll
    bin/oalinst.exe

    lib/libdbghelp.a
    
    include/dbghelp.h 
    ```        
    to `mingw-cross-env/usr/i686-w64-mingw32.static/<dir>/<file>`
    
    From your Warzone clone:
    ```    
    pkg/nsis/fonts.conf.wd_*
    ```
    and from your system:
    ```
    /usr/share/fonts/truetype/ttf-dejavu/DejaVuSans.ttf 
    /usr/share/fonts/truetype/ttf-dejavu/DejaVuSans-Bold.ttf
    ```
    to `mingw-cross-env/usr/i686-w64-mingw32.static/etc/fonts/`

5. In the build directory/warzone directory for in-tree builds execute `autogen.sh`.

6. Run configure (in the build directory/warzone directory for in-tree builds). In `--with-installer-extdir="/mingw-cross-env/usr/i686-w64-mingw32.static` replace `mingw-cross-env` with the one you are using:
    ```
    ./configure --host=i686-w64-mingw32.static --enable-static \
            CC_FOR_BUILD="gcc" CXX_FOR_BUILD="g++" \
            CFLAGS="-pipe -m32 -march=i686 -O2 -g -gstabs -g3" \
            CXXFLAGS="-pipe -m32 -march=i686 -O2 -g -gstabs -g3 -fno-exceptions" \
            --enable-installer --with-installer-extdir="/mingw-cross-env/usr/i686-w64-mingw32.static" \
            --with-installer-version="2.46.0.0" --disable-debug
    ```

7. Build using `make`:
    ```
    make
    ```# Attachments

- [mxe_files.tar.xz](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/Cross/mxe_files.tar.xz)
