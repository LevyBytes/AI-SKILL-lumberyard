# NVIDIA Blast gem: NVIDIA Blast gem, Functionality provided by the NVIDIA Blast gem, Enable the NVIDIA Blast gem

<a id="source-nvidia-blast-gem"></a> <a id="source-nvidia-blast-gem-1"></a> <a id="source-functionality-provided-by-the-nvidia-blast-gem"></a> <a id="source-enable-the-nvidia-blast-gem"></a>

****

| --- |
| This feature is an [experimental] release and is subject to change.  |

Drawing on the NVIDIA Blast library, the **NVIDIA Blast** gem brings fast, high-fidelity destruction simulation to Amazon Lumberyard.

**Note**
Creating assets with NVIDIA Blast for Lumberyard calls for a SideFX Houdini commercial or indie license; an apprentice license won't do. See [SideFX's home page] for more about Houdini.
Houdini 18.0 is required by the precompiled Houdini plug-ins that come with the **NVIDIA Blast** gem.

For developer-facing details on NVIDIA Blast, see [Simulated destruction with NVIDIA Blast](simulated-destruction-with-nvidia-blast.md).

**Contents**
+ [Functionality provided by the NVIDIA Blast gem](nvidia-blast-gem.md)
+ [Enable the NVIDIA Blast gem](nvidia-blast-gem.md)

### Functionality provided by the NVIDIA Blast gem

Here is what the NVIDIA Blast gem delivers:
+ A **Blast Family Mesh Data** component for attaching NVIDIA Blast meshes to an entity.
+ A **Blast Family** component that switches on NVIDIA Blast simulation for an entity.
+ A **Blast Configuration** editor reachable from the **Tools** menu in Lumberyard Editor.
+ **Blast Materials** for setting physical properties on NVIDIA Blast assets, reachable in **Asset Editor**.
+ **Blast Script Canvas** nodes for scripting destruction simulation.
+ Plug-ins plus Houdini Digital Assets for SideFX Houdini that fracture geometry and export NVIDIA Blast assets.
+ A Python Asset Builder that processes NVIDIA Blast assets and produces blast slices.
+ A public C++ API through which other systems and gems can tap NVIDIA Blast simulation functionality.

### Enable the NVIDIA Blast gem

Turning on the NVIDIA Blast gem goes like this:

1. With [Project Configurator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-projects.md), add the **NVIDIA Blast** gem to your project. As dependencies, the **NVIDIA Blast** gem needs these gems:
   + **LmbrCentral**
   + **PhysX**
**Important**
It isn't mandatory, but we strongly suggest enabling the [Python Asset Builder gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/python-asset-builder.md) alongside the **NVIDIA Blast** gem. A Python asset builder script bundled with the **NVIDIA Blast** gem automatically processes mesh assets for NVIDIA Blast and produces a blast slice asset.

1. Configure your project. Use the following command.

```
   lmbr_waf configure
```

1. Build your project. Use the following command.

```
   lmbr_waf build_win_x64_vs2019_profile -p all --progress
```

For more on gems, see the [Gems system documentation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md).
