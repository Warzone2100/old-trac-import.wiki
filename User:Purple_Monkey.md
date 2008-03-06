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

## Debugging
{| class="wikitable"
!Option !! Effect
|-valign="top"
| <tt>--cheat</tt>||Run in cheat mode
|-valign="top"
| <tt>--debug FLAGS</tt> || Show debug for FLAGS (Valid flags are: "<tt>all</tt>", "<tt>main</tt>", "<tt>sound</tt>", 
"<tt>video</tt>", "<tt>wz</tt>", "<tt>3d</tt>", "<tt>texture</tt>", "<tt>net</tt>", "<tt>memory</tt>", "<tt>error</tt>", "<tt>script</tt>")
|-valign="top"
| <tt>--debugfile FILE</tt> || Log debug output in FILE
|}

## Data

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
