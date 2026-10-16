# Saving the Vegetation Area as a Slice: Saving the Vegetation Area as a Slice

<a id="source-saving-the-vegetation-area-as-a-slice"></a> <a id="source-saving-the-vegetation-area-as-a-slice-1"></a>

Storing your vegetation area as a slice lets you drop it into other spots or levels with ease and keep tailoring it.

With slices you can drop several copies of the vegetation throughout your level. Edit one slice and you can push that override out to every other copy of it. Say you swap the vegetation asset from red to yellow flowers; you can opt to refresh all copies so each vegetation area shows yellow flowers.

For more information, see [Working with Slices](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slices.md).

**To reference vegetation using slices**

1. In the **Entity Inspector**, select the **BasicCoverage** entity.

1. Right-click the entity and choose **Create slice**, enter a name such as *`BasicCoverage.slice`*, and save it to a directory.

1. In the **Asset Browser**, navigate to the `BasicCoverage.slice` file.

1. Select and drag the file into the viewport. This creates an instance of the slice.
**Example**

Both slice copies sitting in the viewport carry identical vegetation assets and setup.

1. Select the new instance of the **BasicCoverage** entity.

1. On the **Vegetation Asset List** component, click the **Mesh Asset** and select a yellow flower asset.
**Note**
When a property shows up orange, it carries an override. An override is a component edit that diverges from its source slice. For more information, see [Modifying a Slice and Saving Changes](../../components/slices/modifying-a-slice-and-saving-changes.md).

1. Right-click the property, choose **Save field override**, and choose `basiccoverage.slice`.

Doing so pushes yellow flowers to every instance of the slice.
