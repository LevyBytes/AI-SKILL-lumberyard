# Per vertex properties for cloth

<a id="source-per-vertex-properties-for-cloth-particle-effects-best-practices-adding-particle-libraries-creating-custom-attribute-panels-"></a> <a id="source-overview"></a> <a id="source-per-vertex-properties-for-cloth"></a> <a id="source-per-vertex-properties-for-cloth-1"></a>

This feature is in preview release and is subject to change.

Using your content tool's vertex color features, you can dial in cloth properties one particle at a time. Within the **Cloth** modifier in **FBX Settings**, you pick which vertex color stream and which color channel inside it stands for each property. You can dedicate a separate stream to each property, or pack several properties into one vertex color stream by storing them across different color channels.

**Inverse Mass**
**Inverse Mass** works out a per-cloth-particle mass value. With no vertex color stream supplied, **Inverse Mass** defaults to **1.0** on every vertex. The valid range for **Inverse Mass** runs from **0.0** to **1.0**.
An **Inverse Mass** of **0.0** drops the vertex out of the cloth simulation, so vertices set to **0.0** stay static.
Each particle's mass follows `VertexMass = 1.0/InverseMass`. So an **Inverse Mass** of **0.3** in the color channel yields a particle mass of `3.33`. A smaller **Inverse Mass** therefore means a heavier cloth particle.

**Motion Constraints**
**Motion constraints** confine a simulated cloth particle to a sphere-shaped region whose position is relative to the matching unsimulated vertex. For a detailed explanation of **Motion Constraints**, see [Cloth simulation constraints](cloth-simulation-constraints.md).
This per-vertex **Motion Constraints** property sets the sphere's radius. **Motion Constraints** accept values from **0.0** to **1.0**.
A **Motion Constraints** value of **0.0** locks the cloth particle onto its matching unsimulated vertex.

**Backstop**
**Backstop** keeps a simulated cloth particle out of a sphere-shaped region whose position is relative to the matching unsimulated vertex. Two **Backstop** properties are definable per vertex: **Backstop Offset** and **Backstop Radius**. For a detailed explanation of **Backstop**, see [Cloth simulation constraints](cloth-simulation-constraints.md).

**Backstop Offset**
**Backstop Offset** sets how far the backstop sphere sits along the normal of the matching unsimulated vertex. Its **0.0**-to-**1.0** range is remapped onto a span between **-1.0** and **1.0**.
A **Backstop Offset** of **0.0** remaps to **-1.0** and parks the backstop sphere in front of the unsimulated vertex.
A **Backstop Offset** of **1.0** parks the backstop sphere behind the unsimulated vertex.
A **Backstop Offset** of **0.5** remaps to **0.0** and parks the backstop sphere on the unsimulated vertex.

**Backstop Radius**
**Backstop Radius** works out the radius of the backstop sphere. **Backstop Radius** accepts values from **0.0** to **1.0**.
A **Backstop Radius** of **0.0** switches off the backstop for that vertex.
