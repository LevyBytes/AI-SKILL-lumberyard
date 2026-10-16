# Cloth component: Fabric stretch properties, Tether constraints properties, Quality properties

<a id="source-fabric-stretch-properties"></a> <a id="source-tether-constraints-properties"></a> <a id="source-quality-properties"></a>

**Note**
For the **Fabric stretch** properties, let the cloth stretch by lowering the **Stiffness** of **Tether constraints** or by raising its **Scale**.

**Horizontal limit**
The stretch limit for horizontal constraints. **Horizontal multiplier** in the **Fabric stiffness** property group feeds into this property.
**0.0**: Horizontal stretch disabled.

**Vertical limit**
The stretch limit for vertical constraints. **Vertical multiplier** in the **Fabric stiffness** property group feeds into this property.
**0.0**: Vertical stretch disabled.

**Bending limit**
The stretch limit for bending constraints. **Bending multiplier** in the **Fabric stiffness** property group feeds into this property.
**0.0**: Bending stretch disabled.

**Shearing limit**
The stretch limit for shearing constraints. **Shearing multiplier** in the **Fabric stiffness** property group feeds into this property.
**0.0**: Shearing stretch disabled.

### Tether constraints properties

**Stiffness**
How stiff the tether constraints are.
**0.0**: the tether constraints switch off.
**1.0**: the tether constraints act like springs.

**Scale**
A scale factor for tether constraint **Stiffness**

### Quality properties

**Solver frequency**
The solver iterations the engine targets each second. How many iterations actually run per second depends on a range of performance factors, yet at minimum one iteration runs every frame no matter what value you choose.

**Acceleration filter iterations**
The count of iterations used to average the delta time factor that drives gravity and external acceleration.

**Remove static triangles**
Turn on to strip out triangles built entirely from static cloth particles. This helps performance, but those discarded static particles then drop out of collision and self collision calculations.


Prerequisites: [owning Cloth component context](base-properties.md).
