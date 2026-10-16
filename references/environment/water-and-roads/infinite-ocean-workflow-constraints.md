# Additional Workflow: Additional Workflow, Slices, Parent and Child Entities, Ocean Bottom

<a id="source-additional-workflow"></a> <a id="source-additional-workflow-1"></a> <a id="source-slices"></a> <a id="source-parent-and-child-entities"></a> <a id="source-ocean-bottom"></a>

Keep the following points in mind as you work with the **Infinite Ocean** component.

**Note**
At this time the `e_VolumetricFog` console variable doesn't play well with the **Infinite Ocean** component, which can produce rendering glitches in underwater fog.

### Slices
+ A slice may hold an entity carrying an **Infinite Ocean** component, though some slice capabilities aren't yet supported for it.
+ Dynamic spawning of a slice that holds an **Infinite Ocean** component works, but the component can't be loaded asynchronously for now.
+ Only a single **Infinite Ocean** component may run at once. Adding a second one to your level, or dropping in a slice carrying another, produces a console error.
+ A scene can hold several **Infinite Ocean** components loaded together, but it's on you to track which entity owns the active one.

As an illustration, the **Start Active** parameter in the **Entity Inspector** flips the active state of whichever entity carries the **Infinite Ocean** component.

That gives you a way to keep several **Infinite Ocean** components on hand, each tuned to its own look, decide which starts on (one enabled, the rest off), and swap the active one during run time to pick the ocean being drawn.

### Parent and Child Entities
+ The surface height of the **Infinite Ocean** component is driven through the entity's **[Transform](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-transform.md)** component.
+ Set the **Transform** component's z-axis to dial in the **Infinite Ocean** component's height.
+ Because the **Infinite Ocean** component honors hierarchical transforms, a parent transform above a nested child entity feeds into the component's height.

### Ocean Bottom

Switching on the ocean bottom adds an endless plane drawn underneath the ocean. Rendered solid black, it exists chiefly to correct the depth buffer behind the water wherever the level geometry runs out.
+ With the ocean bottom in use, the **Infinite Ocean** component's parent transform drives the ocean's height. Watch for visual artifacts when that height sits near or under `0` while the ocean bottom is on.
+ By default the ocean bottom rests at height `0` (z-axis of `0`), and the parent transform leaves this alone.
+ Because the ocean surface can be transformed freely, even to negative heights under `0`, the ocean bottom is always pinned to draw a minimum of `5` meters beneath the ocean surface.
**Note**
For now, the ocean bottom is adjustable only through code.
Go to the `lumberyard_version/dev/Engine/Shaders/HWScripts/CryFX` directory.
Within the `WaterOceanBottom.cfg` shader, assign a value to the `MIN_WATER_DEPTH` parameter.
+ For a nicer-looking ocean bottom around the area players can reach, the recommendation is to build a large bottom-ocean mesh and assign it a material that fits your level's look.
