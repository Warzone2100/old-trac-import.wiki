# Bug Reporting

Bugs are different kinds of errors and glitches that sometimes can even lead to crashes. Due to the limited resources of the Warzone 2100 Project not everything can be tested prior to release. In order to be able to fix those bugs we need you to report those bugs. For the bug reports to be the most helpful we put up this page as a guide to writing good bug reports.

## How to report bugs

 1. Use the [search](http://developer.wz2100.net/search) to find out if your problem has already been reported (also search the closed tickets, since the problem might be fixed already in SVN).
 1. If you did find it there and you have more information than was provided by the original reporter, add your information.
 1. If you did not find it, [submit a new bug report](http://developer.wz2100.net/newticket).
 1. Write something meaningful into the summary. Not just "I found a bug", but instead write "Crash when building units" (for example).
 1. Give a very detailed description of the bug and how to reproduce it. **This is the most important information! ** Also include your game options, if you changed them from the defaults.
 1. State which operating system and version of it you are running. This includes the service pack under Windows and the distribution on Linux.
 1. Information about your graphics/audio hardware/drivers is very useful to us.
 1. If you are using the trunk version from Subversion, be sure to add the used revision, too.
 1. If you are using a version from a package repository, be sure to add information on the package.
 1. **Savegames that can reproduce the issue are very much welcomed! ** Package the savegamename.gam, savegamename.es (if exists), and everything in the savegamename folder as well in a zip file.
 1. If you have one, please attach the crash mini dump file to your bug report. If you are using an executable you compiled yourself, please attach the executable as well, so that the developers can use it to extract information from the dump file.
 1. Additionally you could provide backtraces, logfiles, screenshots and other additional information you can get as an attachment (backtraces etc. in pastebins ("nopaste") or on upload sites are *NOT* useful). Don't compress text files, just attach them. If you include shorter logs in the description, please enclose them in ``` and ``` to preserve the formatting. On Windows, you can find stderr.txt & warzone2100.RPT (crash dump file) in the same directory as warzone2100.exe is in. On Linux, you can find the crash dump in /tmp.

You should know [how to report bugs effectively](http://www.chiark.greenend.org.uk/~sgtatham/bugs.html) and you might want to read a further article on [how to ask questions the smart way](http://www.catb.org/~esr/faqs/smart-questions.html) or [getting answers](http://mikeash.com/getting_answers.html).

Now that you know all this, [/newticket create a bug report!]
