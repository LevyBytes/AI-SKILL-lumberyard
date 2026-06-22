# Transform, Tube Shape, Visarea, Creating An Entity ...

> Lumberyard VFX, Particles, and Rendering reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Transform; Tube Shape; VisArea; Creating an Entity; Using the `sys_asserts` Console Variable \(CVAR\).

## Transform

### Transform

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
Has the Transform component sync within a networked game. Enable it and you must also attach the [Network Binding](component-network-binding.md) component; otherwise the entity is not replicated and the interpolation options have no effect.

**Position Interpolation**
Smooths position across network updates and interruptions. Handy when your objects move and you spot visual jitter or abrupt orientation shifts caused by network conditions.

**Rotation Interpolation**
Smooths rotation across network updates and interruptions. Handy when your objects rotate and you spot visual jitter or abrupt orientation shifts caused by network conditions.

**Note**
Scale interpolation is not supported by the **Transform** component.

### EBus Request Bus Interface

For the **Transform** component, the request bus is **TransformBus**. An entity's transform is its translation, rotation, and scale information.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

The request functions below pair with the EBus interface so your game's other components can communicate.

### GetLocalTM

Hands back the entity's local transform, leaving out the parent entity's transform.

**Parameters**
None

**Return**
Entity's local transform.

### SetLocalTM

Sets the entity's local transform, taken relative to its parent entity, and alerts every listener.

**Parameters**
Entity's local transform.

**Return**
None

### GetWorldTM

Hands back the entity's world transform, the parent entity's transform included.

**Parameters**
None

**Return**
Entity's world transform.

### SetWorldTM

Sets the world transform and alerts every listener.

**Parameters**
Entity's world transform.

**Return**
None

### GetLocalAndWorld

Pulls back both the entity's local and world transforms.

**Parameters**
Transform [out] – Local transform, relative to parent entity.
Transform [out] – World transform.

**Return**
None

### SetWorldTranslation

Sets the entity's translation in world space.

**Parameters**
New world space location, in x, y, and z coordinates.
Type: Vector3

**Return**
None

### SetLocalTranslation

Sets the entity's translation in local space, taken relative to its parent entity.

**Parameters**
New local space location, in x, y, and z coordinates.
Type: Vector3

**Return**
None

### GetWorldTranslation

Fetches the entity's translation in world space.

**Parameters**
None

**Return**
Entity's world space, in x, y, and z coordinates.
Type: Vector3

### GetLocalTranslation

Fetches the entity's translation in local space, taken relative to its parent entity.

**Parameters**
None

**Return**
Entity's local space, in x, y, and z coordinates.
Type: Vector3

### MoveEntity

Shifts the entity through world space.

**Parameters**
Offset in world space, in x, y, and z coordinates.
Type: Vector3

**Return**
None

### SetWorldX

Sets the entity's x-axis translation coordinate in world space.

**Parameters**
X-axis coordinate in world space.
Type: Float

**Return**
None

### SetWorldY

Sets the entity's y-axis translation coordinate in world space.

**Parameters**
Y-axis coordinate in world space.
Type: Float

**Return**
None

### SetWorldZ

Sets the entity's z-axis translation coordinate in world space.

**Parameters**
Z-axis coordinate in world space.
Type: Float

**Return**
None

### GetWorldX

Fetches the entity's x-axis translation coordinate in world space.

**Parameters**
None

**Return**
X-axis coordinate in world space.
Type: Float

### GetWorldY

Fetches the entity's y-axis translation coordinate in world space.

**Parameters**
None

**Return**
Y-axis coordinate in world space.
Type: Float

### GetWorldZ

Sets the entity's z-axis translation coordinate in world space.

**Parameters**
None

**Return**
Z-axis coordinate in world space.
Type: Float

### SetLocalX

Sets the entity's x-axis translation coordinate in local space.

**Parameters**
X-axis coordinate in local space.
Type: Float

**Return**
None

### SetLocalY

Sets the entity's y-axis translation coordinate in local space.

**Parameters**
Y-axis coordinate in local space.
Type: Float

**Return**
None

### SetLocalZ

Sets the entity's z-axis translation coordinate in local space.

