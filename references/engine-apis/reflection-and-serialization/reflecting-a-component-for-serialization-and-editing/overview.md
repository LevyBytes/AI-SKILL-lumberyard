# Reflecting A Component For Serialization And Editing

<a id="source-reflecting-a-component-for-serialization-and-editing"></a> <a id="source-reflecting-a-component-for-serialization-and-editing-1"></a>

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
    };
    float m_someFloatField;
    AZStd::string m_someStringField;
    SomeEnum m_someEnumField;
    AZStd::vector<SomeClassThatSomeoneHasReflected> m_things;
 
    int m_runtimeStateNoSerialize;
};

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

It is common to reflect a field for serialization yet not for editing when you reach for advanced reflection features such as [change callbacks](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-reflect-component.md#component-entity-system-reflect-component-callbacks). In those cases, a component may run intricate internal calculations off of user property changes. The outcome of those calculations needs to be serialized but kept out of the editing surface. When that happens, you reflect the field into `SerializeContext` while leaving it out of `EditContext`. Here is an example:
