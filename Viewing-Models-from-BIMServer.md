[xeokit](http://xeokit.io) allows us to load BIM models from [BIMServer](http://bimserver.org/),
the leading open source IFC data server. Currently, xeokit supports [BIMserver 1.5.120](https://github.com/opensourceBIM/BIMserver/releases/tag/v1.5.120).

xeokit can also load BIM models from the file system - see [Viewing BIM Models Offline](https://github.com/xeolabs/xeokit-sdk/wiki/Viewing-BIM-Models-Offline).

## Example

Click the image below for a [live demo](http://xeolabs.com/xeokit-sdk/examples/#BIMServer_Schependomlaan).

[![](http://xeokit.io/img/docs/BIMServerModelsPlugin/bimserver-schependomlaan.png)](http://xeolabs.com/xeokit-sdk/examples/#BIMServer_Schependomlaan)

The code snippets below show how it's done. We'll create a [Viewer](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/Viewer.js~Viewer.html), to which
we'll add a [BIMServerLoaderPlugin](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/BIMServerLoaderPlugin/BIMServerLoaderPlugin.js~BIMServerLoaderPlugin.html), with which we'll load our model:

````javascript
import {Viewer} from "./../src/viewer/Viewer.js";
import {BIMServerLoaderPlugin} from "./../src/viewer/plugins/BIMServerLoaderPlugin/BIMServerLoaderPlugin.js";
import BimServerClient from "./../src/viewer/plugins/BIMServerLoaderPlugin/lib/BIMServerClient/bimserverclient.js"

const bimServerAddress = "http://app-df16aa03-7577-4513-8f16-b8519e971a9e.cleverapps.io/";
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

