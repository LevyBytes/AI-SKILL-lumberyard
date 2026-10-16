# Normal Mapping Best Practices: Normal Mapping Best Practices

<a id="source-normal-mapping-best-practices"></a> <a id="source-normal-mapping-best-practices-1"></a>

Follow the practices below while authoring normal maps to land the best results.

Apply these techniques in your content creation tool to pull the best results out of your normal maps:
+ Render normal maps with these swizzle coordinates:
  + +X
  + -Y
  + +Z
+ Keep mipmap-level errors to a minimum by setting UV padding to at least 3 pixels in your DCC tool.
+ Reach for bi-linear interpolation rather than bi-cubic whenever you resize a normal map.
+ After creating mirrored UVs, inspect the seams and confirm the UVs point the same way on both sides.
+ Guard against unexpected lighting problems by confirming none of the following touched the normal map:
  + Bi-cubic filter
  + Sharpening
  + Alpha blending

Altering any of these settings can degrade the values stored in a normal map.
+ Open the normal map in the **Material Editor** and preview it to spot any rendering issues.
+ For naming conventions:
  + Use the suffix _ddna for normal maps that carry a gloss map in the alpha channel. As an example, `road.tif` becomes `road_ddna.tif`.
  + Use the suffix _ddn for normal maps with no gloss map in the alpha channel. As an example, `road.tif` becomes `road_ddn.tif`.
