# Starter Game Sample

<a id="source-starter-game-sample-woodland-asset-package-legacy-samples-project-using-lumberyard-sample-projects-and-levels-"></a> <a id="source-overview"></a> <a id="source-starter-game-sample"></a> <a id="source-starter-game-sample-1"></a>

Reach for the Starter Game sample when you want to watch Lumberyard's various systems cooperate to form a game. It's a compact third-person title assembled on top of Lumberyard's component entity system. Beyond component entities, the sample puts bipedal locomotion, the Dynamic Vegetation system, the Script Canvas visual scripting system, and PhysX-driven physics on display, among other features. The character you control is Valena, a human stranded after crash-landing on a faraway planet; she roams the world while fending off the enemy robots that have taken it over.

Illustration: Starter Game sample for Lumberyard. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-level-starter-game.md)).

Starter Game ships inside the Lumberyard installation package. PC and the supported consoles can run it, but MacOS and mobile devices are not covered.

To make them easy to drop into your own projects, every reusable asset and script has been organized into the Asset Gems below, which live under `dev\Gems\StarterGame`:
+ Starter Game Audio
+ Starter Game Characters (includes animations)
+ Starter Game Environment
+ Starter Game User Interface
+ Starter Game Weapons

**To run the Starter Game sample**

1. Make Starter Game the active default project:

1. Launch the Project Configurator from its desktop icon with a double-click.

1. Within the Project Configurator, pick **Starter Game**.

1. Hit **Set as default**, then close the Project Configurator.

1. Start Lumberyard Editor.

1. When the **Welcome to Lumberyard Editor** dialog box appears, pick **Open level**.

1. Inside the **Open a Level** dialog box, browse to the **Game** folder, highlight the **SinglePlayer** level, and click **Open**.

1. Kick off the game with **Ctrl+G**.

1. Use the following keyboard keys and mouse controls:

   | Input | Function |
   | --- | --- |
   | **W**, **A**, **S**, **D** | Moves Valena parallel or perpendicular to the camera. |
   | **Shift** | Hold to walk instead of run. |
   | **Spacebar** | Jumps. |
   | Mouse | Orbits the camera. |
   | Primary mouse button | Fires the weapon. |
   | Secondary mouse button | Aims the weapon. |
   | **Esc** | Leaves the game. |

Should Valena die while you're testing Starter Game in the editor, hit **Esc** to leave the game.
**Note**
While you're in gameplay mode, tapping the tilde (**~**) key flips the viewport's debugging readout on or off. See [Using Console Debug Views](../debugging/debugging-issues/crash-logging.md) for the details.
