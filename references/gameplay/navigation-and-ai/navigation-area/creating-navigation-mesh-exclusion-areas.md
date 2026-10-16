# Navigation Area: Creating Navigation Mesh Exclusion Areas, Navigation Physics Integration, NavigationAreaRequestBus EBus Interface, RefreshArea

<a id="source-creating-navigation-mesh-exclusion-areas"></a> <a id="source-navigation-physics-integration"></a> <a id="source-navigationarearequestbus-ebus-interface"></a> <a id="source-refresharea"></a>

The **Navigation Area** component also lets you hand-carve regions to leave out of the navigation mesh. AI agents are then unable to cross those regions. You do this by making a navigation area and turning on its **Exclusion** property, like in the image that follows.

Illustration: Select the Exclusion property to create a navigation area that subtracts from the navigation mesh ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md)).

The example below shows a navigation mesh (1) alongside the same mesh carrying an exclusion area (2).

Illustration: Navigation Area component, when marked as an exclusion, subtracts or creates a hole or non-traversable area in the navigation mesh ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md)).

**To create an exclusion area**

1. If you haven't yet, start by [creating a navigation area](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md#create-navigation-area) that isn't an exclusion area.

1. Make an entity and attach the **Navigation Area** and **Polygon Prism Shape** components to it.

1. On the **Navigation Area** component, turn on the **Exclusion** property.

1. Within the **Viewport**, position the exclusion area inside the navigation mesh.

1. Form the polygon into the shape you want for the exclusion area.

### Navigation Physics Integration

The navigation system constructs the mesh from every static physics collider the physics system supplies, terrain included. By default it works with both the CryPhysics and PhysX systems (`AZ::Physics`). The **ai_NavPhysicsMode** cvar lets you change that:

**ai_NavPhysicsMode**
The navigation physics integration mode, setting which source supplies the collider and terrain data that feed navigation mesh calculations.
Default: `1`
`0` – CryPhysics only
`1` – CryPhysics and AZ::Physics
`2` – AZ::Physics only

**Physics integration details**
With `AZ::Physics` integration mode turned on, the navigation mesh voxelizer sends a `WorldRequestBus::Overlap` static query to collect colliders inside a bounding box. The new `AZ::Shape::GetGeometry()` method hands back the shape geometry. For terrain, shapes, and meshes, PhysX colliders supply triangle data through an operation that takes a PhysX scene read lock while it fetches the geometry data.

### NavigationAreaRequestBus EBus Interface

To talk to the other components in your game, call the request function below over the `NavigationAreaRequestBus` EBus interface.

To read more about the event bus (EBus) interface, refer to [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md)

### RefreshArea

With the [PolygonPrismShapeComponentRequestBus](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-polygon-prism.md#component-polygon-prism-ebus-request), you can reshape the polygon prism area by adding, removing, and repositioning its vertices. After you alter the area, call `RefreshArea` to bring the navigation area up to date.

**Parameters**
None

**Return**
`AZ::ConstPolygonPrismPtr`

**Scriptable**
No

**Note**
The Navigation Area component leans on the Polygon Prism component, which likewise uses `VertexContainer` functions. See [Vertex Containers](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-vertex-container.md) for details.


Prerequisites: [owning Navigation Area context](component-properties.md).
