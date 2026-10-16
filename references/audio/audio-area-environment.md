# Audio Area Environment: Audio Area Environment, Audio Area Environment Properties, Using the Audio Area Environment Component

<a id="source-audio-area-environment"></a> <a id="source-audio-area-environment-1"></a> <a id="source-audio-area-environment-properties"></a> <a id="source-using-the-audio-area-environment-component"></a>

The **Audio Area Environment** component lets you layer environment effects onto sounds that an entity sets off. It also requires that you add a shape component alongside it.

### Audio Area Environment Properties

The **Audio Area Environment** component has the following properties:

**Broad-phase Trigger Area**
Point this property at an entity that carries a trigger area and a shape. That trigger area handles broad-phase checks. The **Audio Area Environment** component watches every entity that crosses into the trigger area.
Default: None

**Environment name**
The [Audio Translation Layer (ATL)](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/audio-default-controls.md) environment to apply to entities within the area, by name.
Default: None

**Environment fade distance**
The band around a shape within which the environment amounts taper according to how far an entity sits from the shape. Only positive, non-zero values count.
Default: 1.0

### Using the Audio Area Environment Component

Getting the **Audio Area Environment** component going takes two entities. The second one links back to the **Audio Area Environment** component on the first and serves as a broad-phase trigger area. Once they're set up right, any entity that crosses near or through the first entity's inner shape gets an environment amount applied to whatever sounds it triggers.

**To set up the Audio Area Environment component**

1. In Lumberyard Editor, right-click your level's viewport and click **Create new component entity**.

1. Click **Tools**, **Entity Inspector**. Confirm that your new component entity is selected in the viewport.

1. In the **Entity Inspector**, click **Add Component**, **Shape**, then pick one of the shape options.

1. Click **Add Component**, **Audio**, **Audio Area Environment**.

1. Run through steps 1 – 4 again to add a second entity carrying a **Shape** (any) component and a **Trigger Area** component (found under **Scripting**).

1. Position and size the two entities so that these conditions hold:
   + The second entity's shape fully surrounds the first entity's shape.
   + The second entity's shape exceeds the first entity's shape by at least the **Environment fade distance** value. That margin lets the **Audio Area Environment** component gauge an entity's distance from the inner shape once the entity enters the outer trigger area.

1. (Optional) In the **Entity Inspector**, on the **Trigger Area** component, use the **Tag Filters** to exclude any entities that the **Audio Area Environment** component should leave alone.
