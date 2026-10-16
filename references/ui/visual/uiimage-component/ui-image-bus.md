# UIImageComponent: UIImageComponent, UiImageBus, GetColor, SetColor, GetSpritePathname, SetSpritePathname, GetRenderTargetName, SetRenderTargetName

<a id="source-uiimagecomponent"></a> <a id="source-uiimagecomponent-1"></a> <a id="source-uiimagebus"></a> <a id="source-getcolor"></a> <a id="source-setcolor"></a> <a id="source-getspritepathname"></a> <a id="source-setspritepathname"></a> <a id="source-getrendertargetname"></a> <a id="source-setrendertargetname"></a>

Manages the sprites, images, and textures shown by an element.

### UiImageBus

Handles message servicing for the `UiImageComponent`.

### GetColor

Retrieves the color tint applied to the image.

**Syntax**

```
AZ::Color GetColor()
```

### SetColor

Assigns the color tint applied to the image.

**Syntax**

```
void SetColor(const AZ::Color& color)
```

### GetSpritePathname

Retrieves where the image displayed by the element is sourced from.

**Syntax**

```
AZStd::string GetSpritePathname()
```

### SetSpritePathname

Assigns where the image displayed by the element is sourced from.

**Syntax**

```
void SetSpritePathname(AZStd::string spritePath) 
```

### GetRenderTargetName

Retrieves the render target name tied to the sprite.

**Syntax**

```
AZStd::string GetRenderTargetName()
```

### SetRenderTargetName

Assigns the render target name tied to the sprite.

**Syntax**

```
void SetRenderTargetName(AZStd::string renderTargetName)
```
