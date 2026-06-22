# Using Script Events, Script Events Best Practices, Using Script Events In Lua, Using Script Events In Script Canvas ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Using Script Events; Script Events Best Practices; Using Script Events in Lua; Using Script Events in Script Canvas; Scripting in Amazon Lumberyard; Object serialization; Data types in serialized JSON.

## Using Script Events

### Using Script Events

Lumberyard's scripting model is built on event-driven thinking. Instead of reaching straight into an entity or its components for data, you pass information back and forth through events, keeping the parties loosely coupled and letting them act independently.

Scripts, much like entities and components, lean on events to talk to one another — and those are what we call script events.

You can author script events in either the Asset Editor or Lua, and the events you define are available to be sent or received from both Script Canvas and Lua. Within Script Canvas, dropping in nodes lets you send or receive script events. An event fired from Script Canvas can be picked up in Lua, and the reverse holds too: an event fired from Lua can be picked up in Script Canvas.

### Prerequisites

Script events require the **Script Events** gem to be turned on for your project. For guidance on turning gems on, see Enabling Gems.

**Topics**
+ Prerequisites
+ Creating Script Events in Script Canvas
+ Using Script Events in Script Canvas
+ Using Script Events in Lua
+ Script Events Best Practices

## Script Events Best Practices

### Script Events Best Practices

A handful of recommended approaches for working with script events follow.

### Ensure Entities are Activated Before Events are Sent

Firing events while entities are still activating can lead to results you didn't intend. Since there's no guaranteed order in which entities activate, an event sent mid-activation may never reach some of the entities that were supposed to handle it. Two events that fall foul of this ordering trap particularly often are **On Graph Start** along with **On Entity Activated**.

A reliable fix is to queue the message on the tick bus, which gives every entity that needs to listen for a given script event time to be ready before it arrives. In Script Canvas, one way to do this is to wire the **On Graph Start** node into a **Tick Delay** node. That delay buys enough time for every entity that might be connected to the script event to be in place when the message goes out.

### Be Aware of Script Event Asset Versioning

Since Script Events are assets you create yourself, trouble can arise when one that's already referenced by existing scripts or Script Canvas graphs gets changed.

**Note**
Script Canvas does validate Script Event versions for you. Edit a Script Event asset and Script Canvas refreshes the Script Event nodes pointing at it. Opening a graph that contains a modified Script Event flags the graph as modified; save the graph to bring its Script Event nodes up to the newest version.

### Prefer Script Events Over the Gameplay Notification Bus System

Set against the gameplay bus system, script events come out ahead on several counts. They:
+ Run off data rather than hand-coded wiring.
+ Cover a broader set of data types.
+ Cost you less upkeep over time.
+ Work equally well from Script Canvas and from Lua.

For all those reasons, script events are meant to replace the gameplay notification bus system, along with the related `GameplayNotificationBus` classes listed here:
+ `GameplayNotificationBus`
+ `GameplayNotificationId`
+ `BehaviorGameplayNotificationBusHandler`
+ `GameplayEventHandlerNode` (Legacy)

### Migrating to Script Events

Already relying on `GameplayNotificationBus` in your project? It can be reworked to run on script events.

**To move a project off `GameplayNotificationBus` and onto script events**

1. Build a fresh Script Event that handles the event messaging you need.

1. Track down which Script Canvas graphs or Lua scripts make use of `GameplayNotificationBus`.

1. Wherever the nodes or code lean on `GameplayNotificationBus`, replace them with a Script Event **Send** or a Script Event **Receive** instead.

## Using Script Events in Lua

### Using Script Events in Lua

Two Lua scripts can talk to each other over script events. A pair of sample scripts demonstrating exactly that ship in the `lumberyard_version\dev\Gems\ScriptEvents\Assets\Scripts\Example` directory, named `ScriptEvents_Addressable.lua` and `ScriptEvents_Broadcast.lua`. When an EBus carries an address, its events go to one particular address ID; events broadcast globally land at every address instead. For background, see Working with the Event Bus (EBus) system.

**ScriptEvents_Addressable.lua**
The `ScriptEvents_Addressable.lua` sample sets up a handler for a script event whose invocation depends on supplying an address. The method is broadcast, yet only handlers bound to the same address named in the event are able to run it.

