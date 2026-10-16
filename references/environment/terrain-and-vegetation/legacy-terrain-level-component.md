# Legacy Terrain level component

<a id="source-legacy-terrain-level-component"></a> <a id="source-legacy-terrain-level-component-1"></a> <a id="source-resize-legacy-terrain"></a> <a id="source-generate-a-legacy-terrain-texture"></a> <a id="source-use-physx-or-legacy-physics-with-legacy-terrain"></a>

Switching on the legacy terrain system is what the **Legacy Terrain** level component does. The component behaves like a switch. Add the **Legacy Terrain** level component to a level and terrain shows up and becomes editable. Take the **Legacy Terrain** level component back out of the level and terrain disappears and can no longer be edited. Adding or removing the Legacy Terrain level component does no harm to your data. The existing terrain heightmap and texture data stays whole even after the **Legacy Terrain** level component leaves the level.

**Note**
Because the **Legacy Terrain** component is a *level component*, you add it to the level by way of the **Level Inspector**.

![The Legacy Terrain level component for Lumberyard.]

**To enable the Legacy Terrain system in a level**

1. Within the Lumberyard Editor, bring up the **Level Inspector** by clicking its tab, or by selecting **Level Inspector** under **Tools** on the main menu bar.

1. From the **Level Inspector**, choose **Add Component**. Within the components list, choose **Legacy Terrain**.

The terrain shows up in the **Perspective** view.

**Note**
Since it is merely a switch that turns on the legacy terrain system, the **Legacy Terrain** level component carries no properties.

### Resize legacy terrain

A *heightmap*, which is a gray scale texture holding elevation data, together with a *meters per texel* property is what sets the terrain size. The meters per texel property fixes how texels in the heightmap relate to terrain size in world space. A **1024** x **1024** heightmap at **1** meter per texel yields a terrain measuring 1.024 square kilometers. Each heightmap texel maps to one square meter of terrain.

![Resize Terrain options in Lumberyard.]

**To resize terrain**

1. From the Lumberyard Editor main menu bar, bring up the **Terrain Editor** by selecting **Terrain Editor** under **Tools** on the main menu bar.

1. On the **Terrain Editor** main menu bar, select **Resize Terrain** from the **Modify** menu.

1. Choose from the lists to fix the **Heightmap Resolution** and **Meters Per Texel** properties for the legacy terrain.

### Generate a legacy terrain texture

Lumberyard Editor is where terrain textures for the legacy terrain system get generated.

![Generate Terrain Texture options in Lumberyard.]

**To generate a legacy terrain texture**

1. Within the Lumberyard Editor main menu bar, choose the **Game** menu.

1. Under the **Game** menu, choose the **Terrain** group, then **Generate Terrain Texture**.

1. Pick one of the **Texture Dimensions** options in the **Generate Terrain Texture** window and choose **OK**.

### Use PhysX or legacy physics with legacy terrain

When your project relies on legacy physics components, the terrain and physics entities interact with no extra setup needed.

When your project relies on the PhysX system, you have to add a **PhysX Terrain** level component so PhysX entities can interact with the terrain. You add the **PhysX Terrain** level component within the **Level Inspector**, right alongside the **Legacy Terrain** level component.

![Add a PhysX Terrain component in Lumberyard.]

**To enable PhysX with the Legacy Terrain system in a level**

1. Within the Lumberyard Editor, bring up the **Level Inspector** by clicking its tab, or by selecting **Level Inspector** under **Tools** on the main menu bar.

1. Choose **Add Component** in the **Level Inspector** and select **PhysX Terrain** from the components list.

**Important**
For historical reasons, the **PhysX Terrain** component can be added to the level through the **Entity Inspector**, but this is **not** recommended. That path remains only for compatibility's sake. The **PhysX Terrain** component should never be instantiated more than once within a level. Going forward, and for new projects, use the **Level Inspector** to add the **PhysX Terrain** level component to the level.
