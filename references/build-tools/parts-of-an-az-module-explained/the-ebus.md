# Parts of an AZ Module, Explained: The EBus, The System Component Class

<a id="source-the-ebus"></a> <a id="source-the-system-component-class"></a>

Your module's public [event buses](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md) (EBus) are how code on the outside both calls in and receives events back. Function calls between separate bodies of code are kept simple and safe by the EBus.

By default a new gem arrives with one EBus, as the example below shows.

```
// dev/Gems/HelloWorld/Code/Include/HelloWorld/HelloWorldBus.h   
#pragma once
#include <AzCore/EBus/EBus.h>
namespace HelloWorld
{
    class HelloWorldRequests
        : public AZ::EBusTraits
    {
    public:
        //////////////////////////////////////////////////////////////////////////
        // EBusTraits overrides
        // These settings are for a "singleton" pattern.
        // A single handler can connect to the EBus.
        static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Single;
        // A single address exists on the EBus.
        static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::Single;
        //////////////////////////////////////////////////////////////////////////

        // Put your public methods here
        virtual void SayHello(const char* name) = 0;
    };
    using HelloWorldRequestBus = AZ::EBus<HelloWorldRequests>;
} // namespace HelloWorld
```

Calls to this EBus get handled by the system component, as the next section describes.

### The System Component Class

Whenever a major system in your module calls for a singleton, build it as a system component. A fresh gem ships with one such system component out of the box. As the application starts up, the system component class gets instantiated and bound to the system entity (see `GetRequiredSystemComponents()` in `HelloWorldModule.cpp`).

For this particular example, calls arriving on the public EBus declared in `HelloWorldBus.h` are fielded by the system component class. The `HelloWorldSystemComponent` class is shown in the code below.


Prerequisites: [owning section or bus context](overview.md).
