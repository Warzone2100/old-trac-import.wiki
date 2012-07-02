## Location of Txt Files

[[TOC]]

| Windows: | `C:\Program Files\Warzone 2100\mp.wz` |
| --- | --- |
| Linux: | `/usr/share/games/warzone2100/mp.wz` |

This is a zip archive (it can be renamed to mp.zip and extracted), and contains a folder named /stats/ which contains the files mentioned below.

base.wz = Campaign

mp.wz = Multiplayer

All .txt files are in CSV (Comma Separated Values) format. This means that you can (and *should*) rename them to .csv files, then open them with a spreadsheet application such as Excel. Remember to rename them back to .txt when you are done.

Note: If you are using Open Office, you can open the *.txt files directly in the Calc spreadsheet by choosing **Text CSV** in the Filter setting (scroll down) in the Open dialog.

## assignweapons.txt

This file contains a list of unit templates to assign various weapons to. (See templates.txt below for more information on unit templates.)

|# Value|# Description|
| --- | --- |
| TemplateName | The internal name of template to assign weapon(s) to. The template must exist in templates.txt. |
| Weapon1Name | The internal name of the 1st weapon. |
| Weapon2Name | The internal name of the 2nd weapon. |
| Weapon3Name | The internal name of the 3rd weapon. |
| player | The player/faction id of the template (same as in templates.txt), but it's obsolete in MP/Skirmish. |
--------------------
## body.txt

Fields, from left to right in comma separated file:
```
BodyName, techLevel, size, buildPower, buildPoints, weight, bodyPoints, gfxFile, systemPoints, weaponSlots, powerOutput, front_kinetic_armor(*), front_thermal_armor(*), rear_kinetic_armor(*), rear_thermal_armor(*), left_kinetic_armor(*), left_thermal_armor(*), right_kinetic_armor(*), right_thermal_armor(*), top_kinetic_armor(*), top_thermal_armor(*), bottom_kinetic_armor(*), bottom_thermal_armor(*), otherGfxFile, designable
```
|# Value|# Description|
| --- | --- |
| BodyName | Internal Name. In-game name is in names.txt |
| buildPower | The price of the body. |
| buildPoints | The buildpoints of a body, affects time to build. Buildtime = buildpoints/factory buildpoints per second |
| weight | Weight of body; may affect droid speed. |
| bodyPoints | HP of the body. |
| gfxFile | Pie model of body. |
| systemPoints | *unused* |
| weaponSlots | Maximum number of weapons that can be installed on this body, can currently be up to 3. |
| powerOutput | Power output of the engine, may affect droid speed. |
| [direction]_kinetic_armor | the kinetic armor of [direction], anything but flame/laser/incendiary/firebomb/lassat is kinetic weapon and damages kinetic damage. |
| [direction*]_thermal_armor | the thermal armor of [direction]. |
| designable | 1 # Body appears in design screen. 0 It doesn't. |

** The vehicle can be hit from 6 different directions(front, rear, left, right, top, bottom), and each of them can have separate armor values.*

### Body ID's

||# The Project||# New Paradigm||# Collective||# Nexus|
| --- | --- | --- | --- | --- | --- | --- | --- |
| Viper | Body1REC | Bug | Body4ABT | Leopard | Body2SUP | Retaliation | Body3MBT |  |
| Cobra | Body5REC | Scorpion | Body8MBT | Panther | Body6SUPP | Retribution | Body7ABT |  |
| Python | Body11ABT | Mantis | Body12SUP | Tiger | Body9REC | Vengeance | Body10MBT |  |
||||||||# Super-Heavy|
|| Wyvern || Body13SUP || Dragon || Body14SUP |
--------------------
## bodypropulsionimd.txt

This file matches bodies to propulsion graphics. This is important because bodies of different sizes need different propulsion graphics.

|# Value|# Description|
| --- | --- |
| Body name | From body.txt |
| Propulsion name | From propulsion.txt |
| Left IMD | IMD of left side |
| Right IMD | Optional; if not present, left is used instead. |
| Ignored | *unused* |
--------------------
## brain.txt (needs help)

