# Cached Shadows

<a id="source-cached-shadows-environment-shadows-voxel-based-global-illumination-svogi-graphics-and-rendering-in-lumberyard-"></a> <a id="source-overview"></a> <a id="source-cached-shadows"></a> <a id="source-cached-shadows-1"></a> <a id="source-placement-and-update"></a> <a id="source-dynamic-distance-shadows"></a> <a id="source-console-variables"></a>

Caching shadows is a solid optimization: it trims the count of shadow drawcalls while extending how far shadows can be cast and received.

Past a cascade number you define, Lumberyard renders the cascades that follow and holds them in memory. After a cached cascade is set up, no further draw calls are spent keeping it current. That makes long-range distant shadows possible at virtually no performance cost.

Bear in mind that cached shadows are heavy on memory; the default setup eats roughly 130 MB of video memory.

On top of that, make sure every shader has compiled before you kick off an update — otherwise some objects might not make it into the cached shadow maps.

### Placement and Update

By default, the cached shadow cascades stay centered on the rendering camera, recentering and refreshing on their own whenever the camera nears a cascade's edge.

To take that automatic placement into your own hands, use the **Recompute Static Shadows** Script Canvas node, which accepts the world-space **Min** and **Max** positions bounding the first cached cascade. The bounding boxes for the later cached cascades are scaled copies of the ones before them, governed by the **NextCascadeScale** input multiplier. Firing the **Trigger** input refreshes every cached shadow cascade.

**Note**
So you stay aware of it, the console prints a warning every time a cached shadow cascade refreshes.

### Dynamic Distance Shadows

Static objects are a fine fit for cached shadows, but a moving dynamic object won't have its shadow refreshed as it goes. The workaround is to pull chosen dynamic objects out of the cache and render them into the standard cascades instead. Turning this on for a handful of entities usually carries little performance overhead.

**To enable dynamic distance shadows for an object**
+ Tick the **DynamicDistanceShadows** check box on the entity.

### Console Variables

With Lumberyard placing shadows automatically, the resolution you choose together with the target world-space pixel density — derived from the rough logarithmic split scheme — fixes how much world space each shadow cascade spans. Drop the resolution and each cascade's shadowed range shrinks while shadow quality holds.

Place shadows yourself, however, and the resolution is spread evenly over the cascade. So at the same world-space coverage, a lower resolution buys you lower shadow quality.

Reach for the console variables below to manage cached shadows, including dialing in the placement and resolution of individual cached shadow cascades.
+ **r_ShadowsCache** – Caches every sun shadow cascade beyond the given value. 0 = no cached cascades, 1 = cache first cascade and up, 2 = cache second cascade and up.
+ **r_ShadowsCacheResolutions** – How much resolution the cached cascades carry.
+ **r_ShadowsCacheFormat** – Which format the cached shadow maps are stored in: 0 = D32: 32 bit float, 1 = D16: 16 bit integer.
+ **e_ShadowsCacheUpdate** – Kicks off refreshes of the cached shadow maps: 0 = no update, 1 = one update, 2 = continuous updates.
+ **e_ShadowsCacheObjectLod** – Which level of detail (LOD) objects get rendered at when they go into the cached shadow maps.
+ **e_ShadowsCascadesDebug** – Switches the debug view mode on. 0 = disable, 1 = enable.
+ **e_DynamicDistanceShadows** – Flips support for letting chosen objects throw dynamic shadows.
