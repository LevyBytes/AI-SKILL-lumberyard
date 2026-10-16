# UiFlipbookAnimationBus: SetFrameDelay, GetIsAutoPlay, SetIsAutoPlay

<a id="source-setframedelay"></a> <a id="source-getisautoplay"></a> <a id="source-setisautoplay"></a>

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


Prerequisites: [owning UiFlipbookAnimationBus context](start.md).
