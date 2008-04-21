# Existing GUI
The main problems with the current widget/form system are:
 * It is convoluted and hard to maintain.
 * It provides a limited set of widgets.
 * It is hard to develop for, requiring a lot of boiler plate code.
 * It is not really script friendly.

While the public interface is nothing short of awful, the actual implementation of some of the widgets it not that bad.

Therefore, the general consensus is that it needs to be redesigned. While many have proposed using an OpenGL widget toolkit instead of our own, I do not see this as being practical:
 * It would add an extra dependency.
 * It would probably use its own font rendering system. 
 * It would need to be skinned.

# New GUI Proposal
## Requirements
The new GUI needs to be:
 * easy to use, requiring as little boiler-plate code as possible;
 * flexible, such that all of the widgets currently used in Warzone can be re-created using it;
 * scriptable, allowing the scripting engine access to the functionality it provides;
 * testable and simulate-able.

## Potential Solution
The design which I am proposing (hopefully) solves these problems. Broadly:
 * It uses an object oriented system based off of GObject, albeit heavily stripped down.
 * Drawing it done using cairo, thus providing vector drawing capabilities.
 * General design borrowed from Swing.
 * All widgets are containers and so can contain children.
 * Events are passed bottom-up, so if we clicked on a button the click event would pass: Form =>    ... => Button

## Code Samples
### Object Creation/Destruction
The object system is borrowed from that of GObject, albeit with most of type-checking removed.
#### Code Samples
**Creating a new instance of an object:**
 object *myobj = objectCreate(arguments);
**Destroying/freeing an instance**
 objectDestory(myobj);
It is important to note that:
 * objectCreate takes care of calling the classes constructor and allocating memory for the widget;
 * objectDestroy takes care of calling the objects destructor and freeing the memory associated with the widget;
 * destructors are *always* virtual so the following would still call *object*'s destructor:
 parentObject *myparent = PARENT_OBJECT(myobj);
 parentObjectDestory(myparent);
### Virtual Methods
Virtual methods are implemented using a vtable. Each object instance has its own local vtable. This is in contrast to GObject, where all instances of a class share the same vtable. This allows for replacement of object methods at runtime. It is the job of a classes constructor to init the vtable.
#### Defining A New Virtual Method
For a given method to be virtual three bits of information need to be provided:
 * The methods implementation (this can be seen as being <tt>protected</tt>);
 * an entry in the classes vtable;
 * the methods public accessor.

For example:
 // Multiplies two numbers together returning the result
 int objectMultiplyImp(void *instance, int a, int b)
 {
 	return a / b;
 }
 
 // The classes vtable
 struct _objectVtbl
 {
 	// [...]
 	int	(*multiply)		(void *instance, int a, int b);
 	// [...]
 }
 
 // Publically accessible virtual method
 int objectMultiply(void *self, int a, int b)
 {
 	// Dereference the vtable
 	return OBJECT_GET_CLASS(self).multiply(self, a, b);
 }
