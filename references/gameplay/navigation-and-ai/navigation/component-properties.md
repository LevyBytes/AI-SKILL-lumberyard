# Navigation

<a id="source-navigation-physx-character-controller-physx-force-region"></a> <a id="source-overview"></a> <a id="source-navigation"></a> <a id="source-navigation-1"></a> <a id="source-navigation-component-properties"></a> <a id="source-navigationcomponentrequestbus-ebus-interface"></a> <a id="source-findpath"></a>

Path-finding and path-following for AI movement, usually across a navigation mesh, come from the **Navigation** component.

Illustration: AI can use navigation to move along a path, typically on a navigation mesh. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

**Topics**
+ [Navigation Component Properties](component-properties.md)
+ [NavigationComponentRequestBus EBus Interface](component-properties.md)
+ [NavigationComponentNotificationBus EBus Interface](set-agent-movement-method.md)
+ [Navigation Pathing Cvars](on-traversal-path-update.md)

### Navigation Component Properties

These are the properties exposed by the **Navigation** component:

Illustration: Navigation component properties ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

**Agent Type**
Sets, for navigation purposes, what entity type this AI is. The agent type you choose decides which [navigation area](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md) the entity uses when separate navigation meshes exist for larger vehicles versus smaller humanoid bots. These agent types are listed in the `lumberyard_version\dev\your_project_name\Scripts\AI\Navigation.xml` file.
To assign an agent type to your navigation area, refer to the **[Navigation Area](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md)** component.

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

To read more about the EBus interface, refer to [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

### FindPath

Locates a requested path configuration.

**Parameters**
`request` – Lets whoever issues the request override one, all, or none of this entity's default pathfinding configuration.

**Return**
A unique identifier for this pathfinding request.

**Scriptable**
No
