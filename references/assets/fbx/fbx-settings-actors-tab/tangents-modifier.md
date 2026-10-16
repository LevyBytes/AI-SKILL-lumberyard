# Fbx Settings Actors Tab: Tangents modifier

<a id="source-tangents-modifier"></a>

(Figure: The FBX Settings Actors tab Tangents modifier.)

The **Tangents** modifier produces or exports tangents and bitangents from your `.fbx` file. For the look you want in Lumberyard, work in the same tangent space you used to generate your normal maps.

Normal maps can lend a surface the appearance of more geometric detail than the mesh actually holds. A map's normals sit in tangent space, which faces the positive Z direction. Tangent space is local to the surface and serves to transform the map's normals into world space, so the material lights and renders correctly on a deforming surface like a character mesh. You can author tangents and bitangents in your third-party content application and store them as vertex attributes, then export them with the **Tangents** modifier — or have the **Tangents** modifier generate tangents while this **Actor group**'s mesh is processed.

**Tangent space**
Sets the tangent space Lumberyard uses for an actor. Pick from these options:
+ **MikkT** – Generates the tangents with MikkT, a widely adopted tangent-space solution that aims for consistency no matter how the source mesh is changed or optimized. This is the default.
+ **From FBX** – Exports the tangents straight from the FBX file.
+ **EMotion FX** – Calculates the tangents using EMotion FX.
**Warning**
The **EMotion FX** option exists only for backward compatibility and isn't recommended.

**Bitangents**
Sets how the bitangents are generated or read.
+ **Use from source** – Takes the bitangents from the FBX file or from whatever tangent generator was used (MikkT).
+ **Orthogonal** – Builds the bitangents orthogonal to the tangent and normal. This is the default.

****Normalize****
Once enabled, tangents and bitangents are normalized. **Normalize** is on by default.

****UV set****
Which UV set's index to generate tangents from. The default is **0**, the first UV set.

Prerequisites: [owning Fbx Settings Actors Tab context](actors-tab-properties.md).
