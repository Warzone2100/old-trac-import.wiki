[[TOC]]

## Testing
Make sure Windows, Linux and Mac OSX versions can be created.
Test whether the game actually works on these platforms. In both single- and multiplayer!

Have a look at the [Testing](https://github.com/Warzone2100/old-trac-import/wiki/Testing#) page for a detailed rundown.

**Note:** It is recommended you do a **make -Cpo update-po** to fix the issue of windows releases having the (modified locally) qualifier on releases.

## Bump version numbers
The following files need editing to have the correct version.

### ChangeLog
Edit the ChangeLog to be in sync with the latest changes. Also make sure to put the correct date and version there (the date that you make the release of course).

### [configure.ac](https://github.com/Warzone2100/warzone2100/tree/master/configure.ac)
Make sure to put the correct version number in the second parameter of AC_INIT. The AC_INIT directive should be somewhere at the top of the file.

```
AC_INIT([Warzone 2100],[2.3_beta1],[http://wz2100.net/](http://wz2100.net/),[warzone2100])
```


Make it default to release builds.

```
# Add later for stricter checking: -Wextra -Wmissing-declarations -Wstrict-prototypes 
AC_ARG_ENABLE([debug], 
AS_HELP_STRING([--enable-debug[=yes/relaxed/profile/debugprofile/no]],[Compile debug version [yes]]), 
[ enable_debug=${enableval} ], [ enable_debug=yes ])

change it to:

[ enable_debug=${enableval} ], [ enable_debug=no ]) 
...
AC_MSG_CHECKING([whether to compile in debug mode]) 
AC_MSG_RESULT([${enable_debug}])
```
 


### [win32/warzone2100.rc](https://github.com/Warzone2100/warzone2100/tree/master/win32/warzone2100.rc)
Put the correct version number after the FILEVERSION and PRODUCTVERSION directives. This *must* be four numbers separated by commas, for example, for 2.0.8 this would be:
```
FILEVERSION 2,0,8,0
PRODUCTVERSION 2,0,8,0
```

Then secondly in the version table modify the "FileVersion" and "ProductVersion" values. These are strings (you can use similar syntax as in C to put a string there). For version 2.0.8 this would look like this:
```
			VALUE "FileVersion", "2.0.8"
			// ...
			VALUE "ProductVersion", "2.0.8"
```

### [Debian ChangeLog](https://github.com/Warzone2100/warzone2100/blob/master/pkg/dpkg/changelog)
You will need to add a new entry to the changelog (at the top of the file). This probably is the easiest to do by using the "dch" command line tool; use it like this:
```
#!sh
dch -v <version>-<revision>
```
Make sure *not* to use underscores ('_') for suffixes like '_p1' or '_rc1', use a tilde ('~') instead.

In almost all cases you would want the <revision> to be 0 (zero) as this represents the package revision. Which in Debian starts at zero for packages released by upstream itself.

Then in the changelog file itself make sure to check whether your email is correct (this is the email that will be put in the generated *.changes file). Also make sure to add the contents for the current version (i.e. the one that is being released) to this changelog. Make sure though to wrap all lines longer than 80 characters (i.e. a line is only allowed to be 80 chars long).

### [lib/framework/config-macosx.h](https://github.com/Warzone2100/warzone2100/tree/master/lib/framework/config-macosx.h)
Modify the PACKAGE_STRING macro to "Warzone 2100 <version>", the PACKAGE_VERSION macro to "<version>" and the VERSION macro to "<version>". E.g. for 2.0.8 this would be:
```
#!c
#define PACKAGE_STRING "Warzone 2100 2.0.8"
#define PACKAGE_VERSION "2.0.8"
#define VERSION "2.0.8"
```

### lib/netplay/netplay.c
 * if the network protocol has changed, do not forget to bump the version.

```
char VersionString[VersionStringSize] = "2.2";
```



## Add new version to the Bug Tracker
Make sure to create a new version in the Bug Tracker so people can submit bug-reports for it.


## Sync trunk

### Update trunk ChangeLog
Copy the newly created ChangeLog entry over to the trunk's ChangeLog (other branches don't matter, but trunk does). (svn merge helps)

### Update trunk Debian ChangeLog
Copy the newly created changelog section over to trunk's Debian changelog. Make sure to keep the correct order of versions though (i.e. the "highest" version number needs to be on top). (svn merge helps)


## Tag the release in SVN
Make sure to create a new tag for this release in the Subversion repository.


## Create a source tarball
* Check out the tag.
* Modify and commit autorevision.conf:
```
wc_uri=tags/<tagname>
```
Here <tagname> should be the directory name of the tag in Subversion
* Run "svn export . ../warzone2100-2.X.Y"
* Run "./autogen.sh" on exported sources
* Create tarball with "tar cjvf warzone2100-2.X.Y.tar.bz2 warzone2100-2.X.Y"
* Sign the tarball with "gpg --detach warzone2100-2.X.Y.tar.bz2"
* Copy to gna.org download area with "scp warzone2100-2.X.Y.tar.bz2* USER@download.gna.org:/upload/warzone/releases/"


## Create binary packages
 * Use the just created source tarball to test whether it actually works!
 * Use **--with-distributor="wz2100.net"** to configure!

### Create an AutoPackage / MojoSetup
 * Do it on a Debian system, so the deps are correct!
 * Link PhysFS statically!

### Create an NSIS installer and updater
 * Bump the devpkg if necessary!

Installer is easiest created using the [__BUILD_SCRIPT](https://github.com/Warzone2100/warzone2100/tree/master/__BUILD_SCRIPT) (adapt `__BUILD_CONFIG` before).

For the updater you need to create the necessary patchfiles with GenPat.

This works as follows:
```
#!sh
GenPat /some/where/old_version /some/where/else/new_version file.vpatch
```

## Do a crash handler test!
 * Test the installer (windows only)  Test the .dmg (mac only)
 * Test the crash handler via the --crash command line option, to make sure it produces a good dump file!
 * You will see a assert() in debug builds, and we do NOT want to release debug builds.
 * If you are testing the crash handler in debug builds, use --noassert to skip it.



## Wait
Wait a few days between tagging and actually announcing the release publicly, because nearly always some mistakes creep in, and it is troublesome to sort them out after people started installing/downloading broken versions.

By waiting a bit you increase the chances that someone (you, another dev, a quick user, ...) notices your mistakes and you are able to correct them before the actual release.


## Wiki: Releases-article and front page
 * Make sure to list the new release in the [Releases](https://github.com/Warzone2100/old-trac-import/wiki/Releases#)-article.
 * Update the current stable/testing release on the [front page](https://github.com/Warzone2100/old-trac-import/wiki/Start#).


## Announce the release
 * Forum
 * dev mailinglist
 * IRC channel
 * http://linuxgames.com, http://happypenguin.org/, http://linux-gamers.net, [freshmeat](http://freshmeat.net/projects/warzone2100/), [ModDB](http://www.moddb.com/games/275/warzone-2100), [softonic](http://warzone-2100.en.softonic.com/), [gamershell](http://www.gamershell.com/news/), [GameDev.net forums](http://www.gamedev.net/community/forums/forum.asp?forum_id=6)
