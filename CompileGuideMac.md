# Mac OS X Compile Guide
[[TOC]]
## Obtain Xcode
Obtain Xcode from the [Apple developer website](http://developer.apple.com/technologies/xcode.html) ([free account](http://developer.apple.com/programs/register/) required).

You will need Xcode version:

 * **3.1+** if using 10.5 (3.0 will not work due to [this bug](http://developer.apple.com/qa/qa2007/qa1567.html), even with the workaround)
 * **3.2+** if using 10.6

Note: While compiling on 10.5 is supported, it is not tested with any regularity, for best results compile on 10.6 instead.

## Get Git
The easiest way to get Git is through [MacPorts](http://www.macports.org/install.php). (If you have fink you can use it instead.)  Once MacPorts is installed open `Terminal.app` and run:

```
sudo port install git
```

## Build

Once you have Xcode and git installed, download [attachment:OneStepWZTrunkBuild.zip OneStepWZTrunkBuild] and put it in the folder where you want the warzone source to be downloaded.  Then, run the script; this will download the source and build a release version of trunk as well as taking care of a few first time setup issues.

A prompt on whether or not to accept the repository's SSL certificate will be displayed the first time you run the script. Enter 'p' to accept the certificate permanently or the script may not work properly.

The outputted .app file will be placed:
```
~/Applications
```
Old copies will be moved to the trash.

## Dealing with Errors

If there are any errors during the build this line will be printed before exiting
```
The build has failed with the preceding error.
```
Be sure note the error and report it if it still happens after trying a second time.

If you get the following error when you start warzone, then X11 is not properly installed; you can reinstall it from the OS disk.
```
dyld: Library not loaded: /usr/X11R6/lib/libfontconfig.1.dylib
 Referenced from: Warzone.app/Contents/MacOS/../Frameworks/QuesoGLC.framework/Versions/A/QuesoGLC
 Reason: image not found 
```


## Additional Notes


You must have a Gettext binary installed for translations to be added to the .app; it will attempt to use one that you already have or provide you with one if it can but it is not necessary for warzone to function.


Be patient the first time you run Warzone; it may take a minute or two to start up.


Compiling a debug version instead of a release version will produce a more detailed debug log; to do this just open Warzone.xcodeproj and build from Xcode.# Attachments

- [OneStepWZMasterBuild.zip](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideMac/OneStepWZMasterBuild.zip)
