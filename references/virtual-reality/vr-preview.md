# VR Preview: VR Preview

<a id="source-vr-preview"></a> <a id="source-vr-preview-1"></a>

Adding the **VR Preview** component to an entity, or spawning it from a slice, produces a user-editable [navigation mesh](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-navigation.md). That navigation mesh marks out the legitimate spots that users are allowed to teleport to. The **VR Preview** component wires up the dependencies you need for exploring or moving through a scene in virtual reality. The component itself exposes no editable properties.

**To use the VR Preview component**

1. [Create a new entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md).

1. Open the [**Entity Inspector**](../components/entity-inspector.md). Attach the **VR Preview** component to the entity by choosing **Add Component**, **VR**, **VR Preview**.

A navigation mesh sized 50x50x50 is built around the entity.

1. [Save the entity to a slice](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-push-changes.md).

From here you can drag the saved slice onto another part of the level, and the navigation mesh will be built around the entity there.

The navigation mesh produced is its own entity, distinct from the original. Lumberyard derives the new nav mesh entity's name by tacking `_NavMesh` onto the original entity name.

Deleting the original entity leaves the nav mesh entity in place. Deleting the nav mesh entity, however, means it won't be regenerated.
