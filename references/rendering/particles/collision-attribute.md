# Collision Attribute: Collision Attribute

<a id="source-collision-attribute"></a> <a id="source-collision-attribute-1"></a>

The **Collision** attribute is where you set how the particle's physics behavior is controlled.

**CPU Collision Attribute Parameters**

| Name | Description |
| --- | --- |
| Physics Type | Sets how the particle behaves physically. |
| Collide Terrain | Brings terrain into particle collisions. Default value: false |
| Collide Static Objects | Brings non-terrain, static objects into particle collisions. This carries a cost. Default value: false |
| Collide Dynamic Objects | Brings non-terrain, dynamic objects into particle collisions. This carries a cost. Default value: false |
| On Collide | The particle dies once it strikes the static environment. Default value: **Die** |
| Max Collision Events | Caps how many collisions the particle is allowed during its physics simulation. It applies only to particles whose Physics Type is Rigid Body. Valid values: `0` to `255`Default value: `0` |
| Bounciness | Drives the elasticity of the collision response. It applies only to particles whose Physics Type is Simple Collision. You can override it by setting Surface Type, and a special value of –1 makes the particle die on its first collision. Valid values: anyDefault value: `0` |
| Collision Fraction | Sets what fraction of the emitted particles actually run collisions. Valid values: `0` to `1`Default value: `1` |
| Collision Cutoff Distance | Sets the farthest distance from the camera at which collisions still run. A value of 0 means infinite. Valid values: `0+`Default value: `0` |
| Surface Type | Picks among a range of surface material types to drive the collision behavior. When set, Surface Type overrides Bounciness and Dynamic Friction. Default value: none |
| Dynamic Friction | The dynamic friction coefficient. When set, Surface Type overrides Dynamic Friction. It applies only to particles whose Physics Type is Simple Collision. Valid values: `0+`Default value: `1` |
| Thickness | Sets what fraction of the particle's visible radius serves as the physical radius. It applies to particles whose Physics Type is Simple Physics and to geometry particles whose Physics Type is Simple Collision. Valid values: `0+`Default value: `1` |
| Density | Sets the particle density in kg/m^3. A physically accurate example value is Water = 1000. It applies only to particles whose Physics Type is Simple Physics or Rigid Body. Valid values: `0+`Default value: `1000` |

**GPU Collision Attribute Parameters**

| Name | Description |
| --- | --- |
| Depth Collision | Sets how the particle behaves physically. |
| Cubemap Far Plane | Sets the far plane distance used for cubemap depth buffer generation. Default value: `20` |
| Die on Collide | The particle dies once it strikes the static environment. Default value: **Die** |
| Bounciness | Drives the elasticity of the collision response. It applies only to particles whose Physics Type is Simple Collision. You can override it by setting Surface Type, and a special value of –1 makes the particle die on its first collision.Valid values: anyDefault value: `0` |
| Thickness | Sets what fraction of the particle's visible radius serves as the physical radius. It applies only to particles whose Physics Type is Simple Physics.Valid values: `0+`Default value: `1` |
