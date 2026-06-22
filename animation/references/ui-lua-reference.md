# Ui Lua Reference, Uicanvascomponent, Uifadercomponent, Uiflipbookanimationcomponent

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: UI Lua Reference; UICanvasComponent; UIFaderComponent; UIFlipbookAnimationComponent.

## UI Lua Reference

### UI Lua Reference

The Lua scripting functions below are the ones available while you work with UI canvases inside Lumberyard Editor. To find the Lua scripting functions for component entities that are not UI-related, refer to the [Component Entity Lua API Reference](lua-api.md).

**Topics**
+ [LyShineLua.ShowMouseCursor](lua-scripting-ces-api-ui-showmousecursor.md)
+ [UIButtonComponent](lua-scripting-ces-api-ui-uibuttoncomponent.md)
+ [UICanvasComponent](lua-scripting-ces-api-ui-uicanvascomponent.md)
+ [UICanvasManager](lua-scripting-ces-api-ui-uicanvasmanager.md)
+ [UICheckboxComponent](lua-scripting-ces-api-ui-uicheckboxcomponent.md)
+ [UiCursorBus](lua-scripting-ces-api-ui-uicursorbus.md)
+ [UIDraggableComponent](lua-scripting-ces-api-ui-uidraggable.md)
+ [UiDropdownComponent](lua-scripting-ces-api-ui-uidropdowncomponent.md)
+ [UiDropdownOptionComponent](lua-scripting-ces-api-ui-uidropdownoptioncomponent.md)
+ [UIDropTargetComponent](lua-scripting-ces-api-ui-uidroptarget.md)
+ [UIDynamicLayoutComponent](lua-scripting-ces-api-ui-uidynamiclayoutcomponent.md)
+ [UIDynamicScrollBoxComponent](lua-scripting-ces-api-ui-uidynamicscrollboxcomponent.md)
+ [UIElementComponent](lua-scripting-ces-api-ui-uielementcomponent.md)
+ [UIFaderComponent](lua-scripting-ces-api-ui-uifadercomponent.md)
+ [UIFlipbookAnimationComponent](lua-scripting-ces-api-ui-uiflipbookanimationcomponent.md)
+ [UIImageComponent](lua-scripting-ces-api-ui-uiimagecomponent.md)
+ [UIInteractableComponent](lua-scripting-ces-api-ui-uiinteractablecomponent.md)
+ [UiLayout](lua-scripting-ces-api-ui-uilayout.md)
+ [UiLayoutCellComponent](lua-scripting-ces-api-ui-uilayoutcellcomponent.md)
+ [UILayoutColumnComponent](lua-scripting-ces-api-ui-uilayoutcolumncomponent.md)
+ [UILayoutFitterComponent](lua-scripting-ces-api-ui-uilayoutfittercomponent.md)
+ [UILayoutGridComponent](lua-scripting-ces-api-ui-uilayoutgridcomponent.md)
+ [UILayoutRowComponent](lua-scripting-ces-api-ui-uilayoutrowcomponent.md)
+ [UIMaskComponent](lua-scripting-ces-api-ui-uimaskcomponent.md)
+ [UIParticleEmitterComponent](lua-scripting-ces-api-ui-uiparticleemittercomponent.md)
+ [UiRadioButtonComponent](lua-scripting-ces-api-ui-uiradiobuttoncomponent.md)
+ [UIScrollBarComponent](lua-scripting-ces-api-ui-uiscrollbarcomponent.md)
+ [UIScrollBoxComponent](lua-scripting-ces-api-ui-uiscrollboxcomponent.md)
+ [UISliderComponent](lua-scripting-ces-api-ui-uislidercomponent.md)
+ [UITextComponent](lua-scripting-ces-api-ui-uitextcomponent.md)
+ [UITextInputComponent](lua-scripting-ces-api-ui-uitextinputcomponent.md)
+ [UITooltipComponent](lua-scripting-ces-api-ui-uitooltipcomponent.md)
+ [UITooltipDisplayComponent](lua-scripting-ces-api-ui-uitooltipdisplaycomponent.md)
+ [UITransform2dComponent](lua-scripting-ces-api-ui-uitransform2dcomponent.md)
+ [UI World Components](lua-scripting-ces-api-ui-world-components.md)

## UICanvasComponent

### UICanvasComponent

Holds the buses and notification buses for the UI canvas and its animation.

### UiCanvasBus

Handles messages for the `UiCanvasComponent`.

### FindElementByName

Hands back the entity ID of the first UI element on this canvas that carries the given name.

**Syntax**

```
AZ::EntityId FindElementByName(const AZStd::string& name)
```

### ForceEnterInputEventOnInteractable

