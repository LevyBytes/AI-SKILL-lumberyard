# Step 4 Add Shortcuts For Component Mode, Tips For Working With Component Mode, Amazon Lumberyard Asset List Comparison Operations

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Step 4: Add Shortcuts for Component Mode; Tips for Working with Component Mode; Amazon Lumberyard Asset List Comparison Operations.

## Step 4: Add Shortcuts for Component Mode

### Step 4: Add Shortcuts for Component Mode

The procedure that follows builds shortcuts geared to whichever component you're currently editing. Suppose you're editing a **Spline** component and want faster vertex handling — you could wire up **Ctrl**+**D** to duplicate a point or **Delete** to remove one. Putting shortcuts in place calls for these code edits:
+ `EditorBaseComponentMode` exposes an extra function on its interface for you to override, called `PopulateActionsImpl`.

```
  AZStd::vector<AzToolsFramework::ActionOverride> PopulateActionsImpl() override;
  ```
+ A call to `PopulateActionsImpl` returns a vector of the actions Component Mode makes available to you. Out of the box you always get the shortcuts below, and these can't be changed:
  + **Ctrl**+**S** – Save
  + **Ctrl**+**Z** – Undo
  + **Ctrl**+**Shift**+**Z** – Redo
  + **Esc** – Leave Component Mode

**To create shortcuts for Component Mode**

1. Within the `EditorPointLightComponentMode.cpp` file, assemble an `ActionOverride` struct, leaning on the chained `Set` methods to keep it readable. The crucial part of this edit is a unique identifier, written as a reverse URL: `com.company.action.component.type`.

```
   static const AZ::Crc32 s_resetPointLight = AZ_CRC("com.amazon.action.pointlight.reset") ;
   ```

1. Choose the shortcut to bind, then give it a name and a description so it turns up in the **Edit** menu.

```
   .SetKeySequence(QKeySequence(Qt::Key_R))
   .SetTitle("Reset")
   .SetTip("Reset all Point Light State")
   .SetEntityComponentIdPair(AZ::EntityComponentIdPair(GetEntityId(), GetComponentId()))
   ```
**Note**
Supply the entity and component ID this action maps to, and finally the event or callback to be run.

1. So the action can be undone, open an undo batch and tag the entity as *dirty*.

```
   // Ensure that we record undo command for reset
   AzToolsFramework::ScopedUndoBatch undoBatch("Reset Point Light");
   AzToolsFramework::ScopedUndoBatch::MarkEntityDirty(entityId);
   ```

1. The entity's current state and its next state get compared, and any mismatch logs the undo action. Chain the `undoBatch` function with a run of calls that reset the component's state, then refresh and reposition any manipulators so they line up accurately with the component's state.

```
   /// Other set functions to return state to default...

// refresh manipulators
   Refresh();

// ensure property grid values are refreshed
   AzToolsFramework::ToolsApplicationNotificationBus::Broadcast(
       &AzToolsFramework::ToolsApplicationNotificationBus::Events::InvalidatePropertyDisplay,
       AzToolsFramework::Refresh_Values);
   ```

1. Save your file.

**Example EditorPointLightComponentMode.cpp**
Further actions are fair game as well — a shortcut that resets every property on the component, like the one below, for instance.

```
static const AZ::Crc32 s_resetPointLight = AZ_CRC("com.amazon.action.pointlight.reset") ;

AZStd::vector<AzToolsFramework::ActionOverride> EditorPointLightComponentMode::PopulateActionsImpl()
{
   return AZStd::vector<AzToolsFramework::ActionOverride>
   {
       AzToolsFramework::ActionOverride()
        .SetUri(s_resetPointLight)
        .SetKeySequence(QKeySequence(Qt::Key_R))
        .SetTitle("Reset")
        .SetTip("Reset all Point Light State")
        .SetEntityComponentIdPair(AZ::EntityComponentIdPair(GetEntityId(), GetComponentId()))
        .SetCallback([this]()
        {
            const AZ::EntityId entityId = GetEntityId();

// ensure we record undo command for reset
            AzToolsFramework::ScopedUndoBatch undoBatch("Reset Point Light");
            AzToolsFramework::ScopedUndoBatch::MarkEntityDirty(entityId);

EditorLightComponentRequestBus::Event(
                entityId, &EditorLightComponentRequests::SetPointMaxDistance, 1.0f);

/// other set functions to return state to default...

// refresh manipulators
            Refresh();

// ensure property grid values are refreshed
            AzToolsFramework::ToolsApplicationNotificationBus::Broadcast(
                &AzToolsFramework::ToolsApplicationNotificationBus::Events::InvalidatePropertyDisplay,
                AzToolsFramework::Refresh_Values);
        })
   };
}
```

