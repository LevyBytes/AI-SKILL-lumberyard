# Finding the Material Parameter Name: Finding the Material Parameter Name

<a id="source-finding-the-material-parameter-name"></a> <a id="source-finding-the-material-parameter-name-1"></a>

Some **Script Canvas** editor nodes let you supply material parameter names. Within the **Material Editor**, those names live in these sections:
+ **Opacity Settings**
+ **Lighting Settings**
+ **Shader Params**

The **Opacity Settings** and **Lighting Settings** sections hold the common parameters, while the **Shader Params** section holds the ones tied to whichever shader is selected.

Illustration: Find material parameter names in the Material Editor in Lumberyard Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-param-names.md)).

**To find the material parameter name**

1. In Lumberyard Editor, choose **Tools**, **Material Editor**.

1. Within the **Material Editor**, browse to the material file.

1. Hovering over a parameter in the **Opacity Settings**, **Lighting Settings**, and **Shader Params** sections reveals its script parameter name.
**Example**

In the case of **Diffuse Color (Tint)**, the script parameter name reads **diffuse**.
Illustration: Find script parameter names in the Material Editor in Lumberyard Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-param-names.md)).
**Example**

In the case of **Emittance Map Gamma**, the script parameter name reads **EmmitanceMapGamma**.
Illustration: Find shader-specific script parameter names in the Material Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-param-names.md)).

Every material ships with the parameter names listed below built in and commonly available.

**Material Param Names**

| Param | Type | Display Name | Description |
| --- | --- | --- | --- |
| opacity | Float | Opacity | Controls the degree of transparency, where 0 to 99 drives Alpha Blend while 100 yields Opaque and Alpha Test. |
| alpha | Float | AlphaTest | Applies the alpha mask and sharpens the transparent edge; 0 to 50 leans toward white, 50 to 100 leans toward black. |
| diffuse | Color | Diffuse Color (Tint) | Adds a tint to the material's diffuse color. Keep it white for physically based materials. |
| specular | Color | Specular Color | The hue and shininess of the reflective highlights. |
| shininess | Float | Smoothness | A smoothness or glossiness value that mimics how light reflects off the surface. |
| emissive_intensity | Float | Emissive Intensity (kcd/m2) | A brightness value mimicking light cast from the surface, giving an object a glow. |
| emissive_color | Color | Emissive Color | Adds a tint to the emissive color. |
