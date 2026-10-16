# Legacy Terrain Gem

<a id="source-legacy-terrain-gem-lightning-arc-gem-multiplayer-gem-the-multiplayer-lobby-component-"></a> <a id="source-overview"></a> <a id="source-legacy-terrain-gem"></a> <a id="source-legacy-terrain-gem-1"></a> <a id="source-disable-terrain-editor-tools"></a> <a id="source-legacy-terrain-system"></a>

Lumberyard 1.24 and newer rely on the Legacy Terrain Gem to switch on the legacy terrain system. With it in place, the **Legacy Terrain** level component in the **Level Inspector** becomes your way to put terrain into a level. Open a pre-1.24 level that used the legacy terrain system in Lumberyard 1.24 or later and you'll see a warning, after which the new **Legacy Terrain** level component is added to it automatically. Brand-new levels get that component out of the box.

Illustration: The Legacy Terrain Gem for Lumberyard. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-legacy-terrain.md)).

**Note**
From Lumberyard 1.24 onward, the Legacy Terrain Gem ships enabled by default on Lumberyard projects and is what the legacy terrain system needs to run.
For more information about Gems, see the [Gems documentation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md).

No fresh terrain-editing tools arrive with the Legacy Terrain Gem. You still build terrain texture layers in the **Terrain Texture Layers** editor, paint heightmaps in the **Terrain Editor**, and sculpt or paint terrain inside the **Perspective** viewport using the **Terrain Tool**. For more information about editing terrain, see [Creating Terrain](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/terrain-intro.md).

Alongside the gem, Lumberyard 1.24 ships a new terrain API: `[`AzFramework::Terrain::TerrainDataRequestBus`](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-legacy-terrain-api.md)`. The legacy terrain system has been reworked to fold this new API in. The point of the new API is to let you drop in your own terrain system in place of the legacy one with far less friction. Meanwhile the legacy terrain APIs in `I3DEngine.h` and `ITerrain.h` are now flagged for deprecation. If your project still calls them, move your code over to the new `AzFramework::Terrain::TerrainDataRequestBus` as soon as you can — the legacy ones are slated for removal in a later release.

### Disable terrain editor tools

By default Lumberyard compiles the terrain-editing tools. Turn the Legacy Terrain Gem off, though, and a WAF configure-time warning fires, because terrain can no longer be added to a level and the tools therefore do nothing.

If the Legacy Terrain Gem isn't part of your project, you can switch the terrain-editing tools off in the WAF build settings. Take either of these routes.
+ Hand-edit the build flag `enable_legacy_terrain_editor` to **False** in *`lumberyard_version`*`\dev\_WAF_\``user_settings.options:`

```
  [Build Options]
  ...
  enable_legacy_terrain_editor = False
  ...
```
+ Adjust the `enable_legacy_terrain_editor` value through the Lumberyard WAF options dialog.

1. Bring up the Lumberyard WAF options from *`lumberyard_version`*\dev by running the command below.

```
     lmbr_waf show_option_dialog
```

Illustration: WAF build options for legacy terrain editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-legacy-terrain.md)).

1. Locate the **enable_legacy_terrain_editor** entry on the **Build** tab and clear its check box on the right to switch the terrain-editing tools off.

### Legacy terrain system
+ [Legacy Terrain level component](legacy-terrain-level-component.md)
+ [TerrainDataRequestBus API](terrain-data-request-bus-api/overview.md)
