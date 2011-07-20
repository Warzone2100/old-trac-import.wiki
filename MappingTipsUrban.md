[[TOC]]

# Mapping Tips: Urban

This is a (unfinished) collection of Urban-tileset-specific tips and tricks that might help you to make beautiful Chicago maps. 

For general map making tips, see [MappingTips](https://github.com/Warzone2100/old-trac-import/wiki/MappingTips#).

## Brushes and cliffs

The urban landscape seems to be the most complicated of all, for it offers a lot of space for manual texturing. Still, brushes are pretty friendly with it. 

Cliffs can only be painted on grey. Grey can also transition to water and supports roads and concrete, so it's an obvious choice for the initial filling. Still, later, with manual texturing, you will be able to paint more different types of cliffs. Water can also be put inside concrete, and too bad there are no three-way grey-concrete-water transitions. 

Roads can be painted almost everywhere, but sometimes the road ending tiles are missing (eg, on concrete). 

Many colorful terrain types are available here, easily mixable. The orange can be transitioned to almost anything. The transition of orange to concrete looks especially rusty: 

![rusty.jpg](/MappingTipsUrban/rusty.jpg)

## Manual texturing

The urban tileset seems to offer a lot of different special tiles that were never implemented in brushes. It has a lot of usual  decals (like tiles No. 1, 20, 21, 28, 32, 48, 52, 59, etc.) and an average support for craters (note the 2x2 blue crater available here; also have a look at this crater on road, tile No.62; also, dust on road in tiles 47 and 53), this tileset includes quite a few special tiles to paint several types of *concrete*; so, even though you don't have any diagonal cliff tiles, tracks and many different three-way transitions, urban landscape offers a huge space for creativity in manual texturing process. Here's a typical urban concrete from UrbanDuel map; you can learn a lot simply by looking at this little picture:

![so_urban.jpg](/MappingTipsUrban/so_urban.jpg)

Here you can see dark concrete (tiles No. 11, 12 and 18) and large concrete tiles (tile No. 74, used in collaboration with No. 61). 

Don't be afraid of putting too many decals in urban, because here's the first thing you see in the first beta mission of the campaign: 

![blobs.jpg](/MappingTipsUrban/blobs.jpg)

Even more curious is the way you can use special concrete tiles to paint *cliffs*. For example, in several places in campaign, you can see extra-large concrete tile (No. 19) to be used as a cliff tile, like on the picture below; this requires [reassigning tile types](https://github.com/Warzone2100/old-trac-import/wiki/MappingTips#reassigningtiletypes), because this tile is passable by default. 

![concretewall.jpg](/MappingTipsUrban/concretewall.jpg)

Even though it is non-canon, tiles No. 54 and 80 can look good as concrete cliffs too. Even though tile No. 61 is usually used as a flat tile, even it may look good as a diagonal concrete wall. Here is an example: 

![town.jpg](/MappingTipsUrban/town.jpg)

## Features

There are 14 sorts of buildings you can place on your map. It's ok to place *a lot of* them, and separate them by space and roads. Those nuclear reactors etc. can be good too. Three words: use your imagination! 

Be aware that, unlike other features, buildings are pretty hard to destroy, especially early in the game. On [this map](http://addons.wz2100.net/map/meronewyork) buildings make the early game space rather anisotropic. 

That's how you use the broken bridges feature: 

![bridge.jpg](/MappingTipsUrban/bridge.jpg)

That's how you use pipe feature:

![pipe.jpg](/MappingTipsUrban/pipe.jpg)

When using those pipes, you need to make sure the cliff is steep enough, otherwise the pipe will be just hanging in the air. 

## Making maps for v3.0+

First of all: Urban tileset looks extremely beautiful in v3.0+. Even if you simply touch it a little with a few trees, it is already a great look. In fact, it's quite a pity you can't use trees in v2. 

### Twilight tileset

This is a rather curious tile type remix. Blue ground is [used as cliffs](https://github.com/Warzone2100/old-trac-import/wiki/MappingTips#reassigningtiletypes), and cliff texture can is painted as one of the different ground types. Its cliffs still suffer from [v3.0+ off-by-one problems](https://github.com/Warzone2100/old-trac-import/wiki/MappingTips#off-by-oneproblems), but blue looks pretty crisp anyway. [This map](http://addons.wz2100.net/map/monocot) serves as an example:

![twilight.jpg](/MappingTipsUrban/twilight.jpg)# Attachments

- [blobs.jpg](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/MappingTipsUrban/blobs.jpg)
- [bridge.jpg](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/MappingTipsUrban/bridge.jpg)
- [concretewall.jpg](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/MappingTipsUrban/concretewall.jpg)
- [pipe.jpg](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/MappingTipsUrban/pipe.jpg)
- [rusty.jpg](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/MappingTipsUrban/rusty.jpg)
- [so_urban.jpg](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/MappingTipsUrban/so_urban.jpg)
- [town.jpg](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/MappingTipsUrban/town.jpg)
- [twilight.2.jpg](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/MappingTipsUrban/twilight.2.jpg)
- [twilight.jpg](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/MappingTipsUrban/twilight.jpg)
