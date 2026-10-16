# Managing Particle Level of Detail \(LOD\)

<a id="source-managing-particle-level-of-detail-lod"></a> <a id="source-managing-particle-level-of-detail-lod-1"></a> <a id="source-level-of-detail-panel"></a> <a id="source-hide-or-display-options"></a> <a id="source-manage-lod-options"></a> <a id="source-lod-level-panel"></a>

By distance from the camera, the Level of Detail (LOD) system blends a set of particle emitters together. The payoff: you can fall back on cheaper emitters in place of costly ones that eat computation and rendering time.

**To add an LOD for a particle emitter**

1. From Lumberyard Editor, open **Tools**, **Particle Editor**.

1. Inside the **Particle Editor**, over in the **Libraries** panel, right-click an emitter.

1. Choose **Add LOD**.

An LOD is a clone of the base particle emitter and shares the same settings. The LOD also reaches every parent or child particle emitter in the hierarchy under the chosen emitter.

### Level of Detail Panel

The **Level of Detail** panel shows up once you add an LOD. It displays the level of detail you picked from the **View** menu in the **Particle Editor**.

| Option | Description |
| --- | --- |
| Blend In | The seconds an LOD spends fading in. |
| Blend Out | The seconds an LOD spends fading out. |
| Overlap | The seconds during which both LODs remain on screen, before the old one fades out and the new one fades in. |
| + Add Level of Detail | Appends an LOD whose distance is placed 10 units past the farthest existing LOD. The LOD levels you add appear beneath + Add Level of Detail. |

### Hide or Display Options

Toggle the **Level of Detail** panel's visibility through **View**, **Hide Level of Detail** inside the **Particle Editor**.

| Option | Description |
| --- | --- |
| Hide Level of Detail | Hides the LOD panel when it's visible. |
| Show Level of Detail | Shows the LOD panel when it's hidden. |

### Manage LOD Options

To work through the LOD levels in the list, open the drop-down menu on the **Level of Detail** title bar.

| Option | Description |
| --- | --- |
| Add level | Tacks an LOD level onto the end of the list. |
| Arrange | Brings up the Arrange submenu: |
| Jump to first | Selects the list's first LOD level. Doing so also grabs the topmost particle emitter and pulls it into the Attributes panel. |
| Jump to last | Selects the list's last LOD level. Doing so likewise grabs the topmost particle emitter and brings it up in the Attributes panel. |
| Remove | Drops the chosen LOD level. |
| Remove All | Drops every LOD level for the related particle emitters. |
| Close | Shuts the Level of Detail panel. |

### LOD Level Panel

Every LOD level gets its own panel in the LOD level list. These panels lay out all the relevant info for each level.

**Note**
The base particle emitter shows when the camera distance falls below the top LOD level, which makes the base particle the starting LOD level.

| Option | Description |
| --- | --- |
| Top left check box | Turns the whole level on or off. |
| LOD distance value | Sets the camera distance where this LOD level switches on. At that distance the emitter fades in toward the new LOD level while the prior one fades away. |
| Top right button | Drops the matching LOD level. |
| Particle check box | Disables this level's particle emitter; while it's disabled nothing renders. Reach for it when you want certain emitters silenced per LOD level. |
| Particle name | Clicking a particle name loads that LOD level's emitter, for the selected particle emitter, into the Attributes panel — handy for swapping the LOD level emitter. A right-click on a particle name followed by Remove strips the particle out of the LOD level, and any of its child emitters go with it. |
