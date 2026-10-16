# UIImageComponent

<a id="source-setfillclockwise"></a> <a id="source-getfillcenter"></a> <a id="source-setfillcenter"></a> <a id="source-setspritesheetcellindex"></a> <a id="source-getspritesheetcellindex"></a> <a id="source-getspritesheetcellcount"></a> <a id="source-getspritesheetcellalias"></a>

Assigns whether radial fill runs clockwise on the image.

**Syntax**

```
void SetFillClockwise(bool fillClockwise) 
```

### GetFillCenter

Retrieves whether a sliced image has its center filled.

**Syntax**

```
bool GetFillCenter() 
```

### SetFillCenter

Assigns whether a sliced image has its center filled.

**Syntax**

```
void SetFillCenter(bool fillCenter)
```

### SetSpriteSheetCellIndex

Assigns which sprite sheet cell index the image component shows.

**Syntax**

```
void SetSpriteSheetCellIndex(AZ::u32 index)
```

### GetSpriteSheetCellIndex

Retrieves the sprite sheet cell index the image component is presently showing.

**Syntax**

```
AZ::u32 GetSpriteSheetCellIndex()
```

### GetSpriteSheetCellCount

Retrieves how many cells the sprite sheet contains.

When this component has no image file attached, the result is `0`.

When an image file is attached yet not set up as a sprite sheet, the result is `1`.

**Syntax**

```
AZ::u32 GetSpriteSheetCellCount()
```

### GetSpriteSheetCellAlias

Retrieves the alias string tied to the supplied sprite sheet cell index.

When no alias is set up or none is available, an empty string comes back.

**Syntax**

```
AZStd::string GetSpriteSheetCellAlias(AZ::u32 index)
```


Prerequisites: [owning UIImageComponent context](ui-image-bus.md).
