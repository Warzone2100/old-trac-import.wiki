[[PageOutline(2-3)]]
= Working with FlaME heightmaps in Gimp

== Export

Open a map in FlaME.

Click on the menu item "File->Save->Heightmap Bitmap...".

![flame_heightmap_export.png](/working_with_flame_heightmaps_in_gimp/flame_heightmap_export.png)

A pop-up window to set the heightmap file's location will open.
Any filename you choose will be saved with the extension ".bmp",
but contain a PNG file.

On Linux or Mac, you can easily verify this by opening a terminal and executing
`file -b FILE_LOCATION.bmp`, with the result:
```
PNG image data, 65 x 65, 8-bit/color RGBA, non-interlaced
```

== Editing

Open the heightmap you created with Gimp.

Click on the menu item "Image->Mode->Indexed".

![gimp_heightmap_indexed_mode.png](/working_with_flame_heightmaps_in_gimp/gimp_heightmap_indexed_mode.png)

Set the maximum number of colors to 256 and click on the "Convert" button.

![gimp_heightmap_indexed_mode_settings.png](/working_with_flame_heightmaps_in_gimp/gimp_heightmap_indexed_mode_settings.png)

To change the appearance of the heightmap, you should use the Dodge/Burn Tool
(keyboard shortcut: Shift+D).
Clicking on a pixel increases the height of the tile it represents.
To decrease a tile's height, click on it while the Ctrl key is pressed.
You can use the "Tool Options" dialog to fine-tune the behavior of this tool.

![gimp_heightmap_dodge_burn_tool.png](/working_with_flame_heightmaps_in_gimp/gimp_heightmap_dodge_burn_tool.png)

To save your changes, click on the menu item "File->Export As...".
Save the file with the extension ".png" rather than ".bmp".
Otherwise, Gimp will create a file with wrong contents:
On Linux or Mac, `file -b FILE_LOCATION.bmp` would report
```
PC bitmap, Windows 95/NT4 and newer format, 65 x 65 x 8
```

For this reason, you should also avoid the tool "Overwrite FILENAME.bmp" just
above the suggested menu item, which leads to the same outcome.

![gimp_heightmap_export.png](/working_with_flame_heightmaps_in_gimp/gimp_heightmap_export.png)

== Import

In FlaME, you can easily apply the heightmap with the menu item
"File->Import->Heightmap...".
A pop-up window will ask for your confirmation.

![flame_heightmap_import.png](/working_with_flame_heightmaps_in_gimp/flame_heightmap_import.png)# Attachments

- [flame_heightmap_export.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/working_with_flame_heightmaps_in_gimp/flame_heightmap_export.png)
- [flame_heightmap_import.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/working_with_flame_heightmaps_in_gimp/flame_heightmap_import.png)
- [gimp_heightmap_dodge_burn_tool.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/working_with_flame_heightmaps_in_gimp/gimp_heightmap_dodge_burn_tool.png)
- [gimp_heightmap_export.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/working_with_flame_heightmaps_in_gimp/gimp_heightmap_export.png)
- [gimp_heightmap_indexed_mode.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/working_with_flame_heightmaps_in_gimp/gimp_heightmap_indexed_mode.png)
- [gimp_heightmap_indexed_mode_settings.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/working_with_flame_heightmaps_in_gimp/gimp_heightmap_indexed_mode_settings.png)
