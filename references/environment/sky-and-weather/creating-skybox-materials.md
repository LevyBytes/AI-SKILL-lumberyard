# Creating Skybox Materials: Creating Skybox Materials

<a id="source-creating-skybox-materials"></a> <a id="source-creating-skybox-materials-1"></a>

A Lumberyard skybox has 5 faces. Faces 1 through 4 form the walls of the box, while face 5 forms the top. Lumberyard skyboxes have no bottom.

Three textures, each following a set naming convention, cover the box's faces:

1. `skybox_12.tif`

1. `skybox_34.tif`

1. `skybox_5.tf`

The suffix on each name tells you which faces of the box that texture maps onto.

Any image editor works for authoring a skybox texture. This example was built in Adobe Photoshop following these specs:
+ The source sky image is authored at 8192 x 1024.
+ The image carries 16 bits per channel to keep the sky's gradients smooth.
+ The image is split into four sections of 2048 x 1024 each (for illustration).

The numbers stand for each skybox face the texture maps onto. Faces 1 and 2 become `skybox_12.tif`, and faces 3 and 4 become `skybox_34.tif`.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sky-skyboxes-materials-creating.md)

A separate texture handles the top of the example sky. The numbers indicate which edge of the texture maps to which side, which matters for keeping texture seams under control. Name this 2048 x 2048 texture `skybox_5.tif`.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sky-skyboxes-materials-creating.md)

Merging faces 1 and 2 into one texture (`skybox_12.tif`) requires flipping face 2 horizontally. Merging faces 3 and 4 into one texture (`skybox_34.tif`) requires flipping face 4 horizontally. The result is two 2048 x 2048 textures.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sky-skyboxes-materials-creating.md)

**To prepare the skybox textures for Lumberyard**

1. Go to the folder holding your newly created textures.

1. Right-click each texture and pick **RC Open Image**.
**Note**
Should **RC Open Image** be missing, install RC Shell Commands through the Lumberyard Setup Assistant. See [Using Lumberyard Setup Assistant to Set Up Your Development Environment](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-launcher-intro.md) for more details.

1. In the texture dialog box, beneath **Preset**, pick **SkyboxHDR** from the drop-down list. Click **OK**. Doing so writes a text file (`imagename.exportsettings`) that Lumberyard reads to compile the texture properly.

1. If you're on source control, check in every image along with its `.exportsettings` files. Skip that and the scene won't render the same way for everyone working on the project.
