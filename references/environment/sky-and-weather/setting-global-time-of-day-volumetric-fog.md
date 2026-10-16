# Setting Global \(Time of Day\) Volumetric Fog: Setting Global \(Time of Day\) Volumetric Fog, Setting Global (Time of Day) Volumetric Fog

<a id="source-setting-global-time-of-day-volumetric-fog"></a> <a id="source-setting-global-time-of-day-volumetric-fog-1"></a>

Global volumetric fog lets you mimic particles spread evenly along the ground that thin out exponentially the higher you go above sea level. It faithfully factors in time-of-day lighting as well as scattered sunlight rays, giving you halos around the sun.

The **Anisotropy** parameters govern how much sunlight scatters through the fog and in which direction. Push the **Anisotropy (atmosphere)** parameter near 0 for an even appearance right across the sky, and push the **Anisotropy (sun radial)** parameter near 1 to bloom a glow around the sun.

To produce assorted effects, the **Radial blend** parameters blend the **Anisotropy** parameters together. Sun radial scattering, for one, results when both **Radial blend mode** and **Radial blend factor** are set to `1`.

**To set global volumetric fog parameters**

1. From Lumberyard Editor, choose **Tools**, **Other**, **Time Of Day.**

1. Inside the **Parameters** pane, under **Volumetric fog**, tune the [Volumetric Fog Parameters](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sky-tod-parameters.md#volumetric-fog-time-of-day-parameters) however you need.

1. Shut the **Time of Day** editor.
