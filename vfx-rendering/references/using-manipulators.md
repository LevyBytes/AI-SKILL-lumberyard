# Using Manipulators, Navigation Area, Navigation Seed, Occluderarea

> Lumberyard VFX, Particles, and Rendering reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Using Manipulators; Navigation Area; Navigation Seed; OccluderArea.

## Using Manipulators

### Using Manipulators

****

| --- |
| This feature is in [preview] release and is subject to change. |

Manipulators let you tweak certain component properties straight in the viewport instead of going through the component's property window. They make it easier to picture and dial in the outcome you're after for your components. As one example, on a **[Spline](component-spline.md)** component you can add, move, and remove vertices to shape exactly the curve your level needs.

Out of the box, manipulator support is built into some components. When you write your own components, you can wire up manipulator support by hand as well. See [Editing Components in the Viewport](edit-mode-for-components.md) for details.

**Topics**
+ [General Case Manipulators](#component-manipulators-general)
+ [Special Case Manipulators](#component-manipulators-special)
+ [Advanced Use Case Manipulators](#component-manipulators-advanced)
+ [Manipulator Appearance](#component-manipulators-appearance)
+ [Creating New Manipulators](#component-manipulators-creating-new)
+ [EBus Request Bus Interface](#component-manipulators-ebus-requestbus)

### General Case Manipulators

What follows are the general case manipulators.

**Linear Manipulator**
Shifts an object's position along a single axis.

**Planar Manipulator**
Shifts an object's position across a plane, meaning two axes, such as XY, YZ, or XZ.

**Surface Manipulator**
Shifts the object's position across the terrain.

**Translation Manipulator**
A composite manipulator that bundles several linear and planar manipulators (according to which axes are defined) along with an optional surface manipulator.

**Selection Manipulator**
Moves nothing, but offers an interface for detecting when a part of a component is clicked.

### Special Case Manipulators

The special case manipulators below show up only on the components they apply to.

**Line Segment Selection Manipulator**
Works out where along a line segment the mouse is hovering so a new point can be inserted.

**Spline Selection Manipulator**
Works out where along a spline the mouse is hovering so a new point can be inserted.

### Advanced Use Case Manipulators

You can build a more streamlined editing flow by setting up a system that drives manipulators across components that share similar needs.

For instance, the vertex positions of these components can all be edited in the viewport.
+ **[OccluderArea](component-occluder-area.md)**
+ **[Polygon Prism Shape](component-polygon-prism.md)**
+ **[Portal](component-portal.md)**
+ **[Spline](component-spline.md)**
+ **[VisArea](component-vis-area.md)**

`EditorVertexSelection` shows how a single component can wrap up manipulator behavior that many components reuse – here, every component that needs vertex editing.

The core classes tied to `EditorVertexSelection` are as follows.
+ `HoverSelection` (Spline and LineSegment variants)
+ `VertexContainerInterface`
+ `VariableVertices`
+ `FixedVertices` (for when selection and editing of vertices is allowed, but vertices cannot be added or removed)
+ Many other manipulators such as `Translation`, `LineSegmentSelection`, and `SplineSelection`.

### Manipulator Appearance

How a manipulator looks has no bearing on how it behaves. That means any manipulator can adopt any view. The `ManipulatorView` class is what abstracts this. Lumberyard ships a set of ready-made views, including `Line`, `Cylinder`, `Cone`, `Box`, `Quad`, and `Billboard`.

It's up to you which view a given manipulator uses. Every manipulator hands its rendering off to a `ManipulatorView`. The view also refreshes the manipulator's bounds so interaction and picking keep working. To make writing views simpler, `ManipulatorView` offers several helper functions. You're free to skip them and roll your own implementations instead.

### Creating New Manipulators

Building a manipulator means deriving from `BaseManipulator`. Going that route lets you study how the existing manipulators are built and mirror their pattern.

The key functions to implement are these:
+ `OnMouseDown`
+ `OnMouseUp`
+ `OnMouseOver`
+ `Draw`
+ `Invalidate`
+ `SetBoundsDirty`

For the mouse functions to fire, call `Attach` from inside the derived manipulator's constructor; for example, `AttachLeftMouseDownImpl();`.

Your new manipulator ought to expose callbacks within the overridden mouse functions, letting classes deal with their own particular use cases.

**Note**
Most of the time you won't need to add new manipulators. The set that already exists covers nearly everything you'll want. For instance, the `LinearManipulators` manipulator fits a wide range of situations. That's the recommended path for most users.

### EBus Request Bus Interface

To talk to the other components in your game, call the request functions below over the EBus interface.

For more details, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### Manipulator Manager Requests

****

| Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| RegisterManipulator | Wipes the active manipulator and tears down whatever is bound to it (such as "Remove Vertex"). | BaseManipulator& | None | No |
| UnregisterManipulator | Wipes the active manipulator and tears down whatever is bound to it (such as "Remove Vertex."). | BaseManipulator& | None | No |
| SetActiveManipulator | Replaces which manipulator is currently bound as active, or clears it to null. | BaseManipulator* | None | No |
| DeleteManipulatorBound | Removes the named manipulator bound. | RegisteredBoundId | None | No |
| SetBoundDirty | Flags a manipulator's bound as dirty so it's left out of mouse hit testing. The bound is typically rebuilt the next time it's drawn. | RegisteredBoundId | None | No |
| SetAllBoundsDirty | Flags every manipulator's bound as dirty. | None | None | No |
| UpdateBound | Refreshes a manipulator's bound, say after it has shifted or changed shape. | `ManipulatorId` `RegisteredBoundId` `BoundRequestShapeBase&` | RegisteredBoundId | No |

## Navigation Area

### Navigation Area

For the AI System's benefit, the **Navigation Area** component lays out the characteristics of a navigable area or volume. Pair it with the **[Polygon Prism Shape](component-polygon-prism.md)** component, which establishes the volume that the navigation area occupies.

**Note**
Adding a **Navigation Area** component also requires that you add the **Polygon Prism Shape** component.

To learn how to tune the **Polygon Prism Shape** component, see [Polygon Prism Shape](component-polygon-prism.md).

Once a **Navigation Area** exists, every spot reachable by the chosen AI [**Agent Type**](#component-nav-area-properties) appears blue when you [render the navigation mesh](#render-navigation-mesh). Spots that can't be traversed, like deep pits and steep slopes, come up blank. Exclusion areas and the zones around static objects render blank too. And even where static objects, terrain features, and exclusion areas carve your navigation area into separate pieces, each traversable piece still renders blue.

![[Navigation Area]]

For finer control over AI accessibility, you can bring in a **[Navigation Seed](component-nav-seed.md)** component.

**To add a Navigation Area**

1. Inside the Viewport, close to the spot where the navigation area should go, right-click and pick **Create entity**.

1. With that fresh entity selected in the **Entity Outliner**, [add](component-working-adding.md) the **Navigation Area** component onto it.
![[Navigation Area component properties.]]

1. Within the **Navigation Area** component, beside **Agent Types**, click **+**.

Beside **[0]**, choose **MediumSizedCharacters**. This property sets which [types of agents](#component-nav-area-properties) are able to navigate the area.

1. Add the **Polygon Prism** component. [Adjust the size and shape](component-polygon-prism.md#working-with-polygon-prism-components) of the **Polygon Prism**. Make sure your terrain and objects pass through the polygon prism's volume. [Adjust the height](component-polygon-prism.md#component-polygon-prism-height-adjustment) where needed.

Should the polygon prism float over your terrain without fully cutting into it, the navigation system won't generate the right traversable areas. In the examples that follow, one navigation area sits too far above the terrain (1) while another is placed correctly on it (2). When the navigation area is too high, use the [move](lumberyard-editor-toolbars.md#lumberyard-editor-toolbars-editmode) tool to drop the entity's Z (up and down) position.
![[Enable Show Navigation Areas and View Agent Type in Lumberyard Editor.]]

**To view the generated Navigation Area mesh**

1. From Lumberyard Editor, pick **Game**, **AI**, **Show Navigation Areas**.

1. From Lumberyard Editor, pick **Game**, **AI**, **View Agent Type**, then switch on whichever agent type you'd like to display.

1. From Lumberyard Editor, pick **Game**, **AI**, **Continuous Update** so the navigation mesh reflects your edits as you reshape the terrain or area.
![[Enable Show Navigation Areas, View Agent Type, and Continuous Update in Lumberyard Editor.]]

In a navigation mesh, the traversable regions show up blue.

**Topics**
+ [Navigation Area Component Properties](#component-nav-area-properties)
+ [Navigating Around Static Objects](#component-nav-area-static-entities)
+ [Creating Navigation Mesh Exclusion Areas](#component-nav-area-exclusion)
+ [Navigation Physics Integration](#component-nav-area-physics)
+ [NavigationAreaRequestBus EBus Interface](#component-nav-area-ebus)

### Navigation Area Component Properties

These are the properties exposed by the **Navigation Area** component:

**Agent Types**
Sets which AI types are allowed to cross this navigation area. The agent types come from `lumberyard_version\dev\your_project_name\Scripts\AI\Navigation.xml`. Click the **+** icon to list more than one agent type for this area.
This property is how you limit which agents may move through the area. For example, you might let characters travel a narrow corridor while keeping vehicles out.
To assign an agent type to your AI, refer to the [Navigation](component-navigation.md) component.

**Exclusion**
Selecting this turns the navigation area subtractive, cutting a hole out of an existing navigation mesh. See [Creating Navigation Mesh Exclusion Areas](#component-nav-area-exclusion) for more.

### Navigating Around Static Objects

As Lumberyard generates the navigation mesh, it's able to automatically leave out regions that shouldn't be walkable, such as a large boulder or a tree trunk. For the navigation system to detect those regions properly, you have to mark their **Transform** component as static.

**To mark an entity as static**

1. From the **Entity Outliner**, pick the entity. It could be a tree, boulder, building, or anything else you'd rather the AI not walk through.

1. On the **[Transform](component-transform.md)** component, enable the **Static** property.

The example below shows how the navigation mesh looks around a boulder while the **Static** property is unselected.

![[Navigation mesh goes through the boulder because Static is not selected on the boulder's Transform component]]

This next example is the same navigation mesh, only now the boulder's **Static** property is selected.

![[Navigation mesh creates an exclusion area around the boulder, because Static is selected on the boulder's Transform component]]

### Creating Navigation Mesh Exclusion Areas

The **Navigation Area** component also lets you hand-carve regions to leave out of the navigation mesh. AI agents are then unable to cross those regions. You do this by making a navigation area and turning on its **Exclusion** property, like in the image that follows.

![[Select the Exclusion property to create a navigation area that subtracts from the navigation mesh]]

The example below shows a navigation mesh (1) alongside the same mesh carrying an exclusion area (2).

![[Navigation Area component, when marked as an exclusion, subtracts or creates a hole or non-traversable area in the navigation mesh]]

**To create an exclusion area**

1. If you haven't yet, start by [creating a navigation area](#create-navigation-area) that isn't an exclusion area.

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

To read more about the event bus (EBus) interface, refer to [Working with the Event Bus (EBus) system](ebus-intro.md)

### RefreshArea

With the [PolygonPrismShapeComponentRequestBus](component-polygon-prism.md#component-polygon-prism-ebus-request), you can reshape the polygon prism area by adding, removing, and repositioning its vertices. After you alter the area, call `RefreshArea` to bring the navigation area up to date.

**Parameters**
None

**Return**
`AZ::ConstPolygonPrismPtr`

**Scriptable**
No

**Note**
The Navigation Area component leans on the Polygon Prism component, which likewise uses `VertexContainer` functions. See [Vertex Containers](component-vertex-container.md) for details.

## Navigation Seed

### Navigation Seed

The **Navigation Seed** component flags the portions of the [**Navigation Area**](component-nav-area.md) that AI agents can reach. Developers lean on it as a visual cue for figuring out where AI agents are able to travel.

A **[Navigation Area](component-nav-area.md)** component can wind up producing a busy-looking mesh dotted with disconnected islands. When that happens, pinning down exactly where your AI can go gets tricky. For those cases, drop in the **Navigation Seed** component to draw a color-coded map. Blue portions are reachable by AI; red portions are not.

![[Example Navigation Seed component with red and blue chunks.]]

As an example, [static objects](component-nav-area.md#component-nav-area-static-entities), [exclusion areas](component-nav-area.md#component-nav-area-exclusion), or terrain features may split a [navigation area](component-nav-area.md) into several portions. The **Navigation Seed** component paints blue the places AI can reach once they're already in that portion (say, if they spawned there). When several navigation areas overlap in one spot, perhaps for different [agent types](component-navigation.md#component-navigation-properties), use the **Navigation Seed** component to compute reachability for every [agent type](component-nav-area.md#component-nav-area-properties-agent-types) or for one specific agent type in the portion where you dropped the navigation seed.

**To use the Navigation Seed component**

1. [Create a navigation area](component-nav-area.md).

1. Split that navigation area into several portions with [static objects](component-nav-area.md#component-nav-area-static-entities), [exclusion areas](component-nav-area.md#component-nav-area-exclusion), or terrain.

1. [Add](component-working-adding.md) the **Navigation Seed** component onto the navigation area entity or onto a separate entity.

1. To pin down an [agent type](component-navigation.md#component-navigation-properties), select it inside the **Navigation Seed** component.

1. [Move](lumberyard-editor-toolbars.md#lumberyard-editor-toolbars-editmode) the seed about.

If you've [turned on visualization](component-nav-area.md#render-navigation-mesh), every AI-reachable area renders blue in the portion holding the navigation seed. Unreachable areas render red.

**To calculate accessibility for agent types**
+ Within the **Navigation Seed** component, take one of the following actions:

1. For reachability across all agent types, leave the **Agent Type** field empty.

1. For reachability of one specific agent type, choose a type from the **Agent Type** drop-down list.

The navigation seed visualization system stays off by default. You'll need the console to switch a few flags on.

**To enable Navigation Seed visualization**
+ Turn on the console variables below by setting each value to `1`.
  + `ai_MNMDebugAccessibility` (In Lumberyard Editor, you can also choose **Game**, **AI**, **Visualize Navigation Accessibility**./)
  + `ai_DebugDraw`
  + `ai_DebugDrawNavigation`

See [Using the Console Window](console-intro.md) for more.

**Note**
The **Navigation Seed **component lives only inside Lumberyard Editor.

## OccluderArea

### OccluderArea

****

| --- |
| This feature is in [preview] release and is subject to change. |

With the **OccluderArea** component you can build a custom-shaped occlusion plane out of four vertices. It comes in handy when you'd rather Lumberyard not draw whatever sits behind the **OccluderArea** component. The payoff can be better performance in spots where the automatic occlusion falls short. As an example, with lots of objects tucked behind a wall, an occluder area placed behind that wall keeps those objects from showing.

**Note**
The **[OccluderArea](#component-occluder-area)**, **[Portal](component-portal.md)**, and **[VisArea](component-vis-area.md)** components can't be changed at runtime.

**Topics**
+ [OccluderArea Component Properties](#component-occluder-area-properties)
+ [Occluder Area Component Example](#component-occluder-area-example)

### OccluderArea Component Properties

![[The Occluder Area component properties in Lumberyard Editor.]]

These are the properties exposed by the **OccluderArea** component.

****

| Name | Description |
| --- | --- |
| **DisplayFilled** | Draws the occluder area inside the Lumberyard Editor viewport as a solid, filled volume. |
| **CullDistRatio** | Scales the distance at which culling stops taking effect. |
| UseInIndoors | Lets the occluder area function within visible areas. |
| DoubleSide | Sets whether both faces of the occluder area are active. |
| Vertices | The four corner points that lay out the occluder area's shape; an occluder area always uses exactly four. |
| **Edit** | Pick Edit to lock the component for editing. See [Editing Components in the Viewport](edit-mode-for-components.md) for more. |

### Occluder Area Component Example

The example below presents two boxes. One sits hidden behind the occluder area, though its shadow remains visible. The other is positioned outside the occluder area and shows on screen as usual.

![[OccluderArea component with two boxes.]]
