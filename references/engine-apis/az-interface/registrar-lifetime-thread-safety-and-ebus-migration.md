# AZ::Interface: Registrar system example and lifetime/thread-safety restrictions, Converting from an EBus implementation

<a id="source-converting-from-an-ebus-implementation"></a>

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
