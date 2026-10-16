# Using Vertex Colors: Using Vertex Colors

<a id="source-using-vertex-colors"></a> <a id="source-using-vertex-colors-1"></a>

Vertex color, or vcolor, is just a color holding RGB and alpha channel values for each vertex of a mesh. You can put vertex color and alpha to work for multi-texturing, transparency, or fake ambient occlusion.

Most commonly, vertex color is multiplied against the Diffuse color, tinting or darkening the color map.

For non-color uses, the usual approach treats every color channel as an independent monochrome value set, which lets a single vertex color steer, for instance, three separate per-vertex effects.

You enable the Vertex Colors Shader Generation parameter through the Material Editor, a component of Lumberyard Editor.

For a solid example of vertex colors in action, see [Defining Vegetation Vertex Colors with a DCC Tool](../../environment/terrain-and-vegetation/adding-detail-bending-effects.md).
