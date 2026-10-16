# Infinite Ocean Component Properties

<a id="source-infinite-ocean-component-properties-infinite-ocean-component-request-bus-interface-using-the-infinite-ocean-component-with-script-canvas"></a> <a id="source-overview"></a> <a id="source-infinite-ocean-component-properties"></a> <a id="source-infinite-ocean-component-properties-1"></a> <a id="source-general"></a> <a id="source-animation"></a>

The parameters below let you reshape how the ocean looks for the **Infinite Ocean** component.

**Contents**
+ [General](general.md)
+ [Animation](general.md#source-animation)
+ [Fog](fog.md)
+ [Caustic](fog.md)
+ [Reflection](reflection.md)
+ [Advanced](reflection.md)
+ [Tessellation Examples](reflection.md)

### General

The general parameters are described below.

**Enable Ocean Bottom**
Switches the endless plane beneath the ocean on or off.
Default value: `True`

**Water Material**
Draws the ocean using the material you assign here, which has to be a water shader.
The stock material sits in the `lumberyard_version/dev/Engine/EngineAssets/Materials/Water/ocean_default.mtl` directory.
Default value: `ocean_default.mtl`

### Animation

These animation parameters drive wave motion and the scrolling of the water texture, together with wind speed and direction.

**Waves Amount**
Sets how frequent the ocean waves are. Raising the value yields waves that look smaller and more tightly packed.
Default value: `0.75`
Valid values: `0.20` to `5.0`

**Waves Size**
Sets how tall the ocean waves stand.
With **Wave Size**, larger values pair better with smaller **Waves Amount** settings.
Default value: `1.25`
Valid values: `0` to `3.0`

**Waves Speed**
Sets how fast the ocean waves travel.
Default value: `1.0`
Valid values: `0` to `5.0`

**Wind Direction**
Sets the heading of the ocean wind, given in radians.
Default value: `1.0`
Valid values: `0` to `6.28`

**Wind Speed**
Sets how fast the ocean wind blows.
Default value: `40.0`
Valid values: `0` to `1000`