This is distinct from *weapons* named "Command Turret" - ONLY the entries shown here will be recognized as actual commander brains able to lead units in groups.  Otherwise, even if the assigned weapon is made available through scripting or research, it will only be a weapon turret, not a commander.

|# Value|# Description|
| --- | --- |
| Brain name | Internal name of commander brain. |
| ? | Level (presumably unused) |
| Cost | Power required to build this component |
| Build points | Time required to build this component |
| Weight | Weight of this component |
| ? | ? |
| ? | ? |
| ? | Internal name of weapon (e.g. command turret) assigned to this brain. |
| ? | ? |

Commander brains can in fact utilize any type of ground weapon, not just designated Command Turrets.  Also note that build power/time/weight are *in addition to* the stats of the weapon; for this reason they are usually zero, but can be adjusted nonetheless.
--------------------

## construction.txt (needs help)

|# Value|# Description|
| --- | --- |
| Name | Internal name of turret |
| Level | *unused* |
| Cost | Cost of turret |
| Build points (BP) | Time required to manufacture this component. |
| Weight | Weight of turret |
| ? | ? |
| ? | ? |
| Hit Points (HP) | HP of turret. Affects vechile HP. |
| Turret GFX | Pie file of turret graphics |
| ? GFX | Secondary Pie file of turret graphics? |
| Build points (BP) | Truck Build Points, aka how quickly the truck can build structures. (Total time required = Structure BP / Truck BP)|
| Designable | Whether it appears on the Design Screen; if so, it must be enabled through research. |
--------------------
## ecm.txt (needs help)

Information about different kinds of ECM turrets.  These suppsedly jam enemy sensors, but so far the only turret defined here is the Repair Station turret, because structures cannot actually equip repair turrets.

| ? | Internal name of ECM? |
| --- | --- |
| ? | *unused* |
| ? | ? |
| ? | ? |
| ? | ? |
| ? | ? |
| ? | ? |
| ? | ? |
| ? | .pie graphics to use? |
| ? | ? |
| ? | ? |
| ? | ECM power, or ECM range? |
| ? | Designable? |

--------------------
## features.txt

|# Value|# Description|
| --- | --- |
| Internal Name | Internal name of the feature |
| Width | Width of the feature (x-axis) |
| Breadth | Breadth/length of the feature (z-axis) |
| Damagable | Whether or not the feature is damagable, if set to 0, the 'x' cursor will appear instead of the 'attack' cursor. |
| Armour | Armour of the feature, similar to armour used on buildings. |
| Body Points | HP of feature |
| Gfx File | 
Name of feature graphics file |
| Type | Type of feature (can be: GENERIC ARTEFACT, OIL RESOURCE, BOULDER, VEHICLE, BUILDING, OIL DRUM, TREE or SKYSCRAPER (all other types are unused)) |
| --- | --- |
| TileDraw | *unused* |
| AllowLOS | (LOS=Line Of Sight) Whether of not units and structures can see through them and shoot at objects behind them |
| VisibleAtStart | Whether or not the feature is visible even if you haven't explored that area of terrain yet |
--------------------
## functions.txt (needs help)

This is a list of various functionalities that are applied to various units, structures, and research items.

|# Column|# Value|# Description|
| --- | --- | --- |
| 1 | ? | Type of function |
| 2 | ? | Internal name of structure, feature, structure function (see structurefunctions.txt), or research function (see researchfunctions.txt) to apply function to. |

The following function types are present:

### Power Generator

| 3 | ? | ? |
| --- | --- | --- |
| 4 | ? | Amount of power generated |
| 5 | ? | ? |
| 6 | ? | ? |
| 7 | ? | ? |
| 8 | ? | ? |

### Power Upgrade

| 3 | ? | Multiplier (100% + this%) to apply to power generation rates |
| --- | --- | --- |

### Production

| 3 | ? | ? |
| --- | --- | --- |
| 4 | ? | Rate at which factory produces units (in build points per second) |

### Production Upgrade

