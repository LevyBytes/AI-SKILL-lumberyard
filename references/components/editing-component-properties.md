# Editing Component Properties: Editing Component Properties, Copying and Pasting Asset References, Creating Custom Component Help Topics

<a id="source-editing-component-properties"></a> <a id="source-editing-component-properties-1"></a> <a id="source-copying-and-pasting-asset-references"></a> <a id="source-creating-custom-component-help-topics"></a>

Your components' properties are editable, for instance swapping out the mesh asset file on the **Mesh** component.

**To edit component properties**

1. In the **Entity Outliner** or the viewport, select the entity.

1. In the **Entity Inspector**, select the component and edit its properties.

1. Press **Ctrl+Z** to undo a property change, and **Ctrl+Shift+Z** to redo it.

1. To work on several entities together, select the ones you want and apply your edits. Whatever you change on the first entity carries over to every selected entity.

**Note**
When your entity belongs to a slice instance, any property you change from the source slice asset turns orange in the **Entity Inspector**.
To save a change to a slice, see [Modifying a Slice and Saving Changes](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-push-changes.md)
To revert an override, see [Reverting and Forcing Overrides](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-override.md)
For more information about slices, see [Working with Slices](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slices.md).

### Copying and Pasting Asset References

The **Entity Inspector** lets you lift an asset reference off one component and drop it onto another. Assets you can copy include scripts, mesh assets, particle effect libraries, cubemap assets, and more.

**To copy and paste an asset reference**

1. In the **Entity Inspector**, select the component and right-click the asset reference field.

1. Choose **Copy asset reference**.

1. Select another component, right-click the asset reference field, and choose **Paste asset reference**.

### Creating Custom Component Help Topics

When you've built components of your own, you can aim the component header's help icon at documentation you wrote.

To set that up, add the `HelpPageURL` attribute to your component reflection.

For example:

```
Attribute(AZ::Edit::Attributes::HelpPageURL, "https://docs.aws.amazon.com/lumberyard/latest/userguide/component-comment.html")
```

Prerequisites: [complete Component Mode workflow setup](../editor/component-mode/add-a-component-mode-delegate/before.md).
