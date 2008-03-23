This is a quick guide to translating Warzone 2100 into other languages.

=Introduction=
Translating Warzone is done by editing a small file full of messages that would appear onscreen if you were playing the game. 

There are two basic parts to the file: The English message that would appear onscreen, and the message in the foreign language that you are trying to translate to. 

There is a simple little program called [Poedit](http://www.poedit.net/) that can make it less difficult to translate, by comparing the English and foreign language side by side. 

The other method that can be used is simply opening the translation file in a basic text editor such as Notepad (for Windows) or TextEdit (for Mac OS X). Here, the English and foreign translations are arranged vertically.



=Getting Started=
To start translating, download the latest version of the translation file either from the [project trunk](http://svn.gna.org/svn/warzone/trunk/po/) or from the branch dedicated to the [upcoming version of Warzone](http://svn.gna.org/svn/warzone/branches/2.1/po/) (currently 2.1) 

Open the file you have downloaded either with Poedit or with the text editor of choice. Please note that you must use a text editor, not document formating program such as Microsoft Word or Publisher or something. This will add all kinds of useless gunk to the file you are trying to create.

Translate the messages, line by line. It's slow going, but remember that you are helping to spread this game to those for whom English is not a native language.


=Getting your changes published=
When you are finished, or at least when you have made some progress and wish to stop for the time being, send it back to the developers to be included in the game. This can be done in a few ways:
 *Post it in the forums as an attachment
 *email it to warzone-dev at gna dot org
 *Open an item with the [patch tracker](https://gna.org/patch/?func=additem&group=warzone)# Attachments

- [po-cleanup.py](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Translation/po-cleanup.py)
- [po-remove-untranslated.py](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Translation/po-remove-untranslated.py)
