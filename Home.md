# Welcome to the Warzone 2100 Trac and Wiki

[[TOC]]

Useful links:

[CompileGuide](https://github.com/Warzone2100/old-trac-import/wiki/CompileGuide) | [/timeline?daysback=5&wiki=on Wiki timeline] | [/timeline?daysback=5&ticket=on Ticket timeline] | [/timeline?daysback=5&changeset=on Checkin timeline] | [TitleIndex Index of all Wiki pages]


Interested in contributing to Warzone? Here's how you can help.

## Communication

Most developer communication happens in the [/report/1 issue tracker], on IRC and on the [forums](http://forums.wz2100.net/). There is also a [low-volume email list](https://mail.gna.org/listinfo/warzone-dev) that is used for important communications. All new tickets in the issue tracker are also sent to the email list.

We use the Freenode IRC network. The IRC channel to frequent for gamers is `#warzone2100`, while the developer talk happens on `#warzone2100-dev`

## Feature requests

Want to see Warzone improved in some way? Check if it is already on our [official to do list](https://github.com/Warzone2100/old-trac-import/wiki/ToDoList#). If it is not, feel free to suggest it in the forum. Please do not add feature requests to the bug tracker unless you have a working patch you want us to consider.

## Maps

Maps can be edited using [flaME](http://forums.wz2100.net/viewtopic.php?f=5&t=5309) or [[EditWorld](https://github.com/Warzone2100/old-trac-import/wiki/EditWorld#)(https://github.com/Warzone2100/old-trac-import/wiki/EditWorld)]. If you have old maps for the retail version you can [convert](https://github.com/Warzone2100/old-trac-import/wiki/ConvertingOldMaps#) them.

## Artwork/Models

Visit the [Artwork](https://github.com/Warzone2100/old-trac-import/wiki/Artwork#) page for more information.

## Mods

A mod is just a set of files that will replace the default ones. 
Mods come in .wz-files, but which files are contained in the .wz-file is highly dependent on what the mod does. With a mod wide areas of the game can be changed:
 * Graphics (Textures)
 * Units
 * Buildings
 * Sounds
 * Research Tree
 * Research Topics
 * Game Play

Making a mod often involves [TxtEditing](https://github.com/Warzone2100/old-trac-import/wiki/TxtEditing) (using the CSV format) and [scripting](https://github.com/Warzone2100/old-trac-import/wiki/ScriptingIntroduction#) (using a custom C-like language called WZScript, soon to be replaced with Lua).

To activate a mod, see the [FAQ](http://wz2100.net/faq).

## Translations

Warzone can be [translated](https://github.com/Warzone2100/old-trac-import/wiki/Translation#) into every language. We don't speak all of those, so we need your help.

## AI

If you want to improve the AI, it is best to start with the [AI_Tutorial](https://github.com/Warzone2100/old-trac-import/wiki/AI_Tutorial#).

The [semperfi](https://github.com/Warzone2100/old-trac-import/wiki/semperfi#) AI has its own wiki page.

## Submitting a bug report

 * [/search?ticket=on Search] if an existing ticket already handles your problem, to avoid creating duplicates.
 * If you have a forum account, [/login log in] to Trac with the same username and password. This will e-mail you when we follow up on your bug report, and allow you to [report:7 look at your filed reports].
 * Otherwise, as an anonymous user, use the [/prefs preferences link] at the top of this page to let us know your email address. We won't be able to follow up with you about your bug report if you don't.
 * Make sure that you read [how to report bugs](https://github.com/Warzone2100/old-trac-import/wiki/BugReporting#).

Got all that? Now [/newticket create a bug report].

## Programming

Warzone is written in C. If you want to contribute to the code, first [compile the game from source](https://github.com/Warzone2100/old-trac-import/wiki/CompileGuide#). Then take a look at [Coding](https://github.com/Warzone2100/old-trac-import/wiki/Coding#) for how to proceed.

There exists a good article providing information on participating in open source projects in general. It is published in German on Heise under the title ["Totalitäre Open-Source-Entwicklung"](http://www.heise.de/open/artikel/142116).

Our SVN repository is at:

```
svn co https://warzone2100.svn.sourceforge.net/svnroot/warzone2100/trunk warzone
```


## Creating & Editing Wiki pages

 * You need to [/login log in with your forum account] before you can edit pages
 * **Before** creating new pages, please [/search?wiki=on search] if such a page doesn't already exist.
 * Make use of the [wiki markup](https://github.com/Warzone2100/old-trac-import/wiki/WikiFormatting#) where it is necessary and useful.
 * **Always** write a change information, when editing or creating a Wiki page.
 * Make sure that your page or edit follows our [WikiStyleGuide](https://github.com/Warzone2100/old-trac-import/wiki/WikiStyleGuide).

### Wiki troubleshooting

 * If you can't edit or create a wiki page, make sure that you're [/login logged in].
 * If you're logged in but there is no "Edit this page" button at the bottom, check if you're trying to edit one of our [RestrictedWikiPages](https://github.com/Warzone2100/old-trac-import/wiki/RestrictedWikiPages).
