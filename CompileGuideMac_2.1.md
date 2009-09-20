**NOTE**: These are instructions for building Warzone 2.1 on OS X 10.4 (Tiger) and may not work on Leopard, although the steps may be similar.

## Obtain Xcode
Obtain Xcode from an OS X installation CD or from the [Apple developer website](http://developer.apple.com/tools/xcode/) (account required).

You will need Xcode version:

 * **2.4.1** or **2.5** if using Tiger
 * **3.1** if using Leopard (3.0 will not work due to [this bug](http://developer.apple.com/qa/qa2007/qa1567.html), even with the workaround)
 * **3.2** if using Snow Leopard (install with 10.4 support)

## Obtain/Build Bison

**NOTE**: Skip this section (all of "*Obtain/Build Bison*") if:
 * Building on Leopard or newer (Leopard has a compatible version of Bison by default)
 * Using Warzone source code from SVN **trunk** revision 5887 (28 Aug 2008) or SVN **2.1 branch** revision 5921 (3 Sept 2008) or newer (Bison is handled automatically)


[Download GNU Bison 2.3](http://ftp.gnu.org/gnu/bison/) or newer as the version shipping with OS X Tiger is old (version 1.28) and does not properly parse the files included in Warzone 2100. Extract the downloaded Bison archive, open Terminal.app, and run the following commands:
 cd /bison_src_directory
 ./configure             # Configure the build environment
 make                    # Compile the source
 sudo make install       # Install Bison (default directory is /usr/local/bin/).
 *Make sure to replace bison_src_directory with the path to the Bison source

### If using Xcode 2.4.1
Next modify your PATH environmental variable, if needed, so that Bison 2.3 is used instead of the default OS X Bison. If you installed Bison to the default directory, type:
 export PATH=/usr/local/bin:$PATH
In order to keep this setting across Bash sessions, add this line to the file "*~/.profile*" (which may not exist). To confirm that Bison 2.3 is in use, type:
 bison --version
and look for the string:
 bison (GNU Bison) 2.3

### If using Xcode 2.5
Xcode 2.5 uses the version of Bison in "*/Developer/usr/bin/*". To backup the old version of Bison and to create a symlink from Bison 2.3 to the location Xcode will expect Bison, type:
 sudo mv /Developer/usr/bin/bison /Developer/usr/bin/bison-1.28 && sudo ln -s /usr/local/bin/bison /Developer/usr/bin/bison
(you may need to substitute "*/usr/local/bin/bison*" with the path to your Bison 2.3 if the default install directory was not used).

### If using Xcode 3.1
Leopard already comes with a compatible version of Bison so this step can be skipped.

## Obtain/Build Warzone 2.1 Source
Obtain Warzone 2.1 source from http://wz2100.net/download or from the Warzone SVN repository at https://warzone2100.svn.sourceforge.net/svnroot/warzone2100/ (use either the trunk or branches/2.2). To build Warzone, run:

 cd /warzone_src_directory/macosx
 xcodebuild -project Warzone.xcodeproj -target Warzone -configuration Release
 * Make sure to replace warzone_src_directory with the path to the Warzone source
 * Replace "-configuration Release" with "-configuration Debug" for the debug version
 * you can do the equivalent of a "make clean" via:

 xcodebuild clean



A prompt on whether or not to accept the repository's SSL certificate will be displayed. Enter 'p' to accept the certificate permanently, 't' to accept the certificate temporarily, or 'd' to reject the certificate (required build data will not be downloaded).




>*Zarel notes:* Pressing 'p', 't', 'd', or anything else appears to do nothing, so I'm not sure where the above advice comes from. I managed to get it to work by:

>

>1. Using the command line, run:

> `svn co https://quesoglc.svn.sourceforge.net/svnroot/quesoglc` 

>2. Press 'p' at this point.

>3. Build Warzone normally (either command line or Xcode GUI will work).



If there are any errors during the build, try to build the code a second time (this sometimes rectifies the problem). The outputted .app file will be "*/warzone_src_directory/macosx/build/Release/Warzone.app*" (or "*/warzone_src_directory/macosx/build/Debug/Warzone.app*" if the debug version was built).

If you get the error:
 dyld: Library not loaded: /usr/X11R6/lib/libfontconfig.1.dylib
  Referenced from: Warzone.app/Contents/MacOS/../Frameworks/QuesoGLC.framework/Versions/A/QuesoGLC
  Reason: image not found 
when starting Warzone from the terminal (see [bug #11619](https://gna.org/bugs/?11619)), run the following commands:

 sudo ln -s /usr/X11R6/lib/libfontconfig.1.0.dylib /usr/X11R6/lib/libfontconfig.1.dylib
 sudo ln -s /usr/X11R6/lib/libfreetype.6.3.dylib   /usr/X11R6/lib/libfreetype.6.dylib
 sudo ln -s /usr/X11R6/lib/libexpat.0.4.dylib      /usr/X11R6/lib/libexpat.0.dylib

Be patient the first time you run Warzone; it may take a minute or two to start up (possibly due to config files, etc. being created?).

The following command allows you to start Warzone in debug mode, assuming you compiled it that way, leaving a log file in your ~/Desktop. This is useful in finding bugs that crash Warzone and will help us fix them. You can set these in your shell startup as an alias.

 /Applications/Warzone.app/Contents/MacOS/Warzone --debug all --debugfile ~/Desktop/warzone.log

Compiling a debug version instead of a release version will produce a more detailed debug log.

[Category:Coding ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Coding#)
