# EBuses – Request Bus Interface: TagGlobalRequestBus: EBuses – Request Bus Interface: TagGlobalRequestBus, RequestTaggedEntities

<a id="source-ebuses--request-bus-interface-tagglobalrequestbus"></a> <a id="source-requesttaggedentities"></a>

The request function below pairs with the **TagGlobalRequestBus** EBus interface so your game's other components can communicate.

For more on working with the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

### RequestTaggedEntities

A handler answers when it carries the tag (that is, when it listens on the tag's channel). To catch responders beyond the first, use `AZ::EbusAggregateResults`.

**Parameters**
None

**Return**
const `AZ::EntityId`

**Scriptable**
Yes
