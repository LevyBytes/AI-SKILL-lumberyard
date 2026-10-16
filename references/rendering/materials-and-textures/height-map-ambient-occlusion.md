# Height Map Ambient Occlusion: Height Map Ambient Occlusion

<a id="source-height-map-ambient-occlusion"></a> <a id="source-height-map-ambient-occlusion-1"></a>

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

Ambient occlusion (AO) is a way of estimating, at every point in a scene, how much ambient light that point actually receives. How lit a given point is comes down to the surrounding geometry. A building's interior, say, sits more occluded — and so reads darker — than its more exposed outer walls.

Lumberyard uses height map-based ambient occlusion (AO), a fast and efficient way to deliver ambient occlusion across outdoor environments without prebaking. That makes it a fit for PC, consoles, and virtual reality headsets.

Working alongside screen space directional occlusion (SSDO), height map AO adds further shading cues that sharpen a scene's depth perception.

**To enable height map ambient occlusion**

1. Open the **Rollup Bar**, switch to the **Terrain** tab, and pick **Environment**.

1. Beneath **Terrain**, tick the **Height map AO** check box.

You can rein in how much influence height map AO exerts with clip volumes and vis areas. Each of those object types carries an **IgnoreHeightMap AO** check box that locally switches off height map AO inside the volume or area.

Evaluation runs at quarter-display resolution by default. You can change that with the **r_HeightMapAO** console variable, as the list below shows.

Heightmap AO draws on these console variables:
+ **r_HeightMapAO** – Sets the resolution at which evaluation runs. Values are: 0=off, 1=quarter resolution, 2=half resolution, 3=full resolution.
+ **r_HeightMapAOAmount** – Sets how strong the occlusion effect is once blended with the scene.
+ **r_HeightMapAORange**: – The area around the viewer that height map AO affects.
+ **r_HeightMapAOResolution** – The texture resolution of the height map used to approximate the scene.
