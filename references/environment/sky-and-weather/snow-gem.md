# Snow Gem: Snow Gem, Placing Snow, Configuring Snow, Using Console Variables for Snow, Using the Snow Sample

<a id="source-snow-gem"></a> <a id="source-snow-gem-1"></a> <a id="source-placing-snow"></a> <a id="source-configuring-snow"></a> <a id="source-using-console-variables-for-snow"></a> <a id="source-using-the-snow-sample"></a>

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

The Snow Gem brings convincing snow to your levels, covering both falling snowflakes and surface effects like accumulating snow. The procedure for enabling it lives in [Add modular features and assets with Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md).

**Note**
Keep just one **Snow** entity in any scene.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-snow.md)

### Placing Snow

Snow can be dropped in and tailored to a level by editing its properties — brightness, gravity, the size and count of flakes, how much snow and frost settle on surfaces, and more.

**To add snow to your level**

1. In the **Rollup Bar**, click **Entity**.

1. Under **Browser**, expand **Environment**.

1. Drag the **Snow** entity into your scene.

### Configuring Snow

The snow's settings are adjusted under **Entity Params** and **Entity Properties**.

**Snow Entity Properties**

| Properties | Description |
| --- | --- |
| Enabled | Enables snow effect |
| Radius | Sets the area on which snow falls |
| SnowFall |  |
| Brightness | Sets the brightness of the snow effect |
| GravityScale | Sets the gravity strength, which determines the rate at which snow falls |
| SnowFlakeCount | Sets the quantity of snowflakes |
| SnowFlakeSize | Sets size of individual snowflakes |
| TurbulenceFreq | Sets the frequency of the turbulence affecting the snow |
| TurbulenceStrength | Sets the strength of the turbulence affecting the snow |
| WindScale | Determines the impact of wind on the falling snow |
| Surface |  |
| FrostAmount | Sets the amount of frost on a surface |
| SnowAmount | Sets the amount of snow on a surface |
| SurfaceFreezing | Sets the degree to which surfaces appear frozen |

### Using Console Variables for Snow

The [console variables](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md) listed below apply to the snow entity.

**Snow Entity Console Variables**

| Variable | Description |
| --- | --- |
| r_Snow | Enables snow rendering |
| r_SnowDisplacement | Enables displacement for snow accumulation |
| r_SnowFlakeClusters | Number of snow flake clusters |
| r_SnowHalfRes | When enabled, renders snow at half resolution to conserve fill rate |

### Using the Snow Sample

Pairing the Snow and Clouds gems, the Snow Sample demonstrates using the Snow entity as an environmental special effect in a level. Its Snow entity illustrates how the snow falls and exposes properties you can adjust to vary that snowfall at random over time, making for a livelier, more dynamic weather feel.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-snow.md)
