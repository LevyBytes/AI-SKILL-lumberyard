# Az Interface, Text To Speech Cloud Gem Using Amazon Polly, Audio Area Environment, Audio Environment ...

> Lumberyard Audio (Wwise, ATL) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: AZ::Interface; Text to Speech Cloud Gem \(Using Amazon Polly\); Audio Area Environment; Audio Environment; Audio Listener; Audio Preload; Audio Proxy; Audio Rtpc; Audio Switch.

## AZ::Interface

### AZ::Interface<T>

Use the `AZ::Interface<T>` template class to stand up global or application-lifetime message request buses serving systems of `type T`. This template class exists to provide access to registered singletons across module boundaries. Here, a singleton means an instance of a type that inherits `AZ::Interface::Registrar`. Once that singleton instance is registered, code implemented on the instance lets you reach the environment variables. You can also make edits to the environment variables that the rest of your game's components can see.

The common case for `AZ::Interface` is calling, from one component, into the methods of a core system — the renderer or the console, for example.

A system here means an instance of a class that takes in the `Registrar` method from `AZ::Interface`. Whatever you register with `AZ::Interface` is designed to take the place of those global or application-lifetime request buses that today are built on EBus. Several benefits flow from this newer system, among them vastly better performance plus compatibility with the standard IDE code autocomplete features.

**Note**
*Systems*, the way the word is meant here, are core parts of the Lumberyard game engine. Examples run from the renderer and the console to the audio system, the input system, and the AI pathfinding system. With `AZ::Interface`, reaching these systems happens through this simplified syntax:
 `AZ::Interface<{system-interface-here}>->Get()->PerformCommand`
For example, `AZ::Interface<IAudio>->Get()->PlaySound();`
That very syntax also powers cross-system behaviors for console functors (cfuncs) you've declared with [AZ::Console](az-console.md).

Stacked against a single-handler EBus, `AZ::Interface<T>` delivers several worthwhile gains, among them:
+ Better performance. Getting to the singleton amounts to a virtual function call the compiler can often even de-virtualize, in place of a lock / list iterate / function dispatch that terminates in a virtual call.
+ Improved debuggability. Under the hood `AZ::Interface` is little more than an `AZ::Environment` variable wrapper that makes extensible singletons within the Lumberyard engine possible.
+ It plays nicely with the code-autocomplete feature in both Visual Studio 2017 and Visual Studio 2019.

Defined as the C++ template `template <T>`, `AZ::Interface` resides in this header: `%INSTALL-ROOT%dev\Code\Framework\AzCore\AzCore\Interface\Interface.h`

