[[PageOutline(2-3)]]
# PIE 2

## Description

The PIE format is a custom model format created by Pumpkin.

This (incomplete) specification of PIE2 describes the parts used in Warzone 2100 2.0.

## Specification (incomplete)

### PIE / TYPE

You always start the file with

  PIE 2
TYPE 200

This indicates the version number (2) and type (200 - textured model) of the file. The type should be 200 for textured models, and 10200 for texture models with a team colour mask texture. In this case, there should be a 'page-N_tcmask.png' texture to go with the model's ordinary texture.

### TEXTURE

  TEXTURE 0 page-7-barbarians-arizona.png 256 256

This sets the texture page for the model. The first parameter (the zero) is ignored. The second gives you the filename of the texture page, which must end with ".png". The third and fourth parameters give the size of the texture, which are also ignored, since we can just read that info from the texture page itself. Nevertheless, fill them out with the correct values for backward compatibility. You can leave this line out entirely, if you do not wish to use a texture. Why someone would want to do that, is another question entirely. Note also that the exact texture page file may be modified by WRF files during level loading, so that the texture matches the tileset.

### LEVELS

  LEVELS 1

This gives the number of meshes that are contained in this model. Each mesh can be animated separately in ANI files.

### LEVEL

  LEVEL 1

This starts the model description for mesh 1. Repeat the below as necessary while incrementing the value above as needed.

### POINTS

  POINTS n

This starts a list of vertex coordinates (points) that is *n* lines long. On each following lines, indented by a tab, should follow three space separated integer values giving the x, y, and z coordinates, respectively. The Y axis denotes the "up" direction.

### POLYGONS

  POLYGONS n

This starts a list of polygon faces. As above, each line should be indented with a tab. Each line contains the following information (flags) (points) (texture animation) (texture coordinates). Let's go through them.

