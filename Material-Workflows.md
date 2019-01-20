xeokit-sdk support several types of materials, from physically-based materials for
realistic rendering, to non-realistic Phong and Lambertian materials for
higher memory and rendering performance when viewing large models.

## Physically-Based Materials

Click the image below for a [live demo](http://xeolabs.com/xeokit-sdk/examples/#materials_MetallicMaterial).

[![](http://xeokit.io/img/pbr300x200.png)](http://xeolabs.com/xeokit-sdk/examples/#materials_MetallicMaterial)

Physically based rendering, or PBR, is a shading model in computer graphics
that seeks to render graphics in a way that more accurately models the flow
of light in the real world. PBR uses real world values for material attributes,
to provide results that are more accurate and consistent under all lighting conditions.

For an introduction to PBR concepts, check out the [Allegorithmic PBR Guide](https://www.allegorithmic.com/pbr-guide).

xeokit supports both the *metallic-roughness* and *specular-glossiness* PBR
workflows, within the same scenes. Metallic-roughness is best for rendering conductors,
while specular-glossiness is best for rendering dielectric materials, such as glass
and plastic. In practice, however, metallic-roughness is usually expressive enough
for all purposes.

At the lowest level within the SDK, xeokit's 3D engine supports these workflows with
its [MetallicMaterial](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/materials/MetallicMaterial.js~MetallicMaterial.html) and
[SpecularcMaterial](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/materials/SpecularMaterial.js~SpecularMaterial.html)
components.

At a higher level, xeokit loads glTF 2.0 models containing these workflows via
its [GLTFLoaderPlugin](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js~GLTFLoaderPlugin.html).

## Non-Realistic Materials

While physically-based materials are great for rendering realistic previews of
things like building interiors, they are inefficient for rendering the
large numbers of objects typically found in the likes of mechanical, engineering
and plumbing (MEP) models.

WIP



