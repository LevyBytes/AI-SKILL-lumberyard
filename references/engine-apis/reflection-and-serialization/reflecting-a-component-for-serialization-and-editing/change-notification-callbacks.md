# Reflecting A Component For Serialization And Editing: Change Notification Callbacks

<a id="source-change-notification-callbacks"></a>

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


Prerequisites: [owning section or bus context](overview.md).
