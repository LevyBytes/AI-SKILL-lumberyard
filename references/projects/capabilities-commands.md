# Capabilities Commands: Capabilities Commands

<a id="source-capabilities-commands"></a> <a id="source-capabilities-commands-1"></a>

The commands below let you create and adjust Lumberyard capabilities.

**list**
Shows every Lumberyard capability.

```
lmbr capabilities list
```

**create**
Makes a new Lumberyard capability. Supply the ID, description, and tooltip.

```
lmbr capabilities create new_capability_name "This is the description." "This is the tooltip."
```
These extra arguments are also available:
+ `-help (bool)`: Shows help text for the commands and options on offer.
+ `-tag (list)`: String tags tied to the capability.
+ `-default (bool)`: True when the capability is a default; otherwise false.
+ `-enable (bool)`: True to switch the capability on immediately.

**disable**
Turns off a Lumberyard capability.

```
lmbr capabilities disable lumberyard_capability
```

**enable**
Turns on a Lumberyard capability.

```
lmbr capabilities enable lumberyard_capability
```

**istagset**
Checks whether the tag is set among the enabled capabilities.

```
lmbr capabilities istagset tag_of_capability_to_check
```
