# Scale to Device: Uniform Scaling While Maintaining Relative Position

<a id="source-uniform-scaling-while-maintaining-relative-position"></a>

In this case, **Scale to Device** resizes both the health bar and the speed indicator to suit the screen resolution. Anchor settings hold their positions, so the health bar always stays in the right corner and the speed indicator always stays centered.

The background image is a texture with simple [settings](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-transform-scale.md#ui-editor-transform-scale-uniform).

The health bar element carries the settings below. Its anchor values pin it to the screen's upper right corner.

**Health bar element settings**

| Property | Values |
| --- | --- |
| Anchors | Left = 100%, Top = 0%, Right = 100%, Bottom = 0% |
| Pivot | X = 1.0, Y = 0.0 |
| Scale to device | Scale to fit (uniformly) |

The speed indicator element carries the settings below. Its anchor values keep it at the top center of the screen.

**Health bar element settings**

| Property | Values |
| --- | --- |
| Anchors | Left = 50%, Top = 0%, Right = 50%, Bottom = 0% |
| Pivot | X = 0.5, Y = 0.0 |
| Scale to device | Scale to fit (uniformly) |

The images that follow show the health bar and speed indicator scaling with screen resolution while holding their place on screen.

**Note**
The resolutions shown aren't drawn to scale.

Prerequisites: [owning section or bus context](examples.md).
