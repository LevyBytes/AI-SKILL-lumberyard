# Serialize and deserialize JSON objects: Serialize and deserialize JSON objects, Serialization, `AZ::JsonSerialization::Store()` overloads

<a id="source-serialize-and-deserialize-json-objects"></a> <a id="source-serialize-and-deserialize-json-objects-1"></a> <a id="source-serialization"></a> <a id="source-azjsonserializationstore-overloads"></a>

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
