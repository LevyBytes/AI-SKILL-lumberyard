# Serialize and deserialize JSON objects: `AZ::JsonSerializerSettings`, Deserialization, `AZ::JsonSerialization::Load()` overloads

<a id="source-azjsonserializersettings"></a> <a id="source-deserialization"></a> <a id="source-azjsonserializationload-overloads"></a>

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
public:
    double  m_var1;
    int     m_var2;
};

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


Prerequisites: [owning command, object or section context](serialization.md).
