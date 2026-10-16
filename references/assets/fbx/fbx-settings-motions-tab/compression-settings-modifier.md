# FBX Settings Motions tab: Compression Settings modifier, Coordinate system change modifier, Motion range modifier, Scale motion modifier

<a id="source-compression-settings-modifier"></a> <a id="source-coordinate-system-change-modifier"></a> <a id="source-motion-range-modifier"></a> <a id="source-scale-motion-modifier"></a>

![The FBX Settings Motions tab Compression settings modifier.]

Shrink asset size by compressing the animation. The **Compression settings** modifier defines per-transform-type tolerances for keyframe values. Whenever a keyframe's value differs from the one before it by less than the tolerance you set here, that keyframe is dropped.

****Max translation error tolerance****
Set the largest allowed error tolerance for translation. Permitted values run from **0** up to **0.1**.

****Max rotation error tolerance****
Set the largest allowed error tolerance for rotation. Permitted values run from **0** up to **0.001**.

****Max scale error tolerance****
Set the largest allowed error tolerance for scale. Permitted values run from **0** up to **0.01**.

### Coordinate system change modifier

![The FBX Settings Motions tab Coordinate system change modifier.]

Alter the motion's coordinate system. Different third-party content tools and game engines adopt different coordinate systems, and content applications often spin the forward axis around. Setting the **Facing direction** property turns the motion 180 degrees about its up axis to reconcile that mismatch. The rotation takes effect during processing while the `.fbx` file itself stays untouched.

### Motion range modifier

![The FBX Settings Motions tab Motion range modifier.]

Define which span of the animation gets exported from the `.fbx` file.

****Start frame****
Set the first keyframe of the animation to export.

****End frame****
Set the last keyframe of the animation to export.

### Scale motion modifier

![The FBX Settings Motions tab Scale motion modifier.]

The **Scale factor** modifier applies a uniform scale to the **Motion**. It comes in handy when your assets originate in a tool whose base unit of measurement differs from Lumberyard's.


Prerequisites: [owning FBX Settings Motions tab context](motions-tab-properties.md).
