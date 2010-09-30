The first part of the AI tutorial is an introduction to the basics of Warzone 2100 AI scripting. Beginners that do not have any experience in programming are the target audience.

## Lesson 1: First steps in working with scripts
Scripts are simple text files that contain commands that Warzone 2100 can understand and execute for you.

Warzone 2100 scripts (WZ scripts) are located in the "Warzone 2100\multiplay\skirmish" directory. Now go to your "Warzone 2100\multiplay\skirmish" directory and take a look at the files located in it. You will see that some files have .slo extension and other files have a .vlo extension. All WZ scripts consist of two files: a .slo and a .vlo file. Both files are needed in order for the script to be executed. Otherwise, WZ will not be able to run the scripts when the game starts. These two files have different purposes, however.

Now take a look at the file names. There are PlayerX.slo and PlayerX.vlo files, where X represents player number (0-7). Each PlayerX.slo and PlayerX.vlo file represents a player in the game. There are 8 players in WZ and WZ attaches 1 script to each player. These are main AI (Artificial Intelligence) files, the 'brain' of WZ. The commands from these PlayerX files are what make AI units do something in the game; if they were empty, the AI wouldn't do anything, just sit still. So, as you can see it what and how the AI will act depends on you.

Now take a look at 2 other very interesting files, rules.slo and rules.vlo. The content of the rules files applies to all the players in the same way. The commands contained in these slo and vlo files are not directly 'attached' to any player, these files have some general information that affects the gameplay. For example, you know that when you start the game, all players have the same technology available depending on the tech level. This technology is given to the players by the rules files. It is simply easier to have all the general game rules in one file you can easily edit.

Ok, these are the main files you will need for scripting. There are some other files, but they are less important.

Now you know that PlayerX files make each player (player 0-7) do something in the game, acting like a brain for each AI player. And rules files hold some general rules, that are player independent, like starting technology, victory condition, etc. Sounds not that difficult at this point, right?

All we had up to now was theory. What we will do now is some practice.

Important: Make sure that you are using the standard WZ scripts and not some modded or additional files.

Open rules.slo file (.slo files are usually more interesting for editing, as they contain the main script data; .vlo files only contain some data that a .slo file needs for the script). Ok, open it and now press ctrl-f and search for this text:
```
#!c
setPowerLevel(1300,playnum);
```

You will find it at only one place in the text. As you may have guessed it has something to do with the power in the game. This line sets the amount of power a player has. In this particular case this command is executed when the game starts and it sets the starting power of each player. If you start a no-bases game, you get 1300 start-up power. In a 'bases' or 'advanced bases' game every player has 2500 power. So what we have here is the starting power of a 'no bases' game. This is where it is set, and nowhere else.

Now replace 1300 with some amount that will cover all your building needs when you start the game. For example make it 5000. This is how the entire line should look like:

```
#!c
setPowerLevel(5000,playnum);
```

Save changes. Now start Warzone (again, make sure that you do not use any modifications). Select a 'No bases' T1 game, select any map, select any player you want and launch the game. Voila! You have just edited a WZ script. It was pretty easy, wasn't it? Just open a text file, change 1300 to 5000 and you get 5000 power when the game starts.

This is it for this time. What you can do now is to try to learn something on your own. This is how I personally learned WZ scripting. I made a copy of the script I was going to play with and started editing stuff in it, in very slow steps. I went through the scripts and edited something, which sounded clear enough to me; I thought I knew what it was for. I saved the script, started the game and looked at the results. If I got an error message, I just replaced modified scripts with original files. In time I understood how it works, and when this moment comes you will be amazed how simple WZ scripts really are.

## Lesson 2: Syntax of scripts
Last time we edited the amount of power players are given on game start-up. We just changed a value and it worked (hopefully), but we didn't really know what exactly we were doing. We didn't touch any of the other weird-looking and weird-sounding stuff in the script. Now let's learn some of this 'weird stuff' that you will have to deal with when working with WZ scripts.

Open rules.slo file (you probably still remember that it is located in the warzone2100\multiplay\skirmish directory and that rules.slo and rules.vlo are 2 parts of the same script and that rules files are 'describing' some general game behavior or game rules).

Ok, now look at the first line. On the first 7 lines you can see some text written by Alex Lee, who was a part of the original Pumpkin Team (and as far as I know wrote most of the WZ scripts). This is not the actual script yet, but just a small comment, written by Alex. The scripts begin after the comment. The game just ignores such comments. How does it know it is a comment and it has to ignore it? Very simple. Take a look at first 2 characters on each of the first 7 lines in the script. Do you see _ ? This character combination is a starting point of a single-line comment. It is a single-line comment, because when the comment starts with _ , it ends with the end of the line, no matter what you write after // , the comment is over when a new line starts. (The carriage-return character, which is invisible to us, indicates the end of the line). It always ends when the line ends, but it can start almost anywhere in the script, at the very beginning of the line, or after a command or a function.

