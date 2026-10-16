# Material ID Mapping in Autodesk 3ds Max: Material ID Mapping in Autodesk 3ds Max

<a id="source-material-id-mapping-in-autodesk-3ds-max"></a> <a id="source-material-id-mapping-in-autodesk-3ds-max-1"></a>

Distinct materials can be assigned to distinct faces of a mesh (a `.cgf` file). While working inside Autodesk 3ds Max, confirm that your submaterial count is high enough to span every material ID applied to the mesh's faces; if it isn't, those material IDs won't export to Lumberyard properly.

What follows walks through an example built on a multimaterial cube.

**To map multi-material IDs in 3ds Max**

1. Launch 3ds Max, then build and position a cube in the viewport.
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-3dsmax-material-id-mapping.md)

1. With the cube right-clicked, choose **Convert To**, **Convert to Editable Mesh**. Distinct material IDs can now be applied to its faces.
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-3dsmax-material-id-mapping.md)

1. Using the 3ds Max top menu, pick **Rendering**, **Material Editor**, **Compact Material Editor**.

1. From that same top menu, select **Rendering**, **Material/Map Browser.**
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-3dsmax-material-id-mapping.md)

1. Within **Material/Map Browser**, beneath **Materials**, open **Standard**, then double-click **Multi/Sub-Object**. Back in the 3ds Max **Material Editor**, under **Multi/Sub-Object Basic Parameters**, find the material ID list awaiting entries. Click **None** in the **Sub-Material** column to choose the first row, and pick **Standard** from the **Standard** material rollout.
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-3dsmax-material-id-mapping.md)

1. Within the 3Ds Max **Material Editor**, under **Shader Basic Parameters**, pick **Crytek Shader**.

1. Beneath **Maps**, beside **Diffuse Color**, choose **None**.

1. In **Material/Map Browser**, under **Maps**, double-click **Bitmap**, then double-click to pick the image file you want. The chosen file then shows up in the 3DS Max **Material Editor** against the **Diffuse Color** parameter.
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-3dsmax-material-id-mapping.md)

1. Still within **Material Editor**, select **Navigation**, **Go to Parent**, repeating it until you are back at the material ID list.

1. Build a second subshader by running steps 5 through 9 again on the list's second row. Choose **Set Number**, then type `2` into the **Number of Materials** pop-up. Only two submaterials now remain in the list.

1. Inside **Material Editor**, under **Name**, type a name.
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-3dsmax-material-id-mapping.md)

1. With the viewport object selected, go to **Material Editor** and pick **Material**, **Assign to Selection**.

1. Select the hammer icon. Under **Utilities**, pick **Lumberyard Export**, select the object, then choose **Add Selected** so the object lands in the **Geometry Export** list.

1. On the right-side 3ds Max panel, under **Modifier List**, choose **Editable Mesh**, **Polygon**.

1. Pick the top face in the viewport. Then, under **Surface Properties**, choose **Set ID** and enter the value 2. That makes the top face draw from the second material in the finished group.

1. Choose the remaining faces and give their **Set ID** values a value of 1. The resulting face colors should look like the next image.
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-3dsmax-material-id-mapping.md)

1. Choose **Export Nodes** to produce a `.cgf` file.
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-3dsmax-material-id-mapping.md)

1. Choose **Create Material** to launch the Lumberyard **Material Editor** along with a file dialog box.

1. Browse to the folder holding your `.cgf` files, then type the same file name you used back in 3ds Max. Doing this lets the `.cgf` file locate its matching `.mtl` file on its own once it loads in the Lumberyard **Material Editor**.
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-3dsmax-material-id-mapping.md)

1. Within Lumberyard Editor, make a level and open the `.cgf`. Its faces should now carry the correct materials.
