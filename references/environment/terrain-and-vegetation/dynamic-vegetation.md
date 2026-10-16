# Dynamic vegetation: Dynamic vegetation

<a id="source-dynamic-vegetation"></a> <a id="source-dynamic-vegetation-1"></a>

The dynamic vegetation system relies on vegetation components to shape vegetation coverage for worlds of any scale. Putting the system to use requires enabling the **Vegetation** gem for your game project.

For details, see [Enabling Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-using-project-configurator.md).

Illustration: Example of vegetation landscape that you can achieve by using dynamic vegetation. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/dynamic-vegetation-intro.md)).

By mixing components from the vegetation category with those from others, you can do the following:
+ Build up layers of background vegetation and stake out local vegetation areas around environmental objects and points of interest like buildings.
+ Lay down vegetation through live WYSIWYG (what you see is what you get) vegetation authoring.
+ Rework any facet of vegetation at any stage of development without starting over. Every edit is nondestructive and spreads quickly across the level.
+ Construct rich ecological biomes within a single nested slice that holds many layers of broad coverage for blending across regions or a whole world.
+ Set vegetation to take root only on certain surfaces. Components let you dictate where vegetation may grow, such as across a band of ground slope angles or at particular altitudes.

In several respects the dynamic vegetation system works together with the [static vegetation system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-intro.md). A couple of examples:
+ The same assets serve both the dynamic and the static vegetation systems
+ Static vegetation can be set up to block out dynamic vegetation

Here is how dynamic vegetation diverges from static vegetation.

****

|  | Dynamic Vegetation | Static Vegetation |
| --- | --- | --- |
| World size | Limited only by Lumberyard maximum world size | Maximum of 2K–4K |
| Templates | Slices | Not templatable |
| Saved as | Procedural mechanisms | Static placement data |
| Generated | In-game just-in-time placement | As level data |

Components from other categories let you take dynamic vegetation further still. To unlock everything the dynamic vegetation system can do, enable the gems below.

**Vegetation gem (required)**
Supplies the dynamic vegetation system together with the core vegetation components. They form the basis for building areas and registering those areas with the system.

**Gradient Signal gem (dependency)**
Supplies the gradient and gradient modifier components that are central to the procedure-driven approach behind dynamic vegetation. The gradient components emit assorted gradient signals, including random noise and Perlin noise. The gradient modifier components then adjust and blend those gradient signals.
Feeding gradient signals into modifier components (positional jitter, for one) or filter components (vegetation distribution, for one) yields believably random expressions of vegetation across the game world.

**Surface Data gem (dependency)**
Lets surfaces such as terrain or meshes give off signals, or tags, that announce their surface type. A vegetation surface mask filter then lets you either allow vegetation onto a particular surface via an inclusion list or keep it off via an exclusion list. Those same tags can also be recaptured as a gradient signal through the **Surface Mask Gradient** component.

**FastNoise gem (optional)**
Supplies an expressive **FastNoise Gradient** component capable of generating a wide range of procedural noise variations. Within the Lumberyard **Entity Inspector**, the **FastNoise Gradient** component shows up under the **Gradient** category. You work with it the same way as any other gradient component.

**Topics**
+ [Dynamic Vegetation Concepts](dynamic-vegetation-concepts.md)
+ [Dynamic Vegetation Procedures](dynamic-vegetation-procedures.md)
