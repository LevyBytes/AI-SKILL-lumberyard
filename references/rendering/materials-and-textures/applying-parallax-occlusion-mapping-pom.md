# Applying Parallax Occlusion Mapping \(POM\): Applying Parallax Occlusion Mapping \(POM\), Applying Parallax Occlusion Mapping (POM)

<a id="source-applying-parallax-occlusion-mapping-pom"></a> <a id="source-applying-parallax-occlusion-mapping-pom-1"></a>

Work through the procedure below to apply POM.

**To apply Parallax Occlusion Mapping**

1. From Lumberyard Editor, click **Tools**, **Material Editor**.

1. Within the left tree, pick the asset you want.

1. In the right pane, under **Shader Generation Params**, enable **Offset bump mapping** and **Parallax occlusion mapping**.

1. Under **Shader Params**, tune the values of the parameters below.

1. **Height bias** – Shifts the plane on which the displacement gets applied. Doing so closes gaps in meshes and stops objects from displacing other objects positioned above them.

1. **POM Displacement** – Controls the POM depth. Raising the value deepens the effect.

1. **Self shadow strength** – Adjusts how strong the self-shadowing is. A higher value lays down more shadowing.

1. Under **Texture Maps**, fill in the paths to the various textures.
