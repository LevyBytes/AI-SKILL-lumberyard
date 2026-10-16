# Dynamic Components: Ui DynamicScrollBoxElementNotificationBus:OnElementBecomingVisible

<a id="source-ui-dynamicscrollboxelementnotificationbusonelementbecomingvisible"></a>

Implement this bus to get notified when a dynamic scroll box's elements are about to appear.

Sends a signal when an element of a dynamic scroll box is about to become visible.

**Parameters**
`entityID` – The entity Id of the element that is about to become visible.
`index` – The index of the element that is about to become visible.

**Return**
None


Prerequisites: [owning section or bus context](dynamic-layout.md).
