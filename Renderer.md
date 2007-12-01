The graphics renderer in Warzone is old and has severe limitations that prevents it from exploiting modern graphics hardware properly. It currently uses immediate mode OpenGL, which is about to be phased out with OpenGL version 3.0 and beyond.

We should change the renderer to draw from static arrays of data that are kept in graphics memory on the GPU. Such arrays are often called VAs (vertex arrays) when kept locally in system memory, and VBOs (vertex buffer objects) when kept in the GPU memory. Solving the problem for VAs is one step toward solving it for VBOs, the difference is that VBOs need an extra step to synchronize changes locally with the buffer in GPU memory. Changes to VBOs should be done rarely, since this is slow (for non-dynamic-write VBOs).

The current problems with making terrain into VBOs:
 * Water tiles are drawn separately
  * Keep that, render a 2nd pass.
 * Water edges are drawn separately
 * Fog of war is implemented by changing vertex colours
  * Lightmaps?
 * Effects change vertex colours to dynamically light up terrain
  * Lightmaps?
 * Water animation is implemented by incrementing one of the texture coordinates
  * Could perhaps be solved by modifying the texture matrix for the water-rendering pass.
 * Water shadows are implemented by changing vertex colours
  * Not a problem, just save that in the water-VA.
 * Highlighting tiles is implemented by changing vertex colours. This can easily be fixed by using a lightmap texture which is blended on top of the terrain, where applicable. This also allows modders to easily change how highlighting looks.
 * Building structures on the map may flatten the terrain under them. We have to make sure such changes are synchronized with the VBO.

The current problems with making structures into VBOs:
 * Defensive structures are 'fitted' to the terrain by manipulating the vertex coordinates. We have to make sure that if the terrain changes, the structure's vertex coordinates are recalculated.
  * This **is** a problem...

The current problems with making droids into VBOs:
 * EMP is implemented by manipulating the vertices (more...)
 * (more...)

[Category:Coding ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Coding#)
