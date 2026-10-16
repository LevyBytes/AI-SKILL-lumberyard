# Reflecting A Component For Serialization And Editing

<a id="source-serialization"></a>

```
serialize->Class<MyComponent>()
    ->Version(1)
    ...
    ->Field("SomeFloat", &MyComponent::m_someFloatField)
    ->Field("MoreData", &MyComponent::m_moreData)
    ...
    ;
 
...
 
AZ::EditContext* edit = serialize->GetEditContext();
if (edit)
{
    edit->Class<MyComponent>("My Component", "The World's Most Clever Component")
        ->ClassElement(AZ::Edit::ClassElements::EditorData, "")
            ->Attribute(AZ::Edit::Attributes::AppearsInAddComponentMenu, AZ_CRC("Game"))
        ->DataElement(AZ::Edit::UIHandlers::Default, &MyComponent::m_someFloatField, "Some Float", "This is a float that means X.")
            ->Attribute(AZ::Edit::Attributes::ChangeNotify, &MyComponent::CalculateMoreData)
        // m_moreData is not reflected for editing directly.
        ;
}
```

Lumberyard offers reflection contexts that serve different ends, among them the following:
+ [Serialization Context](../serialization-context/fields.md) – Holds the reflection data used to serialize and construct objects.
+ [Edit Context](../edit-context.md) – Holds the reflection data for visually editing objects, such as in Lumberyard Editor.
+ [Behavior Context](../behavior-context/classes.md) – Holds the reflection that lets objects be manipulated at runtime from Lua, [Script Canvas](../../../scripting/script-canvas/script-canvas.md), or other external sources.
+ `NetworkContext` – Holds the reflection used for networking, covering marshaling, quantization, and extrapolation.

**Note**
 Only `SerializeContext` and `EditContext` are covered in this topic.

Every one of Lumberyard's reflection API operations is meant to be simple, readable, and writable by humans, with no required dependency on code generation.

A component's `Reflect()` function runs automatically for each relevant context.

In the code below, the anonymous context handed in is dynamically cast to a serialize context; this is the technique a component uses to figure out which kind of context `Reflect()` was invoked for.

```
AZ::SerializeContext* serialize = azrtti_cast<AZ::SerializeContext*>(context);
```

### Serialization

Reflecting a class for serialization is a matter of [builder pattern] style markup in C++, like so:

```
serialize->Class<TestAsset>()
         ->Version(1)
         ->Field("SomeFloat", &MyComponent::m_someFloatField)
         ->Field("SomeString", &MyComponent::m_someStringField)
         ->Field("Things", &MyComponent::m_things)
         ->Field("SomeEnum", &MyComponent::m_someEnumField)
         ;
```

This example declares that `m_someFloatField`, `m_someStringField`, `m_things`, and `m_someEnumField` should each be serialized along with the component. Field names have to be unique and never face the user.

**Tip**
For future proofing, we suggest keeping field names plain. If your component changes substantially and you want to author a data converter that preserves backward data compatibility, you have to refer to the field names directly.

What the example above reflects is a pair of primitives—a float alongside a string—together with a container (vector) holding some structure. A broad range of types is supported natively by AZ reflection, serialization, and editing:
+ Primitive types, including integers (signed and unsigned, all sizes), floats, and strings
+ Enums
+ `AZStd` containers (flat and associative), including `AZStd::vector`, `AZStd::list`, `AZStd::map`, `AZStd::unordered_map`, `AZStd::set`, `AZStd::unordered_set`, `AZStd:pair`, `AZStd::bitset`, `AZStd::array`, fixed C-style arrays, and others.
+ Pointers, including `AZStd::smart_ptr`, `AZStd::intrusive_ptr`, and raw native pointers.
+ Any class or structure that has also been reflected.

**Note**
The reflection code for `SomeClassThatSomeoneHasReflected` is left out of the example. All you have to do, though, is reflect the class. Once that is done, you are free to reflect members or containers of that class inside other classes.

For C++ API reference documentation on the serialize context, see the [SerializeContext Class Reference] in the [Amazon Lumberyard C++ API Reference].


Prerequisites: [owning section or bus context](overview.md), [complete section setup and conditions](overview.md).
