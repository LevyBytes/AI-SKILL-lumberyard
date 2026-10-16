# AZ::Interface: EBus conversion with Script Canvas interoperability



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


Prerequisites: [AZ::Interface lifetime, environment registration and thread-safety restrictions](registrar-lifetime-thread-safety-and-ebus-migration.md).
