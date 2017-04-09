[[TOC]]

# What is **jscam?**

An ongoing project of converting the classic campaign scenario scripts into our new scripting language, which is *JavaScript*, from the old scripting language used by the original game and usually referred to as *WZScript*. For short, we shall refer to the campaign written in the new language as **jscam**, and to the campaign written in the old language as **wzcam**.

### **jscam** Purposes

 * JavaScript is highly superior to WZScript. It allows reducing code duplication, according to the "Don't Repeat Yourself" principle, currently giving ~5 times reduction in scenario code size, with the same functionality. For example, it took around 900 lines of WZScript code and 200 lines of WZScript data to describe `CAM1B` in **wzcam**, which was reduced to 120 lines of JavaScript and 130 lines of INI map labels in **jscam**.

 * The original campaign has long-standing bugs involving broken victory conditions and AI misbehavior on certain missions. On some missions, even the exact objectives are far from clear. Due to huge code duplication of WZScript, fixing most of the bugs requires fixing the same thing in multiple sections of the code, and forgetting one of those may only make things worse. A rewrite would ensure that each scenario defines clear objectives and clear event handlers in a clear way in a single place which is easy to find, debug, and fix.

 * Improved script debugging facilities are being introduced during rewrite. As soon as debug mode is enabled, you are informed about any internal under-the-hood event, and important map areas are highlighted. For the user, even outside debug mode, verbose error messages are provided to detect any bug in campaign scripts, even if it had no instant visible effect, to simplify bug reporting.

 * A lot of **jscam** code is reusable. The project exports a JavaScript library, further referred to as **libcampaign.js**, which contains reusable functions and event handlers. This not only further reduces code duplication and testability, but also provides a solid basis for creating custom campaign mods, which would be able to import **libcampaign.js** for their purposes.

### **jscam** Obligations

 * Any significant changes in campaign story or gameplay are AGAINST the purposes of this project and regarded as bugs. Only campaign internal code is being reworked.

 * Any bugs found in **wzcam** would be fixed though. This includes AI misbehavior, broken victory conditions, certain cheat-like exploits. In case when it is unobvious whether a certain behavior of **wzcam** is a bug or a feature, and it ends up fixed/changed, it is announced on this page.

 * Extremely minor changes are allowed. For example, we cannot guarantee that each tiny enemy unit would move exactly like in the original campaign. It should just move roughly in the right direction, in terms of "attack the enemy", "run away", "protect a location". Any improvements in this field are, of course, accepted if a good implementation is proposed. But mostly such issues would be left to "if nobody cares, why fix, close enough anyway".

* Whenever different versions of **wzcam** are found to behave differently (say, 3.x is found to be different from 1.x), **jscam** attempts to mimic the older version.

----

## Communication and coordination

