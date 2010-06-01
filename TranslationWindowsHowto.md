[[TOC]]

# Translation Howto for Windows

Note: Also read [Translation](https://github.com/Warzone2100/old-trac-import/wiki/Translation#) for more information.

## Setup

### Poedit

Go to http://poedit.net/, click "Download", click "Windows version", click on the linked setup exe and install this. Run Poedit and fill in your name and email address.

### TortoiseSVN

Go to http://tortoisesvn.net, click "Download", ignore the (possibly confusing) ads there, and click the msi installer for your platform (if unsure, use the 32 bit version). Reboot after this.

## SVN Checkout

Right-click on your desktop, create a new folder "Warzone Translations". Right-click that folder, click "SVN Checkout...". This will open TortoiseSVN's checkout window, put "https://warzone2100.svn.sourceforge.net/svnroot/warzone2100/branches/2.3/po/" into the repository URL line (leave the rest unchanged), and click OK.

![checkout.png](/TranslationWindowsHowto/checkout.png)

This will fill the folder with the current translations, and add a green checkmark to its folder icon. This means it is an SVN repository with no changed files in it.

![svn-icon-unchanged.png](/TranslationWindowsHowto/svn-icon-unchanged.png)

## Editing Files

Open the translation folder, then double-click the file you want to edit (e.g. es.po for Spanish). This will open the file in Poedit:

![poedit.png](/TranslationWindowsHowto/poedit.png)

There you see completely missing translations in dark blue, fuzzy translations in dark yellow. Changed translations will have a star at the left, translations with a comment a speech bubble (go to View->Show Comment Window to display them). A fuzzy translation will be un-fuzzied automatically when you change it, if no change is needed, use the cloud icon in the toolbar.

![svn-icon-changed.png](/TranslationWindowsHowto/svn-icon-changed.png)

After saving your changes, the icon for the changed file will have a red exclamation mark, as will any changed file in the folder. To publish the changes, send the changed file to us via ticket (or forum).

## Updating From SVN

Before you start working on a translation, make sure you're using the lastest version. Right-click the translation folder, do "SVN Update". This will download the latest updates, and if you haven't changed anything, will succeed. If you had changed files in there, TortoiseSVN will try to merge the changes together, but that may not always succeed. In that case, if the changes are important, submit the changed po file to us, and then update later. *TODO: Conflict resolution - how does it work? Will a checkout abort then? Not really sure on this, and without committing a lot of crap I can't readily test this.*

## Other Things

### Checking Differences

To see what changes are in your files compared to the repository, right-click the translation folder, do "TortoiseSVN->Check for modifications". This will open a list of changed files (usually only your translation), and double-clicking a file will open a viewer showing the versions side-by-side (use the arrows in the toolbar to jump through the differences).

### Reverting Changes

To completely revert your changes, right-click the translation folder, do "TortoiseSVN->Revert...". This will give you a list of changed files, where you can check those to revert.# Attachments

- [checkout.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/TranslationWindowsHowto/checkout.png)
- [poedit.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/TranslationWindowsHowto/poedit.png)
- [svn-icon-changed.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/TranslationWindowsHowto/svn-icon-changed.png)
- [svn-icon-unchanged.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/TranslationWindowsHowto/svn-icon-unchanged.png)
