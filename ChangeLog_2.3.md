2010-04-24: Version 2.3.0
 * General:
   * Fix: Make sure the <config directory> is populated before any write calls are made.([10667])
 * Translations:
   * Updated: Brazilian Portuguese ([10645]), Italian ([10649]), Ukrainian ([10695])

2010-04-17: Version 2.3 RC 1a
 * General:
   * Change: Supress system dialogs when in full screen mode ([10605], #1776)
   * Fix: Actually use saved experience for new droids ([10604], #251)
   * Fix: Various build fixes ([10558], [10561], [10563], [10586], [10595], [10606])
 * Multiplayer:
   * Fix: When using a passworded game, prevent connection to anyone but the host, until verified. ([10572], #1611
 * Mods:
   * Change: DyDo AI updated to version 2.1.1
 * Translations:
   * Updated: Spanish ([10598]), German ([10599]), Croatian ([10588]), Polish ([10577])

2010-04-10: Version 2.3 beta 13
 * General:
   * Change: Crash report and log files now will reside in a UAC friendly directory for windows ([10532], #1759)
   * Change: All platforms will have stderr routed to <configdir>/logs/WZlog*.txt ([10532], #1759)
   * Change: Use system dialogs for reporting errors on Mac ([10474])
   * Change: Change most references to plural "mods" to singular "mod", to discourage using multiple mods ([10498])
   * Fix: Oil features were not being added back to the game when oil derricks were destroyed ([10489], #1726)
 * Multiplayer:
   * Change: Ban IP addresses when kicking people from games ([10465])
   * Fix: Crash during game hosting (#1745, [10480])
   * Fix: Missing cyborg legs in games with 8 human players ([10527], #1740)
 * Campaign:
   * Fix: Crash when cleaning up memory usage between missions ([10476])
 * Mods:
   * Change: DyDo AI updated to version 2.1, and includes its own challenges
 * Balance: ([10537])
   * Remove Cobra prereq from Inferno
   * Increase Plasma Cannon range to 10 and damage to 500
   * Plasma Cannon and Archie can no longer fire while moving
   * Increase HPV weight
   * Decrease Assault Cannon/Twin Assault Cannon weight
   * Increase Lancer/TK damage by 10
   * Increase Bombard damage by 10
   * Heavy Laser damage and reload time increased (overall slight buff)
   * Heavy Cannon and Medium Cannon range increased 0.5
   * Cyborgs sped up a bit

2010-03-29: Version 2.3 beta 12
 * General:
   * Change: Double-clicking trucks will now select them for consistency ([10391], #1472)
   * Change: let users toggle level name via 'showlevelname' console command ([10366])
   * Change: Template loading code changes for backward compatibility with older mods ([10418], #1686, [10425])
   * Fix: Multiple zooming of radar fixes / changes ([10346])
   * Fix: Stop landing VTOLs even if they are below the map height ([10051])
   * Fix: Fix adding more body points than possible when repairing ([10040])
   * Fix: Memory leaks and crash fixes ([10246], [10247], [10248], [10249], [10251])
   * Fix: When failing to load a message, remove it from the message queue to avoid a crash later ([10392], #1660)
 * UI:
   * Change: Improved loading bars ([10102])
 * Campaign:
   * Fix: Fix Tank Killer angle bug in campaign ([10212])
   * Fix: Make sure that for campaign, we always set the is human flag correctly on savegame load ([10081], #1628)
 * Multiplayer:
   * Change: AI script fixes for trucks grabbed on duty, distance limits, power limit for factories, placement checks ([10293], [10323], #1626)
   * Fix: Make sure all templates get all weapons. This hopefully fixes the cyborg leg issue ([10352], #1687)
   * Fix: On new player joining, init the struct before setting flags ([10331], #1688)
   * Fix: Make use of new AI script function pickDroidStructLocation (see below) to fix AI not building a power generator ([10323], #1626)
   * Fix: When droids are taken over, don't send droid count, since droid count isn't read, making the message unparsable ([10038], #894)
   * Fix: Use isFlying instead of isVtolDroid for checking AA targets, AA can now also shoot down transports ([10319])
   * Fix: Only let host set player position/colour, send new players info about unallocated slots too. ([10218])
   * Fix: Fix droid frustration so that droids do not start the game frustrated, make sure that scavs never fire at features ([10085])
   * Fix: Fix the game getting completely messed up if anyone changes position or colour, and then someone leaves ([10069])
   * Fix: Update Dydo-ai to 2.0.8 ([10214])
   * Fix: Update NTW ([10354], [10356], [10357], [10359])
 * Scripts:
   * Added: Add new AI script function that gives position to build a structure while checking that a given droid can build it ([10323])
 * Translations:
   * Fix: Translations now work on the mac ([10316], #927)
   * Updated: German ([10123], [10126], [10291]), Italian ([10242]), Polish ([10268], [10373], [10445]), Spanish ([10305], [10422], [10444]), Estonian ([10423])

2010-02-26: Version 2.3 beta 11a
 * General:
   * Change: Display time and level name in release builds now ([9860])
   * Change: add 'logs' directory in config dir to store all netplay logs. ([9779], #1564)
   * Change: Use -fstack-protector if available ([9940])
   * Fix: NSIS updates ([9764], [9907], [10017])
   * Fix: Only drop artifacts on a fully built factory ([9795], [9787], #1574)
   * Fix: Multiple cross build system fixes ([9870]-[9878], [9899], [10020])
   * Fix: Do not update the orientation of flying droids with respect to the ground. ([10022])
 * UI:
   * New: Add MessageBox support on systems that have Motif ([9814], #1569)
 * Gameplay:
   * Change: Commanders now work the same way in skirmish and campaign ([9941], #1612)
   * Fix: Power generator output should now always be correct ([9891], [9894], #1469)
   * Fix: Trucks could instantly repair structures ([9776])
 * Campaign:
   * Fix: Commanders could have more than the maximum number of units assigned ([9941])
 * Skirmish:
   * Fix: Add back missing cyborg mechanic, thermite and grenadier ([9750], #1607)
   * Fix: Stop AI from building VTOL factory before it is researched ([9713])
   * Fix: Stop giving a massive power bonus to autogame AI players ([9720])
 * Balance: ([9946])
   * Oil derricks are no longer limited ([9698])
   * Cannons and rails have their original 1.10 HP levels restored.
   * Heavy Cannon was moved later-game
   * Assault Cannon, Twin Assault Cannon, and Hyper Velocity Cannon were moved earlier-game (and rebalanced accordingly)
   * Assault Cannon, Twin Assault Cannon, were made lighter
   * Hyper Velocity Cannon can now hit air units, penetrate units, and is lighter, but reloads more slowly and has less HP. It no longer replaces Medium Cannon
   * Plasma Cannon has been made into a cannon (prereqs: HPV + Inferno + Dedicated Synaptic Link Data Analysis Mk3), and has been rebalanced accordingly.
   * Cannons, rails, mortars, and howitzers have their splash damage increased.
   * Ripples and Archies have been nerfed.
   * Lancer has had its damage slightly nerfed. A full lancer rebalance is planned for later.
   * Analogous changes have been done to the corresponding cyborgs and VTOL weapons, as well.
 * Multiplayer:
   * Change: Display map transfer progress, for the host, for each player ([9838])
   * Fix: When player drops, do not remove their oil resources ([9768], #1558)
   * Fix: Fix kicking when host would change limits while hosting a game ([9824], #1577)
   * Fix: When a player drops, abort the map transfer ([9838])
   * Fix: Fix game going out of sync when some Alt key combinations were used ([9840], #1474)
   * Fix: Remove disabled players from the map when scavengers are turned on ([9724])
   * Fix: When player aborts file transfers, close the old filehandle. ([9923])
   * Fix: When player is forced to drop, don't strand them in the lobby. ([9924])
   * Fix: Try to fix all SIGPIPE and SIGBUS issues on linux ([9915]-[9918], [9954], [9985], #1136)
   * Fix: Some droids were not showing up as destroyed on all players' screens ([9944])
   * Fix: Add a 1s delay between sending a quit message, and closing the socket ([9984])
   * Fix: On player join, send stats from other players to them ([9993])
   * Fix: On player quit, close things down and cleanup correctly ([10004])
   * Fix: On host quit in buffer fill routine, then exit out into lobby with correct error message. ([10003])
 * Mods:
   * New: DyDo-AI added to bundled mods ([9901])
   * Fix: Update NTW to work with new template system and other various fixes ([9773], [9910])
   * Removed: Aivolution removed from bundled mods ([9752])
 * Translations:
   * Fix: Make more strings translatable ([9758])
   * Updated: Spanish ([9759], [9828]), Brazilian ([9829]), Ukrainian ([9830]), German ([9831], [9931]), Croatian ([9883]), Polish ([9933])

2010-02-07: Version 2.3 beta 10
 * General:
   * Change: Add mod list to crash report file ([9651])
   * Fix: Various warnings and asserts ([9494], [9500])
   * Fix: Redundant components being still available if researched after being made redundant (#1462, [9492])
   * Fix: Now also oil derricks are darkened by true fog of war and pulse when selected ([9543])
   * Fix: Clear teams when loading from in-game menu ([9541])
   * Fix: Unbuilt structures and walls should not confer visibility ([9537], #1483)
   * Fix: Sensor in range check bug ([9531])
   * Fix: Sound related crash on exit ([9528], #1444)
   * Fix: Structures popping in and out of true fog of war darkness ([9502])
   * Fix: Only play detection samples when that person found the power resource / artifact ([9596], [9643], #1496 )
 * Multiplayer:
   * Change: Add sync counters to help diagnose when we can't sync anymore due to the packet size exceeding our limits. This is in netplay-xxxx_yyyy.log in your config directory! ([9584])
   * Change: "netplay.log" to now be "netplay-xxxx_yyyyyy.log" where xxxx # month&day and yyyyyy hour&min&sec ([9645])
   * Fix: When player drops, make sure to destroy everything they had ([9644], #1020)
   * Fix: Fix kicking issues when players tried to play a game when they came from a previous game ([9603])
   * Fix: Network synchronization updates was broken for most orders ([9681], #1505, #1516)
   * Fix: Remove disabled players from skirmish games with scavengers turned on ([9724])
   * Fix: Re-initialize player data when a player is removed ([9963])
   * Fix: Fix assert if socket set not allocated but socket needs to be deleted. ([9967])
 * Skirmish:
   * Fix: The Wide Spectrum Sensor no longer works as a Counterbattery sensor as this allowed cheating ([9560])
   * Fix: Workaround for bug that made AI stop research sometimes fixed ([9534])
   * Fix: Some AI unit templates had multiple turrets, but shouldn't have ([9605], #1510)
   * Fix: Scoreboard should be more accurate ([9587], #1500)
   * Fix: Scavenger AI is now active again ([9692], #1550)
 * Graphics:
   * Change: Clear frame buffer on start and exit ([9634])
   * Fix: Use correct coordinates for menu, radar, selection box ([9555])
 * Translations:
   * Fix a string for translating ([9511])
   * Updated: Spanish ([9512], [9558]), Estonian ([9513], [9613]), Russian ([9552]), Ukrainian ([9601]), Croatian ([9653])

2010-01-24: Version 2.3 beta 9
 * General:
   * Fix: Formation speed limiting should be off ([9372])
   * Fix: Saving games would often crash, and proximity blips not display ([9382], #1443)
   * Fix: AIs would use host's truck templates ([9426])
   * Fix: Miscellaneous bugs and crashes ([9354], [9412], [9425], [9434], [9450], [9479])
 * UI:
   * Change: Add key mapping to trap/untrap cursor, alt-t by default ([9481])
   * Change: Stop scrolling when the mouse leaves the window ([9428], [9438], [9449])
   * Change: Increase the scroll area from 16 to 22 pixels ([9443])
   * Fix: No longer possible to start a game with everyone on the same team ([9457])
   * Fix: Speeding up the game sped up some of the GUI ([9462])
 * Multiplayer:
   * Change: Players will no longer appear in games for a split second if they have the wrong password ([9425])
   * Fix: Players would sometimes be kicked out after one minute, even if they had the same data ([9378])
 * Gameplay:
   * Fix: Shift+click on radar now queues orders as well ([9361])
   * Fix: Projectiles that hit wrong target now do damage to the wrong target ([9430])
 * Graphics:
   * Fix: Build progress bar is in the right place now ([9374])
   * Fix: Some water tiles looked weird in 8c-Manhattan ([9418])
   * Fix: Factory had visible seams in some places ([9404])
 * Skirmish:
   * Change: AI is now more efficient at research ([9384])
   * Change: Research messages are now more specific: "Machinegun damage +25%" instead of "upgrades machinegun damage" ([9393])
   * Fix: Some numbers were unnecessarily specific: 99% instead of 100%, 999 instead of 1000 ([9394])
   * Fix: Flamer Autoloader Mk2 doesn't prerequire Flamer Autoloader ([9394])
 * Translations:
   * Fix: Spanish locale didn't work on Linux ([9371])
   * Updated: Spanish ([9366], [9369], [9410], [9421], [9470])
   * Updated: Polish ([9471])
   * New: Croatian ([9476])

2010-01-19: Version 2.3 beta 8
 * General:
   * New: Mod files in mods/autoload/ are now autoloaded - note that this is NOT the previous autoload location ([9290], #1415)
   * Fix: Crash when switching between players in ctrl+o cheat menu ([9283])
   * Fix: Better projectile collision detection ([9288])
   * Fix: Remove all fog of war darkening when satellite uplink built ([9216])
   * Fix: Faster game loading when vsync enabled ([9167], [9163])
   * Fix: Widget ID corruption leading to disappearing reticule and other GUI bugs ([9325])
   * Fix: Miscellaneous crashes and asserts ([9153], #1219, [9192], [9152], ticket: 1402, [9248], [9181], [9174])
 * Graphics:
   * Change: Darken features and buildings that you cannot see due to fog of war ([9322], [9343])
   * Fix: Only lift fog of war for what you can see ([9199], [9204], [9216])
 * UI:
   * Change: "HOST" appears below host ([9340])
   * Change: Laser satellite firing and structure under attack now generate a radar blip ([9313], [9292], #1134)
   * Change: Allow keyboard shortcuts to use the Cmd key as a modifier ([9307])
   * Fix: The hide interface keyboard shortcut (Tab, by default) now hides the minimap and console, as well ([9273])
   * Fix: Non-ascii characters now work, instead of appearing to clear all text ([9287], #1330)
   * Fix: Radar blips should no longer disappear with some zoom levels ([9197])
   * Fix: Make build progress bars look nicer by adding a gradient ([9157])
   * Fix: Design form sometimes displayed incorrect component ([9255])
   * Fix: Make keyboard shortcuts look nicer: "Ctrl + F11" instead of "lctrl - f11" ([9307])
 * Balance: ([9339])
   * Pulse Laser range decreased to 14
   * Heavy Laser range increased to 16 (and damage toned down to match)
   * Prices of Pulse Laser Tower, Pulse Laser Hardpoint, Pulse Laser Emplacement, Lancer Hardpoint increased to match weapon changes
   * Scourge Missile range decreased to 14
   * Seraph Missile Array range increased to 15
   * Short-range accuracy of Mini-Pod, Lancer, Tank Killer, and Scourge Missile decreased - long range-accuracy remains unchanged
   * Lancer price increased to 150
   * Lancer no longer prerequires Mini-Rocket Array
   * Mini-Rocket Array damage increased
   * Splash radius of mortars, howitzers, cannons, and rails increased
   * Damage of cannons and rails against cyborgs and tanks increased
   * Damage of artillery against tracked tanks decreased
   * Damage of artillery against hover tanks increased
 * Gameplay:
   * Change: Ctrl + Alt + mouse wheel to change game speed ([9178])
   * Change: Formation speed limiter has been removed due to bugs and sync issues ([9331],  #1177, #1167)
   * Fix: Templates created with the design screen started at 1 power/HP instead of 0 ([9159])
   * Fix: Changing speed no longer gives a "cheating" warning ([9177])
   * Fix: Bugs with game speed changing abruptly should be fixed ([9280], [9251])
   * Fix: Rounding errors in power code ([9172])
   * Fix: Tank Killer didn't fire sometimes ([9339])
   * Fix: Some structures should be obsoleted by others ([9339])
 * Challenges:
   * Fix: Restore challenge timer when loading a challenge savegame ([9207])
 * Campaign:
   * Change: Save an "Autosave" game when a mission is finished ([9145])
   * Fix: Transports in campaign could be controlled sometimes (#1418, [9297])
 * Skirmish:
   * Change: Rename Dragon from "Super Heavy Body" to "Multi Turret Body" ([9194])
   * Fix: Allow the AI to know where the game's starting resources are ([9203], [9202])
 * Translations:
   * Fix: Actually include Ukrainian translation in the Windows installer ([9329])
   * Updated: German ([9228])

2010-01-10: Version 2.3 beta 7
 * General:
   * Change: No longer always show all oil derricks in skirmish since it was leaking too much information about where the enemy expands (#1087, [9060])
   * Fix: Some challenges placed players on the wrong positions ([9057])
   * Fix: Tutorial could not be finished ([9034], #1361)
   * Fix: Tutorial / Fast Play works again ([9029])
   * Fix: Fog of War now shown in all radar modes ([9059])
   * Fix: Messages sent to allies no longer appear twice ([9055])
   * Fix: Audio queue not being cleared properly ([9107], #1391)
   * Fix: Incendiary weapon fire could appear in the wrong place ([9126])
   * Fix: Various bugs and crashes ([9069], [9063], [9053], [9042], [9048], [9095], [9098], [9108], #1383, [9113], #1334, [9129])
 * Gameplay:
   * Change: Sensor tanks now target automatically. ([9105], #1392)
   * Change: Power now limited to 100000 ([9073])
   * Fix: Transporters didn't fly to delivery point ([9066])
 * Multiplayer:
   * Change: Allow host to choose teams for any player ([9094])
   * Change: Revert outgoing traffic shaping again ([9134])
   * Fix: Do not allow kicks to be ignored ([9064], #1375)
   * Fix: Revert new sync code to fix sync issues ([9043], [9044])
   * Fix: Make sure beacons are only seen by those who should ([9083], #1250)
 * Translations:
   * New: Ukrainian ([9040])
   * Updated: German ([9072]), Estonian ([9079])

2010-01-06: Version 2.3 beta 6
 * General:
   * Change: "--cheat" command line option no longer necessary for cheat codes. ([8976])
   * Change: New codes "cheat on" and "debug" for turning on debug mode, and "cheat off" for turning it off, in case Shift+Backspace isn't working. ([8976])
   * Change: Do soft fading of fog of war. ([9008])
   * Fix: Crash when calling in reinforcements in campaign. ([8966])
   * Fix: "make dist" now includes autorevision.conf in the tarball, so the version is displayed correctly when compiling from source. ([8957])
 * UI:
   * Change: Game lobby is now bigger. ([8936])
   * Change: Password is asked in a separate dialog, instead of below lobby. ([8936])
   * Change: Do not display the two Warzone logo backdrops. ([8934])
   * Change: Add a shadow to the sideways text to make it more readable. ([8931])
   * Fix: Crash when trying to join a game via IP. ([8999])
   * Fix: Players list didn't appear when exiting from limits screen. ([8962])
   * Fix: Change all missile upgrades to use Scourge icon, since the Avenger icons were somewhat confusing. ([8959])
   * Fix: Always save changed droid templates. ([9014])
 * Multiplayer:
   * Fix: Host can change position and color of other players, really this time. ([8991])
   * Fix: Players will not automatically quit and disconnect after losing a multiplayer game. ([8969])
   * Fix: Give an error message when joining a multiplayer game is unsuccessful, instead of crashing or causing others to crash. ([8937])
   * Fix: Sync improvements. ([8975])
   * Change: Readd outgoing traffic shaping. ([9006])
   * Change: Remove excessive log messages. ([9005])
   * Change: Don't forward port 9990, we only need 2100. ([9012])
   * Change: Do UPnP device detection only when going to the "Host Game" menu. ([9013])
 * Translations:
   * Updated: Estonian ([9001]), Polish ([9002]), German ([9003])

2010-01-02: Version 2.3 beta 5
 * General:
   * Change: Show sensor visibility coverage on terrain and minimap (#1289, [8918])
   * Change: Add more key shortcuts (#806)
   * Change: Screenshots now get saved in "screenshots", not "screendumps" ([8818])
   * Change: Deselect campaign transport when trying to give it orders instead of just doing nothing ([8856])
   * Change: Revert broadcasting picking up oil drums, per forum consensus ([8888])
   * Change: Add support for an optional descriptive header for stats files ([8897])
   * Fix: Tally up construction borgs/trucks in SP games as well ([8726], #966)
   * Fix: Trucks can't guard things, super cyborgs can ([8808])
   * Fix: Don't deselect a retreating unit if it's the only unit selected ([8815])
   * Fix: Can order more than one transport at one time in multiplayer ([8854])
   * Fix: Make VTOLs finish patrolling/scouting before returning to rearm ([8863])
   * Fix: Rearming pads now actually rearm at the speed they're intended to, rearming upgrades affect rearming pad repair speed ([8864])
   * Fix: Auto-repair was sometimes instantaneous ([8898])
   * Fix: Assorted bugfixes ([8793], [8807], [8843], [8846], [8849], [8860])
   * Fix: Various Xcode project fixes ([8798], [8800], [8820], [8852], [8859], [8915])
   * Fix: Update win32 cross-build scripts ([8851], [8903], [8906], [8908], [8910])
 * UI:
   * Change: Add small text, use for ready button ([8795])
   * Change: Show version number of games in the lobby ([8795])
   * Change: Updated images ([8803])
   * Fix: Commanders now display the correct amount of power/health in the design screen ([8877])
   * Fix: Design screen issues with two weapons and indication of active component ([8881])
   * Fix: Correctly calculate secondary weapon shadow power/HP, allow changing primary weapon without removing secondary weapons ([8883])
 * Multiplayer:
   * New: Add the laser satellite to the limits screen ([8729], #1227)
   * New: Add a host has dropped dialog when the host drops ([8717])
   * New: Add a host only dialog that warns them they are about to kill the game if they quit ([8717])
   * Change: Fix the hash routines to use network byte order ([8762])
   * Change: Host can change position and color of other players ([8805])
   * Fix: Enforce default limits if host did not enter limits in the limits screen ([8713])
 * AI:
   * Change: No base builds faster by droids cooperating on more buildings; remove AI cheating of 1500 free power on full base games ([8847])
 * Balance:
   * Update cyborg lasers to match changes to regular lasers
   * Change cyborg transport research icon to cyborg transport
   * Change Lancer's prereqs from HEAP Mini-Rockets to HE Mini-Rockets Mk3
   * Allow only Dragon to have multi-turret; decrease its HP by 50 ([8895])
 * Translations:
   * Updated: Brazilian ([8699]), Finnish ([8913]), German ([8761], [8916])

2009-12-13: Version 2.3 beta 4
 * General:
   * New: For windows people only, show a popup window for errors. ([8652])
   * New: Add config variable 'UPnP' to enable/disable UPnP detection / routines.  1=on, 0=off, default is ON. ([8651])
   * Change: Don't add UPnP redirects in singe player skirmish ([8649])
   * Fix: Loading savegames would sometimes make you the wrong player - this breaks all skirmish savegames - campaign savegames are fine ([8626])
   * Fix: Fixed endianness issues - PowerPC Macs can now play with others ([8593])
   * Fix: Hardware-accelerated cursors work correctly in Mac OS X ([8611])
   * Fix: Some crashes ([8596], [8636], [8677])
 * Multiplayer:
   * New: ".message" sends message to allies ([8640])
   * Change: "5message" appears as "(private to Blue) message" instead of "(private) 5message" ([8640])
   * Fix: "5message" now sends message to player in position 5 instead of ID 5 ([8640])
   * Fix: Game setup screen updates now happen instantly, instead of every 2 seconds ([8603])
   * Fix: AI difficulty slider can now be dragged continuously ([8601])
   * Fix: Map download progress doesn't clear chat screen anymore ([8603])
   * Fix: Map transfers should no longer crash. [8667]
 * Gameplay:
   * New: Multiplayer alliances menu now appears in Intelligence screen ([8638])
   * Change: Show proximity blips again for oil resources, but they do not blink on map ([8587])
   * Fix: Multiplayer alliances menu sorted by position again ([8638])
   * Fix: Bug that caused transporter not to disembark when auto-repairing and allow order to be queued ([8624])
   * Fix: Don't allow players to control the transport in single-player campaign. ([8666], [8670])
 * Scripting:
   * New: Function droidCanReach() allows checking if droid destinations are possible ([8644])
 * AI:
   * Change: AI will set all its droids to 'do or die' and no longer build repair centers ([8681])
   * Fix: Make AIs go for closest oil first (#1166, [8632])
 * Graphics:
   * Change: New wall models for the player in campaign and in multiplay ([8665])
 * Translations:
   * Updated: French ([8614]), Italian ([8661]), German ([8662])

2009-11-29: Version 2.3 beta 3
 * General:
   * Change: Windows installer updated, and allows user to choose video to download ([8561], #1111)
   * Fix: Make Warzone work correctly in Mac OS X again. ([8469], [8481])
   * Fix: Some crashes. ([8478], [8498], #1099)
 * Gameplay:
   * Fix: Friendly fire wasn't working correctly. ([8496])
   * Fix: REALLY REALLY make sure AIs can't build on burning oil resources. ([8493])
 * Multiplayer:
   * Change: Put UPnP device detection into a background thread. ([8563])
   * Change: Multiplayer game setup screen changes including sort by position and show info for AIs ([8559])
   * Fix: Games with exactly 5 players no longer have template issues. ([8500])
   * Fix: Map transfers improved. ([8533], #1104)
   * Fix: When host drops a game, broadcast a dropped message. ([8538])
   * Fix: Player count in lobby. ([8538])
 * Campaign:
   * Fix: Transport works correctly in campaign now. ([8540])
 * Graphics:
   * Change: Backport building blueprints from trunk. ([8562])
   * Change: Make use of the new scavenger icons (#1093, [8488])

2009-11-21: Version 2.3 beta 2
 * General:
   * Change: Allow either the normal return/enter key or the numpad enter key to terminate strings. ([8425], #1055)
   * Change: Alt+click now works in Mac OS X. ([8432], #1084)
   * Change: New and improved HP bars! Now 2 pixels high! ([8428])
   * Change: New game mode - challenges. See who can complete a fixed game setup the quickest! (#778)
   * Fix: Assorted bug fixes ([8399], 8400)
 * Gameplay:
   * Change: You can now repair/rearm/upgrade/guard allied units and structures. ([8432], #1084)
   * Change: Cursors should now more accurately represent what happens when you click there. ([8432], #1084)
   * Change: Cyborg transports can be unloaded with Alt+click. ([8421], #1084)
   * Change: VTOLs will scout with Alt+click. ([8432], #1084)
   * Change: Repair turrets are more reliable now, and don't fidget before repairing. ([8421], #1084)
   * Change: You can damage your own units/structures with Alt+click again. Allies are still immune. ([8432], #1084)
   * Change: Cyborg transports should fly at a lower height now - so they shouldn't take so long to descend. ([8430])
 * Multiplayer:
   * Change: Add UPnP support to automatically forward the needed ports on supported routers ([8445], [8446], [8447], [8449], #1073)
   * Change: In skirmish always show position of and do not show proximity messages for oil wells ([8444], #1087)
   * Fix: Set AI colors ([8409], #1070)
   * Fix: Enable/disable AIs ([8409], #1065)
   * Fix: Send team position ([8409], #1075)
   * Fix: Add missing wrf files for limiter screen. ([8408])
   * Fix: All multiplayer games are shown again. ([8467])
 * Graphics:
   * Fix: Corrected cyborg transport model ([8404])
   * Fix: Correct menu captions ([8414])
 * Translations:
   * Updated: German ([8452]), Dutch ([8412])
 * Mods:
   * NTW: Cannons and Cyborgs balance update ([8395])

2009-11-14: Version 2.3 beta 1
 * General:
   * Change: Try to display dialog box when a internal game error causes game to crash on Windows ([8307])
   * Change: Switched fontconfig question from scary pop-up message to NLS sub-feature ([8359], #1034).
   * Change: Add new debug flag of "input" used for debug messages for input issues (keyboard/mouse)  ([8376])
   * Change: Add modifier to the keymap editor to show which keys are set to the numpad ([8376])
   * Change: Warzone 2100 -2.3 is the new (default) config direcotry ([8387])
   * Change: NTW Research Balance Update, Cannons, Missiles & Rockets ([8385])
   * Fix: Use Enable GLC_AUTO_FONT to enable it to fallback to different fonts if the default font doesn't contain the needed font. ([8365])
   * Fix: Reduce the time it takes to rebuild font cache on Vista and Windows 7 (#1013, [8322])
   * Fix: Collection of smaller bugfixes (#997, #1018, #1021, #1006)
   * Fix: make distcheck should now work after initial make (to generate yacc/lex files) ([8360])
 * Multiplayer:
   * Change: Drop SDL_NET in favor of using BSD sockets (same as trunk code) ([8342], #1038)
   * Change: Try to mitigate turnOffMultiMsg() via setting isMPDirtyBit when needed. ([8369])
   * Change: Max unit count is down from 300 to 150 to mitigate bandwidth issues. ([8369])
   * Change: Sync code is now run when isMPDirtyBit is set or 315ms has expired for droids / 630ms for power / 450 ms for structures ([8383])
   * Change: Ping (in game, not lobby!) & score is now sent more frequently ([8369])
   * Change: MAX_BYTESPERSEC bump up to 7K from ~3.3K to mitigate when we can sync. ([8369])
   * Change: When we have reached MAX_BYTESPERSEC limit, inform of this event in the logs **FOR THIS BETA ONLY** ([8369])
   * Change: Only tally up outgoing bytes instead of both incoming and outgoing bytes when checking for max packet size. (8386)
