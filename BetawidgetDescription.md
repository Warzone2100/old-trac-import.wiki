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

### Limitations
The current design of betawidget has two limitations:
# Widgets must have rectangularbounding boxes (visually they can appear to be any shape; but events &c assume them to be rectangular).
# If a widget includes any OpenGL content (e.g. a rotating PIE model) then it will be on-top, even if the widget is covered by other widgets. (A valid, however, unpractical solution would be to use FBOs.)

## Status
Although still in the early stages quite a lot is functional, namely
 * the GObject inspired object system;
 * event handling;
 * the base widget class.
With most of the core complete focus has shifted to actually implementing the various widget types.

## Developer Information
### TODO
 * Switch to a compositing system, whereby each widget has its own Cairo context complete with a re-draw system. (**Done!**)
 * Investigate the best way to get hardware accelerated compositing. (Not currently needed, but interesting nether the less.)
  * Plain old GL_QUADs with a texture?
  * Render everything to an FBO (including GL widgets), ideal?
 * Improve the fitting algorithm for horizontal and vertical boxes (hBox and vBox).
 * <code>const</code> correctness.
 * Sprinkle asserts here, there and everywhere!
 * Define an animation API;
  * may depend on widgets drawing to OpenGL textures
  * should be none of the widgets concern.

### Widget Drawing/Painting
Each widget instance has its own Cairo drawing context along with a flag specifying if the widget needs to be redrawn or not. When the status of a widget changes (e.g., in response to an event handler) the widget should set the redraw flag to <tt>true</tt>.

When a widget is asked to draw itself the widget first checks to see if it needs redrawing or not; if so the user-defined widgetDoDraw method is invoked to draw the widget to the Cairo context; otherwise, no action is taken. Next, the widget draws each of its children in-turn (by calling widgetDraw on them).

The widget system relies on just-in-time compositing to produce the final result which is displayed on-screen. Once all widgets have been drawn they must be composited onto a single image/texture before they can be useful to the user.

This compositing process is currently done entirely in software (using cairo). Should the performance prove unacceptable then it is likely that we will switch to OpenGL to hardware accelerate the process.

### Event Handling
This is one of the more complex elements of betawidget. In betawidget events come in two forms:
# **core events** which are events that have a 1:1 mapping with SDL events;
# **extended events** which are those which have no corresponding SDL event.

All events begin life as a core event, with it being the job of a widgets event dispatcher to convert core events into extended events. The dispatcher also has the job of passing relevant events onto child widgets. 

The current **core events** are:
 * *Mouse down*, which is sent whenever a mouse button is depressed on a widget.
 * *Mouse up*, which is the same as *mouse down* except that it is sent when a mouse button is released.
 * *Mouse move*, sent whenever the mouse moves.
 * *Key down*, used to indicate that a key has been pressed. Should the key remain down for an unspecified period of time (keyboard repeat rate) multiple of the events will be sent to the widget.
 * *Key up*, sent when a key is released (no longer down).

The default widget event dispatcher (see betawidget/widget.c:widgetHandleEventImpl) uses these core events to generate several **extended events**, which are more convenient. These include:
 * *Mouse click*, which is as the name suggests a click event. The actual semantics of this event are rather complex (and will be explained in a dedicated section).
 * *Mouse enter*, generated when the mouse enters a widget.
 * *Mouse leave*, the opposed of *mouse enter*, sent when the mouse leaves a widget.
 * *Focus*, a pseudo event, generated when either us, or one of our children gains (keyboard) focus.
 * *Blur*, the opposite of *focus*, generated when we are loosing focus (which is **always** as a result of another widget gaining it).

[Category:Development ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Development#)
