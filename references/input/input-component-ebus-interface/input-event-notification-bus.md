# Input Component EBus Interface: Input Component EBus Interface, Input Event Notification Bus

<a id="source-input-component-ebus-interface"></a> <a id="source-input-component-ebus-interface-1"></a> <a id="source-input-event-notification-bus"></a>

Input subcomponents are objects whose lifetime matches that of components, and they have to override `Activate` and `Deactivate`.

```
//////////////////////////////////////////////////////////////////////////
// InputSubComponent
void Activate(const AZ::InputEventNotificationId& channelId) override;
void Deactivate(const AZ::InputEventNotificationId& channelId) override;
```

The `GameplayNotificationBus` is what you use to work alongside the `InputSubComponent`. For details, see [GameplayNotifications](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-gameplay-bus.md#component-entity-system-gameplay-bus-gameplaynotifications).

Example Lua scripts and code live in the `lumberyard_version\dev\Gems\StartingPointInput\Assets\Scripts\Input` directory.

### Input Event Notification Bus

Reach for the notification functions below on the event notification bus interface to talk to the other components in your game.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

###

****

| Request Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| OnPressed | Sent when an input climbs past the threshold. | Float | None | Yes |
| OnHeld | Sent while an input keeps climbing past the threshold. | Float | None | Yes |
| OnReleased | Sent once an input drops back below the threshold. | Float | None | Yes |

**Example**

```
local held =
{
    Properties =
    {
        IncomingInputEventName = "",
        OutgoingGameplayEventName = "",
    },
}
 
function held:OnActivate()
    local inputBusId = InputEventNotificationId(self.Properties.IncomingInputEventName)
    self.inputBus = InputEventNotificationBus.Connect(self, inputBusId)
end
 
  
function held:OnHeld(floatValue)
    GameplayNotificationBus.Event.OnEventUpdating(GameplayNotificationId(self.entityId, self.Properties.OutgoingGameplayEventName), floatValue)
end
 
function held:OnReleased(floatValue)
    GameplayNotificationBus.Event.OnEventEnd(GameplayNotificationId(self.entityId, self.Properties.OutgoingGameplayEventName), floatValue)
end
 
function held:OnDeactivate()
    self.inputBus:Disconnect()
end
 
return held
```
