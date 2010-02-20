## Obtaining the source
The source as we are working on it can be obtained from our official SVN repository or from a git-svn clone from it.
### SVN
The SVN repository can be accessed using `https://warzone2100.svn.sourceforge.net/svnroot/warzone2100`. The main development branch is `trunk` (as is normally the case with SVN). If you use the command line SVN client you can check out a copy of `trunk` like this:
```
svn co https://warzone2100.svn.sourceforge.net/svnroot/warzone2100/trunk warzone
```
Some more information on how to obtain the source from SVN may be available from the compile guides below.

### Git
We are not officially using Git, but we have a script that is supposed to keep the mainline Git repository in sync with SVN. The Gitorious project can be found at http://gitorious.org/projects/warzone2100/. The mainline Git repository can be cloned with:
```
git clone git://gitorious.org/warzone2100/mainline.git
```
Expect a sync with SVN every 50 minutes. The script that keeps the Git repository up-to-date can also commit changes back to SVN. So if you have cloned the repository and have some interesting commits, just ask for a merge on IRC (ask gerard_), Gitorious or the mailing list. The developers are currently trying to figure out whether to switch from SVN to Git, to bzr, to mercurial, to CVS or to RCS.

There's also a git-svn snapshot available at http://realitysink.com/warzone2100/git-svn-warzone-repo.tar.bz2. It needs updating and possibly some banging into shape after extracting, but is faster than cloning the whole repo yourself.

## Compile Guides
Different operating systems have different compile guides:
 * [Windows Compile Guide (MSVC) ](https://github.com/Warzone2100/old-trac-import/wiki/Windows_Compile_Guide_(MSVC)#)
 * [Windows Compile Guide (MinGW) ](https://github.com/Warzone2100/old-trac-import/wiki/Windows_Compile_Guide_(MinGW)#)
 * [Linux Compile Guide ](https://github.com/Warzone2100/old-trac-import/wiki/LinuxCompileGuide#)
 * [FreeBSD Compile Guide ](https://github.com/Warzone2100/old-trac-import/wiki/FreeBSD_Compile_Guide#)
 * [Mac OS X Compile Guide (2.1) ](https://github.com/Warzone2100/old-trac-import/wiki/Mac_OS_X_Compile_Guide_(2.1)#)

 * WindowsCrossCompileGuide

## Runtime Dependencies
You might also need these:
 * [SDL](http://libsdl.org/)
 * [SDL_net](http://libsdl.org/projects/SDL_net/)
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
