> ***See also:***
> * [Viewing Models from BIMServer](https://github.com/xeokit/xeokit-sdk/wiki/Viewing-Models-from-BIMServer) - loading IFC models from BIMServer
> * [High-Performance-Model-Representation](https://github.com/xeokit/xeokit-sdk/wiki/High-Performance-Model-Representation) - high performance scene representation for huge models
> * [Importing Models](https://github.com/xeokit/xeokit-sdk/wiki/Importing-Models) - loading models from other formats

## Introduction

xeokit provides two plugins for loading IFC geometry and metadata from the file system:

* [GLTFLoaderPlugin](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js~GLTFLoaderPlugin.html) - loads geometry from ````.glTF```` and IFC metadata from JSON
* [XKTLoaderPlugin](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/XKTLoaderPlugin/XKTLoaderPlugin.js~XKTLoaderPlugin.html) - loads geometry from ````.xkt```` format and metadata from JSON
  
Though loading from different formats, these plugins are virtually functionally identical. In this tutorial, we'll use the GLTFLoaderPlugin, but almost everything in this tutorial can also be done using the XKTLoaderPlugin.

## Contents

- [Example](#example)
- [Setting Initial States for IFC Types](#setting-initial-states-for-ifc-types)
- [Masking what IFC Types are Loaded](#masking-what-ifc-types-are-loaded)
- [Prioritizing the order in which IFC Types are Loaded](#prioritizing-the-order-in-which-ifc-types-are-loaded)
- [Creating the Files](#creating-the-files)

## Example

Click the image below for a [live demo](https://xeokit.github.io/xeokit-sdk/examples/#BIMOffline_glTF_OTCConferenceCenter).

[![](http://xeokit.io/img/docs/GLTFLoaderPlugin/conferenceCenter.png)](https://xeokit.github.io/xeokit-sdk/examples/#BIMOffline_glTF_OTCConferenceCenter)

## Loading a Model

We load our IFC model from two files:

* a JSON file containing metadata about each IFC element, and
* a [glTF](https://www.khronos.org/gltf/) file containing objects with IDs matching the elements in the IFC JSON.

The code snippets below show how it's done. We'll create a [Viewer](https://xeokit.github.io/xeokit-sdk/docs/class/src/viewer/Viewer.js~Viewer.html), to which
we'll add a [GLTFLoaderPlugin](https://xeokit.github.io/xeokit-sdk/docs/class/src/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js~GLTFLoaderPlugin.html), with which we'll load our model:

````javascript
import {Viewer} from "./../src/viewer/Viewer.js";
import {GLTFLoaderPlugin} from "./../src/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js";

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

## Accessing Objects

After loading, the GLTFLoaderPlugin has created [Entities](https://xeokit.github.io/xeokit-sdk/docs/class/src/viewer/scene/Entity.js~Entity.html) to represent our model
and its objects, which we can find by ID.

Through the Entity's, we can control the objects, updating their visibilities, enabling effects, querying boundaries, and so on.

We can find our model and object [Entities](https://xeokit.github.io/xeokit-sdk/docs/class/src/viewer/scene/Entity.js~Entity.html) like this:

````javascript
const theModel = viewer.scene.models["myModel"];
const anObject = viewer.scene.objects["3NI6Sp$yf87eKCx0T$FWj3"];
````

Let's update the state of our model and one of its objects:

````javascript

// Controlling model visibility
theModel.visibility = false;
theModel.visibility = true;

// Controlling object visibility
myObject.visibility = false;
myObject.visibility = true;

// Highlight an object
myObject.highlighted = true;

// Get an object's axis-aligned World-space boundary
const boundary = myObject.aabb;

// Fly camera to an object
viewer.cameraFlight.flyTo(myObject);
````

## Getting Metadata

The plugin has also created a [MetaModel](https://xeokit.github.io/xeokit-sdk/docs/class/src/viewer/metadata/MetaModel.js~MetaModel.html) that provides IFC metadata for our model, along with with a [MetaObject](https://xeokit.github.io/xeokit-sdk/docs/class/src/viewer/metadata/MetaObject.js~MetaObject.html) for each object.

We can get IFC metadata for the model and its objects like this:

````javascript
// Get matadata on our model
const metaModel = viewer.metaScene.metaModels["myModel"];

// Get metadata on an object
const metaObject = viewer.metaScene.metaObjects["3NI6Sp$yf87eKCx0T$FWj3"];

const name = metaObject.name; // "stelkozijn",
const type = metaObject.type; // "IfcWindow",
const parent = metaObject.parent; // "2SWZMQPyD9pfT9q87pgXa1"
````

## Setting Initial States for IFC Types

When loading metadata, GLTFLoaderPlugin will also by default apply certain
initial states to objects whose types match known standard IFC types. For example,
setting ````IfcSpace```` types invisible and unpickable, setting ````IfcWindow````
types blue and transparent, etc.

GLTFLoaderPlugin has a default map of these states, but we can override
that as needed to apply our own states. In the example below, our map is
the same as the default, except that we'll set ````IfcWall```` types purple.

The ````priority```` properties are used to set the order in which the objects 
load, which we'll explain a couple of sections down.

Click the image below for a [live demo](https://xeokit.github.io/xeokit-sdk/examples/#BIMOffline_glTF_objectDefaults).

[![](http://xeokit.io/img/docs/GLTFLoaderPlugin/objectDefaults.png)](https://xeokit.github.io/xeokit-sdk/examples/#BIMOffline_glTF_objectDefaults)


````javascript
// Define our own custom initial states for objects

 const myObjectDefaults = {
    IfcWall: {
        colorize: [ 0.537255, 0.537255, 0.837255],
        priority: 0
    },
    IfcRoof: {
        colorize: [0.837255, 0.203922, 0.270588],
        priority: 0
    },
    IfcSlab: {
        colorize: [0.837255, 0.603922, 0.670588],
        priority: 0
    },
    IfcDoor: {
        colorize: [0.637255, 0.603922, 0.670588],
        priority: 1
    },
    IfcStair: {
        colorize: [0.637255, 0.603922, 0.670588],
        priority: 2
    },
    IfcColumn: {
        colorize: [0.137255, 0.403922, 0.870588],
        priority: 3
    },
    IfcSpace: {
        colorize: [0.137255, 0.403922, 0.870588],
        pickable: false,
        visible: false,
        opacity: 0.5,
        priority: 3
    },
    
    //...

    DEFAULT: { // All other types get this color
        colorize: [0.5, 0.5, 0.5]
    }
};

// Use our custom initial default states for object Entities

const model = gltfLoader.load({
    id: "myModel",
    src: "./models/gltf/duplex/scene.gltf",
    metaModelSrc: "./metaModels/duplex/metaModel.json",

    objectDefaults: myObjectDefaults
});
````

## Masking what IFC Types are Loaded

We can optionally load only those objects that have the specified IFC types. In the example below, we'll load only the objects that represent walls, in order to create a plan view.

Click the image below for a [live demo](https://xeokit.github.io/xeokit-sdk/examples/#BIMOffline_glTF_includeTypes_PlanView).

[![](http://xeokit.io/img/docs/GLTFLoaderPlugin/planView.png)](https://xeokit.github.io/xeokit-sdk/examples/#BIMOffline_glTF_includeTypes_PlanView)


````javascript
const model = gltfLoader.load({
    id: "myModel",
     src: "./models/gltf/OTCConferenceCenter/scene.gltf",
     metaModelSrc: "./metaModels/OTCConferenceCenter/metaModel.json",
     includeTypes: ["IfcWallStandardCase"]
});
````

 We can also optionally load only those objects that **do not** have the specified IFC types. In the example below, we'll load only the objects that do not represent empty spaces.

````javascript
const model = gltfLoader.load({
    id: "myModel",
     src: "./models/gltf/OTCConferenceCenter/scene.gltf",
     metaModelSrc: "./metaModels/OTCConferenceCenter/metaModel.json",
     excludeTypes: ["IfcSpace"]
});
 ````
## Prioritizing the order in which IFC Types are Loaded

 Notice the ````priority```` properties on the the ````myObjectStates```` map above. That property allows us to set the order in which the ````GLTFLoaderPlugin```` loads objects, based on their IFC types. 

In our example, ````GLTFLoaderPlugin```` will load ````IfcWall````, ````IfcRoof```` and ````IfcSlab```` objects first, begin rendering those, then load ````IfcStair````objects, then ```IfcColumn``` objects, and so on.

This provides a more interesting user experience, where the user can navigate the most visually interesting objects first, while the less-interesting objects load in the background.

Note that this feature is not supported by ````XKTLoaderPlugin````.


## Creating the Files

Potentially, we can generate our glTF and JSON files via some sort of custom
automated server-side pipeline.

However, for the purpose of demonstrating xeokit, I used open source CLI
tools to convert the IFC into glTF, and my own node.js-based client for BIMServer
to generate the JSON metadata. Read more about that in [Creating Files for Offline BIM](https://github.com/xeokit/xeokit-sdk/wiki/Creating-Files-for-Offline-BIM).