| 3 | ? | Applies to tank factories? |
| --- | --- | --- |
| 4 | ? | Applies to cyborg factories? |
| 5 | ? | Applies to VTOL factories? |
| 6 | ? | Multiplier to apply to production rates |

### ReArm

| 3 | ? | VTOL rearming speed (build points per second) |
| --- | --- | --- |

### ReArm Upgrade

| 3 | ? | Multiplier to apply to rearming rates |
| --- | --- | --- |

### Repair Droid

| 3 | ? | Rate at which the structure repairs damaged units |
| --- | --- | --- |

### Repair Upgrade

| 3 | ? | Multiplier to apply to repair rates (might only affect Repair Facilities) |
| --- | --- | --- |

### Research

| 3 | ? | Rate at which research is done (research points per second) |
| --- | --- | --- |

### Research Upgrade

| 3 | ? | Multiplier to apply to research rates |
| --- | --- | --- |

### Resource

| 3 | ? | Unknown. Might have been used for setting a limit on how much oil was present on a resource, but seems to be unused now. |
| --- | --- | --- |

### Structure Upgrade

| 3 | ? | Multiplier to apply to base structures' kinetic and thermal armor |
| --- | --- | --- |
| 4 | ? | Multiplier to apply to base structures' HP |
| 5 | ? | Multiplier to apply to base structures' resistance towards NEXUS absorption |

### VehicleBody Upgrade

| 3 | ? | Multiplier to apply to droid engine power |
| --- | --- | --- |
| 4 | ? | Multiplier to apply to droid HP |
| 5 | ? | Multiplier to apply to droid kinetic armor |
| 6 | ? | Multiplier to apply to droid thermal armor |
| 7 | ? | Applies to vehicles? |
| 8 | ? | Applies to Cyborgs? |

### VehicleConst Upgrade

| 3 | ? | Multiplier to apply to building construction rates |
| --- | --- | --- |

### VehicleECM Upgrade

| 3 | ? | Unknown. May be either an increase in ECM power, or ECM range. |
| --- | --- | --- |

### VehicleRepair Upgrade

| 3 | ? | May be an increase in auto-repair (and/or possibly droid repair) rates. |
| --- | --- | --- |

### VehicleSensor Upgrade

| 3 | ? | Multiplier to apply to sensor ranges |
| --- | --- | --- |

### WallDefence Upgrade

| 3 | ? | Multiplier to apply to defenses' kinetic and thermal armor |
| --- | --- | --- |
| 4 | ? | Multiplier to apply to defenses' HP |

### Wall Function

| 3 | ? | Internal name of structure to turn certain other structures into, when they're adjacent to a structure with the *Basic Wall Function* (See structurefunctions.txt) |
| --- | --- | --- |

### Weapon Upgrade

| 3 | ? | Weapon line to apply upgrade to (See weaponSubClass in weapons.txt) |
| --- | --- | --- |
| 4 | ? | Multiplier to apply to weapons' rate-of-fire (The weapon's reload value is equal to its base value X (100 - upgrade)% ) |
| 5 | ? | Multiplier to apply to weapons' short-range accuracy? |
| 6 | ? | Multiplier to apply to weapons' long-range accuracy? |
| 7 | ? | Multiplier to apply to weapon damage |
| 8 | ? | Multiplier to apply to splash damage |
| 9 | ? | Multiplier to apply to burn damage |
| 10 | ? | ? |
--------------------
## propulsion.txt

|# Value|# Description|
| --- | --- |
| Propulsion name | Internal name |
| Ignored | *unused* |
| Build power | Price of propulsion. |
| Build points | Affects time to build. Build time = build points / factory build points per second |
| Weight | Affects speed |
| Ignored | *unused* |
| Ignored | *unused* |
| Body points | Percentage of body HP added to droid HP |
| IMD name | IMD in design/research list |
| Propulsion type | One of Half-Tracked, Hover, Wheeled, Tracked, Legged, Lift, or Jump |
| Max speed | Maximum speed |
| Designable | Can it be designed. |
--------------------
## propulsionsounds.txt (needs help)

