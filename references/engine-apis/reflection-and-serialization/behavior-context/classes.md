# Behavior Context: Behavior Context, Edit Context, Reflecting Lumberyard Classes Methods And Ebus Interfaces, Overview, Behavior Context, Classes

<a id="source-behavior-context-edit-context-reflecting-lumberyard-classes-methods-and-ebus-interfaces"></a> <a id="source-overview"></a> <a id="source-behavior-context"></a> <a id="source-behavior-context-1"></a> <a id="source-classes"></a>

The behavior context lets you reflect runtime code so that scripting languages like Lua or scripting environments like Lumberyard's Script Canvas can reach it. What the behavior context supplies is the bindings that call into runtime C++ code.

By way of the behavior context, you can bind the following C++ constructs for scripting:
+ [Classes](classes.md)
+ [Methods](methods.md)
+ [Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-reflection-behavior-context.md#component-entity-system-reflection-behavior-context-properties)
+ [Constants](methods.md)
+ [Enums](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-reflection-behavior-context.md#component-entity-system-reflection-behavior-context-enums)

Beyond the bindings for C++ constructs, the behavior context also supplies bindings for Lumberyard's [EBus](enums.md).
+ [EBus](enums.md)
+ [Event Handlers](event-handlers.md)
+ [Events](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-reflection-behavior-context.md#component-entity-system-reflection-behavior-context-ebus-events)

### Classes

Once a class is bound to the behavior context, it turns into an object a script environment can instantiate. Reflecting a class means handing the reflected type in as a template argument to the class function. You should name the base classes as well, as in the example below:

```
if (BehaviorContext* behaviorContext = azrtti_cast<BehaviorContext*>(reflection))
{
    behaviorcontext->Class<MyClass, TheBaseClass>();
}
```
