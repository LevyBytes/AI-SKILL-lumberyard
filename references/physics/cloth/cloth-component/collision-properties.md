# Cloth component: Collision properties, Self Collision properties, Fabric stiffness properties, Fabric compression properties

<a id="source-collision-properties"></a> <a id="source-self-collision-properties"></a> <a id="source-fabric-stiffness-properties"></a> <a id="source-fabric-compression-properties"></a>

**Friction**
Governs how much friction arises between cloth particles and colliders.
**0.0**: turns **Friction** off.

**Mass scale**
Governs how fast a cloth particle's mass ramps up while it collides.
**0.0**: turns **Mass scale** off.

**Continuous detection**
With continuous collision detection, the engine works out the time of impact between cloth particles and colliders for cleaner collisions.
That quality boost can cost performance, so reserve **Continuous detection** for cases that genuinely need it.

**Affects static cloth particles**
Turn on so colliders are allowed to push static cloth particles around. A static cloth particle is one whose inverse mass is **0.0**.

### Self Collision properties

**Distance**
In meters, the smallest gap that colliding cloth particles have to keep between one another.
**0.0**: **Self collision** disabled.

**Stiffness**
How stiff the self collision constraints are.
**0.0**: **Self collision** disabled.

### Fabric stiffness properties

**Horizontal**
The stiffness value used for horizontal stretch and compression constraints.
**0.0**: none of those horizontal constraints exist.

**Horizontal multiplier**
A scale value used for horizontal stretch and compression constraints.
**0.0**: none of those horizontal constraints are applied.
**1.0**: those horizontal constraints apply in full.

**Vertical**
The stiffness value used for vertical stretch and compression constraints.
**0.0**: none of those vertical constraints exist.

**Vertical multiplier**
A scale value used for vertical stretch and compression constraints.
**0.0**: none of those horizontal constraints are applied.
**1.0**: those horizontal constraints apply in full.

**Bending**
The stiffness value used for bending constraints. It controls how readily a cloth folds over onto itself.
**0.0**: No bending constraints.

**Bending multiplier**
A scale value used for bending constraints.
**0.0**: none of the bending constraints are applied.
**1.0**: the bending constraints apply in full.

**Shearing**
The stiffness value used for shearing constraints. It controls how readily a cloth twists.
**0.0**: no shearing constraints exist.

**Shearing multiplier**
A scale value used for shearing constraints.
**0.0**: none of the shearing constraints are applied.
**1.0**: the shearing constraints apply in full.

### Fabric compression properties

**Horizontal limit**
The compression limit for horizontal constraints. **Horizontal multiplier** in the **Fabric stiffness** property group feeds into this property.
**0.0**: Horizontal compression disabled.

**Vertical limit**
The compression limit for vertical constraints. **Vertical multiplier** in the **Fabric stiffness** property group feeds into this property.
**0.0**: Vertical compression disabled.

**Bending limit**
The compression limit for bending constraints. **Bending multiplier** in the **Fabric stiffness** property group feeds into this property.
**0.0**: Bending compression disabled.

**Shearing limit**
The compression limit for shearing constraints. **Shearing multiplier** in the **Fabric stiffness** property group feeds into this property.
**0.0**: Shearing compression disabled.


Prerequisites: [owning Cloth component context](base-properties.md).
