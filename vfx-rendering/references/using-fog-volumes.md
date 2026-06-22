# Using Fog Volumes, Step 3 Write A New Component Mode

> Lumberyard VFX, Particles, and Rendering reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Using Fog Volumes; Step 3: Write a New Component Mode.

## Using Fog Volumes

### Using Fog Volumes

Fog volumes are bounded 3D regions that mark out where non-volumetric fog exists. They don't shift in dynamic, nonuniform ways the way smoke does. Each pixel of an alpha-transparent object sitting behind a fog volume is fogged; that doesn't happen, though, for objects placed inside a fog volume.

While global (Time of Day) fog falls off in an upward direction, a fog volume can fall off in any direction you choose. You can pull off interesting fog shapes and effects, such as fog patches whose size, color, shape, density, and spacing change over time and that respond to wind.

Keep these best practices in mind when building fog volumes
+ Keep fog volumes from overlapping one another.
+ Confine each indoor fog volume to a single sector; spanning more than one risks culling once the main sector goes out of view.
+ Steer clear of nonuniform scaling on fog volumes so rendering stays accurate.
+ If shadow maps are in play inside a fog volume, turn off the environment **VolFogShadows** parameter.

To produce fog effects, attach the **Fog Volume** component to an entity. For more information, see the **[Fog Volume](component-fog-volume.md)** component.

## Step 3: Write a New Component Mode

### Step 3: Write a New Component Mode

With the header and implementation files already revised, the next walkthrough covers authoring a fresh Component Mode. The entry point for that work is a `EditorPointLightComponentMode.h` file, which serves as the Component Mode interface.

**To write a new Component Mode**

1. Open the `lumberyard_version\dev\Gems\LmbrCentral\Code\Source\Rendering` directory.

1. Using any text editor, add a new file named `EditorPointLightComponentMode.h`.

1. Paste in the code below. Pulling in `EditorBaseComponentMode.h` is what lets your class derive from `EditorBaseComponentMode`.

```
   #include <AzToolsFramework/ComponentMode/EditorBaseComponentMode.h>
   ```

1. Every Component Mode is required to derive from `EditorBaseComponentMode`, so confirm that inheritance.

```
   : public AzToolsFramework::ComponentModeFramework::EditorBaseComponentMode
   ```

1. Add the following to override the `Refresh` function on `EditorBaseComponentMode`.

```
   // EditorBaseComponentMode
   void Refresh() override;
   ```

Whenever an undo or redo occurs, `Refresh` runs so the Component Mode mirrors the component's present state. As an illustration, manipulator placement has to be recomputed once an action is undone or redone.
**Note**
Keep the `EditorBaseComponentMode` interface deliberately minimal. Take on only the pieces your code actually requires.

1. Declare a manipulator that edits a particular property on the component. Because this example relies on `LinearManipulator`, you can drag a point along one chosen axis.

```
   AZStd::shared_ptr<AzToolsFramework::LinearManipulator> m_pointMaxDistanceManipulator; ///< Manipulator for point max distance property.
   ```
**Note**
The `ManipulatorManager` expects an `AZStd::shared_ptr` to own the lifetime of the `LinearManipulator` property, so use one.
While this walkthrough sticks to the `LinearManipulator` property alone, other choices exist. Two-axis editing comes from the `PlanarManipulator`, and the `AngularManipulator` handles rotation of a value. Aggregate options such as `TranslationManipulators` and `RotationManipulators` are also available. Deriving from `BaseManipulator` lets you author and extend custom manipulators, though that route is advanced and generally discouraged, since tailoring the callbacks on the stock manipulators usually covers what you need.

1. Save your file.
**Example EditorPointLightComponentMode.h**

The result should resemble the listing below. Notice the light interface.

