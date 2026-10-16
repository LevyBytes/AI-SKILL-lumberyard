# Lumberyard Performance Tuning Guidelines for Mobile Devices

<a id="source-lumberyard-performance-tuning-guidelines-for-mobile-devices"></a> <a id="source-lumberyard-performance-tuning-guidelines-for-mobile-devices-1"></a> <a id="source-art-guidelines"></a> <a id="source-geometry-guidelines"></a> <a id="source-lighting-guidelines"></a>

The guidelines that follow cover producing art assets for mobile games in Lumberyard and dialing in Lumberyard performance on mobile hardware.

**Topics**
+ [Art Guidelines](art-guidelines.md)
+ [Engineering Guidelines](cascade-shadow-map-guidelines.md)
+ [GPU Memory (GMEM)](using-android-models-xml-and-ios-models-xml-files.md)
+ [Memory and App Size](rendering-features-and-gmem.md)
+ [Particle Rendering Features and Performance](rendering-features-and-gmem.md)

### Art Guidelines

What follows are guidelines covering geometry, lighting, cascade shadow maps, and materials.

### Geometry Guidelines

Keep these points in mind as you author geometry for a mobile game:
+ Fewer separate objects cuts draw calls dramatically. On mobile hardware, aim for 750 draw calls or fewer.
+ Lean on instances where it makes sense. Build a slice in Lumberyard Editor, then drop multiple instances of that slice into the level.
+ Build in geometry level of detail ([LOD]). Halve the geometry at each LOD step.
  + Group the high resolution LOD model under `_lod0_objectname`.
  + Group the next LOD model under `_lod1_objectname_group`.
  + Name the shadow proxy model as `shadowproxy`.
  + Export the shadow proxy model with the shadow proxy material.
  + Group the shadow proxy model under the last LOD group.
**Example**

Here is an LOD setup shown in Maya.
Illustration: Example level of detail (LOD) setup in Maya. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-performance-guidelines.md)).
  + Tune the LOD by doing the following:

1. From Lumberyard Editor, select a level entity that carries a **[Mesh](../../rendering/mesh.md)** component.

1. In the **Entity Inspector**, within the **Mesh** component, under **Options**, drag the **LOD distance ratio** slider. That slider controls the distance at which the LOD pops in.

1. Tune each asset so the high resolution version only appears when it is actually needed.
+ Cap your poly count per in-game camera view like so:
  + On low-end devices, stay at 300k or under.
  + On higher-end devices, stay at 700k or under when the CPU is the bottleneck.
**Note**
To read the poly count, set **r_DisplayInfo** to **1** in the Lumberyard Editor console. The debug readout in the screen's top-right corner then reports the per-frame poly number for the scene.
+ Within the **Console** pane in Lumberyard Editor, set the `r_stats` console variable to **1** to report how many draw calls and polygons the active camera is rendering.

### Lighting Guidelines

Keep these points in mind as you light a mobile game:
+ Think hard about how many shadow-casting lights your scene contains.
+ Tune the lights by doing the following:

1. From Lumberyard Editor, select a level entity that carries a **Mesh** component.

1. In the **Entity Inspector**, within the **Mesh** component, under **Options**, change the **View distance multiplier** value. A smaller value fades the light and halts drawing earlier. This setting matters a lot for performance.
+ Only add area and projector lights when you truly need them. The lighting pass is costly.
+ Shrink the light area wherever you can. Be sparing.
+ Avoid overlapping light areas.
+ Avoid overlapping environment probe areas.
+ Steer clear of blanketing large areas with environment probes, since doing so can create edge artifacts. A 1,000 x 1,000 region, for instance, is too big for one environment probe. Split a region that large into four smaller pieces instead.
+ Fake bounced light using lights that cast no shadows. Mobile devices can't run global illumination.
**Example**

In the following scene, non-shadow casting lights stand in for global illumination (GI) bounce.
Illustration: Example scene that uses non-shadow casting lights to simulate global illumination (GI) bounce. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-performance-guidelines.md)).
