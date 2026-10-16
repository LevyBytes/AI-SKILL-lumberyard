# Landscape Canvas Gem: Landscape Canvas Gem, Enable the Landscape Canvas Gem

<a id="source-landscape-canvas-gem"></a> <a id="source-landscape-canvas-gem-1"></a> <a id="source-enable-the-landscape-canvas-gem"></a>

****

| --- |
| This capability ships as a preview release and may change. |

The Landscape Canvas Gem delivers the Landscape Canvas Editor, a node-graph tool for authoring dynamic vegetation workflows that drive vegetation areas. It marks a big step up from the older component-based dynamic vegetation system, since you can now oversee and edit every input from a single spot and clearly trace the data flow as you build dynamic vegetation. Because the Landscape Canvas Editor borrows the same UI and UX conventions as Script Canvas, it feels intuitive and familiar.

![White Box component interface.]

**Note**
Landscape Canvas stays backwards compatible. Any Dynamic Vegetation content you authored earlier is parsed automatically, and a graph is generated for you from your existing levels.

Landscape Canvas offers five node groups that line up with the components you'd formerly have used to assemble dynamic vegetation: **Gradient Modifiers**, **Gradients**, **Shapes**, **Utilities**, and **Vegetation Areas**. The flow is to create a fresh landscape canvas asset, then lay out and wire nodes on the canvas to compose a workflow for a vegetation area.

### Enable the Landscape Canvas Gem

Before the **Landscape Canvas** Editor will be available in Lumberyard, you have to build and set up your project with the Landscape Canvas Gem turned on.

1. Through Project Configurator, add the **Landscape Canvas Gem** to your project.
**Note**
The following Gems are prerequisites for the Landscape Canvas Gem.
LmbrCentral
Vegetation
GraphCanvas
GraphModel
GradientSignal
SurfaceData

1. Set up your project.

**lmbr_waf configure**

1. Build your project.

**lmbr_waf build_*win_x64_vs2019*_profile -p all --progress**

To learn more about Gems, see the [Gems documentation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md).
