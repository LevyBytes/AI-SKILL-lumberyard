# UiFlipbookAnimationBus: UiFlipbookAnimationBus, Start, Stop, IsPlaying, GetStartFrame, SetStartFrame, GetEndFrame, SetEndFrame, GetCurrentFrame

<a id="source-uiflipbookanimationbus"></a> <a id="source-start"></a> <a id="source-stop"></a> <a id="source-isplaying"></a> <a id="source-getstartframe"></a> <a id="source-setstartframe"></a> <a id="source-getendframe"></a> <a id="source-setendframe"></a> <a id="source-getcurrentframe"></a>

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
