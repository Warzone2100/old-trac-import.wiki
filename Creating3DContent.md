# Information about Creating 3D Content
[[TOC]]

## Introduction
This Text is a help for people who want to create new high-quality models and textures for the game. It isn't a noob tutorial. I intend we use three programs.
I presume that you've already know them a bit. If not, then there are excellent tutorials available on the internet.

[Wikipedia:Blender], [Wikipedia:Inkscape] and [Wikipedia:GIMP]

Note for Blender: You only need to know how to edit models and unwrapping an UV-Mesh. No Lighting, no Scene settings, no Animating, no Rendering etc.. I don't know either^^

### Process overview
![process-overview.png](/Creating3DContent/process-overview.png)
We use [Wikipedia:Blender] for modeling and unwrap the UV-Mesh. Then we export the UV-Mesh to a Scalable Vector Graphic (SVG) which we can open up in [Wikipedia:Inkscape]. After we finished the shading we proceed over to [Wikipedia:GIMP] and finish the texture. After that I show you a way how to use your models in Warzone 2100 (unfortunately without team-colours)

In my opinion unwrapping the UV-Mesh is the most time consuming and boring part of all. But after that it goes very quickly.

## Blender
 * I generally start with a cube and do some loop-cuts with [STRG]-R, delete parts, make faces with F again.
 * You don't have to have only triangles, i mostly work with quadrangles. The exporter will automatically triangle it for us later. In my opinion, it's easier to work with quadrangles.
 * Try to keep the polygon count down on a reasonable level. To check the Polygon count go in edit mode, select all vertices with A, triangle the whole mesh with [STRG]-T and look at top-right. After you've seen the polygon count, undo with [STRG]-Z to get your quadrangles again.

### Suggested Polycounts
 * Base structures up to 1000
 * Defenses up to 120
 * Bodies around 60
 * Propulsions around 60 (left and right)
 * Turrets and Weapons: around 20
Note: This is my result of playing dice. Perhaps it's too high already..
Imagine 50 tanks with a total polygon count of 50*(60+60+20+20) = 8000 seems much in my eyes.
But getting rid of detail is always easier (and faster) than adding detail.
This is a topic i'm not sure what the average warzone computer's able to do due to my lack of knowledge with OpenGL.

### Unwrap the UV-Mesh
Blender has some excellent features for this. Select some vertices and press 'U'. I mostly use 'Project From View' so to not stretch it unnecesary

### Get the UV-Mesh into Inkscape
Go in the UV/Image-Editor -> UVs -> Scripts -> Save UV-Face layout
Save it as SVG and open it in Inkscape

# Attachments

- [ambient.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Creating3DContent/ambient.png)
- [grid.jpg](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Creating3DContent/grid.jpg)
- [mesh.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Creating3DContent/mesh.png)
- [texture.jpg](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Creating3DContent/texture.jpg)
