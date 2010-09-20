# Map Format
Warning: This page is a work in progress and so it is missing information and may contain inaccurate or false information.
[[TOC]]
The core Warzone map format consists of the following files:
 * game.map
 * ttypes.ttp
 * <mapname>.gam

Maps may also include the following optional files:
 * struct.bjo
 * dinit.bjo
 * feat.bjo

## game.map
This file contains the map's tile information ( height map, texture numbers, etc) and gateways.
## ttypes.ttp
This file contains a mapping between the map's texture number and the tileset's tile number.

The structure is the following:
| **Type** | **Field** | **Description** |
| --- | --- | --- |
| 32 bit integer | Version |  |
| 32 bit integer | Quantity | Number of tile types mapped in this file |
| Array of 16 bit unsigned integers | TileNumber[Quantity] | Array that holds the mapping |

TileNumber[texture_number] maps texture_number to a tile number.

## <mapname>.gam
This contains the game parameters, such as game type, game time, scroll limits, level name, etc.

## struct.bjo
Map struture placement data.
## dinit.bjo
Map droid placement data.
## feat.bjo
Map feature placement data.

## Shortcomings
### Tilesets
The map format does not have provisions for arbitrary custom tilesets and currently the default tileset of a map is guessed based on the mapping in the ttypes.ttp file.
