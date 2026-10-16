# Reflecting Lumberyard Classes, Methods, and EBus Interfaces: Reflecting Lumberyard Classes, Methods, and EBus Interfaces

<a id="source-reflecting-lumberyard-classes-methods-and-ebus-interfaces"></a> <a id="source-reflecting-lumberyard-classes-methods-and-ebus-interfaces-1"></a>

Lumberyard's reflection system is how you expose runtime code for C++-based objects, for Lumberyard Editor, and for scripting.

For those ends, Lumberyard offers the following reflection contexts:
+ [Serialization Context](serialization-context/fields.md) – Delivers persistence for C++ based objects through reflection for serialization.
+ [Edit Context](edit-context.md) – Builds on the serialization context so that Lumberyard Editor can manipulate the data.
+ [Behavior Context](behavior-context/classes.md) – Delivers reflection for Lumberyard's [Script Canvas](../../scripting/script-canvas/script-canvas.md) and for scripting languages such as Lua.

Every one of these reflection systems is built on a C++ [builder design pattern].
