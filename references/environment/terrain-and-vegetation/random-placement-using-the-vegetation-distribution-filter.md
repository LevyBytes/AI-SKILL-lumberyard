# Random Placement Using the Vegetation Distribution Filter: Random Placement Using the Vegetation Distribution Filter

<a id="source-random-placement-using-the-vegetation-distribution-filter"></a> <a id="source-random-placement-using-the-vegetation-distribution-filter-1"></a>

By capping how much vegetation the **Vegetation Layer Spawner** component puts down, the **Vegetation Distribution Filter** component produces a randomly-placed appearance.

Before you run through the procedure below, make sure you have:
+ At least one asset defined in your vegetation layer.
+ An entity holding a gradient component. For instructions, see [Creating a Gradient Entity](creating-weight-based-random-selection/preparing-the-vegetation-entity.md).

**To create random distribution**

1. In the **Entity Outliner**, pick the entity that holds the **Vegetation Layer Spawner** component.

1. Over in the **Entity Inspector**, hit **Add Component**, then pick **Vegetation Distribution Filter**.

1. Within the **Vegetation Distribution Filter** component's properties, click the target button next to **Gradient Entity Id**.

1. Back in the **Entity Outliner**, choose the **Gradient** entity.

1. (Optional) Tune the **Threshold Min** and **Threshold Max** values to set how much of the gradient shows through in the vegetation.
