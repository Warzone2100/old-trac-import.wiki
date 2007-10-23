Warzone supports several commandline options. Some of them are currently the only way to change the configuration.

You can edit the configuration in “Documents and Settings\USERNAME\My Documents\Warzone 2100\config” (Windows), ”~/.warzone2100/config” (Linux), ”~/Library/Application Support/Warzone 2100/config” (Mac) to change other options.

**Linux**

 * Start Warzone2100 with “warzone [flags]”.

**Windows**

 * Create a shortcut to the warzone.exe and add the flags to the target of the shortcut.
 * Use start/run or a command prompt to execute warzone.exe [flags]

The target could look like “C:\Games\Warzone2100\warzone.exe [flags]”

**Mac OS X**

 * Ctrl-click “Warzone 2100” in the Finder and choose “show package contents”. Then double-click “Contents”, then “MacOS”. There should be a file named “warzone2100.sh”. Open this file in TextEdit and change the last line to “exec ./warzone2100 --datadir ../Resources/data [flags]”.

 * Open a new Terminal window and change to “Warzone 2100.app/Contents/MacOS”, e.g. enter “cd /Applications/Warzone\ 2100.app/Contents/MacOS”. Start Warzone2100 with ”./warzone2100 --datadir ../Resources/data [flags]”


## Supported Flags

**General**

 --help             Show the help and exit
                    (output to commandline, won't help Windows users much)
 --version          Output version info and exit
 --savegame NAME    Load a saved game NAME

**Configuration**

 --fullscreen               Play in fullscreen mode
 --window                   Play in windowed mode
 --resolution WIDTHxHEIGHT  Set the dimensions of the viewport (screen or window)
 --shadows/noshadows        Toggle shadows
 --sound/nosound            Toggle sound

**Debugging**

 --cheat            Run in cheat mode
 --debug FLAGS      Show debug for FLAGS (Valid flags are: "all", "main", "sound", "video", "wz", "3d", "texture", "net", "memory", "error", "script")
 --debugfile FILE   Log debug output in FILE

**Data**

 --datadir DIR   Set default datadir to DIR
 --mod MOD       Enable global mod MOD
 --mod_ca MOD    Enable campaign only mod MOD
 --mod_mp MOD    Enable multiplay only mod MOD# Attachments

- [Help.jpg](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CommandLineOptions/Help.jpg)
