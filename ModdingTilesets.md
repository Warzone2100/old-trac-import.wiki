[[TOC]]

# Modding Tilesets

This article covers the procedure of making new terrain textures and tilesets for Warzone 2100 v3.1+. Note that we aren't really adding new tilesets; we can only replace the existing ones. See also [[ModdingTutorial]] for the general tips about modding. 

**NOTE:** All the textures you put inside your mod *must* be saved either as 32-bit PNG files or as 8-bit palletted PNG files. 8-bit greyscale files make the game crash.

----

## Replacing Textures

The easiest thing you can do to get custom terrain is replace the textures used by the old terrain. For example, if you have painted a new arizona concrete texture and want to replace the in-game texture with your new texture, all you need to have in your mod .wz file is this texture placed into the /texpages/ folder. If you want to replace two or three or all textures, add them to the same folder, looking up the correct filename for them in the texpages folder of base.wz.


The complete list of files in a mod that replaces two in-game textures may look as follows:
```
/texpages/page-84-tiles-arizona.png
/texpages/page-87-mud-arizona.png
```

----

## Replacing Decals

You can replace the decals in a similar manner (textures that are rendered exactly as placed by the map maker, rather than stretched and blended by the new terrain renderer, like craters, roads, and, since 3.1 beta11, cliffs). But you need to be aware of the fact that every decal is stored in four different variants: 16x16, 32x32, 64x64, 128x128. The variants with less quality are chosen by the game to paint distant decals. So you would need to replace all four variants. 

One more caveeat with decals is that the game actually doesn't make use of 

The complete list of files in a mod that replaces three urban (2 in tertilesc2hw stands for urban) decals may look as follows:
```
/texpages/tertilesc2hw-16/tile-18.png
/texpages/tertilesc2hw-16/tile-45.png
/texpages/tertilesc2hw-16/tile-46.png
/texpages/tertilesc2hw-32/tile-18.png
/texpages/tertilesc2hw-32/tile-45.png
/texpages/tertilesc2hw-32/tile-46.png
/texpages/tertilesc2hw-64/tile-18.png
/texpages/tertilesc2hw-64/tile-45.png
/texpages/tertilesc2hw-64/tile-46.png
/texpages/tertilesc2hw-128/tile-18.png
/texpages/tertilesc2hw-128/tile-45.png
/texpages/tertilesc2hw-128/tile-46.png
```

### Marking Tile Numbers As Decals

Suppose a certain tile number is not a decal and you want to turn it into a decal, or vise versa. To do that, have a look at "/tileset/*decals.txt" file, where "*" is one of arizona, urban, or rockie. It lists all decal tile numbers. The number on the first line is the number of decals listed; you need to update it every time you add or remove decals to/from this list. 

The complete list of files in a mod that adds one new rocky mountains decal may look as follows:
```
/texpages/tertilesc2hw-16/tile-00.png
/texpages/tertilesc2hw-32/tile-00.png
/texpages/tertilesc2hw-64/tile-00.png
/texpages/tertilesc2hw-128/tile-00.png
/tileset/rockiedecals.txt
```

### Batch Image Processing

It takes a lot of work to downscale each decal you want to replace three times, so different sorts of batch image processing tools start becoming handy. Here is an example of using the ImageMagick 'convert' tool as a part of unix shell script that takes the decal images from the src/ folder, quickly downscales them to all necessary sizes, and puts them into the folder suitable for arizona landscape. 

```
for i in `ls src`; do for j in 16 32 64 128; do
        convert -resize $j src/$i PNG32:texpages/tertilesc1hw-$j/$i
done; done
```

The "PNG32:" thing assures that the output image is PNG32 even if the input is greyscale.

----

## Sky Boxes

Replacing skyboxes is the similar to replacing textures. The only problem is that urban and rocky mountains both share the same sky box in the base game. So if you want to replace the urban sky, you will end up replacing the rocky mountains sky as well.

The complete list of files in a mod that replaces arizona skybox looks as follows:

```
/texpages/page-25-sky-arizona.png
```

### WRF Files

If you want to replace the rockies sky without replacing the urban sky, you'd need to understand the concept of the *wrf files*. Each .wrf file stores the list of files to be loaded into the video memory. The video memory is sort of "made of pages", and only one texture image can be placed into every page; this page is picked by the "page-xxx-" prefix of the file names. What textures are loaded for every tileset is controlled by the vidmem.wrf (arizona), vidmem2.wrf (urban) and vidmem3.wrf (rockies) files in the /wrf/ directory.

**NOTE:** Campaign and skirmish/multiplayer use different sets of wrf files that have the same name! Files in base.wz are for campaign, while files in mp.wz are for skirmish/multiplayer. If your mod includes wrf files, you need to make your users aware whether this mod is for campaign or skirmish; you can no longer make it work in both cases.

Different skyboxes use the same page number, because only one will be loaded at a time anyway. The exact file is mentioned in vidmem*.wrf: 
```
...
file		TEXPAGE	"page-25-sky-urban.png"
...
```

