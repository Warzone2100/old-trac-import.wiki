# Release Checklist
[[TOC]]

## Preliminary Testing
While `buildbot` can be used to check that it compiles fine on both Linux & Windows (cross-compiler), it can't actually tell you if it works.
You should locally test whether the game actually runs, in both single & skirmish and multiplayer!
Of course, it is always nice to gather up enough volunteers to test before you actually make releases.


## Starting off
We currently do releases off git master.
```
git pull origin master
```


## Bump version numbers
The following files **need editing** to have the *'correct version*.

### ChangeLog
 * Edit the ChangeLog to be in sync with the latest changes. Also make sure to put the correct date and version there (the date that you make the release of course).

### [configure.ac]
Make sure to put the correct version number in the second parameter of AC_INIT.

The AC_INIT directive should be somewhere at the top of the file.

In this case, we use `3.1.2` for this release. It can be `4.3_beta 1` or whatever.

```
AC_INIT([Warzone 2100],[3.1.2],[http://wz2100.net/](http://wz2100.net/),[warzone2100])
```

### Make it default to __release__ builds.

```
# Add later for stricter checking: -Wextra -Wmissing-declarations -Wstrict-prototypes 
AC_ARG_ENABLE([debug], 
AS_HELP_STRING([--enable-debug[=yes/relaxed/profile/debugprofile/no]],[Compile debug version [[yes]]]),
[ enable_debug=${enableval} ], [ enable_debug=yes ])

change it to:

[ enable_debug=${enableval} ], [ enable_debug=no ]) 
...
AC_MSG_CHECKING([whether to compile in debug mode]) 
AC_MSG_RESULT([${enable_debug}])
```
 


### [win32/warzone2100.rc   and   win32/warzone2100_portable.rc]
Put the correct version number after the FILEVERSION and PRODUCTVERSION directives. This *must* be four numbers separated by commas, it would look like:
```
FILEVERSION 3,1,2,0
PRODUCTVERSION 3,1,2,0
```
**and** update the text & year (if needed) as well, again, for `3.1.2` it would be:
```
...
BEGIN
	BLOCK "StringFileInfo"
	BEGIN
		BLOCK "040904b0"
		BEGIN
			VALUE "CompanyName", "Warzone 2100 Project"
			VALUE "FileDescription", "Warzone 2100 portable"
			VALUE "FileVersion", "3.1.2"
			VALUE "InternalName", "Warzone 2100"
			VALUE "LegalCopyright", "Copyright (C) 2005-2014 Warzone 2100 Project"
			VALUE "OriginalFilename", "warzone2100_portable.exe"
			VALUE "ProductName", "Warzone 2100 portable"
			VALUE "ProductVersion", "3.1.2"
		END
...
```

### [src/version.cpp]

Set the version number in version_getVersionString().

```
const char *version_getVersionString()
{
    static const char *version_string = "3.2.0 beta2";
```

### [lib/netplay/netplay.cpp]
 * Every release should increment at least __NETCODE_VERSION_MINOR__ by 1, to prevent any issues with data or code changes.

**It is very important that this number is in sequential order from the last release, as the lobby server needs sane data to identify versions.**

**NETCODE_VERSION_MAJOR** is used the following way.

 * master will have this set to __0x1000__
 * bugfixes will have this set to __0xB00__
 * 3.1 will have this set to __0x2000__
 * releases based off branch master will be __0x10A0__
 * releases based off branch bugfixes will be __0xBA0__
 * releases based off branch 3.1 will be __0x20A0__
 * new branches will be +0x1000 higher than the original value.
```
static int NETCODE_VERSION_MAJOR = 6;                // major netcode version, used for compatibility check
static int NETCODE_VERSION_MINOR = 0x22;             // minor netcode version, used for compatibility check
```

## Change write dir

In lib/framework/frame.h, change WZ_WRITEDIR for each platform to point to the correct release number, eg for 3.2 it should be

```
#if defined(WZ_OS_WIN)
# define WZ_WRITEDIR "Warzone 2100 3.2"
#elif defined(WZ_OS_MAC)
# define WZ_WRITEDIR "Warzone 2100 3.2"
#else
# define WZ_WRITEDIR ".warzone2100-3.2"
#endif
```

## Done with editing!
* Now to create the actual builds.


## Create a source tarball
Do the following in your local branch that you have been using.


 * **./autogen.sh**
 * ** ./configure --with-distributor="wz2100.net"**
 * **make**
 * **make dist**
Then you will have a tarball created for you.

In this case, it would have made a tarball called `Warzone2100-3.1.2.tar.xz`

Copy `Warzone2100-3.1.2.tar.xz` to some temporary directory you will be using to make the Windows builds.

Now, in that directory, untar it, and this time you need to do:

 * export PATH=/path/to/cross_compiler/mxe/usr/bin:$PATH
This is to set up the cross compiler.

 * ./configure --host=i686-w64-mingw32.static --enable-static PKG_CONFIG=i686-w64-mingw32.static-pkg-config CC_FOR_BUILD="gcc" CXX_FOR_BUILD="g++" CFLAGS="-pipe -m32 -march=i686 -O2 -Os -g -gstabs -g3" CXXFLAGS="-pipe -m32 -march=i686 -O2 -Os -g -gstabs -g3 -fno-exceptions" --enable-installer --with-installer-extdir="/path/to/cross_compiler/mxe/usr/i686-w64-mingw32.static" --with-installer-version="3.1.2.0" --disable-debug --with-distributor="Warzone 2100 Project" --with-backend=sdl
 * **make**
And you just made the __first__ Windows build (assuming everything went smoothly).  There are actually 3 or 4 builds that can be generated.

