# Components and EBuses

<a id="source-components-and-ebuses-best-practices"></a> <a id="source-components-and-ebuses-best-practices-1"></a> <a id="source-ebus-names"></a> <a id="source-provide-default-implementations-of-methods"></a> <a id="source-ebus-event-naming"></a> <a id="source-avoid-using-type-definitions-for-serialized-data"></a> <a id="source-ebus-results"></a> <a id="source-ebus-timing"></a>

When you build and consume components and EBuses, keep to the practices laid out below.

### EBus Names

Consistent, unambiguous naming is what the following EBus conventions are meant to give you.
+ For the bus that callers use to invoke functions on `MyComponent`, name it in the form `MyComponentRequestBus`, illustrated here.

```
  class CheeseburgerComponentRequests : public AZ::ComponentBus
  {
        bool ICanHasCheeseburger() const = 0;
  };
  using CheeseburgerComponentRequestBus = AZ::EBus<CheeseburgerComponentRequests>;
```
+ For events that `MyComponent` broadcasts outward, name the bus in the form `MyComponentNotificationBus`, shown in this example.

```
  class CheeseburgerComponentNotifications : public AZ::ComponentBus
  {
        void OnCheeseburgerEaten(AZ::u8 yelpRating) {};
  };
  using CheeseburgerComponentNotificationBus = AZ::EBus<CheeseburgerComponentNotifications>;
```

### Provide Default Implementations of Methods

It is customary for notification buses to ship default implementations of the interface methods. Plenty of other components may watch what your component does, yet few care about every single event it emits. Supplying defaults for all of your methods lets subscribers override only the handful of events that actually matter to them.

### EBus Event Naming

Lean toward verbose names for EBus events. Since a single class may listen on several buses at once, a descriptive name signals immediately which bus a given function belongs to. As a bonus, verbose names keep event interfaces on separate buses from colliding with one another.

Below is an event on `PhysicsComponentNotificationBus` whose name reads clearly.

```
virtual void OnPhysicsEnabled() = 0;
```

By contrast, here is a `PhysicsComponentNotificationBus` event whose name is too vague.

```
virtual void OnEnabled() = 0;
```

### Avoid Using Type Definitions for Serialized Data

A real case from Lumberyard demonstrates why serialized data belongs in a class rather than a type definition. `EntityId` once aliased `uint32_t` through a type definition. Once the move to 64-bit was approved, an upgrade routine had to be authored separately for every class that held an `EntityId`. Had `EntityId` been a class to begin with, one upgrade routine for that class would have covered everything, sparing all the rest of the effort. This clearly does not extend to primitives such as `bool`, `float`, `int`, and `string`. But whenever you have a specialized serialized type that could evolve later, build it as a reflected class. Doing so gives you one place where the conversion for that class or type is easy to perform.

### EBus Results

Before you fire an EBus event that writes back into a variable, give that variable a value first. Even when you feel certain some class or component is bound to the bus, plan for the case where nobody answers. This matters all the more in distributed setups, where entities may appear and vanish through area-of-interest mechanics or other dynamic behavior.

In the snippet below, the result variable is seeded with a value before the EBus event that yields a result is called.

```
AZ::Transform targetEntityTransform = AZ::Transform::Identity(); // initialize result variable... 
EBUS_EVENT_ID_RESULT(targetEntityTransform, targetEntityId, AZ::TransformBus, GetWorldTM); // ...in case of no response
```

### EBus Timing

When it comes to sequencing EBus actions, the following guidance applies.
+ Within [Activate()](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-create-component.md#component-entity-system-create-component-az-activate), reserve bus connection for the very last thing you do.
+ Within [Deactivate()](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-create-component.md#component-entity-system-create-component-az-deactivate), make bus disconnection the very first thing you do.
+ Under a multithreaded model, bus events can arrive from the instant you connect right up until you disconnect. Given that, confirm the following:
  + Activation of your component is complete before it begins responding to events.
  + Your component has stopped accepting events before deactivation begins.

Following this keeps your component out of a half-activated state when it starts handling events, and out of a half-deactivated state while events are still flowing in.
+ For a notification-style bus, the final action inside a function should guarantee that the data is fully filled in before you send events.

The following is an example to avoid.

```
EBUS_EVENT_ID(GetEntityId(), OnTransformChanged, newTransform);
m_transform = newTransform;
```

Suppose another component watches `OnTransformChanged` and, in response, assigns your transform. The trailing `m_transform = newTransform;` line then overwrites and discards that component's work.
