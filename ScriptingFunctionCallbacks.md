These are used in the place of a trigger and are for events that are to be called at specific times in the game. They will cause the event they are associated with to be called every time unless the trigger for the event is set to inactive.

; `CALL_GAMEINIT`
  This is triggered when the game has initialised.
; `CALL_DROIDDESIGNED`
  This is triggered when the player saves a template design.
; `CALL_DROIDBUILT`
  This is triggered when a unit has been built via a factory.
; `CALL_POWERGEN_BUILT`
  This is triggered when a Power generator has been built.
; `CALL_RESEX_BUILT`
  This is triggered when a Resource Extractor has been built.
; `CALL_RESEARCH_BUILT`
  This is triggered when a Research Facility has been built.
; `CALL_FACTORY_BUILT`
  This is triggered when a Factory has been built.
; `CALL_MISSION_START`
  This is triggered when CTRL + 'M' is pressed so that the script can start a mission.
; `CALL_MISSION_END`
  This is triggered when CTRL + 'B' is pressed so that the script can end a mission.
; `CALL_VIDEO_QUIT`
  This is triggered when the CURRENT video sequence is over, either end of anim or when 'ESC' has been pressed.
; `CALL_LAUNCH_TRANSPORTER`
  This is triggered when the 'Launch' button is pressed on the Transporter interface.
; `CALL_START_NEXT_LEVEL`
  This is triggered when a new level is desired.
; `CALL_TRANSPORTER_REINFORCE`
  This is triggered when a transporter carrying reinforcements for player 0 enters the map.
; `CALL_MISSION_TIME`
  This is triggered when the time specified by setMissionTime() has elapsed.
; `CALL_ELECTRONIC_TAKEOVER`
  Triggered when a unit or a structure for the selectedPlayer are taken over using Electronic weapons.

## Callbacks with parameters
; `CALL_RESEARCHCOMPLETED, ref RESEARCHSTAT, ref STRUCTURE`
  This is triggered when a research topic is complete - major or minor.. RESEARCHSTAt is the research topic that was complete, STRUCTURE is research facility that has completed research.
; `CALL_NEWDROID, player, ref DROID, ref STRUCTURE`
  Triggered when a unit for player is built by a factory. DROID is the unit that was built. structure is the factory that built it, do not assume that the factory is still there!!.
; `CALL_STRUCT_ATTACKED, player, ref STRUCTURE, ref BASEOBJ`
  Triggered when a structure for player is attacked. STRUCTURE is the attacked structure, . BASEOBJ is the unit that attacked the structure (could be NULLOBJECT).
; `CALL_DROID_ATTACKED, player, ref DROID, ref BASEOBJ`
  Triggered when a unit for player is attacked. DROID is the attacked unit, . BASEOBJ is the unit that attacked (could be NULLOBJECT).
; `CALL_ATTACKED, player, ref BASEOBJ, ref BASEOBJ`
  Triggered when a structure or unit for player is attacked. BASEOBJ is the attacked unit, . BASEOBJ is the unit that attacked (could be NULLOBJECT).
; `CALL_TRANSPORTER_OFFMAP, player`
  Triggered when a transporter for player exits the map.
; `CALL_TRANSPORTER_LANDED, GROUP, player`
  Triggered when transporter for player lands; units on transporter are unloaded. into the given GROUP.

## Tutorial callbacks
; `CALL_BUILDLIST`
  Build structures interface up.
; `CALL_BUILDGRID`
  Place structure cursor up.
; `CALL_RESEARCHLIST`
  Choose research interface up.
; `CALL_MANURUN`
  Number of units to manufacture has changed.
; `CALL_MANULIST`
  Choose manufacturing interface up.
; `CALL_BUTTON_PRESSED, buttonID`
  Triggered when an interface button with id buttonID is pressed.
; `CALL_DESIGN_QUIT`
  Triggered when the design screen is closed.
; `CALL_OBJ_DESTROYED, int player, ref BASEOBJ object`
  Triggered when either a unit or a structure for player is destroyed.
; `CALL_DROID_DESTROYED, int player, ref DROID droid`
  Triggered when a unit for player is destroyed.
; `CALL_STRUCT_DESTROYED, int player, ref STRUCTURE structure`
  Triggered when a structure for player is destroyed.
; `CALL_FEATURE_DESTROYED, ref FEATURe feature`
  Triggered when either a unit or a structure for player is destroyed.
; `CALL_OBJ_SEEN, int player, ref BASEOBj object, ref BASEOBJ viewer`
  Triggered when either a unit or a structure is seen by a unit belonging to player.. object is the thing that was seen, viewer is the thing that saw it (may be NULLOBJECT).
; `CALL_DROID_SEEN, int player, ref BASEOBJ object, ref BASEOBJ viewer`
  Triggered when a unit is seen by a unit belonging to player.. object is the thing that was seen, viewer is the thing that saw it (may be NULLOBJECT).
; `CALL_STRUCT_SEEN, int player, ref BASEOBJ object, ref BASEOBJ viewer`
  Triggered when a structure is seen by a unit belonging to player.. object is the thing that was seen, viewer is the thing that saw it (may be NULLOBJECT).
; `CALL_NO_REINFORCEMENTS_LEFT`
  called when the player has transferred all reinforcements from one level to the next.

## Tutorial callbacks (tutorial only)
; `CALL_DESIGN_WEAPON`
  a weapon button pressed.
; `CALL_DESIGN_SYSTEM`
  a system (constructor/ecm/sensor/etc) button pressed.
; `CALL_DESIGN_COMMAND`
  a command droid turret pressed.
; `CALL_DESIGN_BODY`
  a body selected.
; `CALL_DESIGN_PROPULSION`
  a propulsion selected.
; `CALL_ALL_ONSCREEN_DROIDS_SELECTED`
  does exactly when it says on the box.
; `CALL_UNITTAKEOVER, ref unit`
  Unit has been taken over by nexus link.
; `CALL_PLAYERLEFT, ref int player`
  Player has left the multiplayer game.
; `CALL_ALLIANCEOFFER, ref int one, ref int two`
  One offers two an alliance.

[Scripting manual]
[Category:Scripting manual ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Scripting_manual#)
