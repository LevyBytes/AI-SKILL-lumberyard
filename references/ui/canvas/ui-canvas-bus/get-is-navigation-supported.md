# UiCanvasBus

<a id="source-getisnavigationsupported"></a> <a id="source-getispixelaligned"></a> <a id="source-getisrendertotexture"></a> <a id="source-getkeeploadedonlevelunload"></a> <a id="source-getnumchildelements"></a> <a id="source-getrendertargetname"></a> <a id="source-gettooltipdisplayelement"></a> <a id="source-recomputechangedlayouts"></a>

Hands back true when the canvas takes navigation input; false otherwise.

**Syntax**

```
bool GetIsNavigationSupported()
```

### GetIsPixelAligned

Hands back true when this canvas has pixel alignment turned on; false otherwise. With pixel alignment on, every corner of every element snaps to the closest pixel as it is drawn.

**Syntax**

```
bool GetIsPixelAligned()
```

### GetIsRenderToTexture

Hands back true when the canvas draws to a texture rather than to the full screen; false otherwise.

**Syntax**

```
bool GetIsRenderToTexture()
```

### GetKeepLoadedOnLevelUnload

Hands back true when the canvas remains loaded after the level unloads; `false` otherwise.

**Syntax**

```
bool GetKeepLoadedOnLevelUnload()
```

### GetNumChildElements

Hands back how many child elements the canvas holds.

**Syntax**

```
int GetNumChildElements()
```

### GetRenderTargetName

Hands back the name given to the texture produced when this canvas draws to a texture.

**Syntax**

```
AZStd::string GetRenderTargetName()
```

### GetTooltipDisplayElement

Hands back the entity ID of the tooltip element shown once the pointer rests on an interactable element.

**Syntax**

```
AZ::EntityId GetTooltipDisplayElement()
```

### RecomputeChangedLayouts

Asks the canvas's layout manager to redo the layout. Normally this runs by itself every frame. Now and then a script changes something that affects layout (reparenting an element, say) and then tries to read positions in that same frame. For that case, calling `RecomputeChangedLayouts` forces an immediate recompute of every canvas layout flagged for recomputing.

**Syntax**

```
void RecomputeChangedLayouts()
```


Prerequisites: [owning UiCanvasBus context](find-element-by-name.md).
