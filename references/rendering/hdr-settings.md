# HDR Settings: HDR Settings

<a id="source-hdr-settings"></a> <a id="source-hdr-settings-1"></a>

[Illuminance and Auto Exposure Key](lighting-and-shadows/illuminance-and-auto-exposure-key.md) covers how the auto exposure key setting governs scene exposure and decides whether the tone-mapped image reads as bright or dark. The tone mapping of a scene is shaped by several more settings too, grouped together under the name HDR (high dynamic range) inside the **Time of Day Editor**.

The film curve parameters in the **Time of Day Editor** map onto equivalent parameters from real camera film. A film curve breaks into three regions, each with its own contrast transfer behavior:
+ The lower stretch of a film curve, tied to comparatively low exposures, is called the toe and answers to an image's low-density areas. Where an image is exposed so that regions land in the toe, almost no contrast carries through to the image.
+ The upper stretch of a film curve, tied to comparatively high exposures, is called the shoulder and answers to an image's high-density areas. Where an image is exposed so that regions land in the shoulder, almost no contrast carries through to the image.
+ The middle stretch of a film curve holds the most contrast, arising across the band of exposures that sits between the toe and the shoulder, and is called the midtones region. A relatively straight, steep slope sets this part apart from the toe and shoulder. Position your image so its important areas fall here for the greatest contrast.

**To set HDR settings parameters**

1. From Lumberyard Editor, follow **Tools**, **Other**, **Time Of Day**.

1. Pick **HDR Settings**, and under **HDR**, tune the values of the settings below.

   | Setting | Description |
   | --- | --- |
   | **Film curve shoulder scale** | Slope at the top of the HDR curve, which shapes bright values. |
   | **Film curve midtones scale** | How linear the middle of the HDR curve is, which shapes gray values. |
   | **Film curve toe scale** | Slope at the bottom of the curve, which shapes dark values. |
   | **Film curve whitepoint** | The value the tone-mapped image treats as pure or reference white. |
   | **Saturation** | Color saturation applied before tone mapping. |
   | **Color balance** | The scene's overall color. |
   | **Auto Exposure Key** | Overall scene brightness for eye adaptation, which shifts exposure the way human eyes adjust between bright and dark surroundings. Lower values suit dark scenes and higher values bright ones; the default is `0.18`. |
   | **Auto Exposure Min** | The darkest exposure eye adaptation may use. |
   | **Auto Exposure Max** | The brightest exposure eye adaptation may use. |
   | **Bloom amount** | How much bloom glowing or lit objects produce. |

1. Shut the **Time of Day** editor.