**Example**

```
-- ScriptEvents_Addressable.lua
function ScriptTrace(txt)
    Debug.Log(txt)
end

function ScriptExpectTrue(condition, msg)

if (not condition) then
        ScriptTrace(msg)
    end

end

-- This example shows how to implement a handler for a Script Event that requires an address
-- in order for a handler to be invoked.
luaScriptEventWithId = {

-- This method will be broadcast, but only handlers connected to the matching address
    -- as the one specified in the event will invoke it.
    MethodWithId0 = function(self, param1, param2)
        ScriptTrace("Handler: " ..  tostring(param1) .. " " .. tostring(param2))

ScriptExpectTrue(typeid(param1) == typeid(0), "Type of param1 must be "..tostring(typeid(0)))
        ScriptExpectTrue(typeid(param2) == typeid(EntityId()), "Type of param2 must be "..tostring(typeid(EntityId())))
        ScriptExpectTrue(param1 == 1, "The first parameter must be 1")
        ScriptExpectTrue(param2 == EntityId(12345), "The received entity Id must match the one sent")

ScriptTrace("MethodWithId0 handled")

return true
    end,

MethodWithId1 = function(self)
        ScriptTrace("MethodWithId1 handled")
    end
}

-- "Script_Event" will be the name of the callable Script Event. It requires the address type to be a string.
local scriptEventDefinition = ScriptEvent("Script_Event", typeid("")) -- Event address is of string type

-- Define some methods for handlers to implement.
local method0 = scriptEventDefinition:AddMethod("MethodWithId0", typeid(false)) -- Return value is Boolean
method0:AddParameter("Param0", typeid(0))
method0:AddParameter("Param1", typeid(EntityId()))

-- NOTE: Types are specified using the typeid keyword with a VALUE of the type you want. For example, typeid("EntityId")
-- produces the type id for a string, not the EntityId type.

scriptEventDefinition:AddMethod("MethodWithId1") -- No return, no parameters.

-- After the Script Event is defined, call Register to enable it. Typically this should be done within the OnActivate method.
scriptEventDefinition:Register()

-- At this point, the script event is usable. Use the Script_Event.Connect method to connect a handler to it. The following example
-- uses luaScriptEventWithId as the handler that implements the methods defined earlier. Notice that the call connects using
-- the string "ScriptEventAddress" as the address for this event. Methods sent to a different address will not be handled by
-- this handler.
scriptEventHandler = Script_Event.Connect(luaScriptEventWithId, "ScriptEventAddress")

-- Now invoke the event and specify "ScriptEventAddress" as the address. The handler previously
-- connected will be able to handle this event.
local returnValue = Script_Event.Event.MethodWithId0("ScriptEventAddress", 1, EntityId(12345))

-- "Method0" should return true. Verify the result.
ScriptExpectTrue(returnValue, "Method0's return value must be true")

-- Finally, send MethodWithdId1. This method does not require any parameters, but does require the address.
Script_Event.Event.MethodWithId1("ScriptEventAddress")
```

**ScriptEvents_Broadcast.lua**
The `ScriptEvents_Broadcast.lua` sample sets up a handler for a broadcast script event. Broadcast script events declare no address type, so any handler is free to bind to them.

**Example**

