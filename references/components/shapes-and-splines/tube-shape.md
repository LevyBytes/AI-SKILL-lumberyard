# Tube Shape: Tube Shape, Tube Shape Properties, EBus Request Bus Interface

<a id="source-tube-shape"></a> <a id="source-tube-shape-1"></a> <a id="source-tube-shape-properties"></a> <a id="source-ebus-request-bus-interface-1"></a>

****

| --- |
| This feature is in [preview] release and is subject to change. |

Build tube-shaped volumes that run along a spline with the **Tube Shape** component. Start by attaching the **[Spline](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)** component to an entity to lay out its path. Then, in the **Tube Shape** component, set a radius to govern the volume. The radius can differ from one spline vertex to the next.

**Note**
The **[Spline](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)** component is required by the **Tube Shape** component.

**Topics**
+ [Tube Shape Properties](tube-shape.md)
+ [EBus Request Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-tube-shape.md#tube-shape-ebus-request-bus-interface)

**Example Tube Shape Component**

Illustration: Example Tube Shape component in Lumberyard Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-tube-shape.md)).

### Tube Shape Properties

Illustration: The Tube Shape component and its properties in Lumberyard Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-tube-shape.md)).

These are the properties of the **Tube Shape** component.

****

| Name | Description |
| --- | --- |
| **Visible** | Keeps the component on screen in the viewport at all times, whether or not the entity is selected. |
| Game View | Draws the shape while in game mode. To enter game mode, press **Ctrl + G**. |
| **Shape Color** | Sets which color the shape is rendered in. |
| **Radius** | How wide the tube is. |
| **Variable Radius** | Sets the variable radius at each point along the spline. This amount is added on top of the radius to work out the tube's final radius. |
| **Edit** | Pick **Edit**, and the component becomes locked for editing. For further detail, see [Editing Components in the Viewport](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/edit-mode-for-components.md). |

### EBus Request Bus Interface

The event bus (EBus) interface is how you communicate with your game's other components. For further detail, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

****

| Request Name | Description | Parameter | Return | Scriptable |
| --- | --- | --- | --- | --- |
| GetRadius | Hands back the tube's radius. | Void | Float | Yes |
| GetTotalRadius | Hands back the tube's total interpolated radius, which is the radius plus the variable radius. | SplineAddress | Float | Yes |
| GetVariableRadius | Hands back the variable radius along the spline. | Int | Float | Yes |
| SetRadius | Sets the tube's radius. | Float | Void | Yes |
| SetVariableRadius | Sets the tube's variable radius at a given spline point. | Int, Float | Void | Yes |

**Example**
The script below makes use of the request bus interface.

```
function Script:OnActivate()
    TubeShapeComponentRequestsBus.Event.SetRadius(self.entityId, 5.0);  
end
```
