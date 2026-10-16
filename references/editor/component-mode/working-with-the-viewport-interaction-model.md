# Working With The Viewport Interaction Model

<a id="source-working-with-the-viewport-interaction-model"></a> <a id="source-working-with-the-viewport-interaction-model-1"></a> <a id="source-viewport-interaction-model-limitations"></a>

****
This feature remains experimental and still lacks some of its core functionality.

The new Viewport Interaction Model takes the place of the old viewport interaction model. It merges free and local selection, making it easier to select, move, and modify entities in the viewport. With it, you can set up custom reference spaces for moving your entities, which lets you move your selected entities relative to the reference you chose. The Viewport Interaction Model also brings entity and component manipulators together, so you interact with entities and components the same way. Gizmos are deprecated.

The Viewport Interaction Model brings these benefits:
+ Improves your ability to pick the entity you want, especially within nested hierarchies or levels packed with entities.
+ Keeps you from accidentally deselecting an entity. The entity you pick is locked for editing.
+ Adds keyboard and mouse actions you can apply to your selected entities. You can, for example, freely switch among local, parent, and world space when changing your selected entities.
+ Sets up an editing pattern that lines up with the Component Mode feature. For more information, see [Editing Components in the Viewport](../../components/editing-components-in-the-viewport.md).

Review the following concepts for the Viewport Interaction Model:

**Manipulator**
Manipulators let you edit component properties right in the viewport rather than through the **Entity Inspector**.
For more information, see [Using Manipulators](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-manipulators-using.md).

**Custom Reference Target**
On selecting an entity, you can decide whether to move it relative to another entity.

### Viewport Interaction Model Limitations

This feature carries the following limitations:
+ The Viewport Interaction Model works with component entities only; it doesn't support legacy entities such as terrain and vegetation.
+ Enabling the Viewport Interaction Model strips out some toolbar options in the [Lumberyard Editor Interface](../lumberyard-editor-interface.md), vertex snapping among them.
+ Shortcuts for the Viewport Interaction Model can't be changed or customized.

**Topics**
+ [Viewport Interaction Model Limitations](working-with-the-viewport-interaction-model.md)
+ [Enabling Viewport Interaction Model](enabling-viewport-interaction-model.md)
+ [Modifying the Transform](modifying-the-transform.md)
+ [Reference Space Model](reference-space-model.md)
+ [Using Group Selections and Reference Spaces](using-group-selections-and-reference-spaces.md)
+ [Resetting the Transform](resetting-the-transform.md)
+ [Matching the Transform](matching-the-transform.md)
+ [Using Pivot Mode](using-pivot-mode.md)
+ [Using the Camera Space](using-the-camera-space.md)
