# Usage and Examples

<a id="source-usage-and-examples-editing-components-in-the-viewport-enabling-and-disabling-effect-groups-setting-effect-strength-based-on-camera-distance-"></a> <a id="source-overview"></a> <a id="source-usage-and-examples"></a> <a id="source-usage-and-examples-1"></a> <a id="source-declaring-an-ebus"></a> <a id="source-ebus-configuration-options"></a> <a id="source-handlerpolicy"></a>

This section walks through C++ examples covering how to declare and configure an EBus, write a handler, send messages, and pick up return values. For information about using EBuses in Lua, see [Using EBuses in Lua](../../../scripting/lua/using-ebuses-in-lua/order-of-component-activation.md).

**Topics**
+ [Declaring an EBus](declaring-an-ebus.md)
+ [EBus Configuration Options](declaring-an-ebus.md)
+ [Implementing a Handler](address-policy.md)
+ [Sending Messages to an EBus](sending-messages-to-an-ebus.md)
+ [Retrieving Return Values](../retrieving-return-values.md)
+ [Return Values from Multiple Handlers](../return-values-from-multiple-handlers.md)
+ [Asynchronous/Queued Buses](../asynchronous-queued-buses.md)

### Declaring an EBus

Declaring an EBus looks a lot like declaring any virtual interface class in C++. The difference is that you get configuration options governing both the EBus's compile-time generation and its runtime behavior.

Below is a simple example pairing a basic interface with its EBus.

```
class ExampleInterface : public AZ::EBusTraits
{
public:
    // ------------------ EBus Configuration -------------------
    // These override the defaults in EBusTraits.
 
    // One handler per address is supported.
    static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Single;
 
    // The EBus contains a single address.
    static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::Single;
    // ------------------------ Other -------------------------
 
    virtual ~ExampleInterface() { };
 
    // ------------------ Handler Interface -------------------
    // Handlers inherit from ExampleInterfaceBus::Handler
 
    // Handlers are required to implement this because it's pure virtual.
    virtual void DoSomething() = 0;
 
    // Handlers can override this, but are not required to.
    virtual void SomeMessage() { }
 
    // Returns a value and has a parameter.
    virtual bool ReturnsValue(int x) = 0;
};
 
using ExampleInterfaceBus = AZ::EBus<ExampleInterface>;
```

**Tip**
Give your EBuses descriptive names and steer clear of overloaded functions. Clear, descriptive function names head off future API name collisions when classes inherit your EBus interfaces. Skipping overloaded functions makes your EBuses nicer to work with. That matters most from scripting environments like Lua, where descriptive names sharpen readability and clarity. For more information, see [Components and EBuses: Best Practices](../components-and-ebuses-best-practices/ebus-names.md).

### EBus Configuration Options

Configuration options are central to steering how the EBus behaves. The options that appeared in the prior example are spelled out in the sections that follow.

### HandlerPolicy

The `HandlerPolicy` trait sets how many handlers attach to an EBus address and the order in which handlers at a given address get events. The following example calls for a [single handler](../event-buses-in-depth/bus-configurations.md):

```
// One handler per address is supported.
static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Single;
```

There are two common uses for the `HandlerPolicy`:
+ A singleton pattern where assorted systems post messages or requests to one system somewhere else in the codebase.
+ A setup in which one particular component or entity services the EBus messages. You might, for example, have a mesh component that owns an entity; that mesh component fields every mesh-related query aimed at the entity's ID.
