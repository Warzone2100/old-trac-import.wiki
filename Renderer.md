The graphics renderer in Warzone is old and has severe limitations that prevents it from exploiting modern graphics hardware properly. It currently uses immediate mode OpenGL, which is about to be phased out with OpenGL version 3.0 and beyond.

We should change the renderer to draw from static arrays of data that are kept in graphics memory on the GPU. Such arrays are often called VAs (vertex arrays) when kept locally in system memory, and VBOs (vertex buffer objects) when kept in the GPU memory. Solving the problem for VAs is one step toward solving it for VBOs, the difference is that VBOs need an extra step to synchronize changes locally with the buffer in GPU memory. Changes to VBOs should be done rarely, since this is slow.

The current problems with making terrain into VBOs:
 * Water tiles are drawn separately
 * Water edges are drawn separately
 * Fog of war is implemented by changing vertex colours
 * Effects change vertex colours to dynamically light up terrain
 * Water animation is implemented by incrementing one of the texture coordinates
 * Water shadows are implemented by changing vertex colours
 * Highlighting tiles is implemented by changing vertex colours. This can easily be fixed by using a lightmap texture which is blended on top of the terrain, where applicable. This also allows modders to easily change how highlighting looks.

The current problems with making structures into VBOs:
 * Defensive structures are 'fitted' to the terrain by manipulating the vertex coordinates

The current problems with making droids into VBOs:
 * EMP is implemented by manipulating the vertices (more...)
 * (more...)

[Category:Coding ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Coding#)
