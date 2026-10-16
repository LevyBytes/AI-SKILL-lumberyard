# Step 5: Handle Selection in the Viewport: Step 5: Handle Selection in the Viewport, Step 5: Handle Selection in the Viewport — 1.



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


Prerequisites: [owning section or bus context](overview.md), [complete section setup and conditions](overview.md).
