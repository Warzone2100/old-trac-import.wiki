Warzone 2100 is written in C++ and uses the SDL (input and graphics context), OpenGL (graphics), OpenAL (sound) and PhysicsFS (filesystem) libraries.

Development activity is quite distributed, we have a [mailing list](https://mail.gna.org/listinfo/warzone-dev/) at Gna.org, bug tracker on [http://developer.wz2100.net](http://developer.wz2100.net), and an IRC channel on [freenode](http://freenode.org/), [irc://irc.freenode.org/warzone2100-dev #warzone2100-dev]. That channel is only for development-related discussion, to talk about other things (problems with the game...) use [irc://irc.freenode.org/warzone2100 #warzone2100].

For instructions on how to compile the game, and other coding documentation, see the following links:

 * [Compile Guide ](https://github.com/Warzone2100/old-trac-import/wiki/CompileGuide#)
 * [Coding Style ](https://github.com/Warzone2100/old-trac-import/wiki/CodingStyle#)
 * [Commit guidelines ](https://github.com/Warzone2100/old-trac-import/wiki/CommitGuidelines#)
 * [The ".wz" files ](https://github.com/Warzone2100/old-trac-import/wiki/.WZ_Files#)
 * [Code Documentation ](https://github.com/Warzone2100/old-trac-import/wiki/Code_Documentation#)

## Directory structure
The source is structure as follows:

| **Directory** | **Description**|
| --- | --- |
| /| The root directory, containing build scripts mostly|
| /src | The main source code directory|
| /lib | Additional code factored into multiple separate parts|
| /lib/framework | Basic code and types used everywhere else|
| /lib/gamelib | todo: add gamelib information here|
| /lib/ivis02 | Software renderer, was removed long ago|
| /lib/ivis_common | Common code between all renderers|
| /lib/ivis_opengl | The OpenGL graphics renderer|
| /lib/netplay | Network code|
| /lib/script | Much of the scripting logic resides here|
| /lib/sequence | Code to show game videos (currently doesn't do much)|
| /lib/sound | Sound code|
| /lib/widget | Widget (basic UI) code|
| /m4 | m4 files belonging to the GNU build toolchain|
| /data | All the data files we can legally distribute|
| /win32 | MSVC project files and icons|
| /autopackage | Support files for building AutoPackages|
| /makerules | Support files for the Makefile.raw build|
| /debian | Support files for building Debian packages|

If you want to get a feel of how Warzone works, you may want to start looking at [src/main.cpp](https://github.com/Warzone2100/warzone2100/tree/master/src/main.cpp). Command line parsing is done in [src/clparse.cpp](https://github.com/Warzone2100/warzone2100/tree/master/src/clparse.cpp), and key mappings are in [src/keymap.cpp](https://github.com/Warzone2100/warzone2100/tree/master/src/keymap.cpp). Enjoy!

### Network

The network code had a major overhaul.

## Todo
See the [TODO](https://github.com/Warzone2100/warzone2100/tree/master/TODO) file, and the task list on the gna.org project site. Warzone is a complete and mature game, but it still has great potential for improvement.

## Release check-list
[Release checklist](https://github.com/Warzone2100/old-trac-import/wiki/ReleaseChecklist#)

## Naming Conventions

 * Project: Warzone 2100 Project
   * Title case
 * Product: Warzone 2100
   * With a capital 'W'
 * Binary executable: warzone2100
   * All lowercase and no whitespace

## Trunks and Branches
Code which is or is going to be released, resides in branches.

Eg. 2.3 is in the 2.3 branch. This is for bugfixes and tiny features.

Code which is in active development is in the master branch.

Main development will take place in the master branch. Main development here means reasonably stable, yet untested, development. This means that the master branch should always compile, and run reasonably predictable. Of course mistakes are made so both of those two conditions can be violated at some times but should be corrected rather fast. (Apart from mistakes, these two conditions are usually met.)

As for branches, we should really distinguish between two distinct kinds of branches:

 * release branches
 * development branches

Release branches are branches meant to stabilize the codebase, so these should only receive bug fixes, and at rare occasions small feature expansions. (E.g. the 2.3.x branch is a release branch in this respect, 2.3 branch)

Development branches are branches for certain lines of development which will most likely cause a severe destabilization of the regular codebase. So to prevent severe destabilization of the trunk they're moved into an isolated area (the respective dev branch), so they don't cause problems for people working on the trunk. (E.g. the qt branch is a development branch by this definition, qt branch)

The revision is a SHA1 hash Git provides for the whole source. It is not specific for stable or development version. From a simple revision hash you can not immediately see whether it was a change to the master branch or to the 2.3 branch, but you can check by doing "git branch -a --contains <SHA1 hash>".

This hash is not updated by us, but by Git when we “commit” code into the repository. It can _not_ be seen as a release. It merely is something for developers so they know about which change to the sourcecode someone is talking.

Revision hashes can be used as a means of identification, but are nothing more than that: a means of identification.

You may want to look into the [Git-book](http://book.git-scm.com/) for the basics. (the how)

Some info about branching: (the why)

 * the [WikiPedia:Branching_(software) Wikipedia article about branching]
 * a paper on branching and its reasons: [Streamed Lines: Branching Patterns for Parallel Software](http://www.cmcrossroads.com/bradapp/acme/branching/)

The master branch is already different from the 2.3 branch when it comes to the code. Not all of those changes are visible to the user.

What will go into 2.3(.x)? Bugfixes. Tiny features which are strongly requested and possible without breaking anything. The Changelog contains the current changes.

What should wait until 3.0? What currently is in the master branch will not appear before 3.0. What will go into the master branch? Anything that involves bigger changes (measured in lines of code) or might break something (including backwards compatibility). This includes any new features.
