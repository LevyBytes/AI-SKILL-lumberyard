# Collision Layers: Collision Layers, Notes

<a id="source-collision-layers"></a> <a id="source-collision-layers-1"></a> <a id="source-notes"></a>

Collision layers let you bundle objects of one type together, while collision groups spell out what those layers collide with. A game can hold at most 64 layers.

Layers commonly cover objects such as:
+ Terrain
+ Static objects
+ Players
+ Enemies
+ Projectiles

Which layers you define is up to your game. When a collider is created, it gets a collision layer at index [0] named `Default`, and that can't be changed.

**To create a collision layer**

1. From Lumberyard Editor, open **Tools**, **PhysX Configuration**.

1. Click the **Layers** tab.

1. Type the layer's name into one of the open text fields. A layer name can run no longer than 32 characters.

**To assign a collision layer to a collider**

1. Inside the Lumberyard Editor viewport, make an entity and select it.

1. Over in the **Entity Inspector**, attach a **PhysX Collider** component to that entity.

1. Within the **PhysX Collider** component, at **Collision Layer**, choose one of your created colliders from the drop-down list.

### Notes
+ Rename a layer and its references update on their own, but you can't reorder layers.
+ Suppose an entity with a **PhysX Collider** component stays selected in the viewport while the **PhysX Configuration** window is open and you add, rename, or remove a collision layer there — none of those edits surface in the **Entity Inspector**. Deselect the entity and pick it again in the viewport to make them appear.
