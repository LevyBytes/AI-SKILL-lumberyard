# Tick Bus And Components, Exposing Custom Components To Track View For Animation, Environment Probe

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Tick Bus and Components; Exposing Custom Components to Track View for Animation; Environment Probe.

## Tick Bus and Components

### Tick Bus and Components

For subscribing to the events that fire each simulation frame, the tick bus is a component's main avenue. Rather than wiring components onto the tick bus, aim to make them run entirely off events. A component that genuinely needs tick-based behavior can implement the tick bus interface's `OnTick` method and stay connected to the tick bus only for as long as it needs to. So that polling-based update patterns don't scale poorly, components ought to keep their time on the tick bus short.

In the old approach, a component might lean on `OnTick` to keep checking state every frame while actually doing real work for only a sliver of that connected time. The better path is to attach to the tick bus only once the state changes and detach the moment processing wraps up. This sits much nearer to event-based programming, where polling either happens in brief bursts or not at all.

Picture, as an illustration, a component that keeps an eye on an entity's state once that entity steps into a trigger. The component should hold off on subscribing to the tick bus until the entity is inside the trigger. The instant the entity leaves the trigger, the component should detach from the tick bus.

The `NavigationComponent` in the example below implements the `OnTick` method.

```
class NavigationComponent
      : public AZ::Component
    , public NavigationComponentRequestBus::Handler
    , public AZ::TickBus::Handler
{
      ...

// TickBus
    virtual void OnTick(float deltaTime, AZ::ScriptTimePoint time);

...
}
```

For attaching to and detaching from the tick bus, a component runs code along these lines.

```
AZ::TickBus::Handler::BusConnect();
```

```
AZ::TickBus::Handler::BusDisconnect();
```

### Customizing Tick Order

Out of the box, a handler is served events in the order its components were initialized. To steer the order in which your component receives `OnTick` events, override `GetTickOrder()` so it returns a custom integer. That integer fixes where your component ticks relative to the others on the tick bus. Smaller values tick ahead of larger ones. Any value goes. As a convenience, the `AZ::ComponentTickBus` enum (`TickBus.h`) ships some preset values. They appear in the table below.

**Tick Order Preset Values**

| Name (C++) | Name (Lua/Script Canvas) | Value | Description |
| --- | --- | --- | --- |
| `TICK_FIRST` | TickOrder.First | 0 | First position in the tick handler order. |
| `TICK_PLACEMENT` | TickOrder.Placement | 50 | Suggested tick handler position for components that need to be early in the tick order. |
| `TICK_INPUT` | TickOrder.Input | 75 | Suggested tick handler position for input components. |
| `TICK_GAME` | TickOrder.Game | 80 | Suggested tick handler position for game-related components. |
| `TICK_ANIMATION` | TickOrder.Animation | 100 | Suggested tick handler position for animation components. |
| `TICK_PHYSICS` | TickOrder.Physics | 200 | Suggested tick handler position for physics components. |
| `TICK_ATTACHMENT` | TickOrder.Attachment | 500 | Suggested tick handler position for attachment components. |
| `TICK_PRE_RENDER` | TickOrder.PreRender | 750 | Suggested tick handler position to update render-related data. |
| `TICK_DEFAULT` | TickOrder.Default | 1000 | Default tick handler position when the handler is constructed. |
| `TICK_UI` | TickOrder.UI | 2000 | Suggested tick handler position for UI components. |
| `TICK_LAST` | TickOrder.Last | 100000 | Last position in the tick handler order. |

How to override the `GetTickOrder()` function in Lua and in C++ is shown in the code examples below.

```
-- Lua example
function MyLuaUIComponent:GetTickOrder()
    return TickOrder.UI
end
```

```
// C++ example
int MyCppUIComponent::GetTickOrder()
{
    return TICK_UI;
}
```

**Note**
Starting with Lumberyard version 1.11, the `TickEvents::m_tickOrder` variable is deprecated. Changing the value of `m_tickOrder` rather than overriding `GetTickOrder()` earns you a warning. Even so, your component will still tick in the right order.

### Event-Based Programming and Event-Based Polling: Best Practices

