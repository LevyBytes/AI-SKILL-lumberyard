# Versioning your Component Serialization: Class Builder Syntax, NameChange Class Builder Examples

<a id="source-class-builder-syntax"></a> <a id="source-namechange-class-builder-examples"></a>

A name-change class builder needs an input and an output version, then the serialized input name and the new output name.

```
NameChange(InputVersion, OutputVersion, "OldFieldName", "NewFieldName")
```

A type-change class builder takes the input and output data types as template arguments, then the field name involved, the input and output version, plus a conversion function.

```
TypeChange<InputType, OutputType>("FieldName", InputVersion, OutputVersion, Function<OutputType(InputType)>)
```

### NameChange Class Builder Examples

The example below puts a `NameChange` class builder to work, renaming a serialized field from `"MyData"`, as used in version `4` of the component serialization, over to `"Data"` in version `5`.

```
serializeContext->Class<ExampleClass>()
    ->Version(5)
    ->Field("Data", &ExampleClass::m_data)
    ->NameChange(4, 5, "MyData", "Data");
```

Renaming the serialized name of a struct or class member is also possible while reflecting a class to the serialize context. In the example below, a `NameChange` class builder switches the name from `"MyStructData"` at version `4` to `"StructData"` at version `5`.

```
class ExampleClass
{
    ...
    DataStruct m_data;
};
 
serializeContext->Class<ExampleClass>()
    ->Version(5)
    ->Field("StructData", &ExampleClass::m_data)
    ->NameChange(4, 5, "MyStructData", "StructData");
```


Prerequisites: [owning section or bus context](overview.md).
