# Pinning an Entity's Inspector: Pinning an Entity's Inspector

<a id="source-pinning-an-entitys-inspector"></a> <a id="source-pinning-an-entitys-inspector-1"></a>

Pinning an entity's inspector keeps it open and on screen even after you click a different entity. You can pin inspectors for several entities and even open multiple pinned instances of the same entity, which makes it easy to compare entities and their components side by side.

A pinned inspector behaves like this:
+ Keeps displaying its pinned entity no matter which other entity you click.
+ Works the same as the main **Entity Inspector** window.
+ Shuts when you load a different level or leave Lumberyard.
+ Convert a loose entity into a slice and the pinned inspector follows over to the matching new slice entity.
+ Survives the trip into and back out of game mode.
+ Editing a given entity refreshes every pinned inspector tied to it.

A pinned inspector can be opened from either the **Entity Outliner** or the **Entity Inspector**.

**To pin an inspector**

1. Select an entity.

1. Do one of the following:

1. In the **Entity Outliner**, right-click the entity and then choose **Open pinned Inspector**.

1. In the **Entity Inspector**, click the pin icon.

1. Over in Lumberyard Editor, your pinned entity inspectors are now visible.
**Example**
