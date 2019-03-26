```box warn style="background-color:beige; border:2pt inset brown; max-width:700px; border-radius:3; box-shadow:5"
# **Note:** March 24, 2019:  We have moved to https://github.com/Warzone2100/warzone2100/issues/new
# All bug reporting should be done on our GitHub site.

```




# Bug Reporting

As with any program, not everything can be tested before a release, so we need bug reports to fix those. Please note that we use tickets only to track bugs, for discussions about how features should work and feature requests we have a dedicated forum section: [Ideas and Suggestions](http://forums.wz2100.net/viewforum.php?f=30).

If you're not sure if your problem is a bug or you need help getting something to work, please post in [Help / Troubleshooting](http://forums.wz2100.net/viewforum.php?f=4).

## How to report bugs

To fix bugs, we need more information than "X doesn't work!". See [FileLocations](https://github.com/Warzone2100/old-trac-import/wiki/FileLocations#) for info on where to find specific files on your system.

 * Make sure you have the latest graphics drivers installed (see http://forums.wz2100.net/viewtopic.php?f=4&t=3227)!
 * [Search](http://developer.wz2100.net/search) the existing tickets for your problem, if the problem has already been fixed in SVN (what will become the next release), the ticket will be closed.
 * If there is an open one already, feel free to add more info to it.
 * If there is no report yet, make a [new ticket](http://developer.wz2100.net/newticket).
 * Log in with your forum account or leave an email address so we can contact you if we need more information.
 * Write a meaningful summary, not just "I found a bug", but "Crash when building units" (for example) instead.
 * If you have (or can create) a savegame that allows us to reproduce the problem, attach it. It is much easier to load a savegame and see a probme than to try to recreate it ourselves.
 * Be as detailed as possible in the description, the more information we have, the easier it is to fix problems. What version of Warzone (or branch and revision, if you compiled it yourself) are you using? What Operating System? What graphics card? What did you do when the problem occurred? How can we reproduce it? Did you change any options from the default?
 * For a crash, attach the crashdump (or backtrace).
 * For graphical problems, attach a screenshot (F10).
 * When you attach files to a ticket (no links to pastebins etc. please), add each text/image file separately and uncompressed, so we can view them easily in trac (savegames should be zipped, they consist of *name*.gam, possibly *name*.es, and the files in the *name*/ folder).
 * You can include short logs etc. in the ticket itself, but please enclose them in ``` and ``` (on separate lines), or they'll get mashed into one long unreadable paragraph.

For more info ["How To Report Bugs Effectively"](http://www.chiark.greenend.org.uk/~sgtatham/bugs.html) is a general document outlining the things programmers need to know to solve problems.
