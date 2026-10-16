# Modifying a Slice and Saving Changes

<a id="source-modifying-a-slice-and-saving-changes-slice-reloading-creating-a-slice-converting-slices-with-the-slice-upgrade-pipeline-"></a> <a id="source-overview"></a> <a id="source-modifying-a-slice-and-saving-changes"></a> <a id="source-modifying-a-slice-and-saving-changes-1"></a>

Editing an entity that belongs to a slice instance creates an override for that edit. An override simply means the slice instance now has different component properties than its source slice. You can confirm that a slice carries overrides in these ways:
+ In the **Entity Inspector**, any components and properties that diverge from the source slice show up orange. For more information, see [Entity Inspector](../entity-inspector.md).
+ In the **Entity Outliner**, the entity shows up orange and carries a dot when a child slice has an override. For more information, see the [Entity Outliner table](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slices.md#identify-slices).

**Example**
For this slice instance in the **Entity Inspector**, the **Mesh asset** property diverges from its source slice, so both the component and the property name show up orange.

Illustration: Properties with overrides. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-push-changes.md)).
In the **Entity Outliner**, slice instances carrying overrides show up orange.

Illustration: Entities with overrides. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-push-changes.md)).

From there you can decide to push that override out to all the other slice instances.

**To save a slice override**

1. In the viewport or the **Entity Outliner**, right-click the entity, choose **Save slice overrides**, then select the slice. This pushes the override to every other slice instance. The count of changes shows up next to the slice.
**Note**
You can also right-click the component property in the **Entity Inspector** and choose **Save field override**.
**Example**

This shows a slice instance carrying eight total changes: one removal plus seven updates.
Illustration: Save slice overrides for all slice instances. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-push-changes.md)).

1. To save several slice overrides at once, in the **Entity Outliner** or the viewport, select your entities, right-click, then choose **Save slice overrides**, **Save slice overrides (Advanced)**.
Illustration: Choose Advanced to save slice overrides for all slice instances. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-push-changes.md)).

1. In the **Save Slice Overrides – Advanced** dialog box, under **Property**, pick the changes you want, then pick the target slices you want the overrides saved to. You can also select or clear the check boxes below.
   +  **Changed** – Overrides to existing entities.
   + **Added** – Added entities.
   + **Removed** – Deleted entities.
Illustration: Select the changes that you want to save to the slice instance. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-push-changes.md)).

1. Once you're done, choose **Save Selected Overrides**.

**Note**
For a quick save of changes to a selected slice, select the slice and press **Alt+S**.
Since slices can be nested, you can push changes to one or several levels of the nested slice hierarchy. To push changes to the top slice root in the hierarchy, select the root slice and press **Ctrl+Alt+S**.
