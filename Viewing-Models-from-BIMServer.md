[xeokit](http://xeokit.io) allows us to load BIM models from [BIMServer](http://bimserver.org/),
the leading open source IFC data server. Currently, xeokit supports [BIMserver 1.5.120](https://github.com/opensourceBIM/BIMserver/releases/tag/v1.5.120).

xeokit can also load BIM models from the file system - see [Viewing BIM Models Offline](https://github.com/xeolabs/xeokit-sdk/wiki/Viewing-BIM-Models-Offline).

* See [Importing Models](https://github.com/xeolabs/xeokit-sdk/wiki/Importing-Models) for more general info on loading models.
* See [Viewing BIM Models Offline](https://github.com/xeolabs/xeokit-sdk/wiki/Viewing-BIM-Models-Offline) for info on loading BIM models from the file system.

## Contents

- [Example](#example)
- [Options](#options)
  * [Setting Initial States for IFC Types](#setting-initial-states-for-ifc-types)
  * [Masking what IFC Types are Loaded](#masking-what-ifc-types-are-loaded)
- [BIMServer](#bimserver)
- [BIMServerClient](#bimserverclient)

## Example

Click the image below for a [live demo](http://xeolabs.com/xeokit-sdk/examples/#BIMServer_Schependomlaan).

[![](http://xeokit.io/img/docs/BIMServerModelsPlugin/bimserver-schependomlaan.png)](http://xeolabs.com/xeokit-sdk/examples/#BIMServer_Schependomlaan)

The code snippets below show how it's done. We'll create a [Viewer](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/Viewer.js~Viewer.html), to which
we'll add a [BIMServerLoaderPlugin](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/BIMServerLoaderPlugin/BIMServerLoaderPlugin.js~BIMServerLoaderPlugin.html), with which we'll load our model:

````javascript
import {Viewer} from "./../src/viewer/Viewer.js";
import {BIMServerLoaderPlugin} from "./../src/viewer/plugins/BIMServerLoaderPlugin/BIMServerLoaderPlugin.js";
import BimServerClient from "./../src/viewer/utils/BIMServerClient/bimserverclient.js";

const bimServerAddress = "https://xeokit.cleverapps.io/";
const username = "lindsay@biodigital.com";
const password = "password";
const poid = 196609;

// Create a Viewer
const viewer = new Viewer({
    canvasId: "myCanvas"
});

// Create a BIMServerClient
const bimServerClient = new BimServerClient(bimServerAddress);

// Add a BIMServerLoaderPlugin
const bimServerLoaderPlugin = new BIMServerLoaderPlugin(viewer, {
    bimServerClient: bimServerClient
});

// Initialize the BIMServerClient
bimServerClient.init(() => {

    // Login to the BIMServerClient
    bimServerClient.login(username, password, () => {

        // Get information on our project
        bimServerClient.call("ServiceInterface", "getProjectByPoid", {
            poid: poid
        }, (project) => {

            // Load the latest revision of the project.
            // Use whatever IFC schema the model uses.

            const roid = project.lastRevisionId;
            const schema = project.schema;

            // Load our model from BIMServer
            const model = bimServerLoader.load({ // Returns a Node representing the model
                id: "myModel",                   // Assigned to Node#id, and Node#isModel will also be set true
                poid: poid,
                roid: roid,
                schema: schema,
                scale: [0.001, 0.001, 0.001],   // Scale the model
                rotation: [-90, 0, 0]           // Rotate the model
            });

            // Fit camera to model when loaded
            model.on("loaded", function() {
                viewer.cameraFlight.jumpTo(model);
            });
        });
    });
});
````

The BIMServerLoaderPlugin has created a [Node](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/nodes/Node.js~Node.html) within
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

## Options

### Setting Initial States for IFC Types

When loading metadata, GLTFModelPlugin will also by default apply certain
initial states to objects whose types match known standard IFC types. For example,
setting "IfcSpace" types invisible and unpickable, setting "IfcWindow"
types blue and transparent, etc.

GLTFLoaderPlugin has a default map of these states, but we can override
that as needed to apply our own states. In the example below, our map is
the same as the default, except that we'll set "IfcCovering" types green
and "IfcDoor" types crimson.

Click the image below for a [live demo](http://xeolabs.com/xeokit-sdk/examples/#BIMOffline_objectDefaults).

[![](http://xeokit.io/img/docs/BIMSserverLoaderPlugin/objectDefaults.png)](http://xeolabs.com/xeokit-sdk/examples/#BIMServer_objectDefaults)


````javascript
// Define our own custom initial states for objects

 const myObjectDefaults = {

    IfcDoor: {
        colorize: [0.837255, 0.203922, 0.270588]
    },

    //..

    IfcCovering: {
        colorize: [0.4470588235, 0.727450980392, 0]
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

### Masking what IFC Types are Loaded

We can load only those objects that have the specified IFC types. In the example below, we'll load only the objects that represent walls, in order to create a plan view.

Click the image below for a [live demo](http://xeolabs.com/xeokit-sdk/examples/#BIMOffline_includeTypes_PlanView).

[![](http://xeokit.io/img/docs/GLTFModelsPlugin/planView.png)](http://xeolabs.com/xeokit-sdk/examples/#BIMOffline_includeTypes_PlanView)


````javascript
const model = gltfLoader.load({
    id: "myModel",
     src: "./models/gltf/OTCConferenceCenter/scene.gltf",
     metaModelSrc: "./metaModels/OTCConferenceCenter/metaModel.json",
     includeTypes: ["IfcWallStandardCase"]
});
````

 We can also load only those objects that **do not** have the specified IFC types. In the example below, we'll load only the
 objects that do not represent empty spaces.

````javascript
const model = gltfLoader.load({
    id: "myModel",
     src: "./models/gltf/OTCConferenceCenter/scene.gltf",
     metaModelSrc: "./metaModels/OTCConferenceCenter/metaModel.json",
     excludeTypes: ["IfcSpace"]
});
 ````

## BIMServer

The xeokit examples use a dedicated BIMServer instance hosted
at [Clever Cloud](https://www.clever-cloud.com), accessible
at [https://xeokit.cleverapps.io/](https://xeokit.cleverapps.io/).

xeokit is compatible with [BIMServer v1.5.120](https://github.com/opensourceBIM/BIMserver/releases/tag/v1.5.120) and later.

To set up the BIMServer, I did the following:

1. Deployed the BIMServer WAR file to Clever Cloud
2. Created an admin user for the BIMServer
3. Created example projects and checked in their IFC models
4. Created a read-only user, which I added to the projects

The examples then use that read-only user's credentials to load the
latest revisions of those projects.

## BIMServerClient

The BimServerClient (see the example source code) is a JavaScript client API that's bundled
with BIMServer. It provides a client facade through which the example code
can issue RPC calls to the BIMServer Service Interface.

Since these examples log into the BIMServer using the read-only user's
credentials, they can only download revisions of those projects to
which I added that user.

However, if the examples logged in as the admin user, then they could
do a whole lot more, such as create projects, upload IFC models, create users etc.

BIMServer can serve us the BimServerClient JavaScript file via HTTP, however
that currently violates the browser's [same origin security policy](https://en.wikipedia.org/wiki/Same-origin_policy)
when the BIMServer and the examples are hosted at different domains.

Therefore, the xeokit-sdk currently bundles the BimServerClient
as a utility within the SDK's source code.


