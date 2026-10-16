# Gestures Gem: Gestures Gem, Configuring Gesture Recognizers, Responding to Gesture Input

<a id="source-gestures-gem"></a> <a id="source-gestures-gem-1"></a> <a id="source-configuring-gesture-recognizers"></a> <a id="source-responding-to-gesture-input"></a>

Recognizing the usual gesture-style inputs is what the Gestures gem is for, covering:
+ Tap or click – Single-touch, discrete gesture
+ Drag or pan – Single-touch, continuous gesture
+ Hold or press – Single-touch, continuous gesture
+ Swipe – Single-touch, discrete gesture
+ Pinch – Multiple-touch, continuous gesture
+ Rotate – Multiple-touch, continuous gesture

Either touch or mouse input will register the single-touch gestures — tap, drag, hold, and swipe. The multiple-touch ones, pinch and rotate, depend on multi-touch hardware such as iOS or Android devices. The C++ recognition framework underneath is open for you to extend with recognizers of your own.

Illustration: Enable the Gestures gem to detect common gesture input actions. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-gestures.md)).

To enable the Gestures gem for your project, see [Add modular features and assets with Gems](../gems/add-modular-features-and-assets-with-gems.md).

**Topics**
+ [Configuring Gesture Recognizers](gestures-gem.md)
+ [Responding to Gesture Input](gestures-gem.md)

### Configuring Gesture Recognizers

Recognizers can be set up through C++ together with the **Gestures** system component over in the **System Entity Editor**. For more information, see [Configuring Advanced Settings](../projects/configuring-advanced-settings.md).

**To configure gesture recognizers**

1. Inside the Project Configurator, choose **Advanced Settings**.

1. Within the **System Entity Editor**, choose **Add Component**, then open up **Gestures**.

1. Set whatever values you like on each recognizer. To raise the **Min Clicks or Taps** for a double-press gesture, say, just enter a new figure.
Illustration: Use the System Entity Editor to manage the gesture settings. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-gestures.md)).
**Note**
Hover over a recognizer to surface its description along with the values it accepts.

1. Once your edits are in, choose **Save**.

### Responding to Gesture Input

For every recognizer the **Gestures** system component surfaces, there's a matching gesture input channel sitting on a gesture input device.

Those gesture input channels behave like any other input channel from C++, Lua, or Script Canvas. Binding them to gameplay actions is done through an **Input** component, which comes out of the [Input Management Framework](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-input.md) and [Starting Point Input](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-starting-point-input.md) gems.

To add input to an entity, see the **[Input](input.md)** component.

**Example Lua Script**
Below, a script waits for the default double-press gesture and reacts to it.

```
function GestureExample:OnActivate()
    self.inputChannelNotificationBus = InputChannelNotificationBus.Connect(self);
end

function GestureExample:OnInputChannelEvent(inputChannel)
    if (inputChannel.channelName == InputDeviceGestures.gesture_double_press) then
        -- Respond to the default double press gesture
    end
end

function GestureExample:OnDeactivate()
    if (self.inputChannelNotificationBus) then
        self.inputChannelNotificationBus:Disconnect();
    end
end
```

For more information, see [Input in Amazon Lumberyard](input-in-amazon-lumberyard/az-framework-input.md).
