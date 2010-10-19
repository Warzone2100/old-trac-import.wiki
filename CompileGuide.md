## Obtaining the source

The source as we are working on it can be obtained from our official Git repository.
### Git
We are now using Git. The Gitorious project can be found at http://gitorious.org/projects/warzone2100/. The mainline Git repository can be cloned with:
```
git clone git://gitorious.org/warzone2100/mainline.git
```

[[GitHowto]]

### ~~SVN~~
Our old SVN repository is still available at `https://warzone2100.svn.sourceforge.net/svnroot/warzone2100` for historical purposes, but that won't get any updates, and all the history should be in git as well.

## Compile Guides
Different operating systems have different compile guides:
 * [Windows Compile Guide (MSVC) ](https://github.com/Warzone2100/old-trac-import/wiki/Windows_Compile_Guide_(MSVC)#)
 * [Windows Compile Guide (MinGW) ](https://github.com/Warzone2100/old-trac-import/wiki/Windows_Compile_Guide_(MinGW)#)
 * [Linux Compile Guide ](https://github.com/Warzone2100/old-trac-import/wiki/LinuxCompileGuide#)
 * [FreeBSD Compile Guide ](https://github.com/Warzone2100/old-trac-import/wiki/FreeBSD_Compile_Guide#)
 * [./Mac Mac OS X Compile Guide]

 * WindowsCrossCompileGuide

## Runtime Dependencies
You might also need these:
 * [SDL](http://libsdl.org/)
 * [OpenAL](http://openal.org/)
 * [OpenGL](http://opengl.org/)
 * [OpenGLC](http://opengl.org/) -- We use the [QuesoGLC ](https://github.com/Warzone2100/old-trac-import/wiki/QuesoGLC#) implementation
 * [GNU gettext](http://gnu.org/software/gettext/)
 * [DejaVu Fonts](http://dejavu.sourceforge.net/)
 * [PhysicsFS](http://icculus.org/physfs/)

## Buildtime Dependencies
And these:
 * [Bison](http://gnu.org/software/bison/)
 * [Flex](http://gnu.org/software/flex/)
