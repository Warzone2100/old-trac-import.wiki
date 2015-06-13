[[TOC]]

# New Map Format

This page is here to discuss and develop a new terrain and tileset format for Warzone 2100.

## Motivation

### Old terrain vs. New terrain

An original Warzone 2100 tileset (each of the three - arizona, urban, rockies) contains around 80 pre-defined kinds of tiles. By placing one of these kinds of tiles on each map tile, probably flipped or rotated, you determine the following aspects of the map tile:

- Ground color in tile corners.
- Special terrain features like craters or roads.
- Passability of the tile - cliff, water, ground, road.

However, the modern 3.1-style terrain renderer is more flexible than that. In the new renderer, all three aspects are implemented as separate layers. And a complicated conversion procedure is required to split the information stored in the old tile-based format into the new data structures:

- Ground color is determined once per map vertex. Since each vertex has four different tiles near it, each trying to determine its color, a complicated voting scheme is implemented to ensure sensible looks.
- Decals are now actually semi-transparent pictures painted on top of the ground. They are no longer pre-blended with the tiles.
- Passability is currently still determined by the tile kind number, but that's trivial to split into a separate layer as well. And it is natural to do so, because not only you'd often want to use same ground for different passability types (especially when it comes to water, when it'd not lead to any confusion), but also note that passability is of tile, while color is of vertex, so these concepts must inevitably be separate.

In order to unleash the flexibility, a new map format is necessary to avoid the conversion procedure and access internal terrain structures in a more direct way.

### Old tileset vs. New tileset

In order to load the old map format, a notion of a tileset is being kept around. The 3.1-style tileset is defined as:

- A mapping of tile kinds into corner ground colors codes (arizonaground.txt etc.) and a mapping of ground color codes into terrain texture images (tertilesc1hwGtype.txt etc.).
- A mapping of tile kinds into decal images (arizonadecals.txt determines which tiles are interpreted as decals, and decal image is auto-guessed).

However, these mappings are not something defined by the engine; these are merely helpers for the conversion procedure from the old map format to the old map format. With a new map format, we no longer need tile kinds, so we no longer need to map them anywhere in order to load the map. Instead, each map should be able to 

- use arbitrary ground textures from an arbitrary 3.1-tileset, or probably even supply its own ground textures.
  - It should also be possible to include more terrain textures in the base game distribution, to keep the map size small. A good candidate is textures by gerard_, which were discarded for the conversion procedure as textures by MaNGusT proved to be closer to the original, however, since we no longer need any conversion procedure, map makers can now take any textures of their own preference or arbitrary mix them together.
- use arbitrary decals from arbitrary tilesets, or probably even supply its own decal textures.

So the notion of a tileset is actually non-existant for the new 3.1-renderer. However, it's good to keep it around in order to reduce map size: say, we don't specify ground texture for every vertex, but specify a lightweight reference for every vertex, and then define a mapping of references into a small number of ground textures in a separate file, which is therefore called a tileset.

### Additional ideas for the new format

Much like ground and decal textures, water and skybox textures can also be determined by the map.

Also, height of each tile's middle point is currently calculated as average of vertex heights, but it's possible to store it inside the map as a separate layer. The main use-case of this feature would be "engineered" (non-natural) heightmaps such as fortress walls, where you'd prefer a 2-triangle tile to a smooth 4-triangle tile. It'd also allow more noise on the natural ground.

## Implementation

### tileset.json

A JSON object determining:
- A mapping from decal identifiers (ranging from `00` to `99`, and mapping into the renderer's texture ids) into decal textures;
- A mapping from ground identifiers (one-ascii-character ids, mapping into the renderer's ground ids) into ground textures, with customizable scale;
- Radar (minimap) palette;
- Texture replacements*;
- Fog colour*;
- Skybox properties*;
- Weather*.

Properties marked with '*' are read and handled by scripts rather than by the game engine. Scripts may either trust these values, or variate on top of them (eg., implementing a day-night cycle, changing weather), and behavior of scripts goes beyond map format specification.

Texture replacements allow using different object textures for different tilesets (the base game uses that to set different base structure and scavenger textures in the three basic tilesets), also useful for replacing water textures. Sky texture is implemented differently because otherwise it does not make sense without scale and wind parameters.

All texture paths start at the PhysFS root, and can be either paths in the game base.wz data (for default textures), or paths inside the map archive (for custom textures).

Example:

```
{
    "decals": {
        "49": {
            "texture": "texpages/tertilesc3hw-128/tile-49.png"
        },
        "50": {
            "texture": "texpages/tertilesc3hw-128/tile-50.png"
        },
        /* ... */
    },
    "ground": {
        "a": {
            "scale": "3.0",
            "texture": "texpages/page-99-grass-rockies.png"
        },
        "b": {
            "scale": "5.0",
            "texture": "texpages/page-100-rock-earth-rockies.png"
        },
        /* ... */
    },
    "radar": {
        "cliff": {
            "red": 255,
            "green": 255,
            "blue": 255
        },
        "ground": {
            "red": 0,
            "green": 64,
            "blue": 0
        },
        "road": {
            "red": 64,
            "green": 64,
            "blue": 64
        },
        "water": {
            "red": 0,
            "green": 0,
            "blue": 255
        }
    },
    "replace_texture": {
        "page-8-player-buildings-bases.png": "texpages/page-8-player-buildings-bases-rockies.png",
        "page-9-player-buildings-bases.png": "texpages/page-9-player-buildings-bases-rockies.png"
    },
    "sky": {
        "fog": {
            "red": 0,
            "green": 0,
            "blue": 0
        },
        "scale": "10000.0",
        "texture": "multiplay/maps/5c-Starfish-1-01/misc/page-25-sky-urban.png",
        "wind": "0.0",
        "weather": "SNOW"
    }
}
```

The format doesn't specify where to put in-map textures, as long as they stay in the map's private directory (in the example above it is `multiplay/maps/5c-Starfish-1-01/misc/...`).

Decal textures are 128x128 png images. Downscaled decals are not needed. Ground textures may have arbitrary size, but they need to tile seamlessly.

Default values for scale and wind found in the original tilesets are **10000.0** and **0.5** respectively. In the example above, wind speed is set to **0.0**, because on this map the skybox shows stars rather than clouds, and stars shouldn't move very fast.

Tileset is now responsible for the radar colors. They are simplified to stay based on tile types rather than on tile texture numbers.

### game.json

This is a replacement for the `game.map` file. Note that in campaign savegames on away missions, there is also a `mission.map` file, which is replaced with `mission.json`, of the same format. Changing tileset information on an away mission in campaign is currently not supported. However, with the new format, it's no longer a problem, because it's easy to create a `tileset.json` definitions that includes both tilesets at once.

For a map of W x H tiles (and thus (W + 1) x (H + 1) vertices), `game.json` is a JSON object containing the following information:

- Decal ids and rotation/flip for every tile - three characters per tile:
  - Two characters for the decal ID.
  - One character for rotation-flip mask, as hexademical (0..f): 
    - 0x8 mask for xflip,
    - 0x4 for yflip,
    - 0x3 for rotation (four values - 0, 90, 180. 270).
  - If no decal is present on the tile, `---` is printed.
- Ground ids for every vertex.
- Height for every vertex, as two hex digits per vertex (resulting in range of 0 to 255).
- Height for every tile middle-point (optional, two hex digits per tile).
- Passability for every tile:
  - 'g' for ground, 'r' for road, 'w' for water, 'c' for cliff.
  - 3.1 supported more ground types, but they were never sensibly used.
  - Instead, we can add support for more sensible ground types later.

Example:

```
{
    "decals": [
        "---------------------------------------------------------------------45145b---752753---45a45b---75275375975345a75a------------451452---------------751753461---------------759710750758452------75271071871045275945245a753759460452---45a75a---75945b---463450468452------75271071875a---------",
        "---------45a75a---451753---752452---------------45146075a---451452---46b71945175b45946045845971845345075b71171b719------45145b46346175275345a45b75971875b75171045275946045b71b------759750---759750---------45945875875b461751452751718750758460750459460458------450460460453------469---------",
        "------45175b751710458461---46b46945a452---75975a450753461---46b459710458758750------75275a75275a---45145245975b45975a45175b46171375875b45075b71946b752460460753459453---459458---45a750---451458---75245b---45a452752753459710458---75975a45a75a---75971875a75945245a718468452------75875a------",
        "45146845845a452---752750---463751458711759458719---71375846875b---45145b75246045b---46b45075075875346b758460710452459458---459453451753451452751453713---752453------------------751468718458---759750459753463751458461------75946045845975045046075b---75175b75175b------711752452---461------",
        "45071275346b75145275875345a75b------46945975a45946875b------752718453450458---75846875b75946a75a45975b759452---751460718753759710750469463751710753463---461---45a71046845b759468753------45a710453------75875b75945b45946045b46b451753------75971a71275a---759753---75975a45075b758452461------",
        "75271875b459753461---459750---45a45275846075b---45a75375946075b---------------45a452---719---45075375275b45045b---------45075b------45075b------459458---461759750------450458---719---75245875271275375246a452719758452---75845346171b451753711------71375275b450452461713---------711719------",
        "713---75946875b469------------46346975275375946845345975b------451452---45a46a45345045b711------751458------713------------------------------------------758453------------------751710453---469---75175b---46b461---71b75271271a45375875b713461------751750------45945845971a45275245345045b---",
        "45945246b------75175a75945275975b719463450750759452------75271a453751753469---------75875b---45a71245b759710453------------------------------------------------------------------------------459452---------751750---459458---------------758453---------------------------759750469------719---",
        "---71346345a71245246146b751453---45075075246275045975a---469---------713719------------------461---71b45071a452---451462753---------------------------------------------------------------------75845b752452---------------------------------------------------------------45945b75171045b711---",
        "---71b46b45075371375875b451452---45a75a758753------75875a469---------45075b------------75946a458---758753---75171275b75275b------------------------------------------------------------------------75175b46945a468452---------------------------------------------------------46b---451453758---",
        "---46b45971a453758452---46145071a45871b45a458---------45075b------------------479------75145b45171275a450753---------------------------------------------------------------------------------------------45075b752453------------------------------------------------------451750---450753------",
        /* ... */
    ],
    "ground": [
        "aaaaaaaaaaacacccaaaaaaaeecceceecceeeeecaaaeeeaaaaeeeeaaaaeeeeeecceeeeeeeeeeeeeeceeceeeeeaceeeccii",
        "aaaeeceecceeaaaaeeeceeeeeeeeeeeeeeeeeeeaeeeeeeeeeeeeeeeeeeeeceeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeaii",
        "caeeeeeeeeeeeeeeeeeeeeeeeeeeeeceeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeececeeeeeeeeeeceeceeeeeeeeeaeecii",
        "eeeeeeeeeeeeeeeeeeeeeeeeceeceeeeeeeeeeeeeeeeeeeeeeeeeeeeceeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeii",
        "eeeeeeeeceeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeceeeeeeeeeeeeeeeeeeeeeeeeceeeeeeeeeeceeeeeceeeeeeeeeeeii",
        "eeeeeeeeeeeeeeeeeeeeeeeeeeceeeeeeeeeeceeeeeeeeeeeeeeeeeeeeeeeceeeeceeeeeeeeeeeeeeeeeeeeeeeeeeeeii",
        "eeeeeeececeeeeeeeeeeeeeeeeeeeeeeeeeeeecceeeceeecceeeeecceeeeeeeeeeeeeeeeeeeeeeeeeaeeeeeeeeeeeeeii",
        "eeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeecccccccccccccceecbcccceeeeeceeeeeeeeeeeeeeeacecaceeeeeeeeii",
        "ceeeeeeeeeeeeeeeeeceeeceeeccceeeeeeeeeeeeccccccccbbccccbbcbbbbcceecececceeaaaaceeaabbbaaaeeeeeeii",
        "aeeeeeeeeeeeeeeeceeeecceeeccceeeeeeeeeeeeeccbbbbccbbbcbbbccbbbbcceeeeeeeaaabbbaaaaabbabaaceeeeeii",
        "aeeeeeeeeeeeeeeecceeecceeeccceeeeeeeceeeeebccbbbbccbbbcbbccbbbbbbceeeeeecaaaaaacaaaabbbbaeeeeecii",
        "aeeeeeeeeeeeeeeecceeeccccccccceeeeeeeccccbcccccccbcccccccbccbcbbbcceeeeecccccdcccaaabbaaeeeeeeeii",
        /* ... */
    ],
    "heightmap": [
        "f0efefefefefeae7e5e8eae5e6eaeef1f4f4f3f1f0eae7e7eaefefefefefefefefefefefefefefefefefeff0f1eff0f3f8fda7a8ffffffffffffffffb0fffffffffefcf9f6f3f1f0f0f4f5eeeeeff5fefffffffb9ee7e7dbd9dae2ebe7e7eaef00",
        "efefefefefede7dedbdddcdcd8d7e1e8f1f4f2f1eee7e3e388edef81efef7defef8bef96ef9cefefefefefa3f0ededf0f5fcfca9ffffffffffffb0b0b0b0ffffffa6a29c99f197efa0ffa499e7e797fbffa6fffba29f9ad7cfcc8c989ae3e7ed00",
        "efefefef98ede573d7d868d6cdcbd4dfed9599f0ed90e3e384ed827f7c7c7c7f84898e92ef99efefefa2f0a3f29bee98f6a8acababacffb1b2ffb0b0b0ffffffaaa59f9a9997979ba8fffba294949ba3a6a6a8aeaaafac9a8f848c989ae3e7ed00",
        "ebebef99938d8276dcde6fdd5ecdd572ecf499f0ef928b868586817d7b4b7c498488449093969bf0a1a2f2a2a39d9b9df9ad434343adb3b8b8b5b0b0ffffffada8a24c99974c9850aab2b3a79c44a34ca8a74c51b260bf55443897a19e9eeaef00",
        "df8e90964c8e8df2edf1807f73df6e7cf7f799999996904a8a4c4c7d7c4b4a48478944434343999ea1a1a2a141a23ea5acae4040b0b2b8bcbcb8b2b0b0b0afaca54b4b4c964c4c4ca4abac564a4a4c4c4c4c4c4c505b60605348a64ca4a4efef00",
        "d2cfd7894e54908ffd8a8f8e87f5f397a2a09a9a994c4c4c4c4c4c4c4c4b8080474544804343434342a0414040a23f3f3eb03e3db1b345494ab84140b0b0ae4647484b4b4c4c814c4c50a14c864c4c4c8281804c4c865454894c4c4c4ca8f1ef00",
        "cf777b868d54928f8d8d9058908d9aa7ac5c9f4c4c4c4c4c4c4c4c804c4b808080468080804343424240403f3e3d3d3d3d3c3c3cb23c414444423d3db0af404180804880804c82834c4c4c4c894c874c83817f4c807c7d46824c4c4c51acf6f500",
        "d77e7f444a51918f8a898e548f509e64645c504c4c4c804c4c808181814c8080808080808043424241403e3d3c3a3a3c3b3b3b3b3b3b3b3d3d3b3b3b3c3c3e3f80808080804b82844c898b8c8c8b894c82817f7f7d79787a81888a4ea9aaaaf500",
        "e6e38d474c4c4e8d4c894e4e8d4c565c90564c4c808080804c81828282828181b2b2804545444342403f3d3c363333363b3b3b3b3b3b3b3b3b3b3b3b3b3b3c3d3f80808080818385888a8c8d8d8c8986837f7e7d7b78777b828a4c4ca6a6a6f500",
        "f0ee964c94934c8f4c4c4c4c4c4c808484804c4c808080814c83838484838382b2b2808080454480803e3c39332f2f31373b3b3b3b3b3b3b3b3b3b3b3b3b3b3c3d3e804380818385888b8d8e8e8d8985827d7c7b7b78787f858c8e4a4744a0f500",
        "f1f29a4c4c984c4c4c804c4c804c4c808080804c7f808182838486868686b2b2b2b2b280808080734c3e3d3a342f2a2b31363b3b3b3b3b3b3b3b3b3b3b3b3b3b3c3d3f428046498585888c8d8d8c8884807b79787374767e898c8d473a90939c00",
        "f4f59d9c9c9a994c4c808080804c80807f7e7e7e7e7f808385878889898887b2e6e6b2b280807b654f433f3d38322c2b3034393b3b3b3b3b3b3b3b3b3b3b3b3b3c3d3e3e4045827e787e828c8c8986827d7976746e6d727c858848423832909c00",
        /* ... */
    ],
    "midpointmap": [
        "efefefefeeebe5e1e1e2e1dfdfe4eaeff3f3f1f0ebe6e5cfd3eed3d3efd2d2efd6d6d8d8dadaefefefefdcddefeef0f4f9e7bdd3ffffffffffebd7c3c3ebffffe8d0ccc9dcdbd9dbe0e3c8d7ead8e1fde8e8fdcdb1c1ccd6d3c5bcc1d2e6eb77",
        "efefefd9d8e9c7c0d9bebdd5d1d5dfe9d9c5dbefd4cfe3b4b9d29c9ab59999b8a1a4a9c1c4c4efefdbdcc9cadad8d8dce3d3bfbfd5eaebd8ebd7b0b0c3ebffe9bda39d9aaeadaeb4d1e7b6adbdabb4d0bcbcd4bda6a5adb3ab9a9299bee5ea76",
        "edeed9aca9b894a7daa3a2b7b0d0becad8aec4efbfa4b59c9f9d7f7c6f6f707486787da9acaedadbb5c9c9b6b3b0afc9d191777791c2c6b4c7c5b0c3ebffeabfa68c87988484868fc0d7bd9e82858b8fa6907c969a9e96706377979caed4eb77",
        "d0beab837e8a9dcce6af928b9fbb8cb4f3c7aec4ac907a777867717c635755577766566a6b83b0b4a1b5b589888686b9c077415d94b2b7bab8b3b0c3d7d7c1a98e615f84715f607aaaaf97785d5f616379624d676f767553456f8a8ba1c6ed77",
        "c3b1a16e5f7fa7dad9a28781b3cd9dabccb29999856f5c5b5b4c5864575864555755525243586f71898971587170587392773e77b19880829d987894b0af93775f4a4b5e5e5959627a927b5c594b4c596666594d5f655a645c6162628fcbef77",
        "b9a6987a607290aaa88d817fa6c3b2a3928d87725f4c4c4c4c4c59594b65807154537170524342425958403f57563e3d59593c77945d4446625e3e77af935d5363565765596674594d626169695a5a678180655973745a69684c4c4d7ccef279",
        "a67b71685f72908d8b8d72727f8590867269614c4c59594c59667373596580807171808061424241403f3e3d3c3b3c3c3b3b3b59593c3f403f3d3c59755a3f6080727280656682675b6b6b7b7b796a67818072727c7a6d70756a5c6594bde27a",
        "c79b65484c5f7e7c7a7b5f6f6e646d6d69534d5966737359668181817473808c998c716253434241403e3d3a3736373a3b3b3b3b3b3b3b3c3b3b3b3b3b3c3d4e6f80808073748377798a8c8c8c8a7975817f7e7d7a78797e857a5c7aa7a8ce7a",
        "e9bd6d5c6f5e6d6d5b5b4d5c5c5b6d7d7a5b4c66808080666782828382828199b2997162534452604f3d3b37323132363a3b3b3b3b3b3b3b3b3b3b3b3b3b3c3d4e6f707080828486898b8d8d8d8a8784807d7c7b79777a80877c5c60758ccc7a",
        "f0c4725e82705c5c59594c5959597482817359657f80817475848485848f9aa6b2a58c8071626d6f523d3b36312d2d3136393b3b3b3b3b3b3b3b3b3b3b3b3b3c3d4e516171647585888b8d8d8d8a86827e7b7a7876767a82898c6b445581b164",
        "f3c7877486855f4c667366736659737f7f7f72717f808183848687878791a7bfccbfa58c807e745c473f3c38332d2b2d32373a3b3b3b3b3b3b3b3b3b3b3b3b3b3c3d3f50525573808085898c8b8885807c78767370727882887a573e4d79964e",
        /* ... */
    ],
    "tiletypes": [
        "gggggggggggggggggggggggccgccgccgccccccggggccgggggcccgggggcccccggccccccccccccgccgccgccccggccccggc",
        "gggccgccgccgggggcccgccgcccccccccccccccggccccccccccccccccccggccgccgggccccccccccccccccggccccggcggc",
        "ggccccccgccccgcccccgccccccggccccgccccccccccccccccccccccgccgccgccgccgcccccccgccccgcccccccccggccgc",
        "cccccgccgcccccccgccccgcccccgccccccccccccgcccccccccgccggggggccccgccccccccggccccccccgccccggcccgcgc",
        "ccccccccccggccccccggcccccgccccccccccgcccccccccccccgcgcccccccggcccggccccccccccggccccgccgcccccccgc",
        "ccccccgccgcccccgcccccgggggccgcgccccccgggccggccggccgcccggccgcgcccccccccccgcccccccggcccccccgggccgc",
        "cgccccggggcccccccccggccgccccccggccggcggggggggggggggccggggggcccgcgccgccgcccccccccggccggcccccccccc",
        "cccggccccccccccccggccccccgggccgccccccggggggggggggggggggggggggggccgggccgccgggggccgggggggggcccggcc",
        "gcccccccccgcccccccgcgggccggggggcgccccgcccgggggggggggggggggggggggccccgggggggggggggggggggggccccccc",
        "gcccccccccgccccggcccgggccggggcccgccgcccccggggggggggggggggggggggggccccccgggggggggggggggggggcgcccc",
        "gccccccgcccccccgggccgggggggggcccccccgggggggggggggggggggggggggggggggccccggggggggggggggggggccgccgc",
        /* ... */
    ]
}
```

Earlier, storing terrain as PNG images was proposed. However, it doesn't seem that benefits of using an image editor for painting a map are big enough outweight the overall disadvantage of any binary format over any text format. So it was decided to stick with this a bit funny yet precise and human-readable ascii-art format, which is also JSON as everything else.

### labels.json

Gateways (special hints for skirmish AIs) used to have been stored in `game.map` as well. Since `game.map` is deprecated, it is proposed to transform gateways into 1xN AREA labels. There is currently no other use for labels in skirmish maps, and no use for gateways in custom maps. However, labels are much more flexible than gateways, and allow more AI hints to be implemented, as long as the AIs support them.

The game would load gateways as labels with special names in order to support the WZScript and JavaScript API for gateways. However, the new AIs should use the label interface instead.

Example:

```
{
    "area_0": {
        "label": "gateway_0",
        "pos1": [
            640,
            2432
        ],
        "pos2": [
            1408,
            2560
        ]
    },
    "area_1": {
        "label": "gateway_1",
        "pos1": [
            6528,
            896
        ],
        "pos2": [
            6656,
            1664
        ]
    },
    /* ... */
}

```

## Future extension ideas

It should be possible to store seabed heightmap as a separate layer, rather than rely on the in-game generator. That'd allow to exploit the great looks of the clean 3.1-style water even further.

Feature stats (a list of kinds of possible huts, boulders, trees, other destructible and indestructible neutral objects on the map) should probably be part of the map as well, or at least merged from both the base game and the map. Unlike droid or structure stats, they don't affect game balance, and custom tilesets call for custom features (think of palm tree models for the paradise tileset or crystals for the volcanic tileset, you cannot expect the base game to pre-define all variants).

Radar and map-preview color palettes can probably be re-defined by the map, rather than using any single one of the three existing palettes. Alternatively, the map can provide its own completely customized images for the preview and the radar.

