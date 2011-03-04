[[TOC]]

# Mapping Tips

This is a (unfinished) collection of tips and tricks that might help you to make beautiful maps quickly and efficienly. 

----

## Map editors

[FlaME](http://forums.wz2100.net/viewtopic.php?f=5&t=5309) seems to be the easiest choice so far; this guide is mostly FlaME-specific. You may also consider using [[EditWorld]]. 

Unfortunately, both of them run only on Windows. FlaME can be run in VirtualBox, but no success of running it under wine or mono is reported yet. There [was](http://forums.wz2100.net/viewtopic.php?f=5&t=4630&start=292) an earlier version of FlaME that worked on linux and MacOS via mono, but it's outdated and has several bad bugs. There is also an [unfinished project](http://sourceforge.net/projects/wz2100mapeditor/) of a cross-platform map editor in Qt.

----

## Map making plan

This guide is a collection of hints you'd like to hear on specific stages of making a map. You can go through these stages in different order, but here is one of the ways that looks convenient and effective.

0. Have some plan of the map in your mind.
1. Paint a rough heightmap. On this point, you fix the location of all cliffs and ramps on the map, but you're free to revise the hills later.
2. Import heightmap into FlaME, choose tileset, fill the map with a some default terrain and paint the cliffs. 
3. You can already test the map at this point, by putting a couple of players on it, compiling it and running the game. You can see if the cliffs are painted correctly, measure the distances, etc.
4. Add some eyecandy, like more beautiful textures and decals, and some oil resources and scavengers. 
5. Also add player bases. If you're making a symmetric map, player bases should be added last; otherwise, it's ok to mix this phase with the previous one. 
6. Add a few random hills to the heightmap to make it a bit more varied, senseful, and, actually, beautiful as well. It's fine to delay this phase as much as you want. 
7. Test how AI players behave on the map. Add some gateways, so that they knew where to build defenses. 

----

## Heightmaps

A heightmap is a grayscale bitmap (image), the color of each point of which represents the height of particular map vertex: the light pixels are higher than the dark ones. Even though FlaME includes tools for height painting, using an external image editor and then importing the heightmap into FlaME usually turns out to be much more convenient, since little map editor will always lack features when compared to a full-featured image editor. But built-in height tools are still useful when you just need to quickly adjust a few tiles. 

[GIMP](http://www.gimp.org/) is a good free image editor. You may also consider using a vector image editor like [Inkscape](http://inkscape.org/) for raw sketches. 

After you're done with the image, just import it into the FlaME. It should be in .PNG or .BMP format. When you want to modify the heightmap, you can either use built-in tools or export the heightmap back into .BMP file and then re-import it. 

### Off-by-one tips and tricks

The first thing you should know about heightmaps is that a NxN pixel heightmap creates an (N-1)x(N-1) map. This is because the heightmap's pixels don't represent the height of tiles, but of their vertices (of their top left vertex, to be exact). This image is supposed to clarify it:

![http://i53.tinypic.com/2nsnp4y.png](http://i53.tinypic.com/2nsnp4y.png)

This is especially important in the case you're trying to make a **symmetric** map. In this case, you should explicitly add a one pixel wide line on the right and bottom of the heightmap. The following image is a perfectly symmetric heightmap; it's 97x97, so the map will be 96x96 tiles, and the black borderline on right and bottom is a necessary part of it. Without it, the borders of the map would have been unfair, giving the top left player more space to build. The image is 2x zoomed for conveinence.

![http://i56.tinypic.com/107uafq.png](http://i56.tinypic.com/107uafq.png)

Another issue you should be aware of is that canyons and walls you paint on the heightmap will be one tile narrower than you actually see. 

![http://i51.tinypic.com/2nk8h1d.png](http://i51.tinypic.com/2nk8h1d.png)

### [=#provisional Provisional heightmap technique]

The FlaME's cliff brush automatically finds tiles suitable for cliffs by analyzing the heightmap. But it is not perfect; if you paint a very complicated heightmap with a lot of noise, even a human won't be sure where the cliffs are supposed to be on it. Thus, it is a good idea to create a simplier version of the heightmap especially to simplify the cliff painting process. Once you have such a heightmap, you can paint the whole map's cliffs with one click ([#cliffs see below]). After cliffs are fixed, you can work more on the heightmap, adding more little hills and pits that don't need cliffs around them.

Here is an example illustrating this technique. The images are 2x zoomed for conveinence.

![http://i55.tinypic.com/30ng954.png](http://i55.tinypic.com/30ng954.png)

----

## Brushes and cliffs

Even though all textures can be painted manually, FlaME's "Terrain painter" tab provides an excellent set of brushes that greatly simplify texture painting. But they can be a bit confusing, because of limitations of the game engine, especially of the original terrain renderer. 

The main problem is that you can't paint any terrain on any terrain. That is, there is no way of painting snow on top of concrete in the Rocky Mountains tileset, because the transition tiles from concrete to snow are missing in game, and thus in FlaME. 

[=#cliffs The easiest way] to paint the map is to start with filling it with some default terrain type, and then use an extremely-big cliff brush to paint all cliffs on it with one click, like on the picture below. The cliff brush is not perfect, so you'd have to fix a few tiles manually (for example, by trying different angle value on each tile), but it's pretty easy anyway (especially if a [#provisional provisional heightmap] is used). 

![http://i52.tinypic.com/103tu7d.png](http://i52.tinypic.com/103tu7d.png)

But for this trick to work, the default terrain should support painting cliffs on it. This works with red sand of Arizona, grey ground of Urban, and you can choose from gravel, gravel snow and snow in Rockies. 

Below is a little set of hints on using brushes in different tilesets. **Note:** this situation changes dramatically with the introduction of the new terrain renderer. New-renderer-specific texturing will be discussed later.

### Arizona

The main problem of Arizona tileset is that there's no terrain that supports transition to both water and cliffs. You can only paint cliffs on red, but you can only transition to water from sand or green. Thus, if you want to paint transitions perfectly, the tanks will always be able to pass between the cliff and the water.  But in fact you shouldn't really try to be perfect, especially on this tileset; it's not too bad if red-to-sand transition near the cliff will be a little sharp, and you only need to have this on a couple of tiles at most; but this will require some manual work. 

Red is obvious choice for default terrain. It is also the only terrain that supports concrete and roads (and tracks). 

Also, there are no three-way transitions between red, sand and yellow, even though all pairwise transitions are good enough. Still, yellow and sand colors are very similar, and the eye doesn't notice a lack of a few transitional tiles between them, so in fact it's possible to mix them. The screenshot below is taken on a stock map, Startup; you can easily see cheap yellow-to-sand transitions here.

![http://i54.tinypic.com/2emd0zt.jpg](http://i54.tinypic.com/2emd0zt.jpg)

Also, don't forget about brown-to-sand and brown-to-yellow. They can look really great. 

Transitioning sand-to-green-via-brown-near-water is also possible, but requires manual texturing. 

### Urban

The urban landscape seems to be the most complicated of all, for it offers a lot of space for manual texturing. Still, brushes are pretty friendly with it. 

Cliffs can only be painted on grey. Grey can also transition to water and supports roads and concrete, so it's an obvious choice for the initial filling. Still, later, with manual texturing, you will be able to paint more different types of cliffs. Water can also be put inside concrete, and too bad there are no three-way grey-concrete-water transitions. 

Roads can be painted almost everywhere, but sometimes the road ending tiles are missing (eg, on concrete). 

Many colorful terrain types are available here, easily mixable. The orange can be transitioned to almost anything. 

### Rockies

The best thing about rockies tileset is the ability to smoothly connect any two of the three different terrain types - gravel, gravel snow and snow - using cliffs. You don't even need any manual texturing for this; you just make cliff first, and then, for example, paint snow brush on the top and gravel brush on the bottom:

![http://i56.tinypic.com/28w1d8k.jpg](http://i56.tinypic.com/28w1d8k.jpg)

Three-way transitions between cliffs and any two of these three snow densities are unavailable, but you see the picture below for possible workarounds (this sometimes requires manually fixing the direction of a few tiles).

![http://i54.tinypic.com/28la0ax.jpg](http://i54.tinypic.com/28la0ax.jpg)

The water can be painted on grey and on grass. So, gray supports both water and cliffs; it is an obvious choice for default terrain, unless you have something very specific in mind. Unfortunately, three-way water-grey-grass transitions are unavailable. 

Thus, when your heightmap is just finished, and you see your map in FlaME for the first time, it's most likely all dull and gray. In fact, you'll hate your Rockies map until it's almost finished; it's all right, no need to worry about it. 

Roads and concrete can only be painted on dirt. 

Much like in Arizona, you can be a little slack about 3-way transitions between gravel, grass and dirt. 

----

## Manual texturing

Manual texturing is modifying map tile-by-tile using the "Textures" tab. You should only use this to do things that are impossible with the brushes provided by the "Terrain painter" tab. The "Textures" tab can be used to both break the tileset rules and make use of the tileset's extra features. 

This tab also allows you to reassign tile types. This means that you can make, for example, all crater tiles to be considered to be cliffs, and thus become unpassable and unbuildable. There are other tricks you can do with it as well. To see the current tile types, use the "Display tile types" checkbox at the bottom of this tab.

For convenience, in this text we will refer to the tiles by their numbers. To see the tile numbers, use the "Display tile numbers" checkbox.

This is how the "Textures" tab should normally look with all info shown:

![http://i51.tinypic.com/51aidt.png](http://i51.tinypic.com/51aidt.png)

Every time you finish with any major manual texturing, you should use the "Reinterpret terrain" button, so that FlaME brushes were aware of the changes you made; you can also use this button when you're importing a compiled (*.wz) map, so that brushes could work on it.

The manual texturing tradition of classic Warzone 2100 maps (like campaign maps, or skirmish maps included with the game) is rather complicated and, in fact, easier observed than explained. Still, this section is supposed to give you a few hints about how this can be done. 

### Arizona

Arizona tileset has an excellent support for craters. They can be placed on red, yellow, brown and green (the yellow crater looks well both on yellow and sand), and double craters can be placed on yellow/sand and red. To make 2x2 crater painting easy, disable the "Randomize" checkbox; but don't forget to enable it when painting 1x1 craters, or all your craters will look identical. Of course, you can manually rotate them later. Rotating 2x2 craters can also be done by copy-paste'ing. 

Arizona tileset also offers a diagonal cliff tile (that is, tile No.18), that can be used for connecting three-way cliffs; even though the cliff brush doesn't use this tile, it should be used in quite a few places to make mountains look properly:

![http://i51.tinypic.com/2hci05l.jpg](http://i51.tinypic.com/2hci05l.jpg)

When painting cliffs, you should always try to make the stripes of the cliff texture parallel to the gradient of the heightmap. This is true for this diagonal cliff tile too. 

Tile No.18 can also be used for painting the whole mountain with cliff texture; the latter is a bit non-canon (not used on stock maps) and doesn't look very well in FlaME, but looks nice and curious in-game:

![http://i55.tinypic.com/2ln8zlt.jpg](http://i55.tinypic.com/2ln8zlt.jpg)

With tiles No.13 and No.30 you can make sand-to-green transitions at the coast. 

![http://i54.tinypic.com/2ns4ai1.jpg](http://i54.tinypic.com/2ns4ai1.jpg)

Tile No.37 can help you in connecting roads and tracks, even though road and track painting tools are unaware of it; but even when you don't place tracks nearby, this tile can help you make your road look a bit dusty. Another nice way of making dusty roads is breaking them from time to time. You should  also consider using tiles No.60 and No.61: they are usually painted near roads, parallel to them, making the road more bright and sunken. Here is an example of a well-painted road (from the Startup map again):

![http://i55.tinypic.com/2im5oic.jpg](http://i55.tinypic.com/2im5oic.jpg)

Last but not least, the red sand itself can be made pretty varied. For example, tiles No.44 and No.74 are rather different from other red tiles.

### Urban

The urban tileset seems to offer a lot of different special tiles that were never implemented in brushes. It has a lot of usual  decals (like tiles No. 1, 20, 21, 28, 32, 48, 52, 59, etc.) and an average support for craters (note the 2x2 blue crater available here; also have a look at this crater on road, tile No.62; also, dust on road in tiles 47 and 53), this tileset includes quite a few special tiles to paint several types of *concrete*; so, even though you don't have any diagonal cliff tiles, tracks and many different three-way transitions, urban landscape offers a huge space for creativity in manual texturing process. Here's a typical urban concrete from UrbanDuel map; you can learn a lot simply by looking at this little picture:

![http://i51.tinypic.com/5kq146.jpg](http://i51.tinypic.com/5kq146.jpg)

Here you can see dark concrete (tiles No. 11, 12 and 18) and large concrete tiles (tile No. 74, used in collaboration with No. 61). 

Don't be afraid of putting too many decals in urban, because here's the first thing you see in the first beta mission of the campaign: 

![http://i54.tinypic.com/qpkoc7.jpg](http://i54.tinypic.com/qpkoc7.jpg)

Even more curious is the way you can use special concrete tiles to paint *cliffs*. For example, in several places in campaign, you can see extra-large concrete tile (No. 19) to be used as a cliff tile, like on the picture below; this requires reassigning tile types, because this tile is passable by default. 

![http://i55.tinypic.com/2w3apzt.jpg](http://i55.tinypic.com/2w3apzt.jpg)

Even though it is non-canon, tiles No. 54 and 80 can look good as concrete cliffs too. Even though tile No. 61 is usually used as a flat tile, even it may look good as a diagonal concrete wall. Here is an example: 

![http://i51.tinypic.com/2cd7i8p.jpg](http://i51.tinypic.com/2cd7i8p.jpg)

### Rockies

----

## Features

### Arizona

### Urban

### Rockies

----

## Bots and gateways

----

## Most common map errors

----

## Map design tips

----

## Making maps for v3.0+

### Arizona

### Urban

### Rockies



TODO: Finish this# Attachments

- [103tu7d.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/MappingTips/103tu7d.png)
- [107uafq.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/MappingTips/107uafq.png)
- [2nk8h1d.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/MappingTips/2nk8h1d.png)
- [2nsnp4y.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/MappingTips/2nsnp4y.png)
- [30ng954.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/MappingTips/30ng954.png)
- [51aidt.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/MappingTips/51aidt.png)
- [gateways.jpg](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/MappingTips/gateways.jpg)
- [huts.jpg](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/MappingTips/huts.jpg)
- [newtiles.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/MappingTips/newtiles.png)
- [offby1_newr.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/MappingTips/offby1_newr.png)
