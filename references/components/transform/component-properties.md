# Transform

<a id="source-transform-tube-shape-visarea-creating-an-entity-"></a> <a id="source-overview"></a> <a id="source-transform"></a> <a id="source-transform-1"></a> <a id="source-transform-component-properties"></a> <a id="source-values"></a> <a id="source-network-sync"></a> <a id="source-ebus-request-bus-interface"></a> <a id="source-getlocaltm"></a>

An entity's translation, rotation, and scale in the 3D world are all driven by the **Transform** component. Create an entity in Lumberyard Editor and a **Transform** component comes attached automatically. Translation is where the entity sits in coordinates (the x, y, and z axes). Rotation is how many degrees the entity is turned about its center. Scale is the entity's size measured against its original dimensions.

The term *world space* describes an entity's absolute translation, rotation, and scale within the level. When a child hangs off a parent entity, *local space* describes that child's translation, rotation, and scale taken relative to its parent.

### Transform Component Properties

These are the properties of the **Transform** component:

**Parent entity**
Whichever entity is set as the parent. With a parent assigned, the **Transform** component tracks along with that parent entity.

### Values

These are the values of the **Transform** component:

**Translate**
The local position, measured relative to the parent, in meters.

**Rotate**
The local rotation, measured relative to the parent, in degrees.

**Scale**
The local scale.

**Parent activation**
Sets how the transform behaves once the parent entity activates.

**Static**
Entities that stay put at run time. A number of Lumberyard systems handle static entities differently from movable ones — the renderer, for example, can optimize static entities so they cost less to draw.

### Network Sync

These are the network sync options of the **Transform** component:

**Sync to replicas**
Has the Transform component sync within a networked game. Enable it and you must also attach the [Network Binding](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-network-binding.md) component; otherwise the entity is not replicated and the interpolation options have no effect.

**Position Interpolation**
Smooths position across network updates and interruptions. Handy when your objects move and you spot visual jitter or abrupt orientation shifts caused by network conditions.

**Rotation Interpolation**
Smooths rotation across network updates and interruptions. Handy when your objects rotate and you spot visual jitter or abrupt orientation shifts caused by network conditions.

**Note**
Scale interpolation is not supported by the **Transform** component.

### EBus Request Bus Interface

For the **Transform** component, the request bus is **TransformBus**. An entity's transform is its translation, rotation, and scale information.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

The request functions below pair with the EBus interface so your game's other components can communicate.

### GetLocalTM

Hands back the entity's local transform, leaving out the parent entity's transform.

**Parameters**
None

**Return**
Entity's local transform.
