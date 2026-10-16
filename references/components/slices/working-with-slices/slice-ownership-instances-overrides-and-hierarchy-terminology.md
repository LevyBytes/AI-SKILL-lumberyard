# Working with Slices: Slice ownership, instances, overrides and hierarchy terminology



Throughout this chapter, the following vocabulary is used when describing how to work with slices.

**Source Slice**
When you create a slice, the `.slice` asset that gets written into the game project directory is the source slice.

**Owning Slice**
The entities of a slice instance trace back to an owning slice. Take a tire entity from an instance of `wheel.slice`; that entity is owned by `wheel.slice`. A slice pushes its changes down automatically to every slice instance entity under its ownership. Suppose you revise the material reference on a tire entity owned by a `wheel.slice` instance. Pushing that revision back to the source `wheel.slice` makes Lumberyard refresh all the other tire entities belonging to `wheel.slice`.
A given entity may belong to several owning slices. Extending the example, `motorcycle.slice` contains two instances of `wheel.slice`. The tire entity inside those two `wheel.slice` instances, sitting within `motorcycle.slice`, draws inheritance from both the wheel slice and the motorcycle slice.

**Slice Instance**
Each separate instantiation of a source slice is a slice instance. It picks up its entities and properties from the source slice (the `.slice` file) and refreshes whenever that source slice changes.
A single slice instance is yours to edit. Pushing those edits to the source slice asset is what spreads them to every instance of that source slice.
Edits you make to one slice instance stay confined to it until you push them upward to the source slice.

**Slice Entity**
Entities a slice owns go by the name slice entities, and each one inherits from its source slice. By color, the **Entity Outliner** separates slice entities from those that are not — blue marks slice entities, while white marks non-slice entities.

**Saving Slice Overrides**
To save slice overrides is to commit an instance's entity edits back to a source slice. Invoking the **Save slice overrides** command causes Lumberyard to ask which edits or overrides you would like saved. With a nested slice, you additionally pick which slice along the hierarchy will take the overrides.
Once overrides are saved, Lumberyard refreshes every instance of that slice on its own. Any of those instances holding unsaved overrides or edits will not take in the updates to those overrides. Resyncing a slice's entities and properties back to the source slice is done by reverting them.
See [Modifying a Slice and Saving Changes](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-push-changes.md) for further detail.
The **Translate** value of the **Transform** component is one thing Lumberyard does not write to the slice. Because that value fixes an entity's spot in the level, it is held back from influencing other slice instances.

**Overriding**
Altering any portion of a slice — whether you add a component or change a property — produces an override or modification, which is what makes the slice instance diverge from its source slice. To set them apart from unchanged properties, overridden component properties show up in a bold orange font within the **Entity Inspector**.
Save those overrides and they propagate to every slice instance, at which point they cease being overrides and the font reverts to normal. Overrides you leave unsaved persist for that one instance even as other changes arrive from the source slice.
You can also force an override onto a property you have yet to touch, and you can revert overrides on an entity, a component, or a property.
See [Reverting and Forcing Overrides](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-override.md) for further detail.

**Detaching**
An entity inside a slice can be detached, which pulls it out of that slice instance so it stops getting updates whenever changes are saved to the source slice.
Any slice instance can likewise be detached, after which it receives none of the changes saved to the slice.
See [Detaching Entities and Slice Instances](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-detaching.md) for further detail.

**Nesting**
Saying a slice instance is nested simply means it sits as a child beneath another slice instance.
Push a nested slice instance up to its parent's source slice and that nested instance then inherits both from its own original source slice and from whichever source slices own its parents.
A nested slice instance and its parent share one transform hierarchy. See **Transform Hierarchy** for further detail.

**Inheriting**
Across their hierarchy, slice instances pull data from every source slice. Where a slice instance inherits from more than one source slice, inheritance is prioritized top to bottom following the outliner hierarchy.
Inheritance can be lost by a slice instance. Edit a slice instance and then skip saving those edits to the source slice, and that instance forfeits its inheritance. Restoring it requires either resetting the slice instance or saving the changes.

**Transform Hierarchy**
How entities move, rotate, and scale — both in the editor and at run time — is governed by a transform hierarchy. A child entity takes on its parent's transform data, so moving, rotating, or scaling a parent always carries its children along. That said, a child can still be moved, rotated, and scaled on its own, apart from its parent.

**Slice Hierarchy**
A slice instance's relationship to its source slices is laid out by a slice hierarchy. An entity nested inside a slice may potentially draw inheritance from several source slices. Should that occur, slice data higher in the slice hierarchy wins out over slice data lower in it.

**Data Patch**
In general terms, a data patch records the difference between two serializable objects, so that applying the patch to the first object yields the second. For slices specifically, editing a slice instance in the Editor to create an override generates a data patch, which is then written to a slice file. The data patch stored within a slice retains everything needed to take the source slice and reproduce a slice carrying overrides. That could be as minor as changing one field's value, or as involved as adding or removing components or whole entities.

Prerequisites: [owning Working with Slices context](overview.md).
