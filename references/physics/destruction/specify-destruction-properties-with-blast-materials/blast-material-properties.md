# Specify destruction properties with Blast materials: Blast material properties

<a id="source-blast-material-properties"></a>

Blast materials run on the ideas of *health* and *damage*. Bonds hold chunks together. Every bond carries a certain amount of health. *Impulse forces* acting on the chunks are what deal damage to the bonds. Impulse forces produce damage two ways:
+ **Vector damage** results when impulse forces — a shock wave, wind, or gravity, for instance — act on the Blast entity.
+ **Stress damage** results from the impulse forces of impacts, like a projectile that strikes the Blast entity.

**Material name**
The material's name. Use this identifier to pick the material from the library for **Blast Family** components.

**Health**
By default each bond has a health of **1.0**. The **Health** property multiplies that default bond health to set the health for every bond in the Blast asset.
Vector damage gets subtracted from **Health**. The bond is destroyed once **Health** drops to **0.0**.
For stress damage, **Health** acts as a threshold. No damage applies unless a given tick pushes past that threshold.

**Force Divider**
Force Divider is a *hardness* divisor that holds the scale of impulse forces within a sensible range so stress damage stays limited.
Vector damage arrives as a scalar and **Force Divider** has no effect on it.
Stress damage calculations account for how many bonds are connected, which makes the asset considerably tougher to destroy. The formula for stress damage is `StressDamage=ImpulseForce/(ForceDivider*ConnectedBonds)`.

**Minimum damage threshold**
The lower limit for vector damage. A vector damage value under the minimum threshold is ignored. A vector damage value above the minimum threshold is then weighed against the **Maximum damage threshold**.

**Maximum damage threshold**
The upper limit for vector damage. A vector damage value under the maximum threshold is subtracted from **Health**. A vector damage value above the maximum threshold means only the **Maximum damage threshold** value is subtracted from **Health**.

**Stress linear factor**
During stress-damage computation, this scales the linear forces. Its default is **1.0**.

**Stress angular factor**
During stress-damage computation, this scales the angular forces. Its default is **1.0**.


Prerequisites: [owning Specify destruction properties with Blast materials context](create-blast-materials.md).