Knowing when the tick bus is the right tool and when event-driven programming patterns are the better choice matters.

### Event-Based Polling

Ticking a component every frame to keep watch over other entities is often handy. A `LookAt` camera component, for example, is typically written to tick each frame, grab the target entity's transform, and adjust its own transform to match.

### Event-Based Programming

The more event-driven route in Lumberyard is to use the `TransformBus` to watch the target entity for transform changes in a fully event-driven way. As long as the target entity stays put, no work happens and no polling is needed. The moment the target entity moves, the `LookAt` component updates its own entity's transform to suit.

### Use Notifications to Make Your Components Easy to Use

While authoring a component, try to foresee what components depending on yours will need. Put a notification bus to work exposing the right notifications for your component. Doing so lets others write code that consumes your components' services in a faster, more scalable manner.

For more best practices, see [Components and EBuses: Best Practices](component-entity-system-pg-components-ebuses-best-practices.md).

## Exposing Custom Components to Track View for Animation

### Exposing Custom Components to Track View for Animation

So that custom components show up in cinematic cut scenes and in movies that are rendered to disk, their animatable properties must be surfaced to Lumberyard's Track View and the **Entity Inspector**. Surfacing a custom component together with its properties takes three steps:

1. On one of the component's request event buses, add getter and setter methods for the property you want animated.

1. Provide the getter and setter request handlers inside your component.

1. Reflect the component to both the edit context and the behavior context. Reflecting to the edit context surfaces the component in the **Entity Inspector**, while reflecting to the behavior context surfaces it in the Track View.

### Exposing a Custom Component: Example

For this walkthrough, assume a custom component named `ImaginaryTargetComponent` already exists. That component carries a `Vector3` property named `ImaginaryPosition` that you intend to animate inside **Track View**. The component also already has a request bus named `ImaginaryTargetComponentBus`. The walkthrough takes for granted that you already know how to program event buses and the component handlers that go with them. For details, refer to [Working with the Event Bus (EBus) system](ebus-intro.md) and [Creating a Component](component-entity-system-create-component.md).

**To expose a custom component to Track View**

1.

**Create getter and setter methods**

For every property you need one method to read its current value and one to write it. Achieve this by placing setter and getter methods on one of the component's request buses. Afterward, reflect those methods to the behavior context as part of how the component class itself is reflected.

In the sample below, setter and getter requests are added to the `ImaginaryTargetComponentRequestBus`.

```
   /*!
   * ImaginaryTargetComponentRequests EBus Interface
   * Messages serviced by ImaginaryTargetComponents.
   */
   class ImaginaryTargetComponentRequests
       : public AZ::ComponentBus
   {
   public:

// EBusTraits overrides - Application is a singleton.
       // Only one component on an entity can implement the events.
       static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Single;

// Getter/Setter methods for ImaginaryTargetPosition.
       virtual AZ::Vector3 GetImaginaryTargetPosition() = 0;
       virtual void SetImaginaryTargetPosition(const AZ::Vector3& newPosition) = 0;
   };
   using ImaginaryTargetComponentRequestBus = AZ::EBus<ImaginaryTargetComponentRequests>;
   ```

1.

**Implement handlers in your component**

Inside your component, supply handlers for the setter and getter requests you declared back in the first step, like the sample that follows.

```
   class ImaginaryTargetComponent
       : public AzToolsFramework::Components::EditorComponentBase
       , public LmbrCentral::ImaginaryTargetComponentRequestBus::Handler
   {

public:
       AZ_EDITOR_COMPONENT(ImaginaryTargetComponent, "{4491D282-C120-4B2E-BC63-AC86296956A2}");

ImaginaryTargetComponent() : m_imaginaryPosition(.0f) {};

// ImaginaryTargetComponentRequestBus::Handler implementation.

// Implementations for Getter/Setter methods for ImaginaryTargetPosition.
       // Presumably these would be used for something useful; this example just
       // stores and returns the value.
       AZ::Vector3 GetImaginaryTargetPosition() override { return m_imaginaryPosition; }
       void SetImaginaryTargetPosition(const AZ::Vector3& newPosition) override { m_imaginaryPosition = newPosition; }

protected:
       // Required Reflect function.
       static void Reflect(AZ::ReflectContext* context);

private:
       AZ::Vector3 m_imaginaryPosition;
   };
   ```