**Parameters**
Z-axis coordinate in local space.
Type: Float

**Return**
None

### GetLocalX

Fetches the entity's x-axis translation coordinate in local space.

**Parameters**
None

**Return**
X-axis coordinate in local space.
Type: Float

### GetLocalY

Fetches the entity's y-axis coordinate in local space.

**Parameters**
None

**Return**
Y-axis coordinate in local space.
Type: Float

### GetLocalZ

Fetches the entity's z-axis coordinate in local space.

**Parameters**
None

**Return**
Z-axis coordinate in local space.
Type: Float

### GetWorldRotation

Fetches, in radians, the angle about each principle axis by which the world transform is rotated, given in this order: z-axis, y-axis, x-axis.

**Parameters**
None

**Return**
The Euler angles in radians, which indicate the degree of rotation around each principle axis.
Type: Vector3

### GetWorldRotationQuaternion

Fetches the quaternion standing in for the world rotation.

**Parameters**
None

**Return**
The quaternion that represents the world rotation.
Type: Quaternion

### SetLocalRotation

Sets the local rotation about each principle axis, given in this order: z-axis, y-axis, x-axis.

**Parameters**
The Vector3 denoting radian angles of the rotations around each principle axis.
Type: Vector3

**Return**
None

### SetLocalRotationQuaternion

Sets the local rotation matrix from a quaternion.

**Parameters**
The local rotation matrix.
Type: Quaternion

**Return**
None

### RotateAroundLocalX

Turns the entity about the local x-axis by a radian angle.

**Parameters**
The radian angle to rotate around the local x-axis.
Type: Float

**Return**
None

### RotateAroundLocalY

Turns the entity about the local y-axis by a radian angle.

**Parameters**
The radian angle to rotate around the local y-axis.
Type: Float

**Return**
None

### RotateAroundLocalZ

Turns the entity about the local z-axis by a radian angle.

**Parameters**
The radian angle to rotate around the local z-axis.
Type: Float

**Return**
None

### GetLocalRotation

Fetches, in radians, the angle about each principle axis by which the local transform is rotated, given in this order: z-axis, y-axis, x-axis.

**Parameters**
None

**Return**
Indicates how much in radian is rotated around each principle axis.
Type: Vector3

### GetLocalRotationQuaternion

Fetches the quaternion standing in for the local rotation.

**Parameters**
None

**Return**
The quaternion that represents the local rotation.
Type: Quaternion

### SetLocalScale

Sets the transform's local scale.

**Parameters**
Local scale of the transform, in x, y, and z coordinates.
Type: Vector3

**Return**
None

### SetLocalScaleX

Sets the transform's local scale on the x-axis.

**Parameters**
X-axis coordinate for the local scale.
Type: Float

**Return**
None

### SetLocalScaleY

Sets the transform's local scale on the y-axis.

**Parameters**
Y-axis coordinate for the local scale.
Type: Float

**Return**
None

### SetLocalScaleZ

Sets the transform's local scale on the z-axis.

**Parameters**
Z-axis coordinate for the local scale.
Type: Float

**Return**
None

### GetLocalScale

Fetches the scale value along each axis in local space.

**Parameters**
None

**Return**
Scale value for each axis in local space.
Type: Vector3

### GetWorldScale

Fetches the scale value along each axis in world space. Be aware that when the transform is rotated and inherits a parent transform scale, it becomes skewed, so the world scale this function returns is not reliable.

**Parameters**
None

**Return**
Scale values for each axis in world space.
Type: Vector3

### GetParentId

Hands back the ID of the parent entity. When the entity has no parent, the returned entity ID is invalid.

**Parameters**
None

**Return**
EntityID of the parent
Type: Int

### SetParent

Assigns the entity's parent entity and alerts every listener. The entity's local transform is relocated into the parent entity's space so its world transform is kept intact.

**Parameters**
EntityId – Parent entity ID
Type: Int

**Return**
None

### SetParentRelative

Assigns the entity's parent entity, shifts the transform relative to that parent, and alerts every listener. This one treats the world transform as a local transform and shifts it relative to the parent entity.

**Parameters**
EntityId – Parent entity ID
Type: Int

