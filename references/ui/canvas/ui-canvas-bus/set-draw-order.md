# UiCanvasBus

<a id="source-setdraworder"></a> <a id="source-setenabled"></a> <a id="source-sethoverinteractable"></a> <a id="source-setisnavigationsupported"></a> <a id="source-setispixelaligned"></a> <a id="source-setisrendertotexture"></a> <a id="source-setkeeploadedonlevelunload"></a> <a id="source-setrendertargetname"></a>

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


Prerequisites: [owning UiCanvasBus context](find-element-by-name.md).