```
-- ScriptEvents_Broadcast.lua
            function ScriptTrace(txt)
    Debug.Log(txt)
end

function ScriptExpectTrue(condition, msg)

if (not condition) then
        ScriptTrace(msg)
    end

end

-- This example shows how to implement a handler for a broadcast script event.
-- Because broadcast script events do not specify an address type, they can be handled
-- by simply connecting to them.
luaScriptEventBroadcast = {

-- The following method is called as a result of a broadcast call on the script event.
    BroadcastMethod0 = function(self, param1, param2)
        ScriptTrace("Handler: " ..  tostring(param1) .. " " .. tostring(param2))

ScriptExpectTrue(typeid(param1) == typeid(0), "Type of param1 must be "..tostring(typeid(0)))
        ScriptExpectTrue(typeid(param2) == typeid(EntityId()), "Type of param2 must be "..tostring(typeid(EntityId())))
        ScriptExpectTrue(param1 == 2, "The first parameter must be 2")
        ScriptExpectTrue(param2 == EntityId(23456), "The received entity Id must match the one sent")

ScriptTrace("BroadcastMethod0 Called")

return true
    end,

BroadcastMethod1 = function(self)
        ScriptTrace("BroadcastMethod1 Called")
    end
}

local scriptEventDefinition = ScriptEvent("Script_Broadcast") -- Script_Broadcast is the name of the callable script event.

-- Define methods for Script_Broadcast
local method0 = scriptEventDefinition:AddMethod("BroadcastMethod0", typeid(false)) -- To add a method, provide a method name and an optional return type.
method0:AddParameter("Param0", typeid(0))
method0:AddParameter("Param1", typeid(EntityId()))

-- NOTE: Types are specified using the typeid keyword with a VALUE of the type you want. For example, typeid("EntityId")
-- produces the type id for a string, not the EntityId type.

scriptEventDefinition:AddMethod("BroadcastMethod1")

-- After the Script Event is defined, call Register to enable it. Typically this should be done within the OnActivate method.
scriptEventDefinition:Register()

-- At this point, the script event is usable. Use the Script_Broadcast.Connect method to connect a handler to it. The following example
-- uses luaScriptEventWithId as the handler that implements the methods defined earlier.
scriptEventHandler = Script_Broadcast.Connect(luaScriptEventBroadcast)

-- To test the event, broadcast BroadcastMethod0. As defined, the method expects two parameters and returns a Boolean value.
local returnValue = Script_Broadcast.Broadcast.BroadcastMethod0(2, EntityId(23456))

-- BroadcastMethod0 should return true. Verify the result.
ScriptExpectTrue(returnValue, "BroadcastMethod0's return value must be true")

-- To broadcast an event without a return or parameters, invoke BroadcastMethod1.
Script_Broadcast.Broadcast.BroadcastMethod1()
```

## Using Script Events in Script Canvas

### Using Script Events in Script Canvas

Because Script Canvas watches for and picks up script event assets, any script event you define becomes usable there right away.

### Script Events in the Node Palette

By default, your script event assets show up under the **Script Events** category of the Script Canvas editor **Node Palette**.

**Note**
Want a different category name? Within the Asset Editor, pull up the script event's asset definition and edit its `Category` property.

### Sending Events

Dropping a **Send** *method_name* node into a Script Canvas graph is how you fire an event.

**To send an event**

1. Drag the method you'd like to send and drop it onto the Script Canvas graph.

1. From the context menu, pick **Send** *method_name*.

A send node for that method shows up on the graph.

1. Wire this node into the relevant logic and data inputs. As the Script Canvas graph runs, the event travels to whatever entities or systems the node connects to.

### Handling Events

Dropping a **Receive** *method_name* node into a Script Canvas graph is how you handle an event.

**To handle an event**

1. Drag a script event method onto the canvas and drop it there.

1. From the context menu, pick **Receive** *method_name*.

A handler node for that method shows up on the graph.

1. Wire your event-handling logic into the node's **Out** pin.

1. Connect the data pin wherever needed.

## Scripting in Amazon Lumberyard

### Scripting in Amazon Lumberyard

For automating gameplay, Lumberyard ships two scripting technologies: Script Canvas and Lua.

**Script Canvas**
This is a visual scripting environment for authoring game logic and behaviors with no code at all. Working in the **Script Canvas** editor, you place, wire together, and reposition graphical nodes that lay out the flow of your logic visually.
For more information, see Creating Gameplay with Script Canvas.

**Lua**
A fast, lightweight, embeddable scripting language with plenty of power. Because Lua lets you apply edits on the spot without recompiling source, it speeds up iteration on your game project.
For more information, see Writing Lua Scripts.

The behavior context is what surfaces Lumberyard's functionality to both Script Canvas and Lua. For more information, see Behavior Context.

**Topics**
+ Creating Gameplay with Script Canvas
+ Writing Lua Scripts
+ Using Script Events

## Object serialization

### Object serialization

Object serialization in the Lumberyard engine lets you keep objects around between sessions, ship them across to other clients, or move them back and forth between the editor and the engine. Its JSON-based system aims to stay readable and editable by people, whereas its XML system underpins a lot of the existing Lumberyard tooling. There's also a binary serialization path that the Asset Processor uses behind the scenes.

