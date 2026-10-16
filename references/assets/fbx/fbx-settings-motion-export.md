# FBX Settings motion export: FBX Settings motion export, Export a motion

<a id="source-fbx-settings-motion-export"></a> <a id="source-fbx-settings-motion-export-1"></a> <a id="source-export-a-motion"></a>

****

| --- |
| This feature is in preview release and is subject to change.  |

A **Motion** holds keyframe-animated sequences that **Animation Editor** can sequence and blend, then apply to actors to create behaviors. The skeleton hierarchies in a motion must match those of its actor counterparts exactly.

### Export a motion

1. Drop your `.fbx` file into a subfolder of your project at `lumberyard_version\dev\your_project`.

As an alternative, use **Import** on the **File** menu in Lumberyard Editor to bring the `.fbx` file into your project by copy or move.

1. Track down the `.fbx` in **Asset Browser**.

1. Right-click that `.fbx` in **Asset Browser** and pick **Edit Settings** to bring up **FBX Settings**.

1. Inside **FBX Settings**, on the **Motions** tab, make sure the **Select root bone** property has the actor skeleton's intended root bone chosen.

A single **Motion** holds just one skeleton hierarchy and exports only the bones belonging to the chosen hierarchy.

Each **Motion** exports a lone animation sequence. When the `.fbx` carries several animation sequences, add more motions by clicking **Add another motion**.

1. Configure the properties on each motion, adding modifiers as needed. For details on **Motion** properties and modifiers, see [FBX Settings Motions tab](fbx-settings-motions-tab/motions-tab-properties.md).

1. Click the **Update** button in the bottom-right of the **FBX Settings** window. A **File progress** window appears showing asset-processing details. Click **OK** to dismiss the **File progress** window. This either creates or updates the `.assetinfo` file. **Asset Processor** then processes the `.fbx` on its own and produces the runtime `.motion` files.

1. Close the **FBX Settings** window.
**Note**
After you make changes and close **FBX Settings**, a pop-up may warn about unsaved changes. That's a known issue you can ignore.
