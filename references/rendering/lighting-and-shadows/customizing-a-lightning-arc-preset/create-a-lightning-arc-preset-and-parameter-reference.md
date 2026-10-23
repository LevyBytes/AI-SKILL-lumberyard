# Customizing a Lightning Arc Preset: Create a Lightning Arc preset and parameter reference



**To create a new lightning arc preset**

1. Open up the `lightningarceffects.xml` file.

1. Copy an existing preset's text: everything from `<Arc name="Name">` through `</Arc>`, those tags included.

1. Drop the copy in at the file's end, just ahead of the `</LightningArc>` closing bracket.

1. Swap the **Arc name** for a custom preset name of yours, then tune the parameters below to suit.

The table that follows defines each parameter found in the `lightningarceffects.xml` file.

**Lightning Arc Entity Properties**

| Parameter | Description |
| --- | --- |
| **lightningDeviation** | How smooth the effect is, measured in meters. |
| **lightningFuzzyness** | How noisy the effect is, measured in meters. |
| **branchMaxLevel** | Set this to 2 or above to let child branches spring off the main beam and off other child beams. Keeping it at 0 or 1 is advised. |
| **branchProbability** | How likely a child branch is to spring off another beam segment. Consider these examples: `0` produces no branch; `0.5` produces one branch per beam half of the time; `1.0` produces one branch per beam; `2.0` produces two branches per beam. |
| **lightningVelocity** | How fast a branch drifts upward from where it started once it's been set off. |
| **strikeTimeMin** | Shortest span a branch stays on screen. |
| **strikeTimeMax** | Longest span a branch stays on screen. |
| **strikeFadeOut** | How long the fade takes after a branch vanishes. Rather than fading via transparency, this shrinks the branch beamSize down to 0. |
| **strikeNumSegments** | Count of snaking segments produced. |
| **strikeNumPoints** | Points generated per segment to make the noisy look. Actual segment count comes out to `strikeNumSegments * strikeNumPoints`. When building the geometry, the code lays down a camera-aligned beam from exactly two triangles, so triangles per strike equal `strikeNumSegments*strikeNumPoint*2.` Because `maxNumStrikes` caps how many sparks can be live at once, a given effect's potential polygon count is `strikeNumSegments*strikeNumPoint*2*maxNumStrike.` Keep in mind that with the **LightningArc** entity every strike spawns another strike, so the full poly count of an effect can climb well beyond that. The game enforces hard ceilings on total lightning effects, strikes, and polygons that can't be exceeded. |
| **maxNumStrikes** | Firm cap on how many beam segments may be produced. |
| **beamSize** | How wide the generated beam is. Child beams come out half as wide. |
| beamTexTiling | Tiling scales with world size. At 2.0 the texture repeats twice per meter; at 0.25 it repeats once every 4 meters. |
| **beamTexShift** | How fast the U coordinate slides along. beamTexTiling touches only U, while V is worked out automatically to pick one of the texture's frames. |
| **beamTexFrames** | How many frames the animation has. |
| **beamTexFPS** | The multiframe animation's frames-per-second rate. |


Prerequisites: [owning Customizing a Lightning Arc Preset context](overview.md).
