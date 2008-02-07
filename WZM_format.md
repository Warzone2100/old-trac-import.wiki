        WZM 1

The format version. Shall be 1.

        TEXTURE 0 nonexisting.png

Texture used for this model. Shall be png format and with only the characters [azAZ_-] allowed. The number immediately following the directive shall be zero, and is reserved for future use.

        VERTICES 4

The number of unique vertices in the model. A vertex is unique if it shares position and texture coordinates with no other vertex.

        FACES 2

The number of triangular faces in this model.

        VERTEXARRAYS 1

Number of animation frames contained within this model. The frames are interpolated, so there is no reason to provide many frames that are identical in the same direction of movement, just modify the time directive below to fit.

        VERTEXARRAY 1
                  0 0 0
                  10 0 0
                  0 10 0
                  10 10 0

An array of floating point vertex positions. Each line has a tab then three space delimited numbers, which are X, Y, and Z positions, respectively. Y is "up". The number of lines following this directive shall be equal to the number of unique vertices in the model, as given above.

The number immmediately following the directive shall be the index of this vertex array.

        TEAMCOLOURS 1

If this directive is followed by a one, instead of a zero, team colours are enabled for this model. It must then have exactly eight texture arrays, and the model will be rendered with the texture array given by the player id of the player controlling the model.

        TEXTUREARRAYS 1

The number of variants contained within this model. Each variant has different texture coordinates, and for variant type 1 this number must be either 1 or 8.

        TEXTUREARRAY 1
                  0 0
                  50 0
                  100 0
                  150 0

An array of texture coordinates for each vertex position. Each line has a tab then two space delimited floating point numbers, which are U and V positions into the texture, respectively. The number of lines following this directive shall be equal to the number of unique vertices in the
model, as given above.

The number following the directive shall be the number of unique vertices in the model. A vertex is unique if it shares position and texture coordinates with no other vertex. It shall be identical to the number following each VERTEXARRAY.

        INDEXARRAY
                  0 1 2
                  0 2 3

An array of triangle faces given by indexes into the current vertex array and the current texture coordinate array. Each line has a tab then three space delimited fixed point numbers, which are the vertices used in constructing a triangle. The number of lines is equal to the number of triangular faces in the model, as specified above.

        FRAMES 1
                  0 0 0

Each following line begins with a tab, then the following numbers: An index into the vertex array list for this frame. An index into the texture array list for this frame. The number of seconds this frames takes in transforming into the next frame as a floating point number. Both index numbers start from zero. The time number may be zero to indicate a full stop of the animation, or that there is no animation, in the single frame models.
