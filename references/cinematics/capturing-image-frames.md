# Capturing Image Frames

<a id="source-capturing-image-frames-comment-node-web-communicator-cloud-gem-authentication-and-aws-policies-cloth-component-"></a> <a id="source-overview"></a> <a id="source-capturing-image-frames"></a> <a id="source-capturing-image-frames-1"></a> <a id="source-capturing-image-frames-with-render-output"></a> <a id="source-capturing-image-frames-using-a-capture-track"></a> <a id="source-capturing-image-frames-with-console-variables"></a>

Image frames can be captured by way of render output, a capture track, or console variables.

**Topics**
+ [Capturing Image Frames with Render Output](capturing-image-frames.md)
+ [Capturing Image Frames using a Capture Track](capturing-image-frames.md)
+ [Capturing Image Frames with Console Variables](capturing-image-frames.md)

### Capturing Image Frames with Render Output

Image frames can be grabbed through the Track View's **Render Output** tool.

**To capture image frames using Render Output**

1. From Lumberyard Editor, open **Tools**, **Track View**.

1. Within the Track View, click **Tools**, **Render Output**.

1. In **Render Output**, fill in the input and out properties, then click **Add**. The capture then shows up under **Batch**.

1. Click **Start** to begin the capture.

**Note**
The aspect ratio for captured image frames may need adjusting.

**To change the aspect ratio for image frame captures**

1. From Lumberyard Editor, open **Edit**, **Editor Settings**, **Global Preferences**.

1. Within **Preferences**, click **Viewports**.

1. Beneath **General Viewport Settings**, alter the value of **Perspective View Aspect Ratio**. Its default value is `1.3333`.

### Capturing Image Frames using a Capture Track

Image frames can be captured as a sequence runs in game mode.

**To capture image frames using a capture track**

1. From Lumberyard Editor, open **Tools**, **Track View**.

1. Within the Track View, right-click the **Director** node and choose **Add Track**, **Capture**.

1. Double-click the new track to drop in a capture keyframe. The following key properties are available to set:
****
[[See the AWS documentation website for more details]]

1. Build a Script Canvas graph that plays the sequence the moment the game starts.

### Capturing Image Frames with Console Variables

Capture image frames using the console variables below. For more information, see [Using the Console Window](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md).

**Capture Image Frames Console Variables**

| Console Variable | Description |
| --- | --- |
| fixed_time_step | Drops the game speed so the sequence holds a steady frame rate throughout. A time step of `0.04`, for instance, pins gameplay to 25 fps. Default value: `0.0` |
| capture_frames | Switches frame capture on when its value is `1`. |
| capture_file_format | Picks the output format for the images. Valid values: `.jpg`, `.tga`, `.tif` |
| capture_file_prefix | Picks a file name prefix for captured frames. Default: `Frame` |
| capture_buffer | Picks which buffer type to capture. Valid values:  `0` = Color (RGB pixels) `1` = Color with Alpha (RGBA pixels where the alpha channel is set to 255 where geometry exists) |