Now, issue this command for the  version of the build:

 * ./configure --host=i686-w64-mingw32.static --enable-static PKG_CONFIG=i686-w64-mingw32.static-pkg-config CC_FOR_BUILD="gcc" CXX_FOR_BUILD="g++" CFLAGS="-pipe -m32 -march=i686 -O2 -Os -g -gstabs -g3" CXXFLAGS="-pipe -m32 -march=i686 -O2 -Os -g -gstabs -g3 -fno-exceptions" --enable-installer --with-installer-extdir="/path/to/cross_compiler/mxe/usr/i686-w64-mingw32.static" --with-installer-version="3.1.2.0" --disable-debug --with-distributor="Warzone 2100 Project" --with-backend=sdl 

That makes the (normal) Windows installer version.

If you want to add the videos to the (normal) Windows installer, add the flag **--with-videos**


For the __portable__ version, you add **--enable-portable** to the flags.

For the __portable__ version **with videos** you add **--enable-portable --with-videos**

(note, there is no need to make clean after doing one of the above switches, you can basically fire them off one after the other to quickly make all the builds needed for releases.  Also note that you will use up lots of disk space generating the video versions, so, you may want to upload when done, then delete it, and then make the other one(s).)


 * **make**
And you just made the __final__ Windows build (assuming everything went smoothly).

They can be found in this directory: `warzone2100-3.1.2/pkg/nsis` with the file names based on the above flags that you used, for example, `warzone2100-3.1.2.exe` or `warzone2100-3.1.2_portable.exe`

If you used all of the switches possible, you will end up with 4 files.


## Testing
You should locally test whether the game actually runs, in both single & skirmish and multiplayer.

On both Linux & Windows, you can also test the crash handler now.

 * Test the installer (windows only)  Test the .dmg (mac only)
Note, it is better to test the portable version on windows, since then you will always be starting with a virgin config directory.
 * Test the crash handler via the --crash command line option, to make sure it produces a good dump file!
 * You will see a assert() in debug builds, and we do NOT want to release debug builds.
 * If you are testing the crash handler in debug builds, use --noassert to skip it.
 * **The Crash dumps it produces should be sane.**

Have a look at the [Testing](https://github.com/Warzone2100/old-trac-import/wiki/Testing#) page for a detailed rundown.

## Done with the builds!
 * Since everything works (since you tested it), it is time to make the tag. First commit everything for posterity, then tag it:

```
git commit -p
git tag -a 3.1.2
git push
git push origin --tags
```
Where `3.1.2` is the name of the tag.


Once that is done, log on to the server to make the build bot generate your binaries and tarballs.

```
sudo su buildbot
cd /home/wz2100
./makeRelease_v3 3.2.0_beta2 3.2.0.2
```

Download the buildbot results from [http://buildbot.wz2100.net/files/](http://buildbot.wz2100.net/files/) and upload them to [https://sourceforge.net/projects/warzone2100/files/releases/](https://sourceforge.net/projects/warzone2100/files/releases/). Then you should revert most of the changes you have done, so that git master again becomes git master.

```
git show | patch -p1 -R
git commit -p
git push
```

Go to [http://developer.wz2100.net/admin/ticket/versions](http://developer.wz2100.net/admin/ticket/versions) to add the new version to the bug tracker.

## Time to publish the release!
 * Add new version to the Bug Tracker, just in case people find bugs and want to report them.
 * Upload the tarball and both windows builds to our host.
 * (See below for details) Update the lobby server for the new release. See ~lobby/wzlobbyserver-ng/wzlobby/protocol/protocol3.py and ~lobby/wzlobbyserver-ng/wzlobby/settings.py and ~lobby/wzlobbyserver-ng/wzlobby/gamedb.py and then restart the lobby via  Monit.
 * (See below for details) Update /home/lobby/gamecheck.wz2100.net/gamechecker/bottle/app.py -- the game version checker -- to include the version you have just created. Restart it with «uwsgi --reload /var/run/gamecheck.wz2100.net-master.pid».
 * Tell everyone about it in the forums. You can use the build_tools/changelog2bbcode.sh script to massage the changelog into BBCode.
 * Send mail about it on the developer mailing list.
 * Change the title on our IRC channels about the new release.
 * Ask for a raise for doing all this work that nobody else wanted to do, and you got suckered into doing it.

And, I am sure that people will spread the word about this new release at the following sites & others.
 * http://linuxgames.com, http://happypenguin.org/, http://linux-gamers.net, [freshmeat](http://freshmeat.net/projects/warzone2100/), [ModDB](http://www.moddb.com/games/275/warzone-2100), [softonic](http://warzone-2100.en.softonic.com/), [gamershell](http://www.gamershell.com/news/), [GameDev.net forums](http://www.gamedev.net/community/forums/forum.asp?forum_id=6)



## Update version numbers in Trac

Add 3.2.3, mark previous release as "(unsupported)" and update 3.2.3 as latest version in resolution dropdown:
```
http://developer.wz2100.net/admin/ticket/versions
http://developer.wz2100.net/admin/ticket/resolution
```

## Updating the version numbers on the server
```
sudo su - lobby
workon wzlobby
cd ~
nano -w wzlobbyserver-ng/wzlobby/protocol/protocol3.py
nano -w wzlobbyserver-ng/wzlobby/settings.py
nano -w wzlobbyserver-ng/wzlobby/gamedb.py
nano -w gamecheck.wz2100.net/gamechecker/bottle/app.py
./restart_lobby-ng.sh
./restart_wzbot.sh
uwsgi --reload /var/run/gamecheck.wz2100.net-master.pid
```

## Mac Builds
 None of the developers have macs, we can't test, build or do anything with them, see [mac_builds](http://developer.wz2100.net/wiki/mac_builds) for more information.

