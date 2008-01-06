The PIE format is a custom model format created by Pumpkin.

You always start the file with

  PIE 2
  TYPE 200

This indicates the version number (2) and type (200) of the file. Right now, you do not want to change these. The type is not used, but should be 200 for backwards compatibility.

  TEXTURE 0 page-7-barbarians-arizona.png 256 256

This sets the texture page for the model. The first parameter (the zero) is ignored. The second gives you the filename of the texture page, which must end with ".png". The third and fourth parameters give the size of the texture, which are also ignored, since we can just read that info from the texture page itself. Nevertheless, fill them out with the correct values for backward compatibility. You can leave this line out entirely, if you do not wish to use a texture. Why someone would want to do that, is another question entirely. Note also that the exact texture page file may be modified by WRF files during level loading, so that the texture matches the tileset.

  LEVELS 1

This gives the number of animation frames that are contained in this model.

  LEVEL 1

This starts the model description for animation frame level 1. Repeat the below as necessary while incrementing the value above as needed.

  POINTS n

This starts a list of vertex coordinates (points) that is *n* lines long. On each following lines, indented by a tab, should follow three space separated values giving the x, y, and z coordinates, respectively.

  POLYGONS n

This starts a list of polygon faces. As above, each line should be indented with a tab. Each line contains the following information (flags) (points) (texture animation) (texture coordinates). Let's go through them.

Flags:
 * +200 means the polygon is textured. You will want to set this.
 * +4000 means the polygon has a team colour or is animated. If this is set, you must fill out the animation data block. Otherwise this block is empty.

Points:
 * First add the number of points for this polygon. For all new models, this should be a triangle, so 3.
 * Then follows a list of indexes to the points list above.

Texture animation:
 * If the +4000 flag is set, provide the following sequence of information.
 * First add the number of texture animation or team colour images provided. For team colour, it is always 8.
 * Second add a '1' for reasons unknown.
 * Third add the x and y size of each texture animation or team colour image.

Texture coordinates:
 * Give texture coordinates for each point. There are two texture coordinates for each point, hence this list should be twice as long as the number of points. The coordinate is given in a 0...255 range, for legacy reasons.

  CONNECTORS n

This starts a list of connectors for the model. These are used to place other components against this one. For each line following this, you should indent by a tab, then give the x, y, and z coordinates of a connector. The meaning of each connector is special and hard-coded. Some models do not need connectors.