## Tips for Working with Component Mode

### Tips for Working with Component Mode

What follows are a few pointers on wiring a Component Mode into a component of yours.

### Additional Input Handling

Should you want mouse events handled in some particular way (beyond what manipulators give you, say), override `HandleMouseInteraction` — it lives on the `EditorBaseComponentMode` class, which the `ComponentModeRequestBus` declares.

Each time a mouse event occurs, the `HandleMouseInteraction` function fires. Passed in as its argument, the `MouseInteractionEvent` holds details like the mouse pick ray, the screen-space position, and which buttons and modifier keys are down.

```
// EditorBaseComponentMode
void Refresh() override;
bool HandleMouseInteraction(
    const AzToolsFramework::ViewportInteraction::MouseInteractionEvent& mouseInteraction) override;
```

### Additional Drawing

To add extra debug drawing during Component Mode, implement `AzFramework::EntityDebugDisplayEventBus` and then override `DisplayEntityViewport`. Don't forget to connect the `EntityDebugDisplayEventBus` in the Component Mode constructor and to disconnect it in the destructor.

That's useful whenever you need supplementary drawing for an entity and its components.

**Note**
Since `EntityId` is the only thing the `EntityDebugDisplayEventBus` is addressed by, you may run into trouble when a single entity hosts several components of the same type.

Here's an example of the `.h` file.

```
// EditorPointLightComponentMode.h
// AzFramework::EntityDebugDisplayEventBus
void DisplayEntityViewport(
    const AzFramework::ViewportInfo& viewportInfo,
    AzFramework::DebugDisplayRequests& debugDisplay) override;
```

And here's an example of the implementation `.cpp` file.

```
// EditorPointLightComponentMode.cpp
EditorPointLightComponentMode::EditorPointLightComponentMode(
    const AZ::EntityComponentIdPair& entityComponentIdPair, AZ::Uuid componentType)
    : EditorBaseComponentMode(entityComponentIdPair, componentType)
{
    ...
    AzFramework::EntityDebugDisplayEventBus::Handler::BusConnect(GetEntityId());
}

EditorPointLightComponentMode::~EditorPointLightComponentMode()
{
    AzFramework::EntityDebugDisplayEventBus::Handler::BusDisconnect();
    ...
}

void EditorPointLightComponentMode::DisplayEntityViewport(
    const AzFramework::ViewportInfo& /*viewportInfo*/,
    AzFramework::DebugDisplayRequests& debugDisplay)
{
    ...
}
```

## Amazon Lumberyard Asset List Comparison Operations

### Amazon Lumberyard Asset List Comparison Operations

