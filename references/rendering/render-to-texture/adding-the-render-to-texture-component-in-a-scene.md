# Add the Render to Texture component to a scene

<a id="source-render-to-texture-road"></a> <a id="source-overview"></a> <a id="source-render-to-texture"></a> <a id="source-render-to-texture-1"></a> <a id="source-adding-the-render-to-texture-component-in-a-scene"></a>

**Preview:** This is a preview feature whose behavior may still change.

The **Render to Texture** component captures a scene from a chosen camera and writes the result into a texture. Typical uses include rear-view mirrors, security-camera displays, and showing 3D models directly in the viewport.

Before this component will work, the [Render to Texture](../render-to-texture.md) gem has to be turned on. The steps for turning gems on are covered in [Enabling Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-using-project-configurator.md).

Illustration: Render to Texture gem in the Project Configurator. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

**Topics**
+ [Adding the Render to Texture Component in a Scene](adding-the-render-to-texture-component-in-a-scene.md)
+ [Adding a Render Target to a UI Element](adding-a-render-target-to-a-ui-element.md)
+ [Render to Texture Properties](adding-a-render-target-to-a-ui-element.md)
+ [EBus Request Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-render-to-texture.md#component-render-to-texture-ebus)
+ [EBus Notification Bus Interface](ebus-notification-bus-interface.md)
+ [Known Limitations](ebus-notification-bus-interface.md)

### Adding the Render to Texture Component in a Scene

**Example**
In this setup, entity (**1**) carries both a **[Camera](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-camera.md)** component and a **Render to Texture** component and is pointed at a game object, entity (**2**). On entity (**1**), a render target is named through the **Render to Texture** component. That render target is then referenced as the diffuse texture inside a material file, and applying that material to entity (**3**) makes the render target show up in the viewport.

Illustration: Render to Texture component in the viewport. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

**To use the Render to Texture component**

1. Within Lumberyard Editor, add an entity to the viewport. Details are in [Creating an Entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md).

1. From the **Entity Inspector**, click **Add Component**.

1. Pick the **Camera** component, choose **Be this camera**, and then aim the camera entity at an object in your level by driving it with the viewport camera controls.

1. Back in the **Entity Inspector**, click **Add Component**.

1. Choose the **Render to Texture** component.

1. Under **Texture name**, type a name whose first character is `$`, for instance `$rendertarget`.
**Note**
That leading `$` signals to Lumberyard that the texture is not read from disk. Omit it and Lumberyard attempts to find the texture file on disk, which can hurt performance.

1. Bring up the **Material Editor** by choosing **Tools**, **Material Editor**, or by pressing **M**.

1. Use the **Add New Item** icon to make a material, give it a name such as `RenderToTexture`, and then click **Save**.

1. Within the **Texture Maps** section, set **Diffuse** to the **Texture name** you chose earlier, such as `$rendertarget`.

1. From the **Asset Browser**, find `primitive_plane.cgf`, then select it and drag the file into the viewport.

1. Apply the material to the primitive plane entity. Under the **Mesh** component, set the **Material override** property to the material file you built, such as `RenderToTexture.mtl`.

The primitive plane entity now displays the texture coming from the **Render to Texture** component.
