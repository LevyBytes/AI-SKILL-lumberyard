# Versioning your Component Serialization: TypeChange Class Builder Examples

<a id="source-typechange-class-builder-examples"></a>

In the example below, the class member `m_data` shifts from an `int` at version `4` to a `float` at version `5`. By adding a `TypeChange` class builder to the serialization context, any data patches that carry the serialized field name `"MyData"` get applied with the new data type.

```
// Serialization Context for Version 4:
class ExampleClass
{
    ...
    int m_data;
    reflect(...)
    {
        serializeContext->Class<ExampleClass>()
        ->Version(4)
        ->Field("MyData", &ExampleClass::m_data);
    }
};
 
// Serialization Context for Version 5:
class ExampleClass
{
    ...
    float m_data;
    reflect(...)
    {
        serializeContext->Class<ExampleClass>()
        ->Version(5)
        ->Field("MyData", &ExampleClass::m_data)
        ->TypeChange<int, float>("MyData", 4, 5, [](int in)->float { return (float)in; });
    }
};
```

Nesting value changes can be handled as well. In the example below, the `m_data` field becomes nested inside the new `MyData` struct at version `5`. A `TypeChange` class builder tells the serializer to turn the plain `int` data type into the richer `MyData` type.

```
// Serialization Context for Version 4:
class ExampleClass
{
    ...
    int m_data;
    reflect(...)
    {
        serializeContext->Class<ExampleClass>()
        ->Version(4)
        ->Field("MyData", &ExampleClass::m_data);
    }
};
 
// Serialization Context for Version 5:
struct MyData
{
    int m_data;
};
 
class ExampleClass
{
    ...
    MyData m_data;
    reflect(...)
    {
        serializeContext->Class<ExampleClass>()
        ->Version(5)
        ->Field("MyData", &ExampleClass::m_data)
        ->TypeChange<int, MyData>("MyData", 4, 5, [](int in)->MyData { MyData out; out.m_data = in; return out; });
    }
};
```


Prerequisites: [owning section or bus context](overview.md).
