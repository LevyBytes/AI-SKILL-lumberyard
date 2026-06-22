# Adding Scale Rotation And Position Modifiers, Expanding Vegetation Coverage, Creating A Vegetation Layer, Saving The Vegetation Area As A Slice ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Adding Scale, Rotation, and Position Modifiers; Expanding Vegetation Coverage; Creating a Vegetation Layer; Saving the Vegetation Area as a Slice; Blocking Vegetation in Select Areas; Reusing Vegetation in Multiple Areas; Event Buses in Depth.

## Adding Scale, Rotation, and Position Modifiers

### Adding Scale, Rotation, and Position Modifiers

You'll need a [vegetation layer](dynamic-vegetation-procedures-create-vegetation-layer.md) in place before this procedure will work.

Once you've [added a gradient for random selection](dynamic-vegetation-procedures-gradient-random-selection.md), the choice of vegetable looks varied, yet a grid-like layout persists. That happens because every plant of a given type shares one size, points the same way, and sits exactly on a grid point.

To fix that, apply these modifiers:
+ **Add a scale modifier** – Changes how large the vegetation is. By defining a scale range, you grow or shrink plants while their original proportions stay intact.
+ **Add a rotation modifier** – Alters which way the vegetation points. Here you'll adjust only rotation about the z-axis.
+ **Add a position modifier** – Adjusts where plants land relative to the grid points. You can nudge them by different amounts along the x-, y-, and z-axes. Shifting x and y slides the plants across the ground plane, while shifting z raises or lowers where a plant emerges (this procedure leaves the z-axis alone).

Layering these modifiers onto your vegetation produces a natural, lifelike result.

### Adding a Scale Modifier

A scale modifier introduces variation in vegetation size.

**To add a scale modifier**

1. Select the **BasicCoverage** entity.

1. In the **Entity Inspector**, add the **Vegetation Scale Modifier** component.

On its own this component does nothing yet, since nothing has told it how the values should be spread.

1. In the **Vegetation Scale Modifier** component's properties, under **Gradient**, next to **Gradient Entity Id**, click the target.

1. In the **Entity Outliner**, select **Gradient**.

The **Gradient Entity Id** field populates with the entity name.

Both **Range Min** and **Range Max** start at 1.0 by default on this component, which is why you don't see any change yet.

1. Adjust the **Range Min** value to `0.4` and the **Range Max** value to `1.25`.

**Range Min** ties the scale to the lowest values of the gradient signal, and **Range Max** ties it to the highest. Since the gradient signal ranges from black through white, each vegetation instance receives a scale somewhere between that minimum and maximum.

### Adding a Rotation Modifier

A rotation modifier introduces variation in how the vegetation is rotated.

**To add a rotation modifier**

1. Select the **BasicCoverage** entity.

1. In the **Entity Inspector**, add the **Vegetation Rotation Modifier** component.

On its own this component does nothing yet, since nothing has told it how the values should be spread.

1. In the **Vegetation Rotation Modifier** component's properties, under **Rotation Z**, **Gradient**, next to **Gradient Entity Id**, click the target.

1. In the **Entity Outliner**, select **Gradient**.

The **Gradient Entity Id** field populates with the entity name.

### Adding a Position Modifier

A position modifier displaces each vegetation instance by an amount the gradient dictates, which breaks up the grid-like look of the vegetation.

**To add a position modifier**

1. Select the **BasicCoverage** entity.

1. In the **Entity Inspector**, add the **Vegetation Position Modifier** component.

On its own this component does nothing yet, since nothing has told it how the values should be spread.

1. In the **Vegetation Position Modifier** component's properties, under **Position X**, **Gradient**, next to **Gradient Entity Id**, click the target.

1. In the **Entity Outliner**, select **Gradient**.

The **Gradient Entity Id** field populates with the entity name.

What you get is a small amount of x-axis variation across the specified ranges (the default runs from -0.3 to 0.3). To increase the spread, change the **Range Min** and **Range Max** values.

1. In the **Vegetation Position Modifier** component's properties, under **Position Y**, **Gradient**, next to **Gradient Entity Id**, click the target.

1. In the **Entity Outliner**, select **Gradient**.

The **Gradient Entity Id** field populates with the entity name.

Here you feed the very same gradient signal into both the x and y modifiers, so each receives an identical offset. The effect is that all the vegetation slides together along one diagonal rather than x varying independently from y.

