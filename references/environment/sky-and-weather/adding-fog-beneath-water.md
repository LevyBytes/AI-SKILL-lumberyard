# Adding Fog Beneath Water: Adding Fog Beneath Water

<a id="source-adding-fog-beneath-water"></a> <a id="source-adding-fog-beneath-water-1"></a>

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

You can lay convincing fog under water surfaces. For more on Lumberyard's fog system, see [Fog Systems](fog-systems.md).

**To add fog beneath water**

1. In your level, click the water volume entity you want to fog.

1. On the **Objects** tab of the **Rollup Bar**, choose **Area**, **WaterVolume**, **WaterVolume Params**, and adjust these parameters as needed.
**FogDensity**
Sets how thick the fog looks.
**FogColor**
Picks the fog color.
**FogColorMultiplier**
Controls how bright the fog color appears.
**FogColorAffectedBySun**
Lets the [Setting Sun Parameters and Console Variables](setting-sun-parameters-and-console-variables.md) **Sun color** parameter value influence the fog color.
**FogShadowing**
Lets the water surface catch shadows, with adjustable shadow darkness. Valid values run 0–1.
For this to work, the console variable **r_FogShadowsWater** has to be set to 1. **FogShadowing** is only on offer when Lumberyard Editor's **Config Spec** setting is **Very High**.
On top of that, when the **VolFogShadows** property is turned on in the **Terrain\Environment** panel of the **Rollup Bar**, shadow darkness jumps to full automatically. The fog above the water, however, gets volumetric shadowing.
**CapFogAtVolumeDepth**
When false, fog keeps rendering below the river depth you specified.
