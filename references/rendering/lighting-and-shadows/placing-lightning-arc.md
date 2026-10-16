# Placing Lightning Arc: Placing Lightning Arc

<a id="source-placing-lightning-arc"></a> <a id="source-placing-lightning-arc-1"></a>

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

Dropping a lightning arc entity into a level requires you to give it at least one target. Arcs then leap between that entity and every linked target. In Lumberyard Editor the arc only shows up once you switch on **AI/Physics** or step into game mode (**Ctrl + G**).

**To place a lightning arc**

1. On the **Rollup Bar**'s **Object** tab, choose **Entity**.

1. Within **Browser**, open **Environment** and drag **LightningArc** into your scene.

1. Confirm that **Active** is checked under **Entity Properties**.

1. From the bottom toolbar, choose **AI/Physics**. Doing so reveals the lightning arc inside Lumberyard Editor once the targets are placed and linked.
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-lightning-arc-placing.md)

1. For each target you want, go to the **Objects** tab of the **Rollup Bar** and choose **AI**. Then, under **Object Type**, choose **Tagpoint**.

1. Drag your cursor into the scene and click wherever you want the lightning to arc to set the tag point.

1. Pick your lightning arc entity in the scene to link the tag point to it.

1. To reach **Entity Links**, scroll down or fold up the other **Rollup Bar** headings as needed. Choose **Pick Target**, then select the tag point you placed. When it shows up in the **Link Name** list, double-click that link name and rename it to **Target**.

1. To give the arc a material, click inside the **Mtl** text box beneath **Entity**. That opens the **Material Editor**.

1. Open `materials\effects`, right-click whichever lightning effect you want, and choose **Assign to Selected Objects**. Then close the **Material Editor**.
