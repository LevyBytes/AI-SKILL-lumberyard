# Building DirectX 12 Supported Applications: Building DirectX 12 Supported Applications

<a id="source-building-directx-12-supported-applications"></a> <a id="source-building-directx-12-supported-applications-1"></a>

Lumberyard ships a preview of DirectX 12, giving you the scaffolding to build DirectX 12 supported applications and to develop new features. For application development, DirectX 12 brings these advantages:
+ A modest bump in overall GPU performance on NVIDIA cards.
+ A small frame-rate gain in scenes that are bound by the GPU.
+ Supported features from DirectX 12 and DirectX 11.3 that include the following:
  + Rasterizer-ordered view with order independent transparency.
  + Tiled resources that allow you to develop textures virtually that you can then use on terrain.
  + Optimized texture streaming.
  + Conservative rasterization helps you develop and optimize ray tracing or voxel rendering, which you can use to develop certain rendering techniques such as global illumination (GI).

Performance can swing either way between DirectX 11 and DirectX 12 depending on the scene. Turning on DirectX 12, for instance, might cost you a little performance on CPU-bound scenes. Scenes heavy with draw calls can likewise slow down, depending on how big the scene is and how far the view reaches.

**To enable DirectX 12 rendering in Lumberyard**

1. On Windows 10, install the latest [Windows 10 SDK].
**Note**
Make a note of the Windows 10 SDK version. Windows lists this value under **Programs and Features**.

1. Open `system_windows_pc.cfg` in a text editor and append this parameter:

```
   r_Driver = DX12
```

1. Set up your Lumberyard project using one of these approaches:
   + Open `user_settings.options` in a text editor — it lives in the `lumberyard_version\dev\_WAF_` directory — and edit the parameters below, stripping any leading semicolons so the lines are uncommented:
     + In the `[Build Options]` section, set `win_build_renderer` to **DX12**.
     + In the `[Windows Options]` section, set `win_vs2017_winkit` to whichever Windows 10 SDK version you have (for example, **10.1.17134.12**).

Go to the `lumberyard_version\dev` directory, then in a command line window type the following:

```
   lmbr_waf configure
```
   + Alternatively, from a command line window, change to the `lumberyard_version\dev` directory and type:

```
     lmbr_waf configure --win-build-renderer=DX12 --win-vs2017-winkit=10.1.17134.12
```

1. From a command line window, compile your project with this command:

```
   lmbr_waf build_win_x64_vs2017_profile -p game_and_engine
```

1. Launch your game from the launcher. Confirmation that DX12 is active shows up in the top-right corner of the viewport.
![You can find the DirectX 12 setting in information level on the top-right of the game.]
**Note**
Should the DirectX version be missing from the viewport, confirm that the `r_DisplayInfo` console variable holds `1` or `2`. See [Using the Console Window](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md) for details.
For now, DirectX 12 isn't supported by Lumberyard Editor. Opening the game inside the editor falls back to DirectX 11.

To dig deeper into DirectX 12, consult [Taking Advantage of DirectX 11.2 Tiled Resources] and [Don't Be Conservative with Conservative Rasterization].
