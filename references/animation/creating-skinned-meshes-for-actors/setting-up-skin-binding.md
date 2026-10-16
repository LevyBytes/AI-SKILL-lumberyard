# Creating Skinned Meshes for Actors: Setting up Skin Binding

<a id="source-setting-up-skin-binding"></a>

Keep these best practices in mind as you set up skin binding:
+ Clear the geometry history off your mesh before you skin the geometry to joints.
+ As you skin your mesh, cap your maximum influences per vertex at four. Through the `.fbx` pipeline, Lumberyard presently handles only four weight influences per vertex.
+ Skin bind your mesh at the origin facing the same forward direction as the root joint.
+ Verify the bind pose before you export your skinned mesh. If the mesh shifts after unbinding, for instance, you'll need to reskin it to avoid errors in Lumberyard.
+ Make sure your skinned mesh holds a single bind pose in your DCC before exporting to an `.fbx` file.
+ Leave static meshes out of your skinned meshes. Lumberyard can't render unskinned meshes parented to bones.

To reskin your mesh, follow the steps below:

**To reskin your mesh in Maya**

1. For **Menu Set**, choose **Rigging**.

1. Click **Skin**, **Unbind Skin**.

1. In the **Detach Skin Options** dialog box, for **History**, choose **Delete history**. Click **Detach** and then click **Close**.

1. Move or rotate your mesh to the appropriate position.

1. Click **Modify**, **Freeze Transformations**.

1. In the **Freeze Transformations Options** dialog box, select the **Translate**, **Rotate**, and **Scale** check boxes. Click **Freeze Transform** and then click **Close**.

1. Select your mesh.

1. Choose **Edit**, **Delete by Type**, **History**.

1. In the outliner, select the bones that you want skinned. Hold **Ctrl** and select the mesh that you want skinned.

1. Click **Skin**, **Bind Skin**.

1. In the **Bind Skin Options** dialog box, for **Bind to** choose **Selected joints**. For **Bind method**, choose your preferred bind method. For the **Skinning method**, choose **Dual quaternion** or **Linear**. Click **Bind Skin** and then click **Close**.
**Note**
You must export and save your deformer weights in order to import the weight maps after reskinning.

**To reskin your mesh in 3ds Max**

1. Select your mesh.

1. On the **Modify** tab, expand **Advanced Parameters**. Click **Save**.

1. Save the mesh envelope (skin).

1. On the **Modify** tab, select the skin. Right-click the skin and choose **Delete**.

1. On the **Utilities** tab, click **Reset XForm**.

1. Click **Reset Selected**.

1. Click **Collapse**.

1. Click **Collapse Selected**.

1. On the **Modify** tab, right-click **Editable Mesh**, and choose **Editable Poly**.

1. For **Modifier List**, choose **Skin**.

1. Under **Advanced Parameters**, click **Load** and choose the mesh envelope (skin) that you saved earlier.
**Note**
You must save your weights in order to load the weights after adding a new skin modifier.

1. In the **Load Envelopes** dialog box, click **Match by Name** to preserve the weights that you saved earlier. Close the dialog box.

Should you want to give a skinned mesh a root joint, work through the preceding steps to unbind and reskin your mesh.


Prerequisites: [owning Creating Skinned Meshes for Actors context](setting-up-the-world-coordinate-system-and-root-joint.md).
