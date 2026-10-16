# White Box Gem: White Box Gem, What is white boxing?, Enable the White Box Gem, White Box component information

<a id="source-white-box-gem"></a> <a id="source-white-box-gem-1"></a> <a id="source-what-is-white-boxing"></a> <a id="source-enable-the-white-box-gem"></a> <a id="source-white-box-component-information"></a>

****

| --- |
| This feature is an [experimental] release and is subject to change. |

The White Box Gem delivers two tools as components — the **White Box** component and the **White Box Collision** component. Reach for the **White Box** component to rough out proxy geometry for your entities quickly, and pair the **White Box Collision** component with it to give those entities a collision surface for PhysX simulations.

### What is white boxing?

*White boxing* names a fast, iterative design process. Using simple modeling tools, you create proxy geometry that pins down the shape and dimensions of 3D objects and environments. The geometry this produces sits at a very low polygon count yet captures the size and shape of the eventual assets reasonably well. White box entities carry a basic material — and, where needed, simple collision and physics materials. Once made, these process entities can pass to artists who refine them into polished production entities.

Within Lumberyard you build entities with the White Box component, using its editing tools to sketch 3D assets fast as the building blocks of a level. Since white box meshes are made in Lumberyard Editor through the component entity system, those entities can also pick up functionality from other components, scripts among them. A quick build-and-test loop lets you arrive at refined, working entities before you commit to production-ready art. The white box geometry and entities that result then act as templates for the production assets. The whole approach is fast, deeply iterative, and easy on the budget.

### Enable the White Box Gem

For the **White Box** and **White Box Collision** components to be available in Lumberyard, build and configure your project with the White Box Gem turned on.

**To enable the White Box Gem**

1. Use Project Configurator to add the **White Box Gem** to your project.
**Note**
The White Box Gem has no dependencies. That said, if you plan to use the **White Box Collision** component, enable the PhysX Gem as well.

1. Configure your project. Use the following command.

```
   lmbr_waf configure
```

1. Build your project. Use the following command.

```
   lmbr_waf build_win_x64_vs2019_profile -p all --progress
```

For more on Gems, see the [Gems documentation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md).

### White Box component information

For details on the **White Box** component, see [White Box component](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-white-box.md).

For details on the **White Box Collision** component, see [White Box Collider component](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-white-box-collider.md).
