# Components and EBuses: EBus Request Bus Events, EBus Request Bus Definition, Notification Bus, Transform Notification Event Group

<a id="source-ebus-request-bus-events"></a> <a id="source-ebus-request-bus-definition"></a> <a id="source-notification-bus"></a> <a id="source-transform-notification-event-group"></a>

The heart of the bus specification is its EBus event definitions — this interface spells out what your component does. In the sample below, the `TransformComponent` lets you read and modify both the local and world transforms, plus it opens up interfaces for wiring up parent–child relationships.

```
...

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
```

### EBus Request Bus Definition

Once the event group is declared, you still have to define the EBus. While `AZ::EBus<TransformComponentRequests>` would work to define one, we recommend a `typedef` instead, as below, since it reads better at bus call sites.

```
typedef AZ::EBus<TransformComponentRequests> TransformComponentRequestBus;
```

It's also good practice to give EBuses descriptive names and to steer clear of overloaded functions. Explicit, descriptive function names head off future API name collisions as classes inherit your EBus interfaces (sometimes many of them). Skipping overloaded functions makes your EBuses nicer to use from scripting environments — in Lua and visual scripting, the extra expressiveness reads more clearly.

### Notification Bus

A component leans on its notification bus to tell other components and the rest of the engine about changes worth knowing. It does so by firing notifications as EBus events to whatever classes are watching the bus. To watch, a class implements the notification bus handler interface (for `TransformComponent`, that's `AZ::TransformNotificationBus::Handler`.)

**Note**
A request bus carries messages **to** a component, while a notification bus carries messages **from** a component.

### Transform Notification Event Group

In the sample below, `TransformComponent` emits the following batch of notification events.

```
class TransformNotifications
      : public AZ::ComponentBus
{
    public:
    ...
      // Called when the local transform of the entity has changed. Local transform update always implies world transform change too.
      virtual void OnTransformChanged(const Transform& /*local*/, const Transform& /*world*/) {}
    ...
};

typedef AZ::EBus<TransformNotifications>    TransformNotificationBus;
```

The notification bus, too, can adjust its `EBusTrait` specification when needed.


Prerequisites: [owning section or bus context](request-bus.md).
