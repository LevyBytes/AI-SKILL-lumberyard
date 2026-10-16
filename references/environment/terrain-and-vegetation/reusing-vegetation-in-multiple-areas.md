# Reusing Vegetation in Multiple Areas: Reusing Vegetation in Multiple Areas

<a id="source-reusing-vegetation-in-multiple-areas"></a> <a id="source-reusing-vegetation-in-multiple-areas-1"></a>

Once your vegetation entity exists, you can have that same tailored vegetation show up somewhere else by pointing it at a different shape. For instance, after building a forest patch that holds your level's vegetation assets and layout, you can spin up another entity with a new shape and reference that shape for the vegetation. Thanks to this, the same vegetation gets reused across different parts of the level without building a fresh vegetation entity every time.

**To reuse vegetation in a new area**

1. In the **Entity Inspector**, select the **BasicCoverage** entity.

1. Right-click the entity, choose **Create child entity**, and name it *Cylinder(PlacementTest)*.

1. Click **Add Component** and select the **Cylinder Shape** component.

1. Select the **Cylinder(PlacementTest)** entity and move it away from the vegetation area.

1. Select the **BasicCoverage** entity.

1. On the **Vegetation Reference Shape** component, for **Shape Entity Id**, specify the **Cylinder(PlacementTest)** entity.
**Example**

Now the vegetation shows up inside the cylinder rather than the box shape.
