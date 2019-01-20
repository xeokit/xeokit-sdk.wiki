[xeokit](http://xeokit.io) allows us to load BIM models with IFC metadata from the file
system. This has the advantage of not needing to store our models in
the cloud, which may be useful if privacy and data ownership are concerns.

xeokit can also load BIM models from a BIMServer - see [Viewing Models from BIMServer](https://github.com/xeolabs/xeokit-sdk/wiki/Viewing-Models-from-BIMServer).

## Example

Click the image below for a [live demo](http://xeolabs.com/xeokit-sdk/examples/#BIMOffline_OTCConferenceCenter).

[![](http://xeokit.io/img/docs/GLTFModelsPlugin/conferenceCenter.png)](http://xeolabs.com/xeokit-sdk/examples/#BIMOffline_OTCConferenceCenter)

We load our IFC model from two files:

* a JSON file containing metadata about each IFC element, and
* a [glTF](https://www.khronos.org/gltf/) file containing objects with IDs matching the elements in the IFC JSON.

The code snippets below show how it's done. We'll create a [Viewer](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/Viewer.js~Viewer.html), to which
we'll add a [GLTFLoaderPlugin](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js~GLTFLoaderPlugin.html), with which we'll load our model:

````javascript
// Create a Viewer
const viewer = new Viewer({
    canvasId: "myCanvas"
});

// Add a GLTFLoaderPlugin
const gltfLoader = new GLTFLoaderPlugin(viewer);

// Load glTF and metadata
const model = gltfLoader.load({
    id: "myModel",
    src:          "./models/OTCConferenceCenter.gltf",
    metaModelSrc: "./models/OTCConferenceCenter.json"
});

// Fit camera to model when loaded
model.on("loaded", function() {
    viewer.cameraFlight.jumpTo(model);
});
````

The GLTFModelPlugin has created a [Node](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/nodes/Node.js~Node.html) within
the Viewer's [Scene](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/scene/Scene.js~Scene.html) that represents our model,
along with a [MetaModel](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/metadata/MetaModel.js~MetaModel.html)
that contains a [MetaObject](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/metadata/MetaObject.js~MetaObject.html) for
each of our model's IFC elements.

We can then get metadata on each element like this:

````javascript
// Get matadata on our model
const metaModel = viewer.metaScene.metaModels["myModel"];

// Get metadata on an element
const metaObject = metaModel.metaObjects["3NI6Sp$yf87eKCx0T$FWj3"];

const name = metaObject.name; // "stelkozijn",
const type = metaObject.type; // "IfcWindow",
const parent = metaObject.parent; // "2SWZMQPyD9pfT9q87pgXa1"
````

## Creating the Files

Potentially, we can generate our glTF and JSON files via some sort of custom
automated server-side pipeline.

However, for the purpose of demonstrating xeokit, I used open source CLI
tools to convert the IFC into glTF, and my own node.js-based client for BIMServer
to generate the JSON metadata. Read more about that in the tutorial on
[Creating Files for Offline BIM](https://github.com/xeolabs/xeokit-sdk/wiki/Creating-Files-for-Offline-BIM).

