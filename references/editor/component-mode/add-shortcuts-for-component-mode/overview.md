# Step 4

<a id="source-step-4-add-shortcuts-for-component-mode-tips-for-working-with-component-mode-amazon-lumberyard-asset-list-comparison-operations"></a> <a id="source-overview"></a> <a id="source-step-4-add-shortcuts-for-component-mode"></a> <a id="source-step-4-add-shortcuts-for-component-mode-1"></a>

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
