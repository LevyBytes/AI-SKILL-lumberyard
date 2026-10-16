# BlastFamilyDamageRequestBus nodes: BlastFamilyDamageRequestBus nodes

<a id="source-blastfamilydamagerequestbus-nodes"></a>

**Capsule Damage**
Chunks and bonds no farther than **minRadius** from either **position0** or **position1** take full damage. Past that, damage falls off linearly until the distance reaches **maxRadius**.

**Destroy Actor**
Tears down the actors belonging to the destroyed object that the given entity uses.

**Get Family Id**
Hands back the entity id of the given entity's **Blast Family**.

**Impact Spread Damage**
Chunks and bonds no farther than **minRadius** from **position** take full damage. Past that, damage falls off until the distance reaches **maxRadius**. That falloff is computed with BFS over the support graph rather than Euclidean distances.

**Radial Damage**
Chunks and bonds no farther than **minRadius** from **position** take full damage. Past that, damage falls off linearly until the distance reaches **maxRadius**.

**Shear Damage**
Bonds orthogonal to **normal** take full damage, while bonds parallel to it take none. How much chunks are damaged depends on their distance to **position**. Between **minRadius** and **maxRadius** the damage falloff is linear.

**Stress Damage**
Stress damage is applied with a **force** vector rather than a scalar value. The damage propagates between bonds according to the support graph.

**Triangle Damage**
Chunks and bonds that intersect a triangle whose vertices are **position0**, **position1**, and **position2** all take full damage.
