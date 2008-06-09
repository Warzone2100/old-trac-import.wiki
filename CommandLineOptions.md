Warzone supports several command line options. Some of them are currently the only way to change the configuration.

## Configuration
You can edit the configuration in “Documents and Settings\USERNAME\My Documents\Warzone 2100\config” (Windows), ”~/.warzone2100/config” (Linux), ”~/Library/Application Support/Warzone 2100/config” (Mac) to change other options.

## Using command line options

Preamble: [flags] is a placeholder for the _optional_ flags. If you put a command line switch there, do it without the []! (The [..] do commonly mean "this is optional" in documentations)

### GNU/Linux
Start Warzone2100 with
 warzone2100 [flags]

### Windows

 * Create a shortcut to the warzone2100.exe and add the flags to the target of the shortcut.
 * Use start/run or a command prompt to execute
 warzone2100.exe [flags]

The target could look like
 C:\Program Files\Warzone 2100\warzone2100.exe [flags]

### Mac OS X

 * Ctrl-click “Warzone 2100” in the Finder and choose “show package contents”. Then double-click “Contents”, then “MacOS”. There should be a file named “warzone2100.sh”. Open this file in TextEdit and change the last line to:
 exec ./warzone2100 --datadir ../Resources/data [flags]

 * Open a new Terminal window and change to “Warzone 2100.app/Contents/MacOS”, e.g. enter “cd /Applications/Warzone\ 2100.app/Contents/MacOS”. Start Warzone2100 with
 ./warzone2100 --datadir ../Resources/data [flags]


## Supported Flags

### General

{| class="wikitable"
!Option !! Effect
|-valign="top"
| <tt>--help</tt> || Show the help and exit 
(output to commandline, won't help Windows users much)
|-valign="top"
| <tt>--version</tt> || Output version info and exit
|-valign="top"
| <tt>--savegame NAME</tt> || Load a saved game NAME
|}

### Configuration

{| class="wikitable"
!Option !! Effect
|-valign="top"
| <tt>--fullscreen</tt> || Play in fullscreen mode
|-valign="top"
| <tt>--window</tt> || Play in windowed mode
|-valign="top"
| <tt>--resolution WIDTHxHEIGHT</tt> || Set the dimensions of the viewport (screen or window)
|-valign="top"
| <tt>--shadows/noshadows</tt> || Toggle shadows
|-valign="top"
| <tt>--sound/nosound</tt> || Toggle sound
|}

### Debugging

{| class="wikitable"
!Option !! Effect
|-valign="top"
| <tt>--cheat</tt>||Run in cheat mode
|-valign="top"
| <tt>--debug FLAG</tt> || Show debug for FLAG (Valid flags are: "<tt>all</tt>", "<tt>main</tt>", "<tt>sound</tt>", 
"<tt>video</tt>", "<tt>wz</tt>", "<tt>3d</tt>", "<tt>texture</tt>", "<tt>net</tt>", "<tt>memory</tt>", "<tt>error</tt>", "<tt>script</tt>"). Every flag must be preceded by a new --debug. "all" includes every other option.
|-valign="top"
| <tt>--debugfile FILE</tt> || Log debug output in FILE
|}

### Data

{| class="wikitable"
!Option !! Effect
|-valign="top"
| <tt>--datadir DIR</tt> || Set default datadir to DIR
|-valign="top"
| <tt>--configdir DIR</tt> || Set the location of game settings and save games to DIR
|-valign="top"
| <tt>--mod MOD</tt> || Enable global modification MOD
|-valign="top"
| <tt>--mod_ca MOD</tt> || Enable campaign only modification MOD
|-valign="top"
| <tt>--mod_mp MOD</tt> || Enable multiplay only modification MOD
|}

## Specifying modules

With <tt>--mod</tt> you can specify a mod to be loaded for all games. It may be a directory or a zipfile (maybe more, depending on what [PhysFS](http://icculus.org/physfs/) supports on your system). You have to specify the file extension, i.e. *.wz*.

The mod is searched in the *mods/global/* subdirectory of:
# Directory specified via *--datadir*
# The default configuration directory or *--configdir* if supplied
# *../data/*
# *<prefix>/share/warzone2100/*
# *.*

Where '.' represents the location of the binary and **not** the current working directory.

Any files (or directories) in mods/global/autoload/ are always loaded.

##### added by Delphinio
 * A NTW Mod 1.6.5 example for Warzone 2100 Users.
 * Thats the Folder for the NTW_Mod_v1.6.5.wz File: \Warzone 2100\mods\multiplay\
 * If the File is in, then enter --mod_mp NTW_Mod_v1.6.5.wz to a Shortcut as Target.
![Help.jpg](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Image/Help.jpg/Help.jpg)

[Category:Manual ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Manual#)# Attachments

- [Help.jpg](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CommandLineOptions/Help.jpg)
