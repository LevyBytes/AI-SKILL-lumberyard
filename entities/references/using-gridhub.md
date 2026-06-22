# Using Gridhub, Using Group Selections And Reference Spaces, Step 5 Handle Selection In The Viewport, Get Enabled ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Using GridHub; Using Group Selections and Reference Spaces; Step 5: Handle Selection in the Viewport; Get Enabled; Set Enabled; Infinite Ocean Component with the Track View Editor.

## Using GridHub

### Using GridHub

****
GridHub is in preview release and is subject to change.

For debugging purposes, Lumberyard provides GridHub as a connection hub. It serves as a single point through which the local clients you designate link up and trade information. Launching Lumberyard's diagnostic and debugging tools `Profiler.exe` or `LuaIDE.exe` (found in the `\dev\Bin64` directory) kicks off GridHub as a Windows background process, which is what makes those tools work. For more on Profiler, see [Profiler](profiler-intro.md).

**Note**
Since GridHub watches for connections on the loopback address (`127.0.0.1`), it has to run on the very same machine as the target application.

**Topics**
+ [Registering an Application in GridHub](#gridhub-registering-an-application)
+ [Viewing and Configuring GridHub](#gridhub-viewing-and-configuring)
+ [Troubleshooting GridHub](#gridhub-troubleshooting)

### Registering an Application in GridHub

So that Profiler can pull information from an application, register it in GridHub by adding `AzFramework::TargetManagementComponent` to that application's `SystemComponent`.

**Note**
 Lumberyard's built-in applications come with this component already in place.

### Viewing and Configuring GridHub

Starting `Profiler.exe` or `LuaIDE.exe` brings up GridHub on its own, shown as a globe icon down in the Windows taskbar.

**To view and configure GridHub**

1. Down in the Windows taskbar, right-click the globe icon and pick **Show**:
![Click Show]

GridHub's window holds a configuration bar, a connections pane, and a pane where log messages appear:
![GridHub window]

1. The configuration toolbar lets you inspect or adjust GridHub's configuration:
![GridHub configuration toolbar]

Here's what the toolbar options do:

**Session port** – Sets the port GridHub uses to listen for discovery requests.

**Connection slots** – Sets the ceiling on how many applications can stay connected to GridHub at once.

**Hub name** – Your hub's name, which defaults to the local computer's name.
**Note**
A hub's name must match the neighborhood name that `TargetManagementComponent` connects to.

**Enable Disconnection Detection** – Sets whether the GridHub connection is dropped once the source stops responding.

**Add to Windows startup folder** – Sets whether GridHub launches by itself when Windows boots.

**Log activity** – Begins or halts logging.

**Start/Stop** – Begins or halts GridHub. While GridHub is off, no connections get discovered or kept alive.

1. Once both GridHub and your target application are running, that target application shows up in GridHub's **Connections** list:
![GridHub connections list]

Here's what each column in the **Connections** list tells you:

**ID** – The connected application's identifier.

**Name** – What the connected application is called.

**Connection** **ID** – The identifier given to the link between GridHub and the application.

**IsHost** – Marks whether this connection acts as the host.

**IsLocal** – Marks whether this connection is a local one.

**IsReady** – Marks whether the application can take on additional connections.

1. Turn to the **Output** window to watch the log messages GridHub produces while it handles connections:
![GridHub log messages]

Shutting down GridHub also tears down every connection it had set up.

### Troubleshooting GridHub

When GridHub gives you trouble, run through these checks:
+ Confirm the neighborhood name in `TargetManagerComponent` matches the one set in GridHub.
+ Confirm the port GridHub listens on is the same port given to `TargetManagementComponent`.
+ Confirm every application is running on one computer. GridHub's socket binds to the loopback address `127.0.0.1`.

## Using Group Selections and Reference Spaces

### Using Group Selections and Reference Spaces

The viewport lets you pick more than one entity at a time — that's a group selection. The shortcuts below drive it.

****

| Shortcut | Description |
| --- | --- |
| Click and drag in the viewport to create a box around entities. | Selects multiple entities. |
| Press and hold **Ctrl** and click and drag in the viewport. | Deselect multiple entities. |
| Press and hold **Ctrl** and click a target entity. | Adds or removes an entity from the selection. If you already selected a group of entities, this moves the manipulator to the center of the selected group. |

For a group of entities, the Viewport Interaction Model behaves just as it does when you select a lone entity. With a group, though, the manipulator stands in as a stand-in parent entity — which is why the workflow is identical whether one entity or many are selected. A manipulator settles by default on the group selection's shared parent. Select entities with no common parent and world space takes over instead.

**To use group selections and reference spaces**

1. In the viewport, select multiple entities.

1. Press and hold **Ctrl** and click and drag the rotation manipulator.

1. Press **Shift** to change from custom to world space.

1. Use the manipulator to modify the entities.
**Example**

Three entities are selected in the example that follows. With no parent shared across the group, the manipulator falls back to world space. The entities now shift relative to the parent (the manipulator).
![Manipulate a group of entities using world space in Lumberyard.]

1. Press and hold **Ctrl** and **Alt** and click a target entity. This selects a reference space.

1. Use the manipulator to modify the entities.
**Example**

In the example that follows, a group of entities shifts relative to the reference space.
![Move entities as a group in relation to the reference space in Lumberyard.]

1. Press and hold **Ctrl**, and move the manipulator in the viewport. This creates a custom reference space.
**Example**

In the example that follows, you select a group of entities and slide the manipulator around the viewport to build a custom reference space.
![Move a manipulator to create a custom reference space in Lumberyard.]

1. Select child entities of the same parent entity and use the manipulator to change them. Selecting a group that shares one parent makes the manipulator orient itself to that parent by default.
**Example**

In the example that follows, two child entities (the tires) are selected. The manipulator turns those child entities relative to their parent (the car).
![Manipulate child entities from a parent entity in Lumberyard.]

1. Press and hold **Alt** while modifying a group of selected entities. This lets you confine the changes to local space. You can iterate quickly, tweak your entities, and watch the results in the viewport.
**Example**

In the example that follows, you hold **Alt** down through a translation. Each entity then moves within its own local space.
![Modify each entity in their own local space during translation in Lumberyard.]

1. Select child entities from different parent entities and press and hold **Alt**. You can edit several entities together even when their parents differ.
**Example**

In the example that follows, child entities drawn from different parents are selected. The manipulator edits those child entities all at once.
![Modify child entities from different parents in Lumberyard.]

1. Press and release **Alt** to dynamically change the reference space.
**Example**

In the example that follows, the manipulator rescales the selected entities as it flips from world to local space.
![Switch from world to local space while modifying entities in Lumberyard.]

## Step 5: Handle Selection in the Viewport

### Step 5: Handle Selection in the Viewport

The procedure below has you edit your code so that double-clicking the component in the viewport drops you into Component Mode.

Once you're in Component Mode, you can reshape the **Point Light** component's dimensions straight from the viewport.

**To handle selection in the viewport**

1. In a text editor, open the `EditorPointLightComponent.h` file.

1. For the last parameter, add the `EditorComponentSelectionRequestsBus::Handler`.

```
   class EditorPointLightComponent
           : public EditorLightComponent
           , private AzToolsFramework::EditorComponentSelectionRequestsBus::Handler
   ```

1. To implement the `EditorComponentSelectionRequests`, you must override the following four functions:

1. `GetEditorSelectionBoundsViewport` – Returns an AABB encompassing the visible extents of your component

1. `EditorSelectionIntersectRayViewport` – Where you implement selection for the component

1. `SupportsEditorRayIntersect` – Override this function and return `true` if you implemented `EditorSelectionIntersectRayViewport`

1. `GetBoundingBoxDisplayType` – Used for debugging to ensure that the AABB is the correct fit. This example sets the function to `NoBoundingBox`

```
   // EditorComponentSelectionRequests
   AZ::Aabb GetEditorSelectionBoundsViewport(
       const AzFramework::ViewportInfo& viewportInfo) override;
   bool EditorSelectionIntersectRayViewport(
       const AzFramework::ViewportInfo& viewportInfo,
       const AZ::Vector3& src, const AZ::Vector3& dir, AZ::VectorFloat& distance) override;
   bool SupportsEditorRayIntersect() override;
   AZ::u32 GetBoundingBoxDisplayType() override;
   ```

1. Save the file.

1. In a text editor, open the `EditorPointLightComponent.cpp` file.

1. Connect and disconnect from the `EditorComponentSelectionRequestsBus` in the `Activate` and `Deactivate` functions of the component.

```
   void EditorPointLightComponent::Activate()
   {
       ...
       AzToolsFramework::EditorComponentSelectionRequestsBus::Handler::BusConnect(GetEntityId());
       ...
   }

void EditorPointLightComponent::Deactivate()
   {
       ...
       AzToolsFramework::EditorComponentSelectionRequestsBus::Handler::BusDisconnect();
       ...
   }
   ```

1. Make these edits to your code:
   + Add an implementation of `SupportsEditorRayIntersect` to return `true`. By default, this function returns `false`.
   + Add an implementation of `GetBoundingBoxDisplayType` to return `AzToolsFramework::EditorComponentSelectionRequests::BoundingBoxDisplay::NoBoundingBox`.

```
   bool EditorPointLightComponent::SupportsEditorRayIntersect()
   {
       return true;
   }

AZ::u32 EditorPointLightComponent::GetBoundingBoxDisplayType()
   {
           return AzToolsFramework::EditorComponentSelectionRequests::BoundingBoxDisplay::NoBoundingBox;}
   ```
**Note**
For debugging you could instead return `AzToolsFramework::EditorComponentSelectionRequests::BoundingBoxDisplay:BoundingBox`, but don't leave that turned on.

The next pair of functions walks through wiring up picking and selection support.

1. Add the implementation for the `GetEditorSelectionBoundsViewport` function.

1. Build an AABB centered on the component that spans its extents. Here, grab the entity's world-space position and form an AABB using the point light's radius. Since the point light is drawn as a sphere, call the `GetPointMaxDistance` function.
**Example**

Your code should look like the following.

```
   AZ::Aabb EditorPointLightComponent::GetEditorSelectionBoundsViewport(
       const AzFramework::ViewportInfo& viewportInfo)
   {
       AZ::Vector3 worldTranslation = AZ::Vector3::CreateZero();
       AZ::TransformBus::EventResult(
           worldTranslation, GetEntityId(), &AZ::TransformInterface::GetWorldTranslation);

return AZ::Aabb::CreateCenterRadius(worldTranslation, GetPointMaxDistance());
   }
   ```

In the following step, make changes to the `EditorSelectionIntersectRayViewport` function.
**Example**

```
   // top of file
   <AzToolsFramework/Picking/Manipulators/ManipulatorBounds.h>

...

bool EditorPointLightComponent::EditorSelectionIntersectRayViewport(
       const AzFramework::ViewportInfo& viewportInfo,
       const AZ::Vector3& src, const AZ::Vector3& dir, AZ::VectorFloat& distance)
   {
       AZ::Transform worldFromLocal = AZ::Transform::CreateIdentity();
       AZ::TransformBus::EventResult(
           worldFromLocal, GetEntityId(), &AZ::TransformInterface::GetWorldTM);

const float minorRadius = 0.1f;
       const float majorRadius = GetPointMaxDistance();

const AZ::Vector3 axes[] = {
           AZ::Vector3::CreateAxisX(), AZ::Vector3::CreateAxisY(), AZ::Vector3::CreateAxisZ()
       };

enum { AxisCount = 3 };
       float distances[AxisCount] = { FLT_MAX, FLT_MAX, FLT_MAX };
       bool intersection = false;
       for (size_t axisIndex = 0; axisIndex < AxisCount; ++axisIndex)
       {
            intersection = intersection
                || AzToolsFramework::Picking::IntersectHollowCylinder(
                    src, dir, worldFromLocal.GetTranslation(), axes[axisIndex],
                    minorRadius, majorRadius, distances[axisIndex]);
       }

distance = AZ::GetMin(AZ::GetMin(distances[0], distances[1]), distances[2]);

return intersection;
   }
   ```

1. Take the entity's world-space position and approximate a torus, or a flat hollow cylinder, to stand in for the **Point Light** component's rings. The minor radius is the torus tube — that is, its thickness.

```
   const float minorRadius = 0.1f;
   const float majorRadius = GetPointMaxDistance();
   ```

1. Pick a radius big enough that selecting it in the viewport is easy. The major radius runs from the torus center to the middle of the tube. Because each axis has its own ring, make sure every one of them calls `IntersectHollowCylinder`, which is essentially a torus approximation.

1. Probe a ring per axis and record the intersection distances so you can find the nearest hit.

```
   {
       intersection = intersection
            || AzToolsFramework::Picking::IntersectHollowCylinder(
                src, dir, worldFromLocal.GetTranslation(), axes[axisIndex],
                minorRadius, majorRadius, distances[axisIndex]);
   }
   ```

When a hit lands, the shortest distance comes back.

1. Save the file.

## Get Enabled

### Get Enabled

Reports whether the **[High Quality Shadow](component-high-quality-shadow.md)** component on an entity is turned on.

**Contents**
+ [Inputs](#high-quality-shadow-get-enabled-input)
+ [Outputs](#high-quality-shadow-get-enabled-output)

![getenabled, highqualityshadow, highqualityshadownode]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | Points at the particular entity that fires the events. Out of the box it points at **Self** — the entity onto which the **[Script Canvas](component-script-canvas.md)** component has attached the running script.  Picking a different entity is also allowed. See [Setting Entity Targets](script-canvas-referencing-entities.md) for details. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Enabled | Event | Returns true if the [Script Canvas](component-script-canvas.md) component is enabled. |

## Set Enabled

### Set Enabled

Sets whether the entity's **[High Quality Shadow](component-high-quality-shadow.md)** component is turned on.

**Contents**
+ [Inputs](#high-quality-shadow-set-enabled-input)
+ [Outputs](#high-quality-shadow-set-enabled-output)

![setenabled, highqualityshadow]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | Points at the particular entity that fires the events. Out of the box it points at **Self** — the entity onto which the **[Script Canvas](component-script-canvas.md)** component has attached the running script.  Picking a different entity is also allowed. See [Setting Entity Targets](script-canvas-referencing-entities.md) for details. |
| Enabled | Boolean | Indicates whether the [Script Canvas](component-script-canvas.md) component is enabled. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Infinite Ocean Component with the Track View Editor

### Infinite Ocean Component with the Track View Editor

In the Track View, you can drop the **Infinite Ocean** component into an entity sequence. From there its parameters become keyframes you can adjust along the sequence's timeline.

![[Configure the Infinite Ocean component in the Track View.]]

**Note**
A few **Infinite Ocean** component parameters don't appear in the Track View. As of now, the **Wind Speed** and **Wind Direction** parameters aren't supported.

For more information, see [Using the Track View Editor](cinematics-track-view-editor.md).
