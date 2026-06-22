# Working With Layers, Creating A Component, Components And Ebuses, Components And Ebuses Best Practices

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Working with Layers; Creating a Component; Components and EBuses; Components and EBuses: Best Practices.

## Working with Layers

### Working with Layers

Lumberyard's layer system lets you split level data into separate files. By carving level content into pieces, it lets the members of a development team tackle different parts of a level at the same time.

A layer is really just a regular Lumberyard entity carrying a special editor-only layer component. In your game it shows up as an empty entity in the hierarchy. At export time the behavior you set up stays intact, and every entity in your level is rolled into the exported data.

**Topics**
+ Creating a Layer
+ Modifying a Layer
+ Adding Entities to a Layer
+ Saving a Layer
+ Recovering a Layer
+ Layer-Specific Components

### Creating a Layer

Once you have a layer, you can drop entities into it, which keeps your game's content organized. You might, say, put every character entity in one layer and all the vegetation in another.

**To create a layer**

1. From Lumberyard Editor, choose **Tools**, **Entity Outliner**.

1. In the **Entity Outliner**, right-click and choose **Create layer**.

1. With the layer picked in the **Entity Outliner**, tweak its properties over in the **Entity Inspector**.

### Modifying a Layer

Once a layer exists, you can change it — add entities, rearrange its hierarchy, tuck in nested layers, rename it, and more.

**To show a layer's context menu**

1. In the **Entity Outliner**, right-click the layer.

1. The context menu gives you the following.

The yellow-highlighted actions act on the selected layer, while the rest are ordinary context-menu actions that leave the selected layer alone.

The context-menu options listed below act on the selected layer.

### Layer Hierarchies

Layers can sit nested inside other layers, which is handy when you want to keep your level's entities organized. It works much like setting up parent-and-child entity hierarchies.

**Note**
A layer can't be made the child of a non-layer entity, and a layer can't be saved inside a slice.

Nesting layers lets you split a level into smaller, more manageable chunks. On a big level you might start with one vegetation layer, but a single vegetation layer means only one environment artist can edit it at a time. To let several artists work the vegetation at once, nest more layers inside the vegetation layer and hand each nested layer to a different artist. The result is a tidy hierarchy that keeps the game's structure running efficiently.

### Adding Entities to a Layer

A layer can hold freestanding (non-slice) entities as well as slices.

**To add an entity to a layer**
+ In the **Entity Outliner**, do one of the following:

1. Select and drag an entity onto a layer or somewhere inside the layer hierarchy.

1. Right-click an entity, hover over **Assign to layer**, and then pick a layer.

### Saving a Layer

Within the level data, the component entity system keeps track of which layers exist and how they nest. Whenever you add or remove a layer, save the level before you make further changes. Skip that save and your layers and their contents won't reload correctly the next time you open the level.

Lumberyard writes layers out as `.layer` files under the `level_name/layers` directory. A layer's file is saved as `layer_name.layer`. For a layer nested inside another, the parent layer's name is tacked onto the front of the filename.

While a layer holds unsaved edits, an asterisk (*) sits beside its name. Saving the level or the layer clears that asterisk.

Layer names that share a hierarchy level must each be unique. When two layers on the same level carry identical names, a warning (**!**) shows up, and saving stays blocked until one of them gets renamed.

**To save your level and all layers**
+ From Lumberyard Editor, choose **File**, **Save** or press **Ctrl+S**.

**To save specific layers only**

1. Select the layer you want to save, or hold **CTRL** and pick several layers.

1. In the **Entity Outliner**, right-click the selection and choose **Save**.

### Recovering a Layer

Delete a layer from a level in Lumberyard Editor and you can still bring it back.

**To reimport a deleted layer**

1. With a file browser, copy the layer file you want to recover onto your desktop, for example `level_name\layer\layer_name.layer`.

1. In Lumberyard Editor, make a new layer in your level and give it the same name as the one you deleted.

1. Save the level and close Lumberyard Editor.

