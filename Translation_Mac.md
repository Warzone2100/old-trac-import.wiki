# Mac Specific Translation
[[TOC]]
The Mac has a few platform specific strings to translate that are not in the .po files. This is a quick guide to help you translate these strings.

## Introduction

Translating the Mac specific strings is done by editing a small file that contains all the messages that defined in the info.plist file that the user will see.

There are two main parts to the file: The key (this tells it which message is being translated) and the localized string.



## Getting started

To start translating, download the latest version of the .strings file from the appropriate .lproj folder found here: [wzlocal](https://github.com/Warzone2100/warzone2100/tree/master/macosx/Resources/wzlocal) (hint: it should have the same name as the .po file you have been working on).  If your language doesn't exist yet, use a copy of this [InfoPlist.strings](https://github.com/Warzone2100/warzone2100/tree/master/macosx/Resources/wzlocal/English.lproj/InfoPlist.strings) file.

The easiest way to edit the files is editor that understands UTF-8 (such as [Notepad++](http://notepad-plus.sourceforge.net/) for Windows, TextEdit or [TextWrangler](http://www.barebones.com/products/textwrangler/) for Mac OS X, Kate or Gedit for Linux).

### Example

```
/* Localized versions of Info.plist keys */

/* Only change the strings after the '='; '\n' gives you a new line, do not use it in the CFBundleName or CFBundleDisplayName strings */


/* Warzone */ /* Name in the menubar */
CFBundleName = "Warzone";

/* Warzone 2100 */ /* Name of the app bundle */
CFBundleDisplayName = "Warzone 2100";

/* Copyright © 1999-2004 Eidos Interactive.\nCopyright © 2005-2010 The Warzone 2100 Project */ /* Copyright string */
NSHumanReadableCopyright = "Copyright © 1999-2004 Eidos Interactive.\nCopyright © 2005-2010 The Warzone 2100 Project";


/* Warzone 2100 Map / Mod File */ /* Description of .wz files */
"Warzone 2100 Map / Mod File" = "Warzone-2100-Karten/Mod-Datei";
```

The part before the '=' is the key, do not change this; the part after that is what will be displayed to the user.

## Getting your changes published

When you are finished open a [/newticket?operating_system=Mac+OS&component=Data%3A+Translation&type=patch new ticket] (if you do not use this link be sure to set the type to 'patch', the OS to 'Mac 'and the component to 'Data: Translation').  Make sure you mention the language code the .strings file is for.

Make sure you are adding to the latest translation file, so that you aren't duplicating work that other people have already done.

## Keeping translations up to date

Just as with the .po files the .strings files are occasionally updated (although much less often).  You can keep track of this on the [/log/trunk/macosx/Resources/wzlocal wzlocal log page] or through the RSS feed found there. # Attachments

- [Warzone2100-HU.po](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Translation/Mac/Warzone2100-HU.po)
