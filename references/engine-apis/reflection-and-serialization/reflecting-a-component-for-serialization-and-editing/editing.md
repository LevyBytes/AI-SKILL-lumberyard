# Reflecting A Component For Serialization And Editing: Editing, Attributes

<a id="source-editing"></a> <a id="source-attributes"></a>

Running Lumberyard tools such as Lumberyard Editor hands you both an `EditContext` and a `SerializeContext`. The capable facilities inside these contexts let you surface your fields to content creators.

Basic edit context reflection is demonstrated in the code below:

```
AZ::EditContext* edit = serialize->GetEditContext();
if (edit)
{
    edit->Class<TestAsset>("My Component", "The World's Most Clever Component")
        ->ClassElement(AZ::Edit::ClassElements::EditorData, "")
             ->Attribute(AZ::Edit::Attributes::AppearsInAddComponentMenu, AZ_CRC("Game"))
        ->DataElement(AZ::Edit::UIHandlers::Default, &MyComponent::m_someFloatField, "Some Float", "This is a float that means X.")
        ->DataElement(AZ::Edit::UIHandlers::Default, &MyComponent::m_someStringField, "Some String", "This is a string that means Y.")
        ->DataElement(AZ::Edit::UIHandlers::ComboBox, &MyComponent::m_someEnumField, "Choose an Enum", "Pick an option among a set of enum values.")
            ->EnumAttribute(MyComponent::SomeEnum::EnumValue1, "Value 1")
            ->EnumAttribute(MyComponent::SomeEnum::EnumValue2, "Value 2")
        ->DataElement(AZ::Edit::UIHandlers::Default, &MyComponent::m_things, "Bunch of Things", "A list of things for doing Z.")
    ;
}
```

Though this example sticks to the plainest usage, reflecting structures (components included) to the edit context opens up plenty of features and options. To put the fields straight in front of content creators, `DataElement` receives a description (tooltip) in its fourth slot and a friendly name in its third. On three of the fields, the first argument to `DataElement` is the default UI handler, `AZ::Edit::UIHandlers::Default`. By design, the property system can take on any number of UI handlers, each one good for one or more field types. A given type may have several handlers on hand, one of which is marked the default. Floats, for instance, default to the `SpinBox` handler, though a `Slider` handler is available as well.

Below is an example of binding a float to a slider:

```
->DataElement(AZ::Edit::UIHandlers::Slider, &MyComponent::m_someFloatField, "Some Float", "This is a float that means X.")
      ->Attribute(AZ::Edit::Attributes::Min, 0.f)
      ->Attribute(AZ::Edit::Attributes::Max, 10.f)
      ->Attribute(AZ::Edit::Attributes::Step, 0.1f)
```

What the `AZ::Edit::UIHandlers::Slider` UI handler looks for is the `AZ::Edit::Attributes::Min` and `AZ::Edit::Attributes::Max` attributes. Supplying a value for `AZ::Edit::Attributes::Step` is optional. Here the example sets the increment to `0.1`. Leave `AZ::Edit::Attributes::Step` unset and a default step of `1.0` takes over.

**Note**
Because the property system accepts external UI handlers, you are free to build your own UI handlers in your own modules. The field's behavior, the `Qt` control it relies on, and the attributes it watches are all yours to customize.

For C++ API reference documentation on the edit context, see the [EditContext Class Reference] in the [Amazon Lumberyard C++ API Reference].

### Attributes

Attributes show up in the example as well. On the edit context, an attribute is a generic construct that lets you bind literals, or functions returning values, to a named attribute. UI handlers can pull this data back and put it to work driving their behavior.

Attribute values may be bound to any of the following:

Literal values
`Attribute(AZ::Edit::Attributes::Min, 0.f)`

Static or global variables
`Attribute(AZ::Edit::Attributes::Min, &g_globalMin)`

Member variables
`Attribute(AZ::Edit::Attributes::Min, &MyComponent::m_min)`

Static or global functions
`Attribute(AZ::Edit::Attributes::ChangeNotify, &SomeGlobalFunction)`

Member functions
`Attribute(AZ::Edit::Attributes::ChangeNotify, &MyComponent::SomeMemberFunction)`


Prerequisites: [owning section or bus context](overview.md).
