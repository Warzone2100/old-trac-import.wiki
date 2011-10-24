## Steps for using Mingw-cross-env
1.  Install Mingw cross-env requirements: http://mingw-cross-env.nongnu.org/#requirements
2.  Download/extract mingw-cross-env rev. 4e72bd7824b6

    ```
    hg clone http://hg.savannah.nongnu.org/hgweb/mingw-cross-env -b stable
    hg revert --all --rev 4e72bd7824b6
    cd src/
    wget http://wz2100.net/~wz2100/mingw_cc/qjson.mk
    wget http://wz2100.net/~wz2100/mingw_cc/qjson-1-static.patch
    cd ../pkg
    curl http://downloads.sourceforge.net/project/libpng/libpng15/older-releases/1.5.1/libpng-1.5.1.tar.xz?r=&ts=1310970622&use_mirror=mesh -o libpng-1.5.1.tar.xz
    cd ..
    ```
    **Note:** In the commands below, I've written /mingw-cross-env-dir for the directory, substitute this for whichever directory you've chosen. For example, I'm using /opt/mingw for my directory.

    **Second note:** The install step includes setting your PATH variable to include /mingw-cross-env-dir/usr/bin.

    
3. Build gcc and Warzone requirements.
    For example from /mingw-cross-env-dir:

    ```
    make gcc zlib bfd gettext jpeg libpng ogg vorbis openal theora qt physfs glew qjson
    ```
    For multiprocessors, specifying JOBS can (potentially) increase build speed.

    e.g.
    ```
    make gcc zlib bfd gettext jpeg libpng ogg vorbis openal theora qt physfs glew qjson JOBS=8
    ```
    Note: Using make -jN will increase the amount of these packages that might be build concurrently, but due to dependencies it is almost always better to specify JOBS rather than -jN.


    **Warzone 2100 2.3 or old master:** Replace qt with sdl in the above make command.

    Add mingw-cross-env-dir/usr/bin to the PATH.

    e.g.
    ```
    export PATH=/your/path/to/mingw-cross-env-dir/usr/bin:$PATH
    ```

4. Manually build and install quesoglc.
    a. Install it dependencies:

    ```
    make freetype fontconfig
    ```
    Use OUR copy: http://wz2100.net/~wz2100/mingw_cc/quesoglc.tar.gz
    
    c.The configure command should look something like this (from the directory containting quesoglc source).
    ```
    ./configure --host=i686-pc-mingw32 --enable-static --disable-shared --disable-executables\
        --without-x --with-glew --without-fribidi --disable-tls \
        --prefix=/mingw-cross-env-dir/usr/i686-pc-mingw32/ CPPFLAGS="-DGLEW_STATIC" \
        PKG_CONFIG_PATH=/mingw-cross-env-dir/usr/i686-pc-mingw32/usr/i686-pc-mingw32/lib/pkgconfig \
        ac_cv_func_malloc_0_nonnull=yes ac_cv_func_realloc_0_nonnull=yes ac_cv_lib_GLEW_glewInit=yes
    ```
    Then install it along with it's pkg-config data (you will need to remove an extraneous comma from quesoglc.pc for it to link).

5. Copy:

    **from http://download.gna.org/warzone/development/devpkg/2.3-cross/20100127-devpkg_tarbomb-2.3.tar.bz2**
    ```
    bin/dbghelp.dll.license.txt 
    bin/dbghelp.dll
    bin/oalinst.exe

    lib/libdbghelp.a
    lib/dbghelp.dll
    
    include/dbghelp.h 
    ```        
    to **to /mingw-cross-env-dir/usr/i686-pc-mingw32/<dir>/<file>**
    
    
    **From your warzone clone:**
    ```    
    pkg/nsis/fonts.conf.wd_*
    ```
     
    **From your system:**
    ```
    /usr/share/fonts/truetype/ttf-dejavu/DejaVuSans.ttf 
    /usr/share/fonts/truetype/ttf-dejavu/DejaVuSans-Bold.ttf
    ```
    to **/mingw-cross-env-dir/usr/i686-pc-mingw32/etc/fonts/**

6. Execute autogen.sh then configure like so (in the build directory / warzone directory for in-tree builds):
    ```
    ./configure --host=i686-pc-mingw32 --enable-static PKG_CONFIG=i686-pc-mingw32-pkg-config \
            CC_FOR_BUILD="gcc" CXX_FOR_BUILD="g++" \
            CFLAGS="-pipe -m32 -march=i686 -O2 -g -gstabs -g3" \
            CXXFLAGS="-pipe -m32 -march=i686 -O2 -g -gstabs -g3 -fno-exceptions" \
            --enable-installer --with-installer-extdir="/mingw-cross-env-dir/usr/i686-pc-mingw32" \
            --with-installer-version="2.46.0.0" --disable-debug
    ```
    And run 
    ```
    make
    ```
    after.

    **Note:** To build the installer you'll have to copy other files (fonts, etc) to the /mingwdirectory/usr/i686-pc-mingw32/* directories.# Attachments

- [mxe_files.tar.xz](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/Cross/mxe_files.tar.xz)
