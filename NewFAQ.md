[[TOC]]

## Installation

### Why does my antivirus program say the installer has a virus...?

Antivirus programs aren't perfect; they can be wrong. When an antivirus program is thinks that a virus-free program has a virus, it's called a false positive. The website AV-Comparatives describes the false positive rates of many antivirus programs.

If you downloaded Warzone from our website, it is very unlikely for it to have a virus. The installers are created on a Linux-system with a cross-compiler, and hosted on Sourceforge's Linux servers. There is virtually no way they can get infected by anything. Please point your antivirus maker to the file it complains about as a false positive, so they can update their software.

If you didn't download Warzone from our website, well, then, don't do that. ;)

We also recommend a better antivirus program. Microsoft Security Essentials is free, and is as good as or better than all other antivirus programs, including paid ones, according to independent studies by AV-Comparatives. 

### Can I play the cutscenes from the CDs?

You cannot play the videos/music from the CDs directly, since we use different (crossplatform) codecs in this version. But we provide both music and videos in a format suitable for the game. The video files can be downloaded by the Windows installer or separately from our download page (see the instructions there where to put the file).

As the licensing regarding translated videos is a bit unclear, we currently only offer the English cutscenes; however, the German ones are available at http://warzone2100.de/.

Since manual conversion is complicated, we recommend using our already converted files. If you really want to do it yourself, you need to compile rpl2avi, convert the original RPL files into the AVI format, then encode those to Ogg/Theora/Vorbis. Music is also in Ogg/Vorbis format.

## Troubleshooting

### Help! Warzone will not launch on my Mac.

If you are getting an error like:

```
    dyld: Library not loaded: /usr/X11R6/lib/libfontconfig.1.dylib
     Referenced from: Warzone.app/Contents/MacOS/../Frameworks/QuesoGLC.framework/Versions/A/QuesoGLC
     Reason: image not found 
```

This means that you do not have X11 properly installed; to fix this (re)install X11 from your system disk.

### How do I change my screen resolution?

The resolution can be changed in game by using the options menu:

   * Start Warzone 2100
   * Choose the Options menu
   * Choose the Video menu
   * Change the resolution field by left clicking the field until it reaches your desired resolution 

**Note:** Changing the resolution in game will require you to restart Warzone. 

The game can use any resolution that is at least 640x480. If your screen's resolution doesn't appear in the menu, the problem is your display driver or SDL. As a workaround, you can use the [command line options](https://github.com/Warzone2100/old-trac-import/wiki/CommandLineOptions#) **--width** and **--height**, or edit the width/height values in the [config file](https://github.com/Warzone2100/old-trac-import/wiki/FileLocations#configfile) to use the resolution you want. 

There are known cases when the game will not start at all because incorrect (too large) resolution was reported by the display driver. In these cases the you can also follow the steps above.

### Why is Warzone running so slowly?

First make sure your system is set up correctly for OpenGL games. That means especially to use the most recent drivers for your graphics card (though if you already have those, sometimes those have new bugs, and downgrading to an older version might work), and on Linux perhaps the non-free binary drivers instead of the open-source ones. Make sure you get the newest drivers from the website of your graphics chip's maker (usually AMD, Nvidia or Intel), those from Windows Update might have worse OpenGL support.

There are a few settings you can change to increase the speed:

   * Disable shadows (graphics options, or alt-s in game).
   * Turn off shaders (video options).
   * Reduce the texture size (video options). Some (mostly onboard) GPUs claim to support large textures (Warzone uses the largest texture size the driver supports), but fall back to software mode for that. Unfortunately there is no way to autodetect that, so you have to reduce the texture size manually.
   * If you have coloured cursors enabled, disable them (mouse options, though on OS X this might not work).
   * Reducing the screen resolution (video options; see previous questions) can also help.
   * Turn off compositing window managers (Compiz on Linux, Aero on Windows). 

If even the main menu is running slow, OpenGL is probably running in software mode. That means your driver/hardware doesn't support some needed feature, and if a driver up/downgrade doesn't help, you need a better graphics card. 

If you experience "stuttering" during the game, when the game halts for fractions of a second every now and then, but still gives a good amount of frames per second between that, it is caused by the NullBot AI which is known to do certain CPU-intensive calculations that slow down the game when many units are present or many instances of the AI are running.

### Help! My game is crashing every time after 5 minutes.

There is a known issue in Intel graphics drivers on windows that causes that. If your [crash dump](https://github.com/Warzone2100/old-trac-import/wiki/FileLocations#crashdumps) (Warzone2100.RPT file) mentions **ig4icd32.dll**, then please try turning off shaders. There is nothing else that we can do to fix it for Intel people, so please report all bugs to Intel so they can fix their problems! 
