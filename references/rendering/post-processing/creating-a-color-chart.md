# Creating a Color Chart: Creating a Color Chart

<a id="source-creating-a-color-chart"></a> <a id="source-creating-a-color-chart-1"></a>

Building a color chart lets you apply color grading across your project. A color chart relies on a reference image, which might be a frame from your game or any image that holds a broad spread of colors. From there you adjust that image — tweaking hue, saturation, brightness, and the like.

Once you point the **[Set Color Chart](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-color-chart-node.md)** node at your color chart file, Lumberyard reads the image along with its color chart and pushes the resulting color shifts onto your level. As one example, a color chart with negative saturation can give your game a dark, muted look.

**To create a color chart**

1. Duplicate the color chart file `default_cch.tiff`. It lives in the `lumberyard_version\dev\Engine\EngineAssets\Textures` directory.
**Note**
This exact file is required so that the Resource Compiler can recognize the color chart and use it when processing the color charts you build.

Here is a sample color chart image:
Illustration: Color chart example for Lumberyard. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-a-color-chart-for-lumberyard.md)).

1. Pick a reference image that covers a broad range of colors and has not yet been color corrected, then do the following:
**Note**
A high-resolution or large reference image isn't necessary.
Any image works as a reference, including a screenshot pulled from your game.

1. Copy the color chart image and paste it onto the reference image.

1. Flatten every layer in the image.

1. Save the file as `filename_cch.tif`, for instance `default_startergame_cch.tif`.
**Note**
The `_cch` suffix on the image file name is optional.
**Example default color chart image**

The image below comes from the [Starter Game Sample](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-level-starter-game.md) and carries the color chart in its lower-right corner.
Illustration: Color chart example reference for the Set Color Chart node in Script Canvas. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-a-color-chart-for-lumberyard.md)).

1. Duplicate the image, then proceed as follows:

1. Apply whatever color correction you're after to the image. Keep the corrections moderate, since extreme shifts can cause colors to overlap once the scene is processed.

1. Save the file as `filename_cch.tif`, for instance `saturation_cch.tif`.
**Example modified color chart image**

The image below has its saturation reduced.
Illustration: Color chart example reference with color correction applied for the Set Color Chart node in Script Canvas. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-a-color-chart-for-lumberyard.md)).

1. Move all three files (`default_cch.tiff` plus your color charts) into your game project directory, for instance `lumberyard_version\dev\StarterGame\textures\defaults\`.
**Note**
That directory is where you point the file path for the color chart file inside the **Set Color Chart** node. For details, see [Finding the Texture Name](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/finding-texture-by-names.md).

1. So that Lumberyard Editor treats your images as color charts, compile them in one of these ways:
   + In Lumberyard Editor, open the **Asset Browser**, browse to the color chart file, and double-click it.
   + With the RC Shell Commands plugin installed, right-click the image and pick **RC Compile Image**.
Illustration: Use the Resource Compiler to open the color chart image. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-a-color-chart-for-lumberyard.md)).
**Note**
That plugin can be installed from Lumberyard Setup Assistant. For details, see [Using Lumberyard Setup Assistant to Set Up Your Development Environment](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-launcher-intro.md).

1. In the Resource Compiler, confirm that **ColorChart** is selected, click **Generate Output**, and then click **OK**.
Illustration: Example color chart processed by the Asset Processor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-a-color-chart-for-lumberyard.md)).
**Note**
Clearing the **Tiled** option lets you preview the image properly; that option has no effect on your color chart.
For more detail on **ColorChart** settings, click **Show preset info**. These settings live in the `rc.ini` file, found in the `lumberyard_version\dev\Bin64vc141\rc\` directory.
For details, see [Using the Resource Compiler Image Tool](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-images-using-resourcecompiler-image-tool.md).

1. Run steps 5 and 6 again for each of your color chart images.

1. Inside the **Script Canvas** editor, build a script. In each **[Set Color Chart](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-color-chart-node.md)** node, supply the path to a color chart file you made along with the **Fade Time**.
**Example Set Color Chart Script**

Here is what the example script does:

1. As the graph begins, the **Set Color Chart** node loads a default color chart from the `default_startergame_cch.tif` file.

1. The **Delay** node holds for three seconds.

1. Over the following five seconds, the **Set Color Chart** node fades the screen toward the color chart held in the `saturation_cch.tif` file.
Illustration: Example Set Color Chart node with the default color chart image specified and the new color chart. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-a-color-chart-for-lumberyard.md)).

1. Attach the **[Script Canvas](../../scripting/script-canvas/script-canvas.md)** component to an entity and assign the script. For details, see [Working with Components](../../components/working-with-components.md).

1. To try your script in game mode, press **Ctrl+G**.
**Example**

The example below shows the script in action.
Illustration: Use the Set Color Chart node and set a color chart to modify the color grading in your game project. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-a-color-chart-for-lumberyard.md)).

1. To leave game mode, press **Esc**.
