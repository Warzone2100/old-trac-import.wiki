The Lua branch aims to convert all uses of WZScript to Lua. Lua is a powerful scripting language that is especially designed to be easy to embed in an application.

## Current Status

 * The infrastructure is in place, and is only slightly hackish at certain points.
 * The first few levels of the campaign are fully playable.
 * Saving and loading works.

Most work currently lies in converting all script functions, which can be called from scripts, from the WZScript interface to Lua.

## FAQ

###  What happens on luaL_error()?
luaL_error will throw a Lua error. This error will propagate back through Lua code untill it is catched or it reaches C code again. The C code will print the error message and a backtrace to strerr.

Note: This function does not return!

### Does Lua have any preprocessor?
No, Lua does not come with a preprocessor. However, you can easily define and pass functions to provide pieces of custom code, or use loadstring to eval a string.

## Architecture

### Events
There are two types of events:
 * The pure Lua repeating, delayed and conditional events, registerd by data/script/event.lua:conditionalEvent or repeatingEvent or delayedEvent
 * The C to Lua callback event registered using data/script/event.lua:callbackEvent

The Lua events will be evaluated every tick, and when it is time to fire the trigger the associated function is called. To prevent an event handler that called pause to be active multiple times, an event handler is deactivated when called, and reactivated after it returns.

When something happens in C code that the scripts could be interested about, the function src/scriptcb.c:eventFireCallbackTrigger is called. This function will call the Lua function data/script/event.lua:doCallbacksFor with as parameters the parameters for the callback functions. doCallbacksFor will checks its list of registered callbacks and invoke all callback functions that are interested in this event.

### Game Objects

### Saving & Loading
