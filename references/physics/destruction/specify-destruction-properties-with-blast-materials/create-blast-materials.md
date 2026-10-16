# Specify destruction properties with Blast materials

<a id="source-specify-destruction-properties-with-blast-materials"></a> <a id="source-specify-destruction-properties-with-blast-materials-1"></a> <a id="source-create-blast-materials"></a> <a id="source-nvidia-blast-configuration"></a>

****

| --- |
| This feature is an [experimental] release and is subject to change.  |

Bonds are what hold the chunks of a blast asset together. A blast material spells out which kinds of forces can harm those bonds, the least amount of force capable of harming them, and how much damage a bond can take before it gives way.

**Important**
When it comes to making believable destructible entities, blast materials are essential. Even passive forces such as gravity can build up damage on a blast asset over time, setting off destruction when no obvious outside force or collider has touched the asset.
Big destructible assets like buildings have large chunks that need stronger bonds and higher damage thresholds to keep destruction from triggering early.

**Contents**
+ [Create Blast materials](create-blast-materials.md)
+ [NVIDIA Blast configuration](create-blast-materials.md)
+ [Blast material properties](blast-material-properties.md)

### Create Blast materials

A blast material library is where blast materials are kept. You set the project's blast material library in the **Blast Configuration** editor. To assign a blast material, use the **Blast Family** component of the entity.

**To create a blast material**

1. Off the **Tools** menu, pick **Asset Editor**.

1. Within **Asset Editor**, pick **New** from the **File** menu, then choose **Blast Material**. A new **Blast Material** shows up in **Asset Editor**.

1. Set the **Material name** property. You'll later reference this identifier to attach the material to a given **Blast Family** component.

1. Configure the blast material's properties. For details, consult [Blast material properties](blast-material-properties.md) below.

1. Make more Blast materials by picking the **+** button at the top right of the Blast material list.

1. Save the Blast material library. Within **Asset Editor**, pick **Save as** from the **File** menu.

1. In the **Save as...** window, browse to a suitable directory in your project, name the blast material library, then pick **Save**.

### NVIDIA Blast configuration

You set the project's blast material library inside **Blast Configuration**.

**To use Blast Configuration**

1. Off the **Tools** menu, pick **Blast Configuration**.

1. Set the **Blast material library** for your project. Pick the **Folder** button beside **Blast material library** and choose the blast material library you made.

1. Set the **Stress solver iterations** property. Impact forces are what generate stress damage. This property fixes how many iterations the stress solver runs per tick for each **Blast Family** component. Allowed values run from **0** to **50000**.

From here on you can assign blast materials out of the blast material library to **Blast Family** components.
