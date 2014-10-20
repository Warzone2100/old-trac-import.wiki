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

## Communication

Everything is being discussed on the forums (http://forums.wz2100.net/viewtopic.php?f=35&t=11872). We may stay in the IRC from time to time (http://wz2100.net/webchat/).

## Level Status

The person in bold does most of the stuff on the level, blame him.

`CAM1A` - done, by **NoQ**.

`CAM1B` - done, by **NoQ**.

`CAM1-1S` - in progress, by **Goth Zagog-Thou**.


## Known Bugs

Bugs in the newly written scripts, which need to be fixed:

* Proximity beacons in `CAM1B` might not be working properly.

### External Bugs

Bugs in campaign that are in the game executable rather than in the scripts, and thus beyond the scope of **jscam**, but are still causing us troubles.

* Mission timers are currently messed up.

* Templates are currently messed up.

* Command center destruction or rebuilding does not cause minimap to appear or disappear, beyond the first level. Not sure if external, actually.

* Cheat mode on/off is not saved across levels. To enable debug features of the scripts after reaching the next level, disable and re-enable cheats. Need extra API to fix that, as `eventCheatMode()` is not enough.

### Explicit Differences Between **wzcam** and **jscam**

* Early finish bonus: At the end of each level, for every second of remaining mission time, you receive 1.25x power you would have obtained by waiting till the end of the mission. This fixes the annoying necessity to wait till the end of every level.

* First level mission timer: unlimited in **wzcam**, set to 1 hour after power income becomes positive in **jscam**. The unlimited timer in **wzcam** allowed obtaining unlimited amounts of power or droid experience by simply leaving the game running over night, which was decided to be a cheat-like exploit. 

## Contributing

The **jscam** project could use your help! While being a complicated project with a barely visible instant effect, in fact, very little knowledge is required to be helpful.

### Testing

Every time a level is committed to **master** branch, it should already be working, and by downloading the latest buildbot snapshot (http://buildbot.wz2100.net/files/), you can run the campaign to test it.

If you encounter a crash (either a program crash, or a yellow error message on top of the screen), please report it on the forums and attach the stderr log (FileLocations).

If you encounter a misbehavior, try to explain it as clearly as possible.

You may want to try investigating the problem deeper yourself, which may also be helpful. In this case, enabling cheat mode (cheats) would give you an extra information in the command line, like "the factory starts producing units", "an enemy base has been eliminated", etc, to let you understand the sequence of events which caused the problem.

### Labeling

The first and the easiest step of porting any scenario is setting up map labels. They are put in a special file called labels.ini in the campaign map directory, one per level. For example, for level `CAM1B`, the labels file is `/wrf/cam1/cam1b/labels.ini`.

You can help porting any scenario by listing all important areas, positions, objects and groups originally placed on the mission map, in labels.ini. You need to be reading the original WZScript data and code to understand what stuff it considers important. For example, the following code:
```
trigger obj1DeadTrig((numStructsButNotWallsInArea(enemy2, 2368, 10688, 4416, 12224) == 0), 20);
```
probably describes an enemy base area, and should be transformed to an area label like
```
[area_1]
pos1 = 2368, 10688
pos2 = 4416, 12224
label = "EnemyBaseCleanupArea"
```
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

### Sharing Changes

If you want to share the whole files, it's ok to share the whole files. If you changed existing files, it's a good idea to share a patch instead (along the lines of `git commit -am "Description"` and `git format-patch -1`).# Attachments

- [wz2100-20141021_110350-CAM_1A.jpg](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/jscam/wz2100-20141021_110350-CAM_1A.jpg)
