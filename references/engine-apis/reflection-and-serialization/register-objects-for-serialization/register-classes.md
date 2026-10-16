# Register objects for serialization: Register objects for serialization, Register classes, `AZ::SerializeContext::ClassBuilder`, Register enums

<a id="source-register-objects-for-serialization"></a> <a id="source-register-objects-for-serialization-1"></a> <a id="source-register-classes"></a> <a id="source-azserializecontextclassbuilder"></a> <a id="source-register-enums"></a>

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
