# Step 5: Handle Selection in the Viewport: Step 5: Handle Selection in the Viewport

<a id="source-step-5-handle-selection-in-the-viewport"></a> <a id="source-step-5-handle-selection-in-the-viewport-1"></a>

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
