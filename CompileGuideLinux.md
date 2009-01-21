## Instructions

The source code can be built in two ways:

 *The first is using the standard GNU toolchain with “./autogen.sh && ./configure && make” (you can skip the ./autogen.sh part if you download a snapshot or release tarball).
 *The second is using static makefiles with “make -f Makefile.raw”
  *You need edit makerules/confik.mk(.tmpl) for this to work!

## Ubuntu 7.10

### Installation of necessary packages

 apt-get install subversion build-essential  automake flex bison libsdl1.2-dev libopenal-dev libpng12-dev 
 libvorbis-dev libpopt-dev libphysfs-dev  libsdl-net1.2-dev libwxgtk2.8-dev libtheora-dev libglc-dev 

### Building of QuesoGLC

[Instructions for installing QuesoGLC ](https://github.com/Warzone2100/old-trac-import/wiki/QuesoGLC#) can be found on a dedicated page.

### Building of Warzone 2100

 cd ~
 mkdir warzone
 cd warzone

 svn co svn://svn.gna.org/svn/warzone/trunk/ .

 ./autogen.sh && ./configure && make && sudo make install

## Problems and Solutions

### OpenGL libraries not found

If your build fails with the message:
<pre>
ld: cannot find -lGL
collect2: ld returned 1 exit status
make[2]: *** [warzone2100] Error 1
</pre>
Or it says the same but for -lGLU, this will work around the problem:
<pre>
LDFLAGS=-L/usr/X11R6/lib ./configure && make
</pre>

[Category:Coding ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Coding#)