1.

**Reflect your component**

Through the edit context and behavior contexts, reflect the component's class, its request event bus, and the setter and getter methods. The setter and getter methods you reflect here are what **Track View** calls to read and write the values of your animated property. On top of that, reflect a `VirtualProperty` declaration so that **Track View** knows your component supports animation.

```
   /*static*/ void ImaginaryTargetComponent::Reflect(AZ::ReflectContext* context)
   {
       AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(context);

if (serializeContext)
       {
           serializeContext->Class<ImaginaryTargetComponent, AzToolsFramework::Components::EditorComponentBase>()
               ->Version(0)
               ->Field("ImaginaryPosition", &ImaginaryTargetComponent::m_imaginaryPosition);

AZ::EditContext* editContext = serializeContext->GetEditContext();
           if (editContext)
           {
               editContext->Class<ImaginaryTargetComponent>("ImaginaryTarget", "A Code Sample enabling Track View Animation")
                   ->ClassElement(AZ::Edit::ClassElements::EditorData, "")
                       ->Attribute(AZ::Edit::Attributes::Category, "Game")
                       ->Attribute(AZ::Edit::Attributes::AppearsInAddComponentMenu, AZ_CRC("Game", 0x232b318c))
                   ->DataElement(0, &ImaginaryTargetComponent::m_imaginaryPosition, "Imaginary Target Pos", "Imaginary Target Position")
                   ;
           }
       }

AZ::BehaviorContext* behaviorContext = azrtti_cast<AZ::BehaviorContext*>(context);
       if (behaviorContext)
       {
           // Reflect the setter and getter methods and create a virtual property that refers to them.
           behaviorContext->EBus<ImaginaryTargetComponentRequestBus>("ImaginaryTargetRequestBus")
               ->Event("GetImaginaryTargetPosition", &ImaginaryTargetComponentRequestBus::Events::GetImaginaryTargetPosition)
               ->Event("SetImaginaryTargetPosition", &ImaginaryTargetComponentRequestBus::Events::SetImaginaryTargetPosition)
               ->VirtualProperty("ImaginaryPosition", "GetImaginaryTargetPosition", "SetImaginaryTargetPosition");

// Attach the "ImaginaryTargetRequestBus" EBus that you reflected to the behavior context of the ImaginaryTargetComponent class.
           behaviorContext->Class<ImaginaryTargetComponent>()->RequestBus("ImaginaryTargetRequestBus");
       }
   }
   ```

1.

**(Optional) Place Unit Attributes on Getters**

How the **Track View** interface presents itself hinges on the data type shared by the getter and setter. Because the earlier sample relies on `AZ::Vector3`, **Track View** builds a combined `x,y,z` track from that property. If instead the getter and setters worked with a `bool`, **Track View** would build a Boolean track. The type alone is enough for most animatable properties. In certain situations, though, you may need to assign units to a reflected property. Say your property's `AZ::Vector3` stands for a color: then you must attach an attribute to the reflection of the getter event, which tells **Track View** to bring up a color picker for that property. Given a property named `ImaginaryTargetColor` whose getter event is `GetImaginaryTargetColor`, write reflection code along these lines:

```
   ->Event("GetImaginaryTargetColor", &ImaginaryTargetComponentRequestBus::Events::GetImaginaryTargetColor)
       ->Attribute("Units", AZ::Edit::Attributes:: PropertyUnits8BitColor)
   ```

With that, **Track View** switches to a color track for the property, as shown in the image below.
![Color picker in Track View]

You will find additional units inside the file `dev\Code\Framework\AZCore\AZCore\Serialization\EditContextConstants.inl`. At Lumberyard release 1.8, the available units are these.

```
   const static AZ::Crc32 PropertyUnitsRadian = AZ_CRC("Radians");
   const static AZ::Crc32 PropertyUnits8BitColor = AZ_CRC("8BitColor");
   ```

