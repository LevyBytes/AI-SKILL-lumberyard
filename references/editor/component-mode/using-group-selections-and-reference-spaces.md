# Using Group Selections and Reference Spaces: Using Group Selections and Reference Spaces

<a id="source-using-group-selections-and-reference-spaces"></a> <a id="source-using-group-selections-and-reference-spaces-1"></a>

The viewport lets you pick more than one entity at a time — that's a group selection. The shortcuts below drive it.

****

| Shortcut | Description |
| --- | --- |
| Click and drag in the viewport to create a box around entities. | Selects multiple entities. |
| Press and hold **Ctrl** and click and drag in the viewport. | Deselect multiple entities. |
| Press and hold **Ctrl** and click a target entity. | Adds or removes an entity from the selection. If you already selected a group of entities, this moves the manipulator to the center of the selected group. |

For a group of entities, the Viewport Interaction Model behaves just as it does when you select a lone entity. With a group, though, the manipulator stands in as a stand-in parent entity — which is why the workflow is identical whether one entity or many are selected. A manipulator settles by default on the group selection's shared parent. Select entities with no common parent and world space takes over instead.

**To use group selections and reference spaces**

1. In the viewport, select multiple entities.

1. Press and hold **Ctrl** and click and drag the rotation manipulator.

1. Press **Shift** to change from custom to world space.

1. Use the manipulator to modify the entities.
**Example**

Three entities are selected in the example that follows. With no parent shared across the group, the manipulator falls back to world space. The entities now shift relative to the parent (the manipulator).
![Manipulate a group of entities using world space in Lumberyard.]

1. Press and hold **Ctrl** and **Alt** and click a target entity. This selects a reference space.

1. Use the manipulator to modify the entities.
**Example**

In the example that follows, a group of entities shifts relative to the reference space.
![Move entities as a group in relation to the reference space in Lumberyard.]

1. Press and hold **Ctrl**, and move the manipulator in the viewport. This creates a custom reference space.
**Example**

In the example that follows, you select a group of entities and slide the manipulator around the viewport to build a custom reference space.
![Move a manipulator to create a custom reference space in Lumberyard.]

1. Select child entities of the same parent entity and use the manipulator to change them. Selecting a group that shares one parent makes the manipulator orient itself to that parent by default.
**Example**

In the example that follows, two child entities (the tires) are selected. The manipulator turns those child entities relative to their parent (the car).
![Manipulate child entities from a parent entity in Lumberyard.]

1. Press and hold **Alt** while modifying a group of selected entities. This lets you confine the changes to local space. You can iterate quickly, tweak your entities, and watch the results in the viewport.
**Example**

In the example that follows, you hold **Alt** down through a translation. Each entity then moves within its own local space.
![Modify each entity in their own local space during translation in Lumberyard.]

1. Select child entities from different parent entities and press and hold **Alt**. You can edit several entities together even when their parents differ.
**Example**

In the example that follows, child entities drawn from different parents are selected. The manipulator edits those child entities all at once.
![Modify child entities from different parents in Lumberyard.]

1. Press and release **Alt** to dynamically change the reference space.
**Example**

In the example that follows, the manipulator rescales the selected entities as it flips from world to local space.
![Switch from world to local space while modifying entities in Lumberyard.]