**Return**
None

### GetChildren

Hands back the entity IDs of this entity's immediate children.

**Parameters**
None

**Return**
Vector of EntityIds

### GetAllDescendants

Hands back the entity IDs of every descendant of the entity — its children, their children, and onward. The IDs come back in breadth-first order.

**Parameters**
None

**Return**
Vector of EntityIds

### GetEntityAndAllDescendants

Hands back the entity ID of the entity together with all of its descendants — its children, their children, and onward. The IDs come back in breadth-first order, with this entity's own ID leading the list.

**Parameters**
None

**Return**
Vector of EntityIds

### IsStaticTransform

Reports whether the transform is static. A static transform stays put and ignores any request to move it.

**Parameters**
None

**Return**
Boolean

### EBus Notification Bus Interface

For the **Transform** component, the notification bus is **TransformNotificationBus**. The notification functions below pair with the EBus interface so your game's other components can communicate.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### OnTransformChanged

Flags that the entity's local or world transform has changed.

**Parameters**
Transform – The new local transform of the entity
Transform – The new world transform of the entity

### OnParentChanged

Flags that the entity's parent has changed.

**Parameters**
EntityId – The entity ID of the previous parent. This ID is invalid when there was no previous parent.
EntityId – The entity ID of the new parent. This ID is invalid when there is no new parent.

### OnChildAdded

Flags that a child has been added to the entity.

**Parameters**
EntityId – The entity ID of the added child

### OnChildRemoved

Flags that a child has been removed from the entity.

**Parameters**
EntityId – The entity ID of the removed child

## Tube Shape

### Tube Shape

****

| --- |
| This feature is in [preview] release and is subject to change. |

Build tube-shaped volumes that run along a spline with the **Tube Shape** component. Start by attaching the **[Spline](component-spline.md)** component to an entity to lay out its path. Then, in the **Tube Shape** component, set a radius to govern the volume. The radius can differ from one spline vertex to the next.

**Note**
The **[Spline](component-spline.md)** component is required by the **Tube Shape** component.