Everything is being discussed on the forums (http://forums.wz2100.net/viewtopic.php?f=35&t=11872). We may stay in the IRC from time to time (http://wz2100.net/webchat/).

If you have some code you propose for inclusion, please upload it to http://developer.wz2100.net/ticket/4234 . If you want to share the whole files, it's ok to attach whole files. If you changed existing files, it's a good idea to share a patch instead (along the lines of `git commit -am "Description"` and `git format-patch -1`).

### Testing and Reporting Bugs

Every time a level is committed to **master** branch, it should already be working, and by downloading the latest buildbot snapshot (http://buildbot.wz2100.net/files/), you can run the campaign to test it.

If you encounter a crash (either a program crash, or a script crash, indicated by unwanted messages in log), please report it on the forums and attach the log (FileLocations).

If you encounter a misbehavior, try to explain it as clearly as possible.

You may want to try investigating the problem deeper yourself, which may also be helpful. In this case, enabling cheat mode (cheats) would give you an extra information in the command line, like "the factory starts producing units", "an enemy base has been eliminated", etc, to let you understand the sequence of events which caused the problem.

### Level Status

The person in bold does most of the stuff on the level, blame him.

`CAM_1A` - done, by **NoQ**.

`CAM_1B` - done, by **NoQ**.

`SUB_1_1S`, `SUB_1_1` - done, by **Berserk Cyborg**.

`SUB_1_2S`, `SUB_1_2` - done, by **NoQ**.

`SUB_1_3S`, `SUB_1_3` - done, by **NoQ**.

`CAM_1C` - done, by **NoQ**.

`CAM_1CA` - done, by **NoQ**.

`SUB_1_4AS`, `SUB_1_4A` - in progress, by **NoQ**.

`CAM_1_5S`, `SUB_1_5` - done, by **Berserk Cyborg**.

`CAM_1_AC` - done, by **Berserk Cyborg**.

`CAM_1_7S`, `SUB_1_7` - done, by **Berserk Cyborg**.

`CAM_1_DS`, `SUB_1_D` - done, by **Berserk Cyborg**.

`CAM_1_END` - done, by **Berserk Cyborg**.

`CAM_2_A` - Done, by **Berserk Cyborg**.

`CAM_2_1S`, `CAM_2_1` - Done, by **Alpha993** and **Berserk Cyborg**.

`CAM_2_B` - in progress, by **Alpha993**.

`CAM_2_2S`, `CAM_2_2` - Done, by **Berserk Cyborg**.

`CAM_2_C` - Done, by **Berserk Cyborg**.

`CAM_2_5S`, `CAM_2_5` - Done, by **Berserk Cyborg**.

`CAM_2_DS`, `CAM_2_D` - Done, by **Berserk Cyborg**.

`CAM_2_6S`, `CAM_2_6` - Done, by **Berserk Cyborg**.

`CAM_2_7S`, `CAM_2_7` - In progress, by **Berserk Cyborg**.
----

## Cheats and debugging tricks

When running **jscam** levels in the debug (aka 'cheat') mode, 

### Scripted cheat codes

The following extra cheat codes, in addition to the standard cheats, were scripted up in **libcampaign.js** and are available in all converted levels.

* `let me win` - picks up all artifacts managed by **libcampaign.js** (even if they were not dropped yet) and causes victory.

* `win info` - displays victory condition status of **libcampaign.js**: how many artifacts were picked up / total, how many enemy bases were destroyed / total.

* `ascend LEVEL` - brings you straight to LEVEL. Causes `let me win` on the current level, but skips other intermediate levels completely: does not unlock technologies, does not move scroll limits, etc., so it's dirty but still often effective. Auto-capitalizes LEVEL and replaces `-` with `_` in LEVEL. Example: `ascend sub-1-2s`.

* `make cc` - enable command center functions (droid template design and minimap radar). Works even on offworld missions, where command center is not available.

----

## Known Bugs

Bugs in the newly written scripts, which need to be fixed:

* Harass from highground on `CAM_1B` is not reinforced from the highground factory after the recent changes in group management.

* one of the video sequences for 2-5S will complain about a missing directory and the first video sequence for Beta campaign has some missing text (the videos play fine).

* 2-1 transport is missing the sensor lock on animation after rescuing it.

* 1-1S the power module must be built ('let me win' will not work).
### External Bugs

Bugs in campaign that are in the game executable rather than in the scripts, and thus beyond the scope of **jscam**, but are still causing us troubles.

* Templates are currently messed up.

* Sensor tower is not flashed in `CAM_1B` because seen-events need further fixing in case an object and a group of the object are both subscribed for.

### Explicit Differences Between **wzcam** and **jscam**

* Early finish bonus: At the end of each level, for every second of remaining mission time, you receive 1.25x power you would have obtained by waiting till the end of the mission. This fixes the annoying necessity to wait till the end of every level.

* First level mission timer: unlimited in **wzcam**, set to 1 hour after power income becomes positive in **jscam**. The unlimited timer in **wzcam** allowed obtaining unlimited amounts of power or droid experience by simply leaving the game running over night, which was decided to be a cheat-like exploit.

* AI no longer produces unlimited number of trucks. He merely rebuilds trucks given at start of the level.

### Regressions found and fixed in **wzcam**

* It was noticed that since the removal of formation movement in 2.x, AI droid movement has been simplified significantly, which made most of the levels easier. **jscam** tries to emulate formation movement and behave more like the original game.

----

## Contributing

The **jscam** project could use your help! While being a complicated project with a barely visible instant effect, in fact, very little knowledge is required to be helpful.

### File Locations

All campaign data is located in `base.wz` physfs image (which is also a zip archive). In particular:

* Original **wzcam** scripts are located in:
  * `/script/data` - for `.vlo` files, which are data declaration files in WZScript.
  * `/script/text` - for `.slo` files, which is scenario logic in WZScript.

  There is one or two files of each type per campaign level -usually one for game rules, one for level-specific AI to control enemy units.
* New **jscam** scripts are located in `/script/campaign`.
  There is exactly one script file per level, plus **libcampaign.js** used by all levels, and **templates.js** for AI templates.

* Maps are in the same place in both campaigns - in `/wrf/cam{1,2,3}`. There is one map per level. Each map consists of `.gam` - a binary file you don't need to look into, `.wrf` list of additional files to load, and a folder which contains map terrain (unless linked from another map), enemy droids, structures, and now also **jscam** labels.

### Labeling

The first and the easiest step of porting any scenario is setting up map labels. Each label is a human-readable name, which can be assigned to:

* A POSITION on the map - a point coded by *x* and *y* coordinates.

* An AREA on the map - a rectangle coded by coordinates of top-left and bottom-right corner.

* A game OBJECT - droid, structure, feature - coded by unique ID of the object.

* A GROUP of game objects - coded by list of object IDs.

Labels are put in a special file called labels.ini in the campaign map directory, one per level. For example, for level `CAM1B`, the labels file is `/wrf/cam1/cam1b/labels.ini`.

You can help porting any scenario by listing all important areas, positions, objects and groups originally placed on the mission map, in labels.ini. You need to be reading the original WZScript data and code to understand what stuff it considers important.

While labelling, you don't really care what version of the game you are running. In fact, it would be nice if somebody runs the original 1.x release to see if anything got broken by 3.1.

**Obtaining IDs and coordinates by clicking in-game:**

When you have a campaign level running, enable cheat mode and click on stuff. When you click on an object, its ID is displayed in a console message. When you click on terrain, its point coordinates are displayed - both tile coordinates and "world" coordinates (tile coordinates x128). Labels are defined in terms of world coordinates.

**A few examples of useful labels from the wzcam source:**

* Enemy bases. To define an enemy base, we need a GROUP of structures this base consists of - factories, generators, towers - anything the player needs to destroy before he hears "Enemy base eliminated" message.

  Then we also need a list of dummy objects - eg. walls and huts - to "cleanup" once the base is destroyed, which is usually labeled as AREA, because there are much more dummy objects than critical objects.

  In fact, either GROUP or AREA is usually enough, no need to define both: by AREA we easily see what sensible objects are in the AREA, and by GROUP we can find the smallest AREA that surrounds all objects in the group. AREA is almost always more convenient (shorter to describe).

  Cleanup areas are usually coded in **wzcam** by `.slo` lines like:
  ```
  trigger obj1DeadTrig((numStructsButNotWallsInArea(enemy2, 2368, 10688, 4416, 12224) == 0), 20);
  ```
  This line probably describes an enemy base area, and should be transformed into an area label like:
  ```
    "area_6": {
        "label": "ScavengerBaseCleanupArea",
        "pos1": [
            2368,
            10688
        ],
        "pos2": [
            4416,
            12224
        ]
    },
  ```

* Enemy factories require a special attention. First, the factory itself needs an OBJECT label. Then, its assembly point (rally point - where units produced in this factory gather) needs a POSITION label.

  Here is a typical sample of WZScript `.slo` code that controls a factory:
```
event enm2Fact1Evnt(inactive)
{
	enm2Fact1Destroyed = buildingDestroyed (enm2ID, enemy2);
	if 	(enm2Fact1Destroyed)
	{
 		setEventTrigger(enm2Fact1Evnt, inactive);
	}
	else if (structureIdle(enm2) and (enemy2Build.members+enemy2Attack.members)<enemy2Tot)
	{

		if (enm2Fact1State == 0)
		{
			buildDroid (trike, enm2, enemy2, 1);
			enm2Fact1State = 1;
		}
		else if (enm2Fact1State == 1)
		{
			buildDroid (bloke, enm2, enemy2, 3);
			enm2Fact1State = 2;
		}
		else if (enm2Fact1State == 2)
		{
			buildDroid (buggy, enm2, enemy2, 1);	
			enm2Fact1State = 3;
		}
		else
		{
			buildDroid (jeep, enm2, enemy2, 1);	
			enm2Fact1State = 0;
		}
	}
}
```
  Here, `enm2` refers to a unique ID of a building which is our factory. We can find the numerical value of this ID in the respective `.vlo` file:
```
enm2		STRUCTURE	97	//base2=factory1
enm2ID		STRUCTUREID	97
```
  Finally, we can write out an OBJECT label for our factory:
```
    "object_2": {
        "id": 97,
        "label": "base4factory",
        "player": 7,
        "type": 1
    },
```
  Assembly points are usually defined in **wzcam** as:
```
	setAssemblyPoint (enm2, enm2Ass1X, enm2Ass1Y);
```
  Exact values of `enm2Ass1X` and `enm2Ass1Y` can be looked up in the respective `.vlo` file:
```
enm2Ass1X	int		3904
enm2Ass1Y	int		13760
```
  Then we can add a POSITION label for the assembly point:
```
    "position_13": {
        "label": "assembly4",
        "pos": [
            3904,
            13760
        ]
    },
```

  Additionally, `trike`, `bloke`, `buggy`, `jeep` is the list of droid templates this factory produces. You may also search for `enm2Fact1Evnt` to find production rate:
```
	setEventTrigger(enm2Fact1Evnt, enm2Fact1Trig);
```
  Then search for trigger name:
```
trigger enm2Fact1Trig(every,400);	//40 second build rate
```
  Even though this goes beyond the information required to create in the label, this information is still useful for the script writer.

* Tactical triggers. For example, if entering a certain area triggers a scavenger attack, then this area deserves an AREA label. Such labels should usually span across a chokepoint on the map, so that player couldn't avoid triggering the attack. Here is the **wzcam** code that triggers the very first scavenger raid in the first mission:
```
event raiderAttack(structureBeingBuilt(derek, player) and 
				   droidInArea(player, 4416,1600, 5824,3008), 10)
{
	orderGroupLoc(raidGroup, DORDER_SCOUT, 5056,2496);
	setEventTrigger(raiderAttack, inactive);
}
```
  It mentions an AREA of droids and a POSITION to raid into. You can see the AREA highlighted inside the game in debug mode:

  ![ wz2100-20141021_110350-CAM_1A.jpg](/jscam/ wz2100-20141021_110350-CAM_1A.jpg)

* Group of enemies. If a certain attack trigger triggers a group of enemies to attack, we need to label the group of enemies it triggers to attack. Usually an AREA. Here is an example of such group in **wzcam** `.slo` script, which is worth labeling:
```
	groupAddArea(raidGroup, enemy2, 3392,576, 3904,1088);
```

* Artifact positions. Either a POSITION, if the artifact is on open ground, or OBJECT, if the object needs to be destroyed and then drops and artifact.



Any labeling work, even if incomplete, may be helpful and is worth submitting. Try to give labels good names. For example, "FactoryOnTheHill" is better than "Factory2".

If you are writing labels.ini manually, it's convenient to have the game running, enable debug mode, and click on map or object to see coordinates or unique identifiers to include in labels.ini.

It should be also possible to draw map labels in FlaME, but it doesn't seem to work right when mission has its map linked from another mission rather than having its own map data.

### Mission scripting

Learn by example! Most of the things you need to know, and many useful code snippets, you will find by observing code of older missions. If this is not enough, JavaScript API documentation (http://buildbot.wz2100.net/files/javascript/javascript.html) should help. The documentation of **libcampaign.js** should soon be up there as well.

Most of the mission code can be written in one pass by reading WZScript code and digging through common WZScript patterns - factory production lists, attacked event reactions, etc. Then comes the debugging.

Try to clean up unused labels once the level is ready and working. There is a lot of dead code in **wzcam**.

Use `camTrace()` whenever you need to know what your scenario is doing, and leave `camDebug()` around only when you need to assert that something shouldn't happen. You'd love the backtraces provided by `camDebug()`, they make things so much easier to investigate.

### Hacking **libcampaign.js**

Whenever you find that some scenario code is duplicated in multiple scenarios, try to find a way of moving it to **libcampaign.js**. Of course, try to make this code as generic and universally useful as possible.

Whenever you change the existing public API, it's up to you to keep the old levels working!

Good use of `camDebug()` is essential in **libcampaign.js**, because it would make it easier to detect errors of API usage in the new code. For example, supplying a label instead of a group in a function argument should cause a debug warning.

# Attachments

- [wz2100-20141021_110350-CAM_1A.jpg](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/jscam/wz2100-20141021_110350-CAM_1A.jpg)
