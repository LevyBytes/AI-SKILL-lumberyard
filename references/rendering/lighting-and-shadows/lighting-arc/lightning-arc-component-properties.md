# Lighting Arc: Lighting Arc, Lightning Arc Component Properties, Arc Parameters, Lightning, Branch

<a id="source-lighting-arc"></a> <a id="source-lighting-arc-1"></a> <a id="source-lightning-arc-component-properties"></a> <a id="source-arc-parameters"></a> <a id="source-lightning"></a> <a id="source-branch"></a>

****

| --- |
| This feature is in [preview] release and is subject to change. |

Short arcs (sometimes called sparks) can be drawn between an emitter and a list of target entities using the **Lightning Arc** component. As each arc fires, it leaps from the center of the entity that carries the **Lightning Arc** component to the center of a target entity.

Before the **Lightning Arc** component will work, the Lightning Arc gem has to be enabled. See [Lightning Arc Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-lightning-arc.md) for details.

**Example**
Here, the **Lightning Arc** component sits on the entity in the middle, and the arc leaps at random among three targets. The example relies on the Lightning Arc gem's default lightning material together with the `Tesla_core` arc preset. See [Customizing a Lightning Arc Preset](../customizing-a-lightning-arc-preset/overview.md) for details.

Illustration: Add the Lightning Arc component to your entity to create lightning arcs that jump between entities. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-lightning-arc.md)).

**Topics**
+ [Lightning Arc Component Properties](lightning-arc-component-properties.md)
+ [EBus Request Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-lightning-arc.md#component-lightning-arc-ebus-request)
+ [EBus Notification Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-lightning-arc.md#lightning-arc-component-notification-bus-interface)

### Lightning Arc Component Properties

These are the properties exposed by the **Lightning Arc** component:

**Enabled**
Controls whether the **Lightning Arc** component fires arcs.

**Targets**
The set of targets that the **Lightning Arc** component fires arcs toward.

**Material**
The material used for the lightning arc. No particular material type is required here, though pairing the [Illum shader](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-illum.md) with a texture that has opacity is the recommended approach.
The default files live in this directory: `Gems\LightningArc\Assets\materials\effects`
Default value: None

**Arc Preset Name**
The name of the active arc preset; the preset is defined within the `lightningarceffects.xml` file. Editing any arc parameter in that file switches this field to `<Custom>`.
You can locate the available arc preset names in this directory: `Gems\LightningArc\Assets\libs\lightningarc\lightningarceffects.xml `

**Refresh Presets**
After editing the `lightningarceffects.xml` file, click **Refresh Presets** to pull in the latest arc preset names.

### Arc Parameters

These are the lightning options on the **Lightning Arc** component:

**Contents**
+ [Lightning](../lightning/component-properties.md)
+ [Branch](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-lightning-arc.md#component-lightning-arc-branch-)
+ [Strike](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-lightning-arc.md#component-lightning-arc-strike-)
+ [Beam](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-lightning-arc.md#component-lightning-arc-beam-)

#### Lightning

**Deviation**
How much deviation the arcs receive. Lower the value to give the arc a smoother look.

**Fuzziness**
How much noise the arcs receive.

**Velocity**
How quickly an arc rises after being fired.

#### Branch

These are the branch options on the **Lightning Arc** component:

**Max Level**
The most branches an arc can produce. See [SetBranchMaxLevel](get-lightning-velocity.md) for details.

**Probability**
How probable it is that a child branch grows out of an arc. See [SetBranchProbability](get-lightning-velocity.md) for details.