| ? | Internal name of propulsion type |
| --- | --- |
| ? | sound to play when unit starts moving |
| ? | ? |
| ? | ? |
| ? | sound to play while unit is moving |
| ? | ? |
| ? | sound to play when unit stops moving |
| ? | ? |
--------------------
## propulsiontype.txt (needs help)

| ? | Internal name of propulsion type |
| --- | --- |
| ? | Whether the propulsion is GROUND or AIR |
| ? | Some sort of multiplier for engine power? |
--------------------
## repair.txt (needs help)

|# Value|# Description|
| --- | --- |
| Name | Internal name of turret |
| Level | *unused* |
| Cost | Cost of turret |
| Build points (BP) | BP of turret. Affects time to build unit. |
| Weight | Weight of turret |
| ? | ? |
| ? | ? |
| ? | ? |
| Type |  Type of repair. Can be DEFAULT(Internal- f.e.Auto Repair) or TURRET(External-f.e. Heavy Repair Turret). |
| Turret GFX | Pie file of turret graphics |
| Mount GFX | Pie file of mount graphics |
| Build Points (BP) | How quickly the turret repairs fellow units. 1 BP = 1 HP |
| RepairSpeed | How fast it repairs; time = 1/10 seconds |
| Designable | Is turret designable? |
--------------------
## sensor.txt

|# Value|# Description|
| --- | --- |
| sensor name | Internal name |
| Ignored | *unused* |
| build power | Price of sensor |
| build points | Time to build/manufacture |
| weight | Affects speed |
| Ignored | *unused* |
| Ignored | *unused* |
| body points | HP of sensor |
| model graphics file | Graphics |
| mount graphics file | Graphics |
| range | View range (1/128 tiles) |
| location | one of TURRET (add-on) or DEFAULT (built-in) |
| type | one of STANDARD, INDIRECT CB, VTOL CB, VTOL INTERCEPT, or SUPER |
| Ignored | *unused* |
| sensor power | Sensor power. How much ECM power it can overcome. |
| designable? | Can it be designed? |
--------------------
## structurefunctions.txt (needs help)

| ? | Internal name of structure to assign function to |
| --- | --- |
| ? | Internal name of function (from functions.txt) to assign to structure |
| ? | ? (possibly unused) |
--------------------
## structuremodifier.txt (needs help)

| ? | Internal name of weapon multiplier (which is used for *weaponEffect* on weapons.txt) |
| --- | --- |
| ? | Internal name of structure armor type (which is used for *strength* in structures.txt) |
| ? | multiplicative value to assign when weapon does damage to target structure |
--------------------
## structures.txt

Note: if your mod has too many structures, some of them may fail to show up in the build menu when using the "give all" cheat. Also, if some of the structures in such a list are meant to have limits, then these limits might not be applied properly, UNLESS the structures were located close to the top of the list.

Fields, from left to right in comma separated file:
```
StructureName, type, techLevel, strength, terrainType, baseWidth, baseBreadth, foundation, buildPoints, height, armourValue, bodyPoints, repairSystem, powerToBuild, dummyVal1, resistance, dummyVal2, sizeModifier, ecmType, sensorType, weapSlots, GfxFile, baseIMD, numFuncs, numWeaps
```

|# Value|# Description|
| --- | --- |
| StructureName | The internal name of the structure. |
| type | Type of the structure: DEFEND, FACTORY, POWER GENERATOR, WALL, CORNER, DOOR etc. |
| techLevel | *unused* |
| strength | Armor type of the structure, SOFT, MEDIUM, HARD, BUNKER. Controls which weapon types it's effective against. |
| terrainType | ??? |
| baseWidth | Number of Y tiles used by this structure. Size on map = baseWidth * baseHeight |
| baseBreadth | Number of X tiles used by this structure. Size on map = baseWidth * baseHeight |
| foundation | *unused* |
| buildPoints | The build points of a structure; affects time to build. Buildtime = buildpoints/truck buildpoints per second |
| height | The height of the structure. Affects whether or not it can fire over walls. |
| armourValue | Armor against both kinetic and thermal weapons. |
| bodyPoints | HP of the structure. |
| repairSystem | The internal name of repair turret. NULL if not repair facility. |
| powerToBuild | Price of this structure. |
| dummyVal1 | *unused* |
| resistance | Resistance points to NEXUS convert/capture weapons. |
| dummyVal2 | *unused* |
| sizeModifier | *unused* |
| ecmType | The internal name of ECM turret. NULL if not ECM tower. |
| sensorType | The internal name of sensor component. Affects visibility range; can be sensor turret. |
| weapSlots | The number of weapons that can be installed on this structure, current MAX is 4. Might be obsoleted by numWeaps. |
| GfxFile | The pie model name used by this structure. |
| baseIMD | The base pie/texture below the structure. |
| numFuncs | The number of functionalities of a structure. Note: if the structure has no entries in structurefunctions.txt, then this NEEDS to be set to 0. Otherwise, the game may crash. |
| numWeaps | The number of weapons that can be installed on this structure, current MAX is 4. |
--------------------
## structureweapons.txt

