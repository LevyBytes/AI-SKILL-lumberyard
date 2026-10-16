# Simple State: Simple State, Simple State Component Properties, EBus Request Bus Interface, SetState, EBus Notification Bus Interface

<a id="source-simple-state"></a> <a id="source-simple-state-1"></a> <a id="source-simple-state-component-properties"></a> <a id="source-ebus-request-bus-interface-1"></a> <a id="source-setstate"></a> <a id="source-ebus-notification-bus-interface"></a>

The **Simple State** component delivers a basic state machine. A name plus zero or more entities stands for each state, and those entities switch on when the state is entered and switch off when it's left. The component can also sit in NullState, meaning no state is currently active.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-simple-state.md)

### Simple State Component Properties

These are the properties on the **Simple State** component:

**Initial state**
Which state is active the first time the simple state component is activated.

**Reset on activate**
When selected, the simple state goes back to its configured initial state on activation rather than the state it held before it was deactivated.

**States**
The set of states defined on this simple state component.

**State ([0], [1], [2], etc)**
Holds a name for the state along with the entities switched on when the state is entered and switched off when it's exited.

**Name**
This state's name. It identifies which state the SetState API should transition to.

**Entities**
The entities that this state references.

### EBus Request Bus Interface

Through the EBus interface, the request functions below let you communicate with the other components in your game.

For more information about using the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

### SetState

Switches the active state to the named one.

**Parameters**
`stateName`

### EBus Notification Bus Interface

Through the EBus interface, the notification functions below let you communicate with the other components in your game.

For more information about using the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).
