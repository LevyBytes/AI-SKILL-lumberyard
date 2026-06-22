# Reflecting A Component For Serialization And Editing

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

### Reflecting a Component for Serialization and Editing

AZ reflection is how components spell out the data they serialize and the way content creators work with them.

A component reflected for serialization and editing is shown below:

```
class MyComponent
    : public AZ::Component
{
    // ... AZ_COMPONENT, Activate(), Deactivate(), etc, ...

static void Reflect(AZ::ReflectContext* context);

enum class SomeEnum
    {
        EnumValue1,
        EnumValue2,
    }
    float m_someFloatField;
    AZStd::string m_someStringField;
    SomeEnum m_someEnumField;
    AZStd::vector<SomeClassThatSomeoneHasReflected> m_things;

int m_runtimeStateNoSerialize;
}

void MyComponent::Reflect(AZ::ReflectContext* context)
{
    AZ::SerializeContext* serialize = azrtti_cast<AZ::SerializeContext*>(context);
    if (serialize)
    {
        // Reflect the class fields that you want to serialize.
        // In this example, m_runtimeStateNoSerialize is not reflected for serialization.
        // Base classes with serialized data should be listed as additional template
        // arguments to the Class< T, ... >() function.
        serialize->Class<MyComponent, AZ::Component>()
            ->Version(1)
            ->Field("SomeFloat", &MyComponent::m_someFloatField)
            ->Field("SomeString", &MyComponent::m_someStringField)
            ->Field("Things", &MyComponent::m_things)
            ->Field("SomeEnum", &MyComponent::m_someEnumField)
            ;

AZ::EditContext* edit = serialize->GetEditContext();
        if (edit)
        {
            edit->Class<MyComponent>("My Component", "The World's Most Clever Component")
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
    }
}
```

Five data members get tacked onto `MyComponent` in the preceding example. Of those, the first four are serialized. The last one stays out of serialization since it carries only runtime state. That arrangement is normal; components routinely mix members that are serialized with members that are not.

It is common to reflect a field for serialization yet not for editing when you reach for advanced reflection features such as [change callbacks](#component-entity-system-reflect-component-callbacks). In those cases, a component may run intricate internal calculations off of user property changes. The outcome of those calculations needs to be serialized but kept out of the editing surface. When that happens, you reflect the field into `SerializeContext` while leaving it out of `EditContext`. Here is an example:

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
+ [Serialization Context](component-entity-system-reflection-serialization-context.md) – Holds the reflection data used to serialize and construct objects.
+ [Edit Context](component-entity-system-reflection-edit-context.md) – Holds the reflection data for visually editing objects, such as in Lumberyard Editor.
+ [Behavior Context](component-entity-system-reflection-behavior-context.md) – Holds the reflection that lets objects be manipulated at runtime from Lua, [Script Canvas](script-canvas-intro.md), or other external sources.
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

### Editing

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

### Change Notification Callbacks

Binding a change notification callback is another edit context feature that sees frequent use:

```
->DataElement(AZ::Edit::UIHandlers::Default, &MyComponent::m_someStringField, "Some String", "This is a string that means Y.")
    ->Attribute(AZ::Edit::Attributes::ChangeNotify, &MyComponent::OnStringFieldChanged)
```

Here the example binds a member function to fire whenever this property changes, giving the component a chance to run other logic. On top of that, the `AZ::Edit::Attributes::ChangeNotify` attribute watches for an optional return value that signals the property system whether parts of its state need refreshing. Say your change callback alters other internal data the property system cares about—then you can ask for a value refresh. If your callback touches data that calls for attributes to be reevaluated (and any bound functions reinvoked), you can ask for a refresh of both attributes and values. And if your callback does work demanding a full refresh (which is uncommon), you can refresh the whole state.

In the example below, the property grid refreshes its values once `m_someStringField `is changed through the property grid. The `AZ::Edit::PropertyRefreshLevels::ValuesOnly` value tells the property grid to push the underlying data's changes into the GUI.

```
->DataElement(AZ::Edit::UIHandlers::Default, &MyComponent::m_someStringField, "Some String", "This is a string that means Y.")
    ->Attribute(AZ::Edit::Attributes::ChangeNotify, &MyComponent::OnStringFieldChanged)
...
AZ::u32 MyComponent::OnStringFieldChanged()
{
    m_someFloatField = 10.0f;

// We've internally changed displayed data, so tell the property grid to refresh values (cheap).
    return AZ::Edit::PropertyRefreshLevels::ValuesOnly;
}
```

`AZ::Edit::PropertyRefreshLevels::ValuesOnly` is one of the refresh modes available to you (`\dev\Code\Framework\AzCore\AzCore\Serialization\EditContextConstants.inl`):
+ `AttributesAndValues` – Reevaluates the attributes of the properties shown in the UI and refreshes their values. Because an attribute's binding target may be any of these—data members, member functions, global functions, static variables—the property grid sometimes has to be asked to reevaluate them. That can entail reinvoking bound functions.
+  `EntireTree` – Refreshes the whole tree shown in the UI.
+  `None` – States that the properties shown in the UI should be left unrefreshed.
+ `ValuesOnly` – Refreshes nothing but the values of the properties shown in the UI. The property grid pushes changes to the underlying data—changes that may have come out of the change callback—into the GUI.

The next, more involved example binds a list of strings as the options for a combo box. That list of strings is hung off a string field *Property A*. Imagine you want the options in Property A's combo box altered by the values from another *Property B*. In that case, point the combo box's `AZ::Edit::Attributes::StringList` attribute at a member function that builds and hands back the option list. From there, Property B's `AZ::Edit::Attributes::ChangeNotify` attribute is where you direct a reevaluation of attributes; that reevaluation fires the option-list-building function once more.

```
...

bool m_enableAdvancedOptions;
AZStd::string m_useOption;

...

->DataElement(AZ::Edit::UIHandlers::Default, &MyComponent::m_enableAdvancedOptions, "Enable Advanced Options", "If set, advanced options will be shown.")
    ->Attribute(AZ::Edit::Attributes::ChangeNotify, AZ::Edit::PropertyRefreshLevels::AttributesAndValues)
->DataElement(AZ::Edit::UIHandlers::ComboBox, &MyComponent::m_useOption, "Options", "Available options.")
    ->Attribute(AZ::Edit::Attributes::StringList, &MyComponent::GetEnabledOptions)
...

AZStd::vector<AZStd::string> MyComponent::GetEnabledOptions()
{
    AZStd::vector<AZStd::string> options;
    options.reserve(16);

options.push_back("Basic option");
    options.push_back("Another basic option");

if (m_enableAdvancedOptions)
    {
        options.push_back("Advanced option");
        options.push_back("Another advanced option");
    }

return options;
}
```

## See also

- [Serialization Context](serialization-context.md)
