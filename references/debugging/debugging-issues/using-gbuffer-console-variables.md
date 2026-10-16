# Debugging Issues: Using GBuffer Console Variables

<a id="source-using-gbuffer-console-variables"></a>

To surface materials, colors, shadows, albedo, and other traits across your level, use the following console variables and values.
+ `r_DebugGBuffer 1` – Displays the normals across every asset in the level.
+ `r_DebugGBuffer 2` – Displays how rough or glossy the surfaces are.
+ `r_DebugGBuffer 3` – Shows the specular color of materials.
+ `r_DebugGBuffer 4` – Shows the albedo of all surfaces in the level.
+ `r_DebugGBuffer 5` – Shows the lighting model in the level. Gray = standard | Yellow = transmittance | Blue = POM self-shadowing.
+ `r_DebugGBuffer 6` – Shows the translucency values that are set on assets in the level. Black = none.
+ `r_DebugGBuffer 7` – Shows self-shadowing of materials that use Offset Bump mapping or Parallax Occlusion Mapping.
+ `r_DebugGBuffer 8` – Shows in red and yellow any asset that uses SSS. The brighter the color, the higher the SSS index.
+ `r_DebugGBuffer 9` – Shows whether specular colors are in a reasonable range as follows:
  + **Blue** – The specular color is too low.
  + **Orange** – The specular color is too high for dielectric materials.
  + **Pink** – The specular color is valid only for rusted or oxidized metals.


Prerequisites: [owning Debugging Issues context](crash-logging.md).