```
   #pragma once

#include <AzToolsFramework/ComponentMode/EditorBaseComponentMode.h>

namespace AzToolsFramework
   {
       class LinearManipulator;
   }

namespace LmbrCentral
   {
       class EditorPointLightComponentMode
           : public AzToolsFramework::ComponentModeFramework::EditorBaseComponentMode
       {
       public:
           EditorPointLightComponentMode(
               const AZ::EntityComponentIdPair& entityComponentIdPair, AZ::Uuid componentType);
           ~EditorPointLightComponentMode();

// EditorBaseComponentMode
           void Refresh() override;
       private:
           AZStd::shared_ptr<AzToolsFramework::LinearManipulator> m_pointMaxDistanceManipulator; /// Manipulator for point max distance property.
       };
   } // namespace LmbrCentral
   ```

### Implement Component Mode

Having finished the interface side of a Component Mode, move on to creating a `EditorPointLightComponentMode.cpp` file. The implementation for the **Point Light** component's Component Mode lives in this file.

The edits you apply to the file during this walkthrough are:

1. [Construction](#construct-component-mode)

1. [Manipulator Setup](#set-up-manipulator)

1. [Manipulator Callbacks](#manipulator-callbacks)

**Example EditorPointLightComponentMode.cpp**
Once this walkthrough is complete, your `EditorPointLightComponentMode.cpp` file resembles the following.

```
#include "LmbrCentral_precompiled.h"
#include "EditorPointLightComponentMode.h"

#include <AzCore/Component/TransformBus.h>
#include <AzToolsFramework/Manipulators/LinearManipulator.h>
#include <AzToolsFramework/Manipulators/ManipulatorManager.h>

#include <LmbrCentral/Rendering/EditorLightComponentBus.h>

namespace LmbrCentral
{
    EditorPointLightComponentMode::EditorPointLightComponentMode(
        const AZ::EntityComponentIdPair& entityComponentIdPair, AZ::Uuid componentType)
        : EditorBaseComponentMode(entityComponentIdPair, componentType)
    {
        AZ::Transform worldFromLocal = AZ::Transform::CreateIdentity();
        AZ::TransformBus::EventResult(
            worldFromLocal, GetEntityId(), &AZ::TransformInterface::GetWorldTM);

m_pointMaxDistanceManipulator = AzToolsFramework::LinearManipulator::MakeShared>(worldFromLocal);
        m_pointMaxDistanceManipulator->AddEntityId(GetEntityId());
        m_pointMaxDistanceManipulator->SetAxis(AZ::Vector3::CreateAxisX());

Refresh();

const AZ::Color manipulatorColor(0.3f, 0.3f, 0.3f, 1.0f);
        const float manipulatorSize = 0.05f;

AzToolsFramework::ManipulatorViews views;
        views.emplace_back(AzToolsFramework::CreateManipulatorViewQuadBillboard(manipulatorColor, manipulatorSize));
        m_pointMaxDistanceManipulator->SetViews(AZStd::move(views));

struct SharedState
        {
            float m_startingPointMaxDistance = 0.0f;
        };

auto sharedState = AZStd::make_shared<SharedState>();
        m_pointMaxDistanceManipulator->InstallLeftMouseDownCallback(
            [this, sharedState] (const AzToolsFramework::LinearManipulator::Action& /*action*/) mutable
        {
            float currentMaxDistance = 0.0f;
            EditorLightComponentRequestBus::EventResult(
                currentMaxDistance, GetEntityId(), &EditorLightComponentRequests::GetPointMaxDistance);

sharedState->m_startingPointMaxDistance = currentMaxDistance;
        });

m_pointMaxDistanceManipulator->InstallMouseMoveCallback(
            [this, sharedState](const AzToolsFramework::LinearManipulator::Action& action)
        {
            const AZ::VectorFloat axisDisplacement = action.LocalPositionOffset().Dot(action.m_fixed.m_axis);

EditorLightComponentRequestBus::Event(
                GetEntityId(), &EditorLightComponentRequests::SetPointMaxDistance,
                (sharedState->m_startingPointMaxDistance + axisDisplacement).GetMax(AZ::VectorFloat(0.1f)));

const AZ::Vector3 localPosition = action.LocalPosition().GetMax(AZ::Vector3(0.1f, 0.0f, 0.0f));
            m_pointMaxDistanceManipulator->SetLocalTransform(AZ::Transform::CreateTranslation(localPosition));
            m_pointMaxDistanceManipulator->SetBoundsDirty();

// ensure property grid values are refreshed
            AzToolsFramework::ToolsApplicationNotificationBus::Broadcast(
                &AzToolsFramework::ToolsApplicationNotificationBus::Events::InvalidatePropertyDisplay,
                AzToolsFramework::Refresh_Values);
        });

m_pointMaxDistanceManipulator->Register(AzToolsFramework::g_mainManipulatorManagerId);
    }

EditorPointLightComponentMode::~EditorPointLightComponentMode()
    {
        m_pointMaxDistanceManipulator->Unregister();
    }

void EditorPointLightComponentMode::Refresh()
    {
        float currentMaxDistance = 0.0f;
        EditorLightComponentRequestBus::EventResult(
            currentMaxDistance, GetEntityId(), &EditorLightComponentRequests::GetPointMaxDistance);

m_pointMaxDistanceManipulator->SetLocalTransform(
            AZ::Transform::CreateTranslation(AZ::Vector3::CreateAxisX() * currentMaxDistance));
    }
} // namespace LmbrCentral
```

**Note**
Nearly all of this file's code concerns the manipulator. Although manipulators sit at a low level, they hand you a great deal of control.

### Construction

Most of the work happens inside the Component Mode constructor.

**To construct a Component Mode**

1. Open the `lumberyard_version\dev\Gems\LmbrCentral\Code\Source\Rendering` directory.

1. In a text editor, add a new file and call it `EditorPointLightComponentMode.cpp`.

1. Invoke the `EditorBaseComponentMode` constructor, passing the `Entity` and `ComponentId` together with the `componentType`.

```
   EditorPointLightComponentMode::EditorPointLightComponentMode(
       const AZ::EntityComponentIdPair& entityComponentIdPair, AZ::Uuid componentType)
       : EditorBaseComponentMode(entityComponentIdPair, componentType) // IMPORTANT
   ```

### Manipulator Setup

Now wire up the component's manipulator.

**To set up the manipulator**

1. Within the `EditorPointLightComponentMode.cpp` file, locate the `LinearManipulator` in the code.

1. Fetch the world transform of the entity hosting the component and hand that value to the manipulator's constructor. The manipulator needs a space to operate in, which for components is normally the entity transform. Should you prefer world-space operation, supply the identity transform instead.

```
   AZ::Transform worldFromLocal = AZ::Transform::CreateIdentity();
   AZ::TransformBus::EventResult(
       worldFromLocal, GetEntityId(), &AZ::TransformInterface::GetWorldTM);

m_pointMaxDistanceManipulator = AzToolsFramework::LinearManipulator::MakeShared>(worldFromLocal);
   ```
**Note**

The `worldFromLocal` name signals the direction in which this transform moves a position. Given a point in the entity's local space, the transform carries it from local space into world space. That convention makes it easier to reason about the multiplication order of transforms and vectors when debugging. Because Lumberyard works in column major ordering, the matrix multiplication runs from right to left.
To illustrate, with a vector named `localPosition` and a transform named `worldFromLocal`, the product `worldFromLocal` * `localPosition` is ordered correctly because the two `local` identifiers sit beside each other. That product moves `localPosition` to where it belongs in world space.

1. (Optional) Attach the `EntityId` to the manipulator, which makes tracking undo and redo of manipulator operations on entities easier.

On every mouse move, the attached `EntityIds` are flagged as *dirty*. Once a manipulator action finishes, Lumberyard diffs the entity and component serialized state from before and after the event. A recorded undo step follows if the entity changed; otherwise the candidate undo action is discarded. Keep in mind this only captures the change the manipulator made to the serialized entity state. For other custom operations you want undoable, derive a fresh `UndoCommand` from `URSequencePoint`.

```
   m_pointMaxDistanceManipulator->AddEntityId(GetEntityId());
   ```

1. With `SetAxis`, hand it a vector expressed in the entity's local space. That vector sets the direction the `LinearManipulator` travels along in local space. Here the example picks the x-axis, but any other vector works too.

```
   m_pointMaxDistanceManipulator->SetAxis(AZ::Vector3::CreateAxisX());
   ```

1. Position the manipulator by querying the `EditorLightComponent`. Since no direct reference (pointer) to the component or entity is available, every exchange goes through EBuses.

```
   // From void EditorPointLightComponentMode::Refresh()
   float currentMaxDistance = 0.0f;
   EditorLightComponentRequestBus::EventResult(
       currentMaxDistance, GetEntityId(), &EditorLightComponentRequests::GetPointMaxDistance);
   ```
**Note**
Relying on EBuses and `EntityIds` brings these benefits:
There's no need to bind a Component Mode to one particular component. Consider how the **Box Shape** and **PhysX Collider** components both want comparable editing features, like resizing an oriented bounding box's dimensions inside the viewport. Since the `EditorBoxShapeComponent.h` and `EditorPhysXColliderComponent.h` files both pull in the `BoxManipulatorRequestBus`, you get an interface that retrieves the shape or collider transform and reads or writes its dimensions. That lets a single `BoxComponentMode` serve both files.
You also sidestep the headaches of entities being torn down and rebuilt on each undo and redo. When an entity is altered while an undo action records, undoing it destroys the live entity and rebuilds it by restoring the entity's earlier saved state. Lifetime management grows trickier if a Component Mode holds a direct reference to the `EditorComponent` rather than merely an `EntityId`. Consequently, the `EditorComponent` you intend to edit has to publish the get and set actions you require on its request bus; without that, a Component Mode has no way to read or write the actions.

1. `SetLocalTransform` assigns the manipulator's transform, which defaults to the entity's own local space. Compute it by reading the present `PointMaxDistance` and shifting the manipulator handle that far along the x-axis.

Since the `ManipulatorView` carries no orientation in the example below, you can call `CreateTranslation` on the `Transform` class.

```
   // From void EditorPointLightComponentMode::Refresh()
   m_pointMaxDistanceManipulator->SetLocalTransform(
       AZ::Transform::CreateTranslation(AZ::Vector3::CreateAxisX() * currentMaxDistance));
   ```

1. Set up the `ManipulatorView`.

A manipulator's behavior is kept separate from its viewport appearance. As a result, one `LinearManipulator` might render as a line, a cone, a cube, or a screen-aligned quad. Multiple views are supported by `LinearManipulator`, which pairs well with the classic `TranslationManipulator`. For each axis, you can draw a line plus a cone (an arrow) to depict the `LinearManipulator`.

1. Build an `AZStd::vector` holding the views along with a `QuadBillboardView` that defines the shape's color and dimensions.

1. Attach the new `views` onto the manipulator itself by calling `SetViews`.
**Example**

```
   const AZ::Color manipulatorColor(0.3f, 0.3f, 0.3f, 1.0f);
   const float manipulatorSize = 0.05f;

AzToolsFramework::ManipulatorViews views;
   views.emplace_back(AzToolsFramework::CreateManipulatorViewQuadBillboard(manipulatorColor, manipulatorSize));
   m_pointMaxDistanceManipulator->SetViews(AZStd::move(views));
   ```

1. Save the file.
**Example**

So far your code should look like this.

```
   // EditorPointLightComponentMode::EditorPointLightComponentMode()
   AZ::Transform worldFromLocal = AZ::Transform::CreateIdentity();
   AZ::TransformBus::EventResult(
       worldFromLocal, GetEntityId(), &AZ::TransformInterface::GetWorldTM);

m_pointMaxDistanceManipulator = AzToolsFramework::LinearManipulator::MakeShared>(worldFromLocal);
   m_pointMaxDistanceManipulator->AddEntityId(GetEntityId());
   m_pointMaxDistanceManipulator->SetAxis(AZ::Vector3::CreateAxisX());

// Refresh(); inlined/expanded
   float currentMaxDistance = 0.0f;
   EditorLightComponentRequestBus::EventResult(
       currentMaxDistance, GetEntityId(), &EditorLightComponentRequests::GetPointMaxDistance);

m_pointMaxDistanceManipulator->SetLocalTransform(
       AZ::Transform::CreateTranslation(AZ::Vector3::CreateAxisX() * currentMaxDistance));

const AZ::Color manipulatorColor(0.3f, 0.3f, 0.3f, 1.0f);
   const float manipulatorSize = 0.05f;

AzToolsFramework::ManipulatorViews views;
   views.emplace_back(AzToolsFramework::CreateManipulatorViewQuadBillboard(manipulatorColor, manipulatorSize));
   m_pointMaxDistanceManipulator->SetViews(AZStd::move(views));
   ```

### Manipulator Callbacks

Next, define how the manipulator reacts as you handle it within the viewport.

**To set up manipulator callbacks**

1. Inside the `EditorPointLightComponentMode.cpp` file, add the code below to set up a bit of shared state that all the callbacks can reach.

```
   struct SharedState
   {
       float m_startingPointMaxDistance = 0.0f;
   };

auto sharedState = AZStd::make_shared<SharedState>();
   ```
**Note**
A member could be added to `EditorPointLightComponentMode` and referenced from each lambda expression. Yet since only the lambda expressions touch this state, hold its scope as tight as you can.

1. Apply `AZStd::shared_ptr` so the lambda expressions grab the pointer by value. Doing so makes the lambda expressions own the shared state and genuinely close over it, much like a JavaScript closure.

```
   m_pointMaxDistanceManipulator->InstallLeftMouseDownCallback(
       [this, sharedState] (const AzToolsFramework::LinearManipulator::Action& /*action*/) mutable
   {
       float currentMaxDistance = 0.0f;
       EditorLightComponentRequestBus::EventResult(
           currentMaxDistance, GetEntityId(), &EditorLightComponentRequests::GetPointMaxDistance);

sharedState->m_startingPointMaxDistance = currentMaxDistance;
   });
   ```

1. Tap into the data held within `EditorPointLightComponentMode`. That grants access to the `EntityId` once it captures the `this` pointer.

```
   m_pointMaxDistanceManipulator->InstallMouseMoveCallback(
       [this, sharedState](const AzToolsFramework::LinearManipulator::Action& action)
   {
       const AZ::VectorFloat axisDisplacement = action.LocalPositionOffset().Dot(action.m_fixed.m_axis);

EditorLightComponentRequestBus::Event(
           GetEntityId(), &EditorLightComponentRequests::SetPointMaxDistance,
           (sharedState->m_startingPointMaxDistance + axisDisplacement).GetMax(AZ::VectorFloat(0.1f)));

const AZ::Vector3 localPosition = action.LocalPosition().GetMax(AZ::Vector3(0.1f, 0.0f, 0.0f));
       m_pointMaxDistanceManipulator->SetLocalTransform(AZ::Transform::CreateTranslation(localPosition));
       m_pointMaxDistanceManipulator->SetBoundsDirty();

// ensure property grid values are refreshed
       AzToolsFramework::ToolsApplicationNotificationBus::Broadcast(
           &AzToolsFramework::ToolsApplicationNotificationBus::Events::InvalidatePropertyDisplay,
           AzToolsFramework::Refresh_Values);
   });
   ```

A struct named `Action` is handed to you by the callback that the `LinearManipulator` provides. Details about the manipulator's present state are carried inside that struct.

1. To work out how far movement went along the axis, place a `.Dot` between the `LocalPositionOffset` and the manipulator's fixed axis. The result projects `LocalPositionOffset` onto the axis and yields the distance traveled.

```
   const AZ::VectorFloat axisDisplacement = action.LocalPositionOffset().Dot(action.m_fixed.m_axis);
   ```

Three pieces make up the manipulator action. By specifying these properties you govern how each one alters your component.
   + **Fixed** – Holds data tied to the manipulator and fixed at creation time. Frequently this is the movement axis or plane.
   + **Start** – The manipulator's state at `MouseDown`.
   + **Current** – The manipulator's live state throughout a `MouseMove`.

1. With the `axisDisplacement` computed, feed that value in to set the current `PointMaxDistance`, which refreshes the component's state. The manipulator's `LocalTransform` also has to be updated, or the manipulator's on-screen representation won't move. Accomplish that by reading the action's `LocalPosition` and assigning the manipulator's `LocalTransform`.

```
   const AZ::Vector3 localPosition = action.LocalPosition().GetMax(AZ::Vector3(0.1f, 0.0f, 0.0f));
   m_pointMaxDistanceManipulator->SetLocalTransform(AZ::Transform::CreateTranslation(localPosition));
   ```

1. Once the manipulator's `LocalTransform` is updated, flag its bounds as *dirty* so they get recomputed for intersection tests.

```
   m_pointMaxDistanceManipulator->SetBoundsDirty();
   ```

1. Add the code below to let the editor know you changed a property that the **Entity Inspector** must refresh. Skip this update and the component's properties in the **Entity Inspector** won't line up with the component's viewport appearance.

```
   AzToolsFramework::ToolsApplicationNotificationBus::Broadcast(
           &AzToolsFramework::ToolsApplicationNotificationBus::Events::InvalidatePropertyDisplay,
           AzToolsFramework::Refresh_Values);
   ```

1. Hook the manipulator up to the primary `ManipulatorManager`. That binds this manipulator to the main viewport.

```
   m_pointMaxDistanceManipulator->Register(AzToolsFramework::g_mainManipulatorManagerId);
   ```

1. When the manipulator is destroyed, it has to be unregistered from the `ManipulatorManager`. Handle that by placing this call inside your Component Mode destructor.

```
   EditorPointLightComponentMode::~EditorPointLightComponentMode()
   {
       m_pointMaxDistanceManipulator->Unregister();
   }
   ```
**Example**

The snippet that follows overrides the `InstallLeftMouseDownCallback` and `InstallMouseMoveCallback` callbacks to reach the behavior you're after. It spells out the callback logic.

```
   struct SharedState
   {
       float m_startingPointMaxDistance = 0.0f;
   };

auto sharedState = AZStd::make_shared<SharedState>();
   m_pointMaxDistanceManipulator->InstallLeftMouseDownCallback(
       [this, sharedState] (const AzToolsFramework::LinearManipulator::Action& /*action*/) mutable
   {
       float currentMaxDistance = 0.0f;
       EditorLightComponentRequestBus::EventResult(
           currentMaxDistance, GetEntityId(), &EditorLightComponentRequests::GetPointMaxDistance);

sharedState->m_startingPointMaxDistance = currentMaxDistance;
   });

m_pointMaxDistanceManipulator->InstallMouseMoveCallback(
       [this, sharedState](const AzToolsFramework::LinearManipulator::Action& action)
   {
       const AZ::VectorFloat axisDisplacement = action.LocalPositionOffset().Dot(action.m_fixed.m_axis);

EditorLightComponentRequestBus::Event(
           GetEntityId(), &EditorLightComponentRequests::SetPointMaxDistance,
           (sharedState->m_startingPointMaxDistance + axisDisplacement).GetMax(AZ::VectorFloat(0.1f)));

const AZ::Vector3 localPosition = action.LocalPosition().GetMax(AZ::Vector3(AZ::VectorFloat(0.1f)));
       m_pointMaxDistanceManipulator->SetLocalTransform(AZ::Transform::CreateTranslation(localPosition));
       m_pointMaxDistanceManipulator->SetBoundsDirty();

// ensure property grid values are refreshed
       AzToolsFramework::ToolsApplicationNotificationBus::Broadcast(
           &AzToolsFramework::ToolsApplicationNotificationBus::Events::InvalidatePropertyDisplay,
           AzToolsFramework::Refresh_Values);
   });
   ```

1. To watch a Component Mode work, return to `EditorPointLightComponent.h` and delete the comment lines you inserted earlier. Refer to [EditorPointLightComponent.cpp](delegate-component-mode.md#new-component-mode-example).

```
   #include "EditorPointLightComponentMode"

...

m_componentModeDelegate.ConnectWithSingleComponentMode<
       EditorPointLightComponent, EditorPointLightComponentMode>(
           AZ::EntityComponentIdPair(GetEntityId(), GetId()), nullptr);
   ```

1. Save your file.
