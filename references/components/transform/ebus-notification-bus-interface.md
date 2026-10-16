# Transform: EBus Notification Bus Interface, OnTransformChanged, OnParentChanged, OnChildAdded, OnChildRemoved

<a id="source-ebus-notification-bus-interface"></a> <a id="source-ontransformchanged"></a> <a id="source-onparentchanged"></a> <a id="source-onchildadded"></a> <a id="source-onchildremoved"></a>

For the **Transform** component, the notification bus is **TransformNotificationBus**. The notification functions below pair with the EBus interface so your game's other components can communicate.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

### OnTransformChanged

Flags that the entity's local or world transform has changed.

**Parameters**
Transform – The new local transform of the entity
Transform – The new world transform of the entity

### OnParentChanged

Flags that the entity's parent has changed.

**Parameters**
EntityId – The entity ID of the previous parent. This ID is invalid when there was no previous parent.
EntityId – The entity ID of the new parent. This ID is invalid when there is no new parent.

### OnChildAdded

Flags that a child has been added to the entity.

**Parameters**
EntityId – The entity ID of the added child

### OnChildRemoved

Flags that a child has been removed from the entity.

**Parameters**
EntityId – The entity ID of the removed child


Prerequisites: [owning Transform context](component-properties.md).
