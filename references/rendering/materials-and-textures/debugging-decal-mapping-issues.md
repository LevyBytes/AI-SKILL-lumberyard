# Debugging Decal Mapping Issues: Debugging Decal Mapping Issues, Debugging Deferred Decals, Debugging Decal Flicker

<a id="source-debugging-decal-mapping-issues"></a> <a id="source-debugging-decal-mapping-issues-1"></a> <a id="source-debugging-deferred-decals"></a> <a id="source-debugging-decal-flicker"></a>

Below are several approaches for debugging decals.

### Debugging Deferred Decals

What a deferred decal costs hinges on how many objects it projects across, how heavy the geometry is, and how much overdraw it produces.

To see how costly rendering a given deferred decal is, set the console variable (CVAR) `r_deferredDecalsDebug` to a value of `1`. See [Using the Console Window](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md) for more.

Inside the Lumberyard Editor viewport, deferred decals draw in red, green, and blue, and those colors signal how expensive each one is to render.
+ Red = expensive
+ Green = medium
+ Blue = cheap

Aim to position deferred decals such that they appear mostly blue.

### Debugging Decal Flicker

Should a placed decal flicker, work through these guidelines to confirm it is set up correctly.
+ Open the **Material Editor** and, in the **Shader Generation Params** pane, confirm the **Decal** parameter is turned on for every submaterial.
+ Look for overlapping layers that also have the **Decal** parameter on. The **Sort Priority** parameter decides which decal sits above the other, with higher **Sort Priority** values rendering on top of lower ones. See the [Decal Component Properties](decal/component-properties.md) for more.
+ Aside from the decals themselves, the mesh should carry no overlapping triangles. Don't offset along the surface normal, since that can still fail in certain cases and create floating parallax artifacts.
