# Serialize and deserialize JSON objects: `AZ::JsonDeserializerSettings`

<a id="source-azjsondeserializersettings"></a>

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


Prerequisites: [owning command, object or section context](serialization.md).