You can change this behavior by supplying extra values in the **Position Y** properties.
**Note**
Another way around the issue is to apply a gradient modifier to the gradient you already have, or to build a separate gradient and link it instead.

1. Under **Position Y**, expand the **Advanced** header and check **Enable Transform**.

1. For a swizzling result along the y-axis, plug in the values below or something close to them.
[[See the AWS documentation website for more details]]

## Expanding Vegetation Coverage

### Expanding Vegetation Coverage

Once a vegetation patch exists, you can grow it until the vegetation spans the whole level.

**To expand vegetation coverage**

1. Create an entity and name it *WorldBox*.

1. Click **Add Component** and select the Box Shape component.

1. In the **Box Shape** component, set x-, y-, and z-axis values that fit your level. As an example, a level built with a 512 x 512 texture dimension would take comparable figures such as `512.0`, `512.0`, and `64.0`.

1. Select the **BasicCoverage** entity.

1. On the **Vegetation Reference Shape** component, for **Shape Entity Id**, select the **WorldBox** entity.
**Example**

Vegetation now covers the whole level, appearing dynamically as you travel across it.

## Creating a Vegetation Layer

### Creating a Vegetation Layer

Building a vegetation layer is the foundational first step for dynamic vegetation. The walkthrough that follows relies on a straightforward workflow plus assets drawn from the Starter Game project.

**To create a vegetation layer**

1. [Create an entity](creating-entity.md) and name it.

Here the entity carries the name *BasicCoverage*.

1. [Add](component-working-adding.md) the **Vegetation Layer Spawner** component to your entity.

The **Vegetation Layer Spawner** component is the central piece that starts up the engine responsible for spawning vegetation.

1. Click **Add Required Component** and choose **Vegetation Reference Shape**.

By itself the **Vegetation Reference Shape** carries no shape. Your next move is to make a child entity, attach a **Shape** component to it, and then point the **Vegetation Reference Shape** at that.

1. Right-click **BasicCoverage**, select **Create Child Entity**, and name it **TestBox**.

1. Select **TextBox**, click **Add Component**, and select the **Box Shape** component.

1. Resize and reposition the shape until it's big enough for what you need and overlaps the ground.

1. Select **BasicCoverage** and, in the **Vegetation Reference Shape** component, click the target symbol and select the **TestBox** entity.

1. Click **Add Required Component** and choose **Vegetation Asset List**.

The **Vegetation Asset List** component is where you declare what gets planted, naming the vegetation assets to use.

1. In the **Vegetation Asset List** component, next to **Mesh Asset**, click **Browse (...)**.

1. In the **Search** bar, enter **grass** and select one of the grass assets in the results.

The outcome should be an even grassy field whose blades sit in a grid formation.

## Saving the Vegetation Area as a Slice

### Saving the Vegetation Area as a Slice

Storing your vegetation area as a slice lets you drop it into other spots or levels with ease and keep tailoring it.

With slices you can drop several copies of the vegetation throughout your level. Edit one slice and you can push that override out to every other copy of it. Say you swap the vegetation asset from red to yellow flowers; you can opt to refresh all copies so each vegetation area shows yellow flowers.

For more information, see [Working with Slices](component-slices.md).

**To reference vegetation using slices**

1. In the **Entity Inspector**, select the **BasicCoverage** entity.

1. Right-click the entity and choose **Create slice**, enter a name such as *`BasicCoverage.slice`*, and save it to a directory.

1. In the **Asset Browser**, navigate to the `BasicCoverage.slice` file.

1. Select and drag the file into the viewport. This creates an instance of the slice.
**Example**

Both slice copies sitting in the viewport carry identical vegetation assets and setup.

1. Select the new instance of the **BasicCoverage** entity.

1. On the **Vegetation Asset List** component, click the **Mesh Asset** and select a yellow flower asset.
**Note**
When a property shows up orange, it carries an override. An override is a component edit that diverges from its source slice. For more information, see [Modifying a Slice and Saving Changes](component-slice-push-changes.md).

1. Right-click the property, choose **Save field override**, and choose `basiccoverage.slice`.

Doing so pushes yellow flowers to every instance of the slice.

## Blocking Vegetation in Select Areas

### Blocking Vegetation in Select Areas

Within your level you can carve out zones that keep vegetation from showing up. This is handy, for instance, for clearing the ground around buildings or homes where plants don't belong.

