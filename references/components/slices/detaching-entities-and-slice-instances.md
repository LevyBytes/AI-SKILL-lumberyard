# Detaching Entities and Slice Instances: Detaching Entities and Slice Instances

<a id="source-detaching-entities-and-slice-instances"></a> <a id="source-detaching-entities-and-slice-instances-1"></a>

You can detach individual entities inside a slice, or you can detach the whole slice instance.
+ Once an entity is detached, it stops inheriting any changes from its source slice. Use this when you want the entity to stand on its own.
+ Once a slice instance is detached, none of the entities in its hierarchy inherit changes from the old source slice any longer. Use this when you want a slice instance, together with every child slice it contains, to become standalone entities.
+ This choice shows up only while you're working with the slice hierarchy of a slice instance.

Illustration: Detach the selected entities or all entities in the slice instance. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-detaching.md)).

**To detach specific entities within a slice instance**

1. From the **Entity Outliner**, select one or more entities that belong to a slice instance.

1. Right-click your selection and choose **Detach**, **Selection**.

A dialog box warns you that the entity will turn into a non-slice entity and that the action can't be undone.

1. Choose **Detach**. The selected entities now stand alone.

The whole slice instance can also be detached so that every entity in it stands alone.

**To detach a slice instance**

1. From the **Entity Outliner**, select any part of a slice.

1. Right-click your selection and choose **Detach**, **Instance**.

A dialog box warns you that the detached instance will stop inheriting any changes from its slice and that all of the slice instance's entities will turn into non-slice entities.

1. Choose **Detach**. Every entity now stands alone.