This part of the documentation shows you how to register classes and enums so they can be serialized, and how to work with the JSON serializers. For XML serialization aimed at Lumberyard tools, see Serialization Context and Reflecting a Component for Serialization and Editing.

## Data types in serialized JSON

### Data types in serialized JSON

Beyond the primitive C++ types that line up one-to-one with JSON types, Lumberyard can serialize a wide range of `AZStd` library objects. The JSON that comes out — and the objects you get back on deserialization — is fully deterministic given the right C++ type. For some background on how members get registered and how the reflection system works out their types, see JSON serialization.

Use this topic as a reference for which types Lumberyard serialization and deserialization handle, how the serializer maps each one by default, and how JSON types are coerced back into C++ types.

### Primitives

Serialization works with these primitive types: *booleans*, *integers*, *floating point numbers*, and *strings*. Each of these C++ types lines up naturally with JSON's native boolean, number, and string types. On the string side, only `AZstd::string` and `OSString` are supported for serialization.

You can deserialize from any primitive JSON type into these C++ types in the following way:

**Basic type mappings**

| C++ Type | JSON boolean | JSON number | JSON string |
| --- | --- | --- | --- |
| bool | Direct mapping. | 0 maps to false, all other values are true. | Case-insensitive comparison against "true" and "false" to map to the respective C++ values. |
| Integer types | True maps to 1, False to 0. | Direct mapping, where floating point values are truncated. | Tries to extract a 64-bit integer and convert to the target integer type. |
| Floating point types | True maps to 1, False to 0. | Direct mapping. | Tries to extract a 64-bit floating point and convert it to the target type. |
| Strings (AZstd::string and OSString only) | True is converted to "True", and False to "False". | String representation of the number. | Direct mapping. |

### Pointers

Pointer and smart-pointer types serialize out as the JSON value of whatever they point at, obeying every rule that governs that pointed-to type. Where the target is a C++ object, that object's class has to be registered with the serialization context in play. Most types serialize cleanly without any metadata, but derived classes get an extra `$type` key written into the JSON object carrying the class name. When the class name might collide, you can fall back on fully namespaced names or the class' UUID from the Lumberyard runtime.

During deserialization, the `$type` value serves as a hint for picking which object to rebuild when that's needed; otherwise the engine just looks at the member's C++ type. Deserialization runs member by member, applying the field mapping registered with the serialization context to line up JSON object keys with C++ members.

### Enums

An enum has to be registered against the very same serialization context that its owning class uses. The shape of each serialized (and deserialized) enum value follows directly from the way you registered the enum.
+ **Enum value matches the value of a registered field** – it goes out as a string holding that field's name.
+ **Enum value can't be represented as ORed registered values** – it goes out as a plain integer instead.
+ **Enum value can be represented as ORed registered values** – it goes out as an array of the field-name strings that were ORed to build it.
+ **Enum value can be represented as a mix of ORed registered values and unregistered values** – it goes out as an array mixing the relevant field-name strings with one integer; OR all of those together and you get back the original value.

**Example Serializing an enum**
A compact example makes these rules clearest: below is an enum definition, how it's registered with the serialization context, and the serialized output for a variety of values.

```
enum ExampleEnum : uint8_t
{
    Flag1 = 1,
    Flag2 = 2,
    Flag3 = 4,
    Flag4 = 8,
    Flag5 = Flag2 | Flag3
}

//------

// Registration with SerializedContext
serializeContext->Enum<ExampleEnum>()
    ->Value("Flag1", ExampleEnum::Flag1)
    ->Value("Flag2", ExampleEnum::Flag2)
    ->Value("Flag4", ExampleEnum::Flag4)
    ->Value("Flag2Flag3Combo", ExampleEnum::Flag5)

//------

// ExampleEnum initialization with int
ExampleEnum(0) // Serializes as 0
ExampleEnum(1) // Serializes as "Flag1"
ExampleEnum(-1) // Serializes as 255
ExampleEnum(10) // Serializes as ["Flag2", "Flag4"]

// Declared ExampleEnum values
ExampleEnum::Flag1 // Serializes as "Flag1"
ExampleEnum::Flag3 // Serializes as 4
ExampleEnum::Flag5 // Serializes as "Flag2Flag3Combo"

// ORed together values
ExampleEnum::Flag1 | ExampleEnum::Flag4 // Serializes as ["Flag1", "Flag4"]
ExampleEnum::Flag2 | ExampleEnum::Flag3 // Serializes as "Flag2Flag3Combo"
ExampleEnum::Flag1 | ExampleEnum::Flag3 // Serializes as ["Flag1", 4]
ExampleEnum::Flag2 | ExampleEnum::Flag3 | ExampleEnum::Flag1 // Serializes as ["Flag1", "Flag2Flag3Combo"]
ExampleEnum::Flag4 | 16 // Serializes as ["Flag4", 16]
```

