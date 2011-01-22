# New Lobby Protocol
[[TOC]]
## Goals
    1. Be compatible with 2.3.x
    2. Split ingame communication from Lobby communication
    3. Let the client set the protocol while connecting
    4. New efficient and extensible protocol
        a. Version command first (if none is send use the "old" Protocol)
        b. One packet for "command" and "data"
        c. Variable sized

## The current implementation
Currently the Protocol is based on a fixed size Big Endian Struct, which is
defined as "GAMESTRUCT" ingame.

The function **NETsendGAMESTRUCT** in **lib/netplay/netplay.c** defines it as follows:
|Type|GAMESTRUCT Var|Description|
| --- | --- | --- |
|uint32_t||GAMESTRUCT_VERSION|
|char[64]|name|game name|
|int32_t|desc.dwSize|size of hostname|
|int32_t|desc.dwFlags|Unused|
|char[40]|desc.host|IP Adress of the host (NOT IN USE 2.3/master!)|
|int32_t|desc.dwMaxPlayers|Max Players (2/4/8)|
|int32_t|desc.dwCurrentPlayers|Current players|
|int32_t|desc.dwUserFlags[0]|Unused|
|int32_t|desc.dwUserFlags[1]|Unused|
|int32_t|desc.dwUserFlags[2]|Unused|
|int32_t|desc.dwUserFlags[3]|Unused|
|char[40]|secondaryHosts[0]|Additional IP Address of the host (NOT IN USE 2.3/master!)|
|char[40]|secondaryHosts[1]|Additional IP Address of the host (NOT IN USE 2.3/master!)|
|char[159]|extra|Unused (pre 2.3.6 it size was 239 bytes)|
|char[40]|mapname|Name of the map hosted|
|char[40]|hostname|The hosts player name|
|char[64]|versionstring|Version as string (2.3.4/2.3 svn/netcode xxx)|
|char[255]|modlist|List of mods (i think "," seperated)|
|uint32_t|game_version_major||
|uint32_t|game_version_minor||
|uint32_t|privateGame|(bool) Private game?|
|uint32_t|pureGame|(bool) any mods?|
|uint32_t|Mods|Count of mods|
|uint32_t|gameId|Game ID generated at server side|
|uint32_t|future2|Unused|
|uint32_t|future3|Unused|
|uint32_t|future4|Unused|


**NETsendGAMESTRUCT** is currently used for in game communication (when a client joins a game)
and communications betweend the lobby server

**NETRecvGAMESTRUCT** translates a received struct back into a ingame "GAMESTRUCT"




## My idea for the new "Protocol"
The biggest part is the new format which requires a split of ingame communications and
lobby communication because we wanna be compatible with 2.3.x games.

### The "new" Format
A binary variant of [netstrings](http://cr.yp.to/proto/netstrings.txt) from "D. J. Bernstein" and 
should look like:
|TYPE|Description|
| --- | --- |
|uint32_t|data size, means command+delimiters+fields|
|varchar|command|
|char|delimiter (\0)|
|varchar|field|
|char|delimiter (\0)|
|varchar|field|
  
Where "varchar" means a variable char of the real field size, integers converted to char


### Connecting to the Masterserver v4
1. command **version**
|SIZE|COMMAND|DEL|VERSION|
| --- | --- | --- | --- |
|9|version|\0|5|
response:
|SIZE|STATE|
| --- | --- |
|2|OK|
or:
|SIZE|STATE|DEL|MESSAGE|
| --- | --- | --- | --- |
|?|FAILED|\0|Unknown Protocol Version 5|

2. command **login**
|SIZE|COMMAND|DEL|USERNAME|DEL|PASSWORD|
| --- | --- | --- | --- | --- | --- |
|28|login|\0|Fastdeath|\0|MD5(mysecretpass)|
response:
|SIZE|STATE|DEL|USERID|SESSIONID|
| --- | --- | --- | --- | --- |
|2|OK|\0|2|<long-session-id>|
or:
|SIZE|STATE|DEL|MESSAGE|
| --- | --- | --- | --- |
|?|FAILED|\0|Wrong username or password, please register at wz2100.net|

### Creating a game
1. command **addgame**

|SIZE|COMMAND|DEL|IP|DEL|GAMENAME|DEL|MAX PLAYERS|DEL|CURRENT PLAYERS|DEL|MORE DATA|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|?|addgame|\0|127.0.0.1|\0|Fast, 3.0, NTW|\0|8|\0|1|\0|MORE DATA|
response:
|SIZE|STATE|DEL|GAMEID|
| --- | --- | --- | --- |
|4|OK|\0|1|
or:
|SIZE|STATE|DEL|MESSAGE|
| --- | --- | --- | --- |
|?|FAILED|\0|Please change your hostname, "xyz" is not allowed|

### Joining a game
1. command **list**
|SIZE|COMMAND|
| --- | --- |
|4|list|
response:
|SIZE|COUNT|
| --- | --- |
|2|10|
then per game (10 times on this example):
|SIZE|IP|DEL|GAMENAME|DEL|MAX PLAYERS|DEL|CURRENT PLAYERS|DEL|MORE DATA|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|?|127.0.0.1|\0|Fast, 3.0, NTW|\0|8|\0|1|\0|MORE DATA|

2. Player joins the game (send to the gamehost, maybe just send a "join\n<gamestruct>"?)

|SIZE|COMMAND|DEL|USERID|DEL|SESSIONID|
| --- | --- | --- | --- | --- | --- |
|>10|joingame|\0|2|\0|<long-session-id>>|
response (after 3.):
|SIZE|STATE|
| --- | --- |
|2|OK|
or:
|SIZE|STATE|
| --- | --- |
|12|GAME_IS_FULL|

3. Gamehosts checks the USERID and session-id and receives user details
|SIZE|COMMAND|DEL|USERID|DEL|SESSIONID|
| --- | --- | --- | --- | --- | --- |
|>10|checkplayer|\0|2|\0|<long-session-id>>|
response:
|SIZE|STATE|DEL|USERNAME|DEL|MORE_INFO|
| --- | --- | --- | --- | --- | --- |
|?|OK|\0|Fastdeath|\0|MORE_INFO|
or:
|SIZE|STATE|
| --- | --- |
|?|INVALID_SESSION_ID|

4. Gamehost sends command **addplayer** to all clients
|SIZE|COMMAND|DEL|USERID|DEL|USERID|
| --- | --- | --- | --- | --- | --- |
|?|addplayer|\0|1|\0|2|


### Leaving a game
Gamehost sends command **delplayer**
|SIZE|COMMAND|DEL|GAMEID|DEL|USERID|
| --- | --- | --- | --- | --- | --- |
|?|delplayer|\0|1|\0|2|

### When the game starts or the hosts closes the game
Gamehost sends command **delgame**
|SIZE|COMMAND|DEL|GAMEID|
| --- | --- | --- | --- |
|9|delgame|\0|1|


The lobbyserver should check any open games for theier responsibilty and
close "lost" games when required.
