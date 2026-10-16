# Tutorial

<a id="source-tutorial-using-console-variables-to-tune-cascade-shadows"></a> <a id="source-tutorial-using-console-variables-to-tune-cascade-shadows-1"></a> <a id="source-prerequisite-disable-rendering-features"></a> <a id="source-step-1-enable-cascade-shadows"></a> <a id="source-step-2-enable-cascades-debug-mode"></a>

Here you'll see how console variables (CVARs) let you tune the shadows in a scene. The sample used is a 2k island test level built with World Machine.

**Topics**
+ [Prerequisite: Disable Rendering Features](prerequisite-disable-rendering-features.md)
+ [Step 1: Enable Cascade Shadows](prerequisite-disable-rendering-features.md)
+ [Step 2: Enable Cascades Debug Mode](prerequisite-disable-rendering-features.md)
+ [Step 3: Maximize the Number of Cascades](maximize-the-number-of-cascades.md)
+ [Step 4: Change the Size of the Root Cascade](maximize-the-number-of-cascades.md)
+ [Step 5: Change the Step Size](change-the-step-size.md)
+ [Step 6: Enable Shadows Debug Mode](change-the-step-size.md)

### Prerequisite: Disable Rendering Features

Start by switching off rendering features such as fog, since they can hide distant shadows from view. Turn fog off with this command:

```
e_Fog=0
```

### Step 1: Enable Cascade Shadows

Out of the box, terrain has its shadow cascades turned off, as the image below shows.

Illustration: Shadow cascades disabled. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-shadows-tuning.md)).

Switch cascade shadows on for terrain with this command:

```
e_GsmCastFromTerrain=1
```

Shadows now fall on the left side of the cliff in the foreground.

Illustration: Shadow cascades enabled. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-shadows-tuning.md)).

Set `e_GsmCastFromTerrain` back to `0` to turn cascade shadows off.

```
e_GsmCastFromTerrain=0
```

### Step 2: Enable Cascades Debug Mode

Debug mode helps you make out the cascades and watch how the shadow-related console variables behave. Switch debug mode on with this command:

```
e_ShadowsCascadesDebug=1
```

Under debug mode, every cascade gets its own color. Below, red marks the closest cascade and pink the most distant.

```
Cascade 0: Red
Cascade 1: Green
Cascade 2: Blue
Cascade 3: Yellow
Cascade 4: Pink
```

The viewport shows this, as the next image makes clear. Anywhere lacking these special colorings has no shadows.

Illustration: Cascades debug mode enabled. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-shadows-tuning.md)).
