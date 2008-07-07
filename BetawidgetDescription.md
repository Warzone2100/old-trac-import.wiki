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
The current design of betawidget has one main limitation:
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
  * Plain old <code>GL_QUAD</code>s with a texture?
  * Render everything to an FBO (including GL widgets), ideal?
  * <code>glDrawPixels</code>, no texture space required?
 * Improve the fitting algorithm for horizontal and vertical boxes (hBox and vBox).
 * <code>const</code> correctness.
 * Sprinkle asserts here, there and everywhere!
 * Define an animation API;
  * may depend on widgets drawing to OpenGL textures
  * should be none of the widgets concern.
 * Find someone to consult on regarding the Lua interface (devurandom?)
 * Add support for bitmap masks for the purposes of mouse-event detection; this will allow for non-rectangular widgets. (**In progress**)

### Anatomy of a Dialog
The following is a sample betawidget dialog. Although (hopefully) the finished GUI will not look anything like this the semantics should remain the same.

![BetawidgetDialog.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Image/BetawidgetDialog.png/BetawidgetDialog.png)

With class names annotated.

![BetawidgetDialogAnnotated.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Image/BetawidgetDialogAnnotated.png/BetawidgetDialogAnnotated.png)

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
 * *mouse down*;
 * *mouse up*;
 * *mouse move*;
 * *key down*;
 * *key up*.

The default widget event dispatcher (see betawidget/widget.c:<code>widgetHandleEventImpl</code>) uses these core events to generate several **extended events**, which are more convenient. These include:
 * *mouse click*;
 * *mouse enter*;
 * *mouse leave*;
 * *focus*;
 * *blur*.

Furthermore it also incurs the responsibility of doing some bookeeping for the widget. This includes thing such as if the widget has focus or not, if the widget has the mouse over it and if the mouse is pressed down.

#### Compatibility
Although the **core events** are based off of those in SDL Betawidget is not limited to being used with SDL. I am currently in the process of writing a Qt wrapper that will produce core events from Qt events. This will allow for betawidget to be used inside of Warzone Studio (which is also being written in Qt).

### Ideas

 * Use glTexImage2D for smaller windows, keep around the contents for fast redraws. Most windows are small.

[Category:Development ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Development#)