This file contains a list of structures to assign various weapons to.

|# Value|# Description|
| --- | --- |
| StructureName | The internal name of structure to assign weapon(s) to. The structure must exist in structures.txt. |
| Weapon1Name | The internal name of the 1st weapon. |
| Weapon2Name | The internal name of the 2nd weapon. |
| Weapon3Name | The internal name of the 3rd weapon. |
| Weapon4Name | The internal name of the 4th weapon. |
| dummyValue | *unused* |
--------------------
## templates.txt

This file contains a list of unit templates that the AI and FlaME maps may use to create certain units. This list also contains a number of non-designable, but sometimes buildable, unit templates, including Cyborgs, various Scavenger units, and the Cyborg Transport to name a few.

|# Value|# Description|
| --- | --- |
| templateName | Internal name of the template. |
| templateID | Template ID, only used by specific scripting functions it seems. Note: Needs to be unique. Otherwise, strange glitches (such as creating the wrong unit template) may happen. |
| compBody | The internal name of body used by this template. |
| compBrain | The internal name of the commander turret used by this template. NULL if not commander template. |
| compConstruct | The internal name of the truck turret used by this template. NULL if not truck template. |
| compECM | The internal name of the ECM turret used by this template. NULL if not ECM. |
| Available | YES/NO ,defines whether the template can be built by human player. |
| compPropulsion | The internal name of propulsion used by this template. |
| compRepair | The internal name of the repair turret used by this template. NULL if not repair template. |
| type | Type of the template, DROID, CYBORG, TRANSPORTER or PERSON (tank, cyborg, transport or scavenger) |
| compSensor | The internal name of the sensor used by this template. Controls visibility radius for non-sensor-turret units. |
| numWeapons | The number of weapons of this template, needs to correspond assignweapons.txt's weapon assignments. |
--------------------
## terraintable.txt (needs help)

| 1 | ? | ID of terrain. |
| --- | --- | --- |
| | | 0 for TER_SAND |
| | | 1 for TER_SANDYBRUSH |
| | | 2 for TER_BAKEDEARTH |
| | | 3 for TER_GREENMUD |
| | | 4 for TER_REDBRUSH |
| | | 5 for TER_PINKROCK |
| | | 6 for TER_ROAD |
| | | 7 for TER_WATER |
| | | 8 for TER_CLIFFFACE |
| | | 9 for TER_RUBBLE |
| | | 10 for TER_SHEETICE |
| | | 11 for TER_SLUSH |
| 2 | ? | ID of propulsion type |
| | | 0 for Wheeled |
| | | 1 for Tracked |
| | | 2 for Legged |
| | | 3 for Hover |
| | | 5 for Lift |
| | | 7 for Half-Tracked |
| 3 | ? | Multiplier to apply to engine power when propulsion type moves across terrain |
--------------------
## weaponmodifier.txt (needs help)

| ? | Internal name of weapon multiplier (which is used for *weaponEffect* on weapons.txt) |
| --- | --- |
| ? | Internal name of propulsion armor type (which is used for *Propulsion type* in propulsion.txt) |
| ? | multiplicative value to assign when weapon does damage to target unit |
--------------------
## weapons.txt

