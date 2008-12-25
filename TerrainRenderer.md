This page will give a short description of the new terrain renderer.

The terrain is drawn using a technique called texture splatting. The different terrain types are drawn in different passes using additive blending. The edge of a terrain type will fade to black, and the next terrain will fade in from black. This is done using vertex color. Due to the additive blending the sum of the two fading textures is a nice blend.

## [ToDo](https://github.com/Warzone2100/old-trac-import/wiki/ToDo)
 * Allow the terrain height to be modified during the game (for placing structures)
 * Fog is not working (some tiles are lighter)
 * Performance problems for some people
