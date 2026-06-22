# Behavior Context In Depth, Gameplay Bus, Programmer S Guide To Entities And Components

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Behavior Context in Depth; Gameplay Bus; Programmer's Guide to Entities and Components.

## Behavior Context in Depth

### Behavior Context in Depth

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

#### Nested Classes

Binding a nested class to the behavior context has to happen from inside a function on the nested class itself. C++'s rules about reaching nested class members from outside scopes make this necessary.

The counterexample below is a badly formed nested class. This code doesn't work.

```
//Bad nested class
class Outer
{
public:
    AZ_TYPE_INFO(Outer, "...");
    static void Reflect(AZ::ReflectContext* context);
    class Inner
    {
    public:
        AZ_TYPE_INFO(Inner, "...");

int m_member = 0;
    };
};

void Outer::Reflect(AZ::ReflectContext* context)
{
    if (AZ::BehaviorContext* behavior = azrtti_cast<AZ::BehaviorContext*>(context))
    {
        behavior->Class<Inner>("OuterInner")
            ->Property("member", BehaviorValueProperty(&Inner::m_member))
            ;
    }
}
```

The code below shows a properly formed nested class.

```
//Good nested class
class Outer
{
public:
    AZ_TYPE_INFO(Outer, "...");
    static void Reflect(AZ::ReflectContext* context);

class Inner
    {
    public:
        AZ_TYPE_INFO(Inner, "...");
        static void Reflect(AZ::ReflectContext* context);

int m_member = 0;
    };
};

void Outer::Reflect(AZ::ReflectContext* context)
{
    Inner::Reflect(context);
}

void Outer::Inner::Reflect(AZ::ReflectContext* context)
{
    if (AZ::BehaviorContext* behavior = azrtti_cast<AZ::BehaviorContext*>(context))
    {
        behavior->Class<Inner>("OuterInner")
            ->Property("member", BehaviorValueProperty(&Inner::m_member))
            ;
    }
}
```

### EBus

`EBus` reflects Lumberyard event bus messages. Which of `Broadcast`, `Event` (with ID), and `Queuing` get reflected depends on how your EBus is configured. Queuing is a generic function that runs once the bus messages are consumed.
+ **Event** - Reflects an EBus event. According to your EBus configuration, Lumberyard auto-reflects `Broadcast`, `Event`, `QueueBroadCast`, and `QueueEvent.`
+ **Handler** - Reflects a class you have to write so that messages flow from the EBus into behavior context methods. You build a class that watches the chosen EBus and relays its messages to the behavior context. This is required because the behavior context can't promise a handler exists for every message. If a message expects a result, hand it a default result for the case where the behavior context user doesn't handle it. Bear in mind the system spins up as many of these handlers as the behavior context calls for, and the handlers may run on different threads, so steer clear of static storage for values that change. The clearest way to grasp this is to study the example that follows.

### Example

The code sample below puts the Lumberyard reflection API to use.

