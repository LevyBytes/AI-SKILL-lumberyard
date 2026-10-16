# Input in Amazon Lumberyard

<a id="source-input-in-amazon-lumberyard-lua-editor-uibuttoncomponent-uicanvasmanager-"></a> <a id="source-overview"></a> <a id="source-input-in-amazon-lumberyard"></a> <a id="source-input-in-amazon-lumberyard-1"></a> <a id="source-az-framework-input"></a> <a id="source-processing-the-input"></a> <a id="source-text-input-interfaces"></a> <a id="source-auxiliary-input-interfaces"></a> <a id="source-input-devices"></a>

Turn to this section to get familiar with game input in Amazon Lumberyard.

**Note**
For details on the **Input** component that supersedes legacy action maps, see [Input](../input.md).

What sets interactive experiences apart from every other form of entertainment is input. No matter the genre, the operating system, or the device, every game runs on some kind of player interaction with a physical input device. Input devices come in many forms, and each can put out a broad range of input data. On top of that, the path that data takes to reach an application is seldom uniform from one device or operating system to the next. Built to span operating systems and devices, Lumberyard aims to deliver independent access to input data coming from any supported device. The aim is a shared interface carrying these traits:
+ OS and device agnostic
+ Extensible
+ Efficient

On top of that, input data should carry these attributes:
+ Reachable by subscribing to the events an input device fires
+ Reachable on demand by polling an input device for its state or value
+ Free to carry a custom payload, yet costing nothing in overhead while that payload goes unused

Lumberyard's input system meets every one of these needs and supersedes the [deprecated input system].

### AZ Framework Input

AZ framework input is the name of Lumberyard's input interface. Since AZ framework already supplies abstracted interfaces for OS-specific features such as file I/O and application lifecycle management, placing the AZ framework input code there fits naturally.

Running on the `AZCore` EBus system, the AZ framework input interface declares the classes and EBuses below:
+ `InputDevice` – A base class that represents a physical input device.
+ `InputDeviceId` – A device name and device index that together uniquely identify an `InputDevice`.
+ `InputDeviceNotificationBus` – An EBus interface that subscribes to events from input devices when they connect or disconnect.
+ `InputDeviceRequestBus` – An EBus interface that queries input devices about their associated input channels or current connected state.
+ `InputChannel` – A base class that represents a specific source of input data (for example, the left mouse button). Input devices typically have multiple input channels.
+ `InputChannelId` – A name that uniquely identifies an `InputChannel`.
+ `InputChannelNotificationBus` – An EBus interface that subscribes to events from input channels when the channels are active or when their state or value changes.
+ `InputChannelRequestBus` – An EBus interface that obtains an input channel from the input channel's ID. You can then query the input channel directly for its current state or value.
+ `InputChannelEventListener` – An event monitor that inherits from `InputChannelNotificationBus` but provides additional features. Subscribers can use the additional features to receive events in priority order or filter events based on the source device or channel. Subscribers can also consume events so that the events aren't passed on to lower priority monitors.

### Processing the Input

Processing input can be as simple as inheriting from `AzFramework::InputChannelEventListener`. You're also free to set up a filter that takes events only from particular input devices or channels, then override `OnInputChannelEvent` to handle the input data.

To read the current input state directly, go through `AzFramework`::`InputChannelRequestBus` to grab an input channel's ID, then ask that input channel for its present state or value.

#### Text Input Interfaces

The interfaces below exist to handle text input. That input arrives as one complete string of UTF-8 code points, which spares you from tracking and decoding individual code units or converting between encodings.
+ `InputTextEventNotificationBus` – An EBus interface that subscribes to text events from input devices or input channels.
+ `InputTextEntryRequestBus` – An EBus interface that sends text entry requests. The requests inform input devices that the user is expecting to start or stop entering text.
+ `InputTextEventListener` – An event monitor that inherits from `InputTextNotificationBus` but provides additional features. Subscribers can use the additional features to receive events in priority order or consume events so that the events aren't passed on to lower priority monitors.

#### Auxiliary Input Interfaces

The AZ framework input auxiliary interfaces below show up only on certain input devices. Use them to read or post data tied to device activity such as vibration effects, motion sensors, or the mouse cursor.
+ `InputHapticFeedbackBus` – An EBus interface that sends haptic feedback requests to connected input devices.
+ `InputMotionSensorRequestBus` – An EBus interface that sends motion sensor requests to connected input devices.
+ `InputSystemCursorRequestBus` – An EBus interface that queries or changes the state, position, or appearance of the system cursor.

### Input Devices

Every input device class derives from `AzFramework::InputDevice`. Many instances of one class may coexist, yet each input device is pinned to a unique `InputDeviceId`.
