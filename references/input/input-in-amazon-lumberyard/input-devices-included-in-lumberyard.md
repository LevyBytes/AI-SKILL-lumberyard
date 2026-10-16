# Input in Amazon Lumberyard

<a id="source-input-devices-included-in-lumberyard"></a> <a id="source-creating-input-devices"></a> <a id="source-input-channels"></a> <a id="source-creating-input-channels"></a> <a id="source-input-channels-included-in-lumberyard"></a>

The base class is meant to be inherited from so you can build new kinds of input devices. That said, Lumberyard ships with implementations for these devices already:

****

| Device Type | Supported Operating Systems |
| --- | --- |
| Mouse | Windows, macOS |
| Keyboard | Windows and macOS |
| Gamepad | Windows, macOS, iOS, Android, consoles |
| Touch | iOS, Android |
| Motion | iOS, Android |
| Virtual keyboard | iOS, Android, consoles |
| Virtual reality controller | Oculus, OpenVR |

The `AzFramework::InputSystemComponent` manages this core group of input devices. Through that component you can configure which input devices, and how many, your application spins up at startup.

#### Creating Input Devices

Build and wire up new input device types by inheriting from `AzFramework::InputDevice` and creating or destroying instances of your new class as needed. For examples, see [Configuring your Project for Virtual Reality](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/virtual-reality-configuring.md), which defines and creates new input device types that inherit from `AzFramework::InputDevice`. You'll find their code at the Lumberyard directory locations `\dev\Gems\Oculus` and `\dev\Gems\OpenVR`, respectively.

How each input device is implemented varies with the device type and operating system. Even so, nearly all devices follow a comparable pattern: they tap an OS-specific API to pull raw input data each frame, then refresh all of that device's associated input channels to match.

To keep input timing consistent, rely solely on your device's `TickInput` function when refreshing input channel values. That guarantees every frame hands off its input events on the same schedule.

The right technique depends on how your input device receives the raw, operating-system-specific data, so you may need one of these approaches:
+ Poll the underlying input API every time your device's `TickInput` function runs. The `InputDeviceGamepad` implementations under `\dev\Code\Framework\AzFramework\AzFramework\Input\Devices\Gamepad` show this in practice.
+ Buffer or coalesce input arriving from the application's main message loop, holding it until `TickInput` is next invoked. `InputDeviceMouse` in `\dev\Code\Framework\AzFramework\AzFramework\Input\Devices\Mouse` demonstrates this.
+ When no raw input reaches the main thread, make sure channel updates happen in a thread-safe way. `InputDeviceTouchAndroid` under `\dev\Code\Framework\AzFramework\AzFramework\Input\Devices\Touch` is an example.

### Input Channels

A single input device may expose several input channels. Every channel is a distinct stream of input data tagged with its own `InputChannelId`.

For event broadcasting, input channels rely on `AzFramework::InputChannelNotificationBus::OnInputChannelEvent`. Whenever a channel's state or value shifts between frames, or while it stays active or held, it emits an event. You can also reach channels directly and poll them whenever you need their present state and value.

#### Creating Input Channels

Just as you would with the `AzFramework::InputDevice` base class, deriving from `AzFramework::InputChannel` lets you build new kinds of input data sources.

#### Input Channels Included in Lumberyard

The channel implementations below ship with Lumberyard and back the devices covered in the [Input Devices](az-framework-input.md) section. They are equally available for any new input devices you build.

****

| Input Channel | Example Use |
| --- | --- |
| InputChannelAnalog | Gamepad trigger |
| InputChannelAnalogWithPosition2D | Touch with pressure at a position |
| InputChannelAxis1D | Gamepad thumbstick x or y |
| InputChannelAxis2D | Gamepad thumbstick x and y together |
| InputChannelAxis3D | Motion sensor acceleration, rotation, or magnetic field |
| InputChannelDelta | Mouse wheel |
| InputChannelDeltaWithSharedPosition2D | Mouse movement |
| InputChannelDigital | Gamepad button or keyboard key |
| InputChannelDigitalWithPosition2D | Touch without pressure at a position |
| InputChannelDigitalWithSharedPosition2D | Mouse button at a position |
| InputChannelQuaternion | Motion sensor orientation |


Prerequisites: [owning section or bus context](az-framework-input.md).
