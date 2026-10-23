# Multiplayer Sample: Game Controls, **Game CVars**

<a id="source-game-controls"></a> <a id="source-game-cvars"></a>

Controls for keyboards, controllers, and touch interfaces are listed in the tables below.

**Keyboard**

| Key | Action |
| --- | --- |
| WASD keys | Move the ship relative to the screen (W is always up, S is always down, and so forth). |
| Arrow left, arrow right | Rotate the ship clockwise or counterclockwise. |
| Spacebar | Fire the ship's weapon (if applicable). |
| Tab (hold) | Open the Player Stats window. |

**Controller**

| Control | Action |
| --- | --- |
| Left joystick | Move the ship in absolute terms relative to the screen. |
| Right joystick | Rotate the ship clockwise or counterclockwise. |
| Right shoulder button | Fire the ship's weapon (if applicable). |
| Back button (hold) | Open the Player Stats window. |

**Touch interface**

| Control | Action |
| --- | --- |
| Virtual joystick (left side of screen, no visual indication) | Move the ship in absolute terms relative to the screen. |
| Virtual joystick (right side of screen, no visual indication) | Rotate the ship clockwise or counterclockwise. |

**Notes**
+ The instant you start moving with either virtual joystick, the ship opens fire (if applicable).
+ You can also reach these controls with the mouse (click to touch).
+ Firing manually halts the automatic firing until your next input on one of the virtual joysticks.

### **Game CVars**

The console variables below are available for use with the game.

**`mps_AISteeringDebug`**
Determines whether the bot's debug drawing information gets drawn.

**`mps_ControllerType number`**
Sets which kind of `PlayerController` the client uses to drive the ship it's assigned. *number* can take the values shown in the following table:

| Value | Description |
| --- | --- |
| `0` | Manual control: the user steers one ship. |
| `1` | A bot plays the game. |

**`mps_DrawBucketSystem`**
Determines whether the bucket system's debug information gets drawn.

**`mps_SpawnTag`**
Sets which ship spawns for a player when that player spawns a ship. The possible values appear in the table below.

| Value | Description |
| --- | --- |
| `Random` | Picks an available ship at random. This is the default. |
| `Fighter` | Spawns a fighter. |
| `Speeder` | Spawns a speeder. |
| `Rammer` | Spawns a rammer. |

**`mps_UserName`**
Sets the name shown for the client in game elements like the scoreboard or action notifications.


Prerequisites: [owning command, object or section context](building-and-running-the-sample.md).
