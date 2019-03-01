[[PageOutline(2-3)]]
# Decorations

Decorations like trees, rocks, huts or wrecked tankers, are called "features" in this game.

## Positioning

You can position features by using a map editor, editing files or by using the debug menu.

### Debug Menu

Start a game, type "debug" to enter cheat mode and then press "Ctrl+O" to open the debug menu.

You should then see a screen as the one below:

![debug_menu.png](/Decorations/debug_menu.png)

Click on the "Add feature" button in the upper right corner of the menu.

Then chose a feature in the build menu, shown below, by clicking on it:

![select_feature.png](/Decorations/select_feature.png)

Finally, click on a location on the map to place the feature:

![place_feature.png](/Decorations/place_feature.png)

### Alignment

Features should be aligned, which means that their x and y coordinates are positioned at a corner or the center of a tile.

Otherwise, the following warning is printed to console and logfiles (see './src/feature.cpp:208').

```
warning |21:00:00: [buildFeature:208] Feature not aligned. position (42,42), size (1,1)
```

To correct feature alignment for binary files named "feat.bjo", Unix users can use the [AWK script "align_features"](http://developer.wz2100.net/attachment/ticket/4775/align_features).

## Files

Feature properties are stored in the file './data/base/stats/features.json'.
It determines all features that can be used.

Which features will be used by a specific map or savegame, where they are placed and what state they are is defined in configuration files, which can take two forms:
* binary: named "feat.bjo", these are not human-readable. They are a historical legacy.
* text: named "feature.json", these are human-readable and easier to parse. They are the current standard. 

### features.json

This JSON file stores each available feature as JavaScript object with the following properties:
* armour
* breadth, the length along the y-axis
* hitpoints
* lineOfSight, i.e. whether it is possible to see through the feature (currently always 0)
* model, the PIE model used
* name, the name that is displayed when clicking on a feature. Names may change in the future.
* startVisible (currently always 0)
* tileDraw, i.e. whether the tile the feature is placed on needs to be drawn (currently always 1)
* type, with currently supported values BOULDER, BUILDING, SKYSCRAPER, TREE and VEHICLE
* width, the length along the x-axis

### feature.json

This JSON file stores each used feature as JavaScript object with the following properties:
* born
* health
* id (must not be 0)
* name
* player, i.e. owner
* position: given with x, y, and z coordinates
* rotation: given with x, y and z coordinates
* selected, i.e. whether the user has currently selected them

### feat.bjo

These files are currently only used for old maps, including campaign maps.
If there is a file named "feat.bjo" and another file named "feature.json" in a directory, the latter will be used by Warzone 2100.

A "feat.bjo" file consists of 4-byte units.
All numbers are unsigned and read in [little endian byte order](https://en.wikipedia.org/wiki/Endianness).

The first three units contain the header:
* literal string "feat"
* file format version, with values between 8 and 18 being currently supported
* number of features

Feature entries follow, each consisting of:
* name, stored as a string in 10 units
* id (must not be 0)
* x coordinate
* y coordinate
* z coordinate
* direction, i.e. rotation
* player, i.e. owner
* inFire, i.e. whether feature is burning
* periodicalDamageStart
* periodicalDamage
* visible, stored in one byte for each of 10 players

  this field only exists with file format versions >= 14

# Attachments

- [debug_menu.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Decorations/debug_menu.png)
- [place_feature.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Decorations/place_feature.png)
- [select_feature.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Decorations/select_feature.png)
