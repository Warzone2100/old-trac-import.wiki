# Linux Compile Guide

[[TOC]]

## Instructions

The source code can be built in two ways:

 * The first is using the standard GNU toolchain with “./configure && make”. (You need to call ./autogen.sh beforehand, if you downloaded from SVN.)
 * The second is using static makefiles with “make -f Makefile.raw”
   * You need edit makerules/confik.mk(.tmpl) for this to work!

## Ubuntu 8.10

### Using the svn install script "warzonecompile.sh"
For automated compiling from SVN on Ubuntu (Hardy and newer), use the script at [http://www.zimmerfamily.net/michi/warzonecompile.sh](http://www.zimmerfamily.net/michi/warzonecompile.sh) (forum topic is [here](http://forums.wz2100.net/viewtopic.php?t=3397))

After downloading the script to your $HOME directory, run:

```
#!sh
cd
chmod +rx warzonecompile.sh
./warzonecompile.sh
```
It will tell you to run "sudo make install", but you dont have to.

If you want to update later using "svn up&&make", you better don't run "make install"

Oh and installing mods is also easier when it's not installed system-wide, because you can put them in "~/warzone/data/...".

If you use the script, you don't have to use the following steps, the script will do that for you:

### Installation of necessary packages

```
#!sh
apt-get install subversion build-essential automake flex bison \
 libpopt-dev libpng12-dev libsdl1.2-dev libsdl-net1.2-dev \
 libopenal-dev libphysfs-dev libvorbis-dev libtheora-dev libglc-dev \
 libsqlite3-dev zip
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

This installs the game into /usr/local. If you want keep all Warzone files neatly in one directory, you can also use [xstow](http://xstow.sourceforge.net/xstow.html) (in the following, replace "username" with your user name, and "version" with the version of Warzone you want to install).

As root do (on Debian/Ubuntu):
```
apt-get install xstow
mkdir /usr/local/stow
chown username /usr/local/stow
```

Then in the Warzone source tree do:
```
./autogen.sh
./configure --prefix=/usr/local/stow/warzone2100-version
make
make install
sudo xstow /usr/local/stow/warzone2100-version
```
This installs symbolic links from /usr/local/stow/warzone2100-version to /usr/local/bin etc, so you can run the game with "warzone2100". To remove the symlinks, use the -D option to xstow, to recreate the links use -R (this makes sure all files are linked, and all links are valid, useful when you reinstall the game into the same directory).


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
