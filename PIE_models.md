[stub]

When creating models, keep in mind that each tile is 128x128 units, and scale the model accordingly. All new models should only use triangle faces.

You can currently contribute PIE models by either using the PIEslicer tool (only available on Windows), [PieToaster](http://svn.gna.org/svn/warzone/trunk/tools/pietoaster/), or Blender using the Blender PIE plugin. It may still be possible to use 3DSMax with the 3DSMax plugin from the original source release. Let us know if you get this working. (There also exists a pre-alpha version of a [3DS to PIE converter](http://svn.gna.org/svn/warzone/trunk/tools/conversion_tools/3ds2pie.c).)

You can download PIEslicer here: http://www.angelfire.com/falcon/stratadrake/utils/

Here are a number of old but useful tutorials on how to use PIEslicer: http://docs.wz2100.net/utilities/notyet.html

You can find the Blender plugin in the SVN repository at trunk/tools/blender

Blender plugin is located here: http://svn.gna.org/svn/warzone/trunk/tools/blender/

You should take a look at the detailed explanation of the [PIE format ](https://github.com/Warzone2100/old-trac-import/wiki/PIE_format#), so you know what the format itself supports and what not.

## Textures

You can add support for one of two kinds of dynamic content in your model: Animation or team colours. Both are specified the same way in the texture itself - by horizontally duplicating the image. For animation, each duplication represents one frame of animation. For team colours, there should be eight versions of the image in total, each in a player colour.

Here is an example of animation frames (cyborg feet):

![animation-example.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Image/animation-example.png/animation-example.png)

Here is an example of team colours (cyborg upper bodies):

![Teamcolour-example.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Image/Teamcolour-example.png/Teamcolour-example.png)

Team colours should always ben coloured in the colours and order shown below (and above):

![Team-colours.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Image/Team-colours.png/Team-colours.png)

## Animation

PIE files support animation. There are two kinds of animation - texture animation as described above, and model animation. The only model at the moment that uses model animation is the oil derrick. Model animation defines multiple meshes (levels, as defined in the PIE format) that may interact with each other. Exactly how texture animation and model animation work is specified in animation files with the extension ".ani", and these are interpreted with a flex and bison script. The .ani file describes changes to position, rotation and scale for each mesh for each defined key frame, although scale is not used. There is no support for joints or bones.

## Grim recommends:

There is no etched in stone limit but I try for these:

#### Polygon limits
 * Bodies: under 100
 * Propulsion: under 256
 * Weapons: under 100

#### Texture resolution
One 256x256 texture map for each model.

[Category:Modding ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Modding#) [Category:Development ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Development#)# Attachments

- [page-24-fx.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/PIE_models/page-24-fx.png)