Asset list comparisons are the rules you hand to the `AssetBundlerBatch.exe` tool so it can decide which files belong in — or get left out of — the final bundle asset list. The asset list files use the `.assetlist` suffix and hold a flat list of asset file paths and names. From the Asset Bundler tool, these operations are available:
+ [Delta Comparison Operation](#asset-bundler-list-operations-delta)
+ [Union Comparison Operation](#asset-bundler-list-operations-union)
+ [Intersection Comparison Operation](#asset-bundler-list-operations-intersection)
+ [Intersection Count Comparison Operation](#asset-bundler-list-operations-intersectioncount)
+ [Complement Comparison Operation](#asset-bundler-list-operations-complement)
+ [File Pattern Comparison Operation](#asset-bundler-list-operations-filepattern)

**Note:**

Even though the comparison operations borrow terms from set theory, they don't behave exactly like the real set operations. That's especially so for the [delta comparison operation](#asset-bundler-list-operations-delta), which keeps a file entry from both sets when one of those copies was modified in the second set. On top of that, file pattern matching isn't a set operation at all.

### Asset List Delta Comparison Operation

Feed this operation two asset list files and it builds an asset list for a bundle holding only the assets you actually need to ship in your release bundle. It's the one to reach for on incremental-update bundles — level delta patches, for instance. To invoke it, run AssetBundlerBatch.exe with a `--comparisonType` value of `0` or `delta`.

To carry out a delta comparison operation, bring up a command prompt and issue the following:

```
AssetBundlerBatch.exe compare ^
--comparisonType delta ^
--firstAssetFile firstAssetList_pc.assetlist ^
--secondAssetFile secondAssetList_pc.assetlist ^
--output deltaAssetList.assetlist
```

The diagram below depicts the delta comparison operation.

![[Diagram showing the inputs and results of a delta comparison operation.]]

### Asset List Union Comparison Operation

Feed this operation two asset list files and it builds an asset list for a bundle that merges all the assets from both lists. Where a file was changed, the output keeps the modified copy and drops the first list's original. Reach for it when two bundles no longer need to stay separate and ought to fold into one. To invoke it, run AssetBundlerBatch.exe with a `--comparisonType` value of `1` or `union`.

For a union comparison operation, fire up a command prompt and enter this:

```
AssetBundlerBatch.exe compare ^
--comparisonType union ^
--firstAssetFile firstAssetList_pc.assetlist ^
--secondAssetFile secondAssetList_pc.assetlist ^
--output unionAssetList.assetlist
```

The diagram below depicts the union comparison operation.

![[Diagram showing the inputs and results of a union comparison operation.]]

### Asset List Intersection Comparison Operation

Feed this operation two asset list files and it builds a bundle asset list carrying only the items present in both lists. To invoke it, run AssetBundlerBatch.exe with a `--comparisonType` value of `2` or `intersection`.

To run an intersection comparison operation, launch a command prompt and type the following:

```
AssetBundlerBatch.exe compare ^
--comparisonType intersection ^
--firstAssetFile firstAssetList_pc.assetlist ^
--secondAssetFile secondAssetList_pc.assetlist ^
--output intersectionAssetList.assetlist
```

The diagram below depicts the intersection comparison operation.

![[Diagram showing the inputs and results of a intersection comparison operation.]]

### Asset List Intersection Count Comparison Operation

Feed this operation any number of asset files and it builds a bundle asset list holding only the items that turn up a given number of times across all the asset lists. You can't use this comparison type within a series of comparison rules, and it requires the `--intersectionCount` argument. To invoke it, run AssetBundlerBatch.exe with the `--comparisonType` value of `5` or `intersectionCount`.

To perform an intersection count comparison operation, open up a command prompt and key in this:

```
AssetBundlerBatch.exe intersectionCount ^
--comparisonType intersectionCount ^
--intersectionCount 3 ^
--firstAssetFile firstAssetList_pc.assetlist,secondAssetList_pc.assetlist,thirdAssetList_pc.assetlist ^
--output intersectionCountAssetList.assetlist
```

The diagram below depicts the intersection comparison operation.

![[Diagram showing the inputs and results of a intersection count comparison operation.]]

### Asset List Complement Comparison Operation

Feed this operation two asset list files and it builds a bundle asset list made of every item in the second list that the first list is missing. It runs much like the delta comparison, except that it skips the file-hash check and won't pull in modified copies of a file present in both lists. To invoke it, run AssetBundlerBatch.exe with a `--comparisonType` value of `3` or `complement`.

To do a complement comparison operation, start a command prompt and run this:

```
AssetBundlerBatch.exe compare ^
--comparisonType complement ^
--firstAssetFile firstAssetList_pc.assetlist ^
--secondAssetFile secondAssetList_pc.assetlist ^
--output complementAssetList.assetlist
```

The diagram below depicts the intersection comparison operation.

![[Diagram showing the inputs and results of a intersection comparison operation.]]

### Asset List File Pattern Operation

Feed this operation an asset list file plus a file pattern to apply. Any files in the asset list that match the pattern carry over into the output asset list. To invoke it, run AssetBundlerBatch.exe with a `--comparisonType` value of `4` or `filepattern`.

For a file pattern comparison operation, pull up a command prompt and submit the following:

```
AssetBundlerBatch.exe compare ^
--comparisonType filepattern ^
--filePatternType 0 ^
--filePattern "*.xml" ^
--firstAssetFile assetList_pc.assetlist ^
--output filePatternAssetList.assetlist
```

**Note:**

The previous command picks files carrying the `.xml` suffix for inclusion. Swap it out for whatever wildcard- or regex-based file pattern you want to use for the comparison.

The diagram below depicts the file pattern comparison operation.

![[Diagram showing the inputs and results of a file pattern comparison operation.]]

### How to Perform Multiple Asset List Comparison Operations

What follows walks through creating an asset list for a game patch that carries only modified and updated text (`.txt`) file content. Along the way, it also checks the asset list's contents against an inclusion list produced as the result of an intersection comparison.

The diagram below maps out the comparison process and the outputs for this example.

![[Diagram that shows the use of multiple comparison rules to include only specific assets in your release bundle.]]

### Prerequisites

Before tackling the procedures in this tutorial, make sure you have the following in place:
+ An installed and configured copy of Amazon Lumberyard v1.22 or later. [Download the latest version of Amazon Lumberyard].
+ A Lumberyard game project ready to build and compile. The Starter Game sample works fine if you don't have a game project of your own. [Learn more about the Starter Game sample project.](sample-level-starter-game.md).

### Setup

Create the files you'll be working with in this tutorial.

1. Inside your game project's root folder, create these empty files:
   + `FileA.txt`
   + `FileB.txt`
   + `FileC.txt`
   + `FileD.txt`
   + `FileE.cfg`
   + `FileF.cfg`
   + `do-not-add-me.txt`

1. Process your project's assets by running the [Asset Processor](asset-pipeline-processor.md).

### Create asset list files for the comparison operation

Build the `.seed` and `.assetlist` files your comparisons will use.

1. Open a command prompt, switch into whatever directory holds your output asset list files, and run the command below to create your initial seed list:

```
   AssetBundlerBatch.exe seeds ^
   --addSeed FileA.txt,FileB.txt,FileC.txt,FileD.txt,FileE.cfg,FileF.cfg ^
   --seedListFile include-list.seed
   ```

1. To create your asset list out of the seed list, run this command:

```
   AssetBundlerBatch.exe assetlists ^
   --seedListFile include-list.seed ^
   --assetListFile include-list.assetlist
   ```

1. To create your v1 seed file, run this command:

```
   AssetBundlerBatch.exe seeds ^
   --addSeed FileA.txt,FileB.txt ^
   --seedListFile mygame_v1.seed
   ```

1. To create your v1 asset list file, run this command:

```
   AssetBundlerBatch.exe assetlists ^
   --seedListFile mygame_v1.seed ^
   --assetListFile mygame_v1.assetlist
   ```

1. To create your v2 seed file, run this command:

```
   AssetBundlerBatch.exe seeds ^
   --addSeed FileA.txt,FileB.txt,FileC.txt,fileE.cfg,fileF.cfg,do-not-add-me.txt ^
   --seedListFile mygame_v2.seed
   ```

1. To create your v2 asset list file, run this command:

```
   AssetBundlerBatch.exe assetlists ^
   --seedListFile mygame_v2.seed ^
   --assetListFile mygame_v2.assetlist --print
   ```

Thanks to the --print flag, this last command should produce output along these lines:

```
Printing assets for Platform ( pc ):
- filea.txt
- fileb.txt
- filec.txt
- filee.cfg
- filef.cfg
- do-not-add-me.txt
Total number of assets for Platform ( pc ): 6.
```

The `.seed` and `.assetlist` files you need now exist, so you can begin the comparison operations and put together a final bundle asset list.

**Note**

From here, picking either of the next two steps will finish the tutorial. To run each comparison command on its own, follow the steps in section 1.6.4. To run all the comparison operations in a single command, follow the steps in section 1.6.5.

### Run the individual step comparison commands

1. Open a command prompt and change into the folder holding your output asset list files. Run the command below:

```
   AssetBundlerBatch.exe compare ^
   --comparisonType delta ^
   --firstAssetFile  mygame_v1_pc.assetlist ^
   --secondAssetFile mygame_v2_pc.assetlist ^
   --output multistep_delta.assetlist ^
   --print
   ```

Here, on the strength of `comparisonType 0` — the delta comparison type — the files already in the v1 asset list, `fileA.txt` and `fileB.txt`, get removed. The output you see should come out along these lines:

```
   Printing assets from the comparison result {PATH TO YOUR LUMBERYARD ROOT HERE}\dev\multistep_delta_pc.assetlist.
   ------------------------------------------
   - filee.cfg
   - do-not-add-me.txt
   - filec.txt
   - filef.cfg
   Total number of assets (4).
   ---------------------------
   Saving results of comparison operation...
   Save successful!
   ```

1. At the prompt, run this command to drop from the asset list whichever files the inclusion list doesn't carry:

```
   AssetBundlerBatch.exe compare ^
   --comparisonType intersection ^
   --firstAssetFile include_pc.assetlist ^
   --secondAssetFile multistep_delta_pc.assetlist ^
   --output multistep_include.assetlist ^
   --print
   ```

In this step, the file `do-not-add-me.txt` drops out because it's absent from the generated inclusion list, by way of the intersection comparison (`comparisonType 2`). What prints out should resemble the following:

```
   Printing assets from the comparison result {PATH TO YOUR LUMBERYARD ROOT HERE}\dev\multistep_include_pc.assetlist.
   ------------------------------------------
   - filec.txt
   - filee.cfg
   - filef.cfg
   Total number of assets (3).
   ---------------------------
   Saving results of comparison operation...
   Save successful!
   ```

1. To strip out anything that isn't a text (`.txt`) file from the asset list, run this command:

```
   AssetBundlerBatch.exe compare ^
   --comparisonType filepattern ^
   --filePatternType 0 ^
   --filePattern *.txt ^
   --firstAssetFile multistep_include_pc.assetlist ^
   --output multistep_filepattern.assetlist ^
   --print
   ```

This time both `.cfg` files drop out because neither matches the file pattern, by way of the file pattern comparison (`comparisonType 4`). Your output should turn out similar to this:

```
   Printing assets from the comparison result {PATH TO YOUR LUMBERYARD ROOT HERE}\dev\multistep_filepattern_pc.assetlist.
   ------------------------------------------
   - filec.txt
   Total number of assets (1).
   ---------------------------
   Saving results of comparison operation...
   Save successful!
   ```

### Run the multiple step comparison command

You can also fold all of these commands into one. The multiple step command does the same thing as running every prior step's command individually, and it uses variables you name to hold the comparisons' intermediate results.

In this example, the multiple step comparison command runs the 3 comparisons one after another, parking the results in variables that later steps read. The delta comparison of v1 against v2 goes into the `$delta_all` variable, then the intersection comparison runs the inclusion list against asset list `$delta_all`, parking its result in the `$delta_include` variable. Finally, the file pattern comparison runs over every text file held in the `$delta_include` variable. That final command's output ends up in the file `mygame_v1tov2_patch.assetlist`.

To try this approach, open a command prompt and step into the folder where your output asset list files live. Run the command below:

```
AssetBundlerBatch.exe compare ^
--comparisonType delta,intersection,filepattern ^
--filePatternType 0 ^
--filePattern *.txt ^
--firstAssetFile mygame_v1_pc.assetlist,include_pc.assetlist,$delta_include ^
--secondAssetFile mygame_v2_pc.assetlist,$delta_all ^
--output $delta_all,$delta_include,mygame_v1tov2_patch.assetlist ^
--print
```

The command should produce output along these lines:

```
Printing assets from the comparison result {PATH TO YOUR LUMBERYARD ROOT HERE}\dev\mygame_v1tov2_patch_pc.assetlist.
------------------------------------------
- filec.txt
Total number of assets (1).
---------------------------
Saving results of comparison operation...
Save successful!
```

To double-check the operation succeeded, open `mygame_v1tov2_patch.assetlist` in a text editor and confirm nothing but the files you anticipated is listed there.

### How multiple comparisons work

When you run multiple step commands, give each relevant parameter a comma-separated list. Each individual step in the command lines up with its position inside that comma-separated parameter value list.

The earlier example wields three comparison operations. The first two each reference a first and second asset list file, while the last references a file pattern and the first asset file. Broken into its component parts, the multiple step command reads like this:

**Breaking down the process of a single multiple comparison command**

| Command Parameter | Step 1 | Step 2 | Step 3 |
| --- | --- | --- | --- |
| comparisonType | delta | intersection | filepattern |
| firstAssetFile | mygame_v1_pc.assetlist | include_pc.assetlist (temp file) | $delta_include |
| secondAssetFile | mygame_v2_pc.assetlist | $delta_all | N/A |
| filePatternType | N/A | N/A | Wildcard (parameter value 0) |
| filePattern | N/A | N/A | *.txt |
| output | $delta_all | $delta_include | mygame_v1tov2_patch.assetlist |

Read across the table left to right to see the data supplied to each comparison at every step of the process. Read down the table top to bottom to see which parameter each step's command uses.
