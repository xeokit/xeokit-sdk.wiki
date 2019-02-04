> ***See also:***
> * [BCF Viewpoints](https://github.com/xeolabs/xeokit-sdk/wiki/BCF-Viewpoints) - capturing section planes in BCF viewpoints

## Introduction

Use xeokit's [SectionPlanesPlugin](https://xeokit.github.io/xeokit-sdk/docs/class/src/viewer/plugins/SectionPlanesPlugin/SectionPlanesPlugin.js~SectionPlanesPlugin.html)
to create cross-sectional views of models to reveal inner structures.

## Example

In the example below, we'll use a [GLTFLoaderPlugin](https://xeokit.github.io/xeokit-sdk/docs/class/src/viewer/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js~GLTFLoaderPlugin.html)
to load the Schependomlaan house model. When the model has loaded, we'll slice it half with a [SectionPlanesPlugin](https://xeokit.github.io/xeokit-sdk/docs/class/src/viewer/plugins/SectionPlanesPlugin/SectionPlanesPlugin.js~SectionPlanesPlugin.html),
which creates two [SectionPlanes](https://xeokit.github.io/xeokit-sdk/docs/class/src/scene/sectionPlane/SectionPlane.js~SectionPlane.html) in the [Viewer](https://xeokit.github.io/xeokit-sdk/docs/class/src/viewer/Viewer.js~Viewer.html)'s [Scene](https://xeokit.github.io/xeokit-sdk/docs/class/src/scene/scene/Scene.js~Scene.html).

Click the image below for a [live demo](https://xeokit.github.io/xeokit-sdk/examples/#BCF_SaveViewpoint).

[![](http://xeokit.io/img/docs/BCFViewpointsPlugin/bcfViewpointSave.png)](https://xeokit.github.io/xeokit-sdk/examples/#BCF_SaveViewpoint)

[SectionPlanesPlugin](https://xeokit.github.io/xeokit-sdk/docs/class/src/viewer/plugins/SectionPlanesPlugin/SectionPlanesPlugin.js~SectionPlanesPlugin.html)

```javascript
import {Viewer} from "../src/viewer/Viewer.js";
import {GLTFLoaderPlugin} from "../src/viewer/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js";
import {SectionPlanesPlugin} from "../src/viewer/plugins/SectionPlanesPlugin/SectionPlanesPlugin.js";

// Create a viewer
const viewer = new Viewer({
     canvasId: "myCanvas"
});

// Add a GLTFModelsPlugin
const gltfLoaderPlugin = new GLTFModelsPlugin(viewer, {
     id: "GLTFModels"
});

// Add a SectionPlanesPlugin
const sectionPlanesPlugin = new SectionPlanesPlugin(viewer, {
     id: "SectionPlanes"
});

// Load a glTF model
const model = gltfLoaderPlugin.load({
     id: "myModel",
     src: "./models/gltf/mygltfmodel.gltf"
});

// When the model has loaded, create some cross-sections
model.on("loaded", function() {

    const sectionPlane1 = sectionPlanesPlugin.createSectionPlane({
        id: "mySectionPlane1",
        pos: [0,0,0],
        dir: [0.5, 0.5, 0.5]
    });

    const sectionPlane2 = sectionPlanesPlugin.createSectionPlane({
        id: "mySectionPlane2",
        pos: [0,0,0],
        dir: [0.5, -0.5, 0.5]
    });
});
````

We can get the [SectionPlanes](https://xeokit.github.io/xeokit-sdk/docs/class/src/scene/sectionPlane/SectionPlane.js~SectionPlane.html) by their IDs in the [Scene](https://xeokit.github.io/xeokit-sdk/docs/class/src/scene/scene/Scene.js~Scene.html):

```` javascript
const sectionPlane1 = viewer.scene.sectionPlanes["mySectionPlane1"];

sectionPlane1.pos = [0, 10, 0];
sectionPlane1.dir = [1.0, 0.5, 0.5];
````

Destroy a SectionPlane like this:

````javascript
secctionPlane1.destroy();
````