# Input In Amazon Lumberyard, Lua Editor, Uibuttoncomponent, Uicanvasmanager ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Input in Amazon Lumberyard; Lua Editor; UIButtonComponent; UICanvasManager; UICheckboxComponent.

## Input in Amazon Lumberyard

### Input in Amazon Lumberyard

Turn to this section to get familiar with game input in Amazon Lumberyard.

**Note**
For details on the **Input** component that supersedes legacy action maps, see [Input](component-input.md).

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

#### Input Devices Included in Lumberyard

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

Build and wire up new input device types by inheriting from `AzFramework::InputDevice` and creating or destroying instances of your new class as needed. For examples, see [Configuring your Project for Virtual Reality](virtual-reality-configuring.md), which defines and creates new input device types that inherit from `AzFramework::InputDevice`. You'll find their code at the Lumberyard directory locations `\dev\Gems\Oculus` and `\dev\Gems\OpenVR`, respectively.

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

The channel implementations below ship with Lumberyard and back the devices covered in the [Input Devices](#input-intro-devices) section. They are equally available for any new input devices you build.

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

## Lua Editor

### Lua Editor

****

| --- |
| This is a [preview] feature and may still change.  |

The Lumberyard Lua Editor (Lua IDE) gives you a friendly integrated development environment (IDE) for writing, debugging, and editing the Lua scripts behind a new or expanded game. Although Lua Editor runs on its own, you can also launch it straight from Lumberyard Editor by way of the Tools menu.

### Tutorial: Using Lua Editor for Debugging with Lumberyard Editor

Walking through this tutorial, you build a sample level in the **SamplesProject** project, place a component entity carrying a Lua script component, then open that script in Lua Editor and try out a few debugging steps on it.

**Debugging Lua scripts using Lua Editor**

1. Using Project Configurator, make **SamplesProject** your default project.

1. Within Lumberyard Editor, start a fresh level by doing *one* of these:
   + From the **Welcome to Lumberyard Editor** window, choose **New level**
   + Choose **File**, then **New**
   + Hit **Ctrl+N**

1. Name the level in the **New Level** dialog box, then choose **OK**.

1. Within **Asset Browser**, open up **SamplesProject**, **Objects**, and **SamplesAssets**.

1. Pull **mover_display_smooth.cgf** onto the perspective viewport.

1. Over in **Entity Inspector**, choose **Add Component**, followed by **Scripting**, **Lua Script**.

1. Find the **Lua Script** component inside the **Entity Inspector** window, then choose the **Pick Lua Script** button sitting beside the empty **Script** field.

1. Within the **Pick Lua Script** window, open up **SamplesProject**, **Scripts**, and **Components**.

1. Choose **ConstantRotation.lua**, then choose **OK**.

1. Inside the **Lua Script** component, choose the **Open in Lua Editor** button so that Lua Editor launches.

Since the debugging features run over network sockets, you have to connect Lua Editor to whatever target is running the script before debugging can begin. For this tutorial, the target you connect to is Lumberyard Editor.
**Note**
The connection is handled through [GridHub](gridhub-intro.md), Lumberyard's central hub for debugging connections. GridHub launches on its own whenever Lua Editor starts, and it has to keep running in the background so that Lua Editor can locate targets to connect to.

1. On the Lua Editor toolbar, choose **Target: None**, then choose **Editor(*ID*)** so that Lumberyard Editor becomes the target.
**Note**
For the next handful of steps, you might have to widen the Lua Editor window before the toolbar buttons are visible.

1. On the Lua Editor toolbar, keep **Context** on its **Default** value for the debugging context. That default suits debugging component entity scripts, which is exactly what this tutorial uses. The **Cry** context choice is meant for debugging legacy scripts, such as those tied to Cry entities or the Game SDK.

1. Once Lua Editor and Lumberyard Editor are connected, the **Debugging** icon goes green:

Choose **Classes** under **Class Reference** to list the Lua libraries that are available. The same works for **EBuses** and **Globals**.
**Note**
Only the default context and component entity scripts have the class reference feature active. It stays inactive in the Cry context, which is kept purely for backward compatibility.

Once connected, you can halt a script's execution wherever you place breakpoints.

1. On the Lua Editor toolbar, choose the **Breakpoints** icon to bring up the **Breakpoints** window.

1. Within Lua Editor, click whichever line numbers you want inside the `constantrotation.lua` script, dropping a breakpoint at each. As you place them, every breakpoint's line number and script path appears in the **Breakpoints** window.

1. Within Lumberyard Editor, hit **Ctrl+G** to launch the game, or choose the **Simulate** icon beneath the viewport to turn on game simulation and run scripts. Lua Editor comes up with a yellow marker resting on the first breakpoint it reaches.

Once execution stops at a breakpoint, the **Lua Locals**, **Stack**, and **Watched Variables** panes have more to show.

1. Choose the **Stack** icon to bring up the **Stack** window.

1. Choose the **Lua Locals** icon to list the local Lua variables.

1. Choose the **Watched Variables** icon to open the **Watched Variables** window, where you name the variables you want to watch.

1. Tap **F11** a few times to walk through the code. Watch how the **Stack**, **Lua Locals**, and **Watched Variables** windows update.
**Tip**
If it helps, float or dock any of these windows.

1. Choose **Debugging** to detach from the debugger.

1. Within Lumberyard Editor, hit **Esc** so the game stops.

### Options Available While Debugging

This table lists the options you commonly reach for while debugging.

****

| **Icon** | **Action** | **Keyboard Shortcut** | **Description** |
| --- | --- | --- | --- |
|  | Run in Editor | Alt+F5 | Runs inside Lumberyard Editor. |
|  | Run on Target | Ctrl+F5 | Pushes the script over to the connected target and runs it there. |
|  | Run/Continue | F5 | Starts the current script, or resumes it. |
|  | Step Into | F11 | Drops into the function being called on this line. |
|  | Step Out | Shift+F11 | Leaves the function currently being executed. |
|  | Step Over | F10 | Passes over the function being called on this line. |
|  | Toggle Breakpoint | F9 | Switches a breakpoint on this line on or off. |

### Maintaining Separate Search Results

Beyond the ordinary search, the **Find** feature can keep the results of four separate searches apart.

**To maintain separate search results**

1. Choose the **Find** icon or hit **Ctrl+F** to run searches across the file that is currently open, or across every open file.

1. Ahead of running a search, pick **Find 1**, **Find 2**, **Find 3**, or **Find 4** to set which window the results land in. The four tabbed windows let you hold four sets of search results apart from each other. Results already shown in the other windows stay put.

1. Jump straight to the code line where a result was found by double-clicking that line in the search results.
**Note**
Within Lua Editor Preview, the line number in the **Find Results** window is off by one from the line number in the script pane.
**Tip**
If it suits you, the **Find Results** window can also be docked or floated.

### Editing

Several scripts can be open in Lua Editor at once, each in its own editor tab. On top of the usual text-editing tools, the editor adds features that come in handy when editing source code.

This table lists the options you have while editing and debugging.

****

| **Action** | **Keyboard Shortcut** |
| --- | --- |
| Comment selected block | Ctrl+K |
| Copy | Ctrl+C |
| Cut | Ctrl+X |
| Find | Ctrl+F |
| Find in open files | Ctrl+Shift+F |
| Find next | F3 |
| Fold source functions | Alt+0 |
| Go to line | Ctrl+G |
| Paste | Ctrl+V |
| Quick find local | Ctrl+F3 |
| Quick find local reverse | Ctrl+Shift+F3 |
| Redo | Ctrl+Y |
| Replace | Ctrl+R |
| Replace in open files | Ctrl+Shift+R |
| Select all | Ctrl+A |
| Select to brace¹ | Ctrl+Shift+] |
| Transpose lines down | Ctrl+Shift+Down Arrow |
| Transpose lines up | Ctrl+Shift+Up Arrow |
| Uncomment selected block | Ctrl+Shift+K |
| Undo | Ctrl+Z |
| Unfold source functions | Alt+Shift+0 |

