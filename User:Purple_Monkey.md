## Working out tests

# Supported Flags

## General

{| class="wikitable"
!Option !! Effect
|-valign="top"
| --help || Show the help and exit 
(output to commandline, won't help Windows users much)
|-valign="top"
| --version || Output version info and exit
|-valign="top"
| --savegame NAME || Load a saved game NAME
|}

## Configuration

{| class="wikitable"
!Option !! Effect
|-
| --fullscreen || Play in fullscreen mode
|-
| --window || Play in windowed mode
|-
| --resolution WIDTHxHEIGHT || Set the dimensions of the viewport (screen or window)
|-
| --shadows/noshadows || Toggle shadows
|-
| --sound/nosound || Toggle sound
|}

## Debugging
{| class="wikitable"
!Option !! Effect
|-
| --cheat||Run in cheat mode
|-
| --debug FLAGS || Show debug for FLAGS (Valid flags are: "all", "main", "sound", 
"video", "wz", "3d", "texture", "net", "memory", "error", "script")
|-
| --debugfile FILE || Log debug output in FILE
|}

## Data

{| class="wikitable"
!Option !! Effect
|-
| --datadir DIR || Attempt to load game data from DIR. Will fall back to default locations if nothing is found.
|-
| --configdir DIR || Set the location of game settings and save games to DIR
|-
| --mod MOD || Enable global modification MOD
|-
| --mod_ca MOD || Enable campaign only modification MOD
|-
| --mod_mp MOD || Enable multiplay only modification MOD
|}

[Category:Manual ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Manual#)
