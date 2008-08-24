The Warzone 2100 scripting language supports nested macros (current max. depth is 10). Parametrized macros are not supported. Macros are defined as follows:
 #define <macro name> <macro body>

Example:
 #define pi 3.14

Example of a nested macro:
 #define CURRENT_PLAYER 0
 #define CURRENT_PLAYER_NAME getPlayerName(CURRENT_PLAYER)

During the compilation process macro names are replaced with the actual code.

If any other text but "define" follows after # character then anything between # and end of the line is ignored by compiler making it possible to use #region and other tags in your favorite IDE.

Note: "#include" is reserved but not fully supported yet.

[Scripting manual]
[Category:Scripting manual ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Scripting_manual#)
