# Restoring the Default Layout for Lumberyard Editor

<a id="source-restoring-the-default-layout-for-lumberyard-editor"></a> <a id="source-restoring-the-default-layout-for-lumberyard-editor-1"></a> <a id="source-restoring-the-component-entity-layout"></a> <a id="source-restoring-the-legacy-layout"></a>

After customizing your workspace, you can roll Lumberyard Editor back to its default layout. This returns your editors, tools, and windows to the view you first saw when Lumberyard Editor opened. The default layout can be restored whenever you like.

**Contents**
+ [Restoring the Component Entity Layout](restoring-the-default-layout-for-lumberyard-editor.md)
+ [Restoring the Legacy Layout](restoring-the-default-layout-for-lumberyard-editor.md)

### Restoring the Component Entity Layout

Lumberyard Editor's default view is the component entity layout. Should you customize your settings and tools, you can bring back that default layout for Lumberyard Editor.

**To use the component entity layout (default)**
+ In Lumberyard Editor, do one of the following:
  + Click **View**, **Layouts**, **Component Entity Layout**.
  + Click **View**, **Layouts**, **Restore Default Layout**.

The following example shows the component entity layout in Lumberyard Editor:
Illustration: Component entity layout in Lumberyard Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-default-settings.md)).

**Note**
Returning Lumberyard Editor to the default layout leaves the layout of individual tools, such as the **Script Canvas** editor or the **Particle Editor**, untouched.
Turning on the CryEntity Removal gem switches off every [legacy] feature in Lumberyard Editor. Those legacy features are slated for eventual removal. Enable that gem and the legacy layout view disappears from Lumberyard Editor. For more information, see [CryEntity Removal Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-cryentity-removal-gem.md).

### Restoring the Legacy Layout

As long as the CryEntity Removal gem stays off, you can return to the legacy layout.

**To use the legacy layout**
+ In Lumberyard Editor, click **View**, **Layouts**, **Legacy Layout**.

The following example shows the legacy layout in Lumberyard Editor:
Illustration: Legacy layout in Lumberyard Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-default-settings.md)).

For finer control over restoring Lumberyard Editor settings, you can remove the relevant keys from the Windows registry.

**Important**
Be careful when editing the Windows registry. Failing to follow the steps closely can leave you with a corrupt Windows installation.

**To edit the Windows registry**

1. From your Windows desktop, click **Start**, then type **regedit** in the search box.

1. In the **Registry Editor**, navigate to `HKEY_CURRENT_USER\Software\Amazon\Lumberyard\Editor`.

1. Right-click the `fancyWindowLayouts` and `mainWindowLayouts` folder icons and pick **Delete**. That clears the custom layout settings you've saved for Lumberyard Editor.

Your default settings come back the next time Lumberyard Editor starts.