¹ Select to brace picks out the block sitting between a pair of braces. To use it, first put the cursor right beside the block's opening or closing brace.

### Perforce Integration

Lua Editor ships with Perforce integration. Opening a file out of your Perforce environment makes Lua Editor report that file's status at the upper right of the text editing window.

The **Source Control** menu provides **Check Out/Check In** functionality.

## UIButtonComponent

### UIButtonComponent

A button component lets you give an element button-like behavior.

### UiButtonBus

Handles messages for the `UiButtonComponent`.

### GetOnClickActionName

Hands back the action that fires when the button is released.

**Syntax**

```
AZStd::string UiButtonBus::GetOnClickActionName()
```

### SetOnClickActionName

Defines the action that fires when the button is released.

**Syntax**

```
void UiButtonBus::SetOnClickActionName(const AZStd::string& actionName)
```

### UiButtonNotificationBus

Handles notifications for the `UiButtonComponent`.

### OnButtonClick

Happens once a button gets clicked.

**Syntax**

```
void OnButtonClick()
```

## UICanvasManager

### UICanvasManager

Holds the routines for loading, unloading, and finding UI canvases.

### UiCanvasManagerBus

Handles messages for the `UiCanvasManager` component.

### FindLoadedCanvasByPathName

Hands back the entity ID of the loaded canvas whose canvas pathname matches the one given.