** Flags **
The flags are in hexadecimal notation.
 * +200 means the polygon is textured. If this is set (and it usually is) you must include a texture data block.
 * +2000 means that the polygon is not to be culled on its back side. (Should work for 2.3 and prior, but is obsolete for 3.1. Use 'simplipie' ([source:tools/conversion/simplipie.c@master) tool to fix any issues that are caused by this change).
 * +4000 means the polygon's texture has a team colour or animation frames available. If this is set, you must include an animation data block as described below.
 * There are other flags defined in the original Warzone source code, but they are obsolete and unused.

Other flags:

** Points **
 * First add the number of points for this polygon. For all new models, this should be a triangle (3).
 * Then follows a list of indexes to the points list above; the indexing starts at zero.

** Texture animation **
 * If the +4000 flag is set, provide the following sequence of information:
 * First add the number of texture animation or team colour images provided. For team colour, it is always 8.
 * Second add the playback rate. The units are game ticks per frame (effectively millisecond per frame), and appear to be used exclusively for animating muzzle-flash effects.  Unfortunately, the default value is typically '1' which is far too rapid to actually see the muzzle-flash animating. :(
 * Third add the x and y size (width and height) of the animation frame.  **The x value cannot be zero** - if you want a texture animation to scroll vertically instead of horizontally, specify a width of 256.

** Texture coordinates **
 * If the +200 flag is set (and it almost always is), provide two texture coordinates (u and v) for each point.  Thus, the list will be twice as long as the number of points in the polygon. The coordinate is given in a 0...256 range (for legacy reasons).

### CONNECTORS

  CONNECTORS n

This starts a list of connectors for the model. These are used to place and orient other components with this one. For each line following this, you should indent by a tab, then give the x, y, and z coordinates of a connector. Note that unlike point coordinates, here Z denotes "up."

Not every model requires a connector; the meaning of each connector is special and hardcoded, but generally speaking:

* PIE models representing vehicle chassis should have two connectors: Connector 1 identifies the turret location for ground vehicles, while connector 2 identifies the turret location for VTOL weaponry.  (Note that VTOL weapon turrets are oriented upside-down with respect to ground turrets; this is part of the rendering process and is not actual model geometry.)
* Likewise, PIE models representing structures may have one connector indicating where to place a sensor or weapon turret.
* Turrets themselves, weapon or otherwise, are actually assembled from two separate PIE files - one represents the base mount and one represents the muzzle.  Of these two:
* The turret base mount may have one connector indicating where the turret muzzle is located, however this appears to be respected only for cyborg weaponry (where the "turret base" is the cyborg torso graphic, and the "turret muzzle" is the side-mounted weapon graphic).  Turret muzzles on vehicles and structures are both located with respect to the chassis/structure connector, ignoring any connectors present on the base mount.
* Turret muzzles should have one connector on their business end to indicate where the muzzle-flash graphic is displayed while the weapon is firing.


# PIE 3

## Description

After the release of 2.3, the PIE format was changed, and this format was called PIE 3.

### PIE

  PIE 3

The first line specifies the version number (3) and MUST read like that.

### TYPE

  TYPE X

This indicates the type of the file through a hexadecimal combination of flags. The following values can be used:
 * 0x00200  - Reserved for backward compatibility.
 * 0x01000  - Specifies that the model should not be stretched to fit terrain. For defensive buildings that have a deep foundation.
 * 0x10000  - Specifies the usage of TCMask feature (Replacement for the old team coloration methods. Check ticket #851).

### TEXTURE

  TEXTURE 0 page-7-barbarians-arizona.png 0 0

This sets the texture page for the model. The second value gives you the filename of the texture page, which must end with ".png". The PIE file MUST contain exactly one TEXTURE line. The filename MUST only contain [a-zA-Z0-9._\-]. The file name SHOULD start with "page-NN-" for correct handling of dynamic texture replacement. The first, third and fourth values are ignored, and should be zero.

### NORMALMAP

  NORMALMAP 0 page-7-barbarians-arizona_normal.png 0 0

Optional. As above, but this sets the normal map texture page for the model.

### SPECULARMAP

  SPECULARMAP 0 page-7-barbarians-arizona.png 0 0

Optional. As above, but this sets the specular map texture page for the model.

### SHADERS

  SHADERS 2 vertex.vert fragment.vert

Optional. Create a specific shader program for this model. The number '2' is not parsed but should always be '2'.

### LEVELS

  LEVELS 1

This gives the number of meshes that are contained in this model. Each mesh can be animated separately in ANI files.

### LEVEL

  LEVEL 1

This starts the model description for mesh 1. Repeat the below as necessary while incrementing the value above as needed.

### MATERIALS

  MATERIALS 1.0 1.0 1.0 1.0 1.0 1.0 20

This optional directive specifies the material properties of the mesh. The nine first values give the RGB values for ambient, diffuse and specular lighting, respectively. The last value gives shininess.

### POINTS

  POINTS n

This starts a list of vertex coordinates (points) that is *n* lines long. *n* MUST be less than or equal to 768. This is followed by the list of points.

#### Point

  	-4.0 4.0 8.0

Each point MUST be on a seperate line and MUST be indented with a tab. It MUST contain exactly 3 floating-point values in the order *x y z*. Y denotes "up".

### POLYGONS

  POLYGONS n

This starts a list of polygon faces. *n* MUST be less than or equal to 512. 

#### Polygon

  	200 3 3 2 1 0.82 0.78 0.186 0.78 0.199 0.82

Each polygon MUST be on a separate line and MUST be indented with a tab.

It is made out of following sections:

  Flags Points Texture_coordinates

** Flags **
 * +200 means the polygon is textured. Each entry in POLYGONS MUST have this flag.
 * No other flags are supported. Note that if you want a surface to display something on both sides, make two polygons, one for each side.

** Points **
 * First number is the number of points for this polygon. Each entry MUST be between 3 and 6 points, however using triangles only is STRONGLY RECOMMENDED. At some later point, only triangles will be supported, and other polygons will be tessellated.
 * Then follows a list of indexes to the points list.

** Texture coordinates **
 * Give texture coordinates for each point. There are two texture floating-point coordinates for each point, hence this list should be twice as long as the number of points. The coordinate is given in UV 0.0-1.0 range. 

### CONNECTORS

  CONNECTORS n

This starts a list of connectors for the model. These are used to place other components against this one. For each line following this, you should indent by a tab, then give the x, y, and z coordinates of a connector. Z denotes "up." The meaning of each connector is special and hard-coded. Some models do not need connectors.

The exact purpose of each connector is hard-coded for each model type. TODO: List these purposes here.

# See also
[WZM format ](https://github.com/Warzone2100/old-trac-import/wiki/WZM_format#)
