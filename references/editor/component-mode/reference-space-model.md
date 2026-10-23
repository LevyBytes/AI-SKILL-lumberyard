# Reference Space Model: Reference Space Model, Switching Between Local and World Space, Using Custom Reference Spaces

<a id="source-reference-space-model"></a> <a id="source-reference-space-model-1"></a> <a id="source-switching-between-local-and-world-space"></a> <a id="source-using-custom-reference-spaces"></a>

With the Viewport Interaction Model you can set up reference spaces for the entities you've selected, which lets you customize those entities relative to a reference space.

As you work with reference spaces, keep these rules in mind:
+ A fresh selection always falls back to its parent space, which is the world coordinate space whenever the entity has no parent.
+ Holding **Shift** snaps the manipulator to the world coordinate space.
+ Holding **Alt** snaps the manipulator to an entity's local coordinate space.
+ Custom spaces are easy to reach: either shift the manipulator (hold **Ctrl**, then click and drag) or designate some target entity as the reference space (hold **Ctrl** plus **Alt** and click that entity).

By handling this for you, the Viewport Interaction Model trims down the mental model and spares you from manually tracking which space (local or world) you last used. You can name a target and treat that target as a custom reference space, and this new model accommodates any arbitrary transformation.

### Switching Between Local and World Space

Using the manipulator, you can flip between local and world space while your entity stays selected in the viewport.

**To switch between local and world space**

1. In the viewport, pick a child entity that has a parent. Your selection always falls back to parent space.

1. Adjust the entity with the manipulator.

1. Press and hold **Shift** to switch to world space, or press and hold **Alt** to switch to local space. Then adjust the entity with the manipulator.
**Note**
When the entity you picked has no parent, your selection falls back to world space instead.
Parent space is whatever transform the parent entity holds in the hierarchy. An entity with no parent uses world space in its place.
**Example**

In the example below, the entity moves in world space because the car has no parent. Selecting the child entity (the tire) flips the manipulator to that entity's parent space (the car).
Illustration: Switch between local and parent space in the viewport in Lumberyard. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/viewport-interaction-model-reference-space-model.md)).

Below are the shortcuts for working with the reference space mode.

| Shortcut | Description |
| --- | --- |
| Select an entity or group of entities and hold **Shift**. | Puts the manipulator in world space. |
| Select a group of entities and hold **Alt**. | Puts the manipulator in local space. |
| Select an entity or group of entities and press **R**. | Returns the transform to parent space. |
| Select a manipulator and press **Ctrl**+**R**. | Returns the manipulator to parent space. Works only after the manipulator transform was changed, and currently has no effect on the manipulator in scale mode. |
| Select an entity or group of entities, hold **Ctrl** and **Alt**, and middle-click a target entity. | Copies the selection's **Transform** values for the current manipulator mode (translation, rotation or scale) onto the target entity; in rotation mode, for example, the target takes the selection's rotation so both match. |
| Select an entity and press **P**. | Toggles pivot mode; see Using Pivot Mode. |

### Using Custom Reference Spaces

To build a custom reference space, move the manipulator independently of the entity. You can also grab another target entity to serve as a reference space. Once a reference space is set, the entities you select move relative to it.

**To create a custom reference space**

1. In the viewport, pick an entity.

1. Choose a manipulator mode, translation for example.

1. With **Ctrl** and **Alt** held down, click a target entity out in the viewport; this snaps the manipulator onto that target entity's translation or orientation.
**Example**

In the example below, the excavator entity becomes the car's reference space. When the manipulator moves the car, the car moves relative to that reference space.
Illustration: Create a custom reference using another entity as a target in Lumberyard. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/viewport-interaction-model-reference-space-model.md)).

1. Adjust the entity with the manipulator.

Below are the shortcuts for working with custom reference spaces.

| Shortcut | Description |
| --- | --- |
| Hold **Ctrl** and drag the manipulator in the viewport. | Shifts the manipulator to a different reference point. |
| Hold **Ctrl** and **Alt** and click another entity. | Moves the manipulator onto that entity, which becomes the reference point for the selected entity. |

**Note**
Both the manipulator and the custom reference space are context-driven and come into play only while an entity is selected. With no entity selected, there's no manipulator and no way to create a reference space. The reference space doesn't carry over between selections, though if you move it, that move can be undone.