For an angular parameter expressed in radians that you would like **Track View** to display as degrees in its interface, apply `AZ::Crc32 PropertyUnitsRadian`.

### Viewing the Result

At this point you can inspect how the example component and its property show up in both the **Entity Inspector** and the Track View.

In the **Entity Inspector** image that follows, `EditContext` reflection has surfaced the **ImaginaryTarget** component together with its **Imaginary Target Pos** property.

![ImaginaryTarget component in Entity Inspector]

In the **Track View** image that follows, `BehaviorContext` reflection has surfaced the **ImaginaryTarget** component along with the **ImaginaryPosition** track derived from the matching virtual property.

![ImaginaryTarget component in the Track View]

## Environment Probe

### Environment Probe

Reach for the **Environment Probe** component when you want a space to hit the right level of visual quality. These probes assist in working out accurate reflections, ambient diffuse values, particle diffuse values, and shadow colors.

To learn how to blend environment probes for a seamless transition, such as day shifting into night, see [Blending Environment Probes](level-blending-environment-probe.md).

These are the settings on the **Environment Probe** component:

**Visible**
Displays the light.

**On initially**
Sets whether the light starts out on at creation time.

### General Settings

These are the general settings:

**Color**
The color of the light.

**Diffuse multiplier**
Controls how strong the diffuse color is.

**Specular multiplier**
Controls how strong the specular brightness is.

### Environment Probe Settings

These are the environment probe settings:

**Area dimensions**
The effective area of the environment probe, given as width, height, and depth in meters.

**Sort priority**
The rendering priority number for the probe. Probes with lower numbers (such as **0** or **1**) draw over those with higher numbers (such as **100**).

**Resolution**
The cubemap resolution, in pixels, that this probe produces.

**Box projected**
Turns on box projection. The cubemap need not be regenerated for this.

**Box height**
How tall the box projection is.

**Box length**
How long the box projection is.

**Box width**
How wide the box projection is.

**Attenuation falloff**
The point at which the light starts to fall off. As an example, a value of 1.0 means the falloff begins at 1.0 meter.

### Options

These are the options:

**View distance multiplier**
Tunes the farthest view distance. As an example, **1.0** keeps the default and **1.1** reaches 10% beyond the default.

**Minimum spec**
The lowest specification setting at which this light turns on.

**Voxel GI mode**
How the light interacts with voxel global illumination (GI).

**Use VisArea**
The light responds to visible areas.

**Indoor only**
The light renders indoors only.

**Affects this area only**
The light reaches only the immediate area.

**Volumetric fog only**
The light reaches volumetric fog only.

**Volumetric fog**
The light reaches volumetric fog along with the surrounding area.

### Animation

These are the animation settings:

**Style**
Type a number to pick a preset light animation curve to play, as defined within the `Light.cfx` file. Allowed values run from **0** to **48**. The **40** to **48** range is also available for testing and debugging.

**Speed**
A multiple of the base animation rate. As an example, a value of **2.0** runs an animation at double speed.

**Phase**
The animation's starting offset, ranging from **0** to **1**. A value of **0.1** lands 10% into the animation. You might use this, for instance, to keep lights that share a scene and an animation from animating in lockstep.

### Cubemap Generation

These are the cubemap generation settings:

**Cubemap**
Choose **Generate** to build or rebuild a cubemap for this probe. This button stays active only while **Use customized cubemap** is cleared.
Choose **Reset** to reset a cubemap for this probe.

**View cubemap**
Shows a preview of the cubemap inside the viewport. This option is available only once a cubemap exists.

**Use customized cubemap**
When selected, you can point **Cubemap asset** at a custom cubemap. When cleared, a cubemap gets generated.

**Cubemap asset **
File path for the cubemap asset.

### Additional Resources

To learn more about the **Environment Probe** component, see the following:
+ [Intro to Environment Lighting]
+ [Getting Started: Using Lighting Tutorial (video)]

### EBus Request Bus Interface

Reach for the request functions below on the EBus interface to talk to the other components in your game.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

Common EBus functions are shared across all light components. For details, see [Light Components EBus Request Bus Interface](component-area-light.md#component-light-ebusrequest).
