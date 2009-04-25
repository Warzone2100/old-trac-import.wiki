# Linux Compile Guide

[[TOC]]

## Instructions

The source code can be built in two ways:

 * The first is using the standard GNU toolchain with “./configure && make”. (You need to call ./autogen.sh beforehand, if you downloaded from SVN.)
 * The second is using static makefiles with “make -f Makefile.raw”
   * You need edit makerules/confik.mk(.tmpl) for this to work!

## Ubuntu 8.10

### Installation of necessary packages

```
#!sh
apt-get install subversion build-essential automake flex bison \
 libpopt-dev libpng12-dev libsdl1.2-dev libsdl-net1.2-dev \
 libopenal-dev libphysfs-dev libvorbis-dev libtheora-dev libglc-dev \
 libsqlite3-dev
```

### Building of QuesoGLC

QuesoGLC is part of Ubuntu and can be installed with command:
```
#!sh
apt-get install libglc-dev
```
If you are using an older version of Ubuntu without the package see [Instructions for installing QuesoGLC ](https://github.com/Warzone2100/old-trac-import/wiki/QuesoGLC#)

### Building of Warzone 2100

```
#!sh
cd ~
mkdir warzone
cd warzone

svn co https://warzone2100.svn.sourceforge.net/svnroot/warzone2100/trunk/ .

./autogen.sh
./configure
make
sudo make install
```

## Problems and Solutions

### OpenGL libraries not found

If your build fails with the message:
```
ld: cannot find -lGL
collect2: ld returned 1 exit status
make[2]: *** [warzone2100] Error 1
```

Or it says the same but for -lGLU, this will work around the problem:
```
#!sh
LDFLAGS=-L/usr/X11R6/lib ./configure && make
```