Fields, from left to right in comma separated file:
```
WeaponName, techLevel, buildPower, buildPoints, weight, hitPoints, systemPoints, body, GfxFile, MountGfx, muzzleGfx, flightGfx, hitGfx, missGfx, waterGfx, trailGfx, shortRange, longRange, shortHit, longHit, firePause, numExplosions, numRounds, reloadTime, damage, radius, radiusHit, radiusDamage, incenTime, incenDamage, incenRadius, directLife, radiusLife, flightSpeed, indirectHeight, fireOnMove, weaponClass, weaponSubClass, movement, weaponEffect, rotate, maxElevation, minElevation, facePlayer, faceInFlight, recoilValue, minRange, LightWorld, effectSize, surfaceToAir, numAttackRuns, designable, penetrate(*)
```

|# Value|# Description|
| --- | --- |
| WeaponName | Internal Name. In-game name is in names.txt |
| TechLevel | *unused* |
| buildPower | The price of the weapon. |
| buildPoints | The build points of a weapon; affects time to build. Buildtime = buildpoints/factory buildpoints per second |
| weight | Weight of weapon; may affect droid speed. |
| hitPoints | *unused* |
| systemPoints | *unused* |
| body | HP of the weapon. total HP = 1 + body HP x (100+propulsion HP)/100 + turret(s) HP |
| GfxFile | Pie model of weapon body. |
| MountGfx | Pie model of weapon barrel. |
| muzzleGfx | Muzzle flash pie model displayed upon firing. |
| flightGfx | Projectile pie model used by weapon. |
| hitGfx | Impact pie model when it hits objects. |
| missGfx | Miss pie model when it misses and hits ground. |
| waterGfx | Water pie model when it misses and hits water. |
| trailGfx | Weapon trail pie model during flight. |
| shortRange | Range of weapon to use short-range accuracy (1/128 tiles). |
| longRange | Range of weapon to use long-range accuracy (1/128 tiles). |
| shortHit | Hit chance of shortRange shots. |
| longHit | Hit chance of longRange shots. |
| firePause | Pause between shots (1/10 seconds). |
| numExplosions | *unused* |
| numRounds | The number of rounds of a salvo weapon. (Ripple, angel etc). 0 = not a salvo weapon |
| reloadTime | Time required to fully reload a salvo weapon. For non-salvo weapons, see firePause. |
| damage | Weapon damage. |
| radius | The splash radius of weapon. |
| radiusHit | Chance to do splash damage. |
| radiusDamage | Splash damage. |
| incenTime | Time the target stays on fire (1/10 seconds). |
| incenDamage | Incendiary damage per second target takes while being on fire. |
| incenRadius | Splash radius of on-fire effect. |
| directLife | Time to live after impact (flame weapon projectile) |
| radiusLife | Splash's time to live after impact (flame weapon) |
| flightSpeed | Velocity of weapon project (1/128 tiles per 1/10 second). |
| indirectHeight | Indirect weapon flight height. |
| fireOnMove | YES # fire on move without accuracy penalties; NO impossible to fire on move; PARTIAL = fire on move with accuracy penalties |
| weaponClass | Weapon class. HEAT or KINETIC. Controls which armor type the damage is reduced by. |
| weaponSubClass | Weapon subclass. Controls which upgrades the weapon is affected by. |
| movement | Weapon's movement type: DIRECT, INDIRECT, HOMING-DIRECT, and ERRATIC-DIRECT |
| weaponEffect | Weapon type. Controls what targets it's effective against (modifiers). |
| rotate | Turret rotation limits of weapon. |
| maxElevation | Max pitch of turret. Range: [0,90] |
| minElevation | Min pitch of turret. Range:  [0,-90] |
| facePlayer | YES # HitGfx, MissGfx and WaterGfx always face player view; NO impact Gfx do not face player view |
| faceInFlight |  YES # projectile always face player view; NO projectile always not face player view |
| recoilValue | Recoil value of turret. |
| minRange | Minimal range of indirect weapon. |
| LightWorld | 1 = Lights up terrain around where it hits |
| effectSize | Size(scale) of special/particle effects of weapon. |
| surfaceToAir | 0 # ground only; 1 air only; 100 = both |
| numAttackRuns | Number of attack runs of vtol. |
| designable | Whether weapon appears in design screen. |
| penetrate | 1 = Projectile goes through target and can continue and damage objects behind it. |

