# UiCanvasManagerBus: UiCanvasManagerBus, FindLoadedCanvasByPathName, LoadCanvas, UnloadCanvas

<a id="source-uicanvasmanagerbus"></a> <a id="source-findloadedcanvasbypathname"></a> <a id="source-loadcanvas"></a> <a id="source-unloadcanvas"></a>

Handles messages for the `UiCanvasManager` component.

### FindLoadedCanvasByPathName

Hands back the entity ID of the loaded canvas whose canvas pathname matches the one given.

**Syntax**

```
AZ::EntityId FindLoadedCanvasByPathName(const AZStd::string& canvasPathname)
```

### LoadCanvas

Loads a canvas and hands back the loaded canvas's entity ID.

**Syntax**

```
AZ::EntityId LoadCanvas(const AZStd::string& canvasPathname)
```

### UnloadCanvas

Unloads a UI canvas.

**Syntax**

```
void UnloadCanvas(AZ::EntityId canvasEntityId)
```
