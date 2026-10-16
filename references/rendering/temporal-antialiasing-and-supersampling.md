# Temporal Antialiasing and Supersampling

<a id="source-temporal-antialiasing-and-supersampling"></a> <a id="source-temporal-antialiasing-and-supersampling-1"></a> <a id="source-controlling-antialiasing"></a> <a id="source-temporal-antialiasing-limitations"></a> <a id="source-temporal-antialiasing-best-practices"></a> <a id="source-controlling-supersampling"></a>

Supersampling is an antialiasing technique aimed at smoothing the jagged, stair-stepped edges (aliasing) that show up in images. It samples a higher-resolution rendering to work out each pixel's average color before shrinking that back down to the target size. Those averaged values ease the transitions along a color edge, which softens the jaggedness.

Supersampling eats memory, so Lumberyard leans on temporal antialiasing (TAA) as an approximation of it. Where supersampling looks at pixels across space, TAA looks at frames across time — even when the camera holds still. Each new frame is projected onto the one before it and the samples are mixed into an accumulation buffer. The approach cuts down ghosting during motion and gives you a dial for how much antialiasing your graphics need. You can aim for crisp images or for softer, blurrier ones, and you can still fall back on supersampling when you want extremely high quality.

TAA helps tame aliasing coming from:
+ Specular highlights and bright pixels — the effect is most pronounced once you stack convolution filters like **Depth of Field** or **Bloom** on top.
+ Geometric and alpha-tested edges.

You set up TAA through the `r_AntialiasingMode` console variable, by editing the platform configuration file, or by writing a level configuration file that carries this setting.

### Controlling Antialiasing

These are the antialiasing modes Lumberyard offers through the `r_AntialiasingMode` console variable.

****

| Mode | Console Variable Value | Description |
| --- | --- | --- |
| No antialiasing | 0 | Turns off postprocessing-based antialiasing. Handy for debugging, or whenever the technique adds nothing. You might instead bump the resolution if you'd rather not spend system resources on antialiasing. |
| FXAA | 1 | Switches on fast approximate antialiasing (FXAA), which smooths edges with a postprocessing edge-detection pass. |
| SMAA (1TX) | 2 | Switches on subpixel morphological antialiasing (SMAA), an advanced postprocessing approach that detects edges so it can filter them. It folds in a basic temporal antialiasing component but leaves subpixel jitter unhandled. |
| TAA | 3 | Switches on temporal antialiasing (TAA). This is the default mode. |

The next table covers the extra console variables you can tune for temporal antialiasing.

****

| Console Variable | Description |
| --- | --- |
| r_AntialiasingModeEditor | Sets whether subpixel jitter is applied in the editor. Doing so can remove jittering artifacts on helper objects, at the cost of giving up antialiasing on static scenes.Valid values: 0 = disables this mode 1 = enables this mode |
| r_AntialiasingTAAClampingFactor | Sets the clamping factor, measured in standard deviations — the threshold that caps the TAA response. Raising it yields a steadier scene with less flicker but more ghosting; lowering it trims ghosting while letting through more aliasing and flicker.Valid values: 0.75 – 2.0 |
| r_AntialiasingTAAJitterPattern | Chooses the sampling pattern used for temporal antialiasing.Valid values: 0 = no subsamples 1 = 2x 2 = 3x 3 = 4x 4 = 8x 5 = sparse grid, 8x8 6 = random 7 = Halton 8x (default) 8 = Halton random |
| r_AntialiasingTAALuminanceMax | Caps incoming luminance ahead of temporal filtering to keep the image stable, since overly bright pixels tend to ghost and trigger bloom artifacts.Default value: 100.0 |
| r_AntialiasingTAAMotionDifferenceMax | Sets how far a pixel's speed may diverge from its history counterpart before that pixel is treated as fully disoccluded. Lower settings reduce ghosting but bring more aliasing on disoccluded pixels. |
| r_AntialiasingTAAMotionDifferenceMaxWeight | Sets the blend weight given to the current frame at the maximum speed difference (the value from the r_AntialiasingTAAMotionDifferenceMax console variable).Valid values: 0 = 100% of the history pixel 1 = 100% of the current pixelDefault value: 0.5 |
| r_AntialiasingTAANewFrameFalloff | Holds the time, in seconds, the history signal takes to reach 63% of the source signal. Smaller values converge faster, which can cut ghosting while admitting some aliasing; larger values converge more slowly. Since larger values may do little for stability, tune the color clamping factor before touching this one.Default value: 0.15 |
| r_AntialiasingTAASharpening | Drives the sharpening filter that helps preserve sharpness — useful when temporal antialiasing blurs a scene that's in motion.Default value: 0.2 |
| r_AntialiasingTAAUseAntiFlickerFilter | Cuts jitter-driven flickering in certain situations.Valid values: 0 = disables this mode 1 = enables this mode |
| r_AntialiasingTAAUseJitterMipBias | Applies mipmap biasing to textures while jitter is on, producing a scene with less blur but more flicker.Valid values: 0 = disables this mode 1 = enables this modeDefault value: 1 |
| r_AntialiasingTAAUseVarianceClamping | Turns on variance color clamping to help curb ghosting, though it may add flicker to the scene. Only this mode is affected by the r_AntialiasingTAAClampingFactor console variable.Valid values: 0 = disables this mode 1 = enables this modeDefault value: 0 |

The images below show the spread of graphics quality you can reach depending on the antialiasing setting in play.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/graphics-rendering-anti-aliasing.md)

### Temporal Antialiasing Limitations

Temporal antialiasing (TAA) is a cheap option that knocks down aliasing from every source and handles most content well. Because it draws on screen-space data from earlier frames, TAA runs into trouble in these situations:
+ Moving objects occlude others. Here the newly revealed regions in the current frame have no history value to blend against, which can surface as ghosting.
+ Moving objects lack motion vectors, which can leave faint smearing. No motion vectors get generated for merged vegetation, for particles that aren't CGF-based, or for transparent materials. With certain high-frequency signals, the most visible artifact is flickering from subpixel jitter that swings between bright and dark pixels.
+ The content packs many subpixel triangles and normals. In that case the subpixel detail can flicker under temporal subpixel jitter. As a bright edge ringed by dark pixels shrinks, the neighborhood clamping heuristic makes the pixels flip between light and dark.
+ Transparency doesn't write depth. Here some transparent content can show faint smearing artifacts.

In those situations, you may be better served by subpixel morphological antialiasing (SMAA) or fast approximate antialiasing (FXAA).

### Temporal Antialiasing Best Practices

Keep these recommendations in mind whenever you work with temporal antialiasing (TAA).
+ Author content so that it aliases as little as you can manage.
+ Apply level of detail (LOD) to strip subpixel detail from distant objects.
+ Lean on the anti-flicker filter to ease flickering. The `r_AntialiasingTAAUseAntiFlickerFilter` console variable is on by default.

### Controlling Supersampling

Beyond antialiasing, Lumberyard also offers supersampling for top-tier rendering quality. It renders the scene at a raised resolution and then downscales the result to land on smooth, steady edges. That elevated internal resolution makes supersampling costly to run, so it fits only games meant for high-end machines.
