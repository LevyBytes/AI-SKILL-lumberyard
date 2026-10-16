# Tweener Timeline: Tweener Timeline

<a id="source-tweener-timeline"></a> <a id="source-tweener-timeline-1"></a>

The Scripted Entity Tweener system lets you build a timeline for fine-grained command over your animations. Animations can be chained and grouped, and you can pause, resume, seek, run them backward, label them, and even change their playback speed on the fly.

Building a timeline is a matter of adapting the Lua script below.

In this example, the script first grows the entity named by `ToAnimate`, taking it from its original size up to a width `["w"]` and height `["h"]` of `600`. It then shrinks that entity down to a width `["w"]` and height `["h"]` of `200`.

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
	self.timeline = self.ScriptedEntityTweener:TimelineCreate()
	self.timeline:Add(
		{
			id = self.Properties.ToAnimate,
			easeMethod = ScriptedEntityTweenerEasingMethod_Bounce,
			easeType = ScriptedEntityTweenerEasingType_In,
			duration = 3.0,
			["w"] = 600, ["h"] = 600,
		})
	self.timeline:Add(
		{
			id = self.Properties.ToAnimate,
			easeMethod = ScriptedEntityTweenerEasingMethod_Sine,
			easeType = ScriptedEntityTweenerEasingType_InOut,
			duration = 3.0,
			["w"] = 200, ["h"] = 200,
		})
	self.timeline:Play()
end

function AnimateUiEntity:OnDeactivate()
	self.ScriptedEntityTweener:OnDeactivate()
end

return AnimateUiEntity
```

The next example runs through every supported timeline operation.

```
-- Chained animations	
self.timeline = self.ScriptedEntityTweener:TimelineCreate()
self.timeline:Add({id = self.Properties.ToAnimate, duration = 1, opacity = 0.5})
self.timeline:Add({id = self.Properties.ToAnimate, duration = 1, opacity = 0.5})
self.timeline:Play()

--Labels
self.timeline:AddLabel("Label", 0.5) -- Add label that specifies 0.5 seconds  into animation
self.timeline:Play("Label") -- Play from label

--General timeline operations
local animationParameters = { id = self.Properties.ToAnimate, duration = 3, ["opacity"] = 0.5 }
self.timeline:Add(animationParameters, {label = "Label", offset = 2}) --Start animation 2 seconds after Label
self.timeline:Add(animationParameters, {initialStartTime = 2, offset = -1}) --Start animation at second 1

self.timeline:Play()
self.timeline:Play(2) --Play timeline starting at 2 seconds
self.timeline:Pause() --Pause timeline
self.timeline:Resume() --Resumes timeline, Play() also resumes
self.timeline:Seek(3) --Play timeline starting at 3 seconds
self.timeline:PlayBackwards() --Start playing animation backwards
self.timeline:PlayBackwards(3) --Start playing animation backwards starting from second 3
self.timeline:SetSpeed(2) --Start playing animation at 2x speed
```
