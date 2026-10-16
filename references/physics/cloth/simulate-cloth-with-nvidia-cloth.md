# Simulate cloth with NVIDIA Cloth

<a id="source-simulate-cloth-with-nvidia-cloth-cloth-for-mesh-components-advanced-particle-techniques-particle-debugging-with-console-variables-"></a> <a id="source-overview"></a> <a id="source-simulate-cloth-with-nvidia-cloth"></a> <a id="source-simulate-cloth-with-nvidia-cloth-1"></a> <a id="source-nvidia-cloth-features"></a> <a id="source-using-nvidia-cloth"></a> <a id="source-nvidia-cloth-references"></a>

This feature is in preview release and is subject to change.

Using **NVIDIA Cloth** in Amazon Lumberyard, you can build believable cloth simulations for entities that hold **Actor** or **Mesh** components. The **NVIDIA Cloth** gem hands you a component that simulates cloth on any mesh once a **Cloth** modifier has been applied to it in **FBX Settings**.

Working with **NVIDIA Cloth** requires that you enable the [NVIDIA Cloth gem](nvidia-cloth-gem.md).

### NVIDIA Cloth features

+ Apply cloth data to meshes imported from `.fbx` files.
+ Add cloth simulation to entities containing **Mesh** and **Actor** components.
+ Cloth mesh simplification and static triangle removal allow you to use complex cloth meshes and yield faster cloth simulation.
+ Define **Inverse mass**, **Motion constraints**, and **Backstop** per cloth particle with vertex color streams you create.
+ Blend between cloth simulation and actor keyframe animation with motion constraints.
+ Add cloth colliders to actors with **Animation Editor**.
+ Add local wind forces to your cloth simulations or use force regions to simulate wind.
+ Simulate cloth in parallel across available CPU cores, or simulate cloth on a discrete GPU that supports NVIDIA CUDA (Windows 10 only).
+ **NVIDIA Cloth** gem's public API allows other systems and gems to access cloth simulation functionality.
+ Debug cloth simulations and constraints with real-time cloth debug visualizations.

### Using NVIDIA Cloth

[Cloth component](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-cloth.md) - Cloth component reference.

[Cloth for Mesh components](cloth-for-mesh-components.md) - Create cloth for entities containing **Mesh** components.

[Cloth for Actor components](cloth-for-actor-components.md) - Create cloth for entities containing **Actor** components.

[Per vertex properties for cloth](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-vertex-data.md) - Use per vertex properties to define the **Inverse mass**, **Motion constraints**, and **Backstop** to create higher quality and more predictable cloth simulations.

[Cloth simulation constraints](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-constraints.md) - An overview of how **Motion constraints** and **Backstop** work to improve the results of cloth simulations.

[Cloth visual debugger](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-debugging.md) - Enable the visual debugger for cloth simulations.

[GPU cloth simulation with NVIDIA CUDA](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-gpu.md) - Install NVIDIA CUDA to enable GPU acceleration for NVIDIA Cloth.

### NVIDIA Cloth references

[NVIDIA Cloth documentation] at the NVIDIA GAMEWORKS developer portal.
