# Object Serialization To Json Format, Serialize And Deserialize Json Objects, Register Objects For Serialization, Console Variables For Color Charts ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Object serialization to JSON format; Serialize and deserialize JSON objects; Register objects for serialization; Console Variables for Color Charts; Set Color Chart; Set Moon Latitude; Set Moon Longitude; Set Skybox Angle; Set Skybox Stretch.

## Object serialization to JSON format

### Object serialization to JSON format

As of Lumberyard 1.25, objects can be written out to the JSON format. JSON is machine-readable yet still built to be straightforward for people to read and edit, which lets contributors tweak small bits of data without reaching for specialized tools or a detailed XML schema. On top of that, robust and easy JSON support across many programming languages makes it simple to build the build and design tools your project needs outside the Lumberyard editor.

Within Lumberyard, going the JSON serialization route brings these upsides as well:
+ **Minimal serialization** – Only the data that actually pertains to the object gets written; defaults and anything recoverable at runtime are left out. That keeps objects smaller and hand-editing simpler.
+ **Best-effort deserialization** – Pairing with the minimal output, the engine applies as much of the data as it can on the way back in. A field missing from the JSON falls back to a default, and JSON fields the object doesn't recognize are ignored. That makes JSON less error-prone than XML and its rigid structure.
+ **Forgiving** – Thanks to JSON's leniency, serialization and deserialization can carry on even when they hit missing data, emitting a warning (and reporting an error if you ask for one). The same applies to Lumberyard-specific types such as vectors: a 3D vector carrying a stray 4th coordinate just has it ignored and a warning logged. That makes manual edits and custom tooling far safer.
+ **Easier to use with source control** – Merging XML, or getting a legible diff out of it, is something version-control tools tend to handle poorly. Because JSON is flexible and compact, your versioning setup treats its files much the way it treats ordinary text.

This portion of the documentation walks through serializing and deserializing data as JSON, and how Lumberyard's data types map onto JSON's.

**Topics**
+ Serialize and deserialize JSON objects
+ Data types in serialized JSON

## Serialize and deserialize JSON objects

### Serialize and deserialize JSON objects

After a class has been registered with a serialization context, instances of it can be serialized and deserialized. The `AZ::JsonSerialization::Store()` function writes objects out to JSON, and `AZ::JsonSerialization::Load()` reads them back.

This article provides reference material for those methods, examples of putting serialization and deserialization to use, and guidance on reading the serializer's result codes. To see how particular types serialize, refer to Data types in serialized JSON.

### Serialization

The `static AZ::JsonSerialization::Store()` method handles serialization into JSON. It comes in several overloads, picked according to how you'd like the object serialized and what's known at serialization time. Unless told otherwise, it uses the global serialization context.

### `AZ::JsonSerialization::Store()` overloads

`template<typename T> static AZ::JsonSerializationResult::ResultCode AZ::JsonSerialization::Store(rapidjson::Value& output, rapidjson::Document::AllocatorType& allocator, const T& object, AZ::JsonSerializerSettings settings = AZ::JsonSerializerSettings{});`
+ `output` – The RapidJSON document or value to write to. Pass the right value to serialize an object at any chosen spot within a JSON document.
+ `allocator` – RapidJSON's allocator for memory.
+ `object` – Whatever object you're serializing. Its class has to be registered with the serialization context you supply.

