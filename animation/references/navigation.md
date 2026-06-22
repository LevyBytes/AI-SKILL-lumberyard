# Navigation, Physx Character Controller, Physx Force Region

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Navigation; PhysX Character Controller; PhysX Force Region.

## Navigation

### Navigation

Path-finding and path-following for AI movement, usually across a navigation mesh, come from the **Navigation** component.

![[AI can use navigation to move along a path, typically on a navigation mesh.]]

**Topics**
+ [Navigation Component Properties](#component-navigation-properties)
+ [NavigationComponentRequestBus EBus Interface](#component-navigation-ebusrequest)
+ [NavigationComponentNotificationBus EBus Interface](#component-navigation-ebusnotification)
+ [Navigation Pathing Cvars](#component-navigation-cvars)

### Navigation Component Properties

These are the properties exposed by the **Navigation** component:

![[Navigation component properties]]

**Agent Type**
Sets, for navigation purposes, what entity type this AI is. The agent type you choose decides which [navigation area](component-nav-area.md) the entity uses when separate navigation meshes exist for larger vehicles versus smaller humanoid bots. These agent types are listed in the `lumberyard_version\dev\your_project_name\Scripts\AI\Navigation.xml` file.
To assign an agent type to your navigation area, refer to the **[Navigation Area](component-nav-area.md)** component.

**Agent Speed**
Sets how fast the agent moves while navigating with the Transform or Physics movement methods.
Default value: `1`

**Agent Radius**
Sets the entity radius used for navigation. Separate from physics or any other collision handling, the pathfinder uses this figure to route around obstacles while cutting corners.
Default value: `4`

**Arrival Distance Threshold**
Sets how close to an end point the entity must get before its movement halts and counts as finished.
Default value: `0.25`

**Repath Threshold**
Sets how far the entity may drift from its last known spot before a fresh path is computed.
Default value: `1`

**Movement Method**
Sets which movement method drives path following. The options are Transform, Physics, or Custom.
Default value: `Transform`
+ **Transform** – Drive this component's entity through the Transform bus. Since this method skips all physics, the object can pass through walls and terrain.
+ **Physics** – Drive the entity with physics, provided it carries a PhysX Rigid Body, PhysX Character Controller, Rigid Body Physics, or Character Physics component. Lacking one of those valid physics components, the entity won't move.
+ **Custom** – Receive path updates and leave it to your game logic to move the entity however you like. This is handy when moving an animated entity that relies on root motion. By watching the `OnTraversalPathUpdate` notification, you can advance your entity toward the next point on a path. Once it lands within the arrival distance threshold, another `OnTraversalPathUpdate` notification arrives carrying the following path position, repeating until the path's end is reached.

**Allow Vertical Navigation**
Set this true to let the navigation agent factor vertical velocity into its pathing, or false to confine velocity to the X and Y plane (2D). Vertical navigation suits flying entities or entities that travel with the Transform method yet still need to climb or descend. Turning this on can also curb "stair stepping" for entities heading down ramps or steep terrain.
Default value: `false`

### NavigationComponentRequestBus EBus Interface

To talk to the other components in your game, call the request functions below over the `NavigationComponentRequestBus` event bus (EBus) interface.

To read more about the EBus interface, refer to [Working with the Event Bus (EBus) system](ebus-intro.md).

### FindPath

Locates a requested path configuration.

**Parameters**
`request` – Lets whoever issues the request override one, all, or none of this entity's default pathfinding configuration.

**Return**
A unique identifier for this pathfinding request.

**Scriptable**
No

### FindPathToEntity

Builds a pathfinding request that heads toward the specified entity.

**Parameters**
`EntityId` – ID of the entity you want to head toward.

**Return**
A unique identifier for the pathfinding request.

**Scriptable**
Yes

### FindPathToPosition

Builds a pathfinding request that heads toward the specified world position. Although this looks like the obvious simple pick for pathing, FindPathToEntity with a dummy entity is often handier, since the pathing then re-routes on its own if you relocate the dummy entity before pathing finishes.

**Parameters**
`Destination` – World position you want to navigate to.

**Return**
A unique identifier for the pathfinding request.

**Scriptable**
Yes

### Stop

Halts every pathfinding operation tied to the given `requestId`. Pass the ID so that the request you mean to cancel is the one currently running. When the supplied `requestId` doesn't match the current request's ID, the Stop command does nothing.

**Parameters**
`requestId` – ID of the request to cancel.

**Return**
None

**Scriptable**
Yes

### GetAgentSpeed

Yields the current AI Agent's speed.

**Parameters**
None

**Return**
Hands back the current agent's speed as a float.

**Scriptable**
Yes

### SetAgentSpeed

Changes the AI Agent's speed.

**Parameters**
`agentSpeed` – The new agent speed, given as a float.

**Return**
None

**Scriptable**
Yes

### GetAgentMovementMethod

Yields the current AI Agent's movement method.

**Parameters**
None

**Return**
Hands back the current agent's movement method.

**Scriptable**
Yes

### SetAgentMovementMethod

Changes the AI Agent's movement method.

**Parameters**
`movementMethod` – The new agent movement method (Transform, Physics or Custom).

**Return**
None

**Scriptable**
Yes

### NavigationComponentNotificationBus EBus Interface

To talk to the other components in your game, use the notification functions below over the `NavigationComponentNotificationBus` event bus (EBus) interface.

To read more about the EBus interface, refer to [Working with the Event Bus (EBus) system](ebus-intro.md).

### OnSearchingForPath

Signals that the pathfinding request has gone to the navigation system.

**Parameters**
`requestId` – ID of the request whose path is being searched.

**Return**
None

**Scriptable**
Yes

### OnPathFound

Signals that a path turned up for the named request.

**Parameters**
`requestID` – ID of the request whose path was found.
`currentPath` – The path the pathfinder produced.

**Return**
Hands back a boolean stating whether this path should be traversed.

**Scriptable**
No

### OnTraversalStarted

Signals that traversal for the named request has begun.

**Parameters**
`requestId` – ID of the request whose traversal has begun.

**Return**
None

**Scriptable**
Yes

### OnTraversalInProgress

Signals that traversal for the named request is underway.

**Parameters**
`requestId` – ID of the request whose traversal is underway.
`distanceRemaining` – How much distance is left on this path.

**Return**
None

**Scriptable**
Yes

### OnTraversalPathUpdate

Signals that the traversal's path has changed. When `nextPathPosition` and `inflectionPosition` match, they mark the path's end.

**Parameters**
`requestId` – ID of the request whose traversal is underway.
`nextPathPosition` – The farthest point along the path we can advance to without hitting anything.
`inflectionPosition` – The next point past `nextPathPosition` where the path bends away from a straight line.

**Return**
None

**Scriptable**
Yes

### OnTraversalComplete

Signals that traversal for the named request finished successfully.

**Parameters**
`requestId` – ID of the request whose traversal has finished.

**Return**
None

**Scriptable**
Yes

### OnTraversalCancelled

Signals that traversal for the named request was called off before it could finish. A path request can be cancelled when no path is found or when the game stops it.

**Parameters**
`requestId` – ID of the request whose traversal was cancelled.

**Return**
None

**Scriptable**
Yes

### Navigation Pathing Cvars

**ai_DrawPathFollower**
Switches on PathFollower debug drawing, which shows agent paths and the safe follow target.
`0` – Off
`1` – On

## PhysX Character Controller

### PhysX Character Controller

The **PhysX Character Controller** component is what you use to give characters basic interaction with the physical world. For instance, you can keep characters from walking through walls or sinking into terrain. It also lets you govern how they handle slopes and steps and how they react to other characters.

The diagram below highlights a few of the **PhysX Character Controller** component's features. Since working from a character's foot position is usually handier, the entity position lines up with the base of the controller. For more on the contact offset, see [Contact Offset](#component-physx-character-controller-contact-offset).

![[Contact offset of a PhysX Character Controller component in the Lumberyard Editor viewport.]]

The **PhysX Character Controller** component depends on the [PhysX Characters](gems-system-gem-physx-characters.md) gem, which you can [enable](gems-system-using-project-configurator.md) from the Project Configurator.

**Topics**
+ [Using the PhysX Character Controller Component](#component-physx-character-controller-using)
+ [PhysX Character Controller Properties](#component-physx-character-controller-properties)
+ [Differences Between PhysX and Legacy Character Physics Components](#component-physx-character-controller-vs-legacy)

### Using the PhysX Character Controller Component

To put the **PhysX Character Controller** component to work, [add it to an entity](component-working-adding.md) that stands in for a character.

Driving the character's motion can be done through Script Canvas, the C++ API, or animation systems built on the C++ API.

### PhysX Character Controller Properties

Set up the properties for the **PhysX Character Controller** component within the **[Entity Inspector](component-entity-inspector.md)**.

![[PhysX Character Controller component properties in the Entity Inspector.]]

These are the component properties on the **PhysX Character Controller**.

****

| Property | Description |
| --- | --- |
| **Collision Layer** | The collision layer given to the controller. Defaults to **Default**. |
| **Collides With** | Which collision layers the character controller registers collisions against. The choices come from whatever you set up under the collision groups portion of the PhysX configuration.  You can specify the following values: [[See the AWS documentation website for more details]]  Collision filters decide whether dynamic objects bump into the controller. A different filter set governs which objects can block the character's motion. For now those movement filters are hard-coded so that static objects always block character movement. |
| Material Library | The [PhysX material](physx-materials.md) given to this character controller. [[See the AWS documentation website for more details]] |
| Material Slot | Picks a material out of the material library. Open the drop-down list to choose one. Defaults to the first configured value.  When the material library holds nothing, this option is hidden and the fallback material values (`0.5` plus average across all parameters) apply. |
| **[Maximum Slope Angle](#component-physx-character-controller-maximum-slope-angle)** | In degrees, the steepest slope the character controller is able to climb. |
| **[Step Height](#component-physx-character-controller-step-height)** | In meters, the tallest step the character controller can step over. |
| **Minimum Movement Distance** | The meter threshold under which the controller won't bother moving. Helps prevent jittering. |
| **Collider Tag** | A tag string that names the collider tied to the character controller. |
| **Slope Behavior** | How the controller acts on surfaces steeper than the maximum slope.  You can specify the following values: [[See the AWS documentation website for more details]] Defaults to **Prevent Climbing**. |
| [Contact Offset](#component-physx-character-controller-contact-offset) | Extra meters past the controller that get watched for upcoming contact. Helps resolve contact more smoothly. |
| Scale | Sizes the PhysX collider against the dimensions you gave the controller. Going just under `1` is the suggested choice.  Defaults to `0.8`. |
| [Shape](#component-physx-character-controller-shape) | The character controller's shape.You can specify the following values:[[See the AWS documentation website for more details]]Defaults to Capsule. |
| Height (Capsule Only) | In meters, how tall the capsule is. |
| Radius (Capsule Only) | In meters, the capsule's radius. |
| Dimensions (Box Only) | In meters, the box's x, y, and z dimensions. |

### Maximum Slope Angle

The maximum slope angle marks the steepest incline the character controller is able to climb. A character can't head in directions steeper than this slope. Should the character end up standing on a slope past the maximum slope angle, what it does next is governed by the slope behavior setting. The **Entity Inspector** accepts values from `0` to `89` degrees.

### Step Height

How tall a step the controller can climb is tied to the maximum slope angle.

**Example**
Capsule controllers may manage steps a touch taller than the step height, because their rounded bottom can slip upward over the steps. See the image below:

![[Step height determines the height of steps that the controller can climb.]]

### Contact Offset

The contact offset is the padding distance held between the collider shape and the surface it touches. That offset gives the simulation room to resolve collisions more smoothly.

**Note**
The foot position calculation takes the contact offset into account.

**Example**
Within the editor debug draw for the **PhysX Character Controller** component, the contact offset shows up as the wireframe wrapping the solid collider shape, as in the image below.

![[Wireframe showing the contact offset for a PhysX Character Controller in the Lumberyard Editor viewport.]]

### Shape

The character controller collider supports these shapes:
+ Capsule
+ Box

Pick the shape you want with the **Shape** property in the **Entity Inspector**. Once you do, the matching dimensions appear so you can edit them. Those dimension settings line up with the capsule and box options of the **[PhysX Collider](component-physx-collider.md)** component.

### Differences Between PhysX and Legacy Character Physics Components

Character controllers tend to be either **kinematic** or **dynamic**. A dynamic character controller is driven by its velocity or by forces applied to it. A kinematic character controller is driven straight through its position. Both controller types come with trade-offs.

For more, see [Character Controllers] in the NVIDIA documentation.

Within Lumberyard, the **PhysX Character Controller** component is kinematic. By contrast, the legacy character physics component is dynamic.

Because the **PhysX Character Controller** component is kinematic and immune to outside forces, gravity has no effect on it out of the box. That separation lets you script custom gravity behavior with Script Canvas or C++. When dynamic objects strike kinematic controllers, the controllers act as though they carry infinite mass. It's your own gameplay logic that decides how the controller reacts to collisions, such as recoil from heavy hits.

## PhysX Force Region

### PhysX Force Region

The **PhysX Force Region** component lets you mark out a region that pushes physical force onto entities. On every physics simulation frame, it applies force to whatever entities sit within the region's bounds. Use it to fake effects like gravity, slowing things down, or shoving an entity off in a new direction.

Setting up a force region takes the following:
+ Turn on the [PhysX](gems-system-gem-physx.md) gem for your game project
+ Attach a **[PhysX Collider](component-physx-collider.md)** component to the same entity
+ On that **PhysX Collider** component, the **Trigger** property must be selected for the force region to work

Whatever shape, size, and orientation you give the **PhysX Collider** component becomes the region that pushes force onto incoming entities.

**Note**
On the **Shape** property, choosing **PhysicsAsset** means you also have to choose a **PxMesh** asset file. A non-convex asset (a triangle mesh, say) won't function as a trigger for collisions.

**Topics**
+ [PhysX Force Region Component Properties](#physx-terrain-component-properties)
+ [Creating a Force Region](#creating-physx-force-region)

### PhysX Force Region Component Properties

![[Force Region component properties.]]

| Property | Description |
| --- | --- |
| Visible | The component stays visible in the viewport whether or not the entity is selected. |
| Debug Forces | In gameplay mode, a debug arrow is drawn. That arrow shows the net force direction for each entity within the force region. |
| Forces | Lists the force types that operate in the force region. One component can carry several force types. |

### Force Types

A single component can hold several force types. As an entity steps into the force region, it moves by the net of whatever forces you've set.

**Contents**
+ [Linear Damping](#linear-damping-force)
+ [Local Space](#local-space-force)
+ [Point](#point-force)
+ [Simple Drag](#simple-drag-force)
+ [Spline Follow](#spline-follow-force)
+ [World Space](#world-space-force)

#### Linear Damping

Pushes a force counter to an entity's velocity. You might use it, for instance, to mimic a swamp or mud.

| Property | Description |
| --- | --- |
| Damping | How much damping gets applied. Negative values aren't allowed. Higher numbers mean stronger damping. Use `0` for none. |

#### Local Space

Pushes a force in local space, tied to the force region's orientation. You might use it, for instance, to mimic a hair dryer or a vacuum cleaner.

| Property | Description |
| --- | --- |
| Direction | Which way the force points within the force region's local space.   Acceptable input runs from `-1000000` to `1000000`, though Lumberyard Editor normalizes it into the -`1` to `1` range. |
| **Magnitude** | How much force is applied.  A negative value flips the force to the opposite direction. |

#### Point

Pushes a force outward from or inward toward the force region's center. The magnitude decides the direction. You might use it, for instance, to mimic an explosion or a black hole.

| Property | Description |
| --- | --- |
| Magnitude | How much force is applied. A positive value pushes outward; a negative value pulls inward. |

#### Simple Drag

Pushes a force that mimics air resistance. **Simple Drag** always opposes the direction of colliding entities. Bigger and quicker entities feel more drag. Entities get treated as spheres.

| Property | Description |
| --- | --- |
| **Region Density** | The volume's density. Higher numbers raise the drag force.  Only positive values are allowed. |

#### Spline Follow

Pushes a force that steers entities along a spline. It runs on a proportional-derivative (PD) controller acting like a spring that slides down a spline. You might use it, for instance, to mimic a water slide.

**Note**
On the force region entity, if you adjust the **Scale** property of the **Transform** component, scaling has to stay uniform so the x, y, and z values are equal. Non-uniform scaling throws off how the spline traces the force's path.
The spline's end has to sit beyond the force region so entities can leave once they've followed it.

| Property | Description |
| --- | --- |
| **Damping Ratio** | Damps out the entity's vibration as it joins the spline.  Larger values damp it faster. At `1`, vibration around the spline dies down quickly. |
| **Frequency** | How often the entity vibrates once it joins the spline. |
| **Target Speed** | The speed the entity aims for while moving across the spline's nodes. A negative value flips the force to the opposite direction. |
| **Lookahead** | How far ahead, in meters, entities scan along their path toward a spline node.  **Lookahead** governs how far out entities search for the next node to steer at. Each physics simulation frame, the entity on the spline turns to realign with the node it found. With nodes packed closely, a smaller **Lookahead** lets entities spot the next one. With nodes spread out, a larger **Lookahead** lets entities spot the next one. |

#### World Space

Pushes a force in world space. World space force pays no attention to an entity's orientation. You might use it, for instance, to mimic gravity.

**Note**
For world space you can fix the direction so the force always pushes the way you want, no matter the colliding entity.

| Property | Description |
| --- | --- |
| **Direction** | Which way the force points in world space. |
| **Magnitude** | How much force is applied.  A negative value flips the force to the opposite direction. |

**Note**
Keep this in mind as you pick a force type:
With **Simple Drag**, you can't set the force direction. **Simple Drag** always runs counter to the entity's motion. **World Space**, by contrast, lets you set a direction, and it always acts that way no matter which way the entity moves.
**Linear Damping** sizes its force from the colliding entity's velocity and mass, ignoring shape. **Simple Drag**, by contrast, weighs the force region's **Region Density** together with the colliding entity's velocity and cross-section area.

### Creating a Force Region

You can set up a force region so that force is applied to another entity that wanders in.

**To create a PhysX Force Region component**

1. From Lumberyard Editor, create an entity. See [Creating an Entity](creating-entity.md) for details.

1. Give the entity a name, for instance *ForceRegion*.

1. In the **Entity Inspector**, choose **Add Component** and pick a **PhysX Force Region** component.

1. Choose **Add Required Component** and pick the **PhysX Collider** component.

1. On the **PhysX Collider** component, do the following.

1. Turn on the **Trigger** property.

1. For **Shape**, choose a shape like **Box**.

1. On the **PhysX Force Region** component, do the following.

1. Turn on the **Visible** and **Debug Forces** properties.

1. For **Forces**, click the **+** icon, then for **Force Type** pick a force like **Local Space**.

1. For **Magnitude**, type a value like **20**.

Blue arrows show up on the entity marking the force's direction.
![[Direction of the PhysX Force Region.]]

1. To send an entity into the force region, build a dynamic entity called *Sphere* and give it the **PhysX Collider** and **PhysX Rigid Body Physics** components. With those attached, the entity can take part in interactions alongside other PhysX entities.

1. (Optional) Attach a **Mesh** component, then point **Mesh asset** at something like a `primitive_sphere.cgf`.

1. Drag the **Sphere** entity into place above the force region.
![[An entity entering the force region.]]

1. Once your dynamic entity exists, press **Ctrl**+**G** to enter gameplay mode.
**Example**

The sphere drops, hits the force region, and gets shoved back the other way as the force applies.
![[PhysX Force Region component animation.]]

1. Press **Esc** to leave gameplay mode.
**Note**
For PhysX debug visualizations, see [Debugging PhysX](debugging-physx.md).
For more on working with PhysX components, see [Simulating physics behavior with the PhysX system](physx-intro.md).
