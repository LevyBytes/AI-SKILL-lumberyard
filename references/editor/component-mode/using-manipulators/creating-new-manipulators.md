# Using Manipulators: Creating New Manipulators, EBus Request Bus Interface, Manipulator Manager Requests

<a id="source-creating-new-manipulators"></a> <a id="source-ebus-request-bus-interface"></a> <a id="source-manipulator-manager-requests"></a>

Building a manipulator means deriving from `BaseManipulator`. Going that route lets you study how the existing manipulators are built and mirror their pattern.

The key functions to implement are these:
+ `OnMouseDown`
+ `OnMouseUp`
+ `OnMouseOver`
+ `Draw`
+ `Invalidate`
+ `SetBoundsDirty`

For the mouse functions to fire, call `Attach` from inside the derived manipulator's constructor; for example, `AttachLeftMouseDownImpl();`.

Your new manipulator ought to expose callbacks within the overridden mouse functions, letting classes deal with their own particular use cases.

**Note**
Most of the time you won't need to add new manipulators. The set that already exists covers nearly everything you'll want. For instance, the `LinearManipulators` manipulator fits a wide range of situations. That's the recommended path for most users.

### EBus Request Bus Interface

To talk to the other components in your game, call the request functions below over the EBus interface.

For more details, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

### Manipulator Manager Requests

****

| Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| RegisterManipulator | Wipes the active manipulator and tears down whatever is bound to it (such as "Remove Vertex"). | BaseManipulator& | None | No |
| UnregisterManipulator | Wipes the active manipulator and tears down whatever is bound to it (such as "Remove Vertex."). | BaseManipulator& | None | No |
| SetActiveManipulator | Replaces which manipulator is currently bound as active, or clears it to null. | BaseManipulator* | None | No |
| DeleteManipulatorBound | Removes the named manipulator bound. | RegisteredBoundId | None | No |
| SetBoundDirty | Flags a manipulator's bound as dirty so it's left out of mouse hit testing. The bound is typically rebuilt the next time it's drawn. | RegisteredBoundId | None | No |
| SetAllBoundsDirty | Flags every manipulator's bound as dirty. | None | None | No |
| UpdateBound | Refreshes a manipulator's bound, say after it has shifted or changed shape. | `ManipulatorId` `RegisteredBoundId` `BoundRequestShapeBase&` | RegisteredBoundId | No |


Prerequisites: [owning Using Manipulators context](general-case-manipulators.md).
