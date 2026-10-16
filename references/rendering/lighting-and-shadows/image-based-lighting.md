# Image\-Based Lighting: Image\-Based Lighting, Image-Based Lighting

<a id="source-image-based-lighting"></a> <a id="source-image-based-lighting-1"></a>

Image-based lighting is a rendering approach in which complex lighting is held in an environment map that gets projected onto a scene. Put plainly, a light probe or environment map is simply an image wrapped on a sphere.

An image whose colors fall within a small fixed band (0-255 on monitor displays) counts as LDR (low dynamic range). Move to HDR (high dynamic range) and a number of rendering effects turn sharper and more accurate (DOF, motion blur, bloom, dark materials, global illumination). The texture formats worth using vary with the image itself and with how much compression you need.

A close approximation of diffuse lighting comes from diffuse-convolving an environment map, which once more can be kept as a cube map. Bilinear filtering lets that texture run at a rather low resolution. You don't need mip maps here; in fact, including them can degrade the result, because the GPU computes ordinary mip mapping over each 2x2 pixel block, and artifacts from those 2x2 blocks may start to show.
