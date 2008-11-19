## File-System-Level

This is a proposal to make the file organization a bit more intuitive/logic.

### Application Directory

Structure for the game-directory itself. For example:

 * Win: "C:\Programms\Warzone 2100"
 * Lin: "/opt/games/warzone2100"
 * Mac: ???

 \---Application-Dir
     |   dbghelp.dll
     |   oalinst.exe
     |   uninstall.exe
     |   warzone2100.exe
     |   
     +---data
     |   |   mp.wz
     |   |   warzone.wz
     |   |   
     |   +---fmv
     |   +---fonts
     |   |       DejaVuSansMono-Bold.ttf
     |   |       DejaVuSansMono.ttf
     |   |       fonts.conf
     |   |       
     |   +---locale
     |   |   +---cs
     |   |   |   \---LC_MESSAGES
     |   |   |           warzone2100.mo
     |   |   |           
     |   |   +---da
     |   |   |   \---LC_MESSAGES
     |   |   |           warzone2100.mo
     |   |   |
     |   |   [...]
     |   |   |
     |   |   +---de
     |   |   |   \---LC_MESSAGES
     |   |   |           warzone2100.mo
     |   |   |           
     |   |   +---en_GB
     |   |   |   \---LC_MESSAGES
     |   |   |           warzone2100.mo
     |   |               
     |   \---music
     |           menu.ogg
     |           music.wpl
     |           track1.ogg
     |           track2.ogg
     |           
     +---docs
     |   |   Authors.txt
     |   |   ChangeLog.txt
     |   |   dbghelp.dll.license.txt
     |   |   License.txt
     |   |   Readme.de.html
     |   |   Readme.de.txt
     |   |   Readme.en.html
     |   |   Readme.en.txt
     |   |   stderr.txt
     |   |   
     |   \---styles
     |           readme.print.css
     |           readme.screen.css
     |           
     +---mods
     |   |   mods.cfg
     |   |   
     |   +---global
     |   |   |   aivolution.wz
     |   |   |   grim.wz
     |   |   |   music_1.0.AUTHORS.txt
     |   |   |   music_1.0.wz
     |   |   |   
     |   |   \---autoload
     |   +---multiplayer
     |   |   |   ntw.wz
     |   |   |   
     |   |   \---autoload
     |   \---singleplayer
     |       \---autoload
     \---tools

**The following changes are made:**

 * All game data moves into the "/data" folder. Music, Fonts, FMVs, Locales are in their own folders, since they aren't updated frequently. This folder is only for the "official" files.

 * Documents and documentation will be found in "/docs".

 * The "/mods" folder contains global (for all users available) mods. Mods are categorized into 3 categories: *Global* for mods which are for both, single player and multi player. Single- or multi player/skirmish-only mods go into the corresponding folder. The "/mods/<gametype>/autoload" folder is intended for mod packages which should be auto-loaded. However, Giel said that he wants to get rid of these folders, so there is a configuration file "/mods/mods.cfg" where auto loading parameters can be defined. 

 * "/tools" is a reserved folder for tools (surprise!) which can/will be shipped with future releases. Like launching apps or a map editor.

### Profile / Settings Directory

Structure for the per-user profile directory. For example:

 * Win: "C:\Users\Admin\Documents\Warzone 2100 2.1"
 * Lin: "~/.warzone2100"
 * Mac: ???

 \---User-Dir
     |   config.cfg
     |   keymap.map
     |   netplay.log
     |   
     +---cache
     |   +---forces
     |   \---players
     |           Spieler.sta
     |           
     +---maps
     +---mods
     |   |   mods.cfg
     |   |   
     |   +---global
     |   |   \---autoload
     |   +---multiplayer
     |   |   \---autoload
     |   \---singleplayer
     |       \---autoload
     +---music
     +---savegame
     \---screenshots

**The following changes are made:**

 * The normal "config" file has been renamed to "config.cfg", to make it more clear that this file stores config values. On this way you can also open this file with a double-click on windows system, when a text-editor is bound to the *.xfg extension. (also take a look at the config proposal on this page)

 * The "multiplay" folder has been renamed to "cache". Since AIvolution stores some cache files there, this directory could be used as a caching-directory for all kind of mods.

 * "/multiplay/custommaps" has been moved and renamed to "/maps". A simple folder where people can drop custom map files. It could also be used as storage for automatic downloaded maps. (from other players, for example)

 * Added a "/mods" folder, which has exactly the same structure like in the application dir. This should be used for user- and automatically downloaded mods. In the case of conflicts, the mods in the user directory should always override the global mods.

 * "/screendumps" becomes "/screenshots", which should simply a little bit more familiar to users.
