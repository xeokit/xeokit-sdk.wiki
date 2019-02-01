The abstract [Entity](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/Entity.js~Entity.html) type is the base class for
components that represent models, objects, or just anonymous visible elements. An Entity has a unique ID and can be individually shown,
hidden, selected, highlighted, ghosted, culled, picked and clipped, and has its own World-space boundary.

xeokit allows us to classify Entities that represent models and objects with application-specific metadata, as described here.

> ***See also:***
> * [Scene Graphs](https://github.com/xeolabs/xeokit-sdk/wiki/Scene-Graphs) - generic details on scene graphs
> * [Importing Models](https://github.com/xeolabs/xeokit-sdk/wiki/Importing-Models) - importing models into a scene
> * [Viewing BIM Models Offline](https://github.com/xeolabs/xeokit-sdk/wiki/Viewing-BIM-Models-Offline) - details on how metadata is used when viewing BIM models loaded from the file system
> * [Viewing Models from BIMServer](https://github.com/xeolabs/xeokit-sdk/wiki/Viewing-Models-from-BIMServer) - details on how metadata is used when viewing models loaded from BIMServer

## Contents

- [Example](#example)
- [Finding Entities using IDs](#finding-entities-using-ids)
- [Classifying Entities with Metadata](#classifying-entities-with-metadata)
- [Finding Metadata](#finding-metadata)
- [Metadata Structure](#metadata-structure)

## Example

In the example below we'll build a simple scene graph that
represents a model of a table.

A scene graph consists of [Nodes](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/nodes/Node.js~Node.html)
composed into hierarchies, with [Meshes](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/mesh/Mesh.js~Mesh.html) at the leaves. Mesh is a subclass of Node,
which is an [Entity](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/Entity.js~Entity.html).

The root  [Node](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/nodes/Node.js~Node.html) gets ````isModel:true````, which identifies it as a model,
while each child Node gets ````isObject: true```` to identify it as an object.

We're then able to find the root Node by its ID in ````viewer.scene.models```` and the
child Nodes by their IDs in ````viewer.scene.objects````.

Click the image below for a [live demo](http://xeolabs.com/xeokit-sdk/examples/#metadata_SceneGraph).

[![](http://xeokit.io/img/docs/sceneGraph.png)](http://xeolabs.com/xeokit-sdk/examples/#metadata_SceneGraph)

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
    isModel: true, // <---------- This Node represents a model

    children: [
        new Node(viewer.scene, {
            id: "table",
            isObject: true, // <---------- This Node represents an object

            rotation: [0, 50, 0],
            position: [0, 0, 0],
            scale: [1, 1, 1],

            children: [

                new Mesh(viewer.scene, { // Red table leg
                    id: "redLeg",
                    isObject: true, // <---------- This Node represents an object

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
                    isObject: true, // <---------- This Node represents an object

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
                    isObject: true, // <---------- This Node represents an object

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
                    isObject: true, // <---------- This Node represents an object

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
                    isObject: true, // <---------- This Node represents an object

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

## Finding Entities using IDs

Finding our [Node](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/nodes/Node.js~Node.html) [Entities](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/Entity.js~Entity.html) by their model and object IDs:

````javascript

// Get the whole table model
const tableModel = viewer.scene.models["furniture"];

// Get some leg objects
const redLegObject = viewer.scene.objects["redLeg"];
const greenLegObject = viewer.scene.objects["greenLeg"];
const blueLegObject = viewer.scene.objects["blueLeg"];
````

## Classifying Entities with Metadata

Having created our scene graph, we'll now create metadata to classify it. In the example below, we'll
create a [MetaModel](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/metadata/MetaModel.js~MetaModel.html) corresponding to
the model's root [Node](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/nodes/Node.js~Node.html), with a
[MetaObject](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/metadata/MetaObject.js~MetaObject.html) for each Node within its
subgraph.

```` javascript
const furnitureMetaModel = viewer.metaScene                            // This is the MetaScene for the Viewer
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

## Finding Metadata

We can then find the [MetaModel](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/metadata/MetaModel.js~MetaModel.html)
and [MetaObjects](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/metadata/MetaObjects.js~MetaObject.html) by the ID's of their
corresponding Nodes.

````JavaScript
const furnitureMetaModel = scene.metaScene.metaModels["furniture"];

const redLegMetaObject = scene.metaScene.metaObjects["redLeg"];
````

Recall the [Mesh](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/mesh/Mesh.js~Mesh.html) class is a [Node](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/nodes/Node.js~Node.html) subtype, which is an [Entity](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/Entity.js~Entity.html). In the
snippet below, we'll log metadata on each [Entity](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/Entity.js~Entity.html) we click on:

````JavaScript
 viewer.scene.input.on("mouseclicked", function (coords) {

        const hit = viewer.scene.pick({
            canvasPos: coords
        });

        if (hit) {
            const entity = hit.entity;
            const metaObject = viewer.metaScene.metaObjects[entity.id];
            if (metaObject) {
                console.log(JSON.stringify(metaObject.getJSON(), null, "\t"));
            }
        }
    });
````

## Metadata Structure

The MetaModel also has its MetaObjects organized in a tree that describes their structural composition:

````JavaScript
const tableMetaObject = furnitureMetaModel.rootMetaObject;
const redLegMetaObject = tableMetaObject.children[0];
const greenLegMetaObject = tableMetaObject.children[1];
const blueLegMetaObject = tableMetaObject.children[2];
const yellowLegMetaObject = tableMetaObject.children[3];
````

Given an [Entity](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/Entity.js~Entity.html), we can find the object or model of which it is a part, or the objects that comprise it. We can also generate UI
components from the metadata, such as the tree view demonstrated in [this demo](http://xeolabs.com/xeokit-sdk/examples/#BIMOffline_OTCConferenceCenter).