# Lightning: GetSpeedOfSoundScale, SetLightRadiusVariation, GetLightRadiusVariation, SetLightIntensityVariation, GetLightIntensityVariation

<a id="source-getspeedofsoundscale"></a> <a id="source-setlightradiusvariation"></a> <a id="source-getlightradiusvariation"></a> <a id="source-setlightintensityvariation"></a> <a id="source-getlightintensityvariation"></a>

Yields the speed-of-sound scale for this effect.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetLightRadiusVariation

Assigns the amount of random variation layered onto the light's radius.

The variation is expressed as a percentage of the radius. With a value of `0.2`, anywhere from –20% to 20% of the radius value is folded back into the light's radius.

So if the radius is `5.0` and the variation is `0.2`, the radius spans: 5.0 +/– (5.0 * 0.2), that is, 5.0 +/– 20% of 5.0.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetLightRadiusVariation

Yields the amount of random variation applied to the light's radius.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetLightIntensityVariation

Assigns the amount of random variation layered onto the **Light** component's diffuse and specular multipliers.

The **Light** component derives the intensity from how long the lightning effect lasts. This value is a percentage of that derived intensity. With a value of `0.2`, anywhere from –20% to 20% of the intensity is folded back into the light's diffuse and specular multipliers.

So if the intensity is `10.0` and the variation is `0.3`, the range works out to: 10.0 +/– (10.0 * 0.3), that is, 10.0 +/– 30% of 10.0.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetLightIntensityVariation

Yields the amount of random variation applied to the light's diffuse and specular multipliers.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes


Prerequisites: [owning Lightning context](component-properties.md).
