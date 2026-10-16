# Tutorial: Using Console Variables to Tune Cascade Shadows: Step 3: Maximize the Number of Cascades, Step 4: Change the Size of the Root Cascade

<a id="source-step-3-maximize-the-number-of-cascades"></a> <a id="source-step-4-change-the-size-of-the-root-cascade"></a>

For the best-looking shadows, push the cascade count to its maximum first, then trim back as needed. To maximize them, set the `e_GsmLodsNum` console variable, which fixes how many gradient shadow map levels of detail (LOD) exist. Its default is `5`.

**Note**
That `5` default holds even with the `sys_spec_shadows` group console variable cranked to its top value (`8`).

Bump the cascade count up to 7 with this command:

```
e_GsmLodsNum=7
```

For the example, that command widens the debug cascade color set to the following:

```
Cascade 0: Red
Cascade 1: Green
Cascade 2: Blue
Cascade 3: Yellow
Cascade 4: Pink
Cascade 5: Light Blue
Cascade 6: Red Orange
```

**Note**
The extra cascade numbers and their colors aren't shown in the viewport's upper left, but they do show up on the terrain.

That light blue color reveals the shadow range now reaches much farther into the distance.

Illustration: Increasing the number of cascades. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-shadows-tuning.md)).

### Step 4: Change the Size of the Root Cascade

Within a scene, terrain steps away from root cascade 0 up front toward the higher-numbered cascades in back. Give root cascade 0 its size in meters with the `e_GsmRange` console variable. The examples here demonstrate how different `e_GsmRange` values shape the shadows.

The first example puts `e_GsmRange` at `0.5`.

```
e_GsmRange=0.5
```

In the resulting image, Cascade 0 (red) hasn't appeared yet. Cascades 1 through 6 (green, blue, yellow, pink, light blue, and red-orange) come into view one after another as you look deeper into the distance. Past the final cascade, the mountain keeps its usual brownish color.

Illustration: Root cascade set to 0.5. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-shadows-tuning.md)).

The command below widens the root cascade's range to 1 meter.

```
e_GsmRange=1.0
```

At this value, Cascade 0 shows up in red in the foreground. The range has stretched to take in the far mountain under Cascade 6 (red-orange).

Illustration: Root cascade set to 1 meter. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-shadows-tuning.md)).

This next command resets the root cascade's range to 3 meters, the default.

```
e_GsmRange=3.0
```

In the example, that setting grows the area of the red Cascade 0 up front, shoving the other cascades farther back. The distant mountain that was Cascade 6 (red-orange) is now Cascade 5 (light blue), and Cascade 6 has dropped out of view.

Illustration: Root cascade set to the default of 3 meters. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-shadows-tuning.md)).

From here, you can drop the cascade count from 7 down to 6 with this command.

```
e_GsmLodsNum=6
```

As the following image demonstrates, this command leaves the shadow range visually unchanged.

Illustration: Number of cascades set to 6. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-shadows-tuning.md)).


Prerequisites: [owning Tutorial: Using Console Variables to Tune Cascade Shadows context](prerequisite-disable-rendering-features.md).
