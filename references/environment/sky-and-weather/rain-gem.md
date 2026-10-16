# Rain Gem: Rain Gem, Placing Rain, Configuring Rain, Using Console Variables for Rain, Using the Rain Sample

<a id="source-rain-gem"></a> <a id="source-rain-gem-1"></a> <a id="source-placing-rain"></a> <a id="source-configuring-rain"></a> <a id="source-using-console-variables-for-rain"></a> <a id="source-using-the-rain-sample"></a>

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

Use the Rain Gem to bring believable rain to your levels — drops, puddles, mist, wet-looking surfaces, and splashes all included. The steps for switching it on appear in [Add modular features and assets with Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md).

Built as a game object extension, the gem preloads every texture named in `raintextures.xml` as it initializes.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-rain.md)

**Note**
Keep just one Rain entity in any given scene.

### Placing Rain

By editing its properties you can tune rain to a level — puddle quantity, the strength and frequency of puddle ripples, how heavy the rain is, the size and fall speed of the drops, and more.

**To add rain to your level**

1. In the **Rollup Bar**, click **Entity**.

1. Under **Browser**, expand **Environment**.

1. Drag the **Rain** entity into your scene.

### Configuring Rain

The rain's settings are adjusted under **Entity Params** and **Entity Properties**.

**Rain Entity Properties**

| Properties | Description |
| --- | --- |
| Amount | Sets overall amount of the rain entity's various effects |
| DiffuseDarkening | Sets the degree to which the rain darkens the surface diffuse |
| DisableOcclusion | Turns off checking whether an object is under cover and should be occluded from rain |
| Enabled | Toggles the rain effect |
| IgnoreVisareas | Continue to render rain when player is inside a vis area |
| PuddlesAmount | Sets the size and number of puddles that the rain creates |
| PuddlesMaskAmount | Sets the strength of the puddle mask to balance different puddle results |
| PuddlesRippleAmount | Sets the height and frequency of ripples in rain puddles |
| Radius | Sets the area on which rain falls |
| RainDropsAmount | Sets the number of rain drops |
| RainDropsLighting | Sets the brightness of the rain drops |
| RainDropsSpeed | Sets the rate at which rain falls |
| SplashesAmount | Sets the degree of splashing on a surface |

### Using Console Variables for Rain

The console variables below apply to the rain entity.

**Rain Entity Console Variables**

| Variable | Description |
| --- | --- |
| r_Rain | Enables rain rendering |
| r_RainAmount | Sets rain amount |
| r_RainDistMultiplier | Multiplier for the rain layer's distance from the camera |
| r_RainDropsEffect | Enables rain drops effect |
| r_RainIgnoreNearest | Disables the layer showing the reflection of objects in rainy or wet areas nearest objects |
| r_RainMaxViewDist | Sets the maximum distance at which rain is visible |
| r_RainMaxViewDist_Deferred | Sets maximum distance (in meters) at which the deferred rain reflection layer is visible |
| r_RainOccluderSizeThreshold | Blocks rain for objects bigger than this value |

### Using the Rain Sample

Combining the Rain, Clouds, and LightningArc gems, the Rain Sample shows off rain as an environmental special effect (FX) within a level. Its Lightning entity, supplied by the LightningArc gem, demonstrates how lightning FX can heighten a storm with flashes and the occasional bolt striking the ground, while the clouds are switched on to show how they populate the scene.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-rain.md)