Deserialization simply reverses these outputs. A string is first checked against the field names, and on a match the enum takes that field's value; failing that, the engine tries to convert the string into an integer. For arrays, each element is resolved to either an enum field or an integer, and those resolved pieces are ORed together to give the final deserialized value.

### Vectors

You can serialize 2D, 3D, and 4D vectors. An N-dimensional vector serializes to a JSON array of N floating point numbers ordered as X, Y, Z, and W.

On the way back in, a vector can be read from an array of any length, though only as many elements as the target type holds get consumed. When the array is shorter than the vector type, the leftover vector components default to 0. Each array element follows the deserialization rules for the vector elements' C++ floating point type. Vectors can also come from JSON objects, whose keys match the vector component names in a case-insensitive comparison; any other keys are skipped, and components whose keys are absent fall back to the default.

### Containers

A spread of `AZStd` containers can be serialized: the *array*, *vector*, *list*, *set*, *map*, and *tuple* types are all covered.

### Array types

These types serialize to JSON arrays:
+ `AZStd::array`
+ `AZStd::fixed_vector`
+ `AZStd::forward_list`
+ `AZStd::list`
+ `AZStd::vector`
+ `AZStd::pair`
+ `AZStd::tuple`
+ `AZStd::set` - Values in the serialized array are sorted
+ `AZStd::unordered_set` - Values in the serialized array are sorted

Reading a JSON array back into a C++ array, list, vector, set, pair, or tuple is a straight element-for-element conversion. Each array element gets coerced into the target container's value type per the rest of the JSON deserialization rules. Where elements are missing, the container's value type default fills in; where there are extras, they're dropped. Hand any of these C++ types something that isn't a JSON array and deserialization fails with a conversion error.

### Map types

How map types (`AZStd::map`, `AZStd::unordered_map`, `AZStd::unordered_multimap`) serialize hinges on the type of their keys. A map keyed by a serializable string type (`AZStd::string` or `OSString`) serializes straight to a JSON object whose key/value pairs match. Any other key type sends the map to a JSON array in which each element is one key/value pair. For instance, the map `AZStd::map<uint8_t,uint8_t> = {0:1, 2:3}` serializes to the JSON array `[{"Key": 0, "Value": 1}, {"Key": 2, "Value": 3}]`.

### Miscellaneous types

JSON serialization covers two more internal types: *UUID* and *color*.

`AZ::Uuid` values become JSON strings via `AZ::Uuid::ToString()`, and those strings turn back into UUIDs through `AZ::Uuid::CreateString()`.

Color types serialize to JSON arrays of 3 float values for RGB and 4 for RGBA. A JSON array of 3 or 4 values deserializes straight back to RGB or RGBA, but a color can come from a JSON object too. For that, the object must carry exactly one key from the names below, paired with a value of the matching type.

**Color deserialization from JSON objects**

| Key | Value type | Example |
| --- | --- | --- |
| RGB | Array of 3 floating point elements. | { "RGB" : [1.0, 0.3, 0.2] } |
| RGBA | Array of 4 floating point elements. | { "RGBA" : [1.0, 0.3, 0.2, 0.8] } |
| RGB8 | Array of 3 integer elements with values in the range [0, 255]. | { "RGB8" : [255, 77, 51] } |
| RGBA8 | Array of 4 integer elements with values in the range [0, 255]. | { "RGBA8" : [255, 77, 51, 204] } |
| HEX | A string containing 3 8-bit hex values representing the colors. | { "HEX" : "FF4D33" } |
| HEXA | A string containing 4 8-bit hex values representing the colors and alpha channel. | { "HEXA" : "FF4D33CC" } |

## See also

- [Serialization Context](serialization-context.md)
