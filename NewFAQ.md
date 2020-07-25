```box warn style="background-color:beige; border:2pt inset brown; max-width:700px; border-radius:3; box-shadow:5"
# **Note:** A lot of this information is now outdated.
# Please see the FAQ on the main site: https://wz2100.net/#faq


```

[[TOC]]

## Installation issues

### Why does my antivirus program say the installer has a virus...?

Antivirus programs aren't perfect; they can be wrong. When an antivirus program is thinks that a virus-free program has a virus, it's called a false positive. The website AV-Comparatives describes the false positive rates of many antivirus programs.

If you downloaded Warzone from our website, it is very unlikely for it to have a virus. The installers are created on a Linux-system with a cross-compiler, and hosted on Sourceforge's Linux servers. There is virtually no way they can get infected by anything. Please point your antivirus maker to the file it complains about as a false positive, so they can update their software.

If you didn't download Warzone from our website, well, then, don't do that. ;)

### Can I play the cutscenes from the CDs?

You cannot play the videos/music from the CDs directly, since we use different (crossplatform) codecs in this version. But we provide both music and videos in a format suitable for the game. The video files can be downloaded by the Windows installer or separately from our download page (see the instructions there where to put the file).

As the licensing regarding translated videos is a bit unclear, we currently only offer the English cutscenes; however, the German ones are available at http://warzone2100.de/.

Since manual conversion is complicated, we recommend using our already converted files. If you really want to do it yourself, you need to compile rpl2avi, convert the original RPL files into the AVI format, then encode those to Ogg/Theora/Vorbis. Music is also in Ogg/Vorbis format.

----