**To block vegetation in select areas**

1. Create an entity and name it *Blocker*.

1. Click **Add Component** and select the **Vegetation Layer Blocker** component.

1. Click **Add Required Component** and select a shape, such as the **Box Shape** component.

1. In the **Box Shape** component properties, for **Dimensions**, supply x-, y-, and z-axis figures such as `6.0`, `6.0`, and `4.0`.

1. Move the **Blocker** entity to the vegetation area. Wherever its shape sits, vegetation is held back.
**Example**

Dropping a box-shaped vegetation blocker into the same spot as a **Mesh** component clears vegetation both inside and around the tower mesh.

## Reusing Vegetation in Multiple Areas

### Reusing Vegetation in Multiple Areas

Once your vegetation entity exists, you can have that same tailored vegetation show up somewhere else by pointing it at a different shape. For instance, after building a forest patch that holds your level's vegetation assets and layout, you can spin up another entity with a new shape and reference that shape for the vegetation. Thanks to this, the same vegetation gets reused across different parts of the level without building a fresh vegetation entity every time.

**To reuse vegetation in a new area**

1. In the **Entity Inspector**, select the **BasicCoverage** entity.

1. Right-click the entity, choose **Create child entity**, and name it *Cylinder(PlacementTest)*.

1. Click **Add Component** and select the **Cylinder Shape** component.

1. Select the **Cylinder(PlacementTest)** entity and move it away from the vegetation area.

1. Select the **BasicCoverage** entity.

1. On the **Vegetation Reference Shape** component, for **Shape Entity Id**, specify the **Cylinder(PlacementTest)** entity.
**Example**

Now the vegetation shows up inside the cylinder rather than the box shape.

## Event Buses in Depth

### Event Buses in Depth

An event bus (EBus for short) is a general-purpose mechanism for dispatching messages. EBuses bring a number of benefits:
+ **Abstraction** – Cut down on hard dependencies between systems.
+ **Event-driven programming** – Do away with polling so software scales and performs better.
+ **Cleaner application code** – Send messages safely without worrying about who handles them or whether anyone does.
+ **Concurrency** – Stage events from multiple threads so they run safely on another thread or in distributed applications.
+ **Predictability** – Offer control over how handlers on a bus are ordered.
+ **Debugging** – Capture messages for reporting, profiling, and introspection.

EBuses lend themselves to a wide variety of uses. Here are a few:
+ As a direct global function call
+ Dispatch processing to multiple handlers
+ Queue all calls, acting like a command buffer
+ As an addressable mailbox
+ For imperative delivery
+  For queued delivery
+  Automatic marshalling of a function call into a network message or other command buffer

You'll find the EBus source code inside the Lumberyard directory at `<root>\dev\Code\Framework\AZCore\AZCore\EBus\EBus.h`.

### Bus Configurations

EBuses can be set up for a range of usage patterns. The configurations covered here are the common ones, along with where each applies.

