# New Map Format
[[TOC]]
This page is here to discuss and develop a new map format for Warzone 2100.

## Current proposed Format
Nothing here yet!

But have a look at [http://developer.wz2100.net/ticket/652](http://developer.wz2100.net/ticket/652)
## Outstanding Issues
* Should the format be binary or text? Should it be a single file or multiple files in an archive?
* What extension should the new maps use (something other than ".wz")?
* How will tilesets be managed?
* How should the map specify the tileset, textures, decals, etc?
* Should decals be separated from tilesets?
* How will the colours for the map preview and radar be handled? 
 Should we specify them in the tileset, map, etc?
* How should water be handled?
* How should geometry be specified?
* How will the "level" system (.lev files,) need to be modified to use the new format?
## Resolved Issues
## Terminology
* **Groundtype:** The new terrain renderer uses texture splatting, a groundtype is a single texture representing a unique look of terrain. Water is a special case, the seabed/riverbed is a groundtype but not the water's surface.
* **Tileset:** Prior to 3.0, terrain consisted of tiles with one texture for each tile and a tileset was just a set of these textures. Warzone features 3 terrain styles: Arizona, Rockies and urban, each with their own tileset. With the new terrain rendering, a tileset just specifies groundtypes and the water textures to use for a given terrain style.
* **Decal:** Prior to 3.0, the tilesets contained some tiles featuring special elements (water, roads, craters, etc,) while water tiles are a special case, the special elements in those tiles have been extracted such that they can be applied to any terrain using the new renderer. These extracted elements are called decals.
