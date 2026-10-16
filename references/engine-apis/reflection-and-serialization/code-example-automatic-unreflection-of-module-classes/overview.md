# Code Example: Automatic Unreflection of Module Classes: Code Example: Automatic Unreflection of Module Classes

<a id="source-code-example-automatic-unreflection-of-module-classes"></a> <a id="source-code-example-automatic-unreflection-of-module-classes-1"></a>

Want a module's reflected classes pulled out of the `SerializeContext` on their own as the module unloads? Construct a class that owns its own memory allocator instance, kept apart from the `SerializeContext`.

Hold the reflected `GenericClassInfo` classes' allocations in the module right up to unload by placing the class in a static variable context. A static variable's destructor runs at module unload, so it gets the chance to unreflect each of the module's reflected `GenericClassInfo` classes at that point.

The whole thing is a safeguard against shutdown errors. Picture a gem that's already unloaded but still carries a reflected class: serializing that class through `SerializeContext` could trigger a shutdown error.

**Example DLL Cleanup Class**
In the code that follows, the `PerModuleGenericClassInfo` class keeps tabs, per `SerializeContext` registered with the module (`.dll` file), on that module's own reflections of `GenericClassInfo`.
