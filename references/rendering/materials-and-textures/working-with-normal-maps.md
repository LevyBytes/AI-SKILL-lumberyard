# Working with Normal Maps: Working with Normal Maps

<a id="source-working-with-normal-maps"></a> <a id="source-working-with-normal-maps-1"></a>

Normal maps, which are one kind of bump map, are what sell the illusion of added depth and detail on objects. Both bump maps and normal maps layer in detail without raising the polygon count, which lets them "fake" depth and features like wrinkles, scratches, and beveled edges. Where displacement mapping changes the surface itself, normal maps only affect shading — the surface still reads as flat when you view it at an angle.

A bump map records an intensity standing for the relative height (bump) of pixels as seen from the camera. Classic normal maps go a step further: along with that height they encode the direction of normals in the texture image's RGB values, which makes them more precise than bump maps.

The flavor Lumberyard uses is Tangent Space Normal Mapping, which draws either from a height map or from a high-polygon model. Inside a normal map, each color stands for a particular normal vector — the surface orientation at a point — and with tangent space normal maps that data is expressed relative to the underlying surface.

Because tangent space normal maps don't depend on the underlying geometry, the same texture works on other geometry as well. It snaps to the surface automatically no matter the mirroring, rotation, scale, or translation. Traditional object-space or world-space normal maps only handle the last two of those.

One benefit of tangent space normal maps is that the normals always face outward, so — assuming unit length — you can rebuild the normal's z coordinate from the x and y components. Once the coordinates expand from the 0..1 range into -1..1, the shader derives z with this formula: z = sqrt(1 - x*x + y*y). That lets you store normal maps in two-channel textures at 2 bytes per texel.

**Topics**
+ [Normal Mapping Best Practices](normal-mapping-best-practices.md)
+ [Using Normals with Gloss Maps](using-normals-with-gloss-maps.md)
