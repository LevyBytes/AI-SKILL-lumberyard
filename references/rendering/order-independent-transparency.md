# Order\-Independent Transparency

<a id="source-order-independent-transparency"></a> <a id="source-order-independent-transparency-1"></a> <a id="source-configuring-order-independent-transparency-for-lumberyard"></a>

Order-independent transparency (OIT) fixes how transparent objects render when they're drawn in the wrong order.

![OIT example animation for Amazon Lumberyard.]

OIT comes in handy when you build the following:
+ Concave geometry – With concave shapes like a tumbler, a wine glass, or a glass sculpture, some triangles end up covering the same pixels and stacking on one another. OIT clears up the out-of-order glitches that crop up at particular viewing angles.
+ Intersecting geometry – With intersecting shapes such as hair planes, triangles from separate draws can cross. OIT sorts the triangles correctly for every pixel.
+ Transparent objects inside transparent objects – Think liquids poured into glasses, holograms, or x-ray-style effects.

For further illustration, refer to the images that follow.

****

| --- |--- |--- |--- |
| Here OIT isn't required. Painting object 1, next object 2, and last object 3 turns out fine. | Here OIT is required. Painting object 1 followed by object 2 falls apart, since some of object 1's pixels belong ahead of object 2's pixels (and the reverse holds too). | Here OIT is required. Object 2 stretches out and its midpoint sits ahead of object 1, yet it has to render behind object 1. | Here OIT is required. Some portions of object 1 render behind others of the same object, and which one renders first isn't something you can dictate. |
|  [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/graphics-rendering-order-independent-transparency.md)  |  [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/graphics-rendering-order-independent-transparency.md)  |  [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/graphics-rendering-order-independent-transparency.md)  |  [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/graphics-rendering-order-independent-transparency.md)  |

### Configuring Order-Independent Transparency for Lumberyard

You set up OIT either through the console or by authoring a level configuration file that carries this setting.

Set `r_AlphaBlendLayerCount` to however many transparency layers you want OIT to resolve. A value of 1 takes care of most out-of-order transparency problems.

Valid values: 0 – 4

0 = Disables OIT
+ Specify the value for the `r_AlphaBlendLayerCount` console variable
+ Specify the value for the `level.cfg` file in the `lumberyard_version\dev\project_name\Levels\level_name` directory.

For more information, see [Configuring Console Variables](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md#configuring-console-variables-cvars).

OIT depends on the following:
+ Hardware requirements: DirectX 12_1 feature level compatible graphics card (NVIDIA Maxwell & Pascal, 4th generation Intel core processors).
+ Software requirements: DirectX 11.3 and 12 runtime on Windows 10 compiled with Windows 10 SDK.

**To set the Windows 10 SDK for Lumberyard**

1. Open `user_settings.options` in a text editor — you'll find it in the `lumberyard_version\dev\_WAF_` directory.

1. In the `[Windows Options]` section, set `win_vs2017_winkit` to whichever Windows 10 SDK version you have (for example, *10.1.17134.12*).

1. Build your game project. See [Building Lumberyard projects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/game-build-intro.md) for more.