### Weapon ID's

||# Machineguns|
| --- | --- |
| Machinegun | MG1Mk1 |
| Twin Machinegun | MG2Mk1 |
| Heavy Machinegun | MG3Mk1 |
| Assault Gun | MG4ROTARYMk1 |
| Twin Assault Gun | MG5TWINROTARY |
| VTOL Machinegun | MG1-VTOL |
| VTOL Twin Machinegun | MG2-VTOL |
| VTOL Heavy Machinegun | MG3-VTOL |
| VTOL Assault Gun | MG4ROTARY-VTOL |
||# Cannons|
| Light Cannon | Cannon1Mk1 |
| Medium Cannon | Cannon2A-TMk1 |
| Heavy Cannon | Cannon375mmMk1 |
| Twin Heavy Cannon | Cannon400mmMk1 |
| HPV Cannon | Cannon4AUTOMk1 |
| Assault Cannon | Cannon5VulcanMk1 |
| Twin Assault Cannon | Cannon6TwinAslt |
| Plasma Cannon | Laser4-PlasmaCannon |
| VTOL Cannon | Cannon1-VTOL |  |
| VTOL HPV Cannon | Cannon4AUTO-VTOL |
| VTOL Assault Cannon | Cannon5Vulcan-VTOL |
||# Flamers|
| Flamer | Flame1Mk1 |
| Inferno | Flame2 |
| Plasmite Flamer | PlasmiteFlamer |
||# Mortars|
| Mortar | Mortar1Mk1 |
| Bombard | Mortar2Mk1 |
| Pepperpot | Mortar3ROTARYMk1 |
| Incendiary Mortar | Mortar-Incenediary |
||# Howitzers|
| Howitzer | Howitzer105Mk1 |
| Ground Shaker | Howitzer150Mk1 |
| Hellstorm | Howitzer03-Rot |
| Incendiary Howitzer | Howitzer-Incenediary |
||# Rockets|
| Mini-Pod Rockets | Rocket-Pod |
| Mini-Rocket Artillery | Rocket-MRL |
| Lancer | Rocket-LtA-T |
| Bunker Buster | Rocket-BB |
| Ripple Rockets | Rocket-IDF |
| Tank Killer | Rocket-HvyA-T |
| VTOL Mini-Pod Rockets | Rocket-VTOL-Pod |
| VTOL Lancer | Rocket-VTOL-LtA-T |
| VTOL Bunker Buster | Rocket-VTOL-BB |
| VTOL Tank Killer | Rocket-VTOL-HvyA-T |
||# Missiles|
| Scourge Missile | Missile-A-T |
| Angel Missile | Missile-MdArt |
| Archangel Missile | Missile-HvyArt |
| VTOL Scourge Missile | Missile-VTOL-AT |
| Avenger SAM | Missile-LtSAM |
| Vindicator SAM | Missile-HvySAM |
||# Rail Guns|
| Needle Gun | RailGun1Mk1 |
| Rail Gun | RailGun2Mk1 |
| Gauss Cannon | RailGun3Mk1 |
| VTOL Needle Gun | RailGun1-VTOL |
| VTOL Rail Gun | RailGun2-VTOL |
||# Lasers|
| Flashlight | Laser3BEAMMk1 |
| Pulse Laser | Laser2PULSEMk1 |
| Heavy Laser | HeavyLaser |
| VTOL Flashlight | Laser3BEAM-VTOL |
| VTOL Pulse Laser | Laser2PULSE-VTOL |
| VTOL Heavy Laser | HeavyLaser-VTOL |
| Stormbringer AA Laser | AAGunLaser |
||# Anti-Air|
| Whirlwind AA Turret | QuadRotAAGun |
| Cyclone Flak Turret | AAGun2Mk1 |
| Hurricane AA Turret | QuadMg1AAGun |
||# VTOL Bombs|
| VTOL Cluster Bombs | Bomb1-VTOL-LtHE |
| VTOL Phosphor Bombs | Bomb3-VTOL-LtINC |
| VTOL Thermite Bombs | Bomb4-VTOL-HvyINC |
| VTOL HEAP Bombs | Bomb2-VTOL-HvHE |
| VTOL Plasmite Bombs | Bomb5-VTOL-Plasmite |
||# Electronical Weapons|
| Nexus Link Turret | SpyTurret01 |
| EMP Cannon | EMP-Cannon |
| EMP Mortar | MortarEMP |
| EMP Missile Launcher | Bomb6-VTOL-EMP |
||# Command Turrets|
| Command Turret I | CommandTurret1 |
| Command Turret II | CommandTurret2 |
| Command Turret III | CommandTurret3 |
| Command Turret IV | CommandTurret4 |
--------------------
## weaponsounds.txt (needs help)

