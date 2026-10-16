# Texture Best Practices: Texture Best Practices

<a id="source-texture-best-practices"></a> <a id="source-texture-best-practices-1"></a>

As you create textures, weigh these best practices and guidelines:
+ Get the job done with as few textures as possible.
+ Keep road textures horizontal.
+ Lean on detail maps to bring detail and crispness to lower-resolution textures. Use them to lay extra grain over wood, more cracks across a concrete wall, or thin scratches onto car paint.
+ Where you can, reuse normal maps and specular maps to conserve texture memory; normal maps cost twice as much memory as regular textures. For example, with several kinds of floor tiles, brick walls, and concrete walls, author the textures so they can share one normal map and specular map.
+ Pack textures for small generic items like pipes and railings together to cut drawcalls. A house, for example, can use a wall texture, a roof texture, and a detail sheet holding all the windows, frames, and doors — saving on materials and drawcalls.
+ Don't size a texture beyond how big it ever shows up onscreen. Take a roof on a tall building that the player and camera never get near: its texture should be smaller than, say, a ground texture.
+ Use decals to break up tiled textures and make up for limited texture amounts. Dirt and stain decals are a quick way to break up tiling.
+ Use vertex colors to introduce variety, depth, and color shifts. Vertex painting together with pre-baked vertex lighting is a low-cost route to giving objects more depth and visual interest.
+ Use grayscale textures that you can color-tint to save texture memory. Cars, fences, barrels, and crates are objects that gain from this technique.
