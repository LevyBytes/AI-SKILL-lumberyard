# Edit Context: Edit Context, Attributes

<a id="source-edit-context"></a> <a id="source-edit-context-1"></a> <a id="source-attributes-1"></a>

Lumberyard's edit context is a utility context built on top of the [Serialization Context](serialization-context/fields.md). With it you can surface parameters of serialized data for editing inside Lumberyard Editor. The edit context, though, is an abstract container for edit data. As such, it ties itself to no particular editor. Any editor is free to query what the edit context holds and supply its own visualization and editing controls.

An `EditContext` definition is shown in the code below:

```
AZ::EditContext* editContext = serializeContext->GetEditContext();
if (editContext)
{
    editContext->Class<MyEditStruct>("MyEditStruct", "My edit struct class used for ...")
    ;
}
```

What an `EditContext` is made of is `ClassElements` and `DataElements`.
+ `ClassElements` – Set attributes for the class that was reflected through `SerializeContext::Class`. You can lean on this to bundle common elements together.
+ `DataElements` – Set the display, behavior, and visualization for the fields that were serialized through `SerializeContext::Field`.

### Attributes

The `EditContext` is what you use to hang arbitrary attributes onto class and data elements.

Attributes are template based. Because of that, they can be of any type at all, functions included, as the example below shows.

```
editContext->Class<EditorLightComponent>(
	"Light", "Attach lighting to an entity.")
	->ClassElement(AZ::Edit::ClassElements::EditorData, "")
		->Attribute(AZ::Edit::Attributes::AutoExpand, true)
		->Attribute(AZ::Edit::Attributes::NameLabelOverride, &EditorLightComponent::GetLightTypeText)
	->DataElement(AZ::Edit::UIHandlers::Default, &EditorLightComponent::m_configuration, "Settings", "Light configuration")
		->Attribute(AZ::Edit::Attributes::Visibility, AZ_CRC("PropertyVisibility_ShowChildrenOnly", 0xef428f20)) 

    ->ClassElement(AZ::Edit::ClassElements::Group, "Cubemap generation")
	    ->Attribute(AZ::Edit::Attributes::Visibility, &EditorLightComponent::IsProbe)
    	->Attribute(AZ::Edit::Attributes::AutoExpand, true);
```

As a convenience, Lumberyard keeps a library of commonly used and implemented attributes in the file `dev\Code\Framework\AzCore\AzCore\Serialization\EditContextConstants.inl`.
