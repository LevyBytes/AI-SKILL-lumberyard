# EBus – Notification Bus Interface

<a id="source-ebus--notification-bus-interface-tagcomponentnotificationsbus"></a> <a id="source-ontagadded"></a> <a id="source-ontagremoved"></a>

The request functions below pair with the **TagComponentNotificationsBus** notification bus interface so your game's other components can communicate.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

### OnTagAdded

Tells listeners a tag has been added.

**Parameters**
const `Tag&` – Indicates the tag was added

**Return**
None

**Scriptable**
Yes

### OnTagRemoved

Tells listeners a tag has been removed.

**Parameters**
const `Tag&` – Indicates the tag was removed

**Return**
None

**Scriptable**
Yes
