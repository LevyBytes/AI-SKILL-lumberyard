# UIImageComponent: SetSpriteSheetCellAlias, GetSpriteSheetCellIndexFromAlias

<a id="source-setspritesheetcellalias"></a> <a id="source-getspritesheetcellindexfromalias"></a>

For a cell index that is valid within the sprite sheet image on the image component, set that cell's alias string.

**Syntax**

```
void SetSpriteSheetCellAlias(AZ::u32 index, AZStd::string alias)
```

### GetSpriteSheetCellIndexFromAlias

For an alias string matching a cell's alias inside the component's sprite sheet image, give back that cell's index value.

**Note**
Only the first sprite sheet cell that matches the supplied string is returned. Once that first match is located, any later cells sharing the same alias are ignored.

**Syntax**

```
AZ::u32 GetSpriteSheetCellIndexFromAlias(AZStd::string alias)
```


Prerequisites: [owning UIImageComponent context](ui-image-bus.md).
