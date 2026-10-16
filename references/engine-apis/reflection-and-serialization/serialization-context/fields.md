# Serialization Context: Serialization Context, Fields

<a id="source-serialization-context"></a> <a id="source-serialization-context-1"></a> <a id="source-fields"></a>

The serialization context (`\dev\Code\Framework\AzCore\AzCore\Serialization\SerializeContext.*`) is what gives persistence to C++ objects or to any Lumberyard type. To make it work, declare an `AzTypeInfo` or use `AZ_RTTI` (runtime type information), as the example below shows:

```
class SerializedObject
{
public:
    AZ_RTTI(SerializedObject, ""); 
    static void Reflect(AZ::ReflectContext* context)
    {
        SerializeContext* serializeContext = azrtti_cast<SerializeContext*>(reflection);
        if (serializeContext)
        {
            serializeContext->Class<SerializedObject>()
                ;
        }
    }
};
```

Native types and [POD structs] can be reflected for serialization too, by writing an `AZ_TYPE_INFO` specialization, as in the code example below:

```
AZ_TYPE_INFO_SPECIALIZE(AZStd::chrono::system_clock::time_point, "{5C48FD59-7267-405D-9C06-1EA31379FE82}"); 
AZ_TYPE_INFO_SPECIALIZE(float, "{EA2C3E90-AFBE-44d4-A90D-FAAF79BAF93D}");
```

### Fields

To tie a text string to the address of a serialized object's field, reach for the `Field` function, as in the example below. The builder pattern lets you serialize several fields in a row.

```
serializedContext->Class<SerializedObject>()
    ->Field("myIntField", &SerializedObject::myIntField)
    ->Field("myFloatField", &SerializedObject::myFloatField)
;
```