1. Copy the layer file off your desktop into Lumberyard's layer directory, for example `level_name/layers`.

1. Rename that copied layer file so it matches and replaces the layer you just created in Lumberyard Editor.

1. Open the level again. The layer you created now picks up the recovered layer data.

### Layer-Specific Components

A layer is just an entity with special rules, so you can attach layer-specific components to it. Lumberyard ships with no layer-specific components by default, but you can roll your own — for instance, dedicated layer components for streaming or for tags.

A given component can live in only one context menu. By default, Lumberyard offers the **Game**, **System**, and **Layer** contexts for components.

To try building a layer-specific component, edit the **Comment** component.

**To modify the Comment component**

1. In a text editor, open the `EditorCommentComponent.cpp` file.

1. Switch the `AZ_CRC` attribute to **Layer** and remove the CRC value.

1. Save the file.

1. In Lumberyard Editor, attach the **Comment** component to a layer.

## Creating a Component

### Creating a Component

In Lumberyard, a component is just a plain class that derives from Lumberyard's `AZ::Component`. What a component does comes down to the data it reflects plus whatever it runs when it activates. This section covers writing Lumberyard components in code. For how to add and tailor the components already in Lumberyard Editor, see Working with component entities.

### Component Example

Here's a skeleton for an example component class:

```
#include <AzCore/Component/Component.h>

class MyComponent
      : public AZ::Component
{
public:
      AZ_COMPONENT(MyComponent, "{0C09F774-DECA-40C4-8B54-3A93033EC381}", AZ::Component);

// AZ::Component interface implementation.
      void Init() override            {}
      void Activate() override      {}
      void Deactivate() override      {}

// Required Reflect function.
      static void Reflect(AZ::ReflectContext* context);

// Optional functions for defining provided and dependent services.
      static void GetProvidedServices(AZ::ComponentDescriptor::DependencyArrayType& provided);
      static void GetDependentServices(AZ::ComponentDescriptor::DependencyArrayType& dependent);
      static void GetRequiredServices(AZ::ComponentDescriptor::DependencyArrayType& required);
      static void GetIncompatibleServices(AZ::ComponentDescriptor::DependencyArrayType& incompatible);
};
```

### Component Members

A component is made up of these required and optional members:

AZ::Component
`AZ::Component` has to appear somewhere in every component's inheritance ancestry. Non-editor components usually derive straight from `AZ::Component`, like so:

```
class MyComponent
      : public AZ::Component
```
You're also free to build your own component class hierarchies.

`AZ_COMPONENT` Macro
Every component has to declare the `AZ_COMPONENT` macro inside its class definition. The macro takes two arguments:

1. The component type name.

1. A unique UUID. Any UUID generator will do. Visual Studio offers one under **Tools**, **Create GUID** — choose the **Registry Format** setting, then copy and paste the generated value.
Here's a sample `AZ_COMPONENT` macro:

```
AZ_COMPONENT(MyComponent, "{0C09F774-DECA-40C4-8B54-3A93033EC381}", AZ::Component);
```

AZ::Component Functions
To shape a component's behavior, you typically override three `AZ::Component` functions: `Init`, `Activate`, and `Deactivate`:

```
void Init() override       {}
void Activate() override   {}
void Deactivate() override {}
```
Here's what each one does:
Init()
(Optional) Runs just once per entity. Keep its construction or setup work to a minimum, since activation might be a long way off. A key best practice is holding your component's CPU and memory cost down while it sits inactive.
Activate()
(Required) Fires as the owning entity activates. The system only calls your component's `Activate()` once every dependent or required service is in place, and always after the components it depends on. Since an entity's component lineup never shifts while the entity is active, caching pointers or references to other components on the entity is safe when performance matters.
Deactivate()
(Required) Fires as the owning entity deactivates. Deactivation runs in the opposite order of activation, so your component goes down before the ones it depends on. As a best practice, see that your component shrinks back to a minimal footprint on deactivation — generally, deactivation should mirror activation.
Destruction doesn't automatically come after deactivation. An entity can be deactivated and then reactivated without ever being destroyed, so make sure your components handle that efficiently. That said, when you do destroy an entity, Lumberyard guarantees your `Deactivate()` runs first, so write your components with that in mind.

