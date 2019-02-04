> ***See also:***
> * [Scene Graphs](https://github.com/xeolabs/xeokit-sdk/wiki/Scene-Graphs) - using the standard scene graph representation
> * [High Performance Model Representation](https://github.com/xeolabs/xeokit-sdk/wiki/High-Performance-Model-Representation) - performance scene representation for huge models

## Introduction

xeokit supports several types of material workflow, from physically-based materials for realism, to non-realistic Phong and Lambertian materials for low memory usage
and efficient rendering for high-detail models.

In this tutorial you'll get an overview of the materials that are available in xeokit.

## Contents

- [Physically-Based Materials](#physically-based-materials)
- [Non-Realistic Materials](#non-realistic-materials)
  * [Blinn/Phong Materials](#blinn-phong-materials)
  * [Lambertian Materials](#lambertian-materials)
- [Replacing Model Materials with LambertMaterials](#replacing-model-materials-with-lambertmaterials)

## Physically-Based Materials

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

Click the image below for a [live demo](https://xeokit.github.io/xeokit-sdk/examples/#materials_MetallicMaterial) of xeokit's physically-based *metallic* material workflow.

[![](http://xeokit.io/img/pbr300x200.png)](https://xeokit.github.io/xeokit-sdk/examples/#materials_MetallicMaterial)

At the lowest level within the SDK, xeokit's 3D engine supports these workflows with
its [MetallicMaterial](https://xeokit.github.io/xeokit-sdk/docs/class/src/scene/materials/MetallicMaterial.js~MetallicMaterial.html) and
[SpecularcMaterial](https://xeokit.github.io/xeokit-sdk/docs/class/src/scene/materials/SpecularMaterial.js~SpecularMaterial.html)
components.

At a higher level, xeokit loads glTF 2.0 models containing these workflows via
its [GLTFLoaderPlugin](https://xeokit.github.io/xeokit-sdk/docs/class/src/viewer/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js~GLTFLoaderPlugin.html).

## Non-Realistic Materials

Physically-based materials are overkill for models that focus
on describing structure (eg. MEP), and are inefficient for models that
contain huge numbers of unique objects.

### Blinn/Phong Materials

For a lower memory footprint for models that need to show shiny
smoothly-shaded surfaces or textures, xeokit supports the non-realistic
Blinn/Phong rendering model.

At the lowest level within the SDK, xeokit's 3D engine supports Blinn/Phong
with its [PhongMaterial](https://xeokit.github.io/xeokit-sdk/docs/class/src/scene/materials/PhongMaterial.js~PhongMaterial.html)
component, while at a higher level most of its model loading plugins
support Blinn/Phong either by default, or as specified by the model data.

Click the image below for a [live demo](https://xeokit.github.io/xeokit-sdk/examples/#loading_OBJ_SportsCar) of a
CAD model with Blinn/Phong materials.

[![](http://xeokit.io/img/docs/OBJLoaderPlugin/sportscarUnexploded.png)](https://xeokit.github.io/xeokit-sdk/examples/#loading_OBJ_SportsCar)

### Lambertian Materials

Use xeokit's Lambertian materials when you require low memory footprint and
high rendering efficiency for high-detail models.

While the PBR and Blin/Phong material types specify a collection of attributes
for each material, a Lambertian material has only an RGBA color. These use less memory,
and a very simple shader within xeogl's core 3D engine.

At the lowest level within the SDK, xeokit's 3D engine supports Lambertian
materials with its [LambertMaterial](https://xeokit.github.io/xeokit-sdk/docs/class/src/scene/materials/LambertMaterial.js~LambertMaterial.html)
component, while at the higher level most of its model loading plugins are able to
override the materials specified by model data with Lambert materials.

Click the image below for a [live demo](https://xeokit.github.io/xeokit-sdk/examples/#BIMOffline_Schependomlaan) of a
BIM model with Lambertian materials.

[![](http://xeokit.io/img/docs/BIMServerLoaderPlugin/schependomlaan.png)](https://xeokit.github.io/xeokit-sdk/examples/#BIMOffline_Schependomlaan)


## Replacing Model Materials with LambertMaterials

When models have many objects, and we only care about what they represent
in terms of structure, we can optionally replace their
materials with [LambertMaterials](https://xeokit.github.io/xeokit-sdk/docs/class/src/scene/materials/LambertMaterial.js~LambertMaterial.html)
as we load them, in order to save memory and render them more efficiently.

Here's a portion of the example from [Importing Models](https://github.com/xeolabs/xeokit-sdk/wiki/Importing-Models), this time
with materials replaced by [LambertMaterials](https://xeokit.github.io/xeokit-sdk/docs/class/src/scene/materials/LambertMaterial.js~LambertMaterial.html):

```` JavaScript
import {Viewer} from "../src/viewer/Viewer.js";
import {Node} from "../src/scene/nodes/Node.js";
import {OBJLoaderPlugin} from "../src/viewer/plugins/OBJLoaderPlugin/OBJLoaderPlugin.js";
import {GLTFLoaderPlugin} from "../src/viewer/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js";

 const viewer = new Viewer({
     canvasId: "myCanvas"
 });

 const objLoader = new OBJLoaderPlugin(viewer);
 const gltfLoader = new GLTFLoaderPlugin(viewer);

 new Node(viewer.scene, {

     scale: [.5, .5, .5], // Scale the whole scene down a bit

     children: [

         // Car

         objLoader.load({
             id: "myCarModel",
             src: "./models/obj/sportsCar/sportsCar.obj",
             position: [-5, -1, 0],

             lambertMaterial: true // <<--- Replace materials with LambertMaterial
         }),

         // House

         gltfLoader.load({
             id: "myHouseModel",
             src: "./models/gltf/schependomlaan/scene.gltf",
             rotation: [0, 50, 0],
             edges: true,

             lambertMaterial: true // <<--- Replace materials with LambertMaterial
         })
     ]
 });
````


## Gamma Correction

TODO