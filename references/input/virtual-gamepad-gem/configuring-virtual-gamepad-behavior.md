# Virtual Gamepad Gem: Virtual Gamepad Gem, Configuring Virtual Gamepad Behavior, Virtual Gamepad Component Properties

<a id="source-virtual-gamepad-gem"></a> <a id="source-virtual-gamepad-gem-1"></a> <a id="source-configuring-virtual-gamepad-behavior"></a> <a id="source-virtual-gamepad-component-properties"></a>

The Virtual Gamepad gem gives your game's UI touch-screen controls on mobile devices. Once it's enabled, you can drop the virtual gamepad components into your game's UI from the **UI Editor**.

**Topics**
+ [Configuring Virtual Gamepad Behavior](configuring-virtual-gamepad-behavior.md)
+ [Virtual Gamepad Component Properties](configuring-virtual-gamepad-behavior.md)
+ [Displaying the Virtual Gamepad at Runtime](displaying-the-virtual-gamepad-at-runtime.md)

Bundled with the gem is a sample UI canvas you can either tailor to your own game or treat as a starting reference for a new one. To inspect this canvas in the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), open `Gems\VirtualGamepad\Assets\UI\Canvases\VirtualGamepad\VirtualGamepad.uicanvas`.

Nothing caps how many active UI canvases may hold virtual gamepad components, so you can build as many virtual gamepad canvases as your situations call for — even several at once. You might, for instance, present a separate UI canvas on each half of the virtual gamepad.

**Example**
For a hands-on look at the Virtual Gamepad gem, launch the [Advanced_RinLocomotion Sample](../../animation/advanced-rin-locomotion-sample.md) level out of the [Samples Project](../../samples/samples-project.md) on a touch-screen-capable device.

Illustration: Provide your game with touch screen capabilities when played on a mobile device. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-virtualgamepad.md)).

Reshaping the virtual gamepad's look and layout is a matter of building a new UI canvas or editing an existing one. For more on working with UI Canvases, see [Working with UI Canvases](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-creating-canvases.md).

### Configuring Virtual Gamepad Behavior

The virtual gamepad's behavior is set up inside the **UI Editor**.

**To configure virtual gamepad behavior**

1. In the **UI Editor**, drop the [UI components](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components.md) **VirtualGamepadButton** and **VirtualGamepadThumbStick** onto the UI canvas.

1. For each component, pick an **Input Channel**.

Illustration: Input Channel selection for the VirtualGamepadButton ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-virtualgamepad.md)).

For more on input within Lumberyard, see [Input in Amazon Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/input-intro.md).

To change which virtual gamepad input channels are on offer, edit the virtual gamepad's system component through the Project Configurator. See [Configuring Advanced Settings](../../setup/customizing-lumberyard-setup-assistant/sdk-fields.md) for more.

Illustration: Use the Project Configurator to modify the list of available virtual gamepad input channels. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-virtualgamepad.md)).

### Virtual Gamepad Component Properties

Two components ship with the Virtual Gamepad gem for shaping input in your mobile games:

****VirtualGamepadButton****
**VirtualGamepadButton** carries a single property, **Input Channel**. Pick the input you want.

Illustration: Input Channel selection for the VirtualGamepadButton. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-virtualgamepad.md)).

****VirtualGamepadThumbstick****
**VirtualGamepadThumbstick** carries these properties:

Illustration: VirutalGamepadThumbStick component properties ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-virtualgamepad.md)).

| Property | Description |
| --- | --- |
| **Input Channel** | The input channel this control updates when the user touches it. |
| **Thumb Stick Image Centre** | Child element placed at the center of the virtual thumbstick. |
| **Thumb Stick Image Radial** | Child element placed under the user's finger while the thumbstick is active; its position is always clamped to the radial edge of the center image. |
| **Centre When Pressed** | When selected, pressing recenters the virtual thumbstick. |
| **Adjust Position While Pressed** | When selected, the active thumbstick follows the player's finger once it moves past the thumbstick radius. |
