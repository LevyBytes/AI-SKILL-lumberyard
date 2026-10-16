# White Box component: White Box component, White Box properties, White Box edit mode, Move

<a id="source-white-box-component"></a> <a id="source-white-box-component-1"></a> <a id="source-white-box-properties"></a> <a id="source-white-box-edit-mode"></a> <a id="source-move"></a>

| --- |
| This feature is an [experimental] release and is subject to change.  |

The **White Box** component gives you a way to block out 3D proxy meshes right in Lumberyard Editor. Drop a **White Box** component on an entity, pick a primitive shape to serve as the basis of your proxy mesh, then switch into edit mode to reach the tools for rapidly roughing out a mesh for the entity.

Because it's built as a component, **White Box** lets you produce well-defined entities that, inside Lumberyard Editor, faithfully stand in for how big the final production entity is, what it looks like, and what it does, all before you sink time and effort into modeling finished assets. Meshes built with **White Box** can be written to disk as white box mesh assets (`.wbm`) and reused across other **White Box** components. They can also be exported to `.obj` files for use as a template in a third-party 3D modeling application to build final production assets.

**Topics**
+ [White Box properties](white-box-properties.md)
+ [White Box edit mode](white-box-properties.md)

### White Box properties

****Default Shape****
The white box mesh's default primitive shape. From the list you pick a primitive shape, or opt to load a saved white box mesh (`.wbm`) asset. A default primitive measures one meter in world space.

**White Box default shapes:**
+ **Cube**
+ **Tetrahedron**
+ **Icosahedron**
+ **Cylinder**
+ **Sphere**
+ **Custom Mesh Asset**
Choosing **Custom Mesh Asset** brings up a **Mesh Asset** file field in the component interface beneath **Default Shape**, which you use to select a saved white box mesh (`.wbm`) asset.

****Save as asset****
Write the proxy mesh out to a white box mesh (`.wbm`) asset. The saved (`.wbm`) asset can be loaded into other **White Box** components. The `.wbm` file behaves like an instance, so any edit you make to the mesh propagates to every **White Box** component using that `.wbm` file.

****Tint****
Choose a tint color for the white box mesh. Click the swatch to bring up a color picker, or type comma-separated red, blue, and green 8-bit values into the field to set a tint color for the **White Box** component.

****Use Texture****
Switch on **Use Texture** to put a checkerboard texture on the white box mesh. Each square measures half a meter, and the texture projects onto the mesh's local X, Y, and Z axes. That keeps an easy size reference for the proxy mesh no matter how the entity is oriented in the level.

****Visible****
Switch on **Visible** to keep the white box mesh visible at runtime. When you're using White Box to build custom invisible collision meshes, turn off the **Visible** property to hide the mesh at runtime.

****Edit****
Click this button to enter edit mode and reshape the white box mesh. For details on editing the mesh, see [White Box edit mode](white-box-properties.md). The same button (now labeled **Done**) takes you back out of edit mode.

****Export****
Send the mesh out to a `.obj` file. That `.obj` file can be opened in a 3D modeling application and used as a template for building the entity's production mesh asset.

### White Box edit mode

Edit mode lets you block out entity meshes quickly in Lumberyard Editor: select and drag the white box mesh's faces, edges, and vertices. Begin by putting a **White Box** component on an entity, picking a default primitive shape from the **White Box** component interface, then clicking **Edit** to drop into edit mode.

### Move

****Move polygon****

1. Hover over a polygon.

1. Hold the left mouse button.

1. Drag the polygon along its normal.

**Move edge**

1. Hover over an edge.

1. Hold the left mouse button.

1. Drag the edge.

**Move vertex**

1. Hover over a vertex. The vertex will highlight.

1. Hold the left mouse button.

1. Drag the vertex along the edge guides.
