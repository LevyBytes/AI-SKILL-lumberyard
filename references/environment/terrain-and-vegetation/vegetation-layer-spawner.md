# Vegetation Layer Spawner: Vegetation Layer Spawner

<a id="source-vegetation-layer-spawner"></a> <a id="source-vegetation-layer-spawner-1"></a>

Turn to the **Vegetation Layer Spawner** component to set out areas and rules for procedurally scattering dynamic vegetation or other static meshes throughout your Lumberyard level.

Before the **Vegetation Layer Spawner** component will work, the **Vegetation** gem has to be enabled.

The **Vegetation Layer Spawner** component lets you do the following:
+ Generate vegetation inside a user-defined area at runtime
+ Tune layer settings that decide the depth, or relative ordering, in which vegetation layers get applied
+ (Optional) Bring in modifier and filter components to vary the placed vegetation
+ (Optional) Use selector components to decide which vegetation assets land at a given spot
+ Govern the preview settings for attached components
+ Take on behavior inherited from a parent **Vegetation Layer Blenders** component

When you use the **Vegetation Layer Spawner** component, include these required components:
+ A **Shape** or **Vegetation Reference Shape** component to mark out the vegetation's spawn area
+ The **Vegetation Asset List** component to enumerate mesh assets, material assets, and other settings for the vegetation

These optional components alter how the **Vegetation Layer Spawner** component behaves:
+ **Vegetation Filter** components apply assorted conditions to decide whether vegetation is created
+ **Vegetation Modifier** components alter how generated vegetation looks
+ **Vegetation Selector** components pick which asset descriptors are chosen for creation

For details on putting the **Vegetation Layer Spawner** to use, see [Dynamic vegetation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/dynamic-vegetation-intro.md).
