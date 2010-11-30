It is possible to define custom script functions to reuse certain functionality throughout the script.

Functions have the following syntax:

```
#!c
 function <return type> <function name> ([<argument type> <argument name>, ... ])
 {
  &lt;code&gt;
  return ... ;
 }
```

Examples:
```
#!c
 function void displayVictoryMessage(int winner)
 {
  console ("Player " & getPlayerName(winner) & " has won the game");
 }

 function float calculateMinimum (float f1, float f2)
 {
  if (f1 < f2)
  {
   return f1;
  }
  return f2;
 }
```

Functions look almost identical to their C counterparts, except that the beginning of a function is marked with the `function` keyword.

It is possible to declare functions before their first use, so you can use a function before it is defined later in the script:
```
#!c
 function void displayVictoryMessage(int winner);
 function float calculateMinimum (float f1, float f2);
```

A function is called by providing its name and arguments.
```
#!c
 displayVictoryMessage(0);
 ...
 console("Minimum of 2 and 2.1 is " & calculateMinimum(2.0, 2.1));
```

Like in C `return <return expression>;` or for void functions just `return;` returns execution to the caller.

[Scripting manual]
[Category:Scripting manual ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Scripting_manual#)
