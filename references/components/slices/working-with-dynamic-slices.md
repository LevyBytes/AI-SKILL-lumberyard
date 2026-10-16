# Working with Dynamic Slices: Working with Dynamic Slices, Instantiating Dynamic Slices, Additional Links

<a id="source-working-with-dynamic-slices"></a> <a id="source-working-with-dynamic-slices-1"></a> <a id="source-instantiating-dynamic-slices"></a> <a id="source-additional-links"></a>

For structuring the entity data in your worlds, slices are a potent tool. Within the editor you can cascade slices and break entity data down to whatever granularity you want, all while still gaining data sharing and inheritance across the whole hierarchy. A level-based game, for instance, builds each level as its own slice asset that holds instances of many other slices — and those slices can cascade many levels deep. You're free to spawn slices from other slices and pull in only the pieces you care about.

Plain slice assets (`.slice` files) depend on the editor and can't be instantiated at run time. Lumberyard does, however, offer a way to mark any `.slice` asset you've made as a *dynamic slice*. Mark a slice that way and the Asset Processor processes and optimizes it for you, emitting a `.dynamicslice` file asset. A dynamic slice is just the runtime form of its source slice, carrying runtime components only; the editor-only components get swapped for their runtime equivalents. On top of that, dynamic slices drop the data hierarchy entirely, since keeping it would inflate the memory footprint and slow down instantiation.

Returning to that level-based game example, you could mark your enormous level slice as a dynamic slice. Loading the level at game time then amounts to instantiating the `.dynamicslice` file that resulted.

You're free to produce dynamic slices at whatever granularity fits your game. Since slices load fully asynchronously, they make a strong fit for streaming approaches. A driving game, for example, might treat each city block as its own slice and load those slices predictively based on how the player is driving.

**To create a dynamic slice**

1. In the **Asset Browser**, right-click a `.slice` asset and pick **Set Dynamic Slice**.
Illustration: Set the dynamic slice in the Asset Browser. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/dynamic-slices-what-is.md)).

1. Asset Processor works through the source `.slice` file and turns out a `.dynamicslice` file. Back in the **Asset Browser**, that `.dynamicslice` file shows up as an asset of its own.
Illustration: A newly created dynamic slice appears in the Asset Browser. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/dynamic-slices-what-is.md)).

**To remove a dynamic slice**
+ In the **Asset Browser**, right-click the dynamic file and pick **Unset Dynamic Slice**.
Illustration: Set the dynamic slice in the Asset Browser. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/dynamic-slices-what-is.md)).

Asset Processor then removes the `.dynamicslice` file from the asset cache.

### Instantiating Dynamic Slices

The [Spawner](../spawner/component-properties.md) component is what you use to instantiate dynamic slices.

**To instantiate dynamic slices**

1. In the **Asset Browser**, select the `.dynamicslice` asset and drag it onto the **Slice** property of the **Spawner** component.

1. To have the dynamic slice instantiate the moment the level begins, select **Spawn On Activate**.

1. To instantiate the dynamic slice at some other moment, turn to scripting or C++. The Lua snippet below makes an EBus call instructing the **Spawner** component to instantiate its dynamic slice:

```
   SpawnerComponentRequestBus.Event.Spawn(self.entityId)
```

For more on working with slices, see [Working with Slices](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slices.md).

### Additional Links
+ [ Amazon Lumberyard Getting Started series - Spawning dynamic slices (video)]
+ [ Spawning and Shooting a Projectile with Legacy Physics and Dynamic Slices with Lumberyard Script Canvas (video)]
