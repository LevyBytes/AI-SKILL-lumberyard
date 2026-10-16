# UiFlipbookAnimationBus: SetCurrentFrame, GetLoopStartFrame, SetLoopStartFrame, GetLoopType, SetLoopType, GetFrameDelay

<a id="source-setcurrentframe"></a> <a id="source-getloopstartframe"></a> <a id="source-setloopstartframe"></a> <a id="source-getlooptype"></a> <a id="source-setlooptype"></a> <a id="source-getframedelay"></a>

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


Prerequisites: [owning UiFlipbookAnimationBus context](start.md).
