# Translation

This is a quick guide to translating Warzone 2100 into other languages.

## Introduction

Translating Warzone is done by editing a small file that contains all the messages that would appear on screen if you were playing the game. 

There are two main parts to the file: The English message that would appear on screen, and the message in the foreign language that you are trying to translate to. There's also some other information designed for the machine to read, but don't worry about that bit.

There's a simple little program called [PoEdit](http://www.poedit.net/) that can make it less difficult to translate, by comparing the English and foreign language side by side.

The other way to translate is just editing the translation file in a basic text editor (with UTF-8 support) such as [Notepad++](http://notepad-plus.sourceforge.net/) (for Windows) or TextEdit (for Mac OS X). On GNU/Linux, Kate and Gedit works fine. Here, the English and foreign translations are arranged vertically, and all the other, machine-readable stuff can be seen too.

Yet another way is to [register at Launchpad](https://launchpad.net/+login) and [edit the translations](https://translations.launchpad.net/warzone2100/2.1/) there.

## Getting Started
To start translating, download the latest version of the translation file either from the [project trunk](https://warzone2100.svn.sourceforge.net/svnroot/warzone2100/trunk/po/) or from the branch dedicated to the [current release of warzone](https://warzone2100.svn.sourceforge.net/svnroot/warzone2100/branches/2.2/po/) (will be 2.2) 
The files are named according to the common two letter abbreviation for the language (fr for French, de for German/Deutsch, etc.)

Open the file you have downloaded either with Poedit or with a text editor. Please note that you must use a text editor instead of a document formating program such as Microsoft Word or Publisher. They will add all kinds of useless gunk to the file you are trying to work on. Also, you text editor must support uft-8 text encoding. *Windows Notepad does not.*

Translate the messages, line by line. It's slow going, but remember that you are helping to spread this game to those for whom English is not a native language.

## Tokens
When you come across symbols such as %u or %s, leave them in the translation. These are called tokens, and they allow the game to insert more information into the message. 

Types of tokens:
```
 %u - unsigned integer, i.e. 10
 %i - (signed) integer, i.e. -10
 %f - floating point number, i.e. 10.64
 %s - string, i.e. "hello"
```
Note: Those tokens must be in the same order as they are in the original string, otherwise it doesn't work.

#### Example
 #: src/multigifts.c:297 
 #, c-format 
 msgid "%s Gives You Technology Documents" 
 msgstr "%s gibt Ihnen Technologiedokumente"

%s is a string (think of it as a string of letters). In this case, it is a username, i.e. "General_Patton".
If "General_Patton" would transfer technology documents to someone, a german player would see it as "General_Patton gibt Ihnen Technologiedokumente", while an english player would get to read "General_Patton Gives You Technology Documents".

## Getting your changes published
When you are finished, or at least when you have made some progress and wish to stop for the time being, send it back to the developers to be included in the game. This can be done in a few ways:
 * Post it in the forums as an attachment
 * email it to warzone-dev at gna dot org
 * Open a [/newticket new ticket] and attach it to that

Note: Developers do not have the time to upload every few hours, so try to make sure you have something significant for them to upload. Also, make sure you are adding to the latest translation file, so that you aren't duplicating work that other people have already done.
So after your changes got committed (or when there was a bigger amount of time between you last downloaded the translation file), you should redownload file.

Also note that the original strings in the source code may change with time, which requires updates, too.

<!--
## Current status

TODO: provide a "current status" overview for the translations and add the link here.
The current status can be viewed at [Launchpad](https://translations.launchpad.net/warzone2100/2.1/+pots/warzone2100), which should be roughly up to date.

-->

[Category:Development](https://github.com/Warzone2100/old-trac-import/wiki/Category:Development#)# Attachments

- [po-cleanup.py](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Translation/po-cleanup.py)
- [po-remove-untranslated.py](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Translation/po-remove-untranslated.py)
