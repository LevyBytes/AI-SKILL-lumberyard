# UiParticleEmitterBus

<a id="source-setisspritesheetanimated"></a> <a id="source-getisspritesheetanimationlooped"></a> <a id="source-setisspritesheetanimationlooped"></a> <a id="source-getisspritesheetindexrandom"></a> <a id="source-setisspritesheetindexrandom"></a> <a id="source-getspritesheetcellindex"></a> <a id="source-setspritesheetcellindex"></a> <a id="source-getspritesheetcellendindex"></a>

Assigns whether each particle's sprite sheet cell index advances over time.

**Syntax**

```
void SetIsSpriteSheetAnimated(bool spriteSheetAnimated)
```

### GetIsSpriteSheetAnimationLooped

Gives back whether the sprite sheet cell animation loops.

**Syntax**

```
bool GetIsSpriteSheetAnimationLooped()
```

### SetIsSpriteSheetAnimationLooped

Assigns whether the sprite sheet cell animation loops.

**Syntax**

```
void SetIsSpriteSheetAnimationLooped(bool spriteSheetAnimationLooped)
```

### GetIsSpriteSheetIndexRandom

Gives back whether the starting sprite-sheet index is picked at random.

**Syntax**

```
bool GetIsSpriteSheetIndexRandom()
```

### SetIsSpriteSheetIndexRandom

Assigns whether the starting sprite-sheet index is picked at random.

**Syntax**

```
void SetIsSpriteSheetIndexRandom(bool spriteSheetIndexRandom)
```

### GetSpriteSheetCellIndex

Gives back which sprite-sheet index emitted particles use.

**Syntax**

```
int GetSpriteSheetCellIndex()
```

### SetSpriteSheetCellIndex

Assigns which sprite-sheet index emitted particles use.

**Syntax**

```
void SetSpriteSheetCellIndex(int spriteSheetIndex) 
```

### GetSpriteSheetCellEndIndex

Gives back the end index of the sprite-sheet cell range used for sprite-sheet animation or random index picking.

**Syntax**

```
int GetSpriteSheetCellEndIndex()
```


Prerequisites: [owning UiParticleEmitterBus context](get-is-emitting.md).
