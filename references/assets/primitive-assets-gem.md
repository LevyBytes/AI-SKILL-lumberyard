# Primitive Assets Gem: Primitive Assets Gem

<a id="source-primitive-assets-gem"></a> <a id="source-primitive-assets-gem-1"></a>

What the Primitive Assets Gem supplies are unit-size (1x1x1) primitive objects, physics-enabled and wearing a gray checkerboard texture. That texture is RGB middle gray (127,127,127) and sRGB middle gray (187,187,187), and diffuse, normal, and specular maps ship with it. Each primitive model comes with import settings, a material, and a slice; every slice holds the object mesh together with the right **Shape** and **Rigid Body Physics** components. Use them to drop cube, sphere, and cylinder objects into a level and move them around, set up a placeholder, or kick the tires on Lumberyard Editor features.

The primitive objects' asset files live in the `\lumberyard_version\dev\Gems\PrimitiveAssets\Assets` directory.

There are two ways to bring the primitive objects into a game project:
+ Spin up a fresh project from the **Default** template in the Project Configurator. Projects made from that template get the Primitive Assets Gem turned on automatically.
+ Switch the Primitive Assets Gem on for a project you already have, in the Project Configurator.

For more information, see [Creating a Game Project in Lumberyard](../projects/creating-and-switching-game-projects/project-templates.md).

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-primitive-assets.md)
