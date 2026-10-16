# Tweener Lua Script: Tweener Supported Components following context, Tweener Lua Script

<a id="source-tweener-lua-script"></a> <a id="source-tweener-lua-script-1"></a>

Playing an animation in the Scripted Entity Tweener system requires a baseline amount of code. As covered in [Tweener Sample Level](tweener-sample-level.md), that code goes into a Lua script. Copy and paste it into a text file, then switch the file extension to `.lua`. The script is then used inside a **Lua script** component. For background on Lua script components, see [Adding Lua Scripts to Component Entities](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lua-scripting-intro-add-script-to-component.md).

The example that follows tweens the entity's opacity linearly to `0.5` across `5` seconds.

```
local AnimateUiEntity = 
{
	Properties =
	{
		ToAnimate = {default = EntityId()},
	},
}
function AnimateUiEntity:OnActivate()
	self.tickBusHandler = TickBus.Connect(self)
	self.ScriptedEntityTweener = require("Scripts.ScriptedEntityTweener.ScriptedEntityTweener")
end

function AnimateUiEntity:OnTick(deltaTime, timePoint)
	self.tickBusHandler:Disconnect()
	self.ScriptedEntityTweener:StartAnimation
	{
		id = self.Properties.ToAnimate,
		duration = 5.0,
		["opacity"] = 0.5,
	}
end
function AnimateUiEntity:OnDeactivate()
	self.ScriptedEntityTweener:OnDeactivate()
end
return AnimateUiEntity
```

In the next example you see a complete call carrying every default parameter. Here the entity travels to the `["x"]` and `["y"]` positions named in the code over a `duration` of `5` seconds.

```
self.ScriptedEntityTweener:StartAnimation
	{
		id = self.Properties.ToAnimate,
		duration = 5.0,
		["x"] = 150, ["y"] = 200,
		timeIntoTween = 0, -- Start tween some seconds in
		easeMethod = ScriptedEntityTweenerEasingMethod_Linear,
		easeType = ScriptedEntityTweenerEasingType_In,
		delay = 0,
		timesToPlay = 1,
		isFrom = false,
		isPlayingBackward = false,
		uuid = Uuid.Create(),
		--onComplete = function() Debug.Log("Called when this animation is done") end
		--onUpdate = function(currentValue, currentProgressPercent) Debug.Log("Called when this animation updates") end
		--onLoop = function() Debug.Log("Looped animation”) end
	}
```

For descriptions of the parameters, see [Tweener Supported Components](tweener-supported-components/overview.md).
