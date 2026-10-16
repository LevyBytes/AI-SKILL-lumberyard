# Virtual Gamepad Gem: Displaying the Virtual Gamepad at Runtime

<a id="source-displaying-the-virtual-gamepad-at-runtime"></a>

To bring the virtual gamepad up at runtime, write instructions that load its UI canvas. That can be done in C++, Lua, or Script Canvas. See [UICanvasManager](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lua-scripting-ces-api-ui-uicanvasmanager.md) and [UICanvasComponent](../../ui/canvas/uicanvas-component.md) for more.

In the Lua sample below, a virtual gamepad UI canvas is shown whenever touch-screen support is present.

```
local touchDevice =
    InputDeviceRequestBus.Event.GetInputDevice(InputDeviceId(InputDeviceTouch.name))
if (touchDevice and touchDevice:IsSupported()) then
    self.virtualGamepadCanvasId = UiCanvasManagerBus.Broadcast.LoadCanvas("UI/Canvases/VirtualGamepad/virtualgamepad.uicanvas");
end
```

This next Lua sample tests for a connected physical gamepad and, if it finds one, disables the virtual gamepad.

```
local gamepadDevice =
    InputDeviceRequestBus.Event.GetInputDevice(InputDeviceId(InputDeviceGamepad.name))
if (gamepadDevice and gamepadDevice:IsConnected()) then
    UiCanvasBus.Event.SetEnabled(self.virtualGamepadCanvasId, false);
end
```

The Lua script below switches the virtual gamepad back on when a physical gamepad is unplugged and off again when one is plugged in.

A working copy of this Lua script lives in the `lumberyard_version\dev\SamplesProject\AnimationSamples\Advanced_RinLocomotion\Scripts\Advanced_RinLocomotion.lua` file.

```
function Example:OnActivate()
    self.inputDeviceNotificationBus = InputDeviceNotificationBus.Connect(self);
end

function Example:OnInputDeviceConnectedEvent(inputDevice)
    if (inputDevice.deviceName == InputDeviceGamepad.name) then
        UiCanvasBus.Event.SetEnabled(self.virtualGamepadCanvasId, false);
    end
end

function Example:OnInputDeviceDisonnectedEvent(inputDevice)
    if (inputDevice.deviceName == InputDeviceGamepad.name) then
        UiCanvasBus.Event.SetEnabled(self.virtualGamepadCanvasId, true);
    end
end

function Example:OnDeactivate()
    if (self.inputDeviceNotificationBus) then
        self.inputDeviceNotificationBus:Disconnect();
    end
end
```

Prerequisites: [owning Virtual Gamepad Gem context](configuring-virtual-gamepad-behavior.md).