| ? | Internal name of weapon turret |
| --- | --- |
| ? | sound to use when weapon is fired |
| ? | impact sound to use |
| ? | ? (possibly unused) |
--------------------
## Research Stats

Inside the stats folder is another folder titled "research". In that folder should be another folder titled "multiplayer" (for multiplayer/skirmish matches), where the following stat files can be found:

### prresearch.txt (needs help)

| ? | Internal name of research item |
| --- | --- |
| ? | Internal name of prerequisite research item |
| ? | ? (possibly unused) |

### redcomponents.txt (needs help)

| Research ID | Internal name of research item |
| --- | --- |
| Component ID | Internal name of component to make obsolete once the research is complete |
| ? | Type of Component ID |
| unused | *unused* |

### redstructure.txt (needs help)

| Research ID | Internal name of research item |
| --- | --- |
| Structure ID | Internal name of structure to make obsolete once the research is complete |
| ? | ? |
| ? | ? |

### research.txt

|# Value|# Description|
| --- | --- |
| Name | The internal name of the research topic |
| Tech level | *unused* |
| Subgroup icon ID | Left research icon |
| Tech Code | Zero if major tech, one if minor tech. Affects whether or not "Major research completed" is played, and whether or not it appears in Intelligence. |
| Icon ID | Right research icon. |
| IMD name | IMD to display for tech |
| IMD2 name | *unused* |
| msgName | Message in Intelligence screen for tech; must be zero for minor techs |
| struct name | if non-zero, use this for research graphics |
| comp name | if non-zero, use this for research graphics |
| comp type | if previous was non-zero, indicate what type of component it s |
| Research points | Points cost to research it (price = points/32, capped at 450) |
| keyTopic | Is it a key topic? Visual effect only. |
| PR required | Number of prerequisites required |
| Function results | Number of functions associated with it |
| Structures | Number of structures that are prerequisites for this tech |
| Redundant structures | Number of structures that are made redundant as a result |
| Structure results | Number of structures that are made available to build as a result |
| Redundant components | Number of components that are made redundant as a result |
| Components results | Number of components that are made available for design as a result |

### researchfunctions.txt (needs verification)

| Research ID | Internal name of research item |
| --- | --- |
| Function ID | Internal name of function (from functions.txt) to apply when the research is completed |
| unused | *unused* |

### researchstruct.txt (needs verification)

| Research ID | Internal name of research item |
| --- | --- |
| Structure ID | Internal name of structure that needs to be present on the field in order to be able to research the item |
| unused | *unused* |

### resultcomponent.txt (needs verification)

| Research ID | Internal name of research item |
| --- | --- |
| Component ID | Internal name of component that is made available when the item is researched |
| Type | Component's type (BODY, PROPULSION, WEAPON, etc.) |
| Replaced Component | When the item is researched, all units with this component will have that component replaced with the component mentioned in *Component ID* |
| Replaced Type | Replaced component's type |
| unused | *unused* |

### resultstructure.txt (needs verification)

| Research ID | Internal name of research item |
| --- | --- |
| Structure ID | Internal name of structure that's made available when the item is researched |
| unused | *unused* |
| unused | *unused* |