Let me visualize it for you.

![wzscript.jpg](/AiTutorial/wzscript.jpg)

All the green areas on this picture are comments, this text virtually doesn't exist for WZ, it doesn't belong to the script.

Comments are very useful when working with scripts. You make comments to help yourself understand the script after maybe 1 year has passed. Imagine you haven't worked on the script for a year, and you open it to update it. It can be rather difficult to understand it, even if you wrote it yourself, and this is when comments help a lot.

They help you to understand what you were thinking when you wrote a particular part or line of the script. Apart from that you can use comments to visually divide your script into logical parts. For example take a look at the picture, do you see a  *_//_/_//_/_//_/_//_/_//_/_///*  line? It is a comment line, even though there is no text, but first 2 characters (*_*) make this line a comment and this line helps when navigating through large script files. You can't just insert a line like:

```
#!c
-----------------------------------------------------------------------
```

because everything in the script other than a comment is a command for Warzone. *-----------------------------* is not a comment, so you have to make it a comment, like this:
```
#!c
//----------------------------------------------------------------
```

Now it's a comment and WZ will not show a message saying that it can't understand the script. Instead, it will just ignore this line.

And the final and maybe the most important purpose of comments is for deactivating some script parts. Do you remember in the last lesson we were editing this line: 
```
#!c
setPowerLevel(1300,playnum);
```
What if we made this line a comment, like this:
```
#!c
//setPowerLevel(1300,playnum);
```
Then this line wouldn't exist for WZ. It would think that this is probably some text inserted by the scriptor and wouldn't pay attention to it; and you won't get any power on game startup.

There are many different maps in WZ, some are easy and some are difficult. You might think that 5000 power units are too much for some maps, and it is sometimes faster to use comments then to edit the value every time. What if you had 3 versions of this line and only 1 would be enabled at a time, depending on the settings you choose in WZ, like this:

```
#!c
setPowerLevel(1300,playnum); _Original WZ setting
_setPowerLevel(5000,playnum); _For difficult maps
_setPowerLevel(500,playnum); //For easy maps
```

Only the first line is currently 'active' and is a part of the script. If you want to play on a difficult map, you just comment-out the first line and remove the comments from the second line. Then the second line becomes part of the script. The second comment on the second line stays a comment, because of *_*. You can have as many *_* in the comment as you want, because only the first 2 *//* characters are important, WZ just skips all following text until the end of the line.

Now imagine you have a big part of script that you sometimes want to deactivate or activate. It would take too much time putting *//* on the beginning of each line and then removing them. For this purpose there's a so called multi-line comment. It starts with */*' and ends with **/*. Everything between */** and **/* is skipped by WZ, no matter where */** and **/* are located. You can put */** and the beginning of the script and **/'' at the end of the script and deactivate the entire script this way.

### Declaration Keywords
Now you know why there are *//* and */* */* in the scripts and what they do. But there are still many more characters and words you are not familiar with.

Again, let's take rules.slo as our example. Open it (make sure it is original rules file). Right under the comments, at the 9th line the actual script starts. Take a look at the first line:

```
#!c
public STRUCTURESTAT command;
```

What does it mean? If you search through the script, you will see that command is used later on in the script. Command is a variable of type *STRUCTURESTAT* and this line is a variable declaration. It's like saying "Let the word 'command' be a public variable of type *STRUCTURESTAT*". Why of type *STRUCTURESTAT'? *STRUCTURESTAT'' is any structure type, like "Command center", "Factory", and "Power generator." It narrows the usage of the variable. It's not a number, not a unit, but a structure type.

The first word in this line, public, means that this variable (command) is also mentioned(read: used) in the corresponding .vlo file. It is public, it does not only belong to the .slo file, as opposed to private. Public is like telling WZ "go look in the .vlo file for more information on this variable", because this command variable uses some resources from outside of the script. It points to the "Command Center" which exists as a model somewhere in WZ resource files. And private would mean that the variable belongs only to the .slo file.

Now open rules.vlo file and search for "command", you will find it at the 14th line:

```
#!c
command STRUCTURESTAT "A0CommandCentre"
```

