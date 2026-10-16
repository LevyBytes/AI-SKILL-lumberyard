# Using Fog Volumes: Using Fog Volumes, Step 3 Write A New Component Mode, Overview, Using Fog Volumes

<a id="source-using-fog-volumes-step-3-write-a-new-component-mode"></a> <a id="source-overview"></a> <a id="source-using-fog-volumes"></a> <a id="source-using-fog-volumes-1"></a>

Fog volumes are bounded 3D regions that mark out where non-volumetric fog exists. They don't shift in dynamic, nonuniform ways the way smoke does. Each pixel of an alpha-transparent object sitting behind a fog volume is fogged; that doesn't happen, though, for objects placed inside a fog volume.

While global (Time of Day) fog falls off in an upward direction, a fog volume can fall off in any direction you choose. You can pull off interesting fog shapes and effects, such as fog patches whose size, color, shape, density, and spacing change over time and that respond to wind.

Keep these best practices in mind when building fog volumes
+ Keep fog volumes from overlapping one another.
+ Confine each indoor fog volume to a single sector; spanning more than one risks culling once the main sector goes out of view.
+ Steer clear of nonuniform scaling on fog volumes so rendering stays accurate.
+ If shadow maps are in play inside a fog volume, turn off the environment **VolFogShadows** parameter.

To produce fog effects, attach the **Fog Volume** component to an entity. For more information, see the **[Fog Volume](fog-volume/properties.md)** component.