**Syntax**

```
AZ::EntityId FindLoadedCanvasByPathName(const AZStd::string& canvasPathname)
```

### LoadCanvas

Loads a canvas and hands back the loaded canvas's entity ID.

**Syntax**

```
AZ::EntityId LoadCanvas(const AZStd::string& canvasPathname)
```

### UnloadCanvas

Unloads a UI canvas.

**Syntax**

```
void UnloadCanvas(AZ::EntityId canvasEntityId)
```

## UICheckboxComponent

### UICheckboxComponent

This component lets you build a UI check box in Amazon Lumberyard.

### UiCheckboxBus

Handles messages for the `UiCheckboxComponent`.

### GetChangedActionName

Hands back the action that fires whenever the check box value changes.

**Syntax**

```
AZStd::string & GetChangedActionName()
```

### GetCheckedEntity

Hands back the child element displayed while the check box is selected.

**Syntax**

```
AZ::EntityId GetCheckedEntity()
```

### GetState

Hands back the check box's state. True when selected; false otherwise.

**Syntax**

```
bool GetState()
```

### GetTurnOffActionName

Hands back the action that fires when the check box is cleared.

**Syntax**

```
const AZStd::string & GetTurnOffActionName()
```

### GetTurnOnActionName

Hands back the name of the action that fires when the check box gets selected.

**Syntax**

```
const AZStd::string& GetTurnOnActionName()
```

### GetUncheckedEntity

Hands back the child element displayed while the check box is cleared.

**Syntax**

```
AZ::EntityId GetUncheckedEntity()
```

### SetChangedActionName

Defines the action that fires whenever the check box value changes.

**Syntax**

```
void SetChangedActionName(const AZStd::string& actionName)
```

### SetCheckedEntity

Defines the child element to display while the check box is selected.

**Syntax**

```
void SetCheckedEntity(AZ::EntityId entityId)
```

### SetState

Defines the check box's state. True when selected; false otherwise.

**Syntax**

```
void SetState(bool checked)
```

### SetTurnOffActionName

Defines the action that fires when the check box is cleared.

**Syntax**

```
void SetTurnOffActionName(const AZStd::string & actionName)
```

### SetTurnOnActionName

Defines the action that fires when the check box gets selected.

**Syntax**

```
void SetTurnOnActionName(const AZStd::string & actionName)
```

### SetUncheckedEntity

Defines the child element to display while the check box is cleared.

**Syntax**

```
void SetUncheckedEntity(AZ::EntityId entityId)
```

### ToggleState

Flips the check box's state.

**Syntax**

```
bool ToggleState()
```

### UiCheckboxNotificationBus

Handles notifications for the `UiCheckboxComponent`.

### OnCheckboxStateChange

Signals that the check box's state has changed.

**Syntax**

```
void OnCheckboxStateChange(bool checked)
```