```
// Global Property
behaviorContext.Property("globalProperty",&GlobalPropertyGetter, &GlobalPropertySetter); // Property with getter and setter function
behaviorContext.Property("globalProperty",[]() { return g_globalValue; }, [](int value) { g_globalValue = value;}); // Property with Lambda functions.
behaviorContext.Property("globalProperty", BehaviorValueProperty(&g_globalValue)); // Property from a value with helper macro. The macro implements the code above.
behaviorContext.Property("globalReadOnlyProperty", &GlobalPropertyGetter, nullptr); // Read only property with a getter function.
behaviorContext.Property("globalReadOnlyProperty", []() { return g_globalValue; }, nullptr); // Read only property with a Lambda function.
behaviorContext.Property("globalReadOnlyProperty", BehaviorValueGetter(&g_globalValue), nullptr); // Read only property with a value and a helper macro.
// Write only is the same as ReadOnly, but with the setter enabled and the getter set to nullptr. These properties are rare.

// Global Methods
behaviorContext.Method("GlobalMethod",&GlobalMethod);

// Global Constants and Enums (implemented using properties). The functions are provided for clarity.
behaviorContext.Constant("PI", []() { return 3.14f; });
behaviorContext.Constant("PI", BehaviorConstant(3.14f));
behaviorContext.Enum<EnumIntValue>("EnumIntValue");

// Class - When you declare a class, if you want to reflect base class functionality, just use RTTI.
behaviorContext.Class<MyClass>() // The name of the class comes from AzTypeInfo. In this case the name is "MyClass".
                                 // AzType information is a requirement for all classes used with reflection in
                                 // Lumberyard (including serialization and networking)
    ->Constructor<int>() // Optional additional constructors. You can have as many as needed.
    ->Constant("epsilon",BehaviorConstant(0.001f)) // Class constant. All features from the global versions apply.
    ->Enum<MyClass::ENUM_VALUE>("ENUM_VALUE") // Class enum. All features from the global versions apply.
    ->Method("Method",&MyClass::Method)    // Class method. All features from the global versions apply.
    ->Property("data", &MyClass::GetData(), &MyClass::SetData) // Class features. All features from the global versions apply.
    ;

// EBus
class MyEBusBehaviorHandler : public MyEBus::Handler, public AZ::BehaviorEBusHandler
{
public:
    AZ_EBUS_BEHAVIOR_BINDER(MyEBusBehaviorHandler ,"{19F5C8C8-4260-46B1-B624-997CD3F10CBD}", AZ::SystemAlloctor, // Name, TypeId and default allocator.
                                OnEvent); // List of event names to handle and support for BehaviorContext.

void OnEvent(int a) override // This is an event listener like other EBus listeners.
    {
        Call(FN_OnEvent,a); // Forward the event to a behavior listener if there is one. FN_***EventName*** events are declared by the AZ_EBUS_BEHAVIOR_BINDER macro.
    }
};

behaviorClass.EBus<MyEBus>("MyEBus") // EBuses are not required to have TypeInfo, so you must always provide a name.
    ->Handler<MyEBusBehaviorHandler >() // Allow systems that use behavior context to create handlers for this EBus every time
                                           // they must listen for events. If you reflect a bus without a handler, behavior context users can only send events.
    ->Event("OnEvent",&MyEBus::Events::OnEvent) // Allow behavior context system to send an "OnEvent" event. The code automatically generates
                                                   // Broadcast, Event, QueueBroadcast, QueueEvent, and QueueFunctions if the EBus configuration
                                                   // supports them. You don't have to provide events; you can provide only a handler if
                                                   // you don't have behavior context systems to send events.
    ;

// Properties, methods, classes and ebuses can have attributes. An attribute is a combination of a Crc32 ID and a value. The value
// can be a constant, a variable address, a global function, a class member function, or a class member variable address.
behaviorClass.Method("GlobalMethod",&GlobalMethod)
    ->Attribute("ValueAttr",10)        // Value attribute.
    ->Attribute("MethodAttr", &SomeOtherGlobalMethod)
    ;
// You add the same attributes to a property...
behaviorClass.Property("GlobalProperty", BehaviorValueProperty(&g_globalValue)
    ->Attribute("MyAttr",20)
    ;

// or to a class or class method or property.
behaviorClass.Class<MyClass>()
    ->Attribute("ClassAttr",100)
    ->Attribute("CalssAttr1",&MyClass::SomeMethod)
    ->Method("Method",&MyClass::Method)
        ->Attribute("MethodAttr",100)
    ->Property("data", BehaviorValueProperty(&MyClass::m_data))
        ->Attribute("PropertyAttr",500)
    ;
```

## Gameplay Bus

### Gameplay Bus

This topic covers tools and features that are legacy. To keep using legacy tools in Lumberyard Editor, turn off the CryEntity Removal gem through the Project Configurator or from the command line. For more on legacy features, see the Lumberyard Legacy Reference.

The gameplay bus signals gameplay systems whenever an event happens. You can use it to pass contextual messages, in a generic and extensible way, among the visual scripting, scripting, and code portions of your game.

What the gameplay bus carries is an `AZStd::any` — a class that, through type erasure, can hold any C++ reflected type or any Lua primitive other than tables (string, number, Boolean, and so on). It builds in type-safety checks so it gives back the same type it was handed. From Lua, you can examine the type provided it's been exposed to the behavior context, using the `typeid()` function, which sits on top of the `AZ_RTTI` system.

**Example**

```
function MyComponent:OnEventBegin(param)
    if typeid(param) == typeid(Uuid) then
        -- param is a Uuid
    elseif typeid(param) == typeid(Vector3) then
        -- param is a Vector3
    end
end
```

### GameplayNotificationId

The gameplay bus uses `GameplayNotificationId` as its ID type. The syntax goes like this.

```
GameplayNotificationId(const AZ::EntityId& entityChannel, AZ::Crc32 actionNameCrc, const AZ::Uuid& payloadType)
```

Feed this function the `entityChannel`, `actionNameCrc`, and `payloadType` parameters and it builds a unique ID you can use to talk to the bus.

### entityChannel

As you author events, pick an entity channel ID that fits your game's context. Every component already knows about the two entity IDs below, either of which works as a channel, and neither needs an entity reference.

1. The component's own entity ID, fetched with `GetEntityId().`

1. The default `AZ::EntityId()`.

For talking straight to one specific entity, use `GetEntityId()`. For talking indirectly to a broad audience, use `AZ::EntityId()`.

### actionNameCrc

When building the ID, you can hand over `actionNameCrc` either as a string or as the `AZ::Crc32` of that string. It should name the event so that the event data has context.

### payloadType

The `payloadType` parameter names the type being sent or received. As of Lumberyard version 1.12 it's mandatory.

### GameplayNotifications

The `GameplayNotifications` class holds the gameplay bus type traits. It sets `GameplayNotificationId` as the bus ID and defines these events.

```
void OnEventBegin(const AZStd::any& value)
```

```
void OnEventUpdate(const AZStd::any& value)
```

```
void OnEventEnd(cosnt AZStd::any& value)
```

### Script Examples

The Lua snippets here demonstrate driving `GameplayNotificationBus` to govern what happens as an entity steps into and back out of lava.

1. The snippet below writes the `OnActivate` function for when the entity enters lava.

