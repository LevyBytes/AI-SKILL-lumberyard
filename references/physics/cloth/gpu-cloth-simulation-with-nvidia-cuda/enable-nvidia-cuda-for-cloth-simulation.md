# GPU cloth simulation with NVIDIA CUDA: Enable NVIDIA CUDA for cloth simulation, Releasing your project with NVIDIA CUDA

<a id="source-enable-nvidia-cuda-for-cloth-simulation"></a> <a id="source-releasing-your-project-with-nvidia-cuda"></a>

Running cloth simulation on the GPU through NVIDIA CUDA means configuring and rebuilding your project, then switching on NVIDIA CUDA in your PC configuration file.

1. Through Project Configurator, add the **NVIDIA Cloth Gem** to your project.

1. Configure your project with this command.
**Note**
Launch a fresh command prompt and go to `lumberyard_version\dev\` before running the commands below. Don't reuse an already-open command prompt.

```
   lmbr_waf configure
```

1. Confirm in the output that NVIDIA CUDA was detected.

` [INFO] Detected NVIDIA CUDA SDK at: C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v10.1 `

1. Build your project with this command.

```
   lmbr_waf build_win_x64_vs2019_profile -p all --progress
```

1. Append the line below to the `system_windows_pc.cfg` file in `lumberyard_version\dev\`.

`cloth_EnableCUDA = 1`

1. Launch Lumberyard Editor, which also starts the Asset Processor in the background.

1. Confirm the NVIDIA Cloth Gem is simulating cloth on the GPU by watching for this line in the game log or the editor console output:

`NVIDIA NvCloth Gem using GPU (CUDA) for cloth simulation`

### Releasing your project with NVIDIA CUDA

Your release builds run fine on end users' PCs without the NVIDIA CUDA Toolkit being installed.

Cloth simulations move to the GPU automatically whenever a CUDA-compatible GPU is present. Without such a GPU, the simulation falls back to the CPU.

For more information about release builds, see [Building Lumberyard projects](../../../projects/building-lumberyard-projects.md).


Prerequisites: [owning command, object or section context](gpu-cloth-simulation-requirements.md).
