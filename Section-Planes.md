Use xeokit's [SectionPlanesPlugin](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/SectionPlanesPlugin/SectionPlanesPlugin.js~SectionPlanesPlugin.html)
to create cross-sectional views of models to reveal inner structures.

## Example

In the example below, we'll use a [GLTFLoaderPlugin](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js~GLTFLoaderPlugin.html)
to load the Schependomlaan house model. When the model has loaded, we'll slice it half with a [SectionPlanesPlugin](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/SectionPlanesPlugin/SectionPlanesPlugin.js~SectionPlanesPlugin.html).

Click the image below for a [live demo](http://xeolabs.com/xeokit-sdk/examples/#BCF_SaveViewpoint) of how the viewpoint is saved.

[![](http://xeokit.io/img/docs/BCFViewpointsPlugin/bcfViewpointSave.png)](http://xeolabs.com/xeokit-sdk/examples/#BCF_SaveViewpoint)

[SectionPlanesPlugin](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/SectionPlanesPlugin/SectionPlanesPlugin.js~SectionPlanesPlugin.html)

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

