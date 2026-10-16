# UIImageComponent: GetSpriteType, SetSpriteType, GetImageType, SetImageType

<a id="source-getspritetype"></a> <a id="source-setspritetype"></a> <a id="source-getimagetype"></a> <a id="source-setimagetype"></a>

Retrieves which sprite type is in use.

**Syntax**

```
eUiSpriteType GetSpriteType()
```

These are the sprite types you can choose from.

```
enum eUiSpriteType
    {
        eUiSpriteType_SpriteAsset,
        eUiSpriteType_RenderTarget
    };
```

### SetSpriteType

Assigns which sprite type is in use.

**Syntax**

```
void SetSpriteType(eUiSpriteType spriteType)
```

To review the available sprite types, refer to [GetSpriteType](get-sprite-type.md).

### GetImageType

Retrieves which image type is in use. This governs the way the texture or sprite maps onto the image rectangle.

**Syntax**

```
eUiImageType GetImageType()
```

The choices available for `eUiImageType` are listed here.

```
enum eUiImageType
    {
        eUiImageType_Stretched,
        eUiImageType_Sliced,
        eUiImageType_Fixed,
        eUiImageType_Tiled,
        eUiImageType_StretchedToFit,
        eUiImageType_StretchedToFill
    };
```

### SetImageType

Assigns which image type is in use. This governs the way the texture or sprite maps onto the image rectangle.

**Syntax**

```
void SetImageType(eUiImageType imageType)
```

For the `eUiImageType` choices, refer to [GetImageType](get-sprite-type.md).


Prerequisites: [owning UIImageComponent context](ui-image-bus.md).
