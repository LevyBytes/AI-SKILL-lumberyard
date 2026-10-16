# Register objects for serialization: `AZ::SerializeContext::EnumBuilder`

<a id="source-azserializecontextenumbuilder"></a>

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
};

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
            ->Value("Flag4", ExampleEnum::Flag4);
    }
}
```


Prerequisites: [owning command, object or section context](register-classes.md).
