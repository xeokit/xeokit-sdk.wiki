xeokit allows you to load BIM models with IFC metadata from the file
system. This has the advantage of not needing to store your models in
the cloud, which is great if privacy and data ownership is a concern.

To do this, we load our IFC model from two files:

* a JSON file with metadata about each IFC element, and
* a glTF file containing objects with IDs matching the elements in the IFC JSON.

We load them like this:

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
    src:          "./models/schependomlaan.gltf",
    metaModelSrc: "./models/schependomlaan.json"
});

// Fit camera to model when loaded
model.on("loaded", function() {
    viewer.cameraFlight.jumpTo(model);
});
````

We can then access the metadata like so:

````javascript
const metaModel = viewer.metaScene.metaModels["myModel"];

const metaObject = metaModel.metaObjects["3NI6Sp$yf87eKCx0T$FWj3"];

const name = metaObject.name; // "stelkozijn",
const type = metaObject.type; // "IfcWindow",
const parent = metaObject.parent; // "2SWZMQPyD9pfT9q87pgXa1"
````

* [Live demo](http://xeolabs.com/xeokit-sdk/examples/#BIMOffline_Schependomlaan).
* [Tutorial](https://github.com/xeolabs/xeokit.io/wiki/Offline-BIM-Tutorial)

WWork in progress..