**Topics**
+ [Single Handler](#ebus-in-depth-configuration-single)
+ [Many Handlers](#ebus-in-depth-configuration-many)
+ [EBus with Addresses and a Single Handler](#ebus-in-depth-configuration-addresses-single-handler)
+ [EBus with Addresses and Many Handlers](#ebus-in-depth-configuration-addresses-many-handlers)

### Single Handler

At its most basic, the bus is a many-to-one (or many-to-zero) channel, similar in spirit to a singleton.

One handler at most exists, and any sender can dispatch events to it. Senders skip the manual pointer checks and dereferencing. When no handler is attached to the bus, the event just gets dropped.

```
// One handler is supported.
static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Single;

// The EBus uses a single address.
static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::Single;
```

### Many Handlers

A second frequent setup permits many handlers at once. Reach for this when implementing observer patterns, subscriptions to system events, or broadcasting in general.

Handlers can be notified in either a defined or an undefined order; you pick which via the `HandlerPolicy` trait.

#### Example Without Handler Ordering

If you don't care about order, just set the `HandlerPolicy` trait to `Multiple`, like so:

```
// Multiple handlers. Events received in undefined order.
static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Multiple;

// The EBus uses a single address.
static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::Single;
```

#### Example with Handler Ordering

When order does matter, set the `HandlerPolicy` trait to `MultipleAndOrdered` and supply your own handler-ordering function, as shown here:

```
// Multiple handlers. Events received in defined order.
static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::MultipleAndOrdered;

// The EBus uses a single address.
static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::Single;

// Implement a custom handler-ordering function
struct BusHandlerOrderCompare : public AZStd::binary_function<MyBusInterface*, MyBusInterface*, bool>
{
    AZ_FORCE_INLINE bool operator()(const MyBusInterface* left, const MyBusInterface* right) const { return left->GetOrder() < right->GetOrder();  }
};
```

### EBus with Addresses and a Single Handler

EBuses can also be addressed by a custom ID. An event sent to a particular ID reaches the handlers bound to that ID, while an event broadcast with no ID reaches handlers at every address.

A typical scenario is messaging among the components of one entity, or between components of separate but related entities. There the entity ID serves as the address.

#### Example Without Address Ordering

In the example below, messages broadcast with an ID land at each address in no set order.

```
// One handler per address is supported.
static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Single;

// The EBus has multiple addresses. Addresses are not ordered.
static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::ById;

// Messages are addressed by EntityId.
using BusIdType = AZ::EntityId;
```

#### Example With Address Ordering

In the example below, messages broadcast with an ID land at each address in a defined order.

```
// One handler per address is supported.
static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Single;

// The EBus has multiple addresses. Addresses are ordered.
static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::ByIdAndOrdered;

// Messages are addressed by EntityId.
using BusIdType = AZ::EntityId;

// Addresses are ordered by EntityId.
using BusIdOrderCompare = AZStd::greater<BusIdType>;
```

### EBus with Addresses and Many Handlers

The previous setup caps each address at one handler. That's frequently what you want, to lock down ownership of an EBus for a given ID as in the singleton case above. But when you'd rather allow more than one handler per address, you can set the EBus up that way:

#### Example: Without Address Ordering

In the example below, messages broadcast with an ID land at each address in no set order. At each address, the sequence in which handlers get the message follows `EBusHandlerPolicy`, which here is just `ById`:

```
// Allow any number of handlers per address.
static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Multiple;

// The EBus has multiple addresses. Addresses are not ordered.
static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::ById;

// Messages are addressed by EntityId.
using BusIdType = AZ::EntityId;
```

#### Example: With Address Ordering

In the example below, messages broadcast with an ID land at each address in a defined order. At each address, the sequence in which handlers get the message follows the `EBusHandlerPolicy`, which here is `ByIdAndOrdered`.

```
// Allow any number of handlers per address.
static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Multiple;

// The EBus has multiple addresses. Addresses are ordered.
static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::ByIdAndOrdered;

// We address the bus EntityId.
using BusIdType = AZ::EntityId;

// Addresses are ordered by EntityId.
using BusIdOrderCompare = AZStd::greater<BusIdType>;
```

### Synchronous vs. Asynchronous

Messaging on an EBus can be synchronous or asynchronous (queued).

**Synchronous Messaging**
A synchronous message goes out to every handler the moment an EBus event is raised. Going synchronous narrows your options for asynchronous programming, but it brings these upsides:
+ No closure has to be stored. Arguments pass straight through to callers.
+ You can grab a result back from a handler right away (the event's return value).
+ There's no latency involved.

**Asynchronous Messaging**
Going asynchronous brings these upsides:
+ It opens up far more room for parallelism and is better positioned for the future.
+ It lets you queue messages from any thread and dispatch them on a thread you trust (the main thread, or whichever one you pick).
+ The code you write for it naturally absorbs latency and ports easily to actor models and other distributed systems.
+ How fast the event-raising code runs no longer hinges on how efficient the event-handling code is.
+ Within performance-critical code, asynchronous messages can boost i-cache and d-cache performance, since they call through fewer virtual functions.

For information on declaring an EBus for queing and sending messages asynchronously, see [Asynchronous/Queued Buses](ebus-usage-and-examples.md#ebus-usage-and-examples-queued).

### Additional Features

EBuses ship with further capabilities that cover assorted patterns and use cases:
+ **Cache a pointer to which messages can be dispatched** – Useful for EBuses that carry IDs. Rather than resolving the EBus address by ID on every event, you can dispatch faster through the cached pointer.
+ **Queue any callable function on an EBus** – With queued messaging, you can stage a Lambda or bound function against an EBus to run on a different thread. This works well for thread-safe queuing in general.