Pushes an Enter press/release navigation event onto a given interactive element. This comes in handy for script-driven automated testing, for instance to simulate clicking a button.

**Syntax**

```
void ForceEnterInputEventOnInteractable(AZ::EntityId entityId)
```

### ForceHoverInteractable

Pushes the hover onto a given interactive element.

**Syntax**

```
void ForceHoverInteractable(AZ::EntityId entityId)
```

### GetChildElement

Hands back the entity ID of the child element sitting at the given index.

**Syntax**

```
AZ::EntityId GetChildElement(int index)
```

### GetChildElements

Hands back the entity IDs for the canvas's child elements as a list.

**Syntax**

```
AZStd::vector<AZ::EntityId> GetChildElements()
```

### GetDrawOrder

Hands back the canvas's draw order.

**Syntax**

```
int GetDrawOrder()
```

### GetEnabled

Hands back the canvas's enabled flag. True when the canvas is enabled; false otherwise. Enabled canvases get updated and drawn every frame.

**Syntax**

```
bool GetEnabled()
```

### GetHoverInteractable

Hands back the entity ID of whichever interactive element currently holds the hover.

**Syntax**

```
AZ::EntityId GetHoverInteractable()
```

### GetIsNavigationSupported

Hands back true when the canvas takes navigation input; false otherwise.

**Syntax**

```
bool GetIsNavigationSupported()
```

### GetIsPixelAligned

Hands back true when this canvas has pixel alignment turned on; false otherwise. With pixel alignment on, every corner of every element snaps to the closest pixel as it is drawn.

**Syntax**

```
bool GetIsPixelAligned()
```

### GetIsRenderToTexture

Hands back true when the canvas draws to a texture rather than to the full screen; false otherwise.

**Syntax**

```
bool GetIsRenderToTexture()
```

### GetKeepLoadedOnLevelUnload

Hands back true when the canvas remains loaded after the level unloads; `false` otherwise.

**Syntax**

```
bool GetKeepLoadedOnLevelUnload()
```

### GetNumChildElements

Hands back how many child elements the canvas holds.

**Syntax**

```
int GetNumChildElements()
```

### GetRenderTargetName

Hands back the name given to the texture produced when this canvas draws to a texture.

**Syntax**

```
AZStd::string GetRenderTargetName()
```

### GetTooltipDisplayElement

Hands back the entity ID of the tooltip element shown once the pointer rests on an interactable element.

**Syntax**

```
AZ::EntityId GetTooltipDisplayElement()
```

### RecomputeChangedLayouts

Asks the canvas's layout manager to redo the layout. Normally this runs by itself every frame. Now and then a script changes something that affects layout (reparenting an element, say) and then tries to read positions in that same frame. For that case, calling `RecomputeChangedLayouts` forces an immediate recompute of every canvas layout flagged for recomputing.

**Syntax**

```
void RecomputeChangedLayouts()
```

### SetDrawOrder

Defines the canvas's draw order.

**Syntax**

```
void SetDrawOrder(int drawOrder)
```

### SetEnabled

Chooses whether the canvas is enabled. Enabled canvases get updated and drawn every frame. Pass true to enable the canvas, false to disable it.

**Syntax**

```
void SetEnabled(bool enabled)
```

### SetHoverInteractable

Defines which interactable element on the canvas the pointer has come to rest on.

**Note**
This normally happens on its own, but in rare cases calling it from a script can be handy.

**Syntax**

```
void SetHoverInteractable(AZ::EntityId entityId)
```

### SetIsNavigationSupported

Pass true to let the canvas take navigation input; false otherwise.

**Syntax**

```
void SetIsNavigationSupported(bool isSupported)
```

### SetIsPixelAligned

Pass true to turn pixel alignment on for this canvas; false otherwise.

**Syntax**

```
void SetIsPixelAligned(bool isPixelAligned)
```

### SetIsRenderToTexture

Chooses whether the canvas draws to a texture rather than to the full screen. Pass true to draw the canvas to a texture; false otherwise.

**Syntax**

```
void SetIsRenderToTexture(bool isRenderToTexture)
```

### SetKeepLoadedOnLevelUnload

Chooses whether the canvas stays loaded after the level unloads. Pass true to keep the canvas loaded across a level unload; false otherwise.

**Syntax**

```
void SetKeepLoadedOnLevelUnload(bool keepLoaded)
```

### SetRenderTargetName

Defines the name given to the texture produced when this canvas draws to a texture.

**Syntax**

```
void SetRenderTargetName(const AZStd::string& name)
```

### SetTooltipDisplayElement

Defines the element to show once the pointer rests over an interactable element.

**Syntax**

```
void SetTooltipDisplayElement(AZ::EntityId entityId)
```

