# Tweener Parameters: Tweener Parameters

<a id="source-tweener-parameters"></a> <a id="source-tweener-parameters-1"></a>

Scripted Entity Tweener parameters give you flexibility to tailor your tweener animations. Pair them with a [timeline](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-timeline.md) to unlock all sorts of possibilities.

Customize your animation with the tweener parameters below.

**duration**
Sets, in seconds, how long the animation takes to travel from its start value to its end value.

**["x"] and ["y"]**
Shortcuts to the `x` and `y` values on a `UiTransform2dComponent`, which every UI entity carries automatically. The complete shortcut list is in `lumberyard_version\dev\Gems\ScriptedEntityTweener\Assets\Scripts\ScriptedEntityTweener\ScriptedEntityTweener.lua`.

**timeIntoTween**
Makes a tween kick off at a chosen point, measured in seconds. As an example, with `duration` set to `6` and `timeIntoTween` set to `3`, the tween launches straight at its midpoint and wraps up three seconds later.

**easeMethod **
Sets which [easing type](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-understanding-types.md) the tween uses.
+ `ScriptedEntityTweenerEasingMethod_Linear`
+ `ScriptedEntityTweenerEasingMethod_Quad`
+ `ScriptedEntityTweenerEasingMethod_Cubic`
+ `ScriptedEntityTweenerEasingMethod_Quart`
+ `ScriptedEntityTweenerEasingMethod_Quint`
+ `ScriptedEntityTweenerEasingMethod_Sine`
+ `ScriptedEntityTweenerEasingMethod_Expo`
+ `ScriptedEntityTweenerEasingMethod_Circ`
+ `ScriptedEntityTweenerEasingMethod_Elastic`
+ `ScriptedEntityTweenerEasingMethod_Back`
+ `ScriptedEntityTweenerEasingMethod_Bounce`

**easeType**
Adjusts `easeMethod`.
+ `ScriptedEntityTweenerEasingType_In`
+ `ScriptedEntityTweenerEasingType_Out`
+ `ScriptedEntityTweenerEasingType_InOut`

**delay**
Sets how many seconds to wait before the animation begins.

**timesToPlay**
How many times the animation runs. Pass `-1` to loop it forever.

**isFrom**
When `false`, the animation begins at the value held in the component and finishes at the value given in the script.
When `true`, it begins at the script's value and finishes at the component's value.

**isPlayingBackward**
When `true`, the animation runs in reverse. Reverse playback requires that you set `timeIntoTween`; leave `timeIntoTween` unset and this parameter does nothing.

**uuid**
An ID the Scripted Entity Tweener system creates for debugging. There is no need for you to change or supply a value.

**onComplete, onUpdate, and onLoop**
Supply these parameters to register a callback that fires when the animation finishes, updates, or loops. `onUpdate` additionally hands back the animation's current completion percentage along with the animated parameter's current value.
