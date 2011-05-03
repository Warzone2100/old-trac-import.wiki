# Compile Guide
[[TOC]]
## Obtaining the source
The source as we are working on it can be obtained from our official Git repository.
### Git
We are now using Git. The Github project can be found at https://github.com/Warzone2100. The mainline Git repository can be cloned with:
```
git clone git://github.com/Warzone2100/warzone2100.git
```

[[GitHowto]]

### ~~SVN~~
Our old SVN repository is still available at `https://warzone2100.svn.sourceforge.net/svnroot/warzone2100` for historical purposes, but that won't get any updates, and all the history should be in git as well.

## Compile Guides
Different operating systems have different compile guides:
 * [Windows Compile Guide (MSVC) ](https://github.com/Warzone2100/old-trac-import/wiki/CompileGuideWindows/MSVC#)
 * [Windows Compile Guide (MinGW) ](https://github.com/Warzone2100/old-trac-import/wiki/CompileGuideWindows/MinGW#)
 * [Linux Compile Guide ](https://github.com/Warzone2100/old-trac-import/wiki/CompileGuideLinux#)
 * [FreeBSD Compile Guide ](https://github.com/Warzone2100/old-trac-import/wiki/CompileGuideFreeBSD#)
 * [Mac OS X Compile Guide](https://github.com/Warzone2100/old-trac-import/wiki/CompileGuideMac#)

 * [Windows Cross-Compile Guide](https://github.com/Warzone2100/old-trac-import/wiki/CompileGuideWindows/Cross#)
 * [Cross-Compile Guide for using mingw-cross-env (needed for master)](https://github.com/Warzone2100/old-trac-import/wiki/CompileGuideWindows/MingwCrossEnv#)

## Runtime Dependencies
You might also need these:
 * [OpenAL](http://openal.org/)
 * [OpenGL](http://opengl.org/)
 * [GNU gettext](http://gnu.org/software/gettext/)
 * [DejaVu Fonts](http://dejavu.sourceforge.net/)
 * [PhysicsFS](http://icculus.org/physfs/)
 * [Qt](http://qt.nokia.com/)

## Buildtime Dependencies
As above, and these in addition:
 * [Bison](http://gnu.org/software/bison/)
 * [Flex](http://gnu.org/software/flex/)