At serialization time, a second `T` is built through the default constructor (where that's possible) to supply default values.
+ `settings` – Knobs for steering the serialization. Leave it out and the defaults apply.

`template<typename T> static AZ::JsonSerializationResult::ResultCode AZ::JsonSerialization::Store(rapidjson::Value& output, rapidjson::Document::AllocatorType& allocator, const T& object, const T& defaultObject, AZ::JsonSerializerSettings settings = AZ::JsonSerializerSettings{});`
+ `output` – The RapidJSON document or value to write to. Pass the right value to serialize an object at any chosen spot within a JSON document.
+ `allocator` – RapidJSON's allocator for memory.
+ `object` – Whatever object you're serializing. Its class has to be registered with the serialization context you supply.
+ `defaultObject` - An object whose values stand in as the defaults while serializing. Every member of `object` whose value differs from `defaultObject` is guaranteed to be written out.
+ `settings` – Knobs for steering the serialization. Leave it out and the defaults apply, except that defaults do get written to the output.

`static AZ::JsonSerializationResult::ResultCode AZ::JsonSerialization::Store(rapidjson::Value& output, rapidjson::Document::AllocatorType& allocator, const void* object, const void* defaultObject, const AZ::Uuid& objectType, AZ::JsonSerializerSettings settings = AZ::JsonSerializerSettings{});`
+ `output` – The RapidJSON document or value to write to. Pass the right value to serialize an object at any chosen spot within a JSON document.
+ `allocator` – RapidJSON's allocator for memory.
+ `object` – The thing being serialized, handed over as anonymous data.
+ `defaultObject` - An object whose values stand in as the defaults while serializing. Every member of `object` whose value differs from `defaultObject` is guaranteed to be written out. Pass a null pointer for the default object and a temporary default may be spun up during serialization.
+ `objectType` - Within the Lumberyard runtime, the UUID that's registered for the supplied `object`'s class. Whatever class this UUID points to must be registered with the serialization context you provide.
+ `settings` – Knobs for steering the serialization. Leave it out and the defaults apply, except that defaults get written to the output as long as `defaultObject` isn't null.

### `AZ::JsonSerializerSettings`

You steer how the `AZ::JsonSerialization::Store()` methods behave by passing an `AZ::JsonSerializerSettings` instance as the `settings` argument.

`bool m_keepDefaults`
When `true`, defaults are written into the JSON value during serialization.
*Default*: `false`

`AZ::SerializeContext* m_serializeContext`
The serialization context consulted for how to serialize the supplied object.
*Default*: Pulled from the `ComponentApplicationBus` event bus — the global serialization context.

`AZ::JsonSerializationResult::JsonIssueCallback m_reporting`
A callback fired whenever serialization hits an error. It can't reach the object being serialized or the JSON value under construction, but it's useful for adjusting result codes.
*Default*: The stock issue reporter — it logs whatever warnings and errors come up while serializing.

`AZ::JsonRegistrationContext* m_registrationContext`
The registration context for JSON. Want to wire up a custom JSON context? The source code has worked examples.
*Default*: The engine-wide registration context, pulled off the event bus.

**Example Serialization example**
Here's a brief example of serializing a simple class; the steps for registering the class with the serialization context are left out.

```
class SerializableClass
{
    double  m_var1;
    int     m_var2;
}

// ... Register with serialization context

SerializableClass instance;
instance.m_var1 = 42.0;
instance.m_var2 = 88;

rapidjson::Document document;
AZ::JsonSerializationResult::ResultCode result = AZ::JsonSerialization::Store(document, document.GetAllocator(), instance);
if (result.GetProcessing() == AZ::JsonSerializationResult::Processing::Halted)
{
    AZ_Warning("Serialization", false,
        "Unable to fully serialize SerializableClass to json because %s.",
        result.ToString().c_str());
}

rapidjson::StringBuffer buffer;
rapidjson::Writer<decltype(buffer)> writer(buffer);
document.Accept(writer);
AZ_TracePrintf("Serialization", "SerializableClass as Json:\n%s", buffer.GetString());
```

### Deserialization

The `static AZ::JsonSerialization::Load()` method reads JSON back into an object. Two overloads exist — one for when you already have an instance of the deserialized type on hand, and another that works through `void*` plus RTTI information.

### `AZ::JsonSerialization::Load()` overloads

`template<typename T> static AZ::JsonSerializationResult::ResultCode AZ::JsonSerialization::Load(T& object, const rapidjson::Value& root, AZ::JsonDeserializerSettings settings = AZ::JsonDeserializerSettings{});`
+ `object` - Where the loaded data ends up.
+ `root` - The top of the JSON tree you're reading from. Usually that's a whole JSON document, though any JSON value that deserializes cleanly into type `T` works too.
+ `settings` - Knobs for steering how deserialization runs.

`static AZ::JsonSerializationResult::ResultCode AZ::JsonSerialization::Load(void* object, const AZ::Uuid& objectType, const rapidjson::Value& root, AZ::JsonDeserializerSettings settings = AZ::JsonDeserializerSettings{});`
+ `object` - A pointer to memory allocated as an object matching the type registered for `objectType`.
+ `objectType` - Within the Lumberyard runtime, the UUID standing in for the class of the supplied `object`. Whatever class that UUID denotes has to be registered with the serialization context you provide.
+ `root` - The top of the JSON tree you're reading from. Usually that's a whole JSON document, though any JSON value that deserializes cleanly into the type `objectType` names works too.
+ `settings` - Knobs for steering how deserialization runs.

### `AZ::JsonDeserializerSettings`

You steer how the `AZ::JsonSerialization::Load()` methods behave by passing an `AZ::JsonDeserializerSettings` instance as the `settings` argument.

`bool m_clearContainers`
When `true`, the target `object`'s container members are emptied before deserialization gets under way. The option does nothing for classes whose layout is fixed.
*Default*: `false`

`AZ::SerializeContext* m_serializeContext`
The serialization context consulted for how to deserialize into the object.
*Default*: Fetched off the `ComponentApplicationBus` event bus — the engine-wide serialization context.

`AZ::JsonSerializationResult::JsonIssueCallback m_reporting`
A callback fired whenever deserialization hits an error. It can't reach the object being serialized or the JSON value under construction, but it's useful for adjusting result codes.
*Default*: The stock issue reporter — it logs whatever warnings and errors crop up while deserializing.

`AZ::JsonRegistrationContext* m_registrationContext`
The JSON-side registration context. To set up a custom JSON context, look to the source code for examples.
*Default*: Retrieved off the event bus — the engine-wide registration context.

**Example Deserialization example**
A short example of deserializing follows; the parts about loading the JSON into memory and registering with the serialization context are left out.

```
rapidjson::Document document;
// ...read json document from file.

SerializableClass instance;
AZ::JsonSerializationResult::ResultCode result = AZ::JsonSerialization::Load(instance, document);
if (result.GetProcessing() == AZ::JsonSerializationResult::Processing::Halted)
{
    AZ_Warning("Deserialization", false,
        "Unable to fully deserialize SerializableClass from json because %s.",
        result.ToString().c_str());
}
```

### Result codes

To flag errors, warnings, and successful serialization or deserialization, the JSON serializer hands back an `AZ::JsonSerializationResult::ResultCode`. Each result code splits into three pieces — task, processing result, and final outcome — which you read with the `GetTask()`, `GetProcessing()`, and `GetOutcome()` methods respectively. Begin by inspecting the processing to learn whether the task wrapped up cleanly or ran into an error. For anything other than `Success`, the task tells you where in processing the trouble surfaced, and the outcome tells you why it failed.

To turn serialization results into a string, call `AZ::JsonSerializationResult::ResultCode::AppendToString()` and `AZ::JsonSerializationResult::ResultCode::ToString()`, or `AZ::JsonSerializationResult::ResultCode::ToOSString()`.

**Processing results**

`Completed`
Processing completed successfully.

`Altered`
Processing wrapped up after running into an error, and since recovery kicked in, the input and output may not line up exactly.

`PartialAlter`
Processing wrapped up after several errors, recovering by applying more than one alteration along the way.

`Halted`
Processing failed and couldn't finish, signaling an unrecoverable error or some other grave failure.

**Tasks**

`RetrieveInfo`
Pulling information out of the system, such as querying a serialization context.

`CreateDefault`
Building a default instance to furnish default values during processing.

`Convert`
Converting between value types.

`Clear`
Wiping out a field or value.

`ReadField`
Reading a field out of JSON to set an object value.

`WriteValue`
Writing an object value out to a JSON field.

`Merge`
Merging a pair of JSON values or documents.

`CreatePatch`
Building a patch that turns one JSON value into another.

**Outcomes**

`Success`
The task ran through to a clean finish.

`Skipped`
The task passed over a field or value.

`PartialSkip`
The task passed over one or more fields while working through a JSON object or array.

`DefaultsUsed`
The task finished relying solely on default values.

`PartialDefaults`
The task finished using defaults for a portion of the values.

`Unavailable`
The task reached for space that wasn't available.

`Unsupported`
An action the task doesn't support was requested mid-task.

`TypeMismatch`
The source and target had nothing in common, so no type conversion was possible.

`TestFailed`
A test check against a value didn't pass.

`Missing`
A field or value that was required wasn't there.

`Invalid`
A field or element held an invalid value.

`Unknown`
Something the system couldn't make sense of came up mid-task.

`Catastrophic`
Some unidentifiable, unknown catastrophic failure hit while the task was running.

## Register objects for serialization

### Register objects for serialization

In Lumberyard, you serialize by registering classes with a *serialization context*, which takes what you give it about a class and leans on reflection to figure out which members to emit and what their types are. The `AZ::SerializeContext` class drives all of this; it's declared in `AZCore/Serialization/SerializeContext.h` within the `AzCore` library.

For serialization you supply an `AZ::ReflectContext` instance that AzCore's reflection system can safely cast over to an `AZ::SerializeContext`. There's a globally managed serialization context inside the Lumberyard engine, which you reach through the `AZComponentApplicationBus`.

```
AZ::SerializeContext* serializeContext = nullptr;
AZ::ComponentApplicationBus::BroadcastResult(serializeContext, &AZ::ComponentApplicationBus::Events::GetSerializeContext);
```

**Warning**
With the global serialization context, restrict object registration to a `Reflect` function call. Doing it anywhere else risks race conditions. Should you need to register at some other moment, use a custom serialization context instead.

### Register classes

You register a class on a serialization context with `AZ::SerializeContext::Class<T>()`, where the type `T` picks out which class to register. To be serializable, the class **must** either be an `AzTypeInfo` specialization registered through the `AZ_TYPE_INFO_SPECIALIZE()` macro, or carry RTTI information supplied by the `AZ_RTTI` macro. The `AZ::SerializeContext::Class<T>()` call returns an `AZ::SerializeContext::ClassBuilder` object, which holds the class' version and field information.

### `AZ::SerializeContext::ClassBuilder`

`Version(unsigned int version, VersionConverter converter = nullptr)`
Sets version information for the serialization.
+ `version` – The version of the class. Whenever the internal structure of the class changes, the version should be updated.
+ `converter` – Converter function which translates older versions of the class to the provided `version`.

`template<class ClassType, class FieldType> Field(const char* name, FieldType ClassType::* address, AZStd::initializer_list<AttributePair> attrbuteIds = {})`
Tags a field in a class for storage.
+ `name` - The name to store the field as. Field names for the same class must be unique. Matching the member name isn't required.
+ `address` - The address of the field to store, as a pointer to member or offset from the start of an instance of `ClassType`. If a pointer to member is used, all type information is inferred.
+ `attributeIds` - Associate other attribute objects with this field.

`template<class ClassType, class BaseType, class FieldType> FieldFromBase(const char* name, FieldType BaseType:* address)`
Create a field from a base class member. This can be used if you want to serialize a base class member without registering and serializing a whole base class, to decouple the serialized class from its base.
+ `name` - The name to store the field as. Field names for the same class must be unique. Matching the member name isn't required.
+ `address` - The address of the field to store, as a pointer to member or offset from the start of an instance of `BaseType`. If a pointer to member is used, all type information is inferred.

**Example Registering a class for serialization**
The snippet below, drawn from Lumberyard's Asset Processor code, shows one way to register a class for serialization.

```
if (AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(context))
{
    serializeContext->Class<AssetBuilderDesc>()
        ->Version(2)
        ->Field("Flags", &AssetBuilderDesc::m_flags)
        ->Field("Name", &AssetBuilderDesc::m_name)
        ->Field("Patterns", &AssetBuilderDesc::m_patterns)
        ->Field("BusId", &AssetBuilderDesc::m_busId)
        ->Field("Version", &AssetBuilderDesc::m_version)
        ->Field("AnalysisFingerprint", &AssetBuilderDesc::m_analysisFingerprint);
}
```

### Register enums

You register an enum on a serialization context with `AZ::SerializeContext::Enum<T>()`, where the type `T` picks out which enum to register. To be serializable, the enum **must** be an `AzTypeInfo` specialization set up through the `AZ_TYPE_INFO_SPECIALIZE()` macro. The `AZ::SerializeContext::Enum<T>()` call returns an `AZ::SerializeContext::EnumBuilder` object, which holds the enum's version and value information.

### `AZ::SerializeContext::EnumBuilder`

`Version(unsigned int version, VersionConverter converter = nullptr)`
Sets version information for the serialization.
+ `version` – The version of the enum. Unlike classes, this doesn't need to change whenever an enum's definition is updated, and is mostly for conversion purposes.
+ `converter` – Converter function which translates older versions of the enum to the provided `version`.

`template<class EnumType> Value(const char* name, EnumType value)`
Tags an enum value for serialization as part of the enum's information.
+ `name` - The name to store the value as. Field names for the same enum must be unique. Matching the internal value name isn't required.
+ `value` - The associated value to store for the enum. If this is a value associated with the enum, all type information is inferred.

**Important**
Whenever a class member you're serializing is itself an enum type, that enum **must** already have its own registration in place.

**Example Registering an enum for serialization**
What follows is a sample enum declaration alongside a brief function you can call to register it with the serialization system.

```
enum ExampleEnum : uint8_t
{
    BaseValue   = 0,
    Flag1       = 0x1,
    Flag2       = 0x2,
    Flag3       = 0x4,
    Flag4       = 0x8
}

// AzTypeInfo must be set from within the AZ namespace
namespace AZ
{
    AZ_TYPE_INFO_SPECIALIZE(ExampleEnum, "{7ebef8a5-b40d-4a9a-8511-162da1dc02f0}");
}

void registerEnum(AZ::SerializeContext* context)
{
    if (AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(context))
    {
        context->Enum<ExampleEnum>()
            ->Value("Base", ExampleEnum::BaseValue)
            ->Value("Flag1", ExampleEnum::Flag1)
            ->Value("Flag2", ExampleEnum::Flag2)
            ->Value("Flag3", ExampleEnum::Flag3)
            ->Value("Flag4", ExampleEnum::Flag4)
    }
}
```

## Console Variables for Color Charts

### Console Variables for Color Charts

When you're dealing with color charts, the console variables listed here are worth knowing. For more information, see Using the Console Window.

| Console Variable | Description | Valid Values |
| --- | --- | --- |
| r_ColorGrading | Enables color grading. | `0` = Off `1` = On (default) |
| r_ColorGradingCharts | Enables color grading with color charts. | `0` = Off `1` = On (default) |
| r_ColorGradingChartsCache | Enables cache updates for the color grading charts. | `0` = Always update. `1` = Update every other frame. `2` = Update every two frames. `3` = Update every three frames. `4` = Update every four frames (default). |
| r_ColorGradingFilters | Enables color grading for filters. | `0` = Off `1` = On (default) |
| r_ColorGradingLevels | Enables color grading for levels. | `0` = Off `1` = On (default) |
| r_ColorGradingSelectiveColor | Enables color grading for the selected color. | `0` = Off `1` = On (default) |

## Set Color Chart

### Set Color Chart

Applies a color chart texture for color grading.

**Note**
The very first time you call this node, give it a default color chart or the fade won't behave; the **Set Color Chart** node treats that color chart as the starting point it fades from into the next one. Without a default color chart to fade out of, the node jumps straight to the first color chart no matter what fade time you set.
For an example script, see Example Set Color Chart Script.

**Contents**
+ Inputs
+ Creating a Color Chart
+ Console Variables for Color Charts

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Texture Name | String | The name of a color chart texture. For more information, see Finding the Texture Name. |
| Fade Time | Number | Number of seconds to fade into the color grading. |

## Set Moon Latitude

### Set Moon Latitude

Positions the moon at a given latitude in the sky.

**Contents**
+ Inputs
+ Outputs

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Latitude | Number | Moon latitude value to specify. |
| Force Update | Boolean | Forces an immediate update of the entire sky. Use this parameter to make sudden changes to the moon position. For more information, see Environment Nodes. |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Set Moon Longitude

### Set Moon Longitude

Positions the moon at a given longitude in the sky.

**Contents**
+ Inputs
+ Outputs

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Longitude | Number | Moon longitude value to specify. |
| Force Update | Boolean | Forces an immediate update of the entire sky. Use this parameter to make sudden changes to the moon position. For more information, see Environment Nodes. |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Set Skybox Angle

### Set Skybox Angle

Spins the skybox to a chosen rotation angle, turning it about the z-axis.

For more information, see Creating Static Skyboxes.

**Contents**
+ Inputs
+ Outputs

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Angle | Number | Rotation angles in degrees. |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Set Skybox Stretch

### Set Skybox Stretch

Dials in the stretch factor that governs how far the skybox stretches up and down. The more you stretch it, the lower the horizon line sits.

**Contents**
+ Inputs
+ Outputs

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Amount | Number | Vertical stretch factor. A value of `0` does not stretch the skybox. Specify a higher value to lower the horizon line. Default value: `0` |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
