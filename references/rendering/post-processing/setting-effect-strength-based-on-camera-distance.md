# Setting Effect Strength Based on Camera Distance: Setting Effect Strength Based on Camera Distance, Script Canvas Editor, Lua

<a id="source-setting-effect-strength-based-on-camera-distance"></a> <a id="source-setting-effect-strength-based-on-camera-distance-1"></a> <a id="source-script-canvas-editor"></a> <a id="source-lua"></a>

Tying an effect's strength to how far the camera sits from the entity is handled through the **fadeDistance** attribute.

Here is what an opening XML tag carrying the **fadeDistance** attribute looks like:

```
<PostEffectGroup priority="1" fadeDistance="20">
```

**fadeDistance** – Governs how strongly the effects come through depending on how far away the camera is from the entity.
+ The effects are overridden completely whenever the camera sits exactly where the entity is.
+ A camera closer to the entity than the fade distance receives a blended result.
+ Once the camera reaches or passes the fade distance, the effects fall back to the lower-priority values.

### Script Canvas Editor

Applying this effect group at the chosen position every frame requires a script. The **[Apply Effect Group At Position](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/apply-effect-group-at-position-node.md)** node covers the details.

**Example**
In this script, the entity's position is fed through **Get World Translation** into the **Apply Effect Group At Position** node, which then drives the effect group onto that location.

(Figure: Use the Apply Effect Group At Position node in the Script Canvas editor.)

### Lua

From Lua, switch an effect group on by first setting the position where it should apply, using this function:

```
local pos = TransformBus.Event.GetWorldTranslation(EntityId) PostEffects.ApplyEffectGroupAtPosition("example.xml", pos)
```

**Note**
While the effect group stays enabled, invoke this function exactly one time each frame. Calling it more than once within the same frame stacks the strength, behaving as though every call contributed the effect from a separate entity.
