# Scale to Device: Scale to Device, Scale to Device Examples, Uniform Scaling, Scale to Fit Y

<a id="source-scale-to-device"></a> <a id="source-scale-to-device-1"></a> <a id="source-scale-to-device-examples"></a> <a id="source-uniform-scaling"></a> <a id="source-scale-to-fit-y"></a>

The **Scale to Device** property assists in building game UIs that render across many screen resolutions. You can preview your canvas at assorted resolutions inside the UI Editor's **Preview Mode**.

To get a device scale, the engine takes the authored-canvas-to-runtime-canvas size ratio and then adjusts it per whichever **Scale to Device** setting you picked. Choosing any **Scale to Device** setting besides **None** multiplies this device scale by the **Transform2D** component's **Scale** property to arrive at the element's final local scale.

These **Scale to Device** settings are on offer:

| Property | Description |
| --- | --- |
| None | Does not scale with the device resolution. |
| Scale to fit (uniformly) | Scales to fit while maintaining the aspect ratio. The final device scale for both X and Y is the minimum of the width and height ratios between the authored canvas size to the viewport size. |
| Scale to fill (uniformly) | Scales to fill while maintaining the aspect ratio. The final device scale for both X and Y is the maximum of the width and height ratios between the authored canvas size to the viewport size. |
| Scale to fit X (uniformly) | Scales to fit horizontally while maintaining the aspect ratio. The final device scale for both X and Y is the ratio between the authored canvas width to the viewport width. |
| Scale to fit Y (uniformly) | Scales to fit vertically while maintaining the aspect ratio. The final device scale for both X and Y is the ratio between the authored canvas height to the viewport height. |
| Stretch to fill (non-uniformly) | Stretches to fill horizontally and vertically without maintaining the aspect ratio. The final device scale is the ratio between the authored canvas size to the viewport size. |
| Stretch to fit X (non-uniformly) | Stretches to fit horizontally, but doesn't stretch vertically. The final device scale for X is the ratio between the authored canvas width to the viewport width. Y doesn't scale with the device resolution. |
| Stretch to fit Y (non-uniformly) | Stretches to fit vertically, but doesn't stretch horizontally. The final device scale for Y is the ratio between the authored canvas height to the viewport height. X doesn't scale with the device resolution. |

Bear these points in mind when using the **Scale to Device** setting:
+ Scaling happens about the element's pivot.
+ Scaling an element leaves the value of its offsets from its anchors untouched.
+ An element's final scale folds in any scale handed down from its parents. Apply **Scale to Device** to a UI element whose children you also want scaling with the device resolution.
+ Setting **Scale to Device** on both a UI element and one of its descendants double-scales that descendant.
+ Steer clear of setting **Scale to Device** on a UI element whose anchors aren't together, since it can misbehave. That happens because, with the anchors already controlling element size against the parent, the **Scale to Device** factor piles on afterward.
**Example**

Set the anchors to these values and the element's size will match the viewport's size:
  + Left = 0%
  + Top = 0%
  + Right = 100%
  + Bottom = 100%

But add a scale on top of those anchor values and the element stops matching the viewport.

### Scale to Device Examples

Each example below illustrates a different **Scale to Device** setting.

Across every example, the background image fills the whole screen with these settings:
+ Anchors (apart): Left = 0%, Top = 0%, Right = 100%, Bottom = 100%
+ Image type: Tiled
+ Scale to Device: None

### Uniform Scaling

In this uniform scaling case, the UI parent element holds a fixed aspect ratio and sits centered and fitted to whatever screen displays it.

The background image is a texture with simple [settings](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-transform-scale.md#ui-editor-transform-scale-uniform).

Every element making up the UI lives inside one parent element, which carries these settings.

**Parent UI element settings**

| Property | Values |
| --- | --- |
| Anchor | Left = 50%, Top = 50%, Right = 50%, Bottom = 50% |
| Pivot | Default settings: X = 0.5, Y = 0.5 |
| Width and Height | Matches the authored canvas size (for example, 1280x720) |
| Scale to device | Scale to fit (uniformly) |

### Scale to Fit Y

In this uniform scale-to-fit-Y case, the layout column and its buttons scale uniformly so they fit vertically on screen whatever the resolution.

The background image is a texture with simple [settings](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-transform-scale.md#ui-editor-transform-scale-uniform).

The elements forming the buttons sit inside a layout column element. That layout column holds the UI buttons and carries these settings.

**Layout Column element settings for uniform scaling to fit Y**

| Property | Values |
| --- | --- |
| Anchors | Left = 50%, Top = 50%, Right = 50%, Bottom = 50% |
| Pivot | Default settings: X = 0.5, Y = 0.5 |
| Scale to device | Scale to fit Y (uniformly) |