**Topics**
+ [Tube Shape Properties](#tube-shape-properties)
+ [EBus Request Bus Interface](#tube-shape-ebus-request-bus-interface)

**Example Tube Shape Component**

![[Example Tube Shape component in Lumberyard Editor.]]

### Tube Shape Properties

![[The Tube Shape component and its properties in Lumberyard Editor.]]

These are the properties of the **Tube Shape** component.

****

| Name | Description |
| --- | --- |
| **Visible** | Keeps the component on screen in the viewport at all times, whether or not the entity is selected. |
| Game View | Draws the shape while in game mode. To enter game mode, press **Ctrl + G**. |
| **Shape Color** | Sets which color the shape is rendered in. |
| **Radius** | How wide the tube is. |
| **Variable Radius** | Sets the variable radius at each point along the spline. This amount is added on top of the radius to work out the tube's final radius. |
| **Edit** | Pick **Edit**, and the component becomes locked for editing. For further detail, see [Editing Components in the Viewport](edit-mode-for-components.md). |

### EBus Request Bus Interface

The event bus (EBus) interface is how you communicate with your game's other components. For further detail, see [Working with the Event Bus (EBus) system](ebus-intro.md).

****

| Request Name | Description | Parameter | Return | Scriptable |
| --- | --- | --- | --- | --- |
| GetRadius | Hands back the tube's radius. | Void | Float | Yes |
| GetTotalRadius | Hands back the tube's total interpolated radius, which is the radius plus the variable radius. | SplineAddress | Float | Yes |
| GetVariableRadius | Hands back the variable radius along the spline. | Int | Float | Yes |
| SetRadius | Sets the tube's radius. | Float | Void | Yes |
| SetVariableRadius | Sets the tube's variable radius at a given spline point. | Int, Float | Void | Yes |

**Example**
The script below makes use of the request bus interface.

```
function Script:OnActivate()
    TubeShapeComponentRequestsBus.Event.SetRadius(self.entityId, 5.0);
end
```

## VisArea

### VisArea

| --- |
| This feature is in [preview] release and is subject to change.  |

A *vis area* (visible area) is a shape object that gives you control over visibility and culling within a scene. While the camera sits inside a visible area, it sees only the other objects that share that area. Use the **VisArea** component to mark out indoor spaces and keep overdraw in check. An object counts as being inside a visible area only when its center lies within it.

You can also attach a **[Portal](component-portal.md)** component to an entity, which opens windows between visible areas. That lets you build attractive spaces that still render efficiently.

Visible areas behave dynamically only while editing. Altering the **VisArea** component, or moving the entity it's attached to, at runtime leaves the area it defines unchanged. The **VisArea** component also fails to function when spawned as part of a dynamic slice.

For more, see [Working with the Event Bus (EBus) system](ebus-intro.md).

**Note**
The **[OccluderArea](component-occluder-area.md)**, **[Portal](component-portal.md)**, and **[VisArea](#component-vis-area)** components cannot be changed at runtime.

**Topics**
+ [VisArea Component Properties](#component-vis-area-properties)
+ [Vis Area Component Examples](#component-vis-area-examples)

### VisArea Component Properties

The properties on the **VisArea** component are listed below.

| Name | Description |
| --- | --- |
| **Height** | How tall the visible area is. |
| **DisplayFilled** | Shows the visible area as a filled volume within the Lumberyard Editor viewport. |
| **AffectedBySun** | Makes objects within the visible area receive the sun's effect. |
| **ViewDistRatio** | A factor applied to the visible area's view distance while editing. |
| **OceanIsVisible** | Draws the ocean beyond the visible area. |
| **Edit** | Pick **Edit** to lock the component for editing. See [Editing Components in the Viewport](edit-mode-for-components.md) for more. |

### Vis Area Component Examples

**Example 1**
This first example shows two boxes, one of them inside the visible area and the other outside. Viewed from outside the area, the inner box can't be seen. Here **DisplayFilled** is turned on, which tints the visible area orange.
The box inside the visible area casts a shadow because **AffectedBySun** is turned on.

**Example 2**
This is the same example but with **DisplayFilled** turned off in the visible area.

**Example 3**
In this next example, the box inside the visible area is visible while the box outside it is not.
The ocean shows within the visible area because **OceanIsVisible** is turned on.

**Example : Non-Planar Legacy Vertices**
Anyone used to the legacy visible areas may expect the legacy visualization. Under the legacy system, raising one vertex of the visible area above the rest makes the legacy visualization render the area incorrectly.
The example below is the legacy visualization of a visible area, with one vertex sitting higher than the others.

**Example : Planar Vertices with VisArea Component**
Below is an example of the **VisArea** component using those same vertices.

That second example is the correct one, because the visible area is the volume on the xy-plane defined by a z-position and a height. That makes it quicker to work out whether an object falls inside the **VisArea** component.

The z-axis position is taken from the lowest point. The height equals the specified height plus the gap between the highest and lowest points. This holds even after transformations are applied. Rotating a visible area about the x- or y-axis can produce volumes that look wrong. Following a transformation, every point is projected down onto the xy-plane.

During conversion of legacy visible areas, Lumberyard fixes this behavior on your behalf. Every point is flattened to be planar, and whatever height difference existed between points is folded into the visible area's height.

## Creating an Entity

### Creating an Entity

[Entities] are the objects a player interacts with.

**To create an entity**
Do one of the following:
+ Inside the Lumberyard Editor viewport, right-click and pick **Create entity**. An entity appears at the cursor with a basic **[Transform](component-transform.md)** component, which gives it a 3D position in the level.
+ Inside the [**Entity Outliner**](component-entity-outliner.md), right-click and pick **Create entity**. The entity appears at the center of your viewport.
+ Reach for the [**Asset Browser**](asset-browser-intro.md) to spawn entities that already arrive configured the way that particular asset calls for.

For instance, dragging a `.cgf` mesh asset out of the **Asset Browser** and into the viewport prompts Lumberyard to create an entity, add a **[Mesh](component-static-mesh.md)** component, and bind the asset to that **Mesh** component. Particles, slices, and Lua scripts behave the same way.

**To assign entities to a parent entity**

1. In the viewport or the **Entity Outliner**, right-click and pick **Create entity**. This produces an empty entity that will serve as the parent.

1. Do one of the following:
   + In the **Entity Outliner**, drag the child entities and drop them onto the new parent entity.
   + Select one or more entities to act as children. In the **Entity Inspector**, on the **Transform** component, next to the **Parent Entity** property, click the picker icon ![[Image NOT FOUND]] and then pick the parent entity out in the viewport.
   + Select one or more entities to act as children. From the **Entity Outliner**, drag the parent entity into the **Entity Inspector** and drop it underneath the **Transform** component, into the **Parent Entity** property.

## Using the `sys_asserts` Console Variable \(CVAR\)

### Using the `sys_asserts` Console Variable (CVAR)

Use the `sys_asserts` console variable to control assert notifications in Lumberyard. The table below lists the values you can set and what each one does.

| Value | Description |
| --- | --- |
| 0 | Ignore assert condition checks. Assert expressions are not evaluated. This option offers the best performance of all of these values. |
| 1 | If asserts and assert call stacks are available, they are logged and printed to the console or terminal. This is the default value. |
| 2 | If asserts and assert call stacks are available, they are logged and printed to the console or terminal. This value displays a dialog box with options to ignore the current assert, ignore all asserts, or break on the assert. |

**Note**
Before Lumberyard version 1.21, attaching a debugger and tripping an assert caused the debugger to halt on a breakpoint at that assert. Under the current behavior, asserts are written to the log when `sys_asserts=1` and shown in a dialog box when `sys_asserts=2`. That gives you the choice of breaking on an assert instead of having it happen on its own.

### Example Outputs

Setting `sys_asserts=1` yields output along these lines:

```
(System) - Trace::Assert
e:\dev\Code\CryEngine\Cry3DEngine\Particle.cpp(1289): (68792) 'void __cdecl CParticle::Update(const struct SParticleUpdateContext &,float,bool)'
(System) - e:\dev\code\cryengine\cry3dengine\particle.cpp (1290) : CParticle::Update
(System) - e:\dev\code\cryengine\cry3dengine\particlecontainer.cpp (777) : CParticleContainer::UpdateParticleStates
(System) - e:\dev\code\cryengine\cry3dengine\particlecontainer.cpp (731) : CParticleContainer::UpdateParticles
(System) - e:\dev\code\cryengine\cry3dengine\particleemitter.cpp (87) : <lambda_11fc931574fd38d67807576e751a0e04>::operator()
```

Setting `sys_asserts=2` brings up a dialog box resembling this:

![[Assert dialog box]]

The choices in the **Assert** dialog box are described in the table below.

****

| Option | Description |
| --- | --- |
| Ignore | Ignores the current assert and continues running the application. The same assert no longer triggers the dialog box to display. |
| Ignore All | Prevents the current assert and all future asserts from displaying a dialog box. To prevent decreases in performance, prints debug information to the log only after completion. |
| Break | Breaks on the assert. If a debugger is attached, creates a breakpoint and breaks at the breakpoint in the debugger. If a debugger is not attached, stops the application. |

### Setting the Assert Level at Initialization

To fix the assert level when the engine initializes, add a line to a project's `game.cfg` file. The example below is a `game.cfg` file for the SamplesProject.

```
sys_game_name = "SamplesProject"
sys_localization_folder = Localization
ca_useIMG_CAF = 0
collision_classes = "Ship=0,Shield=1,Asteroid=2"
r_DisplayInfo=3
sys_asserts=2
```

### Setting the Assert Level at Runtime

The `sys_asserts` console variable can also be set on the fly from the console window. An example appears in the image below.

![[Setting the sys_asserts console variable at runtime.]]

### Setting the Assert Level for Mobile Devices

For debugging on mobile platforms, the Windows-based [Universal Remote Console](lumberyard-remote-console.md) lets you set the assert level from the application's command-line window.

![[Using the Universal Remote Console to set the assert level for mobile platforms.]]

### **Setting an Assert in Source Code**

To place an assert in source code, call the `AZ_Assert` macro.

```
AZ_Assert(m_useCount >= 0, "AssetData has been deleted")
```

For details, see [Tracing](cpp-best-practices-lumberyard-tracing.md).
