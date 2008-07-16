Betawidget is the name given to the new GUI library currently in development.

## Design
Betawidget is loosely based off of several different GUI toolkits.
 * The object model is based off of GObject (minus a few unnecessary features).
 * The events system was inspired by that of the W3C DOM (JavaScript).
 * The layout mechanism for widgets is taken from Qt.
 * Drawing is done using Cairo; with SVG files being used to define the visual appearance of widgets.

This gives Betawidget several advantages over the current widget library.
 * It will be scriptable (so modders can create/modify their own GUIs)
 * It is scaleable (so the GUI size can change depending on the users screen-resolution)
 * It will support much more complex widgets, including but not limited to
  * multi-line text entry fields
  * scrollable widgets
 * It will have reasonable unicode support (UTF-8); allowing for non-English language input.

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
 * Define a dragging API for widgets such as sliders.
 * Find someone to consult on regarding the Lua interface (devurandom?)
 * Add support for bitmap masks for the purposes of mouse-event detection; this will allow for non-rectangular widgets. (**Done!**)
 * Add a special *text* event, designed to handle the inputting of text. This is firsty to ensure we are compatible with SDL 1.3 and secondly to make text handling easier. (**Done**)
 * Implement timer support. (**Done**)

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
 * *key up*;
 * *text*.

The default widget event dispatcher (see betawidget/widget.c:<code>widgetHandleEventImpl</code>) uses these core events to generate several **extended events**, which are more convenient. These include:
 * *mouse click*;
 * *mouse enter*;
 * *mouse leave*;
 * *focus*;
 * *blur*.

Furthermore it also incurs the responsibility of doing some bookkeeping for the widget. This includes thing such as if the widget has focus or not, if the widget has the mouse over it and if the mouse is pressed down.

#### Mouse Click Event Specifics
Although a seemingly simple and somewhat superfluous event, the *mouse click* event does serve a specific purpose. This purpose is to emulate the functionality and behaviour that users have come to expect.

In order for a click event to be generated the following events must occur in sequence:
 * The widget receives a *mouse down* event;
 * which is followed by one or more *mouse move* events;
 * with the corresponding *mouse up* event occurring on the same widget that received the *mouse down* event.

This behaviour is important as it allows a user to 'void' clicking on a widget by moving the mouse off of the widget and releasing the mouse button. This is similar to how, in a game of chess, so long as one does not take ones hand off of a piece, they are still able to change their mind.

#### Timers
Betawidget includes complete support for timers; which are handled in much the same way as any other event. The only main difference, so far as the user need be concerned is that timers are added using <code>widgetAddTimerEventHandler</code> as opposed to <code>widgetAddEventHandler</code>.

#### Compatibility
Although the **core events** are based off of those in SDL Betawidget is not limited to being used with SDL. I am currently in the process of writing a Qt wrapper that will produce core events from Qt events. This will allow for betawidget to be used inside of Warzone Studio (which is also being written in Qt).


### Widget Masking
It has become apparent that the assumption that all widgets are rectangular (and so have a rectangular bounding box for the purposes of event handling), is not a viable one. Therefore, I am in the process of adding support for masks to betawidget.

How masks work is probably best illustrated by use of a diagram. Consider the following widget

![BetawidgetMaskButton.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Image/BetawidgetMaskButton.png/BetawidgetMaskButton.png)

the bounding box is represented by a rectangle (dashed line) and the button itself (i.e., what the user sees) by a green hexagon. It would be undesirable for mouse clicks/events outside of the hexagon to be handled by the buttons event handlers. Therefore, to hide, or *mask* unwanted events the following mask is used:

![BetawidgetMaskMask.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Image/BetawidgetMaskMask.png/BetawidgetMaskMask.png)

as is evident from the image, white regions of the mask allow events to pass unabridged, while black areas do not. Putting this all together gives us the following:

![BetawidgetMaskExploded.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/Image/BetawidgetMaskExploded.png/BetawidgetMaskExploded.png).

The mask *is* a cairo context, much like the context the button itself is rendered too. The difference is that instead of being a 32-bit ARGB surface, it is an A1 or *bit-mapped* surface. (So each pixel is either 1 or 0, with there being 8 pixels packed into a single byte.)

There is no requirement for the mask to be representative of the widget, although masks which do not correspond to the outline of the widget may be counter-intuitive to users.

#### Why Masking is Important
The advantage of using masking, over say, just a plain bounding rectangle, is that it is possible to arrange widgets in an optically favourable layout. Without masking, it would not be possible for any two widget's bounding boxes to overlap (as multiple events would be generated). If a layout container can be sure that the widgets being added to it make use of masks then it will be able to safely allow for their bounding boxes to overlap.

### Ideas

 * Use glTexImage2D for smaller windows, keep around the contents for fast redraws. Most windows are small.

[Category:Development ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Development#)
