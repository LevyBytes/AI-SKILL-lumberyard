# Modifying A Slice And Saving Changes, Slice Reloading, Creating A Slice, Converting Slices With The Slice Upgrade Pipeline ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Modifying a Slice and Saving Changes; Slice Reloading; Creating a Slice; Converting Slices with the Slice Upgrade Pipeline; Spawner; Tag.

## Modifying a Slice and Saving Changes

### Modifying a Slice and Saving Changes

Editing an entity that belongs to a slice instance creates an override for that edit. An override simply means the slice instance now has different component properties than its source slice. You can confirm that a slice carries overrides in these ways:
+ In the **Entity Inspector**, any components and properties that diverge from the source slice show up orange. For more information, see [Entity Inspector](component-entity-inspector.md).
+ In the **Entity Outliner**, the entity shows up orange and carries a dot when a child slice has an override. For more information, see the [Entity Outliner table](component-slices.md#identify-slices).

**Example**
For this slice instance in the **Entity Inspector**, the **Mesh asset** property diverges from its source slice, so both the component and the property name show up orange.

![[Properties with overrides.]]
In the **Entity Outliner**, slice instances carrying overrides show up orange.

![[Entities with overrides.]]

From there you can decide to push that override out to all the other slice instances.

**To save a slice override**

1. In the viewport or the **Entity Outliner**, right-click the entity, choose **Save slice overrides**, then select the slice. This pushes the override to every other slice instance. The count of changes shows up next to the slice.
**Note**
You can also right-click the component property in the **Entity Inspector** and choose **Save field override**.
**Example**

This shows a slice instance carrying eight total changes: one removal plus seven updates.
![[Save slice overrides for all slice instances.]]

1. To save several slice overrides at once, in the **Entity Outliner** or the viewport, select your entities, right-click, then choose **Save slice overrides**, **Save slice overrides (Advanced)**.
![[Choose Advanced to save slice overrides for all slice instances.]]

1. In the **Save Slice Overrides – Advanced** dialog box, under **Property**, pick the changes you want, then pick the target slices you want the overrides saved to. You can also select or clear the check boxes below.
   +  **Changed** – Overrides to existing entities.
   + **Added** – Added entities.
   + **Removed** – Deleted entities.
![[Select the changes that you want to save to the slice instance.]]

1. Once you're done, choose **Save Selected Overrides**.

**Note**
For a quick save of changes to a selected slice, select the slice and press **Alt+S**.
Since slices can be nested, you can push changes to one or several levels of the nested slice hierarchy. To push changes to the top slice root in the hierarchy, select the root slice and press **Ctrl+Alt+S**.

## Slice Reloading

### Slice Reloading

Runtime reloading is supported by slices. Whenever a slice changes for any reason — a data push, a pull from source control, or a hand edit — Lumberyard Editor reloads the slice asset and recomputes any slice instances that the change touched.

## Creating a Slice

### Creating a Slice

Any number of entities, each with its own transform hierarchy, may live in a slice — but the slice itself is required to have a single transform root. Because of that, resizing and repositioning child entities leaves the parent entity untouched. Resize or reposition the parent entity, though, and the child entities shift right along with it.

**To create a slice**

1. From the viewport or the **Entity Outliner**, pick one or more entities you want the slice to include.

1. From the viewport or the **Entity Outliner**, choose **Create slice**.

1. Write the slice file to wherever you prefer. Saving slices into your game project folder is the recommendation. Give your slices descriptive names and sort them into directories and subdirectories.

**Note**
Should you want Lumberyard Editor to append a number to your slices automatically (for instance, *NewSlice001*), that option can be turned on in the **General Settings**. See [General Settings](lumberyard-editor-customizing.md#lumberyard-editor-customizing-preferences-general) for further detail.
For several entities to be saved into one slice, they need a single transform root. Without one, a **Cannot Create Slice** dialog box pops up and offers to resolve the problem by building a root entity for you. Choose **Yes** to have a root entity created as part of making the slice.

![[Choose Yes in the Cannot Create Slice dialog box to create a root entity while creating the slice.]]

A slice can also be created out of another slice. Doing so makes a fresh slice that stops inheriting from the slice it came from.

For example, given a slice instance called `car.slice`, you could use it to build a new, detached slice named `bus.slice`. The result is two independent slices that no longer inherit from one another.

**To create a slice from an existing slice and remove inheritance**

1. Within the **Entity Outliner**, select and right-click whichever slice instance you want.

1. Choose **Create detached slice**.

1. Type a file name for the slice, then save.

## Converting Slices with the Slice Upgrade Pipeline

### Converting Slices with the Slice Upgrade Pipeline

With v1.23, Amazon Lumberyard rolled out a new file format for component slices. Concretely, the override data carried in data patches is now kept in human-readable XML rather than as a hexadecimal byte stream. That helps when you run diff and merge operations against your slice files, and it makes the versioning system for your serialized components more robust. To convert slice files to the newest slice file format automatically, use the Slice Upgrade Pipeline.

**Note**
For more detail on this new data patch format, complete with an example, see [Anatomy of a Slice Data Patch](dynamic-slices-overview-anatomy.md#slice-data-patch-anatomy).

### When do I use the Slice Upgrade Pipeline?

Reach for the Slice Upgrade Pipeline in Lumberyard v1.23 or later whenever you are:
+ Bringing in a slice that was saved under an older revision of the slice file format.
+ Installing a fresh version — v1.23, say — or any Lumberyard build that alters the slice file format.
+ Seeing Asset Processor logs report that your project holds slices needing an upgrade. When that happens, the log shows a warning along these lines:

```
  This slice file is out of date: C:\lumberyard_version\dev\MyGame\slices\myslice.slice
  To enable automatic upgrades:
  In the settings file SliceBuilderSettings.json, set EnableSliceConversion to true and restart Asset Processor
  ```

**Note**
Right now, this pipeline will not update your slices when you change your component serialization. To do that, run the **Resave All Slices** command from the **File** menu in Lumberyard Editor.

Upgrading your slice assets sooner rather than later matters, because:
+ In upgraded slice assets, you can read, edit, and merge data patches more efficiently.
+ Upgrading lets you take advantage of the new TypeChange and NameChange class builders while versioning your components. For more on the component versioning system, see [Versioning your Component Serialization](component-entity-system-versioning.md).
+ Putting off the upgrade raises your odds of losing data down the road when you change how your components serialize. For more about that hazard, see [Avoiding Data Loss when Serializing Component Data](best-practices-for-component-data-serialization.md).

**Note**
From Lumberyard v1.23 onward, any slice whose data patches still use the old format gets updated automatically the moment changes are pushed to it — and that holds true no matter how the slice conversion setting is configured.

### How do I convert my slices using the Slice Upgrade Pipeline?

Turn on the Slice Upgrade Pipeline and restart Asset Processor so your slice files convert to the new format.

**Perform the following steps:**

1. Make sure every source slice file is writable.
   + On Perforce, recursively check out all the slice files you intend to upgrade with this Perforce command: p4 edit ...\*.slice

Any read-only slices that Perforce does not track have to be switched to read-write by hand.

1. Switch on deep slice resaving in the `SliceBuilderSettings.json` file, which lives in your root dev directory. Open it and set **EnableSliceConversion** to **true**. That option starts out disabled by default.

1. Restart Asset Processor.

1. Close Lumberyard Editor.

1. From the Windows taskbar, right-click Asset Processor and choose **Quit**, or press **Ctrl+Q**.

1. Relaunch the project or branch you are working on. Asset Processor comes up on its own.

1. On Asset Processor's **Tools** tab, kick off a **Full Scan** of assets.
![[Click Start Scan for Asset Processor to find all the slice files to convert to the new format.]]
**Note**
For more on working with Asset Processor, see [Using Asset Processor](asset-pipeline-processor.md).

1. Open the Asset Processor logs and verify that no warnings report slice files as out of date or failed to convert.

Once you have run these steps — and as long as the Slice Upgrade Pipeline stays enabled with Asset Processor running — any slice you copy or pull into the project gets converted to the new format automatically by Asset Processor. There is no need for another restart and full scan in that case.

### Troubleshooting the Slice Upgrade Pipeline

Check the Asset Processor logs for slice files that failed to convert or threw warnings. The sections below cover problems you may run into.

### Warnings in the Slice Builder Settings File

For the Slice Upgrade Pipeline to run, the settings file `SliceBuilderSettings.json` must sit in the `lumberyard_version\dev` folder. By default the file holds:

```
{
    "EnableSliceConversion": false
}
```

When something is wrong with this file, the Asset Processor log may surface one of these warnings:
+ `Error in Slice Builder Settings File. Using Default Slice Builder Settings.`
+ `Failed to Load Slice Builder Settings File. Using Default Slice Builder Settings.`
+ `Slice Builder Settings File Missing. Using Default Slice Builder Settings.`
+ `Loading Slice Builder Settings Failed. Using Default Slice Builder Settings.`

Confirm that the settings file is in the right spot, is not open in some other application, and holds the json content shown above.

### Slice Dependency

When a nested slice has missing dependencies, the upgrade fails because the slice could not be instantiated. Fix the dependency issue to let the upgrade proceed.

```
Failed to Upgrade Slice: SlicePath - Slice Instantiation Failed.
```

### Read-Only Files

Any slice flagged read-only fails to process and produces this log output:

```
This slice file is out of date: SlicePath
To Enabled Automatic Upgrades:
Make sure the slice isn't marked Read-Only. If using Perforce, check out the slice file.
```

### Renaming the source slice file

If, for whatever reason, the source slice file cannot be renamed during the upgrade, the Asset Processor log may show one of these errors:
+ `Failed to Upgrade Slice: SlicePath - Could not rename existing file`
+ `Failed to Upgrade Slice: SlicePath - Could not rename new slice temp file`
+ `Failed to Upgrade Slice: SlicePath - Could not open replacement slice file for writing`
+ `Failed to Upgrade Slice: SlicePath - Could not write replacement slice file`

Should any of these appear, confirm that no other application has the slice file open and that writing the file into the directory holding the source slice is permitted.

## Spawner

### Spawner

Reach for the **Spawner** component when you want to spawn a design-time or runtime dynamic slice (`*.dynamicslice`) at an entity's location, optionally with an offset.

**Contents**
+ [Spawner Component Properties](#component-spawner-properties)
+ [EBus Request Bus Interface](#component-spawner-spawnercomponentrequestbus)
  + [Spawn](#spawner-ebus-spawn)
  + [SpawnRelative](#spawner-ebus-spawn-relative)
  + [SpawnAbsolute](#spawner-ebus-spawn-absolute)
  + [SpawnSlice](#spawner-ebus-spawn-slice)
  + [SpawnSliceRelative](#spawner-ebus-spawn-slice-relative)
  + [SpawnSliceAbsolute](#spawner-ebus-spawn-slice-absolute)
  + [DestroySpawnedSlice](#spawner-ebus-destroy-spawned-slice)
  + [DestroyAllSpawnedSlices](#spawner-ebus-destroy-all-spawned-slices)
  + [GetCurrentlySpawnedSlices](#spawner-ebus-get-currently-spawned-slices)
  + [HasAnyCurrentlySpawnedSlices](#spawner-ebus-has-any-currently-spawned-slices)
  + [GetCurrentEntitiesFromSpawnedSlice](#spawner-ebus-get-current-entities-from-spawned-slice)
  + [GetAllCurrentlySpawnedEntities](#spawner-ebus-get-all-currently-spawned-entities)
+ [EBus Notification Bus Interface](#component-spawner-notification-bus)
  + [OnSpawned](#spawner-ebus-onspawned)
  + [OnSpawnBegin](#spawner-ebus-on-spawn-begin)
  + [OnSpawnEnd](#spawner-ebus-on-spawn-end)
  + [OnEntitySpawned](#spawner-ebus-on-entity-spawned)
  + [OnEntitiesSpawned](#spawner-ebus-on-entities-spawned)
  + [OnSpawnedSliceDestroyed](#spawner-ebus-on-spawned-slice-destroyed)

### Spawner Component Properties

These are the properties of the **Spawner** component:

**Dynamic slice**
Which slice to spawn.

**Spawn on activate**
When selected, the component spawns its chosen slice the moment it activates.
Default value: `False`

**Destroy on deactivate**
When selected, the component tears down any slices it spawned the moment it deactivates.
Default value: `False`

### EBus Request Bus Interface

The request functions below pair with the **Spawner** component's EBus interface so your game's other components can communicate.

For more on working with the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

The ID of a spawning slice is a `SliceInstantiationTicket`. With that ID, the **Spawner** component lets you act on the entities that originated from the spawned slice. As one example, calling the [DestroySpawnedSlice](#spawner-ebus-destroy-spawned-slice) function tears down every entity belonging to that spawned slice.

### Spawn

Spawns the chosen slice at the location of the entity.

**Parameters**
None

**Return**
The ID of the spawning slice.
Type: `SliceInstantiationTicket`

**Scriptable**
Yes

### SpawnRelative

Spawns the chosen slice at the entity's location, shifted by the given relative `offset`.

**Parameters**
`offset` – The coordinates to offset the slice when it spawns.
Type: Transform

**Return**
The ID of the spawning slice.
Type: `SliceInstantiationTicket`

**Scriptable**
Yes

### SpawnAbsolute

Spawns the supplied `slice` at the world transform you specify.

**Parameters**
`world` – The world coordinates.
Type: Transform

**Return**
The ID of the spawning slice.
Type: `SliceInstantiationTicket`

**Scriptable**
Yes

### SpawnSlice

Spawns the chosen `slice` at the location of the entity.

**Parameters**
`slice` – The dynamic slice asset.

**Return**
The ID of the spawning slice.
Type: `SliceInstantiationTicket`

**Scriptable**
No

### SpawnSliceRelative

Spawns the chosen `slice` at the entity's location, shifted by the given relative `offset`.

**Parameters**
`slice` – The dynamic slice asset.
`offset` – The coordinates to offset the slice when it spawns.
Type: Transform

**Return**
The ID of the spawning slice.
Type: `SliceInstantiationTicket`

**Scriptable**
No

### SpawnSliceAbsolute

Spawns the chosen `slice` at the world transform you specify.

**Parameters**
`slice` – The dynamic slice asset.
`world` – The world coordinates.
Type: Transform

**Return**
The ID of the spawning slice.
Type: `SliceInstantiationTicket`

**Scriptable**
No

### DestroySpawnedSlice

Tears down every entity from the slice that spawned. Should the slice still be spawning, it is canceled. A **Spawner** component can only tear down slices that it spawned itself.

**Parameters**
`ticket` – The ID of the spawned slice.
Type: `SliceInstantiationTicket`

**Return**
None

**Scriptable**
Yes

### DestroyAllSpawnedSlices

Tears down every entity the **Spawner** component spawned. Slices still in the middle of spawning are canceled.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### GetCurrentlySpawnedSlices

Gives back the IDs of spawned slices not yet destroyed. A slice counts as destroyed once all of its entities are gone. Slices that have not finished spawning are included too. Only slices spawned by this **Spawner** component come back from this function.

**Parameters**
None

**Return**
Type: Vector of `SliceInstantiationTickets`.

**Scriptable**
Yes

### HasAnyCurrentlySpawnedSlices

Reports whether this **Spawner** component has spawned any slices at all, counting those not yet destroyed. A slice counts as destroyed once all of its entities are gone. Returns `true` if any slices are still mid-spawn.

**Parameters**
None

**Return**
Type: Boolean

**Scriptable**
Yes

### GetCurrentEntitiesFromSpawnedSlice

Gives back the IDs of the current entities from a slice that spawned. Keep in mind spawning is not instantaneous; while a slice is still spawning, no entities are returned. An entity destroyed after being spawned has its ID left out. This function can only query slices spawned by this **Spawner** component.

**Parameters**
`ticket` – The ID of the spawned slice.
Type: `SliceInstantiationTicket`

**Return**
Type: Vector of entity IDs.

**Scriptable**
Yes

### GetAllCurrentlySpawnedEntities

Gives back the IDs of every entity still in existence that this **Spawner** component spawned. Spawning is not instantaneous; while a slice is still spawning, its entities are not returned. An entity destroyed after being spawned has its ID left out.

**Parameters**
None

**Return**
Type: Vector of entity IDs.

**Scriptable**
Yes

### EBus Notification Bus Interface

The EBus notification functions below pair with the **Spawner** component so your game's other components can communicate.

For more on working with the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### OnSpawned

Reports that a slice has finished spawning.

**Parameters**
`spawnedEntities` – Entities the **Spawner** component spawned.
Type: Vector of entity IDs.

**Return**
None

**Scriptable**
Yes

### OnSpawnBegin

Reports that the slice is starting to spawn its entities.

**Parameters**
`ticket` – The ID of the spawned slice.
Type: `SliceInstantiationTicket`

**Return**
None

**Scriptable**
Yes

### OnSpawnEnd

Reports that the slice has finished spawning its entities.

**Parameters**
`ticket` – The ID of the spawned slice.
Type: `SliceInstantiationTicket`

**Return**
None

**Scriptable**
Yes

### OnEntitySpawned

Reports that an entity has spawned.

**Parameters**
`ticket` – The ID of the spawned slice.
Type: `SliceInstantiationTicket`
`spawnedEntity` – The entity ID.

**Return**
None

**Scriptable**
Yes

### OnEntitiesSpawned

Reports that entities have spawned from a slice and passes along a list of their entity IDs.

**Parameters**
`ticket` – The ID of the spawned slice.
Type: `SliceInstantiationTicket`
`spawnedEntities` – The IDs of the entities.
Type: A vector of entity IDs.

**Return**
None

**Scriptable**
No

### OnSpawnedSliceDestroyed

Reports when a spawned slice is destroyed. That occurs once all entities from a spawn are gone, or when the slice fails to spawn.

**Parameters**
`ticket` – The ID of the spawned slice.
Type: `SliceInstantiationTicket`

**Return**
None

**Scriptable**
Yes

## Tag

### Tag

The **Tag** component lets you attach one or several labels, or tags — such as **burning** or **player** — to an entity. Those tags then help you locate or filter entities sharing certain traits. As an example, you might rig a weapon to deal twice the damage against any entity tagged **burning**.

### EBuses – Request Bus Interface: TagGlobalRequestBus

The request function below pairs with the **TagGlobalRequestBus** EBus interface so your game's other components can communicate.

For more on working with the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### RequestTaggedEntities

A handler answers when it carries the tag (that is, when it listens on the tag's channel). To catch responders beyond the first, use `AZ::EbusAggregateResults`.

**Parameters**
None

**Return**
const `AZ::EntityId`

**Scriptable**
Yes

### EBuses – Request Bus Interface: TagRequestBus

The request functions below pair with the **TagRequestBus** EBus interface so your game's other components can communicate.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### HasTag

Comes back true when the entity carries the tag.

**Parameters**
const `Tag&`

**Return**
bool

**Scriptable**
Yes

### AddTag

Puts the tag on the entity unless it already had it.

**Parameters**
const `Tag&`

**Return**
None

**Scriptable**
Yes

### AddTags

Puts a list of tags on the entity, skipping any it already had.

**Parameters**
const `Tags&`

**Return**
None

**Scriptable**
No

### RemoveTag

Takes a tag off the entity if it was present.

**Parameters**
const `Tag&`

**Return**
None

**Scriptable**
Yes

### RemoveTags

Takes a list of tags off the entity wherever they were present.

**Parameters**
const `Tags&`

**Return**
None

**Scriptable**
No

### GetTags

Fetches the entity's list of tags.

**Parameters**
None

**Return**
const `Tags&`

**Scriptable**
No

Below is a sample script that uses the **Request Bus Interface**.

```
local enemies = TagGlobalRequestBus.Event.RequestTaggedEntities(Crc32("Enemy"));

local burning = TagComponentRequestBus.Event.HasTag(self.entityId, Crc32("Burning"));
```

### EBus – Notification Bus Interface: TagComponentNotificationsBus

The request functions below pair with the **TagComponentNotificationsBus** notification bus interface so your game's other components can communicate.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### OnTagAdded

Tells listeners a tag has been added.

**Parameters**
const `Tag&` – Indicates the tag was added

**Return**
None

**Scriptable**
Yes

### OnTagRemoved

Tells listeners a tag has been removed.

**Parameters**
const `Tag&` – Indicates the tag was removed

**Return**
None

**Scriptable**
Yes
