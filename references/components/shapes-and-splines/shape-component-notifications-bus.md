# ShapeComponentNotificationsBus: ShapeComponentNotificationsBus, OnShapeChanged

<a id="source-shapecomponentnotificationsbus"></a> <a id="source-onshapechanged"></a> <a id="source-component-entity-lua-api-reference-part-4"></a>

Notifications emitted by the shape component.

### OnShapeChanged

Signals that the shape component was altered.



**Syntax**

```
void OnShapeChanged(ShapeChangeReasons changeReason)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| changeReason | ShapeChangeReasons | Tells listeners why the shape changed (a transform change, or the shape's dimensions being adjusted). |
