# Behavior Context in Depth

<a id="source-behavior-context-in-depth-gameplay-bus-programmer-s-guide-to-entities-and-components"></a> <a id="source-overview"></a> <a id="source-behavior-context-in-depth"></a> <a id="source-behavior-context-in-depth-1"></a> <a id="source-reflection-api"></a> <a id="source-method"></a> <a id="source-property"></a> <a id="source-constant"></a> <a id="source-enum"></a> <a id="source-class"></a>

Starting in Lumberyard 1.8, the *behavior context* takes over from the *script context*. Alongside *serialize context*, *edit context*, and *network context*, the behavior context delivers rich C++ reflection. Its focus is the runtime side of C++ code, letting you work with C++ code and objects as they're being built. Every script binding, Lua included, leans on this reflection. The same reflection drives editing objects in a running state (animating object properties, for example) and reading current properties when components transition between states. You can run several behavior contexts tuned for different jobs, and you can unreflect a behavior context to support reloading. Broadly, the behavior context builds on just a handful of primitives: properties, methods, classes, EBuses, and attributes.

For the C++ API reference covering the behavior context, see the BehaviorContext Class Reference in the Amazon Lumberyard C++ API Reference.

### Reflection API

This section walks through how methods, properties, classes, and the other primitives get used in the Lumberyard reflection API.

### Method

A method reflects a C++ function, either global or belonging to a class. Within its scope (global or class) each method needs a unique name. You can supply default values too, which lets reflected methods be called with fewer arguments; defaults fill in from right to left. You can also attach a debug description to a method, and doing so is strongly encouraged. That debug description gives users context when they work with the reflection, much as `ClassView` does in the Lua editor. The system auto-generates a description listing result and argument types, but adding your own intent and extra detail makes the reflection far more usable — especially once a method carries many attributes.

### Property

Properties reach data and may be global or tied to a class. Each one needs a unique name within its scope. As usual, a property comes with getter and setter methods. Leave out the setter and the property is read only; leave out the getter and it's write only.

For property getters and setters, Lumberyard accepts global functions, member functions, and Lambda functions alike.

Lumberyard hands you macros for wrapping a class value. `BehaviorValueProperty(&value)` builds both the getter and setter, or you can write each one yourself with `BehaviorValueGetter` and `BehaviorValueSetter`. These macros generate Lambda functions for the values. Because a changing object state sometimes calls for more than just storing the value, it's good practice to always write your own getters and setters — you can swap in a different implementation down the line.

### Constant

Constants come through as read-only properties and may be global or scoped to a class. The `BehaviorConstant` behavior context macro writes the Lambda getter for you.

### Enum

Since class enums frequently need casting, Lumberyard currently handles every enum value as an `int`. Enums show up as read-only `int` properties.

### Class

Reflects a C++ class or struct. A name is optional — skip it and the class name from `AzTypeInfo` is used. Whatever the name, it has to be unique for the scope. Because the system relies on `AzRTTI` to assemble the class hierarchy, you can lean on RTTI to reflect base class functionality.
+ **Allocator** - Supply your own allocator/deallocator for the class to override whatever allocation scheme is in place. Leave it out and aznew/delete is used (`AZ_CLASS_ALLOCATOR`).
+ **Constructor** - Lists the class constructors you'd like reflected. Every constructor argument has to be passed as a template argument.
+ **Wrapping/WrappingMember** - Tells the system that this is a wrapper around another class. Handy when you reflect smart pointers and string wrappers.
+ **Userdata** - Hands the system a pointer to your own data, reachable from every callback (such as a custom allocator) you set up for the class.
+ **Method** - Reflects a C++ class function; the first argument is the class pointer. Works just like global methods.
+ **Property** - Reflects class data; the first argument is the class pointer. Works just like global properties.
+ **Enum** - Enums are int read-only properties.
+ **Constant** - Constants are read-only properties.
