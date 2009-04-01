# Cheats in older versions of Warzone

## Mac OS X

### Version 2.0.7

 1. Navigate to the "config" file located in: "Users/(User Home Directory)/Library/Application Support/Warzone 2100" —> config. Replace (User Home Directory) with the name of your home directory.
 1. Make a backup of this file. Right or Control click and go to "Duplicate".
 1. Now right click on the original file and go to "open with" –> Text Edit.
 1. Find the line that says "debugmode=0".
 1. Change "0" to "1". It should now look like this: "debugmode=1"
 1. Save the file and start Warzone.
 1. When playing, hold down "left shift" and "delete" at the same time to go into debug/cheat mode. A message should pop up and say "CHEATS ENABLED". The word "Debug" should also appear at the bottom of the game screen.
 1. Now hit "t" on the keyboard to enter chat mode. Type in the cheat codes & hit return.

### Version 2.0.5

 1. First find the Warzone 2100 application. It should be in the "Applications" folder.
 1. Right click on the Warzone 2100 icon and select "Show Package Contents".
 1. Navigate the folders till you find "warzone2100.sh". It should be in these folders; Contents/MacOS –> warzone2100.sh
 1. Make a backup copy of the file. Right click on the file & go to "Duplicate".
 1. Open the warzone2100.sh file in TextEdit. Right click on the file & go to "Open With –> Other". Then select "TextEdit" from the Applications folder and click on "Open".
 1. You should see this in TextEdit:

```
#!sh
#!/bin/sh

MYDIR=`dirname "$0"`
cd "$MYDIR"
pwd
exec ./warzone2100 --datadir ../Resources/data
```

 1. Now add " --cheat" at the end of the line "exec ./warzone2100 --datadir ../Resources/data". Don't forget to include the space after the "/data".
 1. It should now look like this:

```
#!sh
#!/bin/sh

MYDIR=`dirname "$0"`
cd "$MYDIR"
pwd
exec ./warzone2100 --datadir ../Resources/data --cheat
```

 1. Now save the warzone2100.sh file & start the game.
 1. When playing, hold down "left shift" & "delete" at the same time to go into debug/cheat mode. A message should pop up & say "CHEATS ENABLED". The word "Debug" should also appear at the bottom of the game screen.
 1. Now hit "t" on the keyboard to enter chat mode. Type in the cheat codes & hit return.
