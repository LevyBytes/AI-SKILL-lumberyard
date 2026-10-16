# Data types in serialized JSON: Data types in serialized JSON, Primitives, Pointers, Enums

<a id="source-data-types-in-serialized-json"></a> <a id="source-data-types-in-serialized-json-1"></a> <a id="source-primitives"></a> <a id="source-pointers"></a> <a id="source-enums"></a>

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
};

//------

// Registration with SerializedContext
serializeContext->Enum<ExampleEnum>()
    ->Value("Flag1", ExampleEnum::Flag1)
    ->Value("Flag2", ExampleEnum::Flag2)
    ->Value("Flag4", ExampleEnum::Flag4)
    ->Value("Flag2Flag3Combo", ExampleEnum::Flag5);

//------

// ExampleEnum initialization with int
ExampleEnum(0); // Serializes as 0
ExampleEnum(1); // Serializes as "Flag1"
ExampleEnum(-1); // Serializes as 255
ExampleEnum(10); // Serializes as ["Flag2", "Flag4"]

// Declared ExampleEnum values
ExampleEnum::Flag1; // Serializes as "Flag1"
ExampleEnum::Flag3; // Serializes as 4
ExampleEnum::Flag5; // Serializes as "Flag2Flag3Combo"

// ORed together values
ExampleEnum::Flag1 | ExampleEnum::Flag4; // Serializes as ["Flag1", "Flag4"]
ExampleEnum::Flag2 | ExampleEnum::Flag3; // Serializes as "Flag2Flag3Combo"
ExampleEnum::Flag1 | ExampleEnum::Flag3; // Serializes as ["Flag1", 4]
ExampleEnum::Flag2 | ExampleEnum::Flag3 | ExampleEnum::Flag1; // Serializes as ["Flag1", "Flag2Flag3Combo"]
ExampleEnum::Flag4 | 16; // Serializes as ["Flag4", 16]
```

Deserialization simply reverses these outputs. A string is first checked against the field names, and on a match the enum takes that field's value; failing that, the engine tries to convert the string into an integer. For arrays, each element is resolved to either an enum field or an integer, and those resolved pieces are ORed together to give the final deserialized value.
