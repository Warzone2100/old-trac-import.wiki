# Linux Compile Guide

[[TOC]]

## Instructions

The source code can be built using the standard GNU toolchain with “`./configure && make`”. (You need to call `./autogen.sh` beforehand, if you downloaded from SVN.)

## Example procedure for Debian-based systems

Below is also a script to automate some of these steps.

### Installation of necessary packages

Debian:
```
#!sh
apt-get install subversion build-essential automake flex bison \
 libpopt-dev libpng12-dev libsdl1.2-dev libopenal-dev \
 libphysfs-dev libvorbis-dev libtheora-dev libglc-dev zip
```

Ubuntu:
```
#!sh
sudo aptitude install subversion build-essential automake flex bison \
 libpopt-dev libpng12-dev libsdl1.2-dev libopenal-dev \
 libphysfs-dev libvorbis-dev libtheora-dev libglc-dev zip \
 bisonc++
```

Add the appropriate OpenGL development packages, like libgl1-mesa-dev, or nvidia-glx-dev. For versions older than 2.3 you also need libsdl-net1.2-dev. If you are using a really old distribution without libglc-dev, see [Instructions for installing QuesoGLC](https://github.com/Warzone2100/old-trac-import/wiki/QuesoGLC#). Also, [ccache](http://packages.debian.org/ccache) is recommended to make rebuilds faster.

### Building of Warzone 2100

```
#!sh
cd ~
mkdir warzone
cd warzone

svn co https://warzone2100.svn.sourceforge.net/svnroot/warzone2100/trunk/ .
# or svn co https://warzone2100.svn.sourceforge.net/svnroot/warzone2100/branches/2.3 .

./autogen.sh
./configure
#or ./configure --prefix=/where/to/install/the/game
make
```
After this you can run the game, though you have to specify the path to the binary (like "`src/warzone2100`" when you are in the top of the source tree, or "`~/warzone/src/warzone2100`" when the source tree is in `~/warzone`; a symbolic link doesn't work, the game doesn't find its data then). This should work for most cases, though translations only work when they are installed into `/usr` or `/usr/local`.

**Note:** Please don't strip the binary! We use a signal handler that uses gdb to write a backtrace into our crashdump files to find out where the game crashed. When the binary is stripped, the resulting output is usually worthless.

### Installing

```
#!sh
make install
```

installs the game into `/usr/local` by default, or the directory you specified with the `--prefix` option to `./configure`. Installing into `/usr` or `/usr/local` is not recommended, since you cannot keep track of the installed files that way, and when you install a newer version of Warzone over the old one, some old files might remain and break the game (and installing into `/usr` breaks your package management). As mentioned before, you don't have to install the game if you don't want to use a translation.

To keep all Warzone files neatly in one directory, you can use [xstow](http://xstow.sourceforge.net/xstow.html) (in the following, replace "username" with your user name, and "version" with the version of Warzone you want to install).

As root do:
```
#!sh
apt-get install xstow
mkdir /usr/local/stow
chown username /usr/local/stow
```
This creates a directory `/usr/local/stow` writable by your own user account, so you can run "`make install`" without root access.

Then in the Warzone source tree do:
```
#!sh
./autogen.sh
./configure --prefix=/usr/local/stow/warzone2100-version
make
make install
sudo cd /usr/local/stow
sudo xstow warzone2100-version
```
This installs symbolic links from `/usr/local/stow/warzone2100-version` to `/usr/local/bin` etc, so you can run the game with "`warzone2100`". To remove the symlinks again, use the `-D` option to `xstow`.

To update the game, either install into a new directory, run "`xstow -D warzone-old`" to remove the links for the old version, then run xstow on the new directory. Or if you want to use the same directory, run "`xstow -D`" on it, remove it completely (to make sure no old files are left), install again, then run "`xstow`" on it to recreate the symlinks.

### Updating from SVN

If you used "make install", make sure to remove the old files first, or use a different directory to be sure no old files confuse the game.
```
#!sh
make clean
svn up
make
```
will clean up the old files, get new revisions from SVN, and make the game again (this is where ccache makes a difference).

### Using the svn install script "warzonecompile.sh"

For automated compiling from SVN on Ubuntu (Hardy and newer), you can use the script at [http://www.zimmerfamily.net/michi/warzonecompile.sh](http://www.zimmerfamily.net/michi/warzonecompile.sh) (forum topic is [here](http://forums.wz2100.net/viewtopic.php?t=3397))

After downloading the script to your $HOME directory, run:

```
cd
chmod +rx warzonecompile.sh
./warzonecompile.sh
```
It will tell you to run "`sudo make install`", but you dont have to.

If you want to update later using "`svn up&&make`", you better don't run "`make install`"

Oh and installing mods is also easier when it's not installed system-wide, because you can put them in "`~/warzone/data/...`".


## Problems and Solutions

### OpenGL libraries not found

If your build fails with the message:
```
ld: cannot find -lGL
collect2: ld returned 1 exit status
make[2]: *** [warzone2100] Error 1
```

Or it says the same but for `-lGLU`, this will work around the problem:
```
#!sh
LDFLAGS=-L/usr/X11R6/lib ./configure && make
```
