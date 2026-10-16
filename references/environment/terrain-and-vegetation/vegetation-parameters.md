# Vegetation Parameters: Vegetation Parameters

<a id="source-vegetation-parameters"></a> <a id="source-vegetation-parameters-1"></a>

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

For a vegetation object you've already selected, the parameters below live in the **Terrain**, **Vegetation** panel of the **Rollup Bar**. They can be adjusted across one or several selected objects at once.

Except where stated otherwise, these parameters affect only vegetation assets that are newly added and placed.

**Size**
Resizes vegetation objects as they're placed. Use it to scale the vegetation uniformly, with 1 standing for 100%.

**SizeVar**
Caps how much the size may vary across a batch of newly placed objects of one kind. Leave Size at 1 and set SizeVar to 0.2 for a pleasant spread of sizes.

**RandomRotation**
Spins objects at random as you paint new vegetation. Setting up a RandomRotation on the objects when you paint them yields a more natural look and spread. The feature operates only with the Paint Object tool.

**AlignToTerrainCoefficient**
Tips the vegetation object away from the ground. With it applied, vegetation on cliffs leans off the surface rather than shooting straight up.

**UseTerrainColor**
Lets each object pick up the underlying terrain's color for a tighter match. Use it to blend grass into the terrain color beneath it. It works on other objects too, but grass benefits most, and it's especially handy for making grass seem to fade off into the distance.

**AllowIndoor**
Lets the vegetation render inside vis areas.

**Bending**
Drives how much the vegetation objects deform from bending. The range runs 0 to 100, where 0 is no bending and 100 is the maximum, scaled by the level's environment wind (WindVector).

**GrowOnBrushes**
Governs whether objects are placed on brushes.

**GrowOnTerrain**
Governs whether objects are placed on terrain. Handy when you want placement on brushes only.

**AutoMerged**
Switches on the AutoMerged system for this object. For more information, see [Using AutoMerged Wind Bending Effects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-bending-automerged-intro.md).

**Stiffness**
Drives the stiffness of the selected vegetation and how strongly it responds to physics for AutoMerged vegetation.

**Damping**
Drives how strongly AutoMerged vegetation responds to physics damping.

**AirResistance**
How strongly vegetation pushes back against air movement (wind). Comparable to the Bending setting but built specifically for AutoMerged vegetation.

**Pickable**
Lets the player pick the object up.

**Density**
Controls the spacing between individual objects you create while painting new vegetation, on a scale of 0 to 100. If the density exceeds your brush radius the vegetation won't be created, so always keep a workable brush radius.

**ElevationMin**
Caps the lowest height at which vegetation objects can be painted. For underwater vegetation, set it below the ocean; 0 is a safe pick.

**ElevationMax**
Caps the highest height at which vegetation objects can be painted.

**SlopeMin**
Caps the shallowest terrain angle on which vegetation objects can be painted, where 255 equals 90 degrees. Once SlopeMin is above 0, flat ground no longer accepts objects.

**SlopeMax**
Caps the steepest terrain angle on which vegetation objects can be painted, where 255 equals 90 degrees. Once SlopeMax drops below 255, very steep areas no longer accept objects.

**CastShadow**
Makes the object throw a shadow tied to the minimum chosen **Config Spec** setting. High, for instance, won't apply on Low or Medium specs.
