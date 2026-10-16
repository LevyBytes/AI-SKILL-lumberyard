# Components and EBuses: Components and EBuses, Request Bus, Transform Request Event Group, Base Class and Trait Specification

<a id="source-components-and-ebuses"></a> <a id="source-components-and-ebuses-1"></a> <a id="source-request-bus"></a> <a id="source-transform-request-event-group"></a> <a id="source-base-class-and-trait-specification"></a>

Components don't require EBuses, and EBuses aren't bound to components directly in any way. Even so, because they carry the bulk of communication among all Lumberyard components, EBuses bring plenty of upside, and we strongly suggest learning to use them across your game, systems, and components. For more, see Working with the Event Bus (EBus) system.

Most components expose two EBuses for communication — a request bus and a notification bus. Each one adopts the `EBusAddressPolicy::ById` address policy and identifies itself by the entity's ID.

### Request Bus

Through its request bus, a component lets other components or outside systems make requests of it. The bus is usually implemented by the runtime version of the component, though in special cases the editor component can serve it.

The sections below pick apart the individual pieces of a sample request bus.

### Transform Request Event Group

In the sample below, `TransformComponent` takes on the following batch of events.

```
class TransformComponentRequests
      : public AZ::ComponentBus // EBus traits for component buses: identification is based on an entity ID.
{
      public:
      
      // EBusTraits overrides - Only a single handler is allowed for a given entity ID.
      // Only one component on a entity can implement the events.
      static const EBusHandlerPolicy HandlerPolicy = EBusHandlerPolicy::Single;  

      // Returns the local transform (parent transform excluded).
      virtual const Transform& GetLocalTM() = 0;

      // Sets the local transform and notifies all interested parties.
      virtual void SetLocalTM(const Transform& /*tm*/) {}
      
      // Returns the world transform (including parent transform).
      virtual const Transform& GetWorldTM() = 0;

      // Sets the world transform and notifies all interested parties.
      virtual void SetWorldTM(const Transform& /*tm*/) {}
      
      // Returns both local and world transforms.
      virtual void GetLocalAndWorld(Transform& /*localTM*/, Transform& /*worldTM*/) {}

...
 };
```

### Base Class and Trait Specification

For most `AZ::Component` request buses, the base class is `AZ::ComponentBus`. It's a convenience that sets up the EBus traits typical of component EBuses. You could instead inherit the default `AZ::EbusTraits` and then optionally override any or all of the traits below. See EBus Configuration Options for more.
+ Address policy
+ Bus ID type
+ Connection policy
+ Handler policy
+ Lock type
+ Priority sorting

Both approaches appear in the examples below.

```
// Example using AZ::ComponentBus.
class TransformComponentRequests
      : public AZ::ComponentBus
{...}
```

```
// Example using AZ::EBusTraits
class TransformComponentRequests
      : public AZ::EBusTraits
{
...
      // EBusTraits overrides.
      static const EBusAddressPolicy AddressPolicy = EBusAddressPolicy::ById; // OR YOUR CHOSEN POLICY
      static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Multiple; // OR YOUR CHOSEN POLICY
      using BusIdType = EntityId;
...
}
```
