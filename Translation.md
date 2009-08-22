# Translation

This is a quick guide to translating Warzone 2100 into other languages. (Also see http://forums.wz2100.net/viewtopic.php?f=6&t=3023 until all the info is transferred here.)

## Introduction

Translating Warzone is done by editing a small file that contains all the messages that would appear on screen if you were playing the game. 

There are two main parts to the file: The English message that would appear on screen, and the message in the foreign language that you are trying to translate to. There's also some other information designed for the machine to read, but don't worry about that bit (if you want to know more about it, have a look at http://www.gnu.org/software/gettext/manual/gettext.html).

There's a simple little program called [PoEdit](http://www.poedit.net/) that can make it less difficult to translate, by comparing the English and foreign language side by side.

The other way to translate is just editing the translation file in a basic text editor (with UTF-8 support) such as [Notepad++](http://notepad-plus.sourceforge.net/) (for Windows) or TextEdit (for Mac OS X). On GNU/Linux, Kate and Gedit works fine. Here, the English and foreign translations are arranged vertically, and all the other, machine-readable stuff can be seen too.

## Getting Started
To start translating, download the latest version of the translation file from the [current release branch (2.2)](https://warzone2100.svn.sourceforge.net/svnroot/warzone2100/branches/2.2/po/).
The files are named according to the common two letter abbreviation for the language (fr for French, de for German/Deutsch, etc.), and the extension .po.

Open the file you have downloaded either with Poedit or with a text editor. Please note that you must use a text editor instead of a document formating program such as Microsoft Word or Publisher. They will add all kinds of useless gunk to the file you are trying to work on. Also, you text editor must support uft-8 text encoding. *Windows Notepad does not.*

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
```
 #: src/multigifts.c:297 
 #, c-format 
 msgid "%s Gives You Technology Documents" 
 msgstr "%s gibt Ihnen Technologiedokumente"
```

%s is a string (think of it as a string of letters). In this case, it is a username, i.e. "General_Patton".
If "General_Patton" would transfer technology documents to someone, a german player would see it as "General_Patton gibt Ihnen Technologiedokumente", while an english player would get to read "General_Patton Gives You Technology Documents".

## Getting your changes published
When you are finished, or at least when you have made some progress and wish to stop for the time being, send it back to the developers to be included in the game. This can be done in a few ways:
 * Preferred: Open a [/newticket ticket] and attach it to that
 * Post it in the forums as an attachment
 * email it to warzone-dev at gna dot org

Make sure you are adding to the latest translation file, so that you aren't duplicating work that other people have already done.
So after your changes got committed (or when there was a bigger amount of time between you last downloaded the translation file), you should redownload the file.

Also note that the original strings in the source code may change with time, which requires updates, too.


## Current status
```
cs.po: 13.9486% done - 331 translated messages, 103 fuzzy translations, 1939 untranslated messages.
da.po: 14.1593% done - 336 translated messages, 325 fuzzy translations, 1712 untranslated messages.
de.po: 100% done - 2373 translated messages.
en_GB.po: 86.8521% done - 2061 translated messages, 243 fuzzy translations, 69 untranslated messages.
es.po: 86.9785% done - 2064 translated messages, 243 fuzzy translations, 66 untranslated messages.
fi.po: 3.96123% done - 94 translated messages, 32 fuzzy translations, 2247 untranslated messages.
fr.po: 93.721% done - 2224 translated messages, 78 fuzzy translations, 71 untranslated messages.
fy.po: 7.83818% done - 186 translated messages, 36 fuzzy translations, 2151 untranslated messages.
ga.po: 3.07627% done - 73 translated messages, 22 fuzzy translations, 2278 untranslated messages.
it.po: 99.2415% done - 2355 translated messages, 13 fuzzy translations, 5 untranslated messages.
la.po: 0.210704% done - 5 translated messages, 34 fuzzy translations, 2334 untranslated messages.
lt.po: 2.78129% done - 66 translated messages, 27 fuzzy translations, 2280 untranslated messages.
nb.po: 6.86894% done - 163 translated messages, 71 fuzzy translations, 2139 untranslated messages.
nl.po: 46.0598% done - 1093 translated messages, 141 fuzzy translations, 1139 untranslated messages.
pl.po: 89.0013% done - 2112 translated messages, 219 fuzzy translations, 42 untranslated messages.
pt_BR.po: 96.9659% done - 2301 translated messages, 48 fuzzy translations, 24 untranslated messages.
pt.po: 98.9043% done - 2347 translated messages, 25 fuzzy translations, 1 untranslated message.
ro.po: 0.800674% done - 19 translated messages, 18 fuzzy translations, 2336 untranslated messages.
ru.po: 100% done - 2365 translated messages.
sl.po: 99.2415% done - 2355 translated messages, 13 fuzzy translations, 5 untranslated messages.
zh_CN.po: 18.3734% done - 436 translated messages, 117 fuzzy translations, 1820 untranslated messages.
zh_TW.po: 94.901% done - 2252 translated messages, 77 fuzzy translations, 44 untranslated messages.
```
Statistics for 2.2 as of [8036], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```

[Category:Development](https://github.com/Warzone2100/old-trac-import/wiki/Category:Development#)# Attachments

- [po-cleanup.py](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Translation/po-cleanup.py)
- [po-remove-untranslated.py](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Translation/po-remove-untranslated.py)
