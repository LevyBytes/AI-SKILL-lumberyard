# Setting Decal Parameters: Setting Decal Parameters, To set decal parameters in the Rollup Bar, To set shader decal parameters

<a id="source-setting-decal-parameters"></a> <a id="source-setting-decal-parameters-1"></a> <a id="source-to-set-decal-parameters-in-the-rollup-bar"></a> <a id="source-to-set-shader-decal-parameters"></a>

Run through the procedures below to set up decal mapping parameters.

### To set decal parameters in the Rollup Bar

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

You'll find most decal parameters in the Rollup Bar on the **Objects** tab, under **Misc**, **Decal**.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-maps-decal-creating.md)

**To set decal parameters in the Rollup Bar**

1. Within the Rollup Bar, under **Objects**, click **Misc**, **Decal**.

1. Under **Decal Params**, tune the parameters below:
   + **ProjectionType** – Pick a projection type from the drop-down: **Planar**, **ProjectOnStaticObjects**, **ProjectOnTerrain**, and **ProjectOnTerrainAndStaticObjects**.
   + **Deferred** – Turn this on to allow deferred decal projection.
   + **View Distance Multiplier** – Sets how far away the decal stays visible. It defaults to 1, and raising it extends the visibility range.
   + **SortPriority** – Determines whether this decal draws over another decal.
   + **Projection Depth** – Sets how deep (how far) the decal projects from the object, which can also influence how decals blend.

### To set shader decal parameters

A handful of decal parameters live in the Material Editor under **Shader Params**.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-maps-decal-creating.md)

**To set decal mapping parameters**

1. In Lumberyard Editor, click **Tools**, **Material Editor**.

1. Click the **Add New Item** button.

1. Pick a decals folder, then a subfolder, and click **Save**. The new material is then selected for you with its default settings.

1. Under **Shader Generation Params**, select **Decal**.

1. Right-click the decal you just made and click **Assign to Selected Objects**.

1. Under **Shader Params**, tune the values of the parameters below:

1. **Decal Alpha Falloff** – Sets the power applied to the decal alpha.

1. **Decal Alpha Multiplier** – Sets the multiplier applied to the decal alpha.

1. **Decal Diffuse Opacity** – Sets the opacity multiplier that fades out the decal's diffuse color.
