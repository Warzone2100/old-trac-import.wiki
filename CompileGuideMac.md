**NOTE, this is most likely out of date, FIXME!

# Mac OS X Compile Guide
[[TOC]]
This guide is for compiling the current [master](https://github.com/Warzone2100/warzone2100/tree/) for earlier versions see:

 * **[CompileGuideMac/2.1](https://github.com/Warzone2100/old-trac-import/wiki/CompileGuideMac/2.1#)**
 * **[CompileGuideMac/2.3](https://github.com/Warzone2100/old-trac-import/wiki/CompileGuideMac/2.3#)**
 * **[CompileGuideMac/3.2](https://github.com/Warzone2100/old-trac-import/wiki/CompileGuideMac/3.2#)**

## Obtain Xcode
Obtain Xcode from the [Apple developer website](http://developer.apple.com/devcenter/mac/index.action) ([free account](http://developer.apple.com/programs/register/) required).

You will need Xcode version:

 * **3.2+** Running on at least 10.6
 * **4.0+** Running on at least 10.6 (Additionally you will need to install the 10.5 SDK [see this guide for details on doing that](http://stackoverflow.com/questions/5333490/how-can-we-restore-ppc-ppc64-as-well-as-full-10-4-10-5-sdk-support-to-xcode-4/5333500#5333500). If you are on 10.7 you will need to also see [the guide for installing xcode 3.2.6 on 10.7](http://stackoverflow.com/questions/7137480/how-do-i-add-ppc-ppc64-support-back-to-xcode-4-2-under-lion/7263776#7263776).)

<!--
This would only be required if we needed to preprocess something which we do not with the SDL frontend currently.
## Get Qt
The easiest way to get  Qt 4.7 is to get it at the [Qt website](http://qt.nokia.com/downloads/qt-for-open-source-cpp-development-on-mac-os-x).

If you have it through [MacPorts](http://www.macports.org/install.php) or [fink](http://www.finkproject.org/download/) it will use that, however unless unless you already have it for something else you would be better off getting it from the Qt website as it would take a very long time to install.

-->

## Get Git
**Note:** Xcode 4.0+ comes with git though you may still want to install a more recent version through other means.

The easiest way to get Git is through [MacPorts](http://www.macports.org/install.php). (If you have [fink](http://www.finkproject.org/download/) you can use it instead.)  Once MacPorts is installed open `Terminal.app` and run:

```
sudo port install git
```

**Note:** If you are interested in contributing please read the [CommitGuidelines](https://github.com/Warzone2100/old-trac-import/wiki/CommitGuidelines#); also you may want to consider a gui, I recommend [GitX](http://gitx.laullon.com/).

## Build

Once you have Xcode and git installed, download [attachment:OneStepWZMasterBuild.zip OneStepWZMasterBuild] and put it in the folder where you want the warzone source to be downloaded.  Then, run the script; this will download the source and build a release version of master.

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

## Additional Notes


You must have a Gettext binary installed for translations to be added to the .app; it will attempt to use one that you already have or provide you with one if it can but it is not necessary for warzone to function.


Be patient the first time you run Warzone; it may take a minute or two to start up.


Compiling a debug version instead of a release version will produce a more detailed debug log; to do this just open Warzone.xcodeproj and build from Xcode.# Attachments

- [OneStepWZMasterBuild.zip](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideMac/OneStepWZMasterBuild.zip)
