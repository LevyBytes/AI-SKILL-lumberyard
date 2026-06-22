# Working With The Viewport Interaction Model

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

### Working with the Viewport Interaction Model

****
This feature remains experimental and still lacks some of its core functionality.

The new Viewport Interaction Model takes the place of the old viewport interaction model. It merges free and local selection, making it easier to select, move, and modify entities in the viewport. With it, you can set up custom reference spaces for moving your entities, which lets you move your selected entities relative to the reference you chose. The Viewport Interaction Model also brings entity and component manipulators together, so you interact with entities and components the same way. Gizmos are deprecated.

The Viewport Interaction Model brings these benefits:
+ Improves your ability to pick the entity you want, especially within nested hierarchies or levels packed with entities.
+ Keeps you from accidentally deselecting an entity. The entity you pick is locked for editing.
+ Adds keyboard and mouse actions you can apply to your selected entities. You can, for example, freely switch among local, parent, and world space when changing your selected entities.
+ Sets up an editing pattern that lines up with the Component Mode feature. For more information, see [Editing Components in the Viewport](edit-mode-for-components.md).

Review the following concepts for the Viewport Interaction Model:

**Manipulator**
Manipulators let you edit component properties right in the viewport rather than through the **Entity Inspector**.
For more information, see [Using Manipulators](component-manipulators-using.md).

**Custom Reference Target**
On selecting an entity, you can decide whether to move it relative to another entity.

### Viewport Interaction Model Limitations

This feature carries the following limitations:
+ The Viewport Interaction Model works with component entities only; it doesn't support legacy entities such as terrain and vegetation.
+ Enabling the Viewport Interaction Model strips out some toolbar options in the [Lumberyard Editor Interface](lumberyard-editor-interface.md), vertex snapping among them.
+ Shortcuts for the Viewport Interaction Model can't be changed or customized.

**Topics**
+ [Viewport Interaction Model Limitations](#viewport-interaction-model-limits)
+ [Enabling Viewport Interaction Model](enabling-viewport-interaction-model.md)
+ [Modifying the Transform](viewport-interaction-model-transform.md)
+ [Reference Space Model](viewport-interaction-model-reference-space-model.md)
+ [Using Group Selections and Reference Spaces](group-selections-reference-spaces.md)
+ [Resetting the Transform](reset-transform.md)
+ [Matching the Transform](transform-matching.md)
+ [Using Pivot Mode](pivot-mode.md)
+ [Using the Camera Space](camera-space.md)