**Using AZ::Interface**
Registering a singleton thread for a given system with `AZ::Interface` runs as follows
+ For registration, grab a raw interface pointer aimed at a `type T` class instance. Assume the registered system sticks around longer than any references you've cached.
+ At initialization time, register the system with the interface by calling `Register()` on the reference to it.
+ Wait. On a successful registration, an `AZ::Environment` (which holds your game's environment variables) is successfully attached and stands ready to receive messages updating the environment variables.

Tearing a system back out is done by invoking `Unregister()` against `AZ::Interface`.

`AZ::Interface` defines the following static methods:
+ `static void Register(T* type)` — Registers an instance of `type T` to `AZ::Interface`.
+ `static void Unregister(T* type)` — Deregisters an instance of `type T` from `AZ::Interface`.
+ `static T* Get() `— Gets a reference to an instance of `type T` that is registered with `AZ::Interface`.

There's also a helper class, `Registrar`, that hooks registration into the `AZ::Interface` class constructor and deregistration into its destructor.

```
/**
         * A helper utility RAII mixin class that will register / unregister within the constructor / destructor, respectively.
         *
         * Example Usage:
         * @code{.cpp}
         *      class System
         *          : public Interface<ISystem>::Registrar
         *      {
         *      };
         * @endcode
         */
        class Registrar
            : public T
        {
        public:
            Registrar();
            virtual ~Registrar();
        };
```

For the most part, you use `Registrar` rather than implementing registration directly.

Below, `AZ::Interface::Registrar` is used to register a system on which just one method, `DoSomething()`, has been defined.

```
class ISystem
{
    public:
        virtual ~ISystem();
        virtual void DoSomething() = 0;
};

class System
    : public AZ::Interface<ISystem>::Registrar
{
    public:
        void DoSomething() override;
};

// In client code.

// Check that the pointer is valid before use.
if (ISystem* system = AZ::Interface<ISystem>::Get())
{
    system->DoSomething();
}
```

**Important**
The restrictions on `AZ::Interface` resemble those of a single-handler EBus:
Use `AZ::Interface` only on long-lived instances, such as ones with global variables that persist across a module or application's lifetime.
Because `AZ::Interface` leans on `AZ::Environment` variables across DLL boundaries, you can register/unregister only after the `AZ::Environment` instance attaches following a successful registration.
`AZ::Interface` cooperates with EBus, so easing EBus code over is possible: just provide an `AZ::Interface<T>` handler that covers an identical request set.
***Thread safety is your responsibility***. Threads are not made safe simply by using `AZ::Interface<T>`.

**Vs. AZ::Event**
Where `AZ::Event` serves as a publish/subscribe (pub/sub) event handler — handy for picking up notifications from another component on your thread — `AZ::Interface` instead fills the singleton role, the pick when you need to call into a core system's methods, the renderer or the console being typical.

### Converting from an EBus implementation

Here's an example of moving a global request bus over to `AZ::Interface<T>`.

**Example Original original EBus baseline**

```
// Bus interface
class EBusRequests
    : public AZ::EBusTraits
{
public:
    using MutexType = NullMutex;
    static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Single;
    static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::Single;
    virtual void Request(int value) = 0;
};
using EBusEventExampleBus = AZ::EBus<EBusEventExample>;

// Bus implementation
class EBusEventExampleImpl
    : public EBusPerfBaselineBus::Handler
{
public:
    EBusEventExampleImpl() { EBusEventExampleBus::Handler::BusConnect(); }
    ~EBusEventExampleImpl() { EBusEventExampleBus::Handler::BusDisconnect(); }
    void Request(int value) override;
};

// Invoke a request
EBusRequestsBus::Broadcast(&EBusRequests::Request, 1);
```

**Example EBus implementation converted to use AZ::Interface**
Switching away from wholesale EBus toward a global request bus that runs atop `AZ::Interface` while keeping Script Canvas interoperability calls for a few edits:
+ Author your pure virtual interface containing no EBus code whatsoever.
+ Introduce an EBus wrapper deriving from `AZ::EBusTraits`, then declare the EBus this way: `AZ::EBus<{your-interface-class-name}, {your-ebus-wrapper-name}>.`
+ Construct your implementation of the interface, derive it from your EBus wrapper handler, and after that do the following:
  + Within your class constructor, call both `Register()` and `BusConnect()`.
  + Within your class destructor, call both `Unregister()` and `BusDisconnect()`.

```
// Our pure-virtual interface only
class IRequests
{
public:
    virtual void Request(int value) = 0;
};

// EBus stuff
class EBusStuff
    : public AZ::EBusTraits
{
public:
    using MutexType = NullMutex;
    static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Single;
    static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::Single;
};
using EBusStuffBus = AZ::EBus<IRequests, EBusStuff>; // Note we specify the pure virtual interface first, and then the EBus stuff after

// Implementation, inherit from the pure-virtual interface
class RequestsImpl
    : public EBusStuffBus::Handler // Note we inherit from the bus handler
{
public:
    AZ_RTTI(RequestsImpl, "{some guid}", IRequests); // AZ type info is required

RequestsImpl()
    {
        AZ::Interface<IRequests>::Register(this);
        EBusStuffBus::Handler::BusConnect();
    }

~RequestsImpl()
    {
        EBusStuffBus::Handler::BusDisconnect();
        AZ::Interface<IRequests>::Unregister(this);
    }

void Request(int value) override;
};

// Invoke a request
AZ::Interface<IRequests>::Get()->Request(1);
```

**Example**
When interoperation with Script Canvas isn't a requirement for you, you can skip EBus entirely, as this example shows.

```
// Our pure-virtual interface only
class IRequests
{
public:
    virtual void Request(int value) = 0;
};

// Implementation
class RequestsImpl
    : public IRequests
{
public:
    AZ_RTTI(RequestsImpl, "{some guid}", IRequests); // AZ type info is required

RequestsImpl()
    {
        AZ::Interface<IRequests>::Register(this);
    }

~RequestsImpl()
    {
        AZ::Interface<IRequests>::Unregister(this);
    }

void Request(int value) override;
};

// Invoke a request
AZ::Interface<IRequests>::Get()->Request(1);
```

## Unit testing

The `AZ::Interface` system arrives with a batch of unit tests that confirm it behaves correctly.

To drive the unit tests, supply this set of command-line arguments to the `AzTestRunner`:

%INSTALL-ROOT%\dev\Bin64vc141.Test\AzCoreTests.dll AzRunUnitTests --pause-on-completion --gtest_break_on_failure --gtest_filter=InterfaceTest*

You should see unit testing output like this:

```
[==========] Running 6 tests from 1 test case.
[----------] Global test environment set-up.
[----------] 6 tests from InterfaceTest
[ RUN      ] InterfaceTest.EmptyInterfaceTest
[       OK ] InterfaceTest.EmptyInterfaceTest (2 ms)
[ RUN      ] InterfaceTest.EmptyAfterDisconnectTest
[       OK ] InterfaceTest.EmptyAfterDisconnectTest (0 ms)
[ RUN      ] InterfaceTest.ValidInterfaceTest
[       OK ] InterfaceTest.ValidInterfaceTest (0 ms)
[ RUN      ] InterfaceTest.RegistrarTest
[       OK ] InterfaceTest.RegistrarTest (0 ms)
[ RUN      ] InterfaceTest.RegisterTwiceAssertTest
[       OK ] InterfaceTest.RegisterTwiceAssertTest (1 ms)
[ RUN      ] InterfaceTest.RegisterMismatchTest
[       OK ] InterfaceTest.RegisterMismatchTest (0 ms)
[----------] 6 tests from InterfaceTest (4 ms total)
BM_EventPerf_EBusIncrementLambda      24516 ns      24554 ns      28000
```

## Text to Speech Cloud Gem \(Using Amazon Polly\)

### Text to Speech Cloud Gem (Using Amazon Polly)

****

| --- |
|  This cloud Gem is deprecated and no longer supported. Part of its functionality is broken because it relies on the Cloud Gem Portal, which Lumberyard 1.28 removed. Documentation for this Gem from earlier Lumberyard releases lives in the [Documentation Archive].  |

With the Text-to-Speech (TTS) Cloud Gem you can enrich gameplay and workflows using synthesized speech. The Cloud Canvas Text-to-Speech (TTS) Cloud Gem runs on [Amazon Polly], a text-to-speech service that converts text into lifelike speech. Polly supplies dozens of lifelike voices spanning many languages. It also derives lip synchronization from whatever text you supply. The audio it generates, along with [speech mark] files, can be imported into your dialogue system. As things stand, the Text-to-Speech Gem can play back PCM ([pulse-code modulation]) files.

There are two ways to put the text-to-speech service to work:
+ Bundle prepared speech content with your game so clients have it on hand right away.
+ Have your clients call the Amazon Polly service to generate speech from text while the game runs.

With the first option, you author up front the voices and dialogue your players will need and keep them on the client. That spares the client from reaching back to the backend to produce and pull down lines you already know it requires. The cost of doing so is that the client has to hold those files locally.

## Audio Area Environment

### Audio Area Environment

The **Audio Area Environment** component lets you layer environment effects onto sounds that an entity sets off. It also requires that you add a shape component alongside it.

### Audio Area Environment Properties

The **Audio Area Environment** component has the following properties:

**Broad-phase Trigger Area**
Point this property at an entity that carries a trigger area and a shape. That trigger area handles broad-phase checks. The **Audio Area Environment** component watches every entity that crosses into the trigger area.
Default: None

**Environment name**
The [Audio Translation Layer (ATL)](audio-default-controls.md) environment to apply to entities within the area, by name.
Default: None

**Environment fade distance**
The band around a shape within which the environment amounts taper according to how far an entity sits from the shape. Only positive, non-zero values count.
Default: 1.0

### Using the Audio Area Environment Component

Getting the **Audio Area Environment** component going takes two entities. The second one links back to the **Audio Area Environment** component on the first and serves as a broad-phase trigger area. Once they're set up right, any entity that crosses near or through the first entity's inner shape gets an environment amount applied to whatever sounds it triggers.

**To set up the Audio Area Environment component**

1. In Lumberyard Editor, right-click your level's viewport and click **Create new component entity**.

1. Click **Tools**, **Entity Inspector**. Confirm that your new component entity is selected in the viewport.

1. In the **Entity Inspector**, click **Add Component**, **Shape**, then pick one of the shape options.

1. Click **Add Component**, **Audio**, **Audio Area Environment**.

1. Run through steps 1 – 4 again to add a second entity carrying a **Shape** (any) component and a **Trigger Area** component (found under **Scripting**).

1. Position and size the two entities so that these conditions hold:
   + The second entity's shape fully surrounds the first entity's shape.
   + The second entity's shape exceeds the first entity's shape by at least the **Environment fade distance** value. That margin lets the **Audio Area Environment** component gauge an entity's distance from the inner shape once the entity enters the outer trigger area.

1. (Optional) In the **Entity Inspector**, on the **Trigger Area** component, use the **Tag Filters** to exclude any entities that the **Audio Area Environment** component should leave alone.

## Audio Environment

### Audio Environment

The **Audio Environment** component opens up the [Audio Translation Layer (ATL)](audio-default-controls.md) environment features. Environments serve to apply environmental effects such as reverb or echo.

### Audio Environment Properties

The **Audio Environment** component has the following property:

**Default Environment**
Type the name of the audio environment to fall back on by default when setting amounts.

### EBus Request Bus Interface

Use the following request functions with the EBus interface to communicate with other components of your game.

For more information about using the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### SetAmount

Applies the given environmental **'send'** amount to the default environment, when one is set.

**Parameters**
`amount` – Float value of the amount to set

**Return**
None

**Scriptable**
Yes

### SetEnvironmentAmount

Applies the given environmental **'send'** amount to whichever environment you name.

**Parameters**
`environmentName` – Name of ATL Environment to set an amount on
`amount` – Float value of the amount to set

**Return**
None

**Scriptable**
Yes

## Audio Listener

### Audio Listener

The **Audio Listener** component lets you drop a virtual microphone into the environment. An audio listener serves as the sink for sound sources across the virtual world, and 3D audio rendering happens relative to the listener's world transform. Its position and rotation can each be set on their own.

### Audio Listener Properties

The **Audio Listener** component has the following properties:

**Rotation Entity**
Point this property at an entity whose transform supplies the rotational part the audio listener takes on. With no value given, the current entity is used.

**Position Entity**
Point this property at an entity whose transform supplies the positional part the audio listener takes on. With no value given, the current entity is used.

**Fixed Offset**
Point this property at an entity whose transform supplies the offset part the audio listener takes on. With no value given, the current entity is used.

**Listener Enabled**
Sets the listener's starting state.

### Using the Audio Listener Component

A game supports just one audio listener. You can attach the **Audio Listener** component to whichever entity holds the game camera.

**To set up the Audio Listener component**

1. In Lumberyard Editor, right-click your level's viewport and click **Create new component entity**.

1. Click **Tools**, **Entity Inspector**. Confirm that your new component entity is selected in the viewport.

1. In the **Entity Inspector**, click **Add Component**, **Audio**, **Audio Listener**.

### EBus Request Bus Interface

Use the following request functions with the EBus interface to communicate with other components of your game.

For more information about using the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### SetRotationEntity

Specify the entity with the rotational part of the transform that the audio listener will adopt.

**Parameters**
`entityId` – Entity to use for the rotational part of the transform

**Return**
None

**Scriptable**
Yes

### SetPositionEntity

Specify the entity with the positional part of the transform that the audio listener will adopt.

**Parameters**
`entityId` – Entity to use for the positional part of the transform

**Return**
None

**Scriptable**
Yes

### SetFullTransformEntity

Specify the entity with the full transform that the audio listener will adopt.

**Parameters**
`entityId` – Entity to use for the transform

**Return**
None

**Scriptable**
No

## Audio Preload

### Audio Preload

With the **Audio Preload** component, you can load and unload ATL preloads, which hold references to soundbanks. The loading type can be set to automatic or manual. Under the automatic type, preloads load when the component activates and unload when it deactivates. Under the manual type, the component sits idle until the user issues a request.

### Audio Preload Properties

The **Audio Preload** component has the following properties:

**Preload Name**
The default ATL Preload that this component loads or unloads, by name. Change this property to set a custom default ATL preload.
Default: Blank

**Load Type**
Set to **Auto** or **Manual**.
Under **Auto**, preloads load when the component activates and unload when it deactivates.
Under **Manual**, preloads load and unload only when the user requests it through the interface.
Default: Auto

### EBus Request Bus Interface

Use the following request functions with the EBus interface to communicate with other components of your game.

For more information about using the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

**Load**

| --- |--- |
| Name | Load |
| Description | Loads the default ATL preload (if it is set) |
| Parameters | None |
| Return | None |
| Scriptable | Yes |

**Load**

| --- |--- |
| Name | Unload |
| Description | Unloads the default ATL preload (if it is set) |
| Parameters | None |
| Return | None |
| Scriptable | Yes |

**Load**

| --- |--- |
| Name | LoadPreload |
| Description | Loads an ATL preload by name |
| Parameters |  **preloadName**  Name of an ATL Preload to load  |
| Return | None |
| Scriptable | Yes |

**Load**

| --- |--- |
| Name | UnloadPreload |
| Description | Unloads an ATL preload by name |
| Parameters |  **preloadName**  Name of an ATL Preload to unload  |
| Return | None |
| Scriptable | Yes |

**Load**

| --- |--- |
| Name | IsLoaded |
| Description | Returns whether this component has loaded an ATL preload |
| Parameters |  **preloadName**  Name of an ATL Preload to check  |
| Return | bool True if this component has already loaded the specified preload, false otherwise |
| Scriptable | Yes |

## Audio Proxy

### Audio Proxy

The **Audio Proxy** component is a mandatory dependency whenever you put more than one audio component on an entity. It functions as a proxy audio object wrapped inside a component. If, say, an entity carries both an audio trigger component and an audio rtpc component, the two reach the same audio object by way of this audio proxy component.

## Audio Rtpc

### Audio Rtpc

The **Audio RTPC** component delivers basic [Real-Time Parameter Control (RTPC)](audio-default-controls.md) functionality. An RTPC is a named variable that the audio system can read in any number of ways. It lets game developers push a value from the game at run time so sounds can be tweaked in real time.

### Audio RTPC Component Properties

The **Audio RTPC** component has the following property:

**Default Rtpc**
Type the name of the audio RTPC to default to. You can tie any RTPC name to the entity, usually one intended to influence a specific trigger.

### EBus Request Bus Interface

Use the following request functions with the EBus interface to communicate with other components of your game.

For more information about using the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### SetValue

Sets the value of the default RTPC.

**Parameters**
`value` – Float value of the RTPC

**Return**
None

**Scriptable**
Yes

### SetRtpcValue

Sets the value of the specified RTPC.

**Parameters**
`rtpcName` – Name of the RTPC to set
`value` – Float value to set

**Return**
None

**Scriptable**
Yes

## Audio Switch

### Audio Switch

The **Audio Switch** component delivers basic [Audio Translation Layer (ATL)](audio-default-controls.md) switch functionality. Through switches (and switch states), you can express an entity's state. The audio middleware reads those states, alters how sounds behave, and plays whatever sounds fit.

### Audio Switch Properties

The Audio Switch component has the following properties:

**Default Switch**
Type the name of the audio switch to default to. Any audio switch can be tied to the entity.

**Default State**
Type the name of the audio switch state to default to. Assign the state to the switch in the [Audio Controls Editor](audio-atl-editor.md). When this component activates, the default switch gets set to the default state.

### EBus Request Bus Interface

Use the following request functions with the EBus interface to communicate with other components of your game.

For more information about using the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### SetState

Sets the specified state of the default switch.

**Parameters**
`stateName` – Name of the state to set

**Return**
None

**Scriptable**
Yes

### SetSwitchState

Sets a specified switch to a specified state.

**Parameters**
`switchName` – Name of the switch to set
`stateName` – Name of the state to set

**Return**
None

**Scriptable**
Yes
