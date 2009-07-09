[[PageOutline]]
# Warzone 2100 Map Editor
## Description
EditWorld is the map editor for [WarzoneWiki:Warzone_2100 Warzone 2100].

It currently is a 32 bit [WikiPedia:Windows Windows] application which is being ported by Giel (aka muggenhor) to the [WikiPedia:wxWidgets wzWidgets] and [WikiPedia:OpenGL OpenGL] libraries to make it run on [WikiPedia:GNU/Linux Linux] and [WikiPedia:Mac_OS_X Mac OS X] as well. A modified version of it was used in creating all the levels for the original game.

Using EditWorld, you can create your own maps for use in the Skirmish and Multiplayer game modes.

A Warzone 2100 map is made up of a height map, a tile map, gateway information, some structures and some optional features. All of these can be edited in EditWorld.
 * The height map is a grid of height values. At one end of the scale is sea level, and at the other the top of the highest mountain in the game.
 * The tile map is a grid of textures. These textures are stretched over the height map so as to provide graphical detail. Using the textures you can create areas of grass, mud, concrete, sand or snow, and then run roads through them.
 * There are three sets of tiles or textures, known as datasets. One dataset exists for each Campaign in the single player game mode. These are not to be confused with technology sets, which are independent of the map on which they appear.
 * Gateway information exists to keep the pathfinding in the game running smoothly.
 * Some of the 3D objects that appear in the game world are known as structures. A good example would be a player building or defensive building (e.g. a heavy cannon hardpoint or wall).
 * Other, non-player 3D objects, such as boulders, buildings, artifacts are known as features.

You can access the **EditWorld32 Manual** here:[http://developer.wz2100.net/wiki/EditWorld32Manual](http://developer.wz2100.net/wiki/EditWorld32Manual)

And useful **Map Making Tutorials** can be accessed through this page:[http://developer.wz2100.net/wiki/EditWorldTutorials](http://developer.wz2100.net/wiki/EditWorldTutorials)

## Source
You can check out the source code for [EditWorld](https://github.com/Warzone2100/old-trac-import/wiki/EditWorld) from Subversion at https://warzone2100.svn.sourceforge.net/svnroot/warzone2100/trunk/tools/editworld or [browser:/trunk/tools/editworld browse] the source in Trac. See log:/trunk/tools/editworld for a __long__ list of changes (just the last hundred or so).

## Recent Changes
[[ChangeLog(/trunk/tools/editworld, 5)]]

### Defects
[[TicketQuery(status=!closed&component=Tools: [EditWorld](https://github.com/Warzone2100/old-trac-import/wiki/EditWorld)&type=defect)]]
### Wishes
[[TicketQuery(status=!closed&component=Tools: [EditWorld](https://github.com/Warzone2100/old-trac-import/wiki/EditWorld)&type=enhancement)]]
### Outstanding Tasks
[[TicketQuery(status=!closed&component=Tools: [EditWorld](https://github.com/Warzone2100/old-trac-import/wiki/EditWorld)&type=task)]]