Reflect()
(Required) Every component is an AZ reflected class. Because each one must be serializable and editable, it has to carry a `Reflect()` function, as shown here:

```
// Required Reflect function.
static void Reflect(AZ::ReflectContext* context);
```
See Reflecting a Component for Serialization and Editing for more.

Logical Services
(Optional) A component can declare whatever mix of logical services it provides, depends on, requires, or clashes with. Define those logical services with these functions:

```
// Optional functions for defining provided and dependent services.
static void GetProvidedServices(AZ::ComponentDescriptor::DependencyArrayType& provided);
static void GetDependentServices(AZ::ComponentDescriptor::DependencyArrayType& dependent);
static void GetRequiredServices(AZ::ComponentDescriptor::DependencyArrayType& required);
static void GetIncompatibleServices(AZ::ComponentDescriptor::DependencyArrayType& incompatible);
```

## Components and EBuses

### Components and EBuses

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

### EBus Request Bus Events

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

### Components as EBus Handlers

With the EBus event groups built and the EBuses defined, deriving from the EBus handler lets your component carry out the EBus interface. The sample below comes from the `TransformComponent`.

```
class TransformComponent
      : public AZ::Component
    , private AZ::TransformComponentRequestBus::Handler
{
      ...

// TransformBus.

/// Returns true if the tm was set to the local transform.
      const AZ::Transform& GetLocalTM() override { return m_localTM; }

/// Sets the local transform and notifies all interested parties.
      void SetLocalTM(const AZ::Transform& tm) override;

/// Returns true if the transform was set to the world transform.
      const AZ::Transform& GetWorldTM() override { return m_worldTM; }

/// Sets the world transform and notifies all interested parties.
      void SetWorldTM(const AZ::Transform& tm) override;

/// Returns both local and world transforms.
      void GetLocalAndWorld(AZ::Transform& localTM, AZ::Transform& worldTM) override { localTM = m_localTM; worldTM = m_worldTM; }

...
}
```

From here you can flesh out the declared methods inside the `TransformComponent`. Once the `TransformComponent` connects to the EBus for its entity ID, its event handlers fire whenever an event goes out on that bus or ID.

## Components and EBuses: Best Practices

### Components and EBuses: Best Practices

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
+ Within [Activate()](component-entity-system-create-component.md#component-entity-system-create-component-az-activate), reserve bus connection for the very last thing you do.
+ Within [Deactivate()](component-entity-system-create-component.md#component-entity-system-create-component-az-deactivate), make bus disconnection the very first thing you do.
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

### Making Functions Public or Protected

Weigh the following when choosing between public and private functions.
+ Keep your bus functions `public` when they form the public interface of your class. Though it is frowned upon, nothing in Lumberyard stops users from grabbing direct pointers to components and calling functions on them straight away. Making your useful functions public is how you steer them away from that. As an example, `MyComponent` would generally implement the functions from `MyComponentRequestBus` as public.
+ Keep your bus functions `protected` when they hold the internal mechanics of your class. For instance, how your component reacts to the `TransformNotificationBus::OnTransformChanged` event is almost certainly a private implementation detail.

### Additional Resources

To dig deeper into components and EBuses, turn to the resources below.
+ For examples of EBus usage, see [Usage and Examples](ebus-usage-and-examples.md).
+ For in-depth information about EBuses, including conceptual diagrams, see [Event Buses in Depth](ebus-in-depth.md).
+ For questions and answers regarding best practices for components and EBuses, see [Components and EBuses: Questions and Answers](component-entity-system-pg-components-ebuses-questions-and-answers.md).
+ For C++ API reference documentation on the core EBus code, see the [EBus API Reference] in the [Amazon Lumberyard C++ API Reference].
