# Converting Entities With The Legacy Converter: Designer Objects, Groups and Layers

<a id="source-designer-objects"></a> <a id="source-groups-and-layers"></a>

For designer objects, the Legacy Converter produces a component entity that carries these components:
+ **Mesh**
+ **Static Physics** component.
+ **Mesh Collider**

The Legacy Converter turns each designer object's original shape into a `.cgf` file, which it writes into your game project directory.

| Settings in Designer Object | Converted Settings in Mesh Component |
| --- | --- |
| Geometry | Mesh asset (`.cgf` file) |

**Example**

1. Say you have a legacy designer object called *Designer1* in the shape of a sphere.

1. Running it through the Legacy Converter yields an entity that carries the **Mesh**, **Static Physics**, and **Mesh Collider** components.

1. The Legacy Converter writes out a `.cgf` file into the `lumberyard_version\dev\game-project\Objects\DesignerConversion\level-name\` directory.

1. Inside the **Mesh** component, the **Mesh asset** property now references this `Designer1.cgf` file. The entity matches the shape of the original designer object.

**Note**
Once a designer object has been converted into a component entity, it's no longer editable. You can still build your object with the legacy **Designer Tool** and run the conversion over again. See Using the Designer Tool in the *Amazon Lumberyard Legacy Reference* for more.

### Groups and Layers

Each group and layer becomes an empty component entity that keeps its original name.

Any legacy entities that sat inside legacy groups or layers end up nested under the new component entities, preserving the same hierarchy.

When a legacy entity is in both a layer and a group, its converted component entity lands under the converted group component entity, and it also shows up as a child of the converted layer component entity.

**Example**

1. Suppose your level holds these legacy entities:
   + LegacyEntityA, LegacyEntityB and LegacyEntityC are grouped under LegacyGroupA, so the hierarchy appears as: LegacyGroupA [LegacyEntityA, LegacyEntityB, LegacyEntityC]
   + LegacyEntityA belongs to LegacyLayerA, so the hierarchy appears as: LegacyLayerA [LegacyEntityA]

1. You run the Legacy Converter over your entities.

1. The converted entities take on the following hierarchy:

ComponentEntityLayerA [ComponentEntityGroupA[ComponentEntityA, ComponentEntityB, ComponentEntityC]]


Prerequisites: [owning Converting Entities With The Legacy Converter context](converting-your-legacy-entities.md).
