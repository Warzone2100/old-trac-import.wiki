# The different versions

## PIE 2

The version used by Warzone 2100 1.x.

## PIE 5

PIE version 5 supports floating point texture and vertex coordinates.
Maximum number of vertices is 768 and maximum polygons supported is 512.
There should be exactly 3 vertices per polygon (polygons can share vertices).

PIE 5 texture coords are supposed to be read from the bottom left of the texture
(designed to be completely OpenGL compatible), whereas PIE 2 texture coords
calculated from the top left of the texture.

(Those are the currently only differences compared to PIE 4.)

# Specification

The PIE format is a custom model format created by Pumpkin. Lines in italics below contain informations on specific versions of the format.

You always start the file with

  PIE 2
  TYPE 200

This indicates the version number (2) and type (200) of the file. Right now, you do not want to change these. The type is not used, but should be 200 for backwards compatibility.

*PIE 5: The PIE line MUST read "PIE 5".*

  TEXTURE 0 page-7-barbarians-arizona.png 256 256

This sets the texture page for the model. The first parameter (the zero) is ignored. The second gives you the filename of the texture page, which must end with ".png". The third and fourth parameters give the size of the texture, which are also ignored, since we can just read that info from the texture page itself. Nevertheless, fill them out with the correct values for backward compatibility. You can leave this line out entirely, if you do not wish to use a texture. Why someone would want to do that, is another question entirely. Note also that the exact texture page file may be modified by WRF files during level loading, so that the texture matches the tileset.

*PIE 5: The PIE file MUST contain exactly one TEXTURE line. The last two digits in this line SHOULD both be zero. The file name SHOULD start with "page-NN-" for correct handling of dynamic texture replacement.*

  LEVELS 1

This gives the number of animation frames that are contained in this model.

  LEVEL 1

This starts the model description for animation frame level 1. Repeat the below as necessary while incrementing the value above as needed.

  POINTS n

This starts a list of vertex coordinates (points) that is *n* lines long. On each following lines, indented by a tab, should follow three space separated values giving the x, y, and z coordinates, respectively. The Y axis denotes the "up" direction.

*PIE 5: n < 768*

  POLYGONS n

This starts a list of polygon faces. As above, each line should be indented with a tab. Each line contains the following information (flags) (points) (texture animation) (texture coordinates). Let's go through them.

*PIE 5: n < 512*

Flags:
 * +200 means the polygon is textured. You will want to set this.
 * +4000 means the polygon has a team colour or is animated. If this is set, you must fill out the animation data block. Otherwise this block is empty.
 * There are other flags (TODO: list them here) but they are obsolete and unused.

*PIE 5: Each POLYGONS line MUST have the +200 flag, and MAY have the +4000 flag. Other flags shall be ignored.*

Points:
 * First add the number of points for this polygon. For all new models, this should be a triangle, so 3.
 * Then follows a list of indexes to the points list above.

*PIE 5: Polygons MUST be triangles, which means polygons contain 3 points.*

Texture animation:
 * If the +4000 flag is set, provide the following sequence of information.
 * First add the number of texture animation or team colour images provided. For team colour, it is always 8.
 * Second add a '1' for reasons unknown.
 * Third add the x and y size of each texture animation or team colour image.

Texture coordinates:
 * Give texture coordinates for each point. There are two texture coordinates for each point, hence this list should be twice as long as the number of points. The coordinate is given in a 0...255 range, for legacy reasons.

*PIE 5: Texture coordinates MUST be floating point numbers in the range 0.0 to 1.0. This is incompatible with PIE 2 and should be handled by checking the PIE version line.*

  CONNECTORS n

This starts a list of connectors for the model. These are used to place other components against this one. For each line following this, you should indent by a tab, then give the x, y, and z coordinates of a connector. The meaning of each connector is special and hard-coded. Some models do not need connectors.

The exact purpose of each connector is hard-coded for each model type. TODO: List these purposes here.
