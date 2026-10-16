# Lumberyard Performance Tuning Guidelines for Mobile Devices: Cascade Shadow Map Guidelines, Material Guidelines, Engineering Guidelines

<a id="source-cascade-shadow-map-guidelines"></a> <a id="source-material-guidelines"></a> <a id="source-engineering-guidelines"></a>

Console variables in Lumberyard control how cascade shadow maps are generated and how the shadow pass is optimized. These variables can apply engine-wide or be scoped to a single level. Edit the `level.cfg` file to scope the variables to one level. For details, see [Using the Console Window](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md).
+ `e_ShadowsCascadesDebug` – Turns on the cascade shadow map debug view. Each world cascade draws in a distinct color, giving you visual feedback on the area a given cascade shadow map covers.

**Example**
Below, a global shadow map (GSM) has the `e_ShadowsCascadesDebug` console variable set to **1**.

Illustration: Example of a global shadow map (GSM) with the e_ShadowsCascadesDebug console variable set to 1. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-performance-guidelines.md)).

The console variables below set the size of the shadow cascades and how they are generated:
+ `e_GsmLodsNum` – Sets how many shadow cascades are used. Defaults to `5`.
+ `e_GsmRange` – Sets the size, in square world units, of the first shadow cascade. The default of `3` spans three square world units. In the earlier example, that first cascade is drawn red.
+ `e_GsmRangeStep` – Sets the multiplier used to derive the size of each following shadow cascade. Defaults to `3`.

So if `e_GsmRange` is **3**, the first shadow cascade spans three square world units. Lumberyard sizes the next cascade by multiplying the first cascade by the `e_GsmRangeStep` value. With `e_GsmRangeStep` at its default of `3`, the next cascade spans nine square world units. The one after that spans 27 square world units, continuing in the same pattern.

As you tune these console variables, weigh shrinking the size and count of cascade shadow maps against preserving your game's visual quality. Setting `e_shadows` to **0** disables shadows entirely, which can be a necessity on low-end hardware.

The images below show how the global shadow map (GSM) console variables shift the cascade size and the distance they cover.

****

|
|
| **Example images for GSM impact on shadow cascade size and coverage distance** |
| --- |
| Set the e_GsmRange console variable to 1 to reduce the size of the shadow cascade. Set the e_GsmRangeStep console variable to 1.5 to reduce the area that each consecutive cascade covers. Set the e_GsmNodLods console variable to 3 to reduce the number of shadow cascades that Lumberyard uses. |
| Illustration: Set the e_GsmRange console variable to 1 to reduce the size of the shadow cascade. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-performance-guidelines.md)). Illustration: Set the e_GsmRangeStep console variable to 1.5 to reduce the area that each consecutive cascade covers. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-performance-guidelines.md)). Illustration: Set the e_GsmNodLods console variable to 3 to reduce the number of shadow cascades that Lumberyard uses. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-performance-guidelines.md)). |

### Material Guidelines

Keep these points in mind as you build materials for a mobile game:
+ Cutting the number of separate objects and materials sharply lowers draw calls.
+ Reach for texture atlases to trim how many materials or submaterials you need, drop draw calls, and lift performance.
+ Bring texture size down to 1024 x 1024 or smaller.

### Engineering Guidelines

To let you switch features on or off according to a mobile device's performance profile, Lumberyard supplies four tiers of configuration files. They live in the `lumberyard_version/dev/Engine/Config/spec` directory:
+ `ios_low.cfg`
+ `ios_medium.cfg`
+ `ios_high.cfg`
+ `ios_veryhigh.cfg`
+ `android_low.cfg`
+ `android_medium.cfg`
+ `android_high.cfg`
+ `android_veryhigh.cfg`

Every one of these files holds a group of console variables you can use to switch engine features on or off.

Alternatively, the **Graphics Settings** window in Lumberyard Editor lets you edit these configuration files.

**To edit configuration files in Lumberyard Editor**

1. From Lumberyard Editor, choose **Edit**, **Editor Settings**, **Graphics Settings**.

1. In the **Graphics Settings** window, do the following:

1. For **Platform**, pick your device, for example **iOS**.

1. For the configuration file you want, set the values of the various console variables. Picking **iOS**, say, surfaces the console variables and values for each configuration file (`ios_low.cfg`, `ios_medium.cfg`, `ios_high.cfg`, and `ios_veryhigh.cfg`).

As you change a configuration file's console variables, the renderer previews onscreen how the level might appear on a mobile device.
Illustration: Example of the Graphics Settings window in Lumberyard Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-performance-guidelines.md)).


Prerequisites: [owning Lumberyard Performance Tuning Guidelines for Mobile Devices context](art-guidelines.md).
