# Fog Volume: Density Noise (Volumetric Fog Only), Light Component Fog Properties, Volumetric Fog Examples

<a id="source-density-noise-volumetric-fog-only"></a> <a id="source-light-component-fog-properties"></a> <a id="source-volumetric-fog-examples"></a>

These are the density noise options on the **Fog Volume** component:

**Scale**
Sets the noise value for the fog volume density. This parameter governs how thick the individual fog patches are. A low value thins the fog density and widens the gaps between fog patches.
Default: `1`
Valid values: `0` to `10`

**Offset**
Shifts the noise value applied to the density. Set a value to break the solid fog volume shape apart into patches.
Default: `1`
Valid values: `-2` to `2`

**Time frequency**
Sets how often, in time, the density noise varies. High frequencies produce fog that shifts rapidly. Use this parameter to have individual fog patches reshape themselves over their lifetime.
As a best practice, keep this value low. High values make the fog reshape too rapidly.
Default: `0`
Valid values: `0` to `1`

**Spatial frequency**
Sets the spatial frequency of the density noise. Use this parameter to control how much patchy fog appears in the fog volume. Raising the z-value builds a layered look in the volume by stacking fog patches on one another. Larger x- and y-values yield more separate fog patches inside the volume.
Default: `10`, `10`, `10`

### Light Component Fog Properties

When you attach light components to your entities, you also gain the following parameters for those light components:

**Volumetric Fog**
Lets the light influence volumetric fog.

**Volumetric Fog Only**
Lets the light influence volumetric fog while leaving other objects, meshes among them, untouched.

**Example**
The example below has the **Volumetric Fog On** parameter turned on for the light component.

![Fog Volume component and light component where Volumetric Fog is enabled.]

**Example**
The example below has the **Volumetric Fog** parameter turned off for the light component.

![Fog Volume component and light component where Volumetric Fog is disabled.]

For more on light components, see [Rendering](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-components.md#component-entity-rendering).

### Volumetric Fog Examples

**Example**
The example below sets **Latitude** to `0`. The fall off shows up on the fog volume's left side, running along the x-axis.

![Fog Volume component example with fall off on one side, or 0 degrees latitude.]

**Example**
The example below sets **Latitude** to `90`. The fall off shows up on top of the fog volume.

![Fog Volume component example fall off on the top of the volume, or 90 degrees latitude.]

**Note**
On the **Fog Volume** component, the **Latitude** and **Longitude** parameters operate in world space. Changes to the local transform leave these parameters unaffected. Together the **Latitude** and **Longitude** parameters position the fog volume on the xy-plane. By supplying different values you can aim the fog volume in any direction.

Prerequisites: [owning Fog Volume context](properties.md).