```
local InLavaBehavior ={
    Properties =
    {
    },
}

function InLavaBehavior:OnActivate()
    local gameplayId = GameplayNotificationId(self.entityId, "InLava")
    self.gameplayBus = GameplayNotificationBus.CreateHandler(self, inputBusId)
end
```

2. The snippet below writes the `OnEventBegin` function to kick off an animation tied to the event.

```
function InLavaBehavior:OnEventBegin(floatValue)
    local animInfo = AnimatedLayer("LavaHotFootDance", 0, true, 1.0, 0.0);
    SimpleAnimationComponentRequestBus.Event.StartAnimation(self.entityId, animInfo)

-- tell the HUD to transition the screen effect to "In Lava"
    local gameplayId = GameplayNotificationId(EntityId(), "TransitionScreenEffect")
    GameplayNotificationBus.Event.OnEventBegin(gameplayId, "In Lava")
end
```

3. The snippet below writes the `OnEventUpdating` function to keep a health component posted on the entity's state.

```
function InLavaBehavior:OnEventUpdating(floatValue)
    -- alert the health component (this gameplay component is an example only) that we are taking damage, it can handle any death transitions
    HealthComponentBus.Event.TakeDamage(self.entityId, floatValue)
end
```

4. The snippet below writes the `OnEventEnd` function to stop the animation and put things back to normal.

```
function InLavaBehavior:OnEventEnd(floatValue)
    local animInfo = AnimatedLayer("Idle", 0, true, 1.0, 0.0);
    SimpleAnimationComponentRequestBus.Event.StartAnimation(self.entityId, animInfo)

-- tell the HUD to transition the screen effect to "Normal"
    local gameplayId = GameplayNotificationId(EntityId(), "TransitionScreenEffect")
    GameplayNotificationBus.Event.OnEventBegin(gameplayId, "Normal")
end
```

5. The snippet below writes the `OnDeactivate` function to drop off the gameplay bus.

```
function InLavaBehavior:OnDeactivate()
    self.gameplayBus:Disconnect()
end

return InLavaBehavior
```

## Programmer's Guide to Entities and Components

### Programmer's Guide to Entities and Components

For engine and game programmers alike, this guide lays out examples and best practices for authoring and reflecting your own C++ Lumberyard components.

To learn how the component entity system works inside Lumberyard Editor, see [Working with component entities](component-intro.md).

For C++ API reference documentation on the component entity system, see the [Amazon Lumberyard C++ API Reference].

For both game objects and systems, Lumberyard leans on a lightweight entity/component design known as the component entity system. A Lumberyard entity amounts to nothing more than an ID plus a bag of components. On their own they carry no behavior. The model Lumberyard uses is fine-grained: each component is meant to deliver one independent piece of functionality, and a game object is meant to be assembled from one or more entities with a host of components hung on each. To talk to one another, Lumberyard components use a messaging system called EBuses. Rather than have a component hold references to other entities or their components, Lumberyard wants you to go through EBuses.

The lifecycle of a Lumberyard component is simple. Activating an entity calls `Activate()` on every one of its components. Deactivating the entity calls `Deactivate()` on every one of them. Inside `Activate()` a component readies itself, hooks into EBuses, and either allocates resources or asks for assets. Inside `Deactivate()` a component ought to free every resource and unhook from every EBus. After deactivation a component should be fully idle, sitting in roughly the same state it held right after `Init()` ran. `Init()` fires only once and gives a component the chance to set up its internal state.

**Note**
Across its lifetime a component may be activated and deactivated repeatedly before it is finally destroyed. It might, for instance, be deactivated briefly while it is streamed out.

Whatever API operations a component has left should come from the EBus it implements.

Components are allowed to depend on services. Such services tend to map one-to-one onto EBuses. Once a component states that it depends on (requires) a service, any entity carrying that component must also carry a component supplying the required services.

Activation always proceeds in dependency order. Because of that, a component can safely assume that the services it requires are in place by the time it activates.

An entity is never permitted to sit in a state where one of its component dependencies is absent, not even while authoring. Within Lumberyard's editing tools, that translates to pulling any component whose dependencies are missing off the entity and parking it in a temporary list. Once all of the component's dependencies are present again, the component is put back on the entity.

**Topics**
+ [Creating a Component](component-entity-system-create-component.md)
+ [Registering Your Component](component-entity-system-pg-registering-your-component.md)
+ [Reflecting a Component for Serialization and Editing](component-entity-system-reflect-component.md)
+ [Defining and Using Component Services](component-entity-system-pg-defining-using-component-services.md)
+ [Editor Components](component-entity-system-pg-editor-components.md)
+ [Creating System Components](component-entity-system-pg-creating-system-components.md)
+ [Programmer's Guide to Component Mode](working-with-component-mode-programmatically.md)
+ [Components and EBuses](component-entity-system-pg-components-and-ebuses.md)
+ [Tick Bus and Components](component-entity-system-pg-tick-bus.md)
+ [Exposing Custom Components to Track View for Animation](component-entity-system-track-view.md)
+ [Components and EBuses: Best Practices](component-entity-system-pg-components-ebuses-best-practices.md)
