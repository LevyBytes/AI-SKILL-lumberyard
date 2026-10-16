# GPU cloth simulation with NVIDIA CUDA

<a id="source-gpu-cloth-simulation-with-nvidia-cuda-building-game-assets-for-macos-games-permissions-metadata-for-resource-definitions-configuring-the-physx-system-"></a> <a id="source-overview"></a> <a id="source-gpu-cloth-simulation-with-nvidia-cuda"></a> <a id="source-gpu-cloth-simulation-with-nvidia-cuda-1"></a> <a id="source-gpu-cloth-simulation-requirements"></a> <a id="source-installing-nvidia-cuda-toolkit-with-setup-assistant"></a>

This feature is in preview release and is subject to change.

On Windows 10, the **NVIDIA Cloth** gem can use **NVIDIA CUDA**. Once CUDA is enabled for cloth, the simulation shifts from the CPU onto the GPU. That hands the GPU's full compute power to running larger numbers of more elaborate cloth instances while freeing the CPU for everything else.

For more information about NVIDIA CUDA, visit the [ NVIDIA CUDA] portal.

**Contents**
+ [GPU cloth simulation requirements](gpu-cloth-simulation-requirements.md)
+ [Installing NVIDIA CUDA Toolkit with Setup Assistant](gpu-cloth-simulation-requirements.md)
+ [Enable NVIDIA CUDA for cloth simulation](enable-nvidia-cuda-for-cloth-simulation.md)
+ [Releasing your project with NVIDIA CUDA](enable-nvidia-cuda-for-cloth-simulation.md)

### GPU cloth simulation requirements
+ Microsoft Windows 10
+ NVIDIA CUDA Toolkit 10.1.168 or newer
+ NVIDIA graphics card with CUDA support - Visit the [ NVIDIA CUDA GPU] support portal for information.
+ NVIDIA driver version 418.96 or newer - The latest driver version is recommended.

### Installing NVIDIA CUDA Toolkit with Setup Assistant

Setup Assistant can handle installing the NVIDIA CUDA Toolkit. Look for the install link on the **Install Software** page, within the **Optional software** group.

1. Run Setup Assistant.

1. Pick **Install Software** and scroll to the **Optional software** group.

1. Pick **Get it** next to **NVIDIA CUDA Toolkit**.
Illustration: CUDA Toolkit installation in Amazon Lumberyard. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-gpu.md)).

1. A browser opens to the NVIDIA CUDA Toolkit Download page. Follow that page's prompts to grab the toolkit build that matches your system.

1. Launch the NVIDIA CUDA Toolkit installer and step through its prompts using Express installation.
**Note**
Should the NVIDIA CUDA Express install fail, try the following:
Rerun the installer, this time choosing **Custom Installation**, and select only these items: **CUDA Development Compiler** and **CUDA Runtime Libraries**.
Bring the graphics card driver up to the newest version and try the install again.
On a laptop, the vendor's graphics-card drivers may not work with CUDA, so check the manufacturer's site for the latest drivers.

1. Press the **refresh** button in the top-right corner of **Lumberyard Setup Assistant**. When the NVIDIA CUDA Toolkit is found, it shows as **Installed**.
