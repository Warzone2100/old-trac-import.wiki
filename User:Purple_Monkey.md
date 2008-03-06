## Working out tests

# Supported Flags

## General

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

## Configuration

{| class="wikitable"
!Option !! Effect
|-valign="top"
| --fullscreen || Play in fullscreen mode
|-valign="top"
| --window || Play in windowed mode
|-valign="top"
| --resolution WIDTHxHEIGHT || Set the dimensions of the viewport (screen or window)
|-valign="top"
| --shadows/noshadows || Toggle shadows
|-valign="top"
| --sound/nosound || Toggle sound
|}

## Debugging
{| class="wikitable"
!Option !! Effect
|-valign="top"
| --cheat||Run in cheat mode
|-valign="top"
| --debug FLAGS || Show debug for FLAGS (Valid flags are: "all", "main", "sound", 
"video", "wz", "3d", "texture", "net", "memory", "error", "script")
|-valign="top"
| --debugfile FILE || Log debug output in FILE
|}

## Data

{| class="wikitable"
!Option !! Effect
|-valign="top"
| --datadir DIR || Attempt to load game data from DIR. 
Will fall back to default locations if nothing is found.
|-valign="top"
| --configdir DIR || Set the location of game settings and save games to DIR
|-valign="top"
| --mod MOD || Enable global modification MOD
|-valign="top"
| --mod_ca MOD || Enable campaign only modification MOD
|-valign="top"
| --mod_mp MOD || Enable multiplay only modification MOD
|}