### UiCanvasInputNotifications

Handles notifications for the `UiCanvasComponent`.

### OnCanvasEnterPressed

Runs when the "enter" key goes down. Hands along whichever entity got the press, or an invalid id should no element have been pressed.

**Syntax**

```
OnCanvasEnterPressed(AZ::EntityId entityId)
```

### OnCanvasEnterReleased

Runs when the enter key comes back up. Hands along whichever entity got the press, or an invalid id should no element have been pressed.

**Syntax**

```
OnCanvasEnterReleased(AZ::EntityId entityId)
```

### OnCanvasHoverEnd

Runs once an element stops being hovered.

**Syntax**

```
OnCanvasHoverEnd(AZ::EntityId entityId)
```

### OnCanvasHoverStart

Runs once an element begins being hovered.

**Syntax**

```
OnCanvasHoverStart(AZ::EntityId entityId)
```

### OnCanvasPrimaryPressed

Runs on a positional input press. Hands along whichever entity got the press, or an invalid id should no element have been pressed.

**Syntax**

```
void OnCanvasPrimaryPressed(AZ::EntityId entityId)
```

### OnCanvasPrimaryReleased

Runs on a positional input release. Hands along whichever entity got the press, or an invalid id should no element have been pressed.

**Syntax**

```
OnCanvasPrimaryReleased(AZ::EntityId entityId)
```

### UiCanvasNotificationBus

Handles notifications for the `UiCanvasComponent`.

### OnAction

Links an action's name to the entity ID of the canvas component that fires that action.

**Syntax**

```
void OnAction(AZ::EntityId entityId, const AZStd::string& actionName)
```

### UiAnimationBus

The animation messages that the `UiCanvasComponent` handles.

### AbortSequence

Cancels the named sequence.

**Syntax**

```
void AbortSequence (const AZStd::string& sequenceName)
```

### GetSequencePlayingSpeed

Hands back the speed at which the named sequence is currently playing.

**Syntax**

```
float GetSequencePlayingSpeed(const AZStd::string& sequenceName)
```

### GetSequencePlayingTime

Hands back how far into playback the named sequence currently is.

**Syntax**

```
float GetSequencePlayingTime(const AZStd::string& sequenceName)
```

### IsSequencePlaying

Hands back true when the named sequence is playing; false otherwise.

**Syntax**

```
bool IsSequencePlaying(const AZStd::string& sequenceName)
```

### PauseSequence

Holds the named sequence.

**Syntax**

```
void PauseSequence (const AZStd::string& sequenceName)
```

### ResetSequence

Returns the named sequence to its starting point.

**Syntax**

```
void ResetSequence (const AZStd::string& sequenceName)
```

### ResumeSequence

Picks the named sequence back up from where it left off.

**Syntax**

```
void ResumeSequence (const AZStd::string& sequenceName)
```

### SetSequencePlayingSpeed

Defines the speed at which the named sequence plays.

**Syntax**

```
void SetSequencePlayingSpeed(const AZStd::string& sequenceName, float speed)
```

### StartSequence

Begins playing the named sequence.

**Syntax**

```
void StartSequence(const AZStd::string& sequenceName)
```

### StopSequence

Halts playback of the named sequence.

**Syntax**

```
void StopSequence (const AZStd::string& sequenceName)
```

### UiAnimationNotificationBus

Handles animation notifications for the `UiCanvasComponent`.

### OnUiAnimationEvent

Reports the animation event tied to the named sequence.

**Syntax**

```
void OnUiAnimationEvent(eUiAnimationEvent uiAnimationEvent, AZStd::string animSequenceName)
```

The `eUiAnimationEvent` flag can take these values.

```
enum eUiAnimationEvent
    {
        eUiAnimationEvent_Started,
        eUiAnimationEvent_Stopped,
        eUiAnimationEvent_Aborted,
        eUiAnimationEvent_Updated
    };
```

## UIFaderComponent

### UIFaderComponent

A fader component lets you adjust the transparency of an element and its children all at once.

### UiFaderBus

Handles messages for the `UiFaderComponent`.

### Fade

Kicks off a fade animation.

**Syntax**

```
void Fade(float targetValue, float speed)
```

****

| Parameter | Description |
| --- | --- |
| targetValue | Where the fade should finish [0,1]. |
| speed | How fast the fade runs, as full fade amount per second; 0 makes it instant. |

### GetFadeValue

Hands back the fade value. It is a float from zero to one. One means no fade; zero means fully faded to invisible.

**Syntax**

```
float GetFadeValue()
```

### IsFading

Hands back whether a fade animation is underway.

**Syntax**

```
bool IsFading()
```

### SetFadeValue

Defines the fade value.

**Syntax**

