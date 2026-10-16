# Lens Flare: Lens Flare, Lens Flare Component Properties, EBus Request Bus Interface

<a id="source-lens-flare"></a> <a id="source-lens-flare-1"></a> <a id="source-lens-flare-component-properties"></a> <a id="source-ebus-request-bus-interface"></a>

Placing a lens flare onto an entity is what the **Lens Flare** component is for.

### Lens Flare Component Properties

These are the properties exposed by the **Lens Flare** component:

**Visible**
When checked, the lens flare is shown.

**Library**
Pick a lens flare library created in the **Lens Flare** editor.

**Lens flare**
Choose one of the flares offered by the selected lens flare library.Flare Settings

**Minimum spec**
The lowest spec level at which this lens flare turns on.
Default: Low

**FOV**
Degrees of field of view (FOV) surrounding the lens flare. Set this to **360** degrees so the flare can be seen from every angle.
Default: 360

**Size**
How large the lens flare is.

**Attach to sun**
When checked, ties the lens flare to the sun rather than to the entity.

**Ignore vis areas**
When checked, the lens flare disregards vis areas.

**Indoor only**
When checked, the lens flare draws only when indoors.

**On initially**
When checked, the lens flare is already lit at scene start.

**View distance multiplier**
Tune the farthest view distance. As an example, **1.0** keeps the default while **1.1** extends it by 10% past the default.Color Settings

**Tint**
The lens flare's color.

**Tint [alpha]**
An alpha channel value controlling how transparent the flare is.

**Brightness**
How bright the lens flare is.Animation

**Sync with light**
When checked, borrows the animation settings from the supplied light. Pick the light entity using the **Light** setting.

**Light**
Shown once **Sync with light** is enabled. With the picker (the hand icon), choose the light component whose animation settings you want to match.

**Style**
The light animation curve ID (style) matching the values found in `Light.cfx`.

**Speed**
A factor multiplied against the base animation rate.

**Phase**
Where the animation begins, from **0** to **1**. A value of **0.1** starts 10% into the animation.

### EBus Request Bus Interface

To talk to the other components in your game, call the request function below over the EBus interface.

To read more about the Event Bus (EBus) interface, refer to [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).
+ **SetLensFlareState** (`On` or `Off`) – Switches the lens flare on or off.
+ **TurnOnLensFlare** – Switches the lens flare on.
+ **TurnOffLensFlare** – Switches the lens flare off.
+ **ToggleLensFlare** – Flips the lens flare state (`on` to `off`, or `off` to `on`).
