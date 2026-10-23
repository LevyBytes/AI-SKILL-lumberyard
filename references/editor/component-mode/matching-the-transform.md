# Matching the Transform

<a id="source-matching-the-transform-lumberyard-ui-2-0-developer-documentation-managing-ui-anchors-and-offsets-asset-drag-and-drop-"></a> <a id="source-overview"></a> <a id="source-matching-the-transform"></a> <a id="source-matching-the-transform-1"></a> <a id="source-ditto-a-group-selection"></a> <a id="source-ditto-a-group-selection-to-local-space"></a>

Rather than hand-copying values from one entity's position over to another, the ditto feature shares an entity's transform data from a source entity to a target. With it, you can replicate the same transform data across your entities. For instance, when you want child entities all facing one direction, select them and apply the change in a single pass through the ditto feature.

**To match a transform using the ditto feature**

1. In the viewport, select an entity.

1. Hold **Ctrl** and click the middle mouse button on a target entity. As soon as the target is picked, the current selection's transform takes on the target's.
**Example**

The example below uses the ditto feature to copy one entity's orientation onto another, leaving both entities with matching values.
Illustration: Share the transform data from one entity to another using the ditto feature in Lumberyard. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/transform-matching.md)).

A shortcut for the ditto feature follows.

| Shortcut | Description |
| --- | --- |
| Select an entity or group of entities, hold **Ctrl**, and middle-click a target entity. | Copies the target entity's transform onto the selection. |

### Ditto a Group Selection

The ditto feature also works on a whole group of entities, which simplifies editing several entities together.

**To match the transform for a group of entities**

1. In the viewport, select a group of entities.

1. Hold **Ctrl** and click the middle mouse button to align an entity's transform data with the group manipulator.
**Example**

In the example that follows, you pick a group of entities (a group selection of tires) and use the ditto feature to match a target entity (the car).
Illustration: Share the transform data from multiple entities to another using the ditto feature in Lumberyard ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/transform-matching.md)).

A shortcut for the ditto feature follows.

| Shortcut | Description |
| --- | --- |
| Select a group of entities, hold **Ctrl**, and middle-click a target entity. | Matches the group's translation, rotation or scale to the target entity. |

### Ditto a Group Selection to Local Space

Dittoing a group of entities to local space lets you edit those entities in local space relative to another entity.

**To ditto a group selection to local space**

1. In the viewport, select a group of entities.

1. Hold **Ctrl** and **Alt** and click the middle mouse button to pick a target entity. Doing so sets every entity in the selected group to the local space of the target you chose.
**Example**

In the following example, pick a group of entities and use the ditto feature to align them to the target entity's local space.
Illustration: Use the ditto feature to set the local space for a selection of entities to a target entity in Lumberyard. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/transform-matching.md)).

A shortcut for using the ditto feature on a group selection follows.

| Shortcut | Description |
| --- | --- |
| Select an entity or group of entities, hold **Ctrl** and **Alt**, and middle-click a target entity. | Makes the target entity the local space of every selected entity. |
