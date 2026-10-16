# Adding particle effects: Adding particle effects

<a id="source-adding-particle-effects"></a> <a id="source-adding-particle-effects-1"></a>

Lumberyard ships with an advanced particle effects system you can use to fake explosions, fire, smoke, sparks, water spray, fog, snow, rain, and more. Use the **Particle Editor** to build and manage particle effects in your game. You can drop particle emitters into your level, attach them to an object, set up a material for a custom effect, and steer these effects from **Script Canvas** and the Track View.

Lumberyard renders particles through two shaders:
+ Particles Shader – Renders particle effects that respond to light. These can throw shadows and produce reflections.
+ ParticleImposter Shader – Renders mesh particle effects that don't respond to light. These throw no shadows and produce no reflections.

**Topics**
+ Using the Particle Editor
+ Particle Effects Best Practices
+ Advanced Particle Techniques
+ Particle Debugging with Console Variables
