# LensFlareComponentRequestBus: LensFlareComponentRequestBus, SetLensFlareState, TurnOnLensFlare, TurnOffLensFlare, ToggleLensFlare

<a id="source-lensflarecomponentrequestbus"></a> <a id="source-setlensflarestate"></a> <a id="source-turnonlensflare"></a> <a id="source-turnofflensflare"></a> <a id="source-togglelensflare"></a>

This EBus interface deals with messages handled by the Lens Flare component.

### SetLensFlareState

Drives the state of the lens flare.

**Syntax**

```
void SetLensFlareState(State state)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| state | State | Pass On to switch the lens flare on; pass Off to switch it off. |

### TurnOnLensFlare

Switches the lens flare on.

**Syntax**

```
void TurnOnLensFlare()
```

### TurnOffLensFlare

Switches the lens flare off.

**Syntax**

```
void TurnOffLensFlare()
```

### ToggleLensFlare

Flips the lens flare between on and off.

**Syntax**

```
void ToggleLensFlare()
```
