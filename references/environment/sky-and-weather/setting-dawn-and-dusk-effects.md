# Setting Dawn and Dusk Effects: Setting Dawn and Dusk Effects

<a id="source-setting-dawn-and-dusk-effects"></a> <a id="source-setting-dawn-and-dusk-effects-1"></a>

You can recreate the shifting lighting produced as the sun crosses a dynamic sky. The settings you control include sunrise time, the length of dawn, sunset time, the length of dusk, the current time, and the sun's path.

**To set dawn and dusk effects**

1. From Lumberyard Editor, open **Tools**, **Other**, **Sun Trajectory Tool**.

1. In the **Sun Trajectory Tool**, set the properties and parameter values below however you need.

   | Parameter | Description |
   | --- | --- |
   | **Time of Day** | The current time. |
   | **Sun Direction** | The direction the sun rises from. |
   | **Dawn Time** | The sunrise time. |
   | **Dawn Duration** | How long lighting takes to shift from moon to sun. |
   | **Dusk Time** | The sunset time. |
   | **Dusk Duration** | How long lighting takes to shift from sun to moon. |
   | **Force sky update** | Selected, recalculates sky lighting every frame; cleared, spreads the work over several frames. |
   | **Import** | Loads settings from a saved lighting file (`.lgt`). |
   | **Export** | Saves the current settings to a lighting file (`.lgt`). |
   | **Terrain Occlusion** | Simulates indirect lighting. |
   | **Super Sampling** | Smooths hard transitions by interpolating the pixels of indirect sampling data. |

1. Close the **Sun Trajectory Tool** editor.
