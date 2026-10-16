# Tutorial: Using Console Variables to Tune Cascade Shadows: Step 5: Change the Step Size, Step 6: Enable Shadows Debug Mode

<a id="source-step-5-change-the-step-size"></a> <a id="source-step-6-enable-shadows-debug-mode"></a>

How much each successive cascade shifts is set by the range step size. The command below uses a range of 3, the default.

```
e_GsmRangeStep=3
```

This command drops the range to 1.5.

```
e_GsmRangeStep=1.5
```

The image below shows how sharply that cuts the range. Here the cascade count remains 6 (`e_GsmLodsNum=6`) and the root cascade stays at 3 meters (`e_GsmRange=3.0`). Even so, the far mountains lose their shadows.

Illustration: Range step size set to 1.5. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-shadows-tuning.md)).

Keeping those settings, the next example moves the range step to 2.7.

```
e_GsmRangeStep=2.7
```

This stretches the cascades back out so they stop just shy of the most distant mountain.

Illustration: Range step size set to 2.7. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-shadows-tuning.md)).

The next example trims the cascade count from 6 to 5 while raising the range step to 3.5.

```
e_GsmLodsNum=5
e_GsmRange=3.0
e_GsmRangeStep=3.5
```

Thanks to the larger range step, those fewer cascades blanket roughly the same stretch of terrain as before. What used to be Cascade 5 (light blue) is now Cascade 4 (pink).

Illustration: Fewer cascades with a greater range step. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-shadows-tuning.md)).

### Step 6: Enable Shadows Debug Mode

Where the `e_ShadowsCascadesDebug` console variable came earlier, the `e_ShadowsDebug` debug mode instead lays out per-cascade information across individual windows in the viewport. Turn shadows debug mode on with this command:

```
e_ShadowsDebug=1
```

Below, the image shows the viewport once shadows debug mode is on.

Illustration: Shadows debug mode enabled ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-shadows-tuning.md)).

This next shadows-debug-mode example keeps the full set of 7 cascades but reins in their reach by setting the range step to 2.25.

```
e_ShadowsDebug=1
e_GsmLodsNum=7
e_GsmRange=3.0
e_GsmRangeStep=2.25
```

Illustration: Shadows debug mode with 7 cascades and a range step of 2.25. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-shadows-tuning.md)).


Prerequisites: [owning Tutorial: Using Console Variables to Tune Cascade Shadows context](prerequisite-disable-rendering-features.md).
