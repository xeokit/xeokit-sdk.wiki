xeokit-sdk can load multiple models from a variety of source formats into the same 3D scene.

> ***See also:***
> * [Scene Graphs](https://github.com/xeolabs/xeokit-sdk/wiki/Scene-Graphs) - details on scene graphs
> * [Scene Metadata](https://github.com/xeolabs/xeokit-sdk/wiki/Scene-Metadata) - classifying scene content with metadata
> * [High Detail Models](https://github.com/xeolabs/xeokit-sdk/wiki/High-Detail-Models) - high-performance model representations
> * [Viewer Plugins](https://github.com/xeolabs/xeokit-sdk/wiki/Viewer-Plugins) - list of available viewer plugins

## Contents

- [Example](#example)
- [Finding Models and Objects by ID](#finding-models-and-objects-by-id)
- [Destroying a model](#destroying-a-model)

## Example

In the example below, we'll use a [GLTFLoaderPlugin](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js~GLTFLoaderPlugin.html)
to load the Schependomlaan house model and a [OBJLoaderPlugin](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/OBJLoaderPlugin/OBJLoaderPlugin.js~OBJLoaderPlugin.html)
to load a model of a car.

We'll also add a [Mesh](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/mesh/Mesh.js~Mesh.html)
to represent the green ground plane, which gets a plane-shaped [Geometry](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/geometry/Geometry.js~Geometry.html)
created by a [buildPlaneGeometry](http://xeolabs.com/xeokit-sdk/docs/function/index.html#static-function-buildPlaneGeometry) builder function.

Click the image below for a [live demo](http://xeolabs.com/xeokit-sdk/examples/#sceneGraph_SceneGraphWithModels).

[![](http://xeokit.io/img/docs/sceneGraphWithModels.png)](http://xeolabs.com/xeokit-sdk/examples/#sceneGraph_SceneGraphWithModels)


```` JavaScript
import {Viewer} from "../src/viewer/Viewer.js";
import {Node} from "../src/scene/nodes/Node.js";
import {OBJLoaderPlugin} from "../src/viewer/plugins/OBJLoaderPlugin/OBJLoaderPlugin.js";
import {GLTFLoaderPlugin} from "../src/viewer/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js";
import {Mesh} from "../src/scene/mesh/Mesh.js";
import {buildPlaneGeometry} from "../src/scene/geometry/builders/buildPlaneGeometry.js";
import {ReadableGeometry} from "../src/scene/geometry/ReadableGeometry.js";
import {PhongMaterial} from "../src/scene/materials/PhongMaterial.js";

const viewer = new Viewer({
    canvasId: "myCanvas"
});

const objLoader = new OBJLoaderPlugin(viewer);
const gltfLoader = new GLTFLoaderPlugin(viewer);

// Car

const car = objLoader.load({
    id: "myCarModel",
    src: "./models/obj/sportsCar/sportsCar.obj",
    position: [-5, -1, 0],
});

// House

const house = gltfLoader.load({
    id: "myHouseModel",
    src: "./models/gltf/schependomlaan/scene.gltf",
    rotation: [0, 50, 0],
    edges: true
});

// Ground plane

const ground =  new Mesh(viewer.scene, {
    id: "myGroundPlane",
    geometry: new ReadableGeometry(viewer.scene, buildPlaneGeometry({
        xSize: 500,
        zSize: 500
    }),
    material: new PhongMaterial(viewer.scene, {
        diffuse: [0.4, 1.0, 0.4],
        backfaces: true
    }),
    position: [0, -1.0, 0],
    pickable: false,
    collidable: false
});
````

## Finding Models and Objects by ID

[GLTFLoaderPlugin](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/GLTFLoaderPlugin/GLTFLoaderPlugin.js~GLTFLoaderPlugin.html) and [OBJLoaderPlugin](http://xeolabs.com/xeokit-sdk/docs/class/src/viewer/plugins/OBJLoaderPlugin/OBJLoaderPlugin.js~OBJLoaderPlugin.html) each created [Entity](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/Entity.js~Entity.html)s
within the Viewer's [Scene](http://xeolabs.com/xeokit-sdk/docs/class/src/scene/scene/Scene.js~Scene.html) to represent the models and their objects.

Each model is loaded with ````isModel:true```` so is represented by an Entity registered in ````viewer.scene.models````, while each model object is represented by an Entity registered in ````viewer.scene.objects````.

We can then find the model and object Entities like this:

````javascript
const carModel = viewer.scene.models["myCarModel"];
const houseModel = viewer.scene.models["myHouseModel"];

const carWheelObject = viewer.scene.objects["3yjlObltnCpO3ehdiY7mcZ"];
const houseWindowObject = viewer.scene.objects["3yjlObltnCpO3ehdiY7mcZ"];
````

## Destroying a model

To destroy a model, just destroy its Entity:

````javascript
carModel.destroy();
````