Thus, if you want a separate sky for rocky mountains, you need to add a new file "page-25-sky-rockies.png" (the filename may be different, as long as it starts with "page-25-" and doesn't touch existing "page-25-" files), and then add the vidmem3.wrf file to your mod with the above line updated as follows:
```
...
file		TEXPAGE	"page-25-sky-rockies.png"
...
```

The complete list of files in a mod that replaces rocky mountains skybox may look as follows:
```
/texpages/page-25-sky-rockies.png
/wrf/vidmem3.wrf
```

If you want to replace the urban skybox without touching the rockies skybox, you can't unfortunately call it "page-25-sky-urban.png" because it is the texture that will still be used by the rockies skybox. You'd need to pick a different name and adjust the vidmem2.wrf file accordingly.

### Replacing Water

You can replace page-80-water-1.png and page-80-water-2.png to change the color of water. This affects all tilesets. To change only one tileset, use the same trick with wrf files that we used with the skyboxes: just make different filenames with the same page number and update vidmem*.wrf files to use the new texture.

----

## Re-using textures from different tilesets

Suppose you want to make a new tileset without adding any new textures, but by only re-using existing textures. This will make the mod fairly lightweight. 

For instance, you may want to replace the arizona red sand texture with rocky mountains dirt texture. Then you do the following.

First of all you need to load the alternate texture into video memory. Add the corresponding line from vidmem3.wrf to vidmem.wrf. You can also remove the original texture mention from vidmem.wrf.

Your mod's vidmem.wrf may now look like this: 
```
...
file		TEXPAGE	"page-82-yellow-sand-arizona.png"
file		TEXPAGE	"page-107-brown-earth-rockies.png"
file		TEXPAGE	"page-84-tiles-arizona.png"
...
```

Now the page number has changed, but the game still looks for the red texture on page 83, which is now empty. To help the game find the new texture, update the tileset/tertilesc1hwGtype.txt ("1" stands for Arizona, use "2" for rockies and "3" for urban) file: 
```
...
a_yellow,page-82,6.4
a_red,page-107,5.0
a_concrete,page-84,5.0
...
```

Note that you only mention page numbers in this file, not texture names.

That's it, that's all we need. The complete list of files in a mod that replaces some arizona textures with some other existing textures may look as follows:
```
/tileset/tertilesc1hwGtype.txt
/wrf/vidmem.wrf
```

Of course you can now easily make a mod that both adds and re-uses textures. 

### Texture scale

The third number in tertilesc*hwGtype.txt is the texture *scale*. You can increase it to upscale the texture or decrease it to make it crisper (and more tily). You may like to check out what was the scale of the new texture in its "native" tileset (tertilesc3hwGtype.txt). In our example it used to be 3.5. So the final tertilesc1hwGtype.txt may as well look as follows: 
```
...
a_yellow,page-82,6.4
a_red,page-107,3.5
a_concrete,page-84,5.0
...
```

### Cliff Problems

You can't really use this technique to use different sorts of cliff textures on your map. The problem arizes when you need to tell the renderer to treat extra textures as cliffs, that is, to spread it fluffily and widely rather than compete with other tile types.

----

## Adding New Terrain Types

Suppose you want to use all textures of the arizona tileset, but still paint a part of your map with urban or rocky mountain textures, or completely new hellokitty textures you just made. This may make sense in a map-mod where you deliberately carefully add support for the more varied terrain.

First of all, you need to make sure all the textures you use are placed into /texpages/ folder and loaded into the proper vidmem*.wrf file on separate pages, as shown in the examples above. 

Now you take your tertilesc*hwGtype.txt file and add a new line to it. You should pick an internal name for the new sorts of terrains you add (eg. a_hellokitty in our example). You should also update the number on the first line of this file that represents the number of terrains listed below in this file. Your new tertilesc1hwGtype.txt may look as follows: 
```
tertilesc1hw,9
a_hellokitty,page-666,4.8
a_yellow,page-82,6.4
a_red,page-83,5.0
...
```

You also need to mention the new terrain type in /tileset/*_enum.txt, where "*" is one of arizona, urban, or rockie. In this file you also need to update the line count on the first line, and you don't care about line order. Your new arizona_enum.txt file may look as follows: 
```
arizona_enum,9
a_hellokitty
a_red
a_cliff
...
```

The terrain type of different tile numbers is described in the /tileset/*ground.txt, where "*" is one of arizona, urban, or rockie. The first line of this file mentiones the amount of different tiles in the tileset. Each of the lines below describes the terrain type in each of the four angles of every tile. 

You can add new tiles to this list or sacrifice some of the existing tiles for using with the new terrain. The new lines may look as follows:
```
...
a_hellokitty,a_hellokitty,a_hellokitty,a_hellokitty
a_hellokitty,a_sand,a_hellokitty,a_sand
...
```

Once you're done with this file, you have your mod ready. 

The complete list of files in a mod that adds new hellokitty terrain type and texture to arizona tileset may look as follows:
```
/tileset/arizona_enum.txt
/tileset/arizonaground.txt
/tileset/tertilesc1hwGtype.txt
/texpages/page-666-hello-kitty.png
/wrf/vidmem.wrf
```

### Radar Colors

If you changed a lot in tileset, and especially if you added new tile numbers, they may fail to look right on the minimap. To fix that, use the corresponding /texpages/tertilesc*hw.radar file.
