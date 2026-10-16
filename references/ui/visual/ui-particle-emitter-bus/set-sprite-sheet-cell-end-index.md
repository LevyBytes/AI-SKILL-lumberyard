# UiParticleEmitterBus

<a id="source-setspritesheetcellendindex"></a> <a id="source-getspritesheetframedelay"></a> <a id="source-setspritesheetframedelay"></a> <a id="source-getisparticleaspectratiolocked"></a> <a id="source-setisparticleaspectratiolocked"></a> <a id="source-getparticlepivot"></a> <a id="source-setparticlepivot"></a> <a id="source-getparticlesize"></a>

Assigns the end index of the sprite-sheet cell range used for sprite-sheet animation or random index picking.

**Syntax**

```
void SetSpriteSheetCellEndIndex(int spriteSheetEndIndex)
```

### GetSpriteSheetFrameDelay

Gives back, in seconds, the delay separating each sprite-sheet frame.

**Syntax**

```
float GetSpriteSheetFrameDelay()
```

### SetSpriteSheetFrameDelay

Assigns, in seconds, the delay separating each sprite-sheet frame.

**Syntax**

```
void SetSpriteSheetFrameDelay(float spriteSheetFrameDelay)
```

### GetIsParticleAspectRatioLocked

Gives back whether emitted particles keep their width and height locked to the current aspect ratio.

**Syntax**

```
bool GetIsParticleAspectRatioLocked()
```

### SetIsParticleAspectRatioLocked

Assigns whether emitted particles keep their width and height locked to the current aspect ratio.

**Syntax**

```
void SetIsParticleAspectRatioLocked(bool aspectRatioLocked)
```

### GetParticlePivot

Gives back the particle pivot, ranging from (0,0) at the top left through (1,1) at the bottom right.

**Syntax**

```
AZ::Vector2 GetParticlePivot()
```

### SetParticlePivot

Assigns the particle pivot, ranging from (0,0) at the top left through (1,1) at the bottom right.

**Syntax**

```
void SetParticlePivot(AZ::Vector2 particlePivot) 
```

### GetParticleSize

Gives back how large the emitted particles are.

**Syntax**

```
AZ::Vector2 GetParticleSize()
```


Prerequisites: [owning UiParticleEmitterBus context](get-is-emitting.md).
