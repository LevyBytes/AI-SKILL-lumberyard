# Applying Skybox Materials to a Skybox: Applying Skybox Materials to a Skybox

<a id="source-applying-skybox-materials-to-a-skybox"></a> <a id="source-applying-skybox-materials-to-a-skybox-1"></a>

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

Follow these steps to put a skybox material onto a skybox.

**To apply a skybox material to a skybox**

1. From Lumberyard Editor, open **Tools**, **Material Editor**.

1. Within the **Material Editor**, pick an existing skybox material from the tree pane or make a new one.

1. Beneath **Material Settings**, pick **Sky** from the **Shader** drop-down list.

1. Beneath **Texture Maps**, for the **Diffuse** texture, pick one of the three skybox textures you made.

1. From Lumberyard Editor, open **Tools**, **Rollup Bar**.

1. In the **Rollup Bar**, on the **Terrain** tab, click **Environment**.

1. Beneath **SkyBox**, click the browse (**..**) button to select a fresh material for the **Material** parameter.
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sky-skyboxes-materials-applying.md)

1. In the **Material Editor**, pick a material that relies on the **Sky** shader.

1. Head back to the **SkyBox** settings within the **Rollup Bar** and click the assign (**<**) button to push the chosen material onto the skybox.

1. (Optional) Set up the parameters below:
   + **Material low spec** – Pick the skybox material shown at low resolution.
   + **Angle** – Give the angle by which to rotate the skybox.
   + **Stretching** – Give how much to stretch the skybox texture so the horizon line shrinks.

1. Close the **Material Editor**.
