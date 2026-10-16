# UiDynamicScrollBoxElementNotificationBus: UiDynamicScrollBoxElementNotificationBus, OnElementBecomingVisible

<a id="source-uidynamicscrollboxelementnotificationbus"></a> <a id="source-onelementbecomingvisible"></a>

Build this handler to be notified of changes to a dynamic scrollbox element's state, such as when an element is on the verge of scrolling into view.

### OnElementBecomingVisible

An element is on the verge of appearing. Take this chance to fill the element with the data it will display. Passes the entity ID of the element about to appear together with its location index.

**Syntax**

```
void OnElementBecomingVisible(AZ::EntityId entityId, int index)
```
