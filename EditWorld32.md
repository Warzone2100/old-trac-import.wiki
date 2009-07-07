# Warzone 2100 Map Editor 

## Description

[EditWorld](https://github.com/Warzone2100/old-trac-import/wiki/EditWorld) is the map editor for Warzone 2100.

It currently is a 32 bit Windows application which is being ported by Giel (aka muggenhor) to the wzWidgets and OpenGL libraries to make it run on Linux and Mac OS X as well. A modified version of it was used in creating all the levels for the original game.

Using [EditWorld](https://github.com/Warzone2100/old-trac-import/wiki/EditWorld), you can create your own maps for use in the Skirmish and Multiplayer game modes.

A Warzone 2100 map is made up of a height map, a tile map, gateway information, some structures and some optional features. All of these can be edited in [EditWorld](https://github.com/Warzone2100/old-trac-import/wiki/EditWorld).

    * The height map is a grid of height values. At one end of the scale is sea level, and at the other the top of the highest mountain in the game.
    * The tile map is a grid of textures. These textures are stretched over the height map so as to provide graphical detail. Using the textures you can create areas of grass, mud, concrete, sand or snow, and then run roads through them.
    * There are three sets of tiles or textures, known as datasets. One dataset exists for each Campaign in the single player game mode. These are not to be confused with technology sets, which are independent of the map on which they appear.
    * Gateway information exists to keep the pathfinding in the game running smoothly.
    * Some of the 3D objects that appear in the game world are known as structures. A good example would be a player building or defensive building (e.g. a heavy cannon hardpoint or wall).
    * Other, non-player 3D objects, such as boulders, buildings, artifacts are known as features. 

You can access the **EditWorld32 Manual** here:[http://developer.wz2100.net/wiki/EditWorld32Manual](http://developer.wz2100.net/wiki/EditWorld32Manual)

And useful **Map Making Tutorials** can be accessed through this page:[http://developer.wz2100.net/wiki/EditWorldTutorials](http://developer.wz2100.net/wiki/EditWorldTutorials)

## Source

You can check out the source code for Edit World from Subversion at https://warzone2100.svn.sourceforge.net/svnroot/warzone2100/trunk/tools/editworld or browse the source in Trac. See log:/trunk/tools/editworld for a long list of changes (just the last hundred or so).

## Recent Changes

**[6886] by gerard_ on 03/21/09 01:53:00**

Set svn:eol-style native and convert the line endings to \n. This is to make sure Git on Windows does not complain when autocrlf and safecrlf are set.

**[6832] by gerard_ on 03/11/09 12:51:40**

Fix some spelling errors in debug messages and comments. Patch by Paul Wise <pabs3>.

**[6617] by devurandom on 02/10/09 19:01:48**

Bump copyright

**[6545] by muggenhor on 01/11/09 21:49:43**

Convert OpenDocument documents shortcuts.odt and todo.odt to reStructuredText (easier to edit and view)

**[5492] by muggenhor on 07/11/08 13:48:18**

Modify the 'forward declaration name' of COMPONENT_TYPE for Edit World to still match that of Warzone itself, which got changed in [5485]

**[4539] by muggenhor on 04/07/08 16:33:53**

Recreate the Edit World project and workspace

## Defects

No results

## Wishes

No results

## Outstanding Tasks

**#4** Port [EditWorld](https://github.com/Warzone2100/old-trac-import/wiki/EditWorld) to wxWidgets