## General troubleshooting
### Where is my configuration information stored?
The location of the config folder depends on your operating system, see [File Locations](https://github.com/Warzone2100/old-trac-import/wiki/FileLocations#maps) for more details.

### Where do I install the videos in?
Place sequences.wz in your configdir, where <username> is your login name, <version> is the version of Warzone, e.g. "2.3" or "3.1".

    * Windows XP and lower: C:\Documents and Settings\<username>\My Documents\Warzone 2100 <version>\
    * Windows Vista and higher: C:\Users\<username>\Documents\Warzone 2100 <version>\
    * Linux: ~/.warzone2100-<version> (~ is /home/<username>)
    * Mac OS X: ~/Library/Application Support/Warzone 2100 <version>/ (~ is /Users/<username>)

 
### How do I change my screen resolution?

The resolution can be changed in game by using the options menu:

   * Start Warzone 2100
   * Choose the Options menu
   * Choose the Video menu
   * Change the resolution field by left clicking the field until it reaches your desired resolution 

**Note:** Changing the resolution in game will require you to restart Warzone. 

The game can use any resolution that is at least 640x480. If your screen's resolution doesn't appear in the menu, the problem is your display driver or SDL. As a workaround, you can use the [command line option](https://github.com/Warzone2100/old-trac-import/wiki/CommandLineOptions#) **--resolution=<width>x<height>** , or edit the width/height values in the [config file](https://github.com/Warzone2100/old-trac-import/wiki/FileLocations#configfile) to use the resolution you want. 

There are known cases when the game will not start at all because incorrect (too large) resolution was reported by the display driver. In these cases the you can also follow the steps above.

### How do I enable cheats?

If you are stuck, take a look at [Cheats](http://developer.wz2100.net/wiki/cheats).

### How can I prevent losing unit templates?

The best approach is to create all the templates you want and then modifying the template files to be read-only.

#### [Linux] Version 3.2

Unit template files are found inside the configuration directory at `~/.warzone2100-3.2/`:
* `./userdata/campaign/templates.json` for campaign games
* `./userdata/mp/templates.json` for skirmish/multiplayer games

To prevent both files from being overwritten, execute `chmod -w ~/.warzone2100-3.2/userdata/{campaign,mp}/templates.json`.

Note that this trick only works with the release builds, which are used by almost all players.
Attempting it with a debug build will cause crashes.

To allow template files to be modified again, run `chmod +w ~/.warzone2100-3.2/userdata/{campaign,mp}/templates.json`.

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

### Help! The game freezes after a few seconds!
 
This may be caused by setting antialiasing to a value greater than 16 (read [this forum thread](http://forums.wz2100.net/viewtopic.php?f=4&p=140833)). 

### [Windows] Help! My game is crashing every time after 5 minutes.

There is a known bug in Intel graphics drivers on windows that causes that. If your [crash dump](https://github.com/Warzone2100/old-trac-import/wiki/FileLocations#crashdumps) (Warzone2100.RPT file) mentions **ig4icd32.dll**, then please try turning off shaders or updating the drivers to the latest version. If you believe this is not the case, please report a bug.

### [Linux] Help! My game is slow and I get a dbus warning!

Currently two different dbus problems are known, in one of which the following lines are repeatedly printed:

```
process 2100: arguments to dbus_connection_unref() were incorrect, assertion "connection->generation == _dbus_current_generation" failed in file ../../dbus/dbus-connection.c line 2822.
This is normally a bug in some application using the D-Bus library.
```

This is likely caused by (an unpatched version of) SDL 2.0.6 that containing [this bug](https://bugzilla.libsdl.org/show_bug.cgi?id=3854). Upgrade to version 2.0.7.

Alternatively, some distributions offer patches for versions 2.0.6, e.g. Fedora 27 (update [here](https://bodhi.fedoraproject.org/updates/FEDORA-2017-567bca6531)).

So far the problem been spotted by users of Ubuntu ([forum thread](http://forums.wz2100.net/viewtopic.php?f=6&t=12590), [bug report](https://bugs.launchpad.net/ubuntu/+source/ubuntu-release-upgrader/+bug/1646651)), Debian ([bug report](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=839037)) and Rosa ([bug report](http://bugs.rosalinux.ru/show_bug.cgi?id=8202)).

Another problem occurs with Fedora Workstation 26+ (tested in a QEMU virtual machine):

```
dbus[2189]: arguments to dbus_connection_unref() were incorrect, assertion "connection->generation == _dbus_current_generation" failed in file ../../dbus/dbus-connection.c line 2822.
This is normally a bug in some application using the D-Bus library.

  D-Bus not built with -rdynamic so unable to print a backtrace
No function contains program counter for selected frame.
```

Currently, the cause of this is not known.

### I made an invalid selection of my resolution, and my game won't start anymore!
You need to edit the config file in your configuration directory to fix it manually.

The location of the config folder depends on your operating system, see [File Locations](https://github.com/Warzone2100/old-trac-import/wiki/FileLocations#maps) for more details.

### How can I free a unit when it gets stuck?
Order it back to the HQ by clicking on the "Return to HQ" button in the Unit
Orders Panel or pressing Shift+H (the default keyboard shortcut for this).

----

## Installing addons

### How do I install a map?

After downloading a map from a website, put it into the **maps** folder inside your config folder. 

The location of the config folder depends on your operating system, see [File Locations](https://github.com/Warzone2100/old-trac-import/wiki/FileLocations#maps) for more details.

Another way to get more maps is to participate in online games. Whenever you enter a game that is played on a map that you do not have, the map is automatically downloaded and stored in the same folder.

### Why do some maps have some weird digits and letters in their file name?

When you are downloading a map upon joining a multiplayer game, its [SHA-256 checksum](http://en.wikipedia.org/wiki/SHA-2) is appended to the file name. It allows supporting multiple maps with the same in-game name, without forcing them to have the same file name or overwriting each other. You also see this checksum for all maps you installed, so that it were easier to distinguish between them. 

### What is a "mod" and how do I install it?

A mod is a modification to the game data, packed into a single file you can download and install. Once you install it, it changes some aspects of the game, such as graphics, weapon strength, campaign difficulty or skirmish computer player behaviour. 

If you want to play a multiplayer game with some mod installed, all players need to have the same mod installed: unlike maps, mods are not auto-downloaded. All mods that are currently installed are listed in the top left corner of the screen.

There are two ways of installing a mod; you can choose the one that seems easier or more convenient for you. 

   * One is to put the mod .wz file into the **mods/autoload** folder inside your config folder. To remove the mod you would need to delete the file. You will not be able to join regular multiplayer games until you remove it!

   * Another way is to put the mod into one of the following folders: **mods/global** for the mods that affect everything, **mods/campaign** for mods that only affect campaign, or **mods/multiplay** for mods that affect only skirmish or multiplayer games; mods from these folders are not auto-loaded, and you would need to specify them on the [command line](https://github.com/Warzone2100/old-trac-import/wiki/CommandLineOptions#data) to make sure they are enabled. With this method you can create multiple desktop shortcuts for running Warzone 2100 with different mods.

The location of the config folder depends on your operating system, see [File Locations](https://github.com/Warzone2100/old-trac-import/wiki/FileLocations#mods) for more details.

### I have installed a mod, but the game is not working!

Unlike maps, compatibility of different game versions with different user-made mods is not guaranteed. You need to ask the person who made the mod to update it to the recent version.

### I have installed a mod, but it doesn't work!

There are mainly three causes to consider:
* the mod is in a wrong location and therefore not loaded: check whether the main menu displays the name of the mod in the upper left corner of the screen.
* the configuration directory is polluted by files unrelated to the mod. Test this by creating a new folder with the subdirectory 'mods' and, within it, another directory named 'autoload' (on Linux, simply run `mkdir -p <folder name>/mods/autoload`). Place a copy of the mod there, and execute `warzone2100 --configdir=<folder name>`.
* the mod is incompatible with the your version of Warzone 2100.

### I have installed several mods, but the game is not working, even though each mod works separately!

Yes, some mods conflict and cannot be used simultaneously. Whenever they try to change same things to different values, problems are inevitable. The only way to solve this is to carefully merge them into a single mod, manually resolving all the conflicts.

### What is a "map-mod" and how do I install it?

A map-mod is a map with a mod packed inside it. For instance, maps with custom terrain textures are made that way. The mod packed inside the map affects only games on this map. It also gets downloaded when you join the multiplayer game. Essentially, you can always use a map-mod as a regular map with certain customizations applied to it. The only difference is that it is not guaranteed that the mod inside a map-mod will be compatible with the current version of the game.

### I have a map (mod) in .wdg format, will it work?

Maps and mods must be in .wz files; the old .wdg addon format of the original game is incompatible with the current version of Warzone 2100. Please ask on [the forum](http://forums.wz2100.net/viewforum.php?f=5) if you need to convert an old .wdg map or mod to the new format.

----

## Online multiplayer games

### How to join an online game?

Joining existing games is usually easy. Start the game, click Multi Player -> Join Game -> Lobby. If any games are available, you will be able to click and join. Then tick the "ready" box. When everybody ticks them, the game starts. Don't forget to choose your name by clicking on the name box on the left. If it you can't click the game you see, check the following:

   * You need to have exactly same version of the game to join. You shouldn't have a problem if you are using the latest stable version, or probably the latest development version if it's currently officially available.

   * You need to have no mods installed, unless you are joining a modded game. Map-mods are usually ok to have.

   * Some games are protected with a password. You will not be able to join them unless you are invited.

The game uses outgoing port 2100 to connect the host and outgoing port 9990 to retrieve the list of games.

### What it takes to create an online game?

To create ("host") online games, click Multi Player -> Host Game, set up the game and click the host button. Then wait for players to join. Don't forget to set the game name by clicking on it. 

The host is responsible for the game. If the host quits, the game ends for everyone. So please estimate whether you will be able to play till the end before you host.

But hosting games is a bit more tricky when it comes to setting up networking. You need to allow the game to open port 2100 for incoming connections. For this, your ISP needs to provide you with a globally visible ("external") IP address, to which other players will connect, and if this address is assigned to another hardware such as router, you need to set up port forwarding on it: either enable UPNP or forward the port manually. Specific instructions are different for different routers.

### How to play with my friend at home via LAN?

Connect two computers into a local network, host game on one of them and join by IP on the other: Multi Player -> Join Game -> IP. Then enter the IP address of the host.

When you host the game, the game will appear on the global lobby (or an error message will be thrown, if the lobby is unreachable). If you'd like to prevent the game from communicating with the lobby at all, you can change masterserver_name to 127.0.0.1 in your [config file](https://github.com/Warzone2100/old-trac-import/wiki/FileLocations#configfile).

### Where do I find people to play with?

While hosting games or joining games in the lobby is an easy way to play online, you may find that it has some limitations, mostly on the GUI side, such as lack of global chat or register-able nicknames. If you are looking for more convenient means of conversation, check out our freenode chat channel at http://webchat.freenode.net/?channels=warzone2100-games

