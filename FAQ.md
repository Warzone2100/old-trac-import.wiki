## My Warzone is running very slowly, why? How can I fix it?

Two things could be wrong:

1. You are running with shadows turned on, and your computer can't handle it.

A: Press alt+s in-game or start warzone with the '--noshadows' flag to turn off shadows.

2. OpenGL is running with software fall-back (if the main-menu is slow too).

A: Get the latest and greatest driver for your video card. On Linux, you might have to install the non-free driver for your card.

## How do I change the screen resolution?

**On Linux:**

Changing the resolution can be done in a similar manner with the '--resolution' startup flag:

 $ warzone2100 --resolution 1280x1024

**On Windows:**

Change your shortcut to Warzone to something like this:

 "C:\Program Files\Warzone 2100_205_rc1\warzone2100.exe" --resolution 1280x1024

Remember to change the path to match you current installation.

**On Macintosh (WZ v2.0.7):**

 * Navigate to the “config” file located in: Users/(User Home Directory)/Library/Application Support/Warzone 2100 —> config. Replace (User Home Directory) with the name of your home directory.
 * Make a backup of this file. Right ( or Control ) Click & go to “Duplicate”.
 * Now right click on the original file & go to “open with” –> Text Edit.
 * Find the lines that say “width= ”, “height= ”.
 * Change the values for the width & height to match your screen resolution (Width x Height). To find your resolution go to the “System Preferences –> Displays” setting.
 * Now save the “config” file & start Warzone!

You can pretty much change the resolution to any value you like, but anything above 800×600 is recommended. Make sure that your graphics card and monitor support the resolution.

(for more flags look at [Command Line Options ](https://github.com/Warzone2100/old-trac-import/wiki/Command_Line_Options#))
