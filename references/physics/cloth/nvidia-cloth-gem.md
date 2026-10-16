# NVIDIA Cloth gem: NVIDIA Cloth gem, Functionality provided by the NVIDIA Cloth gem, Enable the NVIDIA Cloth gem

<a id="source-nvidia-cloth-gem"></a> <a id="source-nvidia-cloth-gem-1"></a> <a id="source-functionality-provided-by-the-nvidia-cloth-gem"></a> <a id="source-enable-the-nvidia-cloth-gem"></a>

This feature is in preview release and is subject to change.

Simulated fabric helps make environments and characters feel more alive. Drawing on the NVIDIA Cloth library, the **NVIDIA Cloth** gem delivers quick and stable cloth simulation inside Amazon Lumberyard.

For information on using **NVIDIA Cloth**, see [Simulate cloth with NVIDIA Cloth](simulate-cloth-with-nvidia-cloth.md).

### Functionality provided by the NVIDIA Cloth gem

Here is what the NVIDIA Cloth gem brings:
+ A **Cloth** modifier available for Mesh and Actor import inside **FBX Settings**.
+ A **Cloth** component for any entity holding a **Mesh** or **Actor** component.
+ Cloth colliders you can attach to actors within **Animation Editor**.
+ Example Mesh and Actor assets plus slices, found under: *lumberyard_version*\dev\Gems\NvCloth\Assets\
+ A public C++ API through which other systems and gems can reach cloth simulation functionality.

### Enable the NVIDIA Cloth gem

Turning on the NVIDIA Cloth gem takes the following:

**Note**
Out of the box, NVIDIA Cloth runs its simulation on the CPU. For GPU-accelerated NVIDIA Cloth simulation, work through the install steps at: [GPU cloth simulation with NVIDIA CUDA](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-gpu.md)

1. Through [Project Configurator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-projects.md), add the **NVIDIA Cloth** gem to your project. This gem depends on the gems below:
   + **LmbrCentral**
   + **Emotion FX Animation**

1. Configure your project with this command.

```
   lmbr_waf configure
```

1. Build your project with this command.

```
   lmbr_waf build_win_x64_vs2019_profile -p all --progress
```

For more information on gems, see the [Gems system documentation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md).
