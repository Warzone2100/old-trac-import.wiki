**NOTE: This is most likely out of date!  Someone needs to fix this!
## Installation of necessary ports
```
cd /usr/ports/audio/openal && make install clean &&
cd /usr/ports/devel/sdl2 && make install clean &&
cd /usr/ports/x11/xorg && make install clean
```
 * Note 1: Don't forget OpenGL-Support for SDL


## Compilation of Warzone 2100
```
#!sh
#!/bin/sh
set -e
tar xjf warzone2100-2.0.6.tar.bz2
cd warzone2100-2.0.6
mkdir links
cd links
ln -s `which aclocal19` aclocal
ln -s `which autoheader259` autoheader
ln -s `which autoconf259` autoconf
ln -s `which automake19` automake
cd ..
export PATH="links:$PATH"
./autogen.sh
export LDFLAGS='-L/usr/local/lib -L/usr/X11R6/lib'
export CPPFLAGS='-I/usr/local/include -I/usr/X11R6/include'
./configure
gmake
src/warzone2100
```

[Category:Coding](https://github.com/Warzone2100/old-trac-import/wiki/Category:Coding#)
