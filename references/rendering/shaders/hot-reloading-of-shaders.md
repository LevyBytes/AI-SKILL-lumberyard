# Hot Reloading of Shaders: Hot Reloading of Shaders

<a id="source-hot-reloading-of-shaders"></a> <a id="source-hot-reloading-of-shaders-1"></a>

Lumberyard handles hot reloading of shaders, so the moment you edit and save a shader file it reloads on its own and you can see the outcome right away in a test level.

Hot reloading depends on the shader files being copied to the right locations, plus these requirements:
+ Into the dev\system.cfg file, drop the following lines:

```
   sys_PakPriority=0 
```
+ At the Console, enter `r_reloadshaders 1.` You only need this inside the game executable; within Lumberyard Editor a shader reloads on its own whenever you edit it.
+ For Lumberyard, copy the shader files into the `dev\Lumberyard\Shaders` directory.
