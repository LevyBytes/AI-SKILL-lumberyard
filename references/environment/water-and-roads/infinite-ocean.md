# Infinite Ocean: Infinite Ocean, Adding the Infinite Ocean Component

<a id="source-infinite-ocean"></a> <a id="source-infinite-ocean-1"></a> <a id="source-adding-the-infinite-ocean-component"></a>

****

| --- |
| This feature is in [preview] release and is subject to change.  |

Adding an ocean surface to your level is what the **Infinite Ocean** component does. That ocean stretches all the way to the horizon, wherever the camera travels through the environment.
+ The ocean simulation rests on a fast Fourier transform (FFT) noise-based gradient, along with normal and height maps, and blends several frequencies and scales to make ambient waves.
+ Players are able to interact with the ocean waves and set off wave propagation, for instance by firing into the water.
+ On higher-end machines, vertex displacement comes into play and enables extra water interaction such as buoyancy and floating objects.

**Note**
Turning on the **Infinite Ocean** component requires that the Water gem be enabled. For details, see [Add modular features and assets with Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md).

**Example Infinite Ocean Component**

![Example Infinite Ocean component in Lumberyard.]

Rendering water in real time is involved, owing to the visual and physical factors at play. As one example, light behaves differently as it crosses from air into water. Although most sunlight bounces off the ocean, a sizable share also enters the water, which absorbs light more strongly than air does. Visible light is made up of a rainbow of differing wavelengths, which show up as different colors.

As an example, blue light reaches deeper into the water, lending the ocean its blue and green tones. The ocean, by contrast, soaks up the red, orange, and yellow wavelengths, stripping those colors out. When light meets a substance, it does one of the following:
+ The light strikes the substance's molecules and then scatters, bouncing off every which way.
+ The light travels straight through the substance.
+ The substance soaks up the light, whether completely or just at certain wavelengths. Lumberyard refers to this as *underwater fog*.

Within Lumberyard, a mix of elements such as sunlight, reflections, and environment probes all feed into how the ocean surface renders. Together those elements approximate how light scatters and gets absorbed within the ocean.

**Topics**
+ [Adding the Infinite Ocean Component](infinite-ocean.md)
+ [Understanding Water Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-water-properties-examples.md)
+ [Infinite Ocean Component Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-properties.md)
+ [Water Shader Material for the Infinite Ocean Component](water-shader-material-for-the-infinite-ocean-component.md)
+ [Best Practices Working with the Infinite Ocean Component](best-practices-working-with-the-infinite-ocean-component.md)
+ [Additional Workflow](infinite-ocean-workflow-constraints.md)
+ [Console Variables for the Infinite Ocean Component](console-variables-for-the-infinite-ocean-component.md)
+ [Infinite Ocean Component with the Track View Editor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-track-view-editor.md)
+ [Infinite Ocean Component Request Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-request-bus-interface.md)
+ [Using the Infinite Ocean Component with Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-working-with-script-canvas.md)

### Adding the Infinite Ocean Component

**To create an infinite ocean in your level**

1. [Create an entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md) in your level.

1. Within the **Entity Inspector**, click **Add Component**, then pick the **Infinite Ocean** component.

For details, see [Working with Components](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-working.md).
