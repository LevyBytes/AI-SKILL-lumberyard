# UiCanvasAssetRefBus: UiCanvasAssetRefBus, LoadCanvas, UnloadCanvas

<a id="source-uicanvasassetrefbus"></a> <a id="source-loadcanvas"></a> <a id="source-unloadcanvas"></a>

Handles message servicing for the `UiCanvasAssetRefComponent`.

### LoadCanvas

Loads the UI canvas from the stored asset reference and gives back the entity ID of the canvas that loaded.

**Syntax**

```
AZ::EntityId LoadCanvas()
```

### UnloadCanvas

Unloads the UI canvas tied to the stored asset reference.

**Syntax**

```
void UnloadCanvas()
```
