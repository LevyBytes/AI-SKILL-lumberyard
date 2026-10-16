# Illuminance and Auto Exposure Key: Illuminance and Auto Exposure Key

<a id="source-illuminance-and-auto-exposure-key"></a> <a id="source-illuminance-and-auto-exposure-key-1"></a>

Illuminance — also termed luminous flux density — is the total visible light reaching a point on a surface, gathered from every direction above that surface over a given span of time. Keeping illuminance values correct lets your level's environment lighting track real-world figures closely. Beyond just producing sound light-to-dark ratios, faithful illuminance values keep tone-mapping and eye adaptation working at their best.

The table below gives real-world illuminance figures stated in luminous flux (lux). Lux, the unit of illuminance and luminous emittance, gauges lux per unit area and amounts to one lumen per square meter.

**Illuminance Values**

| Real-world illuminance | Lux Value | Uniformity Ratio | Artistic Interpretation |
| --- | --- | --- | --- |
| Full moon | 0.25 | 0.00005 | - |
| Living room | 50 | 0.01 | - |
| Clear sunrise | 400 | 0.08 | - |
| Office | 500 | 0.1 | - |
| TV studio | 1,000 | 0.2 | - |
| Overcast day | 15,000 | 3.0 | ~ 1.5 |
| Indirect sunlight (in shadow) | 20,000 | 4.0 | ~ 2.0 |
| Direct sunlight | 100,000 | 20.0 | ~ 10.0 |

How much light exposure a scene gets, and whether the tone-mapped image ends up bright or dark, is controlled by the **Auto Exposure Key** setting. Because it's derived automatically from the scene's average illuminance, sticking to standard real-world illuminance levels matters. Other settings that touch a scene's tone mapping are covered in [HDR Settings](../hdr-settings.md).

Operating in exposure value (EV) units, Lumberyard's auto-exposure mode is switched on through the **r_HDREyeAdaptationMode** console variable.

To reach the illuminance you're after in an environment level, the settings below come into play. For more, see [Setting Daytime Atmospheric Effects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sky-day-atmosphere.md).
+ Sun color
+ Sun color multiplier
+ Sun intensity
+ Sun intensity multiplier
