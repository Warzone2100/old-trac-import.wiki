Betawidget is the name given to the new GUI library currently in development.

## Design
Betawidget is loosely based off of several different GUI toolkits.
 * The object model is based off of GObject (minus a few unnecessary features).
 * The events system was inspired by that of the W3C DOM (JavaScript).
 * The layout mechanism for widgets is taken from Qt.
 * Drawing is done using Cairo.

This gives Betawidget several advantages over the current widget library.
 * It will be scriptable (so modders can create/modify their own GUIs)
 * It is scaleable (so the GUI size can change depending on the users screen-resolution)
 * It will support much more complex widgets, including but not limited to
  * multi-line text entry fields
  * scrollable widgets

## Status
Although still in the early stages quite a lot is functional, namely
 * the GObject inspired object system;
 * event handling;
 * the base widget class.
With most of the core complete focus has shifted to actually implementing the various widget types.

## Developer Information
### TODO
 * Switch to a compositing system, whereby each widget has its own Cairo context complete with a re-draw system.
 * Improve the fitting algorithm for horizontal and vertical boxes (hBox and vBox).
 * <code>const</code> correctness.
 * Sprinkle asserts here, there and everywhere!

[Category:Development ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Development#)
