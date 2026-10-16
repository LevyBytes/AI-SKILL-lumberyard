# Input: Input, Input Component Ebus Interface, Instantiating A Slice, Working With Component Entities ..., Overview, Input, Input Properties

<a id="source-input-input-component-ebus-interface-instantiating-a-slice-working-with-component-entities-"></a> <a id="source-overview"></a> <a id="source-input"></a> <a id="source-input-1"></a> <a id="source-input-properties"></a>

Binding raw input to events in your game is what the **Input** component lets you do. The **Input** component points at an `.inputbindings` file, which ties a collection of inputs (coming from a mouse, keyboard, game controller, and the like) to an event.

For instance, you could attach the **Input** component to an entity and state inside the `.inputbindings` file that pressing the keyboard spacebar makes the entity rotate.

**Note**
Working with inputs depends on enabling the [Input Management Framework](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-input.md) gem along with the [Starting Point Input](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-starting-point-input.md) gem. For details, see [Add modular features and assets with Gems](../gems/add-modular-features-and-assets-with-gems.md).

**Topics**
+ [Input Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-input.md#component-input-configuration-properties)
+ [Working with the Input Component](working-with-the-input-component/creating-an-input-to-event-binding-asset.md)
+ [Input Component EBus Interface](input-component-ebus-interface/input-event-notification-bus.md)

### Input Properties

![]

These are the properties on the **Input** component.

****

| Name | Description |
| --- | --- |
| Input to event bindings | Points at an `.inputbindings` file that lays out the bindings of raw input to events. |
| Input contexts | A string naming the valid context(s) for the `.inputbindings` file.  The default context is an empty string `""`. It goes active either when something deliberately puts it at the very top of the context stack, or whenever that stack has been left empty.  Use this parameter to set which context asset binding the component has available. It comes in handy when you want the component to flip between different input events. For a worked example of contexts, see [Input Request Bus](input-component-ebus-interface/input-request-bus.md).  No input event bus (EBus) messages get generated while the **Console** window stays open. |
