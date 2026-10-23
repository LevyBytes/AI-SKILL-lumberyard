# Dynamic Vegetation Concepts: Dynamic Vegetation Concepts, Dynamic Vegetation Components

<a id="source-dynamic-vegetation-concepts"></a> <a id="source-dynamic-vegetation-concepts-1"></a> <a id="source-dynamic-vegetation-components"></a>

These are the ideas the dynamic vegetation system is built around:
+ **What** – Choosing the kind of vegetation that shows up means having prebuilt vegetation assets on hand, such as `.cgf` or `.fbx` files. Lacking your own, you can fall back on Lumberyard's vegetation assets, which ship in the Starter Game project.
+ **Where** – Whether you want a little patch of flowers or a sprawling area filled with believable varieties of plants and objects, you have the means: use local area clusters in the foreground layer for the former and coverage areas in the background layers for the latter.

Vegetation filters let you write rules that pin down the surface angles, altitudes, distances from objects, and surface types on which vegetation grows.

Vegetation blockers carve out regions where vegetation won't appear. To keep a strip clear around a house, for example, place a vegetation blocker a bit larger than the building's footprint.
+ **How** – Coupling vegetation modifiers with a fitting gradient gives vegetation a random feel in its position, scale, rotation, and alignment to the slope. Gradients also tune how often each vegetation asset turns up when you draw on several assets for a single area.
+ **If** – Surface tag emitters let you tag particular surface types — roads, rivers, oceans, meshes, and so on. Reading those tags, the dynamic vegetation system identifies the surfaces and acts on rules you set up as inclusion and exclusion lists. To have water lilies show up on every water surface, for instance, add the water volume surface tag to the inclusion list. To keep them off roads, add the road surface tag to the exclusion list.

**Example**
In the image below, grass is kept off the river and road surfaces, while pebble clusters show up only on the roads.

Illustration: Grass is excluded from the river and road surfaces, and pebble clusters appear only on road surfaces. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/dynamic-vegetation-concepts.md)).

There are a few ways to tailor your vegetation:
+ Give your vegetation areas priorities. Priority decides the sequence in which the system populates the areas.
+ Lean on adjustable gradients like the **Perlin Noise Gradient** to echo the kinds of vegetation clusters you tend to see in nature.
+ Store your tailored vegetation areas as slices, which lets you reuse them across other levels or hand them off to collaborators. Slice overrides then let you make minor or major tweaks to individual instances of the slice.

### Dynamic Vegetation Components

A typical workflow for building a fresh vegetation area begins by creating an entity and giving it a **Vegetation Layer Spawner** component. You then add the two required components to that entity, which set the area's shape and the assets it displays. After that, you can layer on optional components such as vegetation filters and modifiers.

Any further components that adjust the vegetation area — gradients, blockers, blenders — have to live on separate entities. Those separate entities can be siblings or children of the entity that holds the **Vegetation Layer Spawner** component.

The table below outlines what the dynamic vegetation components do along with the components they usually work alongside. The most frequently used components sit at the top. Where components are grouped into a category, such as vegetation filters, they're cited by that category rather than listed one by one. The optional and incompatible columns don't cover every component in each category, only the ones tied to dynamic vegetation.

****

| Primary Component Attached to an Entity | Description | Required Components | Optional Components | Incompatible Components |
| --- | --- | --- | --- | --- |
| Vegetation Layer Spawner | Primary component for creating a vegetation area. Determines layer priority and filter stage. | **Shape** component (or **Reference**), which sets the vegetation area's size and shape; **Vegetation Asset List** (or **Combiner**), which names the assets shown in the area | **Vegetation Filter** category (any number of its components); **Vegetation Modifier** category (any number of its components); **Vegetation Layer Debugger** component; **Vegetation Asset Weight Selector** component | **Gradients** category components; **Gradient Modifier** category components; **Vegetation Layer Blocker**, **Vegetation Layer Blocker (Mesh)** and **Vegetation Layer Blocker (Static)** components; **Vegetation Layer Blender** component |
| Gradients category (only one per entity) | Creates a gradient that other components such as the **Vegetation Distribution Filter** and the **Vegetation Asset Weight Selector** can reference. Provides a gradient that the referencing components use to distribute vegetation or other environmental ornaments. Gradient types include Perlin noise, white noise, image, and so on. | Some components in this category require another component. For example: the **Image Gradient** component needs a **Gradient Transform Modifier** component, while the **Constant Gradient** component needs nothing else. | You can add certain Gradient Modifier components alongside the Gradient component. | Certain Gradient Modifier components are incompatible. For a better workflow, add Gradient Modifier components to a separate entity and then reference the Gradient entity ID. |
| Gradient Modifiers category (only one per entity) | Modifies a gradient. Reference the Gradient entity ID in the Gradient Modifiers component's properties. | Some components in this category require another component. For example: the **Gradient Transform Modifier** component needs a **Shape** component, while the **Invert Gradient Modifier** component needs nothing else. | None | Some **Gradients** components; the **Vegetation Layer Spawner** component |
