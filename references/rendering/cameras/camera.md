# Camera: Camera, Camera Component Properties, EBus Request Bus Interface, Creating Camera Entity from View

<a id="source-camera"></a> <a id="source-camera-1"></a> <a id="source-camera-component-properties"></a> <a id="source-ebus-request-bus-interface-2"></a> <a id="source-creating-camera-entity-from-view"></a>

The **Camera** component lets an entity serve as a camera. Before you can use it, your project needs a Camera Framework gem. For information, see [Camera Framework Gem](camera-framework-gem.md).

### Camera Component Properties

The **Camera** component has the following properties:

****

| Name | Description |
| --- | --- |
| **Field of view** | Vertical field of view in degrees. Valid values: `0` to `180`  Default value: `75` |
| **Near clip distance** | Distance to the near clip plane of the view frustum in meters. Default value: `0.2` |
| **Far clip distance** | Distance to the near far plane of the view frustum in meters. Default value: `1024` |
| **Be this camera** | The editor adopts the chosen camera as its own view. For more information, see [Changing the Camera View](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-viewport.md#lumberyard-editor-viewport-camera). |
| Frustum length | Length of the frustum shape. Default value: `1.0` percent |
| **Frustum color** | Color of the frustum shape. Default value: `255`, `255`, `0` |

### EBus Request Bus Interface

Use the following request functions with the event bus (EBus) interface, `CameraRequestBus`, to communicate with other components of your game.

For more information, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

****

| Request Name | Description |
| --- | --- |
| `GetFov` | Gets the current field of view. |
| `SetFov` | Sets the current field of view. |
| `GetNearClipDistance` | Gets the current near clip distance. |
| `SetNearClipDistance` | Sets the current near clip distance. |
| `GetFarClipDistance` | Gets the current far clip distance. |
| `SetFarClipDistance` | Sets the current far clip distance. |

The following is an example of script using the **Request Bus Interface**.

```
local camerasample =
{
    Properties =
    {
    }
}
 
function camerasample:OnActivate()
    CameraRequestBus.Event.SetFov(self.entityId, 85)
    local nearClip = CameraRequestBus.Event.GetNearClipDistance(self.entityId)
    CameraRequestBus.Event.SetFarClipDistance(self.entityId, nearClip + 1024)
end
 
return camerasample
```

### Creating Camera Entity from View

To make a static camera view from a particular entity, right-click that entity in the viewport and choose **Create camera entity from view**. Lumberyard drops a new entity carrying a camera component at the same spot. Tweak the camera's view by editing its transform component.
