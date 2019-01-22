WIP

> * See [Scene Graphs](https://github.com/xeolabs/xeokit-sdk/wiki/Scene-Graphs) for generic details on scene graphs.
> * See [Importing Models](https://github.com/xeolabs/xeokit-sdk/wiki/Importing-Models) for generic details on importing models into scene graphs.
> * See [Viewing BIM Models Offline](https://github.com/xeolabs/xeokit-sdk/wiki/Viewing-BIM-Models-Offline) for details on how metadata is used when viewing BIM models loaded from the file system.
> * See [Viewing Models from BIMServer](https://github.com/xeolabs/xeokit-sdk/wiki/Viewing-Models-from-BIMServer) for details on how metadata is used when viewing models loaded from BIMServer.

## Example

Click the image below for a [live demo](http://xeolabs.com/xeokit-sdk/examples/#metadata_BasicExample).

[![](http://xeokit.io/img/docs/sceneGraph.png)](http://xeolabs.com/xeokit-sdk/examples/#metadata_BasicExample)

```` javascript
import {Viewer} from "../src/viewer/Viewer.js";
import {Mesh} from "../src/scene/mesh/Mesh.js";
import {Node} from "../src/scene/nodes/Node.js";
import {PhongMaterial} from "../src/scene/materials/PhongMaterial.js";
import {buildBoxGeometry} from "../src/scene/geometry/builders/buildBoxGeometry.js";
import {ReadableGeometry} from "../src/scene/geometry/ReadableGeometry.js";

 const viewer = new Viewer({
    canvasId: "myCanvas",
    transparent: true
});


 const boxGeometry = buildBoxGeometry(ReadableGeometry, viewer.scene, {
    xSize: 1,
    ySize: 1,
    zSize: 1
});

new Node(viewer.scene, {
    id: "furniture",
    isModel: true, // <---------- Node represents a model

    children: [
        new Node(viewer.scene, {
            id: "table",
            isObject: true, // <---------- Node represents an object

            rotation: [0, 50, 0],
            position: [0, 0, 0],
            scale: [1, 1, 1],

            children: [

                new Mesh(viewer.scene, { // Red table leg
                    id: "redLeg",
                    isObject: true, // <---------- Node represents an object

                    position: [-4, -6, -4],
                    scale: [1, 3, 1],
                    rotation: [0, 0, 0],
                    geometry: boxGeometry,
                    material: new PhongMaterial(viewer.scene, {
                        diffuse: [1, 0.3, 0.3]
                    })
                }),

                new Mesh(viewer.scene, { // Green table leg
                    id: "greenLeg",
                    isObject: true, // <---------- Node represents an object

                    position: [4, -6, -4],
                    scale: [1, 3, 1],
                    rotation: [0, 0, 0],
                    geometry: boxGeometry,
                    material: new PhongMaterial(viewer.scene, {
                        diffuse: [0.3, 1.0, 0.3]
                    })
                }),

                new Mesh(viewer.scene, {// Blue table leg
                    id: "blueLeg",
                    isObject: true, // <---------- Node represents an object

                    position: [4, -6, 4],
                    scale: [1, 3, 1],
                    rotation: [0, 0, 0],
                    geometry: boxGeometry,
                    material: new PhongMaterial(viewer.scene, {
                        diffuse: [0.3, 0.3, 1.0]
                    })
                }),

                new Mesh(viewer.scene, {  // Yellow table leg
                    id: "yellowLeg",
                    isObject: true, // <---------- Node represents an object

                    position: [-4, -6, 4],
                    scale: [1, 3, 1],
                    rotation: [0, 0, 0],
                    geometry: boxGeometry,
                    material: new PhongMaterial(viewer.scene, {
                        diffuse: [1.0, 1.0, 0.0]
                    })
                }),

                new Mesh(viewer.scene, { // Purple table top
                    id: "tableTop",
                    isObject: true, // <---------- Node represents an object

                    position: [0, -3, 0],
                    scale: [6, 0.5, 6],
                    rotation: [0, 0, 0],
                    geometry: boxGeometry,
                    material: new PhongMaterial(viewer.scene, {
                        diffuse: [1.0, 0.3, 1.0]
                    })
                })
            ]
        })
    ]
});
````

## Classifying Nodes with Metadata

```` javascript
viewer.metaScene                            // This is the MetaScene for the Viewer
    .createMetaModel("furniture", {         // Creates a MetaModel in the MetaScene
        "projectId": "myTableProject",
        "revisionId": "V1.0",
        "metaObjects": [
            {                               // Creates a MetaObject in the MetaModel
                "id": "table",
                "name": "Table",
                "type": "furniture",        // Arbitrary type, could be IFC type
                "properties": {             // Arbitrary properties, could be IfcPropertySet
                    "cost": "200"
                }
            },
            {
                "id": "redLeg",
                "name": "Red table Leg",
                "type": "leg",
                "parent": "table",           // References first MetaObject as parent
                "properties": {
                    "material": "wood"
                }
            },
            {
                "id": "greenLeg",           // Node with corresponding id does not need to exist
                "name": "Green table leg",  // and MetaObject does not need to exist for Node with an id
                "type": "leg",
                "parent": "table",
                "properties": {
                    "material": "wood"
                }
            },
            {
                "id": "blueLeg",
                "name": "Blue table leg",
                "type": "leg",
                "parent": "table",
                "properties": {
                    "material": "wood"
                }
            },
            {
                "id": "yellowLeg",
                "name": "Yellow table leg",
                "type": "leg",
                "parent": "table",
                "properties": {
                    "material": "wood"
                }
            },
            {
                "id": "tableTop",
                "name": "Purple table top",
                "type": "surface",
                "parent": "table",
                "properties": {
                    "material": "formica",
                    "width": "60",
                    "depth": "60",
                    "thickness": "5"
                }
            }
        ]
    });
````

## Finding Nodes using IDs

Find scene graph nodes by their model and object IDs

````javascript

// Get the whole table model
var tableModel = viewer.scene.models["furniture"];

// Get some leg objects
var redLegObject = viewer.scene.objects["redLeg"];
var greenLegObject = viewer.scene.objects["greenLeg"];
var blueLegObject = viewer.scene.objects["blueLeg"];
````

## Finding Nodes using Metadata

