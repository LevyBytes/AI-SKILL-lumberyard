# Flagging Dynamic Slices: Flagging Dynamic Slices

<a id="source-flagging-dynamic-slices"></a> <a id="source-flagging-dynamic-slices-1"></a>

A slice marked dynamic works like any other slice, with the added ability to be instantiated at runtime.

You mark a slice dynamic from the **Asset Browser**.

**To flag a slice as dynamic**
+ Right-click the `.slice` file and pick **Set Dynamic Slice**.

To spawn a UI slice at runtime, put the **UiSpawner** component on a UI element. That makes the system spawn a dynamic slice automatically on activation, and it also exposes a bus to Lua and C++ so the slice can be instantiated on demand.
