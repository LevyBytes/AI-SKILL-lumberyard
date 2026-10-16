# Setting Up a Simulated Object: Setting Up a Simulated Object

<a id="source-setting-up-a-simulated-object"></a> <a id="source-setting-up-a-simulated-object-1"></a>

The procedure below adds movement to a tassel that hangs from the character.

**To set up a simulated object**

1. In the **Animation Editor**, choose **Layouts** and choose **SimulatedObjects**.

1. In the **Skeleton Outliner**, select the bones to add to a simulated object. Narrow the results by typing into the search bar or applying a filter.

1. With the bones selected, right-click and choose **Simulated Object**, **Add selected joints**, **&lt;New simulated object&gt;**.
**Example**

Here the `L_tassle_01_JNT` bone together with its children is selected.
Illustration: Select bones to create a simulated object in the Animation Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-up-a-simulated-object.md)).

1. When the dialog box appears, type a name for the simulated object and click **OK**.
**Example**
Illustration: Name your simulated object. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-up-a-simulated-object.md)).

Your new simulated object shows up in the **Simulated Object** panel.
Illustration: New simulated objects appear in the Simulated Object panel. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-up-a-simulated-object.md)).

1. In the **Simulated Objects** panel, select an object or joint. Whatever properties you can tweak then show up in the **Simulated Object Inspector** panel.
**Note**
Previewing the simulation becomes possible once you've made an anim graph. Leave the defaults as they are for now.
**Example**

The chain's first joint (`L_tassle_01_JNT`) is set to **Pinned**. A pinned joint tracks the original joint. When several joints exist, pin any you don't want behaving as part of the simulated object. The root joint stays pinned at all times.
Illustration: Review the properties for the simulated object and specify whether to pin them. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-up-a-simulated-object.md)).

1. In the render window, view the collider radius of each joint in the simulated object. To see every collider, select the simulated object; to see just one, select a single joint.
**Tip**
In the render window, click the [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-up-a-simulated-object.md) icon to toggle the collider.
The **Collision radius** sets how far the simulated object joint stays clear of a collider defined within the simulated object. At a value of `0`, the joint sits right on the collider's surface.
Once the next section is done, you can tune the **Collider radius** until the result looks how you want.
**Example**
Illustration: View how the collider radius of each joint and how it moves with the animation of the actor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-up-a-simulated-object.md)).

1. To save your actor, click the save icon in the **Actor Manager**.
**Example**
Illustration: Save your actor in the Actor Manager. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-up-a-simulated-object.md)).
