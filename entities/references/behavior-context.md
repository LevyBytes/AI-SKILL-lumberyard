# Behavior Context, Edit Context, Reflecting Lumberyard Classes Methods And Ebus Interfaces

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Behavior Context; Edit Context; Reflecting Lumberyard Classes, Methods, and EBus Interfaces.

## Behavior Context

### Behavior Context

The behavior context lets you reflect runtime code so that scripting languages like Lua or scripting environments like Lumberyard's Script Canvas can reach it. What the behavior context supplies is the bindings that call into runtime C++ code.

By way of the behavior context, you can bind the following C++ constructs for scripting:
+ [Classes](#component-entity-system-reflection-behavior-context-classes)
+ [Methods](#component-entity-system-reflection-behavior-context-methods)
+ [Properties](#component-entity-system-reflection-behavior-context-properties)
+ [Constants](#component-entity-system-reflection-behavior-context-constants)
+ [Enums](#component-entity-system-reflection-behavior-context-enums)

Beyond the bindings for C++ constructs, the behavior context also supplies bindings for Lumberyard's [EBus](ebus-intro.md).
+ [EBus](#component-entity-system-reflection-behavior-context-ebus)
+ [Event Handlers](#component-entity-system-reflection-behavior-context-ebus-event-handlers)
+ [Events](#component-entity-system-reflection-behavior-context-ebus-events)

### Classes

Once a class is bound to the behavior context, it turns into an object a script environment can instantiate. Reflecting a class means handing the reflected type in as a template argument to the class function. You should name the base classes as well, as in the example below:

```
if (BehaviorContext* behaviorContext = azrtti_cast<BehaviorContext*>(reflection))
{
    behaviorcontext->Class<MyClass, TheBaseClass>();
}
```

### Attributes

The built-in attributes covered in this section are what you use to decorate a class.

**Category**
The editor uses this to sort the object into a list.
Type: `string`
You can nest categories with the forward slash (`/`) separator, as shown below:

```
Attribute(AZ::Script::Attributes::Category, "Gameplay/Triggers")
```

**ExcludeFrom**
A flag that, if set, keeps this object hidden from particular kinds of exposure. Its main use is for internal objects that scripts are not meant to reach.
Type: `AZ::Script::Attributes::ExcludeFlags`
Possible values: `List`, `Documentation`, `Preview`, `All`
[[See the AWS documentation website for more details]]

**Storage**
Names who owns the memory storage for the reflected object.
Type: `AZ::Script::Attributes::StorageType`
Possible values: `ScriptOwn`, `RuntimeOwn`, `Value`
[[See the AWS documentation website for more details]]

**ConstructibleFromNil**
Says whether the class is constructed by default when nil comes in.
Type: `bool`
Possible values: `true`, `false`

**ClassNameOverride**
Gives a custom script-reflection name that differs from the behavior context name.
Type: `string`

**Ignore**
Says whether the element takes part in script reflection.
Type: `bool`
Possible values: `true`, `false`

**Deprecated**
Flags a reflected class, method, EBus, or property as deprecated.
Type: `bool`
Possible values: `true`, `false`

**ToolTip**
The editor uses this to surface extra information in a tool tip.
Type: `string`

### Class Reflection Examples

Classes reflected for scripting turn into objects you can instance in Lua, as shown below:

```
local myObj = MyClass()
```

Classes may also declare custom constructors for scripting. The constructor below, for instance, switches on a custom constructor that takes an integer:

```
behaviorContext->Class<MyClass>("MyClass")
    ->Constructor<int>()
;
```

That constructor lets the class be instantiated in Lua like this:

```
-- Constructor in Lua
local myClass = MyClass(10)
```

### Methods

Methods can be reflected as free functions or as parts of classes, as the examples below show:

```
// This method is reflected as a free function:
behaviorContext->Method("AZTestAssert", &AZTestAssert);

// This method is reflected as a part of a class:
behaviorContext->Class<MyMath>("MyMath")
    ->Method("Cos", &cosf)
;
```

As in the earlier example, class methods reflected for scripting are reached through the reflected class:

```
-- Method from a class
local math = MyMath()
local result = math:Cos(3.14)

-- Free method
AZTestAssert(ScriptClass ~= nil)
```

A method can declare parameters along with default values for them, as shown below:

```
int globalMethod(int a)
{
    return a + 3;
}
behaviorContext->Method("globalMethod", &globalMethod, BehaviorMakeDefaultValues(555))
```

When you bind a method to the behavior context, you can pass an array of strings holding the method's name and descriptions of its arguments. That comes in handy for supplying friendly names or aiding documentation.

In the example below, a method's arguments carry descriptive strings.

```
// Given this method:
bool BoundsCheckMethodWithDefaultValue(float value, float epsilon, float minBounds, float maxBounds)
{
    (void)epsilon;
    return value >= minBounds && value < maxBounds;
}
// Bind the given method to the behavior context with friendly argument names.
Method("MemberWithDefaultValues", &BehaviorTestClass::BoundsCheckMethodWithDefaultValue,
                                  { {{"value", "Value which will be checked to be within the two bounds arguments"},
                                     {"delta", "The epsilon value", BehaviorMakeDefaultValue(0.1f)},
                                     {"minBound", "The minimum bounds value,", BehaviorMakeDefaultValue(0.0f)},
                                     {"maxBound", "The maximum bounds value", BehaviorMakeDefaultValue(1.0f)}} }
                       );
```

This pays off especially in Lumberyard's Script Canvas, where it helps users grasp what the arguments they need to supply actually mean.

### Properties

A property may be reflected either inside a class or at global scope. Its access mode can be read/write, read only, or write only, and which one you get depends on whether you supply a setter alone, a getter alone, or both together for that property.

The table below lists helper macros that ease the job of declaring a property's getter, setter, or both.

****

| Operation | Helper | Macro Code |
| --- | --- | --- |
| Setter | BehaviorValueSetter | ->Property("boolean", nullptr, BehaviorValueSetter(&TestBehaviorContextProperties::m_booleanProp)) |
| Getter | BehaviorValueGetter | ->Property("boolean", BehaviorValueGetter(&TestBehaviorContextProperties::m_booleanProp), nullptr) |
| Both | BehaviorValueProperty | ->Property("isStatic", BehaviorValueProperty(&AZ::TransformConfig::m_isStatic)) |

### Constants

Constants can be reflected into the behavior context. By their very nature constants are read-only. In the examples below, two constants are reflected into the behavior context:

```
behaviorContext->Constant("SystemEntityId", BehaviorConstant(SystemEntityId));
behaviorContext->Constant("PI", BehaviorConstant(3.14f));
```

### Enums

Enums land in the behavior context globally. That is why handing them unique names matters.

The example below reflects the enum `GE_VALUE1` along with two of its possible values globally into the behavior context.

```
behaviorContext->Enum<(int)GE_VALUE1>("GE_VALUE1");
behaviorContext->Enum<(int)GlobalClassEnum::Value1>("Value1");
behaviorContext->Enum<(int)GlobalClassEnum::Value2>("Value2");
```

### EBus

Binding an EBus to the behavior context is what makes scripting modular and event-driven. The two principal reasons to reflect EBuses into the behavior context are event handlers and events.

Since EBuses are so configurable, which features open up hinges on how a given EBus was set up. For more information, see the [Working with the Event Bus (EBus) system](ebus-intro.md).

### Event Handlers

Reflecting event handlers lets events be implemented straight from script.

**To implement an event handler**

1. Reflect an event handler for the EBus below:

```
   class TestBusMessages
       : public AZ::EBusTraits
   {
   public:
       virtual void    SetSum1(int) = 0;
       virtual int     GetSum1(int) = 0;
   };
   using TestBus = AZ::EBus<TestBusMessages>;
   ```

1. Write the event handler bindings, as in the example below:

```
   class TestBusHandler
       : public TestBus::Handler
       , public AZ::BehaviorEBusHandler
   {
   public:
       AZ_EBUS_BEHAVIOR_BINDER(TestBusHandler, "{CD26E702-6F40-4FF9-816D-4DCB652D97DF}", AZ::SystemAllocator,
               SetSum1,
               GetSum1);
           void SetSum1(int d1) override
           {
               Call(FN_SetSum1, d1);
           }
           int GetSum1(int d1) override
           {
               int result = 0;
               CallResult(result, FN_GetSum1, d1);
               return result;
           }
       };
   ```

It is this handler that ties a C++ EBus interface to a scripting language such as Lua.

1. Let the behavior context reflection know the event handler is available, as in the example below.

```
   behaviorContext.EBus<TestBus>("TestBus")->
       Handler<TestBusHandler>()->
       Event("SetSum1", &TestBus::Events::SetSum1)->
       Event("GetSum1", &TestBus::Events::GetSum1)->
   ;
   ```

1. Optionally supply the implementation for the EBus handler, as in the example below.

```
   MyBusHandlerMetaTable1 = {
       SetSum1 = function(self, _1)
           -- custom handler code can go here!
           TestAssert(_1 == 1)
       end,
       GetSum1 = function(self, _1)
           -- custom handler code can go here!
           return _1
       end,
   }
   handler = TestBus.Connect(MyBusHandlerMetaTable1)
   ```

### Events

Through an ID, events give you a way to broadcast or send an event straight to any object hooked onto the EBus.

By reflecting events to an EBus, you gain the ability to broadcast or send them from script, as the examples below show.

```
behaviorContext.EBus<TestBus>("TestBus")->
    Handler<TestBusHandler>()->
    Event("SetSum1", &TestBus::Events::SetSum1)->
    Event("GetSum1", &TestBus::Events::GetSum1)->
;

-- Lua:
local result = TestBus.Broadcast.GetSum1(1)
```

For information on addressing EBuses, see [Working with the Event Bus (EBus) system](ebus-intro.md).

For more information about the behavior context, see [Behavior Context in Depth](component-entity-system-behavior-context-in-depth.md).

## Edit Context

### Edit Context

Lumberyard's edit context is a utility context built on top of the [Serialization Context](component-entity-system-reflection-serialization-context.md). With it you can surface parameters of serialized data for editing inside Lumberyard Editor. The edit context, though, is an abstract container for edit data. As such, it ties itself to no particular editor. Any editor is free to query what the edit context holds and supply its own visualization and editing controls.

An `EditContext` definition is shown in the code below:

```
AZ::EditContext* editContext = serializeContext->GetEditContext();
if (editContext)
{
    editContext->Class<MyEditStruct>("MyEditStruct", "My edit struct class used for ...")
    ;
}
```

What an `EditContext` is made of is `ClassElements` and `DataElements`.
+ `ClassElements` – Set attributes for the class that was reflected through `SerializeContext::Class`. You can lean on this to bundle common elements together.
+ `DataElements` – Set the display, behavior, and visualization for the fields that were serialized through `SerializeContext::Field`.

### Attributes

The `EditContext` is what you use to hang arbitrary attributes onto class and data elements.

Attributes are template based. Because of that, they can be of any type at all, functions included, as the example below shows.

```
editContext->Class<EditorLightComponent>(
	"Light", "Attach lighting to an entity.")
	->ClassElement(AZ::Edit::ClassElements::EditorData, "")
		->Attribute(AZ::Edit::Attributes::AutoExpand, true)
		->Attribute(AZ::Edit::Attributes::NameLabelOverride, &EditorLightComponent::GetLightTypeText)
	->DataElement(AZ::Edit::UIHandlers::Default, &EditorLightComponent::m_configuration, "Settings", "Light configuration")
		->Attribute(AZ::Edit::Attributes::Visibility, AZ_CRC("PropertyVisibility_ShowChildrenOnly", 0xef428f20))

->ClassElement(AZ::Edit::ClassElements::Group, "Cubemap generation")
	    ->Attribute(AZ::Edit::Attributes::Visibility, &EditorLightComponent::IsProbe)
    	->Attribute(AZ::Edit::Attributes::AutoExpand, true)
```

As a convenience, Lumberyard keeps a library of commonly used and implemented attributes in the file `dev\Code\Framework\AzCore\AzCore\Serialization\EditContextConstants.inl`.

## Reflecting Lumberyard Classes, Methods, and EBus Interfaces

### Reflecting Lumberyard Classes, Methods, and EBus Interfaces

Lumberyard's reflection system is how you expose runtime code for C++-based objects, for Lumberyard Editor, and for scripting.

For those ends, Lumberyard offers the following reflection contexts:
+ [Serialization Context](component-entity-system-reflection-serialization-context.md) – Delivers persistence for C++ based objects through reflection for serialization.
+ [Edit Context](component-entity-system-reflection-edit-context.md) – Builds on the serialization context so that Lumberyard Editor can manipulate the data.
+ [Behavior Context](component-entity-system-reflection-behavior-context.md) – Delivers reflection for Lumberyard's [Script Canvas](script-canvas-intro.md) and for scripting languages such as Lua.

Every one of these reflection systems is built on a C++ [builder design pattern].

## See also

- [Serialization Context](serialization-context.md)
