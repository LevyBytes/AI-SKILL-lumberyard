# PhysX Debug: PhysX Debug

<a id="source-physx-debug"></a> <a id="source-physx-debug-1"></a>

Debug visualizations for your PhysX scene geometry — the **[PhysX Collider](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-collider.md)**, the **[PhysX Rigid Body](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-rigid-body-physics.md)** component, and the like — are what the PhysX Debug gem delivers.

Punch in console variables or reach for the **ImGui** tool and the PhysX debug lines become visible in both editor and game modes. The gem pulls straight from PhysX to render a culled view — trimmed by how near things are to the camera — of the simulated world as it happens.

Within editor mode it draws the PhysX shapes that fall inside a set distance of the viewport camera. Within game mode it leans on whichever camera is active to render a culled view of the PhysX scene.

Illustration: PhysX Debug gem in Lumberyard. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-physx-debug.md)).

This gem includes the following features:
+ Debug rendering of physics geometry — collision primitives, terrain, shapes, and forces among them.
+ Control by way of console variables, the PhysX settings menu, and the **ImGui** tool.
+ Frustum culling of the visualization.
+ Hooks into and control of the PhysX visual debugger through that third-party visual debugger tool.
+ Proximity-driven debug visualizations of collision meshes.

**Note**
This behaves much like the legacy `p_draw_helpers=1` console variable.

The PhysX Debug gem won't enable until the [PhysX](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-physx.md) and ImGui gems are on first.

For more information, see [Debugging PhysX](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/debugging-physx.md).
