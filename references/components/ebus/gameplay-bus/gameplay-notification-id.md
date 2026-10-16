# Gameplay Bus: Gameplay Bus, GameplayNotificationId, entityChannel, actionNameCrc, payloadType, GameplayNotifications

<a id="source-gameplay-bus"></a> <a id="source-gameplay-bus-1"></a> <a id="source-gameplaynotificationid"></a> <a id="source-entitychannel"></a> <a id="source-actionnamecrc"></a> <a id="source-payloadtype"></a> <a id="source-gameplaynotifications"></a>

This topic covers tools and features that are legacy. To keep using legacy tools in Lumberyard Editor, turn off the CryEntity Removal gem through the Project Configurator or from the command line. For more on legacy features, see the Lumberyard Legacy Reference.

The gameplay bus signals gameplay systems whenever an event happens. You can use it to pass contextual messages, in a generic and extensible way, among the visual scripting, scripting, and code portions of your game.

What the gameplay bus carries is an `AZStd::any` — a class that, through type erasure, can hold any C++ reflected type or any Lua primitive other than tables (string, number, Boolean, and so on). It builds in type-safety checks so it gives back the same type it was handed. From Lua, you can examine the type provided it's been exposed to the behavior context, using the `typeid()` function, which sits on top of the `AZ_RTTI` system.

**Example**

```
function MyComponent:OnEventBegin(param)
    if typeid(param) == typeid(Uuid) then
        -- param is a Uuid
    elseif typeid(param) == typeid(Vector3) then
        -- param is a Vector3
    end
end
```

### GameplayNotificationId

The gameplay bus uses `GameplayNotificationId` as its ID type. The syntax goes like this.

```
GameplayNotificationId(const AZ::EntityId& entityChannel, AZ::Crc32 actionNameCrc, const AZ::Uuid& payloadType)
```

Feed this function the `entityChannel`, `actionNameCrc`, and `payloadType` parameters and it builds a unique ID you can use to talk to the bus.

### entityChannel

As you author events, pick an entity channel ID that fits your game's context. Every component already knows about the two entity IDs below, either of which works as a channel, and neither needs an entity reference.

1. The component's own entity ID, fetched with `GetEntityId().`

1. The default `AZ::EntityId()`.

For talking straight to one specific entity, use `GetEntityId()`. For talking indirectly to a broad audience, use `AZ::EntityId()`.

### actionNameCrc

When building the ID, you can hand over `actionNameCrc` either as a string or as the `AZ::Crc32` of that string. It should name the event so that the event data has context.

### payloadType

The `payloadType` parameter names the type being sent or received. As of Lumberyard version 1.12 it's mandatory.

### GameplayNotifications

The `GameplayNotifications` class holds the gameplay bus type traits. It sets `GameplayNotificationId` as the bus ID and defines these events.

```
void OnEventBegin(const AZStd::any& value)
```

```
void OnEventUpdate(const AZStd::any& value)
```

```
void OnEventEnd(const AZStd::any& value)
```
