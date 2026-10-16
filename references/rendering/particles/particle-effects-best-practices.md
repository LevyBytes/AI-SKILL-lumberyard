# Particle Effects Best Practices: Particle Effects Best Practices

<a id="source-particle-effects-best-practices"></a> <a id="source-particle-effects-best-practices-1"></a>

When weighing particle best practices, the scene's total particle count isn't the make-or-break factor. Total fill-rate, physics, and — to a degree — spawn rate carry more weight. Here are some best practices for working with particles:
+ Restrict soft particles to subemitters that sit near the ground and carry only small particles. Build matching subemitters higher up whose particles never touch the ground and therefore don't need to be soft.
+ When sharp detail isn't needed, reach for low-resolution textures and texture compression.
+ Favor an alpha texture at high or average opacity over additive blending.
+ Every second-generation effect spins up an emitter for each particle in the parent effect. Lean on this sparingly, since it can get expensive.
+ Use physicalized particles sparingly because they are expensive. Split an effect into subeffects so only a handful of large particles carry physics for looks, while the rest drop through the ground or fade out fast.
+ Rather than stacking many overlaid sprites for chaotic glow, run just two particles at once. Tune their lifetime and rotation rate with care, and set **Alpha**, **Color**, and **Size** curves that combine chaotically. Or bump up the **Emissive Lighting** parameter.
+ For large, full-screen particles, set a **Fill Rate Cost** value of 1 or higher.
+ For small particles like sparks, set a maximum distance so they don't render as tiny single-pixel dots. Use the lowest **Config spec** setting to disable small particles used in collisions.