```
void SetFadeValue(float fade)
```

### UiFaderNotificationBus

Handles notifications for the `UiFaderComponent`.

### OnDestroyed

The fader component has been removed.

**Syntax**

```
void OnFaderDestroyed()
```

### OnFadeComplete

The fade animation has finished.

**Syntax**

```
void OnFadeComplete()
```

### OnFadeInterrupted

The fade animation was cut short.

**Syntax**

```
void OnFadeInterrupted()
```

## UIFlipbookAnimationComponent

### UIFlipbookAnimationComponent

The `UIFlipbookAnimationComponent` plays through a span of cells in a sprite sheet image. Pair an **Image** component with the **UIFlipbookAnimationComponent** component.

### UiFlipbookAnimationBus

Handles messages for the `UiFlipbookAnimationComponent`.

### Start

Starts the flipbook animation playing.

**Syntax**

```
void Start()
```

### Stop

Halts the animation.

**Syntax**

```
void End()
```

### IsPlaying

Hands back true while the animation is playing. Otherwise, false.

**Syntax**

```
void IsPlaying()
```

### GetStartFrame

Hands back the first frame shown when the animation begins.

**Syntax**

```
AZ::u32 GetStartFrame()
```

### SetStartFrame

Defines the first frame shown when the animation begins.

**Syntax**

```
void SetStartFrame(AZ::u32 startFrame)
```

### GetEndFrame

Hands back the last frame shown for the animation.

**Syntax**

```
AZ::u32 GetEndFrame()
```

### SetEndFrame

Defines the last frame shown for the animation.

**Syntax**

```
void SetEndFrame(AZ::u32 endFrame)
```

### GetCurrentFrame

Hands back which frame of the animation is shown right now.

**Syntax**

```
AZ::u32 GetCurrentFrame()
```

### SetCurrentFrame

Defines the frame the animation jumps to and shows at once.

**Syntax**

```
void SetCurrentFrame(AZ::u32 currentFrame)
```

### GetLoopStartFrame

Hands back the first frame shown inside an animation loop.

This applies only while the **Loop Type** is set to something other than **None**.

**Syntax**

```
AZ::u32 GetLoopStartFrame()
```

### SetLoopStartFrame

Defines the first frame shown inside an animation loop.

This applies only while the **Loop Type** is set to something other than **None**.

**Syntax**

```
void SetLoopStartFrame(AZ::u32 loopStartFrame)
```

### GetLoopType

Hands back the kind of looping this animation does.

**Syntax**

```
eUiFlipbookAnimationLoopType GetLoopType()
```

For the list of possible loop type values, check `SetLoopType`.

### SetLoopType

Defines the kind of looping this animation does.

**Syntax**

```
void SetLoopType(eUiFlipbookAnimationLoopType loopType)
```

The loop types available are these:

```
enum eUiFlipbookAnimationLoopType
    {
        eUiFlipbookAnimationLoopType_None,
        eUiFlipbookAnimationLoopType_Linear,
        eUiFlipbookAnimationLoopType_PingPong
    };
```

The looping behavior differs by type:
+ **None** – The animation stops once the end frame arrives.
+ **Linear** – After the end frame, the next frame shown is always the **Loop Start Frame**.
+ **PingPong** – The loop reverses direction, sweeping back and forth between the start frame and the end frame.

### GetFrameDelay

Hands back how many seconds pass before the next frame is shown.

**Syntax**

```
float GetFrameDelay()
```

### SetFrameDelay

Defines how many seconds pass before the next frame is shown.

**Syntax**

```
void SetFrameDelay(float delay)
```

### GetIsAutoPlay

Hands back true when the animation starts playing the instant the element activates. Otherwise, false.

**Syntax**

```
bool GetIsAutoPlay()
```

### SetIsAutoPlay

Chooses whether the animation starts playing the instant the element activates.

**Syntax**

```
void SetIsAutoPlay(bool isAutoPlay)
```

### UiFlipbookAnimationNotificationBus

Tells listeners about the noteworthy events around the `UIFlipbookAnimationComponent`.

### OnAnimationStarted

The flipbook animation has started playing.

**Syntax**

```
void OnAnimationStarted()
```

### OnAnimationStopped

The flipbook animation has stopped playing.

**Syntax**

```
void OnAnimationStopped()
```

### OnLoopSequenceCompleted

The flipbook animation has wrapped up one loop iteration. This fires only when the flipbook animation's **Loop Type** is set to something other than **None**.

With **Linear** loops, it fires once the **End Frame** is shown.

With **Ping Pong** loops, it fires once either the **Start Frame** or **End Frame** is shown (which one depends on the loop's current direction).

**Syntax**

```
void OnLoopSequenceCompleted()
```
