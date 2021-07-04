[[PageOutline(2-4)]]

# File Locations

## Config folder

```box warn style="background-color:beige; border:2pt inset brown; max-width:700px; border-radius:3; box-shadow:5"
# **Note:** This information is now outdated.
# Please see the latest config folder location instructions at: https://wz2100.net/#faq-3-0


```

It is a folder that stores all the user data, such as downloaded maps or mods, player profiles, or game settings. When you install or uninstall the game this folder remains untouched. The name and location of the config folder is different on different systems:

 * Windows XP and lower: `C:\Documents and Settings\<username>\My Documents\Warzone 2100 <version>\`
 * Windows Vista and higher: `C:\Users\<username>\Documents\Warzone 2100 <version>\`
 * Linux: `~/.warzone2100-<version>` (`~` is `/home/<username>`)
 * Linux for version 3.3.0: `~/.local/share/warzone2100-<version>` (`~` is `/home/<username>`)
 * Mac OS X: `~/Library/Application Support/Warzone 2100 <version>/` (`~` is `/Users/<username>`)

`<username>` is your login name, `<version>` is the version of Warzone, e.g. `3.1` or `master`.

The following are all directories/files in the config folder, the same on all systems:

### Config file
It is called "`config`".

### Screenshots
When you press F10, screenshot images are saved in "`screenshots`".

### Logs
Saved in "`logs`".
You will see both `netplay-*.log` and `WZlog-*.txt`  where * is the date you played the game.

### Savegames
Saved in "`savegame`", a savegame consists of `<name>.gam`, possibly `<name>.es` and all files in the `<name>` subdirectory.

### Maps
Put them into "`maps`", one .wz file per map, or they can't be transferred to other players when you host a game. Maps transferred to you will be saved here as well.

### Mods
Mods go into a subdirectory of "`mods`". 

## Crashdumps
 * Windows: warzone2100.rpt in the "`logs`" subdirectory of the config folder.
 * Linux: `/tmp/warzone2100.gdmp-*`, the exact file name gets printed on the console.
 * Mac: `Warzone_<date>_<comptername>.crash` in `~/Library/Logs/CrashReporter/` or `~/Library/Logs/DiagnosticReports/` depending on os version.
