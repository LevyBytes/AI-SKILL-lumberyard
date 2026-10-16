# Particles Attributes Reference: Particles Attributes Reference

<a id="source-particles-attributes-reference"></a> <a id="source-particles-attributes-reference-1"></a>

| --- |
| This topic covers tools and features that are legacy. To use legacy tools in Lumberyard Editor, turn off the CryEntity Removal gem with either the Project Configurator or the command line. For more on legacy features, consult the Lumberyard Legacy Reference. |

Inside the **Particle Editor**, you can change how both emitters and particles look and act. Every available parameter lives in the **Attributes** pane. Aside from a parameter's base value, most numeric parameters can vary randomly across a particle or emitter lifetime.

A few parameters carry extra settings:
+ **Random** – Sets how far a particle's parameter value strays from the default of `0` (meaning no variation).
+ **Strength Over Emitter Life** – Drives the alpha strength across the particle's lifetime. It applies to finite particles only, and has no impact when set to continuous.
+ **Strength Over Particle Life** – Drives the alpha strength across the lifetime of one individual particle. You might use it, for instance, to make a smoke particle fade away once its lifetime ends. Where you bring the value down to zero decides whether the particle fades sooner or later.

**Topics**
+ Using the Curve Editor in the Particle Editor
+ Advanced Attribute
+ Audio Attribute
+ Collision Attribute
+ Comment Attribute
+ Configuration Attribute
+ Emitter Attribute
+ Lighting Attribute
+ Movement Attribute
+ Particles Attribute
+ Rotation Attribute
+ Size Attribute
+ Visibility Attribute
