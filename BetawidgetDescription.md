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
 * Switch to a compositing system, whereby each widget has its own Cairo context complete with a re-draw system. (**Done!**)
 * Improve the fitting algorithm for horizontal and vertical boxes (hBox and vBox).
 * <code>const</code> correctness.
 * Sprinkle asserts here, there and everywhere!

### Widget Drawing/Painting
Each widget instance has its own Cairo drawing context along with a flag specifying if the widget needs to be redrawn or not. When the status of a widget changes (e.g., in response to an event handler) the widget should set the redraw flag to <tt>true</tt>.

When a widget is asked to draw itself the widget first checks to see if it needs redrawing or not; if so the user-defined widgetDoDraw method is invoked to draw the widget to the Cairo context; otherwise, no action is taken. Next, the widget draws each of its children in-turn (by calling widgetDraw on them).

The widget system relies on just-in-time compositing to produce the final result which is displayed on-screen. Once all widgets have been drawn they must be composited onto a single image/texture before they can be useful to the user.

This compositing process is currently done entirely in software (using cairo). Should the performance prove unacceptable then it is likely that we will switch to OpenGL to hardware accelerate the process.

### Event Handling
This is one of the more complex elements of betawidget. In betawidget events come in two forms:
# **Core events** which are events that have a 1:1 mapping with SDL events;
# **extended Events** which are those which have no corresponding SDL event.

All events begin life as a core event, with it being the job of a widgets event dispatcher to convert core events into extended events. The dispatcher also has the job of passing relevant events onto child widgets.

[Category:Development ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Development#)
