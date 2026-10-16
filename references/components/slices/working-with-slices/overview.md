# Working with Slices: Working with Slices

<a id="source-working-with-slices"></a> <a id="source-working-with-slices-1"></a>

Think of a slice as a bundle of configured [entities](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-intro.md) saved together as one reusable asset. They give you an easy way to package entities, along with other slices, so the whole grouping can be reused. While they resemble [prefabs], slices belong to the newer component entity system. One key difference: a slice may hold component entities, which prefabs are not able to do. Slices also support full cascading nesting, something prefabs lack. To illustrate: an entire world, plus a car, a house, and a level within it, are each slices, every one of them cascading down from a set of other slices.

From any group of entities you have positioned and set up, you can produce a single slice asset, no matter how many entities are involved. The relationships among those entities are unrestricted. They might, for instance, sit in a parent/child transform hierarchy, though that arrangement is optional.

Other slices can live inside a slice as instances. Whenever you alter a slice instance that sits within another slice, those edits are recorded on the instance as overrides, expressed as a data differential or delta. Such recorded edits can include adding entities, removing entities, or changing component property values.

While assembling a level, you end up dropping the same item over and over again — a prop, some furniture, or a bit of landscaping. One way to get multiple copies of an item is to copy and paste it across the level. Go that route and each copy ends up with its own separate properties. Then, to alter a single property — say, recoloring every motorbike from red to blue — you would be forced to edit each copy one at a time. That approach wastes effort and is slow.

Slices in Lumberyard let you adjust just one copy of an item and then propagate that edit to every other copy of it across the game project. That propagation does not happen on its own, however. So it is entirely possible to tweak a slice instance and leave the change unsaved, which keeps that one instance distinct. A slice instance can also be detached so it stops inheriting any saved edits; once detached, it turns into an ordinary entity carrying its own properties.

A slice carries entities — their components and properties included — and can additionally hold instances of other slices. Being able to nest slices while keeping the hierarchy intact, rather than flattening it, is something only Lumberyard offers.

Within your game project directory, slices are written out as `.slice` files.

**Example**
Inside the **Entity Outliner**, the icon and color of each entity let you tell them apart.

Illustration: Slices in the Entity Outliner. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slices.md)).

****

| Icon | Description |
| --- | --- |
| [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slices.md) | White entities stand on their own. No slice instance includes them. |
| [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slices.md) | Blue entities belong to a slice instance. |
| [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slices.md) | When entities are joined by lines, that marks a parent-and-child hierarchy. Here, both the parent and child entities sit inside a slice instance. |
| [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slices.md) | Orange entities carry overrides — that is, their component property values differ from the source slice. |
| [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slices.md) | A dot beside a parent entity signals that one of its child entities holds an override. Here, the **DoorWay_Parent** entity has three children, each of which carries overrides. |
| [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slices.md) | Shaded entities mark the slice roots. Here, the **TimerParent** entity together with its grandchildren are slice roots. |

**Topics**
+ [Anatomy of a Slice](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/dynamic-slices-overview-anatomy.md)
+ [Creating a Slice](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slices-creating.md)
+ [Instantiating a Slice](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-instantiating-slice.md)
+ [Creating Nested Slices](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-inheriting-slice.md)
+ [Modifying a Slice and Saving Changes](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-push-changes.md)
+ [Detaching Entities and Slice Instances](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-detaching.md)
+ [Reverting and Forcing Overrides](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-override.md)
+ [Slice Reloading](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-reloading.md)
+ [Working with Dynamic Slices](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/dynamic-slices-what-is.md)
+ [Slice Favorites](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-favorites.md)
+ [Converting Slices with the Slice Upgrade Pipeline](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-upgrade-process.md)
