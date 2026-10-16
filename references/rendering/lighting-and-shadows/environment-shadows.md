# Environment Shadows: Environment Shadows

<a id="source-environment-shadows"></a> <a id="source-environment-shadows-1"></a>

Every light source in Lumberyard can cast shadows, and those shadows land on all deferred geometry and most forward-rendered geometry too. Shadows are produced with traditional shadow mapping. The lights can be directional — the sun and moon, say — or come from point and area light sources.

Since generating shadows is heavy on resources, Lumberyard provides these ways to ease the load:
+ You can dictate how aggressively Lumberyard caches shadows and halts the dynamic updating of the most distant cascaded sun shadows.
+ You can have point and area light sources refresh on an interval, every other frame for instance.
+ You can turn on the **r_MergeShadowDrawcalls** console variable to fuse submaterials while generating shadows, which cuts the drawcall count.

**Topics**
+ [Cached Shadows](cached-shadows.md)
+ [Object Shadows](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-shadows-object.md)
+ [Shadow Proxies](shadow-proxies.md)
+ [Using CVARs to Configure Terrain and Cascade Shadow Maps](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-shadows-cvars.md)
