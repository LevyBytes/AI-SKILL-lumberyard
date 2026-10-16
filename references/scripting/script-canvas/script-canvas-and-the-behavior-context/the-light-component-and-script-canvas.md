# Script Canvas and the Behavior Context: The Light Component and Script Canvas

<a id="source-the-light-component-and-script-canvas"></a>

To help you better grasp how the behavior context and Script Canvas relate, this section looks at the rather simple Light component and shows how its behavior context reflection becomes Script Canvas nodes.

The Light component is what gives an entity a light. You shape that light by setting parameters like color, intensity, and radius, and you can switch the Light component on or off and react to those events as they happen.

Talking to an entity's Light component happens over two EBuses: `LightComponentRequestBus` and `LightComponentNotificationBus`.

A request bus offers methods you can call on an entity. When an entity carries a Light component, that component implements the behavior of the requests directed at it.

Here are some of the requests you can make on a Light Component. For the source code, see the file `dev\Gems\LmbrCentral\Code\include\LmbrCentral\Rendering\LightComponentBus.h`.

```
//! Turns light on. Returns true if the light was successfully turned on
virtual bool TurnOnLight() { return false; } 
//! Turns light off. Returns true if the light was successfully turned off
virtual bool TurnOffLight() { return false; } 
//! Toggles light state.
virtual void ToggleLight() {}
```

These requests belong to the `LightComponentRequestBus`, and their behavior is implemented by `LightComponent`.

For these requests to be usable from scripting, they have to be reflected to the behavior context, which happens in `LightComponent::Reflect`. The source code lives in the file `dev\Gems\LmbrCentral\Code\Source\Rendering\LightComponent.cpp`.

```
behaviorContext->EBus<LightComponentRequestBus>("Light", "LightComponentRequestBus")
    ->Attribute(AZ::Script::Attributes::Category, "Rendering")
    ->Event("TurnOn", &LightComponentRequestBus::Events::TurnOnLight, "TurnOnLight")
    ->Event("TurnOff", &LightComponentRequestBus::Events::TurnOffLight, "TurnOffLight")
    ->Event("Toggle", &LightComponentRequestBus::Events::ToggleLight, "ToggleLight");
```

When Script Canvas inspects the behavior context, it picks up these bindings and generates the matching nodes for you automatically.

Illustration: Light component nodes in Script Canvas ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-behavior-context.md)).

EBuses are what you use to talk to an entity's components, and reaching one calls for an address. Every component EBus derives from `AZ::ComponentBus`, which is addressed by an ID of type `AZ::EntityId`. That's why every node coming from a component EBus has an entry slot for an `EntityID`. Seeing `Self` in the `EntityID` field means the `EntityID` of the entity that owns the Script Canvas graph, though you can reassign that ID to another entity or even set it to an invalid entity ID.

Illustration: Self EntityID ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-behavior-context.md)).

`LightComponentNotificationBus` is the other bus the Light component reflects to the behavior context. The source code below also lives in the file `dev\Gems\LmbrCentral\Code\Source\Rendering\LightComponent.cpp`.

```
behaviorContext->EBus<LightComponentNotificationBus>("LightNotification", "LightComponentNotificationBus", "Notifications for the Light Components")
    ->Attribute(AZ::Script::Attributes::Category, "Rendering")
    ->Handler<BehaviorLightComponentNotificationBusHandler>();
```

Notification buses go by another name, *event handlers*. You put these event handlers on a component to react to the events that befall it. As part of reflecting to the behavior context, the code above states that the `BehaviorLightComponentNotificationBusHandler` handles events for the Light component.

The binding for the `BehaviorLightComponentNotificationBusHandler` appears in the code below, which defines two events, `LightTurnedOn` and `LightTurnedOff`.

```
class BehaviorLightComponentNotificationBusHandler : public LightComponentNotificationBus::Handler, public AZ::BehaviorEBusHandler
{
public:
    AZ_EBUS_BEHAVIOR_BINDER(BehaviorLightComponentNotificationBusHandler, "{969C5B17-10D1-41DB-8123-6664FA64B4E9}", AZ::SystemAllocator,
        LightTurnedOn, LightTurnedOff); 
    // Sent when the light is turned on.
    void LightTurnedOn() override
    {
        Call(FN_LightTurnedOn);
    } 
    // Sent when the light is turned off.
    void LightTurnedOff() override
    {
        Call(FN_LightTurnedOff);
    }
};
```

Script Canvas offers a node that opens up all of an EBus's events to you, so you can handle whichever ones interest you.

Illustration: Light notification bus ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-behavior-context.md)).


Prerequisites: [owning Script Canvas and the Behavior Context context](overview.md).