*A0CommandCentre* is a normal command center you use when playing WZ games, this is how WZ calls it. So whenever there's command variable used in WZ script, it actually means that something is done with the "command center" type of structure. For example the rules.slo file enables this type of structure for all players when the game starts. It doesn't do anything with a particular command center which is in your base, but it does something with this type of structure because command was declared as *STRUCTURESTAT* variable (and not *STRUCTURE*).

This is a rather difficult example for beginners, but you will see that you will not have to deal with public variables very often.

Now we know what all 3 words mean in a variable declaration, let's take a look at one more variable declaration. This time let's open player0.slo file. Looks for this line:

```
#!c
private INT count,count2,result,result2,tempx,tempy;
```

Private means that the variable(s) that are declared only belong to the .slo file; they are not used in the corresponding .vlo file. The second word is variable type. In this case it's INT, which means Integer, or just a number. count,count2,result,result2,tempx,tempy are all variables with same properties (private, INT), that's why they are all declared on one line, separated by commas. It is faster to declare many variables at once. The line ends with a semicolon, which tells WZ that there are no other variables. It's like full stop (.), we humans use to mark the end of the sentence.

You will see some other variable types, they are all pretty simple to understand.

**TEMPLATE** is a template you use to build a unit.

**BASEOBJ** is any object in the game, it can be a tank, a cyborg, a structure, a VTOL, etc.

**FEATURE** is more like a decoration of the map, used in WZ, it can be a tree, oil resource, a stone, a destroyed bridge, it's also an object, but doesn't belong to anyone.

**RESEARCHSTAT** is simply a research topic.

**DROID** can be any unit on the map, a cyborg, a VTOL, a tank etc.

**BOOL** is a boolean value. This is a bit special, and many people don't understand what it is. It's not something that you can see in the game, but only exists to help you with scripting.

For example, let's say you have made a list of what to buy at the market.

To buy:


''Vegetables
Fish
Chocolate''

and you leave some space for a checkmark near the names of products you want to buy, so you could see what you have already put into the cart when you look at the list.

And the space for this checkmark you leave on the list can be thought of as a boolean. This boolean variable can have only 2 states: it can be either checked or not checked. When you deal with booleans you use TRUE or FALSE instead of Checked/Not Checked or Yes/No. When you buy fish, you set it's checkmark to TRUE, because when you look at the list you are focusing on the checkmarks. Next time when you look at the list you will see that the checkmark next to fish is already TRUE (checked) and you won't get any more fish.

Now find this line in player0.slo file:

```
#!c
private BOOL boolResult,boolResult2;
```

There are 2 variables of type boolean: boolResult and boolResult2. Any of them can be TRUE or FALSE. When you declare them, they stay FALSE, until you set them to TRUE. You can also think of boolean variables as flags, being either set or not set. I think this is the concept Starcraft map editor used. But the main thing is, it can only be TRUE or FALSE, and nothing else.

Another variable type that is not visible in the game tangibly is GROUP. GROUP is just a group of units, for example 3 tanks and a cyborg. You declare a group variable, add some units to it using the script functions and then you can give a command to the group and all the units belonging to the group will execute the order. It's like selecting some units and pressing ctrl-1. You can then press 1 and give an order to the entire group.

Some other stuff you have to know about variables: you have to declare variables before using them. You can't put a checkmark near 'vegetables' if you don't leave some space near it. That's why when you open a .slo file first you see is a declaration of variables that will be needed later in the script. Variables are placeholders for information. You can put your laptop in a case, but you can't put a car into it as well. You can assign 3 to an integer variable X, but you can't assign "Python Hover Medium Cannon" to it, because the placeholder for this kind of information would be a TEMPLATE. You end each declaration with a semicolon(;). Declaration can be more than 1 line long, and ; marks the end of the declaration, so that you can declare as many variables at a time as you want (even spanning multiple lines). Character case is always important in scripts. If you declared your variable NumberOfUnits, trying to use numberOfUnits will result in an error. In WZ script, NumberOfUnits and numberOfUnits are different names because they have different cases. You can't have spaces in variable names.

### SUMMARY

Ok, now let's test what we have learned. Take a look at this line (I made it up, so don't look for it in scripts). What does it tell us?

```
#!c
private INT count,buildX,buildY,buildX2,buildY2;//declaration of variables of type integer (numbers).
```

Private means these variables are only used in this slo file. INT means that these variables can only hold numbers (including negative numbers). The variables are divided with commas. The declaration ends with a semicolon. 5 variables of type integer are declared. After the declaration, there's a comment, which starts with *//* and ends with the end of the line.

## Credits
This article is based on work by Troman.
# Attachments

- [wzscript.jpg](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/AiTutorial/wzscript.jpg)
