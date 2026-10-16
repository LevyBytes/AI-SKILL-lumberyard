# UiCanvasRefNotificationBus: UiCanvasRefNotificationBus, OnCanvasRefChanged

<a id="source-uicanvasrefnotificationbus"></a> <a id="source-oncanvasrefchanged"></a>

Sends out notifications whenever the UI canvas reference changes.

### OnCanvasRefChanged

Invoked once the canvas a `UiCanvasAssetRefComponent` points to has changed. That can occur after a call to [LoadCanvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lua-scripting-ces-api-ui-world-components.md#lua-scripting-ces-api-ui-world-components-uicanvasassetrefbus-loadcanvas), [UnloadCanvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lua-scripting-ces-api-ui-world-components.md#lua-scripting-ces-api-ui-world-components-uicanvasassetrefbus-unloadcanvas), or [SetCanvasRefEntity](ui-canvas-proxy-ref-bus.md).

**Syntax**

```
void OnCanvasRefChanged(AZ::EntityId uiCanvasRefEntity, AZ::EntityId uiCanvasEntity)
```